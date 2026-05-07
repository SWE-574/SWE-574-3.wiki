# Software Requirements Specification (SRS)

This document is the single source of truth for platform requirements.
It uses a unified feature template and resolves prior conflicts and duplicates.

## Feature 1 - Login / Authentication

### Description
This feature provides secure access control, session management, and role-based authorization. It defines login, logout, registration, password reset, and route protection behavior for users and admins.

### User Story
> As a visitor or member, I want secure authentication and correct access boundaries so that I can safely use the platform features I am permitted to access.

### Acceptance Criteria
- Given valid credentials, the system shall create an authenticated session and redirect the user to their intended page.
- Given invalid credentials, the system shall show a generic authentication error.
- Given an expired session, the user shall be required to authenticate again.
- Given an unauthenticated user opens a protected route, the system shall redirect to login.
- Given a non-admin user opens an admin route, the system shall return a 403 page.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-01a | A user shall be able to log in with email and password. | High | Username login is not supported; email is the sole login identifier. |
| FR-01b | Upon successful login, the system shall create an authenticated session using JWT issued as HttpOnly cookies and redirect to the requested route or default landing page. | High | |
| FR-01c | A user shall be able to log out; the system shall invalidate the session and redirect to a public page. | High | |
| FR-01d | The system shall enforce route protection for authenticated and admin-only areas. | High | RBAC |
| FR-01e | The system shall support user registration with a unique email constraint. | High | |
| FR-01f | The system shall support password reset via expiring email token. | High | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-01a | Security | Passwords shall be hashed using industry-standard algorithms and never stored in plaintext. | High |
| NFR-01b | Security | Authentication responses shall not reveal whether the email is unknown or the password is incorrect. | High |
| NFR-01c | Performance | Login and logout operations shall complete within 2 seconds under normal load. | High |
| NFR-01d | Reliability | Session state shall persist across page refreshes until expiration or logout. | High |

---

## Feature 2 - User Profile

### Description
This feature allows users to manage their profile information and view public profile data. It includes self-dit operations, public profile visibility, and account status display.

### User Story
> As a member, I want to manage my profile and control what others can see so that I can represent myself accurately in the community.

### Acceptance Criteria
- Given a user opens their profile, the system shall show core identity and account data.
- Given valid input, profile edits shall persist and a success confirmation shall be shown.
- Given invalid input, the system shall reject the update and highlight errors.
- Given another user views a profile, only public fields shall be shown.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-02a | The system shall display username, avatar, join date, bio, and optional forum statistics in the self-profile view. | High | |
| FR-02b | A user shall be able to edit display name, bio, avatar, and contact preferences where supported. | High | |
| FR-02c | The system shall validate profile inputs before persisting updates. | High | |
| FR-02d | The public profile view shall hide sensitive fields such as email, role internals, and security metadata. | High | Privacy |
| FR-02e | The profile shall display account status and role badge where applicable. | Medium | |
| FR-02f | Admin users shall be able to modify user account status according to admin permissions. | High | Admin-only; role assignment is governed by FR-03d |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-02a | Security | Only the profile owner or authorized admins shall be able to modify profile data. | High |
| NFR-02b | Performance | Profile read and update operations shall complete within 2 seconds under normal load. | High |
| NFR-02c | Usability | Profile forms shall be responsive and accessible on desktop and mobile. | Medium |

---

## Feature 3 - Admin Panel (Backoffice)

### Description
This feature provides moderation and governance tools for platform operators. It includes dashboard metrics, user administration, content moderation, reporting, and audit logs.

### User Story
> As an admin, I want centralized governance tools so that I can manage users and content safely and transparently.

### Acceptance Criteria
- Given an admin opens the panel, key system metrics shall be visible.
- Given a non-admin attempts access, the system shall deny access with 403.
- Given moderation actions are performed, they shall be logged with actor and timestamp.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-03a | The admin dashboard shall show total users, active users, forum post count, and open report count. | High | |
| FR-03b | Admins shall be able to search users and view full user profiles. | High | |
| FR-03c | Admins shall be able to suspend or reactivate user accounts with explicit confirmation for destructive actions. | High | |
| FR-03d | Admins shall be able to assign roles according to policy constraints. | High | |
| FR-03e | Admins shall be able to remove, restore, lock, and pin content where applicable. | High | Moderation |
| FR-03f | The system shall keep an immutable audit log for admin actions including actor ID, action, target entity, timestamp, and optional reason. | High | Audit |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-03a | Security | Admin endpoints shall require admin authorization on the backend regardless of client state. | High |
| NFR-03b | Reliability | Audit logs shall be append-only and retained according to policy. | High |

---

## Feature 4 - Forum / Community Module

### Description
This feature enables structured community discussions with posting, comments, reporting, and moderation capabilities.

### User Story
> As a community member, I want to create and discuss posts so that I can exchange ideas and collaborate with others.

### Acceptance Criteria
- Given a visitor opens forum pages, they shall be able to read public content.
- Given an authenticated user, they shall be able to create posts and comments.
- Given content is reported, admins shall be able to review and act.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-04a | Users shall be able to browse posts with category filters and sorting by newest or most active. | High | |
| FR-04b | Authenticated users shall be able to create posts with title and body. | High | |
| FR-04c | Authenticated users shall be able to add comments to posts. | High | |
| FR-04d | Users shall be able to edit or soft-delete their own posts and comments according to policy. | High | |
| FR-04e | Users shall be able to report posts and comments with reason and optional text. | High | |
| FR-04f | Admins shall be able to remove or restore content and lock threads. | High | |
| FR-04g | The system shall preserve author traceability; if a user is deleted, legacy content shall show a placeholder identity. | Medium | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-04a | Performance | Post and comment operations shall complete within 2 seconds under normal load. | High |
| NFR-04b | Security | Only authenticated users shall create or modify forum content. | High |
| NFR-04c | Reliability | Forum read operations shall support loading, empty, and error states consistently. | Medium |

---

## Feature 5 - Create Offer

### Description
This feature allows members to publish services they can provide. Offers can be one-to-one or group-based, support media upload, and remain manageable through edit and cancel actions.

### User Story
> As a member with a skill to share, I want to publish and later edit my offer so that people can find accurate and up-to-date service information.

### Acceptance Criteria
- Given required fields are valid, an offer shall be published to the feed.
- Given required fields are missing, creation shall fail with clear validation errors.
- Given an offer owner edits an offer while applications or interest records exist and no completed exchange exists yet, the edit shall be allowed.
- Given applications or interest records exist, all affected applicants shall be notified after a successful offer edit.
- Given at least one approved session reaches COMPLETED state, further offer edits shall be blocked.
- Given active PENDING or ACCEPTED exchanges exist, cancellation shall be blocked.
- Given a group offer reaches capacity, it shall be hidden from public discovery.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-05a | A registered user shall be able to create an offer with title, description, category, duration, and location type (in-person or remote). | High | |
| FR-05b | A registered user shall be able to upload one or more images for an offer. | Medium | |
| FR-05c | A registered user shall be able to configure group offers by setting participant quota greater than 1. | High | Group |
| FR-05d | The system shall enforce required fields and reject invalid payloads with field-level errors. | High | Validation |
| FR-05e | The owner shall be able to edit their own offer while the listing is active, including cases where related applications or interest records exist, until the first exchange reaches APPROVED state. | High | Service editing |
| FR-05f | When an offer edit is saved and related applicants exist, the system shall notify affected applicants in-app in real time with a summary of changed fields. | High | Notification |
| FR-05g | The owner shall be able to cancel their own offer only when there are no PENDING or ACCEPTED exchanges. | High | |
| FR-05h | The system shall require a confirmation step before cancellation. | Medium | |
| FR-05i | For one-to-one offers, at most one exchange shall be in ACCEPTED state at a time. | High | 1-to-1 |
| FR-05j | For group offers, up to person_count exchanges shall be in ACCEPTED state concurrently. | High | Group |
| FR-05k | A group offer shall be hidden from public discovery when accepted plus completed participants reach person_count. | High | Visibility |
| FR-05l | Offer edits shall remain subject to owner-only authorization and existing event-only timing locks where applicable. | High | Authorization |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-05a | Performance | Offer creation and update shall be reflected in feed views within 2 seconds under normal load. | High |
| NFR-05b | Security | Only authenticated users shall create, edit, or cancel offers. | High |
| NFR-05c | Usability | Offer forms shall be responsive and accessible on desktop and mobile. | Medium |
| NFR-05d | Reliability | Concurrent edits shall not cause silent data loss; the API shall return conflict-aware errors where needed. | High |

