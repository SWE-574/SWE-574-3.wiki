# 5. Discovery, Search, and Ranking SRS

## 5.1 Homepage & Interface Architecture

- **FR-DIS-01 (Multi-Entity Dashboard):** The homepage shall feature three primary tabs: **Marketplace** (Offers/Needs), **Community** (Events), and **Discussions** (Forum).
    
- **FR-DIS-02 (Offline Resilience):** The mobile client shall cache data for active handshakes and joined events, ensuring users can access location details, instructions, and QR codes without an active internet connection.
    
- **FR-DIS-03 (Curation Layer):** Moderators shall have the ability to "Pin" or "Showcase" specific community events via the Admin Dashboard, placing them at the top of the "Featured" section.
    
- **FR-DIS-04 (Proximity-Based Discovery):** By default, the feed shall prioritize listings within a **10km radius** of the user's current GPS location.
    
- **FR-DIS-05 (Social Integration):** Users shall be able to **Follow** other members. Activity from followed users shall be highlighted in the discovery feed.
    

## 5.2 Ranking Logic & The Hot Score

The ranking engine runs in three phases per request: candidate generation (proximity, status, capacity, type filters), deterministic Hot Score (FR-RANK-01 for Offers/Needs, FR-RANK-02 for Events, with the FR-RANK-03 multiplier), and probabilistic re-rank (FR-RANK-05). Reputation throughout uses the Wilson lower-bound confidence interval defined in FR-RANK-06.

### FR-RANK-01: Service Hot Score (1-to-1)

For Offers and Needs, the Hot Score is a product of three factors:

```
Score_service = Quality × Activity × CapacityMultiplier

Quality            = WilsonLowerBound(positive_rep, positive_rep + negative_rep)
Activity           = log2(2 + HoursExchanged) + 0.5 × log2(2 + comment_count)
CapacityMultiplier = see FR-RANK-03
```

- **HoursExchanged** is the sum of `provisioned_hours` across the service's completed handshakes. It is not time elapsed since creation, and it is not an owner-lifetime tally — only this service's completed exchanges count.
- **Reputation** is owner-scoped to the user's Offer/Need handshakes. Event reputation is excluded so the two formulas do not bleed into each other.
- **Activity** is log-scaled so that a service with ten times the exchanges of another scores roughly twice as high, not thirty times. This prevents the "rich get richer" runaway that a power exponent produced in earlier drafts.
- **No time-decay term.** Established services are not penalised for being old. Rotation of long-lived listings is the responsibility of FR-RANK-05's exploration bucket. An earlier draft used an exponential freshness decay; it was rejected after customer feedback that quiet-week services were being buried with no path back.
- The `+2` smoothing keeps a service with zero exchanges and zero comments at a sensible non-zero baseline.

### FR-RANK-02: Event Hot Score (1-to-Many)

Events use a velocity-based formula because their relevance window is bounded by `scheduled_time` and their lifetime activity is irrelevant to whether someone should join *this week's* session:

```
Score_event = log2(2 + RSVPs_last_7d) × OrganiserQuality × CapacityMultiplier

RSVPs_last_7d      = count of handshakes for the event with status in
                     ('accepted', 'checked_in', 'attended') created in the past 7 days
OrganiserQuality   = WilsonLowerBound on the organiser's Event-handshake reputation
CapacityMultiplier = see FR-RANK-03
```

- **RSVPs_last_7d** is a recent-activity count, not a lifetime tally. An event filling fast this week outranks one that drew the same crowd over a year.
- **OrganiserQuality** is event-scoped. A great workshop runner is not penalised for never having posted an Offer; conversely, a strong Offer reputation does not artificially inflate that user's Events.

### FR-RANK-03: The "Filling the Gap" Multiplier

Listings between **75% and 99% capacity** receive a `1.5x` multiplier on their Hot Score, surfacing them in the feed as "Urgent: Last Spots." The multiplier applies to:

- Events (`type='Event'`), and
- Group Offers (`type='Offer'` AND `max_participants > 1`).

Solo Offers and Needs (`max_participants <= 1`) are not capacitated and never receive this boost. A listing at exactly 100% capacity drops back to a `1.0x` multiplier — a full event is not actionable, and Phase 1 candidate generation excludes it from the feed entirely.

