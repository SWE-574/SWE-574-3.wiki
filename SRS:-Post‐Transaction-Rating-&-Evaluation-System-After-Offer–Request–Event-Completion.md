## 1. Standard Services Evaluation (Offers & Needs)
> These requirements govern the 1-to-1 TimeBank transactions negotiated via the Handshake protocol.

* **FR-SRV-EVAL-01 (Trigger Condition):** The system shall unlock the feedback module once per service for both the Provider and the Receiver strictly upon the mutual confirmation of a completed Handshake.
* **FR-SRV-EVAL-02 (Trait Selection):** The system shall require users to evaluate their counterpart using predefined categorical traits (Positive: Punctual, Helpful, Kind / Negative: Late, Unhelpful, Rude). (48 hours after the completed service?)
* **FR-SRV-EVAL-03 (Negative Trait Privacy):** The system shall record submitted negative traits internally to impact the Hot Score but must strictly hide them from all public user profiles.
* **FR-SRV-EVAL-04 (Comments):** The system shall allow users receiving the service to submit a written text review, which will be saved in a "post-transaction review" state and attached to the original service post.
* **FR-SRV-EVAL-05 (Hot Score Application):** The system shall immediately recalculate and update the evaluated user's Hot Score using the standard formula upon the submission of a review.


## 2. Events Module Evaluation
>These requirements dictate the asymmetric evaluation logic for Events.

* **FR-EVT-EVAL-01 (Evaluation Access - Revised):** The system shall restrict access to the Event evaluation module strictly to participants whose status is ATTENDED. Users whose status remains in JOINED or CHECK-IN are strictly barred from submitting reviews.
* **FR-EVT-ATT-02 (Manual Override - Revised):** The system shall provide the Organizer with a digital roster interface, allowing them to manually trigger a state transition for a participant from CHECK-IN to ATTENDED, bypassing the primary QR code scanning requirement.
* **FR-EVT-ATT-03 (No-Show State Transition):** Upon the Organizer marking an Event as COMPLETED, the system shall automatically sweep all participants who are still in the CHECK-IN state (having failed to scan the QR code or receive manual verification) and transition their status to NO-SHOW.
* **FR-EVT-ATT-04 (Manual No-Show Reporting):** The system shall allow the Organizer to manually flag a registered participant as a "No-Show" via the event roster. This action will give the Organizer the option to submit a formal complaint ticket directly to the Administrator moderation queue.
* **FR-EVT-ATT-05 (Admin Discretion & Enforcement):** The system shall provide Administrators with the authority and interface to review "No-Show" reports. Administrators hold the sole discretion to apply manual account restrictions (such as a temporary ban from joining future events) based on the user's history and the severity of the reports.
* **FR-EVT-EVAL-06 (Average Aggregation):** Upon the closure of an Event's feedback window, the system shall calculate the mathematical average of all submitted positive and negative traits from verified participants. 


## 3. System-Wide Evaluation Windows
>These requirements define the temporal constraints for submitting feedback across the entire platform.

* **FR-EVAL-WIN-01 (48-Hour Constraint):** The system shall enforce a strict 48-hour "Feedback Window" that commences immediately upon the mutually confirmed completion of a Service Handshake or the official closure of an Event.
* **FR-EVAL-WIN-02 (Evaluation Lock):** The system shall permanently lock the evaluation module for a specific transaction or event exactly 48 hours after completion. No further reviews or trait selections shall be accepted.
* **FR-EVAL-WIN-03 (Score Processing):** Upon the closure of the 48-hour window for an Event, the system shall execute the final average calculation of all submitted traits and apply it to the Organizer's profile.
* **FR-EVAL-WIN-04 (Asynchronous Review Processing):** The system shall independently process and publish submitted reviews at the exact closure of the 48-hour Feedback Window. If User A submits a review but User B does not, the system shall successfully publish User A's review and update User B's Service Hot Score without requiring reciprocal feedback.
* **FR-EVAL-WIN-05 (Single Submission Constraint):** The system shall restrict each eligible user to exactly one (1) evaluation submission per completed Service Handshake or Event. The system shall not provide an "Edit" or "Resubmit" function; once the feedback is submitted, it is final and immutable by the user.