---

## Feature 6 - Create Request

### Description
This feature allows members to publish requests for help. Time hours are reserved at request creation, and the request owner can edit or cancel based on exchange state constraints.

### User Story
> As a member who needs help, I want to create and edit my request before acceptance so that I can keep my request accurate and fair.

### Acceptance Criteria
- Given valid input and sufficient hours, a request shall be published.
- Given insufficient hours, creation shall be blocked with a clear message.
- Given a request owner edits a request while applications or interest records exist and no completed exchange exists yet, the edit shall be allowed.
- Given applications or interest records exist, all affected applicants shall be notified after a successful request edit.
- Given at least one approved session reaches COMPLETED state, further request edits shall be blocked.
- Given request cancellation before any exchange is initiated, reserved hours shall be returned immediately.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-06a | A registered user shall be able to create a request with title, description, category, expected duration, and location type. | High | |
| FR-06b | A registered user shall be able to upload one or more images for a request. | Medium | |
| FR-06c | Before request creation, the system shall verify available hours are greater than or equal to request duration. | High | Time Share |
| FR-06d | Upon request creation, the system shall reserve hours equal to request duration from the requester's available balance. | High | Time Share |
| FR-06e | The owner shall be able to edit their own request while the listing is active, including cases where related applications or interest records exist, until the first exchange reaches APPROVED state. | High | Service editing |
| FR-06f | When a request edit is saved and related applicants exist, the system shall notify affected applicants in-app in real time with a summary of changed fields. | High | Notification |
| FR-06g | A user shall be able to respond to a request, creating a PENDING exchange where the responder becomes provider. | High | |
| FR-06h | The owner shall be able to cancel their own request only if no exchange has been initiated. | High | |
| FR-06i | Upon valid request cancellation, reserved hours shall be returned to available balance immediately. | High | Time Share |
| FR-06j | Requests shall be discoverable in the public feed subject to visibility rules. | High | |
| FR-06k | The system shall reject empty required fields with field-level validation errors. | High | Validation |
| FR-06l | Request edits shall remain subject to owner-only authorization and existing event-only timing locks where applicable. | High | Authorization |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-06a | Performance | Request create, update, and cancel operations shall complete within 2 seconds under normal load. | High |
| NFR-06b | Security | Only authenticated users shall create, edit, or cancel requests. | High |
| NFR-06c | Usability | Request forms shall be responsive and accessible on desktop and mobile. | Medium |

---

## Feature 7 - Time Share

### Description
This feature defines the hour economy for service exchanges. It manages available and blocked balances, hour transfer rules, and transaction history.

### User Story
> As a member, I want transparent hour accounting so that I understand my available and reserved balances at all times.

### Acceptance Criteria
- Given a new user registration, a Time Share with initial balance shall be created.
- Given exchange initiation or request creation, hours shall be blocked according to rules.
- Given completion or cancellation, hours shall be transferred, burned, or returned correctly.
- Given a user opens Time Share history, all hour movements shall be visible.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-07a | The system shall create a Time Share with initial available balance of 3 hours for each new user. | High | |
| FR-07b | The system shall maintain separate values for available hours and blocked hours. | High | |
| FR-07c | The system shall reserve hours when required by request creation or exchange initiation rules. | High | |
| FR-07d | Upon completed one-to-one exchanges, reserved hours shall transfer from requester to provider. | High | |
| FR-07e | For group offers, only the first completion shall transfer hours to provider; subsequent completions shall burn participant-reserved hours. | High | Group |
| FR-07f | Upon cancellation before completion, reserved hours shall be returned to requester's available balance. | High | |
| FR-07g | The system shall persist each movement as a Time Share transaction record with type, amount, actor, timestamp, and related entity reference. | High | Ledger |
| FR-07h | Users shall be able to view full Time Share transaction history. | High | |
| FR-07i | Time Share operations shall be atomic; partial hour updates shall not be committed. | High | Consistency |
| FR-07j | The system shall prevent duplicate hour deductions during concurrent operations on the same requester balance. | High | Concurrency |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-07a | Performance | Hour operations shall complete within 1 second under normal load. | High |
| NFR-07b | Security | Only authorized users shall read or mutate their own Time Share state. | High |
| NFR-07c | Reliability | Ledger writes and balance updates shall be transactionally consistent. | High |

---

## Feature 8 - Transaction Mechanics

### Description
This feature defines the exchange state machine and transition rules across offer-initiated and request-initiated flows. Valid primary states are PENDING, ACCEPTED, COMPLETED, and CANCELLED.

### User Story
> As an exchange participant, I want deterministic state transitions so that both sides have a predictable and fair process.

### Acceptance Criteria
- Given an offer-initiated exchange, hours shall be reserved when exchange is created in PENDING.
- Given a request-initiated exchange, no additional reservation shall occur at response time.
- Given requester approval of submitted details, state shall move to ACCEPTED.
- Given completion proof rules are satisfied, state shall move to COMPLETED.
- Given cancellation in PENDING, either party may cancel and hours shall return.
- Given cancellation in ACCEPTED, mutual consent shall be required.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-08a | When a requester expresses interest in an offer, the system shall create the exchange in PENDING and reserve hours equal to offer duration. | High | Offer-initiated |
| FR-08b | When a provider responds to a request, the system shall create the exchange in PENDING without additional reservation because hours were reserved at request creation. | High | Request-initiated |
| FR-08c | While PENDING, the provider shall be able to submit service details: exact location or meeting link, date/time, and final duration. | High | |
| FR-08d | While PENDING, the requester shall be able to approve, request changes, or decline provider-submitted details. | High | |
| FR-08e | Approve action shall transition exchange to ACCEPTED and notify both parties in real time. | High | |
| FR-08f | Decline action shall transition exchange to CANCELLED and return reserved hours to requester immediately. | High | |
| FR-08g | For in-person ACCEPTED exchanges, requester QR scan of provider code shall trigger COMPLETED when proximity and validity checks pass. | High | In-person |
| FR-08h | For remote ACCEPTED exchanges, COMPLETED shall require independent completion confirmations from both parties. | High | Remote |
| FR-08i | Upon COMPLETED in one-to-one flow, reserved hours shall transfer from requester to provider. | High | |
| FR-08j | Upon COMPLETED in group-offer flow, first completion transfers hours to provider and subsequent participant completions burn reserved hours. | High | Group |
| FR-08k | Either party shall be able to cancel unilaterally while exchange state is PENDING. | High | |
| FR-08l | In ACCEPTED state, cancellation shall require explicit consent from both parties before transition to CANCELLED. | High | |
| FR-08m | The system shall emit real-time WebSocket notifications for all state transitions. | High | Real-time |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-08a | Performance | State transitions shall propagate to both parties within 2 seconds under normal load. | High |
| NFR-08b | Security | Only exchange parties shall execute state-changing actions for that exchange. | High |
| NFR-08c | Reliability | The system shall prevent race conditions for simultaneous competing transition requests. | High |

---

## Feature 9 - Handshake Mechanics

### Description
This feature defines the interaction protocol that wraps transaction state transitions. It clarifies ownership of decisions and fallback completion behavior.

### User Story
> As an exchange participant, I want a clear handshake process so that service terms, acceptance, and completion are unambiguous.

