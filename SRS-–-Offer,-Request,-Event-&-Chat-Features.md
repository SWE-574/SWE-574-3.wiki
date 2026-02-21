

---

## Feature 1 – Create Offer

### Description

This feature allows registered users to share a skill or service they can provide to others in the community. A user can describe what they are offering, how long it takes, where it can happen, and optionally add photos to make their listing more appealing. Listings can be set up for one person at a time or for a group. The listing appears on the public feed for others to discover and request.

### User Story

> As a *community member who has a skill to share or has time for do something to community*, I want to *post what I can offer — like guitar lessons, help to elderly people — along with photos and details about how it works* so that *people around me can find my listing and reach out*.

### Acceptance Criteria

- Given a community member fills in the required details and submits their listing, it appears on the public feed for others to see.
- Given missing required fields (title, description, or duration), the system shall display an error message and prevent submission.
- The member shall be able to edit or remove their own listing after publishing it, provided no exchanges are in ACCEPTED or later states.
- The member shall be able to cancel their own listing at any time, provided there are no active exchanges on it.
- Listings shall include timestamps for creation and last modification.
- Given a group listing, the system shall enforce slot limits and hide it once all slots are filled.

### Functional Requirements

| ID      | Requirement                                                                                                                                                   | Priority | Notes |
|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------|
| FR-E01a | A registered user shall be able to create an offer specifying title, description, category, duration in hours, and location type (in-person/remote).          | High     |       |
| FR-E01b | A registered user shall be able to upload one or more images to accompany their offer listing.                                                                | Medium   |       |
| FR-E01c | A registered user shall be able to create a group offer by setting a participant quota (person_count > 1).                                                    | High     |       |
| FR-E01d | For group offers, each participant shall have their own individual exchange record.                                                                            | High     |       |
| FR-E01e | For 1-to-1 offers, only one exchange can be in ACCEPTED state at a time.                                                                                      | High     |       |
| FR-E01f | For group offers, exchanges up to person_count can be in ACCEPTED state simultaneously.                                                                       | High     |       |
| FR-E01g | Once all slots are filled (ACCEPTED or COMPLETED), the offer shall be hidden from public discovery.                                                           | High     |       |
| FR-E01h | A registered user shall be able to cancel their own offer listing; cancellation shall only be permitted if there are no PENDING or ACCEPTED exchanges on it.  | High     |       |
| FR-E01i | The system shall require confirmation before cancelling an offer listing.                                                                                     | Medium   |       |
| FR-E01j | The system shall prevent editing of an offer listing if any associated exchange is in ACCEPTED or COMPLETED state.                                            | High     |       |

### Nonfunctional Requirements

| Type            | Description                                                                                  | Priority |
|-----------------|----------------------------------------------------------------------------------------------|----------|
| Performance     | Offers shall be saved and displayed in the feed within 2 seconds under normal load.          | High     |
| Security        | Only authenticated users shall be able to create, edit, or cancel offers.                   | High     |
| Usability       | The create-offer form shall be responsive and accessible on desktop and mobile devices.      | Medium   |
| Maintainability | The system shall prevent data loss in case of concurrent edits.                              | High     |

---

## Feature 2 – Create Request

### Description

This feature allows community members to post something they are looking for help with. Instead of waiting to find the right listing, a member can describe what they need — whether it's to learn fixing a bike, a language practice partner, or a photography session — and wait for someone in the community to offer their help. Photos can be added to give more context. When posted, the member's time credits for the expected duration are reserved so the exchange can happen smoothly once someone responds.

### User Story

> As a *community member who needs help with something*, I want to *post what I'm looking for — like someone to help me move furniture or teach me to cook — with photos and details* so that *someone nearby with that skill can offer to help me*.

### Acceptance Criteria

