# Software Requirements Specification (SRS)

This document is the single source of truth for platform requirements.
It uses a unified feature template and resolves prior conflicts and duplicates.

## Feature 1 - Login / Authentication

### Description
This feature provides secure access control, session management, and role-based authorization. It defines login, logout, optional registration and password reset, and route protection behavior for users and admins.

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
| FR-E01a | A user shall be able to log in with email or username and password. | High | |
| FR-E01b | Upon successful login, the system shall create an authenticated session using secure cookies or JWT and redirect to the requested route or default landing page. | High | |
| FR-E01c | A user shall be able to log out; the system shall invalidate the session and redirect to a public page. | High | |
| FR-E01d | The system shall enforce route protection for authenticated and admin-only areas. | High | RBAC |
| FR-E01e | The system shall support user registration with unique email and username constraints when registration is enabled. | Medium | Optional |
| FR-E01f | The system shall support password reset via expiring email token when password reset is enabled. | Medium | Optional |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Security | Passwords shall be hashed using industry-standard algorithms and never stored in plaintext. | High |
| Security | Authentication responses shall not reveal whether username or password was incorrect. | High |
| Performance | Login and logout operations shall complete within 2 seconds under normal load. | High |
| Reliability | Session state shall persist across page refreshes until expiration or logout. | High |

---

## Feature 2 - User Profile

### Description
This feature allows users to manage their profile information and view public profile data. It includes self-edit operations, public profile visibility, and account status display.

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
| FR-E02a | The system shall display username, avatar, join date, bio, and optional forum statistics in the self-profile view. | High | |
| FR-E02b | A user shall be able to edit display name, bio, avatar, and contact preferences where supported. | High | |
| FR-E02c | The system shall validate profile inputs before persisting updates. | High | |
| FR-E02d | The public profile view shall hide sensitive fields such as email, role internals, and security metadata. | High | Privacy |
| FR-E02e | The profile shall display account status and role badge where applicable. | Medium | |
| FR-E02f | Admin users shall be able to modify role or status according to admin permissions. | High | Admin-only |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Security | Only the profile owner or authorized admins shall be able to modify profile data. | High |
| Performance | Profile read and update operations shall complete within 2 seconds under normal load. | High |
| Usability | Profile forms shall be responsive and accessible on desktop and mobile. | Medium |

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
| FR-E03a | The admin dashboard shall show total users, active users, forum post count, and open report count. | High | |
| FR-E03b | Admins shall be able to search users and view full user profiles. | High | |
| FR-E03c | Admins shall be able to suspend or reactivate user accounts with explicit confirmation for destructive actions. | High | |
| FR-E03d | Admins shall be able to assign roles according to policy constraints. | High | |
| FR-E03e | Admins shall be able to remove, restore, lock, and pin content where applicable. | High | Moderation |
| FR-E03f | The system shall keep an immutable audit log for admin actions including actor ID, action, target entity, timestamp, and optional reason. | High | Audit |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Security | Admin endpoints shall require admin authorization on the backend regardless of client state. | High |
| Reliability | Audit logs shall be append-only and retained according to policy. | High |
| Performance | Admin searches and moderation actions shall respond within 2 seconds under normal load. | High |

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
| FR-E04a | Users shall be able to browse posts with category filters and sorting by newest or most active. | High | |
| FR-E04b | Authenticated users shall be able to create posts with title and body. | High | |
| FR-E04c | Authenticated users shall be able to add comments to posts. | High | |
| FR-E04d | Users shall be able to edit or soft-delete their own posts and comments according to policy. | High | |
| FR-E04e | Users shall be able to report posts and comments with reason and optional text. | High | |
| FR-E04f | Admins shall be able to remove or restore content and lock threads. | High | |
| FR-E04g | The system shall preserve author traceability; if a user is deleted, legacy content shall show a placeholder identity. | Medium | |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Post and comment operations shall complete within 2 seconds under normal load. | High |
| Security | Only authenticated users shall create or modify forum content. | High |
| Reliability | Forum read operations shall support loading, empty, and error states consistently. | Medium |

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
| FR-E05a | A registered user shall be able to create an offer with title, description, category, duration, and location type (in-person or remote). | High | |
| FR-E05b | A registered user shall be able to upload one or more images for an offer. | Medium | |
| FR-E05c | A registered user shall be able to configure group offers by setting participant quota greater than 1. | High | Group |
| FR-E05d | The system shall enforce required fields and reject invalid payloads with field-level errors. | High | Validation |
| FR-E05e | The owner shall be able to edit their own offer while the listing is active, including cases where related applications or interest records exist, until the first exchange reaches COMPLETED state. | High | Service editing |
| FR-E05f | When an offer edit is saved and related applicants exist, the system shall notify affected applicants in-app in real time with a summary of changed fields. | High | Notification |
| FR-E05g | The owner shall be able to cancel their own offer only when there are no PENDING or ACCEPTED exchanges. | High | |
| FR-E05h | The system shall require a confirmation step before cancellation. | Medium | |
| FR-E05i | For one-to-one offers, at most one exchange shall be in ACCEPTED state at a time. | High | 1-to-1 |
| FR-E05j | For group offers, up to person_count exchanges shall be in ACCEPTED state concurrently. | High | Group |
| FR-E05k | A group offer shall be hidden from public discovery when accepted plus completed participants reach person_count. | High | Visibility |
| FR-E05l | Offer edits shall remain subject to owner-only authorization and existing event-only timing locks where applicable. | High | Authorization |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Offer creation and update shall be reflected in feed views within 2 seconds under normal load. | High |
| Security | Only authenticated users shall create, edit, or cancel offers. | High |
| Usability | Offer forms shall be responsive and accessible on desktop and mobile. | Medium |
| Reliability | Concurrent edits shall not cause silent data loss; the API shall return conflict-aware errors where needed. | High |