### Acceptance Criteria
- Given exchange is PENDING, provider shall submit concrete service details.
- Given requester reviews details, they shall be able to approve, request changes, or decline.
- Given in-person accepted flow, QR scan shall complete the exchange.
- Given QR failure, listing owner shall be able to trigger manual completion fallback requiring requester confirmation.
- Given remote accepted flow, dual confirmation shall be required.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-09a | While exchange is PENDING, provider shall submit location or meeting link, date/time, and final duration for requester review. | High | |
| FR-09b | Only requester shall be able to approve, request changes, or decline provider-submitted details. | High | Authority |
| FR-09c | Request changes action shall keep exchange in PENDING and allow provider resubmission. | High | |
| FR-09d | For in-person ACCEPTED exchanges, provider shall generate a unique QR code tied to the exchange. | High | In-person |
| FR-09e | QR codes shall expire immediately after successful use, cancellation, or scheduled session end. | High | In-person |
| FR-09f | For remote ACCEPTED exchanges, both parties shall confirm completion; first confirmation shall place exchange in awaiting-second-confirmation sub-state. | High | Remote |
| FR-09g | The system shall provide a manual completion fallback action for listing owners when in-person QR scan is not possible. | High | Fallback |
| FR-09h | Manual completion fallback shall send a requester confirmation prompt; COMPLETED transition shall occur only after requester confirms. | High | Fallback |
| FR-09i | For group offers, each participant handshake shall run independently and provider shall have a consolidated progress view. | High | Group |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-09a | Usability | The current required actor and action shall be explicit in handshake UI at each state. | High |
| NFR-09b | Usability | Manual completion fallback shall include a secondary confirmation to prevent accidental triggering. | High |
| NFR-09c | Performance | Handshake updates shall render without full page refresh. | High |

---

## Feature 10 - Chat Mechanics

### Description
This feature provides real-time messaging for exchange coordination. It includes private one-to-one chat and group chat behavior for group offers.

### User Story
> As a participant, I want immediate messaging during exchanges so that I can coordinate details quickly and reliably.

### Acceptance Criteria
- Given exchange is created in PENDING, private chat shall open automatically.
- Given group offer participant reaches ACCEPTED, they shall be added to group chat.
- Given exchange closes, chat history shall remain accessible.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-10a | Upon exchange creation in PENDING, the system shall open a private requester-provider chat thread automatically. | High | Private |
| FR-10b | The system shall auto-send and persist an opening message on behalf of requester when the private thread is created; this opening message shall be emitted to authorized chat members via the private chat WebSocket channel in the same flow. | High | Private |
| FR-10c | Private chat threads shall remain accessible after COMPLETED or CANCELLED states. | High | Private |
| FR-10d |For group offers:
(a) for One-Time schedules, a group chat thread shall exist at offer level;
(b) for Recurrent schedules, group chat shall be session-scoped per occurrence (session_id/scheduled occurrence).
Only participants whose exchanges are ACCEPTED for the relevant scope (offer/session) shall be members. | High | Group |
| FR-10e | Group offer participants shall retain independent private threads with provider; participants shall not access each other's private threads. | High | Security |
| FR-10f | All chat messages (including system auto-opening messages and user-sent messages) shall be delivered in real time through WebSocket transport to authorized members of the corresponding private/group channel. | High | Both |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-10a | Performance | Chat messages shall be delivered within 1 second under normal load. | High |
| NFR-10b | Security | Chat history shall survive reconnects and temporary network interruptions.  | High |
| NFR-10c | Reliability | Chat history shall survive reconnects and temporary network interruptions. | High |

---

## Feature 11 - Create Event

### Description
This feature allows members to organize events without any hour exchange. Event participation follows lifecycle states JOINED, CHECK-IN, ATTENDED, COMPLETED, and NO-SHOW.

### User Story
> As an organizer, I want to create and manage events with attendance verification so that participants can coordinate and accountability is preserved.

### Acceptance Criteria
- Given valid event input, event shall be published to public feed.
- Given event has quota, participation shall close when quota is reached.
- Given event start time is more than 24 hours away, the organizer shall be able to edit event details.
- Given check-in window opens, event edit operations shall be locked.
- Given organizer cancels event, participants shall receive cancellation reason.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-11a | A registered user shall be able to create an event with title, description, date/time, location, duration, and category. | High | |
| FR-11b | Organizer shall be able to define optional participant quota; if absent, event is unlimited. | High | |
| FR-11c | Events shall not reserve, transfer, or burn time hours. | High | Economy isolation |
| FR-11d | Users shall be able to join events, moving status to JOINED while capacity permits. | High | |
| FR-11e | Event check-in window shall open exactly 24 hours before start time and close at start time. | High | Lifecycle |
| FR-11f | Organizer shall be blocked from editing event content once check-in window opens. | High | Edit lock |
| FR-11g | Organizer shall generate event QR code for attendance verification during event runtime. | High | Attendance |
| FR-11h | CHECK-IN participants scanning valid QR in allowed window shall transition to ATTENDED. | High | Attendance |
| FR-11i | Organizer shall be able to manually mark CHECK-IN participants as ATTENDED as fallback when QR scanning fails. | High | Manual override |
| FR-11j | Organizer shall be able to mark event as COMPLETED; ATTENDED participants shall transition to COMPLETED, and any remaining CHECK-IN participants shall be swept to NO-SHOW (see FR-15d). | High | Lifecycle |
| FR-11k | Participant cancellation shall be allowed only before check-in window opens. | High | |
| FR-11l | Organizer event cancellation shall require reason input and notify JOINED and CHECK-IN participants. | High | |
| FR-11m | Cancelled events shall be removed from public discovery feeds. | High | Visibility |
| FR-11n | Organizer shall be able to edit event content only before the check-in window opens (more than 24 hours before start time). | High | Edit window |
| FR-11o | When event details are edited and the event has JOINED or CHECK-IN participants, the system shall notify all such participants through in-app real-time notifications with a summary of changed fields. | High | Notification |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-11a | Performance | Event create and update operations shall complete within 2 seconds under normal load. | High |
| NFR-11b | Security | Only authenticated users shall create, join, or manage event participation. | High |
| NFR-11c | Usability | Event creation and management views shall be responsive and accessible on desktop and mobile. | Medium |

---

## Feature 12 - View Events

### Description
This feature allows visitors and members to browse and search public events with filters and quota visibility.

### User Story
> As a user, I want to discover events by relevance and availability so that I can quickly decide which events to join.

### Acceptance Criteria
- Given event feed opens, only active non-cancelled events shall be listed.
- Given filters or search terms are applied, results shall update accordingly.
- Given anonymous user attempts join action, system shall redirect to login.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-12a | Authenticated and anonymous users shall be able to view public event feed. | High | |
| FR-12b | Event cards shall display title, organizer, date/time, category, location type, and participant count. | High | |
| FR-12c | Users shall be able to filter events by category, date range, and location. | Medium | |
| FR-12d | Users shall be able to search event title and description. | Medium | |
| FR-12e | Quota-limited events shall display current occupancy as joined versus capacity. | Medium | |
| FR-12f | Anonymous users attempting join action shall be redirected to login. | High | |
| FR-12g | Cancelled events shall not appear in browse results. | High | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-12a | Performance | Event feed rendering shall complete within 2 seconds under normal load. | High |
| NFR-12b | Performance | Event search queries shall return within 1 second for up to 10,000 events. | High |
| NFR-12c | Security | Anonymous users shall have read-only access and no join permissions. | High |

---

## Feature 13 - View Offer / Request Details

### Description
This feature defines full detail-page behavior for offers and requests, including owner and non-owner views, action controls, discussion, and privacy-preserving location disclosure.

### User Story
> As a viewer or owner, I want context-appropriate detail views and actions so that I can either act on listings or manage incoming interest efficiently.

