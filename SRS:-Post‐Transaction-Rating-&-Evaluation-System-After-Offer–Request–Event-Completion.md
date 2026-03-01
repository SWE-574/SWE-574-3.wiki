# Software Requirements Specification (SRS) - The Hive Project

## Module: Evaluation, Events, and Moderation

### Feature 1 - Standard Services Evaluation (Offers & Needs)

**Description**

This feature governs the post-transaction evaluation process for 1-to-1 TimeBank transactions negotiated via the Handshake protocol. It defines how and when the provider and receiver evaluate each other to build a trusted community reputation.

**User Story**

As a _community member who just completed a service exchange_, I want to _evaluate my counterpart using specific traits and comments_ so that _I can help build a reliable and trustworthy community reputation system_.

**Acceptance Criteria**

- Given a completed handshake, the system shall unlock the feedback module for both parties.
- Given a user submits an evaluation, they must select from predefined categorical traits.
- Given a user submits negative traits, these traits must remain hidden from the public profile.
- Given a user receives an evaluation, their Hot Score must update immediately.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F01a | The system shall unlock the feedback module once per service for both the Provider and the Receiver strictly upon the mutual confirmation of a completed Handshake. | High | Trigger Condition |
| FR-F01b | The system shall require users to evaluate their counterpart using predefined categorical traits (Positive: Punctual, Helpful, Kind / Negative: Late, Unhelpful, Rude). | High | Trait Selection |
| FR-F01c | The system shall record submitted negative traits internally to impact the Hot Score but must strictly hide them from all public user profiles. | High | Negative Trait Privacy |
| FR-F01d | The system shall allow users receiving the service to submit a written text review, which will be saved in a "post-transaction review" state and attached to the original service post. | Medium | Comments |
| FR-F01e | The system shall immediately recalculate and update the evaluated user's Hot Score using the standard formula upon the submission of a review. | High | Hot Score Application |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Privacy | Negative traits shall never be exposed via API responses related to public profiles. | High |
| Performance | The Hot Score recalculation shall complete within 1 second of submission. | High |

### Feature 2 - Events Module Evaluation

**Description** This feature dictates the asymmetric evaluation logic for Events. It handles the attendance verification of participants, manual overrides by the Organizer, handling of "No-Shows," and the final aggregation of event-specific traits.

**User Story** As an _Event Organizer_, I want to _accurately track who attended and report no-shows, while participants evaluate my organization skills_ so that _event quality is maintained without unfairly impacting my standard TimeBank score_.

**Acceptance Criteria**

- Given a user is in the JOINED or CHECK-IN state, the system shall prevent them from reviewing the event.
- Given a user cannot scan the QR code, the Organizer can manually mark them as ATTENDED.
- Given an event is marked COMPLETED, all remaining CHECK-IN users automatically become NO-SHOW.
- Given the evaluation window closes, the Organizer's event traits are mathematically averaged.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F02a | The system shall restrict access to the Event evaluation module strictly to participants whose status is ATTENDED. Users whose status remains in JOINED or CHECK-IN are strictly barred from submitting reviews. | High | Evaluation Access |
| FR-F02b | The system shall provide the Organizer with a digital roster interface, allowing them to manually trigger a state transition for a participant from CHECK-IN to ATTENDED, bypassing the primary QR code scanning requirement. | High | Manual Override |
| FR-F02c | Upon the Organizer marking an Event as COMPLETED, the system shall automatically sweep all participants who are still in the CHECK-IN state (having failed to scan the QR code or receive manual verification) and transition their status to NO-SHOW. | High | No-Show State Transition |
| FR-F02d | The system shall allow the Organizer to manually flag a registered participant as a "No-Show" via the event roster. This action will give the Organizer the option to submit a formal complaint ticket directly to the Administrator moderation queue. | Medium | Manual Reporting |
| FR-F02e | The system shall provide Administrators with the authority and interface to review "No-Show" reports. Administrators hold the sole discretion to apply manual account restrictions. | High | Admin Discretion |
| FR-F02f | Upon the closure of an Event's feedback window, the system shall calculate the mathematical average of all submitted positive and negative traits from verified participants. | High | Average Aggregation |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Reliability | The batch process sweeping CHECK-IN users to NO-SHOW must be completely atomic. | High |
| Usability | The Organizer's digital roster must be easily usable on mobile devices during events. | Medium |

### Feature 3 - System-Wide Evaluation Windows

**Description** This feature defines the temporal constraints and processing rules for submitting feedback across the entire platform, ensuring evaluations are timely, immutable, and asynchronous.

**User Story** As a _platform user_, I want a _clear and fair time limit to submit my reviews_ so that _feedback is given while the experience is fresh, and I cannot be pressured into changing my review later_.

**Acceptance Criteria**

- Given an exchange completes, a strict 48-hour timer begins for both parties.
- Given 48 hours pass, the evaluation module permanently locks.
- Given a user submits their review, they cannot edit or resubmit it.
- Given one party submits a review and the other does not, the submitted review is still processed and published when the window closes.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F03a | The system shall enforce a strict 48-hour "Feedback Window" that commences immediately upon the mutually confirmed completion of a Service Handshake or the official closure of an Event. | High | 48-Hour Constraint |
| FR-F03b | The system shall permanently lock the evaluation module for a specific transaction or event exactly 48 hours after completion. No further reviews or trait selections shall be accepted. | High | Evaluation Lock |
| FR-F03c | Upon the closure of the 48-hour window for an Event, the system shall execute the final average calculation of all submitted traits and apply it to the Organizer's profile. | High | Score Processing |
| FR-F03d | The system shall independently process and publish submitted reviews at the exact closure of the 48-hour Feedback Window. If User A submits a review but User B does not, the system shall successfully publish User A's review and update User B's Service Hot Score without requiring reciprocal feedback. | High | Asynchronous Processing |
| FR-F03e | The system shall restrict each eligible user to exactly one (1) evaluation submission per completed Service Handshake or Event. The system shall not provide an "Edit" or "Resubmit" function; once the feedback is submitted, it is final and immutable by the user. | High | Single Submission |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Maintainability | Scheduled tasks managing the 48-hour locks must gracefully handle server restarts. | High |
| Security | API endpoints for submitting reviews must reject requests arriving past the 48-hour deadline. | High |

### Feature 4 - Event Hot Score & Comments

**Description** This feature decouples Event reputation from the core TimeBank economy. Because Events operate on freewill (no TimeBank hours exchanged), they utilize an isolated scoring system and display parameters.

**User Story** As an _active community member_, I want _my efforts in organizing free community events to be recognized publicly_ so that _my community contribution is visible without skewing my standard TimeBank Service Hot Score_.

**Acceptance Criteria**

- Given an Event evaluation is processed, it updates the Event Hot Score, not the Service Hot Score.
- Given a participant evaluates an event, the text comment is optional.
- Given text comments are provided, they must be displayed chronologically on the Organizer's profile.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F04a | The system shall maintain a distinct and separate "Event Hot Score" for users, which operates entirely independently from the standard TimeBank "Service Hot Score". | High | Isolated Score |
| FR-F04b | The system shall calculate the mathematical average of all submitted Event traits (from verified attendees) and apply it only to the Organizer's "Event Hot Score." No event evaluations shall impact the standard TimeBank Service Hot Score. | High | Calculation Isolation |
| FR-F04c | The system shall make text comments (reviews) optional for participants evaluating an Event Organizer. | Medium | Optional Comments |
| FR-F04d | The system shall display all submitted Event comments publicly on the Organizer's profile, chronologically attached to the specific Event's historical record, to foster community transparency. | Medium | Public Display |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Performance | Profile page loads must query and render chronological event comments in under 2 seconds. | High |

### Feature 5 - Event Cancellation & Penalties

**Description** This feature dictates the lifecycle of an Event prior to its start, establishing rules for when cancellations are permitted and enforcing community accountability through automated penalties and an appeal process.

**User Story** As a _participant_, I want _event organizers to be penalized for last-minute cancellations_ so that _my time is respected_, while as an _Organizer_, I want _the ability to appeal a penalty if I have a genuine emergency_.

**Acceptance Criteria**

- Given an event has 0 participants, it can be cancelled at any time without penalty.
- Given an event has participants, it can be cancelled >24 hours prior without penalty.
- Given an organizer cancels <24 hours prior with participants, a 30-day event creation ban is applied.
- Given a penalty is applied, the Organizer can submit an appeal to the Admin dashboard.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F05a | The system shall allow an Organizer to cancel an Event at any time without penalty if the number of verified RSVPs/participants is exactly zero. | High | Zero Participant |
| FR-F05b | The system shall allow an Organizer to cancel an Event without penalty if there is at least one registered participant AND the cancellation occurs strictly more than 24 hours before the scheduled start time. | High | Standard Cancellation |
| FR-F05c | The system shall allow an Organizer to cancel an Event within 24 hours of the scheduled start time (when participants are registered); however, the system shall automatically trigger a penalty. | High | Late Penalty |
| FR-F05d | Upon a late cancellation penalty being triggered, the system shall automatically revoke the Organizer's privileges to create new Events for a period of exactly one month (30 days). Standard Services (Offers/Needs) shall remain unaffected. | High | Penalty Enforcement |
| FR-F05e | The system shall provide a mechanism (e.g., a "Submit Appeal" button on the penalty notification) for the penalized Organizer to send an appeal ticket, including a written justification, directly to the platform's moderation queue. | Medium | Appeal Process |
| FR-F05f | The system shall provide Administrators with the interface and authority to review late cancellation appeals. Administrators possess the sole discretion to manually lift the 30-day Event creation ban if the reason is deemed valid. | High | Admin Override |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Reliability | The system must use UTC timestamps consistently to calculate the 24-hour cancellation window accurately. | High |

### Feature 6 - Evaluation Notification System

**Description** This feature leverages the WebSocket/Redis architecture (Django Channels) to deliver real-time and asynchronous notifications related to the evaluation lifecycle.

**User Story** As a _user_, I want to _be notified exactly when I can evaluate someone and when my own reputation scores are updated_ so that _I stay engaged with the platform and never miss a feedback window_.

**Acceptance Criteria**

- Given a service or event concludes, eligible users receive immediate prompts to evaluate.
- Given a user submits positive feedback, the recipient is alerted.
- Given a user submits strictly negative feedback, the system processes it silently without alerting the recipient.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F06a | The system shall immediately dispatch an in-app notification and email to all eligible participants the moment a Service Handshake is mutually confirmed or an Event is officially closed, prompting them to leave a review. | High | Unlock Prompt |
| FR-F06b | For standard Services, when User A evaluates User B, the system shall notify User B only if public/positive traits or a text comment were submitted. The system must silently process negative-only reviews without alerting the recipient. | High | Positive Alert |
| FR-F06c | The system shall notify an Event Organizer exactly once when their 48-hour Event feedback window closes and their aggregated Hot Score update has been calculated and applied to their profile. | Medium | Event Score Alert |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Performance | Real-time WebSocket notifications must be delivered within 500ms of the triggering event. | High |

### Feature 7 - Evaluation & Moderation Edge Cases

**Description** This feature defines system behavior when users act unpredictably or maliciously, providing safeguards against retaliation and cascading platform damage.

**User Story** As an _Admin_, I want _automated safeguards against cascading cancellations_, and as a _user_, I want _blind evaluations_ so that _I don't fear retaliation when leaving honest feedback_.

**Acceptance Criteria**

- Given an Organizer receives a 30-day ban, their other scheduled events are flagged for Admin review.
- Given User A reviews User B, User B cannot see the review until the 48-hour window closes or they review User A.

**Functional Requirements**

| **ID** | **Requirement** | **Priority** | **Notes** |
| --- | --- | --- | --- |
| FR-F07a | If an Event Organizer triggers a late cancellation penalty resulting in a 30-day ban, the system shall automatically flag any other upcoming events created by that Organizer for Administrator review, preventing a cascading series of late cancellations. | High | Cascading Ban |
| FR-F07b | For standard 1-to-1 Services, the system shall keep User A's submitted review completely hidden from User B until either User B submits their own review or the 48-hour window expires. This blind evaluation prevents revenge-rating. | High | Retaliation Prevention |

**Nonfunctional Requirements**

| **Type** | **Description** | **Priority** |
| --- | --- | --- |
| Security | API endpoints retrieving reviews must enforce the blind evaluation constraint on the backend before returning data. | High |


-------------------------------------------------------------------------------------------------------------------------------------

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