---

## Feature 6 - Create Request

### Description
This feature allows members to publish requests for help. Time credits are reserved at request creation, and the request owner can edit or cancel based on exchange state constraints.

### User Story
> As a member who needs help, I want to create and edit my request before acceptance so that I can keep my request accurate and fair.

### Acceptance Criteria
- Given valid input and sufficient credits, a request shall be published.
- Given insufficient credits, creation shall be blocked with a clear message.
- Given a request owner edits a request while applications or interest records exist and no completed exchange exists yet, the edit shall be allowed.
- Given applications or interest records exist, all affected applicants shall be notified after a successful request edit.
- Given at least one approved session reaches COMPLETED state, further request edits shall be blocked.
- Given request cancellation before any exchange is initiated, reserved credits shall be returned immediately.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-E06a | A registered user shall be able to create a request with title, description, category, expected duration, and location type. | High | |
| FR-E06b | A registered user shall be able to upload one or more images for a request. | Medium | |
| FR-E06c | Before request creation, the system shall verify available credits are greater than or equal to request duration. | High | TimeBank |
| FR-E06d | Upon request creation, the system shall reserve credits equal to request duration from the requester's available balance. | High | TimeBank |
| FR-E06e | The owner shall be able to edit their own request while the listing is active, including cases where related applications or interest records exist, until the first exchange reaches COMPLETED state. | High | Service editing |
| FR-E06f | When a request edit is saved and related applicants exist, the system shall notify affected applicants in-app in real time with a summary of changed fields. | High | Notification |
| FR-E06g | A user shall be able to respond to a request, creating a PENDING exchange where the responder becomes provider. | High | |
| FR-E06h | The owner shall be able to cancel their own request only if no exchange has been initiated. | High | |
| FR-E06i | Upon valid request cancellation, reserved credits shall be returned to available balance immediately. | High | TimeBank |
| FR-E06j | Requests shall be discoverable in the public feed subject to visibility rules. | High | |
| FR-E06k | The system shall reject empty required fields with field-level validation errors. | High | Validation |
| FR-E06l | Request edits shall remain subject to owner-only authorization and existing event-only timing locks where applicable. | High | Authorization |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Request create, update, and cancel operations shall complete within 2 seconds under normal load. | High |
| Security | Only authenticated users shall create, edit, or cancel requests. | High |
| Usability | Request forms shall be responsive and accessible on desktop and mobile. | Medium |

---

## Feature 7 - TimeBank