### Acceptance Criteria
- Given any detail page open, full listing details and poster profile card shall be shown.
- Given authenticated non-owner and valid listing state, action button shall allow exchange initiation.
- Given owner view, action button shall be replaced by Interests panel with participant statuses.
- Given in-person listing and status below ACCEPTED, precise location shall stay hidden with 500m blur.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-13a | The detail page shall show listing title, description, duration, schedule, location type, capacity, tags, and creation timestamp. | High | |
| FR-13b | The detail page shall show poster profile summary with display name, karma, and member-since date. | High | |
| FR-13c | For offer pages, authenticated non-owners shall see Express Interest action when listing is active and capacity is available. | High | Offer |
| FR-13d | For request pages, authenticated non-owners shall see Respond action when no exchange has been initiated by them for that listing. | High | Request |
| FR-13e | Triggering detail-page action shall create a PENDING exchange and open the private chat thread. | High | |
| FR-13f | Anonymous users shall not see action buttons and shall be redirected to login on protected interactions. | High | |
| FR-13g | Owner view shall show Interests panel with interested users and their exchange statuses. | High | Owner |
| FR-13h | Each Interests panel row shall show user summary and current exchange state and link to public profile. | High | Owner |
| FR-13i | Offer action visibility shall be blocked when accepted plus completed count reaches capacity; PENDING shall not consume capacity. | High | Capacity rule |
| FR-13j | The detail page shall include a public discussion tab; only authenticated users shall post comments. | Medium | |
| FR-13k | For in-person listings, public and pre-ACCEPTED views shall show only a 500m privacy blur area and shall not expose precise address or coordinates. | High | Privacy |
| FR-13l | Precise in-person location or meeting link shall be disclosed only to parties with ACCEPTED exchange or accepted event participation status. | High | Privacy |
| FR-13m | Interests panel shall include manual Mark as Complete fallback for eligible ACCEPTED in-person exchanges. | High | Fallback |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-13a | Performance | Detail page shall load within 2 seconds under normal load. | High |
| NFR-13b | Security | Interests panel data shall be visible only to listing owner and authorized admins. | High |
| NFR-13c | Security | Precise location data shall never be transmitted to clients below ACCEPTED status. | High |
| NFR-13d | Usability | Detail layouts shall be responsive and accessible on desktop and mobile. | Medium |

---

## Feature 14 - Service Evaluation (Offers and Requests)

### Description
This feature defines bilateral post-transaction evaluation for service exchanges after confirmed completion.

### User Story
> As a participant in a completed service exchange, I want to provide structured feedback so that reputation reflects real interaction quality.

### Acceptance Criteria
- Given exchange becomes COMPLETED, both participants shall be eligible to evaluate each other.
- Given feedback window is open, users shall submit trait selection and optional text.
- Given window closes, submissions shall be locked.
- Negative traits shall affect scoring but remain private.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-14a | Evaluation module shall unlock for both provider and requester only after exchange reaches COMPLETED state. | High | Trigger |
| FR-14b | Users shall select one or more predefined traits from positive and negative categories when submitting service evaluation. | High | |
| FR-14c | Negative trait selections shall be stored for score calculation but shall not be publicly displayed on profiles. | High | Privacy |
| FR-14d | Service receiver and provider shall be able to submit optional text review comments. | Medium | Optional comment |
| FR-14e | Submitted service evaluations shall attach to the related completed exchange and remain auditable. | High | Traceability |
| FR-14f | Users shall be able to attach up to 3 photos (JPG, PNG, GIF, or WebP; max 10 MB each) to a review comment during or after trait submission, within the open evaluation window. | Medium | Photo attachment |
| FR-14g | Review photos shall be stored in object storage and displayed as thumbnails on the service detail page; clicking a thumbnail shall open a full-screen lightbox viewer. | Medium | Photo display |


### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-14a | Security | Only users party to a completed exchange shall submit evaluations for that exchange. | High |
| NFR-14b | Reliability | Evaluation submissions shall be idempotent per user per exchange. | High |
| NFR-14c | Usability | Evaluation forms shall clearly indicate mandatory and optional inputs. | Medium |
| NFR-14d | Usability | Photo upload errors shall not block evaluation submission; the system shall save the evaluation and notify the user of the upload failure separately. | Medium |

---

## Feature 15 - Event Evaluation

### Description
This feature defines post-vent organizer evaluation by verified attendees and protects fairness through attendance-gated access.

### User Story
> As an attendee, I want to evaluate event quality after verified attendance so that organizers are ranked based on real participation.

### Acceptance Criteria
- Given participant status is ATTENDED or COMPLETED, event evaluation shall be available.
- Given participant status is JOINED, CHECK-IN, or NO-SHOW, event evaluation shall be blocked.
- Given event completion, organizer score aggregation shall use attendee submissions only.
- Event comments shall be optional and publicly visible when submitted.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-15a | Event evaluation access shall be restricted to participants with ATTENDED or COMPLETED participation status. | High | Eligibility |
| FR-15b | Users in JOINED, CHECK-IN, or NO-SHOW status shall be blocked from submitting event evaluations. | High | Eligibility |
| FR-15c | Organizer manual attendance override from CHECK-IN to ATTENDED shall be supported as fallback when QR verification fails. | High | Fallback |
| FR-15d | When organizer marks event COMPLETED, remaining CHECK-IN participants shall be transitioned to NO-SHOW automatically. | High | Lifecycle |
| FR-15e | Event evaluation comments shall be optional and, when provided, publicly visible on organizer profile under event history. | Medium | Transparency |
| FR-15f | Event trait submissions shall affect only Event Hot Score and shall not affect Service Hot Score. | High | Score isolation |
| FR-15g | Attendees shall be able to attach up to 3 photos to an event evaluation comment, subject to the same constraints as FR-14f. | Medium | Photo attachment |
| FR-15h | Event evaluation reviews shall be visible immediately after submission and shall not be suppressed by blind-review rules, as the organizer does not submit a reciprocal evaluation. | High | Visibility |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-15a | Security | Event evaluations shall be accepted only from verified eligible participants. | High |
| NFR-15b | Reliability | Attendance status transitions shall be atomic and auditable. | High |
| NFR-15c | Usability | Event evaluation UI shall explain why ineligible users are blocked. | Medium |

---

## Feature 16 - Evaluation Window Rules

### Description
This feature defines strict timing rules for evaluation submission and publication across both service and event contexts.

### User Story
> As a platform participant, I want consistent review windows so that reputation updates are fair and predictable.

### Acceptance Criteria
- Given service or event completion, a 48-hour feedback window shall open immediately.
- Given 48 hours pass, evaluation submission shall be locked permanently.
- Given one side submits and the other does not, submitted feedback shall still publish at window close.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-16a | The system shall open a 48-hour feedback window immediately after service exchange COMPLETED state or event COMPLETED state. | High | Strict window |
| FR-16b | Evaluation submission shall be rejected after window expiration for the related entity. | High | Lock |
| FR-16c | Submitted evaluations shall be finalized and published at window close, not before. | High | Publish timing |
| FR-16d | Non-reciprocal submissions shall be allowed; if only one party submits, that submission shall still be processed and published at window close. | High | Asymmetric |
| FR-16e | Score recalculation jobs for Users' Karma shall execute at evaluation window close using finalized submissions. | High | Batch update |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-16a | Reliability | Window close and score processing shall be exactly-once per exchange or event. | High |
| NFR-16b | Performance | Window close processing shall complete within 5 minutes of scheduled close time under normal load. | High |
| NFR-16c | Security | Expired-window submissions shall be blocked on backend even if client attempts bypass. | High |

---

## Feature 17 - Ranking and Hot Score

### Description
This feature defines the ranking pipeline for service and event listings. Service and event scores are calculated by distinct formulas that share three building blocks (Quality, Activity, CapacityMultiplier) but use different inputs so an event with no completed-hours history is not penalised against a long-running service. The pipeline runs in three phases: candidate filtering, Hot Score scoring, and a probabilistic re-rank that mixes exploration candidates into a small share of feed requests so newcomers, under-shown providers, and stale-recurring listings remain discoverable.

### User Story
> As a user, I want ranking to represent both quality and relevance so that trustworthy and useful listings are easier to discover.
> As a user, I want the discovery feed to surface relevant and trustworthy listings fairly, including new providers and people in my network - so that the platform remains diverse and useful over time.