- Given a community member fills in the required details and submits their request, it appears on the public feed.
- Given the member does not have enough time credits to cover the expected duration, the system shall prevent submission and display a clear message.
- Given the request is published, the member's time credits equal to the expected duration are reserved immediately.
- Given someone responds to the request, the exchange process begins between the two parties.
- Given the member cancels their request before anyone has responded, their reserved credits are returned immediately.
- Given missing required fields, the system shall display an error and prevent submission.
- The member shall not be able to edit the request once an exchange reaches the ACCEPTED state.

### Functional Requirements

| ID      | Requirement                                                                                                                                                    | Priority | Notes |
|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------|
| FR-E02a | A registered user shall be able to create a request specifying title, description, category, expected duration in hours, and location type (in-person/remote). | High     |       |
| FR-E02b | A registered user shall be able to upload one or more images to accompany their request listing.                                                              | Medium   |       |
| FR-E02c | The system shall verify that the requester has sufficient available time credits (≥ request duration) before allowing request creation.                        | High     |       |
| FR-E02d | The system shall block time credits equal to the request duration from the requester's balance upon request creation.                                          | High     |       |
| FR-E02e | Requests shall be displayed in the public feed and discoverable by other users.                                                                                | High     |       |
| FR-E02f | A registered user shall be able to respond to a request, initiating an exchange where the responder becomes the provider.                                      | High     |       |
| FR-E02g | Upon a provider responding to a request, the standard handshake process (Feature 2.4) shall begin.                                                            | High     |       |
| FR-E02h | A registered user shall be able to cancel their own request; cancellation shall only be permitted if no exchange has been initiated on it yet.                | High     |       |
| FR-E02i | Upon request cancellation, blocked credits shall be returned immediately to the requester's available balance.                                                 | High     |       |
| FR-E02j | The system shall validate that required fields (title, description, duration) are not empty before submission.                                                 | High     |       |
| FR-E02k | The system shall prevent editing of a request once the corresponding exchange transitions to the ACCEPTED state.                                               | High     |       |

### Nonfunctional Requirements

| Type        | Description                                                                                  | Priority |
|-------------|----------------------------------------------------------------------------------------------|----------|
| Performance | Requests shall be saved and displayed in the feed within 2 seconds under normal load.        | High     |
| Security    | Only authenticated users shall be able to create, edit, or cancel requests.                 | High     |
| Usability   | The create-request form shall be responsive and accessible on desktop and mobile devices.    | Medium   |

---

## Feature 3 – TimeBank

### Description

This feature defines the time credit system that underpins all exchanges. Every user holds a TimeBank balance with two components: available credits and blocked credits. Credits are blocked when an exchange is initiated or a request is created, transferred upon completion, and returned upon cancellation. New users receive an initial balance of 3 credits upon registration.

### User Story

> As a *community member*, I want to *always see how many time credits I have available and how many are currently reserved* so that *I know whether I can request a new exchange without any confusion*.

### Acceptance Criteria

- Given a new user registers, the system shall create a TimeBank with an initial balance of 3 credits.
- Given a user initiates an exchange, the system shall block credits equal to the offer duration before creating the exchange.
- Given a user creates a request, the system shall block credits equal to the request duration before publishing the request.
- Given an exchange is completed, blocked credits shall be transferred from requester to provider.
- Given an exchange or request is cancelled, blocked credits shall be returned to the requester's available balance.
- Given a user views their TimeBank, available and blocked amounts shall be displayed separately.

### Functional Requirements