### Description
This feature defines the credit economy for service exchanges. It manages available and blocked balances, credit transfer rules, and transaction history.

### User Story
> As a member, I want transparent credit accounting so that I understand my available and reserved balances at all times.

### Acceptance Criteria
- Given a new user registration, a TimeBank account with initial balance shall be created.
- Given exchange initiation or request creation, credits shall be blocked according to rules.
- Given completion or cancellation, credits shall be transferred, burned, or returned correctly.
- Given a user opens TimeBank history, all credit movements shall be visible.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-E07a | The system shall create a TimeBank account with initial available balance of 3 credits for each new user. | High | |
| FR-E07b | The system shall maintain separate values for available credits and blocked credits. | High | |
| FR-E07c | The system shall reserve credits when required by request creation or exchange initiation rules. | High | |
| FR-E07d | Upon completed one-to-one exchanges, reserved credits shall transfer from requester to provider. | High | |
| FR-E07e | For group offers, only the first completion shall transfer credits to provider; subsequent completions shall burn participant-reserved credits. | High | Group |
| FR-E07f | Upon cancellation before completion, reserved credits shall be returned to requester's available balance. | High | |
| FR-E07g | The system shall persist each movement as a TimeBank transaction record with type, amount, actor, timestamp, and related entity reference. | High | Ledger |
| FR-E07h | Users shall be able to view full TimeBank transaction history. | High | |
| FR-E07i | TimeBank operations shall be atomic; partial credit updates shall not be committed. | High | Consistency |
| FR-E07j | The system shall prevent duplicate credit deductions during concurrent operations on the same requester balance. | High | Concurrency |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Credit operations shall complete within 1 second under normal load. | High |
| Security | Only authorized users shall read or mutate their own TimeBank state. | High |
| Reliability | Ledger writes and balance updates shall be transactionally consistent. | High |

---

## Feature 8 - Transaction Mechanics

### Description
This feature defines the exchange state machine and transition rules across offer-initiated and request-initiated flows. Valid primary states are PENDING, ACCEPTED, COMPLETED, and CANCELLED.

### User Story
> As an exchange participant, I want deterministic state transitions so that both sides have a predictable and fair process.