### FR-RANK-04: Recurring Listing Stale Flag

A recurring service whose engagement has not grown in the past 7 days is flagged as stale. The flag is a routing input for FR-RANK-05's exploration bucket. The `hot_score` itself is never decayed.

A daily job compares the count of completed handshakes in the most recent 7-day window against the prior 7-day window for each `schedule_type='Recurrent'` service. If the recent window is not larger, `is_stale_recurring` is set to `True`. If it is larger, the flag is cleared. The job throttles per service so each is re-evaluated at most once per 7-day window.

This replaces an earlier specification that called for a 10% weekly multiplicative decay on `hot_score`. The decay was rejected: customer feedback flagged that established services with quiet weeks were being buried with no way back. Routing them through Phase 3 exploration gives them rotation without permanently deflating their score.

### FR-RANK-05: Probabilistic Re-Rank for Discovery Fairness

After deterministic Hot Score ordering, the discovery feed mixes in one exploration slot per request with probability `RANKING_EXPLORATION_RATE` (default `0.20`). The slot is placed at the configured index (default `5`) in the paginated result.

The exploration candidate is drawn uniformly from three sub-buckets:

1. **Cold-start providers** — owners with fewer than `RANKING_COLDSTART_THRESHOLD` (default `5`) lifetime completed handshakes. Gives new providers a path to visibility before they have rep.
2. **Under-shown quality services** — services with `Quality >= RANKING_UNDERSHOWN_QUALITY_THRESHOLD` (default `0.4`) AND no completed handshake in the last `RANKING_UNDERSHOWN_STALE_DAYS` (default `14`) days. Gives long-lived but quiet services a structural rotation slot.
3. **Stale recurring services** — services flagged by FR-RANK-04 as stale.

The exploration coin flip is per-request, not per-session. Cache layers must skip when exploration is enabled, otherwise a single random pick would be pinned across all viewers and defeat the purpose.

### FR-RANK-06: Wilson Lower-Bound Confidence Interval for Reputation

The `Quality` factor in FR-RANK-01 and `OrganiserQuality` in FR-RANK-02 are computed as the Wilson lower-bound at `z = 1.96` (95% confidence) of the positive-trait ratio:

```
WilsonLowerBound(p, n) = (p_hat + z²/(2n) - z × sqrt((p_hat × (1 - p_hat) + z²/(4n)) / n))
                         / (1 + z²/n)
where p_hat = p / n, n = positives + negatives, z = 1.96
```

A provider with 3/3 positives scores around `0.29`; a provider with 95/100 scores around `0.93`. A small lucky sample cannot outrank a large reliable one. The function returns `0.0` when `n == 0` (no observations means no signal, not an undefined ratio).

## 5.3 Advanced Search & Social Graph

- **FR-SEA-01 (Weighted Search Ordering):** The search engine prioritises results by match-quality tier, with ties broken by Hot Score:

    1. **Title match** — weight `1.0`
    2. **Wikidata Tag match** — weight `0.8`
    3. **Description match** — weight `0.4`
    4. **Social Proximity** — weight `0.5` (placeholder; activates when FR-DIS-05's follow graph lands in production. Until then the weight is `0.0` and the term is a no-op.)
        
- **FR-SEA-02 (Graph-Powered Recommendations):** Utilizing a **Graph Database structure**, the recommendation engine shall suggest services based on "Friends-of-Friends" interactions and shared transaction histories.
    

## 5.4 Location-Based Visualization & Verification

- **FR-VIS-01 (PostGIS Privacy Blur):** For discovery, the map shall display a 500m "fuzzed" radius for all in-person listings. Exact coordinates are never transmitted to the client until a handshake is accepted.
    
- **FR-VER-01 (Dual-Factor Attendance):** Attendance verification requires **both** a successful QR code scan and a **GPS proximity check**; the user must be within 100m of the event's defined PostGIS coordinates for the scan to be valid.
    
- **FR-NOT-01 (Proximity Push):** The system may trigger push notifications for "Hot Events" or "Urgent Needs" when a user is within 2km of the listing.
