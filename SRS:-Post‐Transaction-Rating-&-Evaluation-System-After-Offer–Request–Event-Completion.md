## 1. Standard Services Evaluation (Offers & Needs)
> These requirements govern the 1-to-1 TimeBank transactions negotiated via the Handshake protocol.

* **FR-SRV-EVAL-01 (Trigger Condition):** The system shall unlock the feedback module for both the Provider and the Receiver strictly upon the mutual confirmation of a completed Handshake.
* **FR-SRV-EVAL-02 (Trait Selection):** The system shall require users to evaluate their counterpart using predefined categorical traits (Positive: Punctual, Helpful, Kind / Negative: Late, Unhelpful, Rude). (48 hours after the completed service?)
* **FR-SRV-EVAL-03 (Negative Trait Privacy):** The system shall record submitted negative traits internally to impact the Hot Score but must strictly hide them from all public user profiles.
* **FR-SRV-EVAL-04 (Comments):** The system shall allow users receiving the service to submit a written text review, which will be saved in a "post-transaction review" state and attached to the original service post.
* **FR-SRV-EVAL-05 (Hot Score Application):** The system shall immediately recalculate and update the evaluated user's Hot Score using the standard formula upon the submission of a review.

## 2. Events Module (Creation & Verification)
>These requirements govern the core mechanics of the new 1-to-Many "Freewill" entity.

* **FR-EVT-01 (Event Creation):** The system shall allow users (Organizers) to create an Event by defining a title, description, geographic location (PostGIS compatible), scheduled start/end time, and a maximum participant capacity.
* **FR-EVT-02 (TimeBank Decoupling):** The system shall strictly prevent Events from locking, deducting, or transferring TimeBank hours (escrow bypass).
* **FR-EVT-03 (QR Code Generation):** The system shall dynamically generate a unique QR code for every active Event, accessible via the Organizer's dashboard.
* **FR-EVT-04 (Attendance Verification):** The system shall mark a participant as "Verified" only if they scan the Organizer's Event QR code using the platform's mobile/web interface during the event window.
* **FR-EVT-05 (Event Completion):** The system shall mark an Event as "Completed" either manually by the Organizer clicking "Close Event" or automatically when the scheduled end time passes.
***


## 3. Events Module Evaluation
>These requirements dictate the asymmetric evaluation logic for Events.

* **FR-EVT-EVAL-01 (Evaluation Access):** The system shall restrict access to the Event evaluation module strictly to participants marked as "Verified" (QR code scanned). Users who RSVP'd but did not scan are barred from reviewing.
* **FR-EVT-EVAL-02 (Asymmetric Evaluation restriction):** The system shall prohibit the Organizer from evaluating or rating the participants.
* **FR-EVT-EVAL-03 (Moderation Route):** The system shall allow the Organizer to report specific participants to the moderator for disruptive behavior.
* **FR-EVT-EVAL-04 (Event-Specific Traits):** The system shall present participants with Event-specific categorical traits (Positive: Well-Organized, Engaging, Welcoming; Negative: Disorganized, Boring, Dismissive) when evaluating the Organizer. (48 hours?)
* **FR-EVT-EVAL-05 (Average Aggregation):** Upon the closure of an Event's feedback window, the system shall calculate the mathematical average of all submitted positive and negative traits from verified participants. 
* **FR-EVT-EVAL-06 (Hot Score Consolidation):** The system shall inject the calculated event average into the Organizer's Hot Score formula as a single, consolidated interaction (Weight = 1 Service) to prevent score inflation.

## 4. System-Wide Evaluation Windows
>These requirements define the temporal constraints for submitting feedback across the entire platform.

* **FR-EVAL-WIN-01 (48-Hour Constraint):** The system shall enforce a strict 48-hour "Feedback Window" that commences immediately upon the mutually confirmed completion of a Service Handshake or the official closure of an Event.
* **FR-EVAL-WIN-02 (Evaluation Lock):** The system shall permanently lock the evaluation module for a specific transaction or event exactly 48 hours after completion. No further reviews or trait selections shall be accepted.
* **FR-EVAL-WIN-03 (Score Processing):** Upon the closure of the 48-hour window for an Event, the system shall execute the final average calculation of all submitted traits and apply it to the Organizer's profile.

## 5. Event Hot Score & Comments
>These requirements decouple Event reputation from the TimeBank economy.

* **FR-EVT-HS-01 (Isolated Event Score):** The system shall maintain a distinct and separate "Event Hot Score" for users, which operates independently from the standard TimeBank "Service Hot Score".
* **FR-EVT-EVAL-07 (Optional Comments):** The system shall make text comments optional for participants evaluating an Event Organizer.
* **FR-EVT-EVAL-08 (Public Comment Display):** The system shall display all submitted Event comments publicly on the Organizer's profile, chronologically attached to the specific Event's historical record, to foster community transparency.