### Acceptance Criteria
- Given an offer-initiated exchange, credits shall be reserved when exchange is created in PENDING.
- Given a request-initiated exchange, no additional reservation shall occur at response time.
- Given requester approval of submitted details, state shall move to ACCEPTED.
- Given completion proof rules are satisfied, state shall move to COMPLETED.
- Given cancellation in PENDING, either party may cancel and credits shall return.
- Given cancellation in ACCEPTED, mutual consent shall be required.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-E08a | When a requester expresses interest in an offer, the system shall create the exchange in PENDING and reserve credits equal to offer duration. | High | Offer-initiated |
| FR-E08b | When a provider responds to a request, the system shall create the exchange in PENDING without additional reservation because credits were reserved at request creation. | High | Request-initiated |
| FR-E08c | While PENDING, the provider shall be able to submit service details: exact location or meeting link, date/time, and final duration. | High | |
| FR-E08d | While PENDING, the requester shall be able to approve, request changes, or decline provider-submitted details. | High | |
| FR-E08e | Approve action shall transition exchange to ACCEPTED and notify both parties in real time. | High | |
| FR-E08f | Decline action shall transition exchange to CANCELLED and return reserved credits to requester immediately. | High | |
| FR-E08g | For in-person ACCEPTED exchanges, requester QR scan of provider code shall trigger COMPLETED when proximity and validity checks pass. | High | In-person |
| FR-E08h | For remote ACCEPTED exchanges, COMPLETED shall require independent completion confirmations from both parties. | High | Remote |
| FR-E08i | Upon COMPLETED in one-to-one flow, reserved credits shall transfer from requester to provider. | High | |
| FR-E08j | Upon COMPLETED in group-offer flow, first completion transfers credits to provider and subsequent participant completions burn reserved credits. | High | Group |
| FR-E08k | Either party shall be able to cancel unilaterally while exchange state is PENDING. | High | |
| FR-E08l | In ACCEPTED state, cancellation shall require explicit consent from both parties before transition to CANCELLED. | High | |
| FR-E08m | The system shall emit real-time WebSocket notifications for all state transitions. | High | Real-time |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | State transitions shall propagate to both parties within 2 seconds under normal load. | High |
| Security | Only exchange parties shall execute state-changing actions for that exchange. | High |
| Reliability | The system shall prevent race conditions for simultaneous competing transition requests. | High |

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
| FR-E09a | While exchange is PENDING, provider shall submit location or meeting link, date/time, and final duration for requester review. | High | |
| FR-E09b | Only requester shall be able to approve, request changes, or decline provider-submitted details. | High | Authority |
| FR-E09c | Request changes action shall keep exchange in PENDING and allow provider resubmission. | High | |
| FR-E09d | For in-person ACCEPTED exchanges, provider shall generate a unique QR code tied to the exchange. | High | In-person |
| FR-E09e | QR codes shall expire immediately after successful use, cancellation, or scheduled session end. | High | In-person |
| FR-E09f | For remote ACCEPTED exchanges, both parties shall confirm completion; first confirmation shall place exchange in awaiting-second-confirmation sub-state. | High | Remote |
| FR-E09g | The system shall provide a manual completion fallback action for listing owners when in-person QR scan is not possible. | High | Fallback |
| FR-E09h | Manual completion fallback shall send a requester confirmation prompt; COMPLETED transition shall occur only after requester confirms. | High | Fallback |
| FR-E09i | For group offers, each participant handshake shall run independently and provider shall have a consolidated progress view. | High | Group |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Usability | The current required actor and action shall be explicit in handshake UI at each state. | High |
| Usability | Manual completion fallback shall include a secondary confirmation to prevent accidental triggering. | High |
| Performance | Handshake updates shall render without full page refresh. | High |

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
| FR-E10a | Upon exchange creation in PENDING, the system shall open a private requester-provider chat thread automatically. | High | Private |
| FR-E10b | The system shall auto-send an opening message on behalf of requester when the private thread is created. | High | Private |
| FR-E10c | Private chat threads shall remain accessible after COMPLETED or CANCELLED states. | High | Private |
| FR-E10d | For group offers, a group chat thread shall exist at offer level; only participants whose exchanges are ACCEPTED shall be members. | High | Group |
| FR-E10e | Group offer participants shall retain independent private threads with provider; participants shall not access each other's private threads. | High | Security |
| FR-E10f | Chat messages shall be delivered in real time through WebSocket transport. | High | Both |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Chat messages shall be delivered within 1 second under normal load. | High |
| Security | Only authorized conversation members shall read or send messages in that thread. | High |
| Reliability | Chat history shall survive reconnects and temporary network interruptions. | High |

---

## Feature 11 - Create Event

### Description
This feature allows members to organize events without TimeBank credit exchange. Event participation follows lifecycle states JOINED, CHECK-IN, ATTENDED, COMPLETED, and NO-SHOW.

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
| FR-E11a | A registered user shall be able to create an event with title, description, date/time, location, duration, and category. | High | |
| FR-E11b | Organizer shall be able to define optional participant quota; if absent, event is unlimited. | High | |
| FR-E11c | Events shall not reserve, transfer, or burn TimeBank credits. | High | Economy isolation |
| FR-E11d | Users shall be able to join events, moving status to JOINED while capacity permits. | High | |
| FR-E11e | Event check-in window shall open exactly 24 hours before start time and close at start time. | High | Lifecycle |
| FR-E11f | Organizer shall be blocked from editing event content once check-in window opens. | High | Edit lock |
| FR-E11g | Organizer shall generate event QR code for attendance verification during event runtime. | High | Attendance |
| FR-E11h | CHECK-IN participants scanning valid QR in allowed window shall transition to ATTENDED. | High | Attendance |
| FR-E11i | Organizer shall be able to manually mark CHECK-IN participants as ATTENDED as fallback when QR scanning fails. | High | Manual override |
| FR-E11j | Organizer shall be able to mark event as COMPLETED; ATTENDED participants shall transition to COMPLETED. | High | Lifecycle |
| FR-E11k | Participant cancellation shall be allowed only before check-in window opens. | High | |
| FR-E11l | Organizer event cancellation shall require reason input and notify JOINED and CHECK-IN participants. | High | |
| FR-E11m | Cancelled events shall be removed from public discovery feeds. | High | Visibility |
| FR-E11n | Organizer shall be able to edit event content only before the check-in window opens (more than 24 hours before start time). | High | Edit window |
| FR-E11o | When event details are edited and the event has JOINED or CHECK-IN participants, the system shall notify all such participants through in-app real-time notifications with a summary of changed fields. | High | Notification |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Event create and update operations shall complete within 2 seconds under normal load. | High |
| Security | Only authenticated users shall create, join, or manage event participation. | High |
| Usability | Event creation and management views shall be responsive and accessible on desktop and mobile. | Medium |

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
| FR-E12a | Authenticated and anonymous users shall be able to view public event feed. | High | |
| FR-E12b | Event cards shall display title, organizer, date/time, category, location type, and participant count. | High | |
| FR-E12c | Users shall be able to filter events by category, date range, and location. | Medium | |
| FR-E12d | Users shall be able to search event title and description. | Medium | |
| FR-E12e | Quota-limited events shall display current occupancy as joined versus capacity. | Medium | |
| FR-E12f | Anonymous users attempting join action shall be redirected to login. | High | |
| FR-E12g | Cancelled events shall not appear in browse results. | High | |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Event feed rendering shall complete within 2 seconds under normal load. | High |
| Performance | Event search queries shall return within 1 second for up to 10,000 events. | High |
| Security | Anonymous users shall have read-only access and no join permissions. | High |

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
| FR-E13a | The detail page shall show listing title, description, duration, schedule, location type, capacity, tags, and creation timestamp. | High | |
| FR-E13b | The detail page shall show poster profile summary with display name, karma, and member-since date. | High | |
| FR-E13c | For offer pages, authenticated non-owners shall see Express Interest action when listing is active and capacity is available. | High | Offer |
| FR-E13d | For request pages, authenticated non-owners shall see Respond action when no exchange has been initiated by them for that listing. | High | Request |
| FR-E13e | Triggering detail-page action shall create a PENDING exchange and open the private chat thread. | High | |
| FR-E13f | Anonymous users shall not see action buttons and shall be redirected to login on protected interactions. | High | |
| FR-E13g | Owner view shall show Interests panel with interested users and their exchange statuses. | High | Owner |
| FR-E13h | Each Interests panel row shall show user summary and current exchange state and link to public profile. | High | Owner |
| FR-E13i | Offer action visibility shall be blocked when accepted plus completed count reaches capacity; PENDING shall not consume capacity. | High | Capacity rule |
| FR-E13j | The detail page shall include a public discussion tab; only authenticated users shall post comments. | Medium | |
| FR-E13k | For in-person listings, public and pre-ACCEPTED views shall show only a 500m privacy blur area and shall not expose precise address or coordinates. | High | Privacy |
| FR-E13l | Precise in-person location or meeting link shall be disclosed only to parties with ACCEPTED exchange or accepted event participation status. | High | Privacy |
| FR-E13m | Interests panel shall include manual Mark as Complete fallback for eligible ACCEPTED in-person exchanges. | High | Fallback |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Detail page shall load within 2 seconds under normal load. | High |
| Security | Interests panel data shall be visible only to listing owner and authorized admins. | High |
| Security | Precise location data shall never be transmitted to clients below ACCEPTED status. | High |
| Usability | Detail layouts shall be responsive and accessible on desktop and mobile. | Medium |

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
| FR-E14a | Evaluation module shall unlock for both provider and requester only after exchange reaches COMPLETED state. | High | Trigger |
| FR-E14b | Users shall select one or more predefined traits from positive and negative categories when submitting service evaluation. | High | |
| FR-E14c | Negative trait selections shall be stored for score calculation but shall not be publicly displayed on profiles. | High | Privacy |
| FR-E14d | Service receiver and provider shall be able to submit optional text review comments. | Medium | Optional comment |
| FR-E14e | Submitted service evaluations shall attach to the related completed exchange and remain auditable. | High | Traceability |
| FR-E14f | Service Hot Score shall be recalculated when evaluation window closes per Feature 16 and Feature 17 rules. | High | Score pipeline |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Security | Only users party to a completed exchange shall submit evaluations for that exchange. | High |
| Reliability | Evaluation submissions shall be idempotent per user per exchange. | High |
| Usability | Evaluation forms shall clearly indicate mandatory and optional inputs. | Medium |

