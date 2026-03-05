## 1. Overview of the Hybrid Recommendation Pipeline
To successfully balance immediate geographic relevance, semantic intent, established reputation, and ecosystem fairness, the platform utilizes a multi-stage **Hybrid Recommendation Engine**. The pipeline processes all listings (Offers, Needs, and Events) through three distinct computational phases:
1. **Spatio-Temporal Filtering (Candidate Generation):** Eliminates irrelevant listings based on physical distance, time constraints, and capacity limits.
2. **Deterministic & Semantic Scoring:** Evaluates the exact mathematical value of a listing using the platform's standard Hot Score formulas, Wikidata semantic tags, and Social Graph relationships.
3. **Probabilistic Re-Ranking:** Applies statistical models to ensure ecosystem fairness, preventing power-user monopolies and giving new users a calculated chance to be discovered.

---

## 2. Phase 1: Spatio-Temporal Filtering & Indexing
Before any complex heuristics or machine learning calculations occur, the system geographically and temporally filters the data to ensure physical viability for the community.

* **Proximity-Based Discovery:** By default, the recommendation feed prioritizes listings within a 10km radius of the user's current GPS location.
* **PostGIS Privacy Blur:** To protect users, the engine calculates real distances using PostGIS but strictly transmits a 500m "fuzzed" radius to the client frontend until a handshake is accepted.
* **Recency & Frequency Decay:** The system calculates a Similarity Score for recurring events. If an event occurs frequently but lacks "Verified Attendance" growth, its ranking weight is mathematically decayed by 10% weekly to ensure fresh content remains visible to the community.

---

## 3. Phase 2: Deterministic Scoring & Semantic Retrieval
Once candidates are geographically filtered, the system calculates their base ranking value using predefined semantic weights and the platform's core economic engine: the "Hot Score."

### 3.1 Weighted Semantic & Social Search
The search engine processes explicit user queries based on a strict weighted hierarchy:
1. **Title Match (Weight 1.0):** Direct keyword matching via BM25/TF-IDF.
2. **Wikidata Tag Match (Weight 0.8):** Semantic vector matching using Wikidata categories to understand the intent behind the query.
3. **Social Proximity (Weight 0.5):** Utilizing a Graph Database structure, the engine tracks user transactions to map relationships and boosts services based on "Friends-of-Friends" interactions.

### 3.2 The Hot Score Engine
The platform dynamically calculates a Hot Score to balance quality and impact, separating standard 1-to-1 services from 1-to-Many events to prevent formula dilution.

* **Service Hot Score (1-to-1):** Prioritizes established quality and successful exchanges using the formula: $Score_{Service} = (HoursExchanged + 2)^{1.5} \times (PositiveRep - NegativeRep + Comments)$. 
  > **Note:** Negative traits are strictly hidden from public profiles but are secretly used in this backend calculation.
* **Event & Group Hot Score (1-to-Many):** To prevent the "Long Event Penalty" where a long duration artificially dilutes the score, the duration variable is fixed. The isolated formula is: $Score_{Event} = (1 + 2)^{1.5} \times (Avg(PositiveTraits) - Avg(NegativeTraits)) + VerifiedParticipants$.
* **The "Filling the Gap" Multiplier:** To maximize community utility, the system applies a 1.5x mathematical boost to any listing (Event or Group Offer) that has reached 75% capacity but is not yet full, officially flagging it as "Urgent: Last Spots".

---

## 4. Phase 3: Probabilistic Re-Ranking & Ecosystem Fairness
A purely deterministic system (like the Hot Score) creates a "rich get richer" loop where established users dominate the feed. The HiveMind engine mitigates this using probabilistic statistics to integrate new users.

* **Probabilistic User Visibility:** The recommendation algorithm utilizes probability and statistics to highlight new users while still predictably rewarding power users (frequent service providers).
* **Algorithmic Implementation (Multi-Armed Bandit Routing):** The system employs an exploration vs. exploitation routing model (e.g., Thompson Sampling). 
    * **Exploitation (80% routing):** Routes standard traffic to listings with the highest calculated Hot Scores and highest Semantic matches.
    * **Exploration (20% routing):** Deliberately boosts listings from users with zero or low transaction histories, allowing them to gain visibility, complete handshakes, and begin accumulating Karma and positive traits.
* **Karma & Trait Confidence Interval:** To ensure fairness in the Reputation component of the Hot Score, the system evaluates the accumulation of positive traits and Karma points using a lower-bound confidence interval (e.g., Wilson Score). This prevents a new user who received a few positive traits (like "Punctual" and "Helpful") on a single exchange from mathematically outranking a power user who has consistently earned a high Karma score and hundreds of positive traits over many verified transactions.