## 4. Event Hot Score & Comments
>These requirements decouple Event reputation from the TimeBank economy.

* **FR-EVT-HS-01 (Isolated Event Score):** The system shall maintain a distinct and separate "Event Hot Score" for users, which operates entirely independently from the standard TimeBank "Service Hot Score".
* **FR-EVT-HS-02 (Score Calculation Isolation):** The system shall calculate the mathematical average of all submitted Event traits (from verified attendees) and apply it only to the Organizer's "Event Hot Score." No event evaluations shall impact the standard TimeBank Service Hot Score.
* **FR-EVT-EVAL-07 (Optional Comments):** The system shall make text comments(reviews) optional for participants evaluating an Event Organizer.
* **FR-EVT-EVAL-08 (Public Comment Display):** The system shall display all submitted Event comments publicly on the Organizer's profile, chronologically attached to the specific Event's historical record, to foster community transparency.

## 7. Event Cancellation & Penalties
>These requirements dictate the lifecycle of an Event prior to its start and enforce community accountability.

* **FR-EVT-CANC-01 (Zero Participant Cancellation):** The system shall allow an Organizer to cancel an Event at any time without penalty if the number of verified RSVPs/participants is exactly zero.
* **FR-EVT-CANC-02 (Standard Cancellation):** The system shall allow an Organizer to cancel an Event without penalty if there is at least one registered participant AND the cancellation occurs strictly more than 24 hours before the scheduled start time.
* **FR-EVT-CANC-03 (Late Cancellation Penalty):** The system shall allow an Organizer to cancel an Event within 24 hours of the scheduled start time (when participants are registered); however, the system shall automatically trigger a penalty.
* **FR-EVT-CANC-04 (Penalty Enforcement):** Upon a late cancellation penalty being triggered, the system shall automatically revoke the Organizer's privileges to create new Events for a period of exactly one month (30 days). Standard Services (Offers/Needs) shall remain unaffected by this ban.
* **FR-EVT-CANC-05 (Penalty Appeal Process):** The system shall provide a mechanism (e.g., a "Submit Appeal" button on the penalty notification) for the penalized Organizer to send an appeal ticket, including a written justification for the late cancellation, directly to the platform's moderation queue.
* **FR-EVT-CANC-06 (Admin Override & Ban Reversal):** The system shall provide Administrators with the interface and authority to review late cancellation appeals. Administrators possess the sole discretion to manually lift the 30-day Event creation ban and restore the user's privileges if the provided reason is deemed valid.

## 8. Evaluation Notification System
> These requirements leverage our WebSocket/Redis architecture (Django Channels) to deliver real-time and asynchronous notifications.

* **FR-NOTIF-EVAL-01 (Evaluation Unlock Prompt):** The system shall immediately dispatch an in-app notification and email to all eligible participants the moment a Service Handshake is mutually confirmed or an Event is officially closed, prompting them to leave a review (e.g., "Your service with [User] is complete! You have 48 hours to leave a review.").
* **FR-NOTIF-EVAL-02 (Positive Feedback Alert):** For standard Services, when User A evaluates User B, the system shall notify User B only if public/positive traits or a text comment were submitted. To maintain the secrecy of the internal-only negative traits (FR-SRV-EVAL-03), the system must silently process negative-only reviews without alerting the recipient.
* **FR-NOTIF-EVAL-03 (Event Score Publication Alert):** The system shall notify an Event Organizer exactly once when their 48-hour Event feedback window closes and their aggregated Hot Score update has been calculated and applied to their profile.

## 9. Evaluation & Moderation Edge Cases
> These requirements define system behavior when users act unpredictably or maliciously.

* **FR-EDGE-EVAL-01 (Cascading Cancellation on Ban):** If an Event Organizer triggers a late cancellation penalty (FR-EVT-CANC-03) resulting in a 30-day Event creation ban, the system shall automatically flag any other upcoming events created by that Organizer for Administrator review, preventing a cascading series of late cancellations.
* **FR-EDGE-EVAL-02 (Retaliation Prevention):** For standard 1-to-1 Services, the system shall keep User A's submitted review completely hidden from User B until either User B submits their own review or the 48-hour window expires. This blind evaluation prevents revenge-rating.
