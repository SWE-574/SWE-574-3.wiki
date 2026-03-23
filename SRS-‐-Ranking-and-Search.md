# 5. Discovery, Search, and Ranking SRS

## 5.1 Homepage & Interface Architecture

- **FR-DIS-01 (Multi-Entity Dashboard):** The homepage shall feature three primary tabs: **Marketplace** (Offers/Needs), **Community** (Events), and **Discussions** (Forum).
    
- **FR-DIS-02 (Offline Resilience):** The mobile client shall cache data for active handshakes and joined events, ensuring users can access location details, instructions, and QR codes without an active internet connection.
    
- **FR-DIS-03 (Curation Layer):** Moderators shall have the ability to "Pin" or "Showcase" specific community events via the Admin Dashboard, placing them at the top of the "Featured" section.
    
- **FR-DIS-04 (Proximity-Based Discovery):** By default, the feed shall prioritize listings within a **10km radius** of the user's current GPS location.
    
- **FR-DIS-05 (Social Integration):** Users shall be able to **Follow** other members. Activity from followed users shall be highlighted in the discovery feed.
    

## 5.2 Ranking Logic & The Hot Score

The platform uses a dynamic ranking engine to balance quality, urgency, and community impact.

### FR-RANK-01: Service Hot Score (1-to-1)

For standard offers and needs, ranking prioritizes established quality and successful exchanges:

ScoreService​=(HoursExchanged​+2)1.5PositiveRep−NegativeRep+Comments​

### FR-RANK-02: Event & Group Hot Score (1-to-Many)

To prevent the "Long Event Penalty," the duration variable is fixed, and the formula focuses on verified community impact:

ScoreEvent​=(1+2)1.5Avg(PositiveTraits)−Avg(NegativeTraits)+VerifiedParticipants​

### FR-RANK-03: The "Filling the Gap" Multiplier

To maximize community utility, the system shall apply a **1.5x boost** to any listing (Event or Group Offer) that has reached **75% capacity** but is not yet full, flagging it as "Urgent: Last Spots."

### FR-RANK-04: Recency & Frequency Decay

The system shall calculate a **Similarity Score** for recurring events. If an event occurs frequently but lacks "Verified Attendance" growth, its ranking weight shall decay by 10% weekly to ensure fresh content remains visible.

## 5.3 Advanced Search & Social Graph

- **FR-SEA-01 (Weighted Semantic Search):** The search engine shall prioritize results based on a weighted hierarchy:
    
    1. **Title Match** (Weight 1.0)
        
    2. **Wikidata Tag Match** (Weight 0.8)
        
    3. **Social Proximity** (Weight 0.5 — Boosts results if the provider is followed by the user or their friends).
        
- **FR-SEA-02 (Graph-Powered Recommendations):** Utilizing a **Graph Database structure**, the recommendation engine shall suggest services based on "Friends-of-Friends" interactions and shared transaction histories.
    

## 5.4 Location-Based Visualization & Verification

- **FR-VIS-01 (PostGIS Privacy Blur):** For discovery, the map shall display a 500m "fuzzed" radius for all in-person listings. Exact coordinates are never transmitted to the client until a handshake is accepted.
    
- **FR-VER-01 (Dual-Factor Attendance):** Attendance verification requires **both** a successful QR code scan and a **GPS proximity check**; the user must be within 100m of the event's defined PostGIS coordinates for the scan to be valid.
    
- **FR-NOT-01 (Proximity Push):** The system may trigger push notifications for "Hot Events" or "Urgent Needs" when a user is within 2km of the listing.

M1 FR to FR Matrix for Requirements


| Requirement                                    | Backend     | Web     | Mobile  | Main Gap                                                                                |
| ---------------------------------------------- | ----------- | ------- | ------- | --------------------------------------------------------------------------------------- |
| FR-DIS-01 Multi-Entity Dashboard               | Partial     | Partial | Partial | No strict Marketplace/Community/Discussions homepage IA as specified                    |
| FR-DIS-02 Offline Resilience (mobile)          | N/A         | N/A     | Missing | No offline cache for active handshakes, joined events, QR/location instructions         |
| FR-DIS-03 Curation Layer (Pin/Showcase)        | Implemented | Partial | Missing | Backend event pin exists; no full Featured/Showcase product experience in clients       |
| FR-DIS-04 Proximity Discovery (10km default)   | Partial     | Partial | Missing | 10km behavior depends on lat/lng input; not consistently enforced end-to-end            |
| FR-DIS-05 Social Integration (Follow)          | Missing     | Missing | Missing | No follow graph model/API/UI and no followed-user highlight                             |
| FR-RANK-01 Service Hot Score (1-to-1)          | Partial     | Partial | Partial | Formula variables and usage differ from SRS wording and exposure                        |
| FR-RANK-02 Event/Group Hot Score (1-to-many)   | Partial     | Missing | Missing | Event ranking behavior does not fully match SRS formula in discovery feed               |
| FR-RANK-03 Filling the Gap Multiplier          | Partial     | Partial | Missing | Event multiplier present, but group offer coverage and UX labeling are incomplete       |
| FR-RANK-04 Recency/Frequency Decay             | Missing     | Missing | Missing | No weekly decay model tied to recurring-event growth                                    |
| FR-SEA-01 Weighted Semantic Search             | Partial     | Partial | Partial | No explicit weighted hierarchy (title/tag/social proximity)                             |
| FR-SEA-02 Graph-Powered Recommendations        | Missing     | Missing | Missing | No graph-driven recommendation pipeline                                                 |
| FR-VIS-01 PostGIS Privacy Blur                 | Partial     | Partial | Missing | Backend fuzzing exists, but wording/behavior consistency and mobile flow are incomplete |
| FR-VER-01 Dual-Factor Attendance (QR+GPS 100m) | Missing     | Missing | Missing | Check-in flow lacks dual verification controls                                          |
| FR-NOT-01 Proximity Push (2km)                 | Missing     | Partial | Missing | Notification system exists, but no geofence/proximity push logic                        |