### Acceptance Criteria
- Service and event scores shall be calculated with separate formulas.
- Event scoring shall not use event duration as a denominator variable.
- Scores shall update after evaluation window closure.
- Capacity urgency and stale-flag logic shall influence listing ranking.
- Given a discovery feed request, the configured share of requests shall include one exploration listing drawn from cold-start, under-shown, or stale-recurring providers.
- Given the same reputation inputs, a provider with more total interactions shall rank higher than one with fewer.
- Given a search query, services from users the requester has transacted with shall appear higher.
- Given a discovery feed response, distance values shall be rounded to 500m unless a handshake is accepted.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-17a | The system shall maintain separate score variables: Service Hot Score and Event Hot Score. | High | Isolation |
| FR-17b | Service Hot Score shall be calculated as `Score_service = Quality × Activity × CapacityMultiplier × NewcomerBoost`, where `Quality = WilsonLowerBound(positive_rep, positive_rep + negative_rep)` with z = 1.96, `Activity = log2(2 + HoursExchanged) + 0.5 × log2(2 + comment_count)`, `CapacityMultiplier = 1.5×` for an Event or group Offer (`max_participants > 1`) at 75-99% capacity and 1.0× otherwise, and `NewcomerBoost = 1.2×` when the listing owner's account is younger than 30 days. | High | Service formula (v2.1, 2026-05). NewcomerBoost is applied probabilistically per `RANKING_NEWCOMER_BOOST_PROBABILITY` (default 0.2); CapacityMultiplier per `RANKING_CAPACITY_BOOST_PROBABILITY` (default 0.5). |
| FR-17c | Event Hot Score shall be calculated as `Score_event = log2(2 + RSVPs_last_7d) × OrganiserQuality × CapacityMultiplier`, where `OrganiserQuality` is the Wilson lower bound on Event-only reputation for the organiser and `RSVPs_last_7d` counts handshakes in `accepted | checked_in | attended` created in the last seven days. | High | Event formula (v2b). Velocity-based, scoped to event reputation only. |
| FR-17d | Event duration shall not be used as a denominator input for Event Hot Score. | High | Conflict resolution |
| FR-17e | Listings at or above 75 percent capacity and below 100 percent capacity shall receive urgency multiplier 1.5 in ranking; full listings shall not be boosted. The multiplier applies to Events and group Offers only. Solo Offers and Needs (`max_participants ≤ 1`) shall never receive this multiplier. | High | Filling-the-gap |
| FR-17f | Recurring listings whose completed-handshake count over the last 7 days is less than or equal to the prior 7-day count shall be flagged `is_stale_recurring`. The flag does not decay `hot_score`; it routes the listing into the Phase 3 exploration bucket (FR-17i). The flag shall be re-evaluated at most once every 7 days per service. | Medium | Replaces the earlier 10% weekly decay. |
| FR-17g | Search ranking shall weight title match above tags above description above social proximity in default ordering. | High | Search weight |
| FR-17h | Score recalculations shall execute after Feature 16 window closure and update profile aggregates. | High | Processing |
| FR-17i | After Hot Score ordering, with probability `RANKING_EXPLORATION_RATE` (default 0.20) per request, the slot at index `RANKING_EXPLORATION_INDEX` (default 5) shall be replaced by a candidate drawn uniformly from three buckets: cold-start providers (fewer than `RANKING_COLDSTART_THRESHOLD` lifetime completed handshakes, default 5), under-shown high-quality providers (`Quality ≥ RANKING_UNDERSHOWN_QUALITY_THRESHOLD` (default 0.4) with no completion in the last `RANKING_UNDERSHOWN_STALE_DAYS` (default 14) days), and stale-recurring listings flagged per FR-17f. The coin flip is per request, not per session. | High | Three-bucket exploration; replaces the earlier 80/20 wording. |
| FR-17j | Service Hot Score numerators shall use the Wilson Score lower-bound confidence interval instead of raw positive reputation counts. | High | Prevents low-volume users from outranking high-volume providers; z=1.96. Codified in FR-17b. |
| FR-17k | The system shall compute a social neighbour set for authenticated users (up to 2 hops via completed handshakes) and apply a 0.5 weight boost to search results from users in that set. | Medium | Anonymous users receive boost of 0; result cached per user with configurable TTL. |
| FR-17l | Distance values in discovery feed responses shall be rounded to the nearest 500m for services where no accepted handshake exists between the requester and the provider. | High | Real PostGIS distance still used internally for ranking and proximity filtering. |
| FR-17m | For authenticated viewers, the discovery feed shall add a personalisation term on top of `hot_score`, composed of: (a) tag overlap (Jaccard with viewer skills, including parent QID), (b) follow affinity (1.0 first-degree, 0.5 second-degree), (c) k-anonymous co-occurrence with completed handshakes (minimum 3 viewers), (d) recency penalty (exponential decay). Weights are Django settings (`RANKING_PERSONALIZATION_*`). Anonymous viewers shall receive `hot_score` only. | High | For-You feed; implemented in `ranking_personalized.py`. |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-17a | Performance | Ranking queries shall return sorted results within 1 second under normal load. | High |
| NFR-17b | Reliability | Formula execution shall be deterministic for identical inputs except where stochastic boosts (capacity, newcomer) and the per-request exploration coin flip apply. | High |
| NFR-17c | Transparency | Score inputs and update timestamps shall be auditable for support and moderation use. | Medium |
| NFR-17d | Fairness | The exploration bucket shall be configurable without a code deploy; the exploration rate, index, and bucket thresholds shall be Django settings. | High |
| NFR-17e | Privacy | Provider exact coordinates shall never be derivable from repeated feed distance queries prior to handshake acceptance. | High |
| NFR-17f | Performance | Social neighbour graph lookup shall complete within 200ms for a user with up to 500 transaction partners; result shall be cached. | Medium |
| NFR-17g | Auditability | Every `hot_score` recalculation shall be recorded in `ScoreAuditLog` with all factor values (Quality, Activity, capacity flag, newcomer flag, final score) and the formula version, retained for 30 days. The admin debug dashboard shall read this log when `PlatformSetting.ranking_debug_enabled` is true. | High | Implements NFR-17c at production-grade. |

---

## Feature 18 - Event Cancellation and Penalties

### Description
This feature defines cancellation rules, accountability, and abuse prevention for event organizers and participants.

### User Story
> As a participant and organizer, I want clear cancellation rules and consequences so that planning risk is reduced and fairness is maintained.

### Acceptance Criteria
- Given event has zero participants, organizer shall cancel without penalty at any time before completion.
- Given event has participants and cancellation occurs more than 24 hours before start, cancellation shall be penalty-free.
- Given event has participants and cancellation occurs within 24 hours, cancellation shall be allowed but penalty shall apply.
- Given user accumulates three NO-SHOW entries in rolling 90 days, quota-limited join access shall be suspended for 14 days.
- Given an admin opens penalty management, the system shall provide a dedicated penalty-events list that includes reason, active start, active end, and status.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-18a | Organizer shall be able to cancel event without penalty when participant count is zero and event is not COMPLETED. | High | |
| FR-18b | Organizer shall be able to cancel event without penalty when participant count is greater than zero and cancellation occurs more than 24 hours before start time. | High | |
| FR-18c | Organizer shall be able to cancel event within 24 hours before start time; system shall apply late-cancellation penalty automatically. | High | Allowed-with-penalty |
| FR-18d | Late-cancellation penalty shall disable organizer's ability to create new events for 30 days while not affecting offer or request features. | High | Event-only ban |
| FR-18e | Users with three NO-SHOW statuses in a rolling 90-day window shall be prevented from joining quota-limited events for 14 days. | High | No-show penalty |
| FR-18f | The system shall record penalty events with reason and active period and expose them to admins through a dedicated penalty-events listing contract. | High | Admin visibility; explicit fields: reason, active_from, active_until, is_active |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-18a | Reliability | Penalty rules shall evaluate consistently using server time and timezone-aware timestamps. | High |
| NFR-18b | Security | Penalty application and removal shall be backend-nforced and not client-overridable. | High |
| NFR-18c | Usability | Users under penalty shall see explicit reason and end date in UI. | Medium |

---

## Feature 19 - Discovery, Search, and Ranking Interface

### Description
This feature defines discovery interface structure, resilience, curation tools, location privacy behavior, and social recommendation rules.

### User Story
> As a user, I want a discoverable and resilient home experience so that I can quickly find relevant offers, requests, events, and discussions.

