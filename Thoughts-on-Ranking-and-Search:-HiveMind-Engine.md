## 1. Overview of the Hybrid Recommendation Pipeline
To successfully balance immediate geographic relevance, semantic intent, established reputation, and ecosystem fairness, the platform utilizes a multi-stage **Hybrid Recommendation Engine**. The pipeline processes all listings (Offers, Needs, and Events) through three distinct computational phases:
1. **Spatio-Temporal Filtering (Candidate Generation):** Eliminates irrelevant listings based on physical distance, time constraints, and capacity limits.
2. **Deterministic & Semantic Scoring:** Evaluates the exact mathematical value of a listing using the platform's standard Hot Score formulas, Wikidata semantic tags, and Social Graph relationships.
3. **Probabilistic Re-Ranking:** Applies statistical models to ensure ecosystem fairness, preventing power-user monopolies and giving new users a calculated chance to be discovered.

---

## 2. Phase 1: Spatio-Temporal Filtering & Indexing
Before any heuristic or scoring runs, the system geographically and temporally filters the candidate pool to listings the requester can actually act on.

* **Proximity-Based Discovery:** The feed prioritises listings within a 10km radius of the user's current GPS location by default; the radius is overridable per request.
* **PostGIS Privacy Blur:** Real distances are computed in PostGIS but the frontend only ever receives a 500m fuzzed radius until a handshake is accepted.
* **Capacity and Time Filters:** Listings at 100% capacity are excluded (not actionable). Events whose `scheduled_time` is in the past are excluded.
* **Recurring Stale Flag (was: 10% weekly decay):** Earlier drafts proposed a 10% weekly decay of `hot_score` for recurring listings without engagement growth. That was rejected after customer feedback that established services with quiet weeks were vanishing from the feed. The current model leaves `hot_score` untouched and instead flags stale recurring services with `is_stale_recurring=True` (set by a daily job comparing the last 7-day completion count against the prior 7-day window). The flag is consumed by Phase 3 as one of the exploration sub-buckets, so stale services rotate back into the feed periodically rather than being permanently buried.

---

## 3. Phase 2: Deterministic Scoring & Semantic Retrieval
Once candidates are geographically filtered, the system calculates their base ranking value using predefined semantic weights and the platform's core economic engine: the "Hot Score."

### 3.1 Weighted Semantic & Social Search
Explicit search queries are scored by match-quality tier, with ties broken by Hot Score:

1. **Title match — weight 1.0:** Direct keyword match against the listing title.
2. **Wikidata Tag match — weight 0.8:** Semantic match against the Wikidata tags attached to the listing.
3. **Description match — weight 0.4:** Substring match against the listing body.
4. **Social Proximity — weight 0.5 (placeholder):** Reserved for the follow-graph boost. The constant is wired through to the search code but evaluates to `0.0` until the social graph (FR-DIS-05) ships.

### 3.2 The Hot Score Engine
Two separate formulas run in Phase 2: one for 1-to-1 listings (Offers and Needs), one for 1-to-Many Events. Splitting them was deliberate — Events fill against a hard date and want a short relevance window, while Offers and Needs accumulate value over time.

* **Service Hot Score (Offers and Needs):** A product of three factors:

  ```
  Score_service = Quality × Activity × CapacityMultiplier

  Quality            = WilsonLowerBound(positive_rep, positive_rep + negative_rep)
  Activity           = log2(2 + HoursExchanged) + 0.5 × log2(2 + comment_count)
  CapacityMultiplier = 1.5 if 0.75 ≤ accepted/max_participants < 1.0 (group Offers); else 1.0
  ```

  - `HoursExchanged` is the sum of `provisioned_hours` over completed handshakes for *this* service. Not time-since-creation, not the owner's lifetime exchanges.
  - `Quality` uses the Wilson lower bound at `z = 1.96` so a small sample of perfect ratings cannot outrank a large sample of strong-but-imperfect ratings. See §4.
  - `Activity` is log-scaled. A service with ten times the exchanges of another scores roughly twice as high, not thirty times — sublinear, deliberate, and prevents the "rich get richer" runaway that an exponent in earlier drafts produced.
  - **No time-decay term.** Customer feedback rejected an earlier draft that decayed score by `exp(-days_since_last_engagement / 14)`. Established services with quiet weeks were being buried with no path back. Rotation of long-lived listings is Phase 3's job (see §4), not Phase 2's.
  - Negative traits are hidden from public profiles but contribute to the backend Quality calculation.

* **Event Hot Score:** Velocity-based, not lifetime-based:

  ```
  Score_event = log2(2 + RSVPs_last_7d) × OrganiserQuality × CapacityMultiplier
  ```

  - `RSVPs_last_7d` is the count of `accepted` / `checked_in` / `attended` handshakes created in the past 7 days. An event filling fast this week dominates one that drew the same crowd over a year.
  - `OrganiserQuality` is the Wilson bound on the organiser's *Event-only* reputation. A great workshop runner is not penalised for never having posted an Offer; conversely, a strong Offer reputation does not artificially inflate that user's Events.

* **The "Filling the Gap" Multiplier:** Listings between 75% and 99% fill receive a `1.5x` multiplier on their Hot Score, surfacing them as "Urgent: Last Spots." Applies to Events and to Group Offers (`max_participants > 1`); solo Offers and Needs are not capacitated and never receive the boost. A 100% full listing drops back to `1.0x` and is removed by the Phase 1 capacity filter anyway.

---

## 4. Phase 3: Probabilistic Re-Ranking & Ecosystem Fairness
A purely deterministic Phase 2 creates a "rich get richer" loop: established providers dominate the top of every feed and new arrivals never get organic visibility. Phase 3 is the structural fix.

* **Per-request exploration coin flip.** With probability `RANKING_EXPLORATION_RATE` (default `0.20`), one slot in the feed is replaced with an exploration candidate. The slot is at a fixed configurable index (default position 5), so admins debugging "why is X here?" know what they're looking at. Randomisation is per-request, not per-session — a single random pick must not be pinned across viewers, so cache layers skip when exploration is enabled.

* **Three exploration sub-buckets, sampled uniformly.** The exploration candidate is drawn from one of three pools, picked at random per request:

    1. **Cold-start providers.** Owners with fewer than `RANKING_COLDSTART_THRESHOLD` (default `5`) lifetime completed handshakes. Gives new providers a path to visibility before they have any rep to score on.
    2. **Under-shown quality services.** Services with `Quality ≥ RANKING_UNDERSHOWN_QUALITY_THRESHOLD` (default `0.4`) that have had no completed handshake in the last `RANKING_UNDERSHOWN_STALE_DAYS` (default `14`) days. This is the structural answer to the customer concern that established services with quiet weeks were getting buried under Phase 2 alone — they now have a guaranteed rotation slot.
    3. **Stale recurring services.** Services flagged by the daily `check_recurring_growth` job (see §2). This replaces the rejected 10%-weekly-decay design — instead of penalising stale recurrings, we route them through exploration.

* **Wilson-Bounded Reputation (used inside Phase 2's Quality factor).** Reputation in both Hot Score formulas is the Wilson lower-bound at 95% confidence (`z = 1.96`) of the positive-trait ratio, not the raw count. A provider with 3/3 positives scores around `0.29`; a provider with 95/100 scores around `0.93`. A small lucky sample cannot outrank a large reliable one. The function returns `0.0` for zero observations — no signal, not an undefined ratio. Negative traits remain hidden from public profiles but contribute to the backend calculation.