---

## Feature 15 - Event Evaluation

### Description
This feature defines post-event organizer evaluation by verified attendees and protects fairness through attendance-gated access.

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
| FR-E15a | Event evaluation access shall be restricted to participants with ATTENDED or COMPLETED participation status. | High | Eligibility |
| FR-E15b | Users in JOINED, CHECK-IN, or NO-SHOW status shall be blocked from submitting event evaluations. | High | Eligibility |
| FR-E15c | Organizer manual attendance override from CHECK-IN to ATTENDED shall be supported as fallback when QR verification fails. | High | Fallback |
| FR-E15d | When organizer marks event COMPLETED, remaining CHECK-IN participants shall be transitioned to NO-SHOW automatically. | High | Lifecycle |
| FR-E15e | Event evaluation comments shall be optional and, when provided, publicly visible on organizer profile under event history. | Medium | Transparency |
| FR-E15f | Event trait submissions shall affect only Event Hot Score and shall not affect Service Hot Score. | High | Score isolation |
| FR-E15g | The system shall apply no-show penalty rules defined in Feature 18. | High | Penalty link |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Security | Event evaluations shall be accepted only from verified eligible participants. | High |
| Reliability | Attendance status transitions shall be atomic and auditable. | High |
| Usability | Event evaluation UI shall explain why ineligible users are blocked. | Medium |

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
| FR-E16a | The system shall open a 48-hour feedback window immediately after service exchange COMPLETED state or event COMPLETED state. | High | Strict window |
| FR-E16b | Evaluation submission shall be rejected after window expiration for the related entity. | High | Lock |
| FR-E16c | Submitted evaluations shall be finalized and published at window close, not before. | High | Publish timing |
| FR-E16d | Non-reciprocal submissions shall be allowed; if only one party submits, that submission shall still be processed and published at window close. | High | Asymmetric |
| FR-E16e | Score recalculation jobs for Service Hot Score and Event Hot Score shall execute at evaluation window close using finalized submissions. | High | Batch update |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Reliability | Window close and score processing shall be exactly-once per exchange or event. | High |
| Performance | Window close processing shall complete within 5 minutes of scheduled close time under normal load. | High |
| Security | Expired-window submissions shall be blocked on backend even if client attempts bypass. | High |

---

## Feature 17 - Ranking and Hot Score

### Description
This feature defines ranking and scoring formulas for service and event contexts. Service and event scores are explicitly separated to prevent long-event dilution and preserve fair comparability.

### User Story
> As a user, I want ranking to represent both quality and relevance so that trustworthy and useful listings are easier to discover.