### Acceptance Criteria
- Given homepage opens, marketplace, community, and discussions tabs shall be available.
- Given the user is offline, recently fetched feeds and the cached user profile shall remain readable; all write operations shall return a clear offline error.
- Given an authorized platform operator pins or showcases content, featured placements shall reflect curation priorities.
- Given location-based discovery, default radius and privacy constraints shall be enforced.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-19a | The platform shall provide a dedicated event discovery page where users can browse, filter, and search Event-type listings independently of offers and needs. | High | IA |
| FR-19b | Mobile client shall cache the authenticated user snapshot and recently fetched feeds (Home, Messages, Service Detail) so they remain readable when offline. All write operations shall be blocked offline with a clear error. | High | Offline (read-only). Implemented in `mobile-client/src/cache/offlineCache.ts`. |
| FR-19c | Authorized platform operators (moderator role with different levels) shall be able to pin or showcase selected events in featured sections from admin interfaces. | High | Curation |
| FR-19d | Discovery feeds shall prioritize listings within 10 km of user location by default. | High | Proximity |
| FR-19e | Users shall be able to follow other users; followed-user activity shall receive feed boost. | Medium | Social |
| FR-19f | Search ranking shall use weighted matching in this order: title, tag semantics, social proximity. | High | Weighted search |
| FR-19g | Recommendation engine shall support graph-based signals such as friend-of-friend and shared interaction history. | Medium | Graph |
| FR-19h | In-person listing maps shall apply 500m blur until ACCEPTED status and then reveal precise coordinates to authorized participants only. | High | Privacy |
| FR-19i | Attendance verification for events shall be by single-use, time-bound QR token (`EventQRToken`) or by a 6-character attendance-code fallback. GPS proximity is not enforced. | High | QR + manual code; matches `EventHandshakeService.checkin()`. |
| FR-19j | Authorized platform operators shall be able to pin forum topics to the top of their category feed from the admin interface. | High | Already implemented; formalises existing behaviour in ForumTopic.is_pinned |
| FR-19k | The system shall support an optional sub-moderator role; when enabled via configuration, moderator-role users shall be able to pin events and forum topics and shall have their actions recorded in the audit log. | Medium | Resolves FR-19c ambiguity; not yet implemented |
| FR-19l | Event check-in shall only be available within a configurable window before the event start time; the default window is 24 hours. | High | Already implemented in EventHandshakeService.checkin(); formalises the lockdown window |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-19a | Performance | Initial discovery feed shall load within 2 seconds under normal load. | High |
| NFR-19b | Reliability | Offline cache shall gracefully recover and resync when connectivity returns. | High |
| NFR-19c | Security | Precise geolocation data shall be access-controlled and encrypted in transit. | High |
| NFR-19d | Security | QR tokens issued for event check-in shall be single-use and shall expire at event start time. | High |
| NFR-19e | Privacy | The check-in endpoint shall accept only the QR token or attendance code. No participant GPS is requested or stored at check-in. | High |
---

## Glossary

| Category | Term | Definition |
|---|---|---|
| **Core Entities** | Offer | A service listing published by a member describing a skill or help they can provide to others. May be one-to-one or group-based. |
| **Core Entities** | Request (Want) | A listing published by a member describing help they need from others. Time hours equal to the expected duration are reserved from the requester's balance at creation. |
| **Core Entities** | Event | A community gathering organized by a member. Events do not involve any hour exchange and follow their own participation lifecycle. |
| **Core Entities** | Service | The general term for an offer or request listing that involves skill or time exchange through the Time Share economy. |
| **Core Entities** | Listing | A published offer, request, or event visible in the discovery feed. |
| **Core Entities** | Group offer | An offer configured with a participant quota greater than 1, allowing multiple simultaneous accepted exchanges. |
| **Core Entities** | One-to-one offer | A standard offer restricted to a single ACCEPTED exchange at any given time. |
| **Participants & Roles** | Member | An authenticated registered user of the platform. |
| **Participants & Roles** | Provider | The user delivering a service in an exchange (the offer owner, or the user responding to a request). |
| **Participants & Roles** | Requester | The user seeking a service and responsible for the hour transfer upon exchange completion. |
| **Participants & Roles** | Organizer | The user who creates and manages an event, including attendance verification and lifecycle transitions. |
| **Participants & Roles** | Participant | A user who has joined an event. |
| **Participants & Roles** | Admin | A platform operator role with elevated permissions granting access to the admin panel, user management, content moderation, and audit logs. |
| **Participants & Roles** | Moderator | Optional platform operator role. When enabled, moderator permissions shall be explicitly defined by RBAC policy; otherwise moderation duties are performed by admins. |
| **Participants & Roles** | RBAC (Role-Based Access Control) | The authorization model ensuring users can only access features and data permitted by their assigned role. |
| **Exchange & Handshake** | Exchange | A bilateral service interaction between a provider and a requester, progressing through defined states from PENDING to COMPLETED or CANCELLED. |
| **Exchange & Handshake** | Handshake | The structured protocol governing service detail submission, requester review, and completion confirmation between exchange parties. Covers remote (dual-confirmation) flows. |
| **Exchange & Handshake** | Active exchange | An exchange currently in PENDING or ACCEPTED state. |
| **Exchange & Handshake** | Transaction | A recorded hour movement in the Time Share ledger, linked to an exchange event. |
| **Exchange States** | PENDING | Initial exchange state, created when a requester expresses interest in an offer or a provider responds to a request. Provider submits service details; requester reviews them. |
| **Exchange States** | ACCEPTED | Exchange state entered after the requester approves the provider-submitted service details. Precise location or meeting link becomes visible to both parties. |
| **Exchange States** | COMPLETED | Terminal positive state reached after completion proof is verified (QR scan, dual confirmation, or manual override). Triggers hour transfer and opens the evaluation window. |
| **Exchange States** | CANCELLED | Terminal negative state triggered by either party cancellation according to the rules defined per exchange state and context. |
| **Event Participation States** | JOINED | A user who has confirmed their intention to attend a future event. Cancellation rights remain active before the check-in window opens. |
| **Event Participation States** | CHECK-IN | Participation state active during the 24-hour window before an event's start time when the check-in window is open and QR scanning is enabled. |
| **Event Participation States** | ATTENDED | Participation state assigned after a successful QR scan or manual attendance override during event runtime. |
| **Event Participation States** | NO-SHOW | Participation state automatically assigned to CHECK-IN participants who are not marked ATTENDED when the organizer closes the event. |
| **Event Participation States** | COMPLETED (event) | Final participation state for verified attendees after the organizer marks the event as complete. Unlocks the event evaluation window. |
| **Time Share & Hours** | Time Share | The platform's hour-exchange system that tracks, reserves, transfers, and burns hours between members as part of service exchanges. |
| **Time Share & Hours** | Time hour | The unit of exchange on the platform. One time hour represents one hour of real-world service. |
| **Time Share & Hours** | Initial balance | Every new user receives 3 time hours upon registration. |
| **Time Share & Hours** | Available hours | The spendable portion of a user's Time Share balance, not currently reserved by any pending transaction. |
| **Time Share & Hours** | Blocked / Reserved hours | Hours set aside when a request is created or an offer-initiated exchange begins. Not available for other use until the transaction concludes (via completion, cancellation, or return). |
| **Time Share & Hours** | Hour transfer | The movement of reserved hours from requester to provider upon exchange COMPLETED in a one-to-one flow. |
| **Time Share & Hours** | Hour burn | Destruction of reserved hours in group-offer flows for participants completing after the first, preventing unlimited hour accumulation by the provider. |
| **Time Share & Hours** | Hour return | Restoration of reserved hours to a requester's available balance upon valid cancellation before completion. |
| **Evaluation & Reputation** | Evaluation | A structured post-transaction feedback submission consisting of trait selections and an optional text comment, submitted within the 48-hour evaluation window. |
| **Evaluation & Reputation** | Service evaluation | An evaluation submitted by either party after a service exchange reaches COMPLETED state. Affects Service Hot Score. |
| **Evaluation & Reputation** | Event evaluation | An evaluation submitted by verified attendees (ATTENDED or COMPLETED status) about an event organizer. Affects Event Hot Score. |
| **Evaluation & Reputation** | Evaluation window | The immutable 48-hour submission period that opens immediately after a service exchange or event reaches COMPLETED state. Submissions are permanently locked after expiry. |
| **Evaluation & Reputation** | Eligible evaluator (service) | The provider or requester of a COMPLETED exchange. |
| **Evaluation & Reputation** | Eligible evaluator (event) | A participant with ATTENDED or COMPLETED participation status. |
| **Evaluation & Reputation** | Trait | A predefined feedback attribute (positive or negative) selected during evaluation. Positive traits are publicly visible on profiles; negative traits are stored privately for score calculation only. |
| **Evaluation & Reputation** | Service Hot Score | A composite reputation score for service exchanges, calculated as `Quality × Activity × CapacityMultiplier × NewcomerBoost`. See FR-17b for full definitions. |
| **Evaluation & Reputation** | Event Hot Score | A composite reputation score for events, calculated as `log2(2 + RSVPs_last_7d) × OrganiserQuality × CapacityMultiplier`. Velocity-based; event duration is intentionally excluded. See FR-17c. |
| **Evaluation & Reputation** | Karma | A public aggregate reputation indicator derived from evaluation scores, displayed on user profiles. |
| **Evaluation & Reputation** | Ranking decay | A 10% weekly penalty applied to recurring listings lacking recent attendance or completion growth, preventing stale content from dominating discovery feeds. |
| **Evaluation & Reputation** | Urgency multiplier | A 1.5× ranking boost applied to listings that have reached 75%-99% of their participant capacity, surfacing nearly-full listings to interested users. |
| **Attendance & Verification** | QR code | A unique per-exchange or per-event code generated by the provider or organizer for attendance or completion verification. Expires immediately after successful use, cancellation, or scheduled session end. |
| **Attendance & Verification** | Check-in window | The 24-hour period before an event's start time during which participants transition to CHECK-IN status and QR scanning is active. Event edits are locked once this window opens. |
| **Attendance & Verification** | Manual override / Fallback | An organizer or listing owner action to mark participants as ATTENDED (or mark an exchange as complete) when QR verification is not possible. Requires secondary confirmation to prevent accidental use. |
| **Location & Privacy** | In-person listing | An offer, request, or event that takes place at a physical location requiring geolocation disclosure. |
| **Location & Privacy** | Remote listing | An offer or request conducted online, with a meeting link disclosed upon ACCEPTED status. |
| **Location & Privacy** | Privacy blur | A map-level coarse location disclosure showing only an approximate 500 m radius area, applied to in-person listings visible to the public or parties below ACCEPTED status. Precise coordinates are never transmitted to unauthorized clients. |
| **Location & Privacy** | Precise location | The exact address or coordinates of an in-person meeting, disclosed only to parties whose exchange has reached ACCEPTED state, or to participants with accepted event participation. |
| **Penalties** | Late-cancellation penalty | A 30-day suspension of event creation rights, applied automatically when an organizer cancels an event that has participants within 24 hours of the scheduled start time. |
| **Penalties** | No-show penalty | A 14-day suspension from joining quota-limited events, triggered automatically when a participant accumulates three NO-SHOW statuses within a rolling 90-day window. |
| **Discovery & Chat** | Discovery feed | The home-page listing surface showing offers, requests, and events ranked by Hot Score, proximity, and moderator curation. |
| **Discovery & Chat** | Social proximity | A search and ranking signal derived from followed-user relationships and shared interaction history, boosting content from a user's social graph. |
| **Discovery & Chat** | Private chat thread | A one-to-one real-time messaging channel opened automatically between provider and requester when an exchange enters PENDING state. |
| **Discovery & Chat** | Group chat thread | A shared real-time messaging channel at the offer level, open to all participants whose exchanges are in ACCEPTED state. |
| **Discovery & Chat** | WebSocket | The real-time transport protocol used for chat message delivery and exchange state change notifications. |

# Feature 20 - Follow System

## Description

This feature enables users to follow and unfollow other users, view follower and following lists, and optionally receive updates from followed users. It supports social interaction and user discovery within the platform.

## User Story

As a user, I want to follow other users so that I can keep track of their activities and stay connected within the community.

## Acceptance Criteria

- Given a user views another user's profile, the system shall allow them to follow or unfollow that user.
- Given a user follows another user, the system shall update the follower and following counts accordingly.
- Given a user unfollows a user, the system shall update the follower and following counts accordingly.
- Given a user opens their profile, the system shall display follower and following lists.
- Given a user tries to follow the same user twice, the system shall prevent duplicate follow relationships.
- Given a user tries to follow themselves, the system shall prevent this action.

---

## Functional Requirements

| ID      | Requirement                                                                 | Priority | Notes |
|--------|-----------------------------------------------------------------------------|----------|------|
| FR-20a | A user shall be able to follow another user.                                 | High     |      |
| FR-20b | A user shall be able to unfollow a previously followed user.                 | High     |      |
| FR-20c | The system shall maintain follower and following relationships.              | High     |      |
| FR-20d | The system shall display follower and following counts on user profiles.     | Medium   |      |
| FR-20e | The system shall allow users to view lists of followers and following users. | Medium   |      |
| FR-20f | The system shall prevent duplicate follow relationships.                     | High     | Data integrity |
| FR-20g | The system shall prevent users from following themselves.                    | High     | Validation |
| FR-20h | The system shall update follower and following counts after a successful follow action. | Medium | UX consistency |
| FR-20i | The system shall update follower and following counts after a successful unfollow action. | Medium | UX consistency |

---

## Nonfunctional Requirements

| ID       | Type        | Description                                                                 | Priority |
|---------|------------|-----------------------------------------------------------------------------|----------|
| NFR-20a | Performance | Follow and unfollow operations shall complete within 2 seconds under normal load. | High     |
| NFR-20b | Consistency | Follower and following counts shall remain consistent across all views.      | High     |
| NFR-20c | Security    | Users shall only be able to manage their own follow and unfollow actions.    | High     |
| NFR-20d | Usability   | Follow and unfollow actions shall be easily accessible from profile views.   | Medium   |

---

## Feature 21 - Badges and Achievements

### Description
Members earn badges by hitting deterministic milestones in the platform - completing a first service, accumulating positive traits, hitting tenure markers. Badges are visible on the public profile, drive a separate `karma_score`, and let members highlight up to two earned badges as their identity on the feed.

### User Story
> As a member, I want recognition for my contributions so that other users can quickly see what I am known for and trust me before transacting.

### Acceptance Criteria
- Given a user meets the unlock rule for a badge, the system shall award the badge once and record the timestamp.
- Given a hidden badge has not been earned, the system shall not surface it on the profile or in the badge progress endpoint.
- Given a user has earned at least one badge, they shall be able to feature up to two on their profile.
- Given a re-evaluation of badge progress runs, no previously earned badge shall be revoked.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-21a | The system shall maintain a fixed catalogue of achievement badges (`first-service`, `10-offers`, `kindness-hero`, `super-helper`, `punctual-pro`, `community-voice`, `time-giver-bronze`, `trusted-member`, `perfect-record`, `top-rated`) with deterministic unlock rules. | High | See `backend/api/badge_utils.py`. |
| FR-21b | The system shall award tenure badges and karma at 3, 6, and 9 months and at 1, 2, and 3+ years from registration. | High | Auto-evaluated. |
| FR-21c | A user may feature up to two earned badges on their profile via `User.featured_badges`; the system shall reject attempts to feature unowned or duplicate badges. | High | Validated in `User.clean()`. |
| FR-21d | Hidden badges (`perfect-record`, `top-rated`) shall remain invisible until earned and shall then become visible on the profile and in `GET /api/users/<id>/badge-progress/`. | High | Privacy-by-default for hidden achievements. |
| FR-21e | Badge progress for a user shall be retrievable via `GET /api/users/<id>/badge-progress/`, returning the list of earned badges and progress towards unearned ones. | High | |
| FR-21f | Awarding a badge shall increment the recipient's `karma_score` by the badge's karma value as defined in the catalogue. | High | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-21a | Reliability | Badge evaluation shall be deterministic and idempotent - repeated evaluation cannot revoke an earned badge. | High |
| NFR-21b | Performance | Badge progress endpoint shall return within 1 second under normal load. | High |

---

## Feature 22 - Notifications and Preferences