## 6. Event Attendance & Fallback
>These requirements ensure hardware failures do not prevent community participation.

* **FR-EVT-ATT-01 (QR Code Primary):** The system shall verify a participant's attendance primarily via the participant scanning the Event QR code using their client device.
* **FR-EVT-ATT-02 (Manual Override):** The system shall provide the Organizer with a digital roster interface, allowing them to manually mark a user's attendance status as "Verified," bypassing the QR requirement.

## 7. Event Cancellation & Penalties
>These requirements dictate the lifecycle of an Event prior to its start and enforce community accountability.

* **FR-EVT-CANC-01 (Zero Participant Cancellation):** The system shall allow an Organizer to cancel an Event at any time without penalty if the number of verified RSVPs/participants is exactly zero.
* **FR-EVT-CANC-02 (Standard Cancellation):** The system shall allow an Organizer to cancel an Event without penalty if there is at least one registered participant AND the cancellation occurs strictly more than 24 hours before the scheduled start time.
* **FR-EVT-CANC-03 (Late Cancellation Penalty):** The system shall allow an Organizer to cancel an Event within 24 hours of the scheduled start time (when participants are registered); however, the system shall automatically trigger a penalty.
* **FR-EVT-CANC-04 (Penalty Enforcement):** Upon a late cancellation penalty being triggered, the system shall automatically revoke the Organizer's privileges to create new Events for a period of exactly one month (30 days). Standard Services (Offers/Needs) shall remain unaffected by this ban.


—---------------------------------

**The Issue:** The current Hot Score formula is (PositiveRep - NegativeRep + Comments) / (Hours + 2)^1.5.

**The Conflict:** For standard Services, "Hours" refers to the TimeBank hours exchanged. Events do not use TimeBank hours. If we use the Event's actual duration (e.g., a 6-hour community cleanup) as the "Hours" variable, the denominator becomes very large (6+2)^1.5 = ~22.6. Since we agreed that the Event's average feedback counts as only one interaction (Numerator ≈ 1 to 3), hosting a long event will actually damage or dilute the Organizer's Hot Score compared to hosting a 1-hour event.

**Resolution Needed:** How should we handle the "Hours" variable for Events? Should we fix it at a constant value (e.g., Hours = 1 for all events), or do we need a separate Hot Score formula for Event interactions?

**Suggestion:** Separate the Hot Score for the Events

—---------------------------------

**The Issue:** We stated that the system calculates the average of all participant reviews and applies it as a single consolidated score (FR-EVT-EVAL-05).

**The Conflict:** When exactly does this calculation happen? If participant A reviews immediately, but participant B reviews 3 days later, does the system constantly recalculate?

**Resolution Needed:** We need a defined "Feedback Window" (e.g., 48 hours after the event ends). After this window closes, no more reviews are accepted, the average is calculated once, and the Organizer's profile is updated.

**Suggestion:** 48 hours after the event/services, the Feedback Window should be closed

—---------------------------------

**The Issue:** Standard Services allow a text comment (FR-SRV-EVAL-04) that attaches to the service post.

**The Conflict:** If 50 participants attend an event and all 50 leave a required comment, do all 50 comments show up on the Organizer's profile? This could clutter the UI significantly.

**Resolution Needed:** Should comments be optional for Event participants? Or if mandatory, should they be private (only for the Organizer to read) while only the trait averages go public?

**Suggestion:** At the events, there should be no required comments. (optional). Comments are highly important for the community so they should be public.

—---------------------------------

**The Issue:** FR-EVT-04 states attendees must scan the QR code to be verified.

**The Conflict:** Real-world hardware fails. If a participant's phone camera is broken, or their battery dies at the event, they cannot be verified and cannot leave a review.

**Resolution Needed:** We should add a requirement for a "Manual Override" allowing the Organizer to manually check off a user's attendance from a roster in the app.

**Suggestion:** Organizer to manually check off a user's attendance from a roster in the app.

—---------------------------------

**The Issue:** Things don't always go as planned.

**The Conflict:** What happens if the Organizer cancels the event 1 hour before it starts? Can participants who traveled there leave a 
negative review? Conversely, what if 0 participants show up?

**Resolution Needed:** We need rules defining the "Cancellation State" and whether an event with 0 verified attendees simply dissolves without affecting the Organizer's Hot Score.

**Suggestion:** The events with 0  participants can be cancelled any time. If there is even one participant, then the event can be cancelled 24 hours before it starts. After that, the organizer should be able to cancel if it is necessary so there should be consequences: Ban for one month to create a new event etc.