### Acceptance Criteria
- Service and event scores shall be calculated with separate formulas.
- Event scoring shall not use event duration as a denominator variable.
- Scores shall update after evaluation window closure.
- Capacity urgency and recency logic shall influence listing ranking.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-E17a | The system shall maintain separate score variables: Service Hot Score and Event Hot Score. | High | Isolation |
| FR-E17b | Service Hot Score formula shall be: (PositiveRep - NegativeRep + CommentCount) / ((HoursExchanged + 2) ^ 1.5). | High | Service formula |
| FR-E17c | Event Hot Score formula shall be: (AvgPositiveTraits - AvgNegativeTraits + VerifiedParticipants) / ((1 + 2) ^ 1.5). | High | Event formula |
| FR-E17d | Event duration shall not be used as denominator input for Event Hot Score. | High | Conflict resolution |
| FR-E17e | Listings at or above 75 percent capacity and below full capacity shall receive urgency multiplier 1.5 in ranking. | High | Filling-the-gap |
| FR-E17f | Recurring listings lacking attendance or completion growth shall receive weekly 10 percent ranking decay to prevent stale dominance. | Medium | Recency |
| FR-E17g | Search ranking shall weight title match above tags and social proximity in default ordering. | High | Search weight |
| FR-E17h | Score recalculations shall execute after Feature 16 window closure and update profile aggregates. | High | Processing |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Ranking queries shall return sorted results within 1 second under normal load. | High |
| Reliability | Formula execution shall be deterministic for identical inputs. | High |
| Transparency | Score inputs and update timestamps shall be auditable for support and moderation use. | Medium |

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

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-E18a | Organizer shall be able to cancel event without penalty when participant count is zero and event is not COMPLETED. | High | |
| FR-E18b | Organizer shall be able to cancel event without penalty when participant count is greater than zero and cancellation occurs more than 24 hours before start time. | High | |
| FR-E18c | Organizer shall be able to cancel event within 24 hours before start time; system shall apply late-cancellation penalty automatically. | High | Allowed-with-penalty |
| FR-E18d | Late-cancellation penalty shall disable organizer's ability to create new events for 30 days while not affecting offer or request features. | High | Event-only ban |
| FR-E18e | Users with three NO-SHOW statuses in a rolling 90-day window shall be prevented from joining quota-limited events for 14 days. | High | No-show penalty |
| FR-E18f | The system shall record penalty events with reason and active period and expose them to admins. | High | Admin visibility |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Reliability | Penalty rules shall evaluate consistently using server time and timezone-aware timestamps. | High |
| Security | Penalty application and removal shall be backend-enforced and not client-overridable. | High |
| Usability | Users under penalty shall see explicit reason and end date in UI. | Medium |

---

## Feature 19 - Discovery, Search, and Ranking Interface

### Description
This feature defines discovery interface structure, resilience, curation tools, location privacy behavior, and social recommendation rules.

### User Story
> As a user, I want a discoverable and resilient home experience so that I can quickly find relevant offers, requests, events, and discussions.

### Acceptance Criteria
- Given homepage opens, marketplace, community, and discussions tabs shall be available.
- Given user is offline, active handshakes and joined events shall remain readable from cache.
- Given moderator pins content, featured placements shall reflect curation priorities.
- Given location-based discovery, default radius and privacy constraints shall be enforced.

### Functional Requirements

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| FR-E19a | Homepage shall provide three primary tabs: Marketplace, Community, and Discussions. | High | IA |
| FR-E19b | Mobile client shall cache active handshakes and joined events for offline access to essential details. | High | Offline |
| FR-E19c | Moderators shall be able to pin or showcase selected events in featured sections from admin interfaces. | High | Curation |
| FR-E19d | Discovery feeds shall prioritize listings within 10 km of user location by default. | High | Proximity |
| FR-E19e | Users shall be able to follow other users; followed-user activity shall receive feed boost. | Medium | Social |
| FR-E19f | Search ranking shall use weighted matching in this order: title, tag semantics, social proximity. | High | Weighted search |
| FR-E19g | Recommendation engine shall support graph-based signals such as friend-of-friend and shared interaction history. | Medium | Graph |
| FR-E19h | In-person listing maps shall apply 500m blur until ACCEPTED status and then reveal precise coordinates to authorized participants only. | High | Privacy |
| FR-E19i | Attendance verification for events shall require both valid QR scan and proximity check within 100m of event coordinates when GPS checks are enabled. | High | Dual-factor |

### Nonfunctional Requirements

| Type | Description | Priority |
|---|---|---|
| Performance | Initial discovery feed shall load within 2 seconds under normal load. | High |
| Reliability | Offline cache shall gracefully recover and resync when connectivity returns. | High |
| Security | Precise geolocation data shall be access-controlled and encrypted in transit. | High |

---

## Glossary

- Active exchange: an exchange in PENDING or ACCEPTED state.
- Eligible evaluator (service): provider or requester of a COMPLETED exchange.
- Eligible evaluator (event): participant with ATTENDED or COMPLETED status.
- Privacy blur: map-level coarse location disclosure at approximately 500m radius.
- Strict feedback window: immutable 48-hour submission period after completion trigger.

## Legacy Mapping Note

Legacy requirement identifiers from prior drafts (for example FR-AUTH-xx, FR-E23+, FR-EVT-xx, FR-RANK-xx, and FR-SEA-xx) are consolidated into this document's FR-E01 to FR-E19 scheme.
Implementation and test artifacts should reference only the new IDs from this version forward.