### Description
The platform produces in-app notifications for state changes that affect a user (handshake transitions, new chat messages, evaluations, follows, admin actions, reports). Users choose which categories to receive and may disable push delivery without losing their per-category settings. Push delivery to mobile devices uses Expo.

### User Story
> As a member, I want fine-grained control over what reaches me - and a single switch to mute push entirely on a noisy day - so that the platform stays useful without becoming intrusive.

### Acceptance Criteria
- Given a user-affecting event occurs, a `Notification` row shall be created with a stable type drawn from a fixed enumeration.
- Given a user opens their notifications, they shall be able to mark notifications read individually or in bulk.
- Given a user disables a notification category, the system shall not deliver in-product or push notifications of that category to them.
- Given a user disables the master push toggle, the system shall stop delivering push notifications regardless of category settings; in-app notifications shall continue.
- Given a user logs out on a device, the device's push token shall be deactivated.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-22a | The system shall create a `Notification` row whenever an event affects a user, with a stable `type` drawn from a fixed enumeration including `handshake_request`, `handshake_accepted`, `handshake_denied`, `handshake_cancellation_requested`, `handshake_cancellation_rejected`, `handshake_cancelled`, `service_updated`, `chat_message`, `service_reminder`, `service_confirmation`, `positive_rep`, `admin_warning`, `dispute_resolved`, `user_followed`, `new_report`, `report_received`, `report_resolved`, `report_dismissed`. | High | Stable enum so clients can localise. |
| FR-22b | Users shall be able to mark notifications read individually or in bulk; an unread-count endpoint shall expose the current unread total. | High | |
| FR-22c | Per-category opt-out and a master push toggle shall live in `User.notification_preferences` (JSON map). The default shall be all categories on with push enabled. | High | Disabling the master push toggle does not clear per-category settings. |
| FR-22d | Push delivery to mobile clients shall use Expo via the `DevicePushToken` model. Tokens shall be registered when the client authenticates and deregistered when the client logs out. | High | |
| FR-22e | An anonymous user without a registered device shall not receive any push notifications, regardless of their saved preferences. | High | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-22a | Performance | A notification row shall be persisted within 2 seconds of the source event under normal load. | High |
| NFR-22b | Security | Push tokens shall be scoped per user and platform; logging out shall invalidate the active row. | High |
| NFR-22c | Reliability | Push delivery failures (token rejected, device unreachable) shall not block the in-app notification from being created. | High |

---

## Feature 23 - Profile Media

### Description
A profile may carry richer media than just an avatar: a banner image, a short video introduction (uploaded or linked), and up to five portfolio images. All media uploads share the same allowed formats and size limits as evaluation photos.

### User Story
> As a member, I want to show what I do - not just my name and a pixelated photo - so that other users can decide whether to engage me before reading every word.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-23a | A profile may include avatar, banner, video introduction (URL or uploaded file), and up to five portfolio images stored in `User.portfolio_images`. | High | |
| FR-23b | Media uploads shall accept JPG, PNG, GIF, and WebP formats, each capped at 10 MB. | High | Same as evaluation photos (FR-14f). |
| FR-23c | Public viewers shall see only public profile fields; private metadata (email, role internals, security flags) shall never leave the server. | High | |
| FR-23d | Removing a portfolio image shall be reversible only by re-uploading; the system shall not retain a hidden trash bin of removed media. | Medium | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-23a | Performance | Profile media GET shall return within 2 seconds under normal load. | High |
| NFR-23b | Security | Media files shall be served from object storage (MinIO/S3) with access constraints matching the requesting user's role. | High |

---

## Feature 24 - Account Lockout

### Description
After a small number of consecutive failed login attempts, the system locks the account for a fixed window. The lock is enforced server-side and cannot be lifted by client retries; legitimate users recover via a successful login (which clears the counter) or by waiting the window out.

### User Story
> As a security-conscious user, I want my account to lock automatically after repeated failed login attempts so that brute-force attacks have a hard ceiling.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-24a | After 5 consecutive failed login attempts on a user account, the system shall set `User.locked_until` to a configured cooldown in the future and reject subsequent login attempts during that window with the same generic auth error. | High | Counter and lock window enforced server-side. |
| FR-24b | A successful login shall reset `User.failed_login_attempts` to zero. | High | |
| FR-24c | The auth response while locked shall not reveal whether the account is locked or simply has the wrong credentials. | High | Avoids enumeration. |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-24a | Security | Lockout state shall be persisted on the user record and never relied on from client state. | High |

---

## Feature 25 - Saved Services

### Description
Members may bookmark any service for later, privately. Saves do not affect ranking and the listing owner is not notified.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-25a | Authenticated users shall be able to save and unsave any service. Saves shall be private to the user, shall not affect ranking, and shall not notify the owner. | High | `SavedService` model. |
| FR-25b | Duplicate saves shall be rejected by a uniqueness constraint on `(user, service)`; unsaving a non-saved service shall be a no-op. | High | |
| FR-25c | The list of a user's saved services shall be retrievable via the saved-services endpoint and shall be ordered by most recently saved first. | High | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-25a | Privacy | Saves shall be visible only to the user who created them; admins shall have no special access to saved-service lists. | High |

---

## Feature 26 - Endorsements (deferred)

### Description
Endorsements let one user publicly vouch for another's listing. The `Endorsement` data model is in place but the surfacing UI and ranking integration are deferred.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-26a | The system shall persist `Endorsement` records linking an endorser, a recipient, and an optional service. The model is in place; rendering and ranking integration are deferred to a future release. | Medium | Tracked under the broader ranking redesign. |

---

## Feature 27 - Ranking Audit and Debug

### Description
Every Hot Score recalculation appends an audit row capturing the inputs, factors, and final score. An admin debug dashboard reads this log when explicitly enabled, providing a transparent view into why a listing ranks where it does.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-27a | Every `hot_score` recalculation shall append a `ScoreAuditLog` row containing every factor value (Quality, Activity, capacity flag, newcomer flag, final score), the formula version, and the formula kind (`Service` / `Event`). | High | |
| FR-27b | `ScoreAuditLog` rows shall be retained for 30 days, then pruned by the daily score-update job. | High | |
| FR-27c | The admin ranking-debug endpoint shall be enabled or disabled at runtime via the `PlatformSetting.ranking_debug_enabled` singleton; when disabled, the endpoint shall return 404 even to admins. | High | Doubles as a kill switch for the debug surface. |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-27a | Privacy | Audit log access shall be limited to admin and super-admin roles. | High |

---

## Feature 28 - Mobile Client Specifics

### Description
The mobile client (Expo / React Native) carries platform-specific behaviour the web client does not: token-on-querystring WebSocket auth, secure-store credential storage, platform-specific API URLs, a dedicated notification preferences screen, and offline read fallback. This section documents those differences so they are not lost in code.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-28a | WebSocket connections from mobile shall pass the access token as a `?token=` query parameter on the WebSocket URL. The web client shall continue to use cookie auth. | High | Cookies do not cross origins on mobile. |
| FR-28b | The mobile client shall store access and refresh tokens in `expo-secure-store`. AsyncStorage shall not be used for credentials. | High | Platform secure enclave. |
| FR-28c | Mobile API base URL shall be platform-specific: iOS simulator `http://localhost:8000/api`, Android emulator `http://10.0.2.2:8000/api`. The base URL shall be configured via `EXPO_PUBLIC_API_URL` and `mobile-client/app.config.ts`. | High | |
| FR-28d | The mobile client shall provide a dedicated Notification Preferences screen exposing the per-category toggles defined in FR-22c. The web client does not currently expose this UI. | High | |
| FR-28e | The mobile client shall capture device GPS (with foreground permission) to populate discovery filters and `exact_location` when proposing a handshake. GPS shall not be used for event check-in (see FR-19i). | High | |

### Nonfunctional Requirements

| ID | Type | Description | Priority |
|---|---|---|---|
| NFR-28a | Reliability | All write operations on mobile shall be blocked when the device is offline (raise `OfflineMutationError`). Reads shall fall back to the on-device cache (FR-19b). | High |
| NFR-28b | Privacy | GPS coordinates captured for discovery shall be sent to the backend only when the user submits a discovery request or handshake proposal; idle background tracking is prohibited. | High |