| ID      | Requirement                                                                                                                                                             | Priority | Notes |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------|
| FR-E03a | The system shall create a TimeBank with an initial balance of 3 credits for every new user upon registration.                                                          | High     |       |
| FR-E03b | The system shall verify that a user has sufficient available time credits (≥ offer/request duration) before allowing exchange initiation or request creation.           | High     |       |
| FR-E03c | The system shall block time credits equal to the offer duration from the requester's balance when an exchange is initiated (PENDING state).                             | High     |       |
| FR-E03d | The system shall block time credits equal to the request duration from the requester's balance when a request is created.                                               | High     |       |
| FR-E03e | The system shall display available credits and blocked credits as separate values in the user's TimeBank view.                                                          | High     |       |
| FR-E03f | Upon confirmed exchange completion, the system shall transfer blocked credits from the requester to the provider.                                                       | High     |       |
| FR-E03g | For group offers, the provider shall receive credits only once (on the first participant's completion); subsequent participant completions shall burn the requester's blocked credits without transferring to the provider. | High     |       |
| FR-E03h | Upon exchange cancellation at any stage before completion, blocked credits shall be returned to the requester's available balance.                                      | High     |       |
| FR-E03i | Upon request cancellation before a provider responds, blocked credits shall be returned to the requester's available balance.                                           | High     |       |
| FR-E03j | The system shall record every credit movement (block, transfer, return) as a TimeBankTransaction with a timestamp, type, and associated exchange or request reference. | High     |       |
| FR-E03k | A user shall be able to view their full TimeBankTransaction history.                                                                                                    | High     |       |

### Nonfunctional Requirements

| Type        | Description                                                                                                    | Priority |
|-------------|----------------------------------------------------------------------------------------------------------------|----------|
| Performance | Credit operations shall complete within 1 second under normal load.                                           | High     |
| Security    | Only authenticated users shall be able to view or interact with their TimeBank.                               | High     |
| Reliability | The system shall prevent double credit deduction in case of concurrent exchange requests.                     | High     |
| Reliability | All credit movements shall be atomic; partial transactions shall not be committed.                            | High     |

---

## Feature 4 – Transaction Mechanics

### Description

This feature defines the backend state transitions of an exchange. An exchange enters PENDING state the moment a requester initiates it. For 1-to-1 offers, the requester can optionally propose a meeting date. The provider accepts or declines. After acceptance, completion is verified through QR scan (in-person) or mutual manual confirmation (remote). Unilateral cancellation is only possible in PENDING state; once ACCEPTED, cancellation requires mutual consent.

### User Story

> As a *community member*, I want to *go through a step-by-step process to agree, meet, and confirm an exchange with another person* so that *everything is clear and my time credits are handled fairly*.

### Acceptance Criteria

- Given a user initiates an exchange, the exchange is created in PENDING state and credits are blocked.
- Given a 1-to-1 exchange, the requester may optionally propose a new date/time; otherwise, it proceeds with default values.
- Given the provider accepts, the exchange transitions to ACCEPTED.
- Given the provider declines, the exchange transitions to CANCELLED and credits are returned.
- Given an in-person ACCEPTED exchange, the requester scanning the provider's QR code shall trigger the COMPLETED transition.
- Given a remote ACCEPTED exchange, provider marking done and requester confirming shall trigger the COMPLETED transition.
- Given COMPLETED, time credits are transferred from requester to provider.
- Given an exchange is in ACCEPTED state, cancellation requires mutual consent.

### Functional Requirements

| ID      | Requirement                                                                                                                                                    | Priority | Notes          |
|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------------|
| FR-E04a | A registered user shall be able to initiate an exchange on an offer, creating the exchange in PENDING state and immediately blocking the requester's credits.  | High     |                |
| FR-E04b | For 1-to-1 exchanges, the requester shall have the option to propose a meeting date (proposed_at). If no date is proposed, the exchange proceeds with the default timing. | High     | 1-to-1 only    |
| FR-E04c | For group exchanges, the date proposal step shall be disabled; participants must accept the predefined time.                                                   | High     | Group only     |
| FR-E04d | The provider shall be able to accept or decline the PENDING exchange request.                                                                                  | High     |                |
| FR-E04e | Upon provider acceptance, the exchange shall transition to ACCEPTED state and both parties shall be notified.                                                  | High     |                |
| FR-E04f | Upon provider decline, the exchange shall transition to CANCELLED state and blocked credits shall be returned to the requester.                                | High     |                |
| FR-E04g | For in-person ACCEPTED exchanges, the provider shall generate a QR code; the requester scanning it shall confirm attendance and trigger the COMPLETED state.   | High     | In-person only |
| FR-E04h | For remote ACCEPTED exchanges, the provider shall manually mark the service as done; the requester shall then confirm to trigger the COMPLETED state.          | High     | Remote only    |
| FR-E04i | Upon COMPLETED state, the system shall trigger credit transfer from requester to provider per Feature 2.3.                                                     | High     |                |
| FR-E04j | A requester or provider shall be able to unilaterally cancel the exchange while it is in PENDING state; blocked credits shall be returned immediately.         | High     |                |
| FR-E04k | If the exchange is in ACCEPTED state, cancellation shall require mutual consent from both parties (one proposes cancellation, the other approves).             | High     |                |
| FR-E04l | Upon mutual cancellation approval, the exchange shall transition to CANCELLED and blocked credits shall be returned.                                           | High     |                |
| FR-E04m | The system shall provide real-time status updates for each exchange state change via WebSocket.                                                                | High     |                |

### Nonfunctional Requirements

| Type        | Description                                                                                           | Priority |
|-------------|-------------------------------------------------------------------------------------------------------|----------|
| Performance | Exchange state transitions shall complete and be reflected to both parties within 2 seconds.         | High     |
| Security    | Only the users who are party to an exchange shall be able to perform actions on it.                  | High     |
| Security    | QR codes shall be unique per exchange and expire after use or exchange cancellation.                 | High     |
| Reliability | The system shall prevent race conditions where both parties trigger a state transition simultaneously.| High     |

---

## Feature 5 – Handshake Mechanics

### Description

This feature focuses on the UI/UX aspect of the exchange lifecycle. The flow is visualised as a progress indicator on the exchange detail page. The steps are clearly labelled to show where both parties stand: **Pending → (Optional Date Proposed) →  Accepted → Completed**.

### User Story

> As a *community member in an exchange*, I want to *see exactly where things stand visually — whether we're still agreeing on a time, whether it's confirmed, or whether we're done — so that *there's no confusion and I always know what to do next*.

### Acceptance Criteria

- The UI shall display a clear, multi-step progress bar reflecting the current state of the exchange.
- For 1-to-1 exchanges, the visual step for proposing a date is shown but can be bypassed if default timing is used.
- For group offers, the date proposal UI step is completely hidden.
- Providers of group offers see a consolidated dashboard of all participants' progress.

### Functional Requirements

| ID      | Requirement                                                                                                                                                                    | Priority | Notes              |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------------|
| FR-E05a | The system shall display the current exchange state as a visual step-by-step progress indicator to both parties on the exchange detail page.                                   | High     | UI/UX              |
| FR-E05b | The visual progress indicator shall dynamically adapt, showing the Date Proposal step for 1-to-1 exchanges as optional, and hiding it entirely for group exchanges.              | Medium   | UI/UX              |
| FR-E05c | Each handshake step shall have clear action buttons visible only to the relevant party whose turn it is to act (e.g., "Accept/Decline" only visible to provider).                | High     | UI/UX              |
| FR-E05d | The provider of a group offer shall be provided with a slot dashboard showing a list of participants and their individual handshake progress.                                    | High     | UI/UX              |
| FR-E05e | Accepted participants of a group offer shall be able to see a counter of how many other participants have completed their individual exchange.                                   | Medium   | UI/UX              |

### Nonfunctional Requirements

| Type        | Description                                                                                           | Priority |
|-------------|-------------------------------------------------------------------------------------------------------|----------|
| Usability   | Each handshake step shall be clearly labelled and intuitive on both mobile and desktop screens.      | High     |
| Performance | The progress indicator must update in real-time alongside WebSocket state changes without a refresh. | High     |

---

## Feature 6 – Chat Mechanics

### Description

This feature provides real-time in-app messaging. A private 1-to-1 chat thread opens the moment an exchange is created (PENDING state). For group offers, a separate group chat thread also exists; participants are added to the group chat immediately when their individual exchange reaches the ACCEPTED state, allowing them to coordinate details before the service happens.

### User Story

> As a *community member in an exchange*, I want to *start talking to the other person right away after I send a request* so that *we can sort out details — and in a group activity, join a shared conversation with everyone once my request is accepted*.

### Acceptance Criteria

- Given an exchange is created (PENDING), a private chat thread shall open immediately.
- Given a group offer participant's exchange reaches ACCEPTED, that participant shall be added to the group chat.
- Both chat types shall deliver messages in real-time.
- Private chat and group chat shall be displayed as separate labelled sections in the exchange detail view.

### Functional Requirements

| ID      | Requirement                                                                                                                                                       | Priority | Notes        |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------|
| FR-E06a | Upon exchange creation (PENDING state), the system shall immediately open a private 1-to-1 chat thread between the requester and the provider.                   | High     | Private Chat |
| FR-E06b | The private chat thread shall be accessible from the exchange detail view throughout and after the exchange lifecycle.                                             | High     | Private Chat |
| FR-E06c | The system shall deliver all chat messages in real-time via WebSocket.                                                                                            | High     | Both         |
| FR-E06d | For group offers, a group chat thread shall exist; a participant shall be added to it immediately after their individual exchange reaches the ACCEPTED state.     | High     | Group Chat   |
| FR-E06e | Each participant in a group offer shall retain their own private 1-to-1 chat thread with the provider, separate from the group chat.                             | High     | Private Chat |
| FR-E06f | Private chat and group chat shall be displayed as separate, clearly labelled sections within the exchange detail view for group offers.                           | High     | Group Chat   |
| FR-E06g | Participants shall not be able to access another participant's private chat thread with the provider.                                                             | High     | Security     |
| FR-E06h | Chat history shall be preserved after the exchange is COMPLETED or CANCELLED and shall remain accessible to both parties.                                         | High     | Both         |

### Nonfunctional Requirements

| Type        | Description                                                                                    | Priority |
|-------------|------------------------------------------------------------------------------------------------|----------|
| Performance | Chat messages shall be delivered within 1 second of sending under normal load.                | High     |
| Security    | Only users who are party to an exchange shall be able to access its chat threads.             | High     |
| Reliability | Chat history shall be preserved and recoverable in case of connection interruptions.          | High     |

---

## Feature 7 – Create Event

### Description

This feature allows community members to organise an activity or gathering for others to join. Events do not involve time credits. Events have their own attendance lifecycle: **JOINED → CHECK-IN → ATTENDED → COMPLETED**. The check-in window opens 24 hours before the event and closes at the event start time, allowing users to confirm their intention to attend. During the actual event, attendance is verified via a QR code generated by the organizer. The organizer cannot edit the event details once the check-in window has opened.

### User Story

> As a *community member who wants to bring people together*, I want to *create an event — like a photography walk — set a time and place, limit spots, and have people check in beforehand* so that *interested members can join and we can build something together*.

### Acceptance Criteria

- Given a community member submits an event, it appears on the public event feed.
- Events shall not involve any time credit transactions.
- Check-in shall become available 24 hours before the event start time to confirm planned attendance.
- The organizer shall generate a QR code to be scanned *during* the event for attendance verification.
- Events cannot be edited after the check-in window opens.
- Given the organizer cancels the event, all participants receive a notification with the cancellation reason.

### Functional Requirements

| ID      | Requirement                                                                                                                                                   | Priority | Notes     |
|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------|
| FR-E07a | A registered user shall be able to create an event specifying title, description, date/time, location, and category.                                          | High     |           |
| FR-E07b | An organizer shall be able to optionally set a participant quota for an event.                                                                                | High     |           |
| FR-E07c | Events shall not use the TimeBank system; no time credits are involved in event participation.                                                                | High     |           |
| FR-E07d | A registered user shall be able to join an event, moving their participation status to JOINED; for quota-limited events, joining is first-come-first-served.  | High     |           |
| FR-E07e | Once the participant quota is reached, the event shall be closed to new participants.                                                                         | High     |           |
| FR-E07f | The check-in window shall open automatically 24 hours before the event start time and close at the event start time, allowing participants to confirm their intent to attend (CHECK-IN status). | High     | Lifecycle |
| FR-E07g | The system shall prevent the organizer from editing the event details once the check-in window has opened (24 hours prior to the event).                      | High     | Lifecycle |
| FR-E07h | The organizer shall generate a QR code for the event; participants in CHECK-IN status scan it *during* the event to move to ATTENDED status.                  | High     | Lifecycle |
| FR-E07i | The organizer shall be able to mark the event as completed, moving all ATTENDED participants to COMPLETED status.                                             | High     | Lifecycle |
| FR-E07j | A participant shall be able to cancel their participation before the check-in window opens.                                                                   | High     |           |
| FR-E07k | The organizer shall be able to cancel the event at any time before it is marked as COMPLETED, and shall be required to provide a cancellation reason.         | High     |           |
| FR-E07l | Upon event cancellation by the organizer, the system shall send a notification to all participants with JOINED or CHECK-IN status, including the reason.      | High     |           |
| FR-E07m | Upon event cancellation, the event status shall be updated to CANCELLED and the event shall no longer appear in the public feed.                              | High     |           |

### Nonfunctional Requirements

| Type        | Description                                                                                | Priority |
|-------------|--------------------------------------------------------------------------------------------|----------|
| Performance | Events shall be saved and displayed in the feed within 2 seconds under normal load.       | High     |
| Security    | Only authenticated users shall be able to create or join events.                          | High     |
| Usability   | The create-event form shall be responsive and accessible on desktop and mobile devices.   | Medium   |

---

## Feature 8 – View Events

### Description

This feature allows all users, including anonymous visitors, to browse and search the public event feed. Users can filter events by category, date, and location, and view slot availability for quota-limited events. Anonymous users are redirected to login when attempting to join.

### User Story

> As a *community member looking for things to do*, I want to *browse upcoming events nearby, filter by what interests me, and see how many spots are left* so that *I can easily find something to join*.

### Acceptance Criteria

- Given a user accesses the event feed, all public non-cancelled events are displayed.
- Given no events are available, the system shall display a message indicating there are no events to show.
- Users shall be able to filter by category, date range, and location.
- Users shall be able to search by title or description.
- Anonymous users shall be redirected to login when attempting to join an event.
- Quota-limited events shall display current participation count.

### Functional Requirements

| ID      | Requirement                                                                                                                                      | Priority | Notes |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------|
| FR-E08a | Both authenticated and anonymous users shall be able to view the public event feed.                                                              | High     |       |
| FR-E08b | A user shall be able to view event details including title, description, date/time, location, organizer, current participant count, and status.   | High     |       |
| FR-E08c | A user shall be able to filter events by category, date range, and location.                                                                     | Medium   |       |
| FR-E08d | A user shall be able to search events by title or description.                                                                                   | Medium   |       |
| FR-E08e | The system shall display slot availability for quota-limited events (e.g., "3/10 joined").                                                       | Medium   |       |
| FR-E08f | Anonymous users shall be redirected to login when attempting to join an event.                                                                   | High     |       |
| FR-E08g | Cancelled events shall not appear in the public event feed.                                                                                      | High     |       |

### Nonfunctional Requirements

| Type        | Description                                                                                    | Priority |
|-------------|------------------------------------------------------------------------------------------------|----------|
| Performance | Events shall be displayed in the feed within 2 seconds under normal load.                     | High     |
| Performance | Search queries shall return results within 1 second for up to 10,000 events.                  | High     |
| Security    | Anonymous users can view events but cannot join or interact without logging in.               | High     |
| Usability   | The event feed shall be responsive and accessible on desktop and mobile devices.              | Medium   |