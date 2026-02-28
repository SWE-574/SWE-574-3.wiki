# 1. Login / Authentication
## 1.1 Purpose
Provide secure access control, session management, and role-based authorization for users and administrators.
## 1.2 Actors
Visitor (Unauthenticated)
User (Authenticated)
Admin (Authenticated + Admin Role)
## 1.3 Permissions Overview


Role | Login Access | Profile Create | Forum Content Access | Admin Panel
-- | -- | -- | -- | --
Visitor | ✅ | ❌ | ❌ | ❌
User | ✅ | ✅ | ✅ | ❌
Admin | ✅ | ✅ | ✅ | ✅

## 1.4 Functional Requirements

FR-AUTH-01 — Login
Users shall log in using email/username + password.
On success:
Create authenticated session (cookie/JWT).
Redirect to intended page or default landing page.
On failure:
Show generic error message ("Invalid credentials").

FR-AUTH-02 — Logout
Users shall be able to log out.
System shall invalidate session.
User shall be redirected to a public page.

FR-AUTH-03 — Registration (If Enabled)
Users shall register with unique email/username.
Password must meet defined security rules.
Duplicate accounts shall be prevented.

FR-AUTH-04 — Session Management
Sessions shall persist across refresh.
Expired sessions shall require re-login.

FR-AUTH-05 — Route Protection
Protected routes require authentication.
Admin routes require admin role.
Unauthorized access:
Unauthenticated → Redirect to Login.
Unauthorized role → Show 403 error page.

FR-AUTH-06 — Password Reset (Optional)
Users shall reset password via email token.
Reset tokens shall expire after defined time.

## 1.5 User Flows
Login Flow
User enters credentials.
System validates.
If valid → session created → redirect.
If invalid → show error.
Protected Route Flow
User attempts protected route.
System checks authentication.
If not authenticated → redirect to Login.
After login → return to original page.

## 1.6 Edge Cases
Multiple failed login attempts → rate limiting
Expired session during use → force re-login
Network error → show retry option
Suspended account → block access with message

# 2. User Profile

## 2.1 Purpose
Allow users to view and manage their personal information and participation data.

## 2.2 Actors
User (Own Profile)
Other Users (Public View)
Admin

## 2.3 Functional Requirements

FR-PRO-07 — View Own Profile
System shall display:
Username
Avatar
Join date
Bio (if available)
Forum statistics (optional)

FR-PRO-08 — Edit Profile
Users shall edit:
Display name
Bio
Avatar
Contact preferences (if supported)
System shall:
Validate inputs
Persist updates
Show confirmation message

FR-PRO-09 — Public Profile View
Other users may view public profile fields only.
Sensitive fields (email, roles) shall not be shown.

FR-PRO-10 — Account Status Display
Profile shall indicate:
Account status (active/suspended)
Role badge (if applicable)

## 2.4 Permissions

| Action             | User (Self) | Other User  | Admin   |
| ------------------ | ----------- | ----------- | ------- |
| View profile       | ✅           | Public only | ✅       |
| Edit profile       | ✅ (self)    | ❌           | Limited |
| Change role/status | ❌           | ❌           | ✅       |

## 2.5 Edge Cases
Avatar upload failure → keep old avatar
Invalid input → highlight field
Suspended account → restrict posting actions

# 3. Admin Panel (Backoffice)

# 3.1 Purpose
Provide administrative tools for user and content management.

## 3.2 Access Control
Only users with admin role may access.
Non-admin → 403 Unauthorized.

## 3.3 Functional Requirements

FR-ADM-11 — Dashboard
Admin dashboard shall display:
Total users
Active users
Forum posts count
Flagged reports count

FR-ADM-12 — User Management
Admin shall:
Search users
View full user profile
Change account status (active/suspended)
Assign roles (if enabled)
Destructive actions require confirmation

FR-ADM-13 — Content Moderation
Admin shall:
View posts and comments
Filter by status (active/flagged/removed)
Remove or restore content
Lock posts (optional)

FR-ADM-14 — Reports Management
System shall:
Maintain reports queue
Allow admin to dismiss or take action
Log moderation decision

FR-ADM-15 — Audit Log
System shall record:
Admin ID
Action type
Target entity
Timestamp
Optional reason

## 3.4 Edge Cases
Prevent removal of last admin
Content deleted while reviewing → show "Content unavailable"
Stale permissions → require re-authentication

# 4. Forum / Community Module

## 4.1 Purpose
Enable structured discussions, content creation, and moderated interactions.

## 4.2 Actors
Visitor (Read-only if public)
User (Create & interact)
Admin (Moderation)

## 4.3 Functional Requirements

FR-FOR-16 — Browse Posts
System shall allow:
Viewing posts list
Filtering by category
Sorting (newest, most active)

FR-FOR-17 — View Post
System shall display:
Title
Body
Author
Timestamp
Comments
Reaction count (optional)

FR-FOR-18 — Create Post
Authenticated users shall:
Create posts with title and body
Select category (if required)
Submit validated content

FR-FOR-19 — Comment
Authenticated users shall:
Add comments to posts
Edit/delete own comments (policy-based)

FR-FOR-20 — Edit/Delete Own Content
Users may:
Edit own posts/comments
Soft delete content (if enabled)

FR-FOR-21 — Report Content
Users may:
Report posts/comments
Select reason
Submit optional explanation

FR-FOR-22 — Moderation Actions
Admins may:
Remove posts/comments
Lock threads
Pin posts

## 4.4 Permissions

| Action           | Visitor | User | Admin |
| ---------------- | ------- | ---- | ----- |
| View posts       | ✅       | ✅    | ✅     |
| Create post      | ❌       | ✅    | ✅     |
| Comment          | ❌       | ✅    | ✅     |
| Edit own content | ❌       | ✅    | ✅     |
| Moderate content | ❌       | ❌    | ✅     |

## 4.5 Edge Cases
Deleted user → content shows "Deleted User"
Locked thread → comment input disabled
Spam behavior → rate limiting
Network failure → retry mechanism

# 5. Cross-Cutting Requirements

## 5.1 UI States
All modules shall support:
Loading state
Empty state
Error state
Success confirmation (toast/message)

## 5.2 Security
Passwords hashed securely
Secure session storage
Role-based access enforcement on backend

## 5.3 Logging
Authentication attempts logged
Admin actions audited
Moderation actions traceable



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
| FR-E23 | A registered user shall be able to create an offer specifying title, description, category, duration in hours, and location type (in-person/remote).          | High     |       |
| FR-E23b | A registered user shall be able to upload one or more images to accompany their offer listing.                                                                | Medium   |       |
| FR-E23c | A registered user shall be able to create a group offer by setting a participant quota (person_count > 1).                                                    | High     |       |
| FR-E23d | For group offers, each participant shall have their own individual exchange record.                                                                            | High     |       |
| FR-E23e | For 1-to-1 offers, only one exchange can be in ACCEPTED state at a time.                                                                                      | High     |       |
| FR-E23f | For group offers, exchanges up to person_count can be in ACCEPTED state simultaneously.                                                                       | High     |       |
| FR-E23g | Once all slots are filled (ACCEPTED or COMPLETED), the offer shall be hidden from public discovery.                                                           | High     |       |
| FR-E23h | A registered user shall be able to cancel their own offer listing; cancellation shall only be permitted if there are no PENDING or ACCEPTED exchanges on it.  | High     |       |
| FR-E23i | The system shall require confirmation before cancelling an offer listing.                                                                                     | Medium   |       |
| FR-E23j | The system shall prevent editing of an offer listing if any associated exchange is in ACCEPTED or COMPLETED state.                                            | High     |       |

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
| FR-E24a | A registered user shall be able to create a request specifying title, description, category, expected duration in hours, and location type (in-person/remote). | High     |       |
| FR-E24b | A registered user shall be able to upload one or more images to accompany their request listing.                                                              | Medium   |       |
| FR-E24c | The system shall verify that the requester has sufficient available time credits (≥ request duration) before allowing request creation.                        | High     |       |
| FR-E24d | The system shall block time credits equal to the request duration from the requester's balance upon request creation.                                          | High     |       |
| FR-E24e | Requests shall be displayed in the public feed and discoverable by other users.                                                                                | High     |       |
| FR-E24f | A registered user shall be able to respond to a request, initiating an exchange where the responder becomes the provider.                                      | High     |       |
| FR-E24g | Upon a provider responding to a request, the exchange shall be created in PENDING state and the handshake process (Features 4 and 5) shall begin.             | High     |       |
| FR-E24h | A registered user shall be able to cancel their own request; cancellation shall only be permitted if no exchange has been initiated on it yet.                | High     |       |
| FR-E24i | Upon request cancellation, blocked credits shall be returned immediately to the requester's available balance.                                                 | High     |       |
| FR-E24j | The system shall validate that required fields (title, description, duration) are not empty before submission.                                                 | High     |       |
| FR-E24k | The system shall prevent editing of a request once the corresponding exchange transitions to the ACCEPTED state.                                               | High     |       |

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
- Given an exchange is completed, blocked credits shall be transferred from requester to provider; for group offers, only the first participant's completion triggers a transfer — subsequent completions burn the requester's blocked credits without transferring to the provider.
- Given an exchange or request is cancelled, blocked credits shall be returned to the requester's available balance.
- Given a user views their TimeBank, available and blocked amounts shall be displayed separately.

### Functional Requirements

| ID      | Requirement                                                                                                                                                             | Priority | Notes |
|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------|
| FR-E25a | The system shall create a TimeBank with an initial balance of 3 credits for every new user upon registration.                                                          | High     |       |
| FR-E25b | The system shall verify that a user has sufficient available time credits (≥ offer/request duration) before allowing exchange initiation or request creation.           | High     |       |
| FR-E25c | The system shall block time credits equal to the offer duration from the requester's balance when an exchange is initiated (PENDING state).                             | High     |       |
| FR-E25d | The system shall block time credits equal to the request duration from the requester's balance when a request is created.                                               | High     |       |
| FR-E25e | The system shall display available credits and blocked credits as separate values in the user's TimeBank view.                                                          | High     |       |
| FR-E25f | Upon confirmed exchange completion, the system shall transfer blocked credits from the requester to the provider.                                                       | High     |       |
| FR-E25g | For group offers, the provider shall receive credits only once (on the first participant's completion); subsequent participant completions shall burn the requester's blocked credits without transferring to the provider. | High     |       |
| FR-E25h | Upon exchange cancellation at any stage before completion, blocked credits shall be returned to the requester's available balance.                                      | High     |       |
| FR-E25i | Upon request cancellation before a provider responds, blocked credits shall be returned to the requester's available balance.                                           | High     |       |
| FR-E25j | The system shall record every credit movement (block, transfer, return) as a TimeBankTransaction with a timestamp, type, and associated exchange or request reference. | High     |       |
| FR-E25k | A user shall be able to view their full TimeBankTransaction history.                                                                                                    | High     |       |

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

This feature defines the **backend state machine** for an exchange and how time credits are managed at each step. Exchange states are: **PENDING → ACCEPTED → COMPLETED** (or **CANCELLED** from either PENDING or ACCEPTED). UI presentation of these transitions is covered in Feature 5.

A key distinction exists between offer-initiated and request-initiated exchanges regarding **when credits are blocked**:

- **Offer-initiated exchange:** The requester's credits are blocked at the moment they initiate the exchange (i.e., when they express interest in the offer).
- **Request-initiated exchange:** The requester's credits are blocked at the time the **request itself is created** (Feature 2), before any exchange exists. When a provider later responds and the exchange is created, no additional credit blocking occurs.

For **group offers**, credit transfer on completion follows a special rule: only the **first participant** to complete their exchange transfers credits to the provider. All **subsequent participants'** completions burn (destroy) their blocked credits — the credits are removed from the requester's balance without being transferred to the provider. This prevents the provider from being paid multiple times for a single session delivered to a group.

### User Story

> As a *community member*, I want to *trust that the system correctly tracks the state of our exchange and handles my time credits fairly at every step — whether I posted the offer or the request — so that the process is reliable and tamper-proof*.

### Acceptance Criteria

- Given a requester initiates an exchange on an offer, the system creates it in PENDING state and immediately blocks the requester's credits equal to the offer duration.
- Given a provider responds to a request, the system creates the exchange in PENDING state; no additional credit blocking occurs because credits were already reserved at request creation.
- Given the provider has submitted service details and the requester approves, the exchange transitions to ACCEPTED.
- Given the requester declines, the exchange transitions to CANCELLED; blocked credits are returned to the requester.
- Given an in-person ACCEPTED exchange, the requester scanning the provider's QR code triggers the COMPLETED transition.
- Given a remote ACCEPTED exchange, the exchange reaches COMPLETED only after both parties have independently confirmed completion.
- Given COMPLETED on a 1-to-1 or request-initiated exchange, blocked credits are transferred from requester to provider.
- Given COMPLETED on a group offer, the first participant's completion transfers their blocked credits to the provider; each subsequent participant's completion burns their blocked credits without transferring them to the provider.
- Given an exchange in PENDING state, either party may cancel unilaterally; blocked credits are returned to the requester immediately.
- Given an exchange in ACCEPTED state, cancellation requires mutual consent from both parties.

### Functional Requirements

| ID      | Requirement                                                                                                                                                                                       | Priority | Notes             |
|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-------------------|
| FR-E26a | When a requester initiates an exchange on an offer, the system shall create the exchange in PENDING state and immediately block the requester's credits equal to the offer duration.              | High     | Offer-initiated   |
| FR-E26b | When a provider responds to a request, the system shall create the exchange in PENDING state without blocking additional credits; the requester's credits were already blocked at request creation. | High     | Request-initiated |
| FR-E26c | While the exchange is PENDING, the provider shall be able to submit service details: exact location or meeting link, scheduled date/time, and duration.                                           | High     |                   |
| FR-E26d | The requester shall be able to approve the submitted details (→ ACCEPTED), request changes (remains PENDING), or decline (→ CANCELLED).                                                          | High     |                   |
| FR-E26e | Upon requester approval, the exchange shall transition to ACCEPTED and both parties shall be notified.                                                                                            | High     |                   |
| FR-E26f | Upon requester decline, the exchange shall transition to CANCELLED and blocked credits shall be returned to the requester.                                                                        | High     |                   |
| FR-E26g | For in-person ACCEPTED exchanges, the provider shall generate a unique QR code; the requester scanning it shall trigger the COMPLETED transition. QR codes shall expire after use or cancellation. | High     | In-person only    |
| FR-E26h | For remote/online ACCEPTED exchanges, the exchange shall transition to COMPLETED only after both the requester and the provider have independently confirmed completion.                           | High     | Remote only       |
| FR-E26i | Upon COMPLETED for a 1-to-1 offer or a request-initiated exchange, the system shall transfer blocked credits from the requester to the provider.                                                  | High     | 1-to-1 / Request  |
| FR-E26j | Upon COMPLETED for a group offer, credit transfer shall follow a first-completion rule: the first participant's completion transfers blocked credits to the provider; each subsequent participant's completion burns (destroys) that requester's blocked credits without transferring them to the provider. | High     | Group only        |
| FR-E26k | Either party shall be able to unilaterally cancel while the exchange is in PENDING state; blocked credits shall be returned to the requester immediately.                                         | High     |                   |
| FR-E26l | While the exchange is in ACCEPTED state, cancellation shall require mutual consent; upon both parties agreeing, the exchange transitions to CANCELLED and blocked credits are returned.           | High     |                   |
| FR-E26m | The system shall provide real-time state-change notifications to both parties via WebSocket.                                                                                                      | High     |                   |

### Nonfunctional Requirements

| Type        | Description                                                                                           | Priority |
|-------------|-------------------------------------------------------------------------------------------------------|----------|
| Performance | Exchange state transitions shall complete and be reflected to both parties within 2 seconds.         | High     |
| Security    | Only the users who are party to an exchange shall be able to perform state-changing actions on it.   | High     |
| Security    | QR codes shall be unique per exchange and expire after use or exchange cancellation.                 | High     |
| Reliability | The system shall prevent race conditions where both parties trigger a state transition simultaneously.| High     |

---

## Feature 5 – Handshake Mechanics

### Description

This feature describes the **handshake protocol** — the sequence of steps and agreements that take an exchange from PENDING through to COMPLETED. While Feature 4 defines the state machine rules, this feature focuses on what happens *between* state transitions: how the provider and requester align on service details, how completion is mutually verified, and how the protocol differs for group offers.

The handshake unfolds as follows:

1. **Exchange created (PENDING):** The requester initiates the exchange. The provider must now submit the service details before the exchange can move forward.
2. **Provider submits service details:** While PENDING, the provider specifies the exact meeting location or link, the scheduled date/time, and the duration. This is the first required step toward ACCEPTED.
3. **Requester reviews and responds:** The requester is presented with the submitted details and must actively respond:
   - *Approve* → exchange transitions to ACCEPTED.
   - *Request Changes* → exchange remains PENDING; the provider may revise and resubmit.
   - *Decline* → exchange transitions to CANCELLED.
4. **Service is delivered (ACCEPTED):** The provider delivers the service. Both parties may communicate during this period.
5. **Completion is confirmed:**
   - *In-person:* The provider generates a unique QR code. The requester scans it during the session; this single action triggers the COMPLETED transition.
   - *Remote/online:* Both parties must independently confirm completion. After the first confirmation, the exchange enters an intermediate sub-state awaiting the second. Only after both have confirmed does the exchange reach COMPLETED.
   - *Manual fallback* If the QR code scan fails (e.g., camera malfunction, battery depletion), the listing owner may manually mark the exchange as complete from the Interests panel. This triggers a "Confirm Completion" prompt sent to the requester; the state transition to COMPLETED occurs only after the requester confirms.
6. **Exchange completed:** Blocked credits are transferred from requester to provider (for group offers, only the first participant's completion triggers a transfer; subsequent completions burn the blocked credits — see Feature 4). Both parties may now leave a reputation rating for each other.

For **group offers**, the provider manages multiple simultaneous handshakes — one per participant. Each participant's handshake follows the same protocol independently. The provider has a consolidated view of all participants' progress.

### User Story

> As a *community member in an exchange*, I want to *go through a clear, mutually agreed process — where we align on the time and place, I confirm the booking, and we both sign off on completion — so that neither party is left uncertain about what was agreed or whether the service was delivered*.

### Acceptance Criteria

- While the exchange is PENDING, the provider shall be able to submit the exact location or meeting link, scheduled date/time, and duration.
- Once the provider has submitted details, the requester shall be able to review them and choose to approve, request changes, or decline.
- Approving shall transition the exchange to ACCEPTED; declining shall transition it to CANCELLED; requesting changes shall keep it PENDING.
- For in-person ACCEPTED exchanges, completion shall be confirmed by the requester scanning the provider's QR code.
- For remote ACCEPTED exchanges, completion shall require both parties to independently confirm; the exchange shall not reach COMPLETED until both have done so.
- Given a QR code scan fails for an in-person ACCEPTED exchange, the listing owner shall be able to manually trigger a "Mark as Complete" action from the Interests panel; this shall dispatch a "Confirm Completion" prompt to the requester and transition the exchange to COMPLETED only upon requester confirmation.
- After reaching COMPLETED, both parties shall be able to leave a reputation rating for each other.
- For group offers, each participant shall have their own independent handshake, and the provider shall have a consolidated view of all participants' progress.

### Functional Requirements

| ID      | Requirement                                                                                                                                                                                       | Priority | Notes          |
|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------------|
| FR-E27a | While the exchange is PENDING, the provider shall be able to submit service details: exact location or meeting link, scheduled date/time, and duration.                                           | High     |                |
| FR-E27b | Once the provider has submitted service details, the requester shall be presented with those details (location, time, duration) and shall be able to approve (→ ACCEPTED), request changes (remains PENDING), or decline (→ CANCELLED). | High     |                |
| FR-E27c | Only the requester shall be able to take the approve / request changes / decline action; the provider shall not be able to act on their own submission.                                           | High     |                |
| FR-E27d | For in-person ACCEPTED exchanges, the provider shall generate a unique QR code and the requester shall be able to scan it to trigger the COMPLETED transition.                                    | High     | In-person only |
| FR-E27e | For remote/online ACCEPTED exchanges, each party shall independently confirm completion; the exchange shall transition to COMPLETED only after both parties have confirmed.                        | High     | Remote only    |
| FR-E27f | After the exchange reaches COMPLETED, both parties shall be able to leave a reputation rating for each other.                                                                                     | High     |                |
| FR-E27g | For group offers, each participant's exchange shall follow the same handshake protocol independently; the provider shall have a consolidated view of all participants' handshake progress.        | High     | Group only     |
| FR-E27h | Accepted participants of a group offer shall be able to see how many other participants have completed their individual exchange.                                                                  | Medium   | Group only     |
| FR-E27i | **Manual Completion Override** The system shall provide a "Mark as Complete" action for listing owners and event organizers as a fallback when QR code scanning fails (e.g., camera malfunction, battery depletion). Activating this action from the Interests panel shall dispatch a "Confirm Completion" notification to the requester; the exchange shall transition to COMPLETED only upon the requester's explicit confirmation. | High     | In-person fallback |

### Nonfunctional Requirements

| Type        | Description                                                                                           | Priority |
|-------------|-------------------------------------------------------------------------------------------------------|----------|
| Usability   | Each step of the handshake protocol shall make the required action and current state unambiguous to the relevant party. | High     |
| Usability   | The manual completion action shall be clearly labelled as a fallback and require a secondary confirmation step to prevent accidental triggering. | High     |
| Performance | Handshake state changes shall propagate to both parties in real-time without requiring a page refresh. | High     |

---

## Feature 6 – Chat Mechanics

### Description

This feature provides real-time in-app messaging that runs throughout the exchange lifecycle. Chat serves as the primary communication channel between parties during the handshake process — from the moment an exchange is created until after it is completed or cancelled.

**Private 1-to-1 chat** opens as soon as the exchange enters PENDING state. An automatic opening message is sent on the requester's behalf to initiate the conversation. This thread is used for the entirety of the handshake: coordinating details, asking questions, and sharing logistics after the service details are confirmed.

**Group chat** is separate and operates on different rules. For group offers, a single group chat thread exists at the offer level. A participant is added to this group thread only when their individual exchange reaches ACCEPTED state — not at PENDING. This means only confirmed participants can access the group chat, which is intended for multi-party coordination (e.g., aligning on a shared meeting point). Each participant also retains their own private 1-to-1 thread with the provider, which opens at PENDING and is never shared with other participants.

### User Story

> As a *community member in an exchange*, I want to *start talking to the other person as soon as I send my request* so that *we can sort out details while going through the handshake — and in a group activity, join a shared conversation with the rest of the group once my participation is confirmed*.

### Acceptance Criteria

- Given an exchange is created (PENDING), a private 1-to-1 chat thread between the requester and provider shall open immediately and an automatic opening message shall be sent on the requester's behalf.
- The private chat thread shall remain accessible to both parties throughout and after the exchange lifecycle.
- For group offers, a group chat thread shall exist at the offer level; a participant shall be added to it only when their individual exchange reaches ACCEPTED state.
- Each participant in a group offer shall retain their own private thread with the provider; participants shall not be able to access each other's private threads.
- All chat messages shall be delivered in real-time.
- Chat history shall be preserved after the exchange is COMPLETED or CANCELLED.

### Functional Requirements

| ID      | Requirement                                                                                                                                                           | Priority | Notes        |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------------|
| FR-E28a | Upon exchange creation (PENDING state), the system shall open a private 1-to-1 chat thread between the requester and provider and auto-send the message: "Hi! I'm interested in your service: [Offer Title]" on behalf of the requester. | High     | Private Chat |
| FR-E28b | The private chat thread shall remain accessible to both parties throughout and after the exchange lifecycle (COMPLETED or CANCELLED).                                  | High     | Private Chat |
| FR-E28c | The system shall deliver all chat messages in real-time via WebSocket.                                                                                                | High     | Both         |
| FR-E28d | For group offers, a group chat thread shall exist at the offer level; a participant shall be added to the group chat immediately after their individual exchange reaches ACCEPTED state. Participants whose exchange is still PENDING shall not have access to the group chat. | High     | Group Chat   |
| FR-E28e | Each participant in a group offer shall retain their own private 1-to-1 chat thread with the provider; these threads are independent of each other and inaccessible to other participants.    | High     | Security     |
| FR-E28f | Chat history shall be preserved after the exchange is COMPLETED or CANCELLED and shall remain accessible to both parties.                                              | High     | Both         |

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
| FR-E29a | A registered user shall be able to create an event specifying title, description, date/time, location, and category.                                          | High     |           |
| FR-E29b | An organizer shall be able to optionally set a participant quota for an event.                                                                                | High     |           |
| FR-E29c | Events shall not use the TimeBank system; no time credits are involved in event participation.                                                                | High     |           |
| FR-E29d | A registered user shall be able to join an event, moving their participation status to JOINED; for quota-limited events, joining is first-come-first-served.  | High     |           |
| FR-E29e | Once the participant quota is reached, the event shall be closed to new participants.                                                                         | High     |           |
| FR-E29f | The check-in window shall open automatically 24 hours before the event start time and close at the event start time, allowing participants to confirm their intent to attend (CHECK-IN status). | High     | Lifecycle |
| FR-E29g | The system shall prevent the organizer from editing the event details once the check-in window has opened (24 hours prior to the event).                      | High     | Lifecycle |
| FR-E29h | The organizer shall generate a QR code for the event; participants in CHECK-IN status scan it *during* the event to move to ATTENDED status.                  | High     | Lifecycle |
| FR-E29i | The organizer shall be able to mark the event as completed, moving all ATTENDED participants to COMPLETED status.                                             | High     | Lifecycle |
| FR-E29j | A participant shall be able to cancel their participation before the check-in window opens.                                                                   | High     |           |
| FR-E29k | The organizer shall be able to cancel the event at any time before it is marked as COMPLETED, and shall be required to provide a cancellation reason.         | High     |           |
| FR-E29l | Upon event cancellation by the organizer, the system shall send a notification to all participants with JOINED or CHECK-IN status, including the reason.      | High     |           |
| FR-E29m | Upon event cancellation, the event status shall be updated to CANCELLED and the event shall no longer appear in the public feed.                              | High     |           |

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
| FR-E30a | Both authenticated and anonymous users shall be able to view the public event feed.                                                              | High     |       |
| FR-E30b | A user shall be able to view event details including title, description, date/time, location, organizer, current participant count, and status.   | High     |       |
| FR-E30c | A user shall be able to filter events by category, date range, and location.                                                                     | Medium   |       |
| FR-E30d | A user shall be able to search events by title or description.                                                                                   | Medium   |       |
| FR-E30e | The system shall display slot availability for quota-limited events (e.g., "3/10 joined").                                                       | Medium   |       |
| FR-E30f | Anonymous users shall be redirected to login when attempting to join an event.                                                                   | High     |       |
| FR-E30g | Cancelled events shall not appear in the public event feed.                                                                                      | High     |       |

### Nonfunctional Requirements

| Type        | Description                                                                                    | Priority |
|-------------|------------------------------------------------------------------------------------------------|----------|
| Performance | Events shall be displayed in the feed within 2 seconds under normal load.                     | High     |
| Performance | Search queries shall return results within 1 second for up to 10,000 events.                  | High     |
| Security    | Anonymous users can view events but cannot join or interact without logging in.               | High     |
| Usability   | The event feed shall be responsive and accessible on desktop and mobile devices.              | Medium   |

---

## Feature 9 – View Offer / Request Details

### Description

This feature covers the full detail page of a specific offer or request. The page serves two distinct audiences with different views:

**Visitor view (non-owner authenticated or anonymous):** Displays the listing's title, description, duration, schedule, location type, capacity, and tags, along with a profile card for the posting user (name, karma, member since). Authenticated non-owners can initiate an exchange directly from this page:
- On an **offer** detail page: **"Interest Offer & Request"** button — creates an exchange in PENDING state (Feature 4) and opens the private chat (Feature 6).
- On a **request** detail page: **"Interest Offer & Request"** button — creates an exchange in PENDING state where the responder becomes the provider.

The action button is hidden when the listing is full, cancelled, or the viewer has already initiated an exchange on it.

**Location Privacy & Disclosure:** For all in-person listings, the exact location (street address, coordinates, or digital meeting link) is **not** disclosed on public feeds or the detail page. Instead, a **500m privacy blur** is applied — the map displays only an approximate area. Precise location details are revealed exclusively to users whose exchange or participation status has been updated to **ACCEPTED**.

**Owner view:** When the listing owner visits their own offer or request detail page, instead of the action button they see an **Interests panel** — a list of all users who have expressed interest or responded, showing each user's clickable profile summary (name, karma, member since) and the current **exchange status** (PENDING / ACCEPTED / COMPLETED / CANCELLED) for that user. This gives the owner a full at-a-glance picture of all active and past engagements on their listing. The owner may also use the **"Mark as Complete"** fallback action against any ACCEPTED in-person exchange (see FR-E27i) directly from this panel.

The detail page also hosts a **Public Discussion** tab — a comment section visible to all visitors and separate from private per-exchange chats.

### User Story

> As a *community member*, I want to *see the full details of an offer or request and — if I'm the owner — quickly check who's interested and where each exchange stands, or — if I'm a visitor — read about the listing and express my interest in one click* so that *I always have the information I need to act*.

### Acceptance Criteria

- Given any user navigates to an offer or request detail page, the full listing details shall be displayed (title, description, duration, schedule, location type, capacity, tags, and the posting user's profile card).
- Given an authenticated non-owner views an offer, an "Express Interest" button shall be available provided the offer has available slots and is not cancelled.
- Given an authenticated non-owner views a request, a "Respond to Request" button shall be available provided no exchange has been initiated on it yet.
- Given an anonymous user views the detail page, the action button shall not be shown; attempting to interact shall redirect to login.
- Given the listing owner views their own offer or request, the action button shall not be shown; instead an Interests panel shall display all interested/responding users with their exchange statuses.
- Each user entry in the Interests panel shall be a clickable profile summary showing the user's name, karma score, and member-since date.
- The Interests panel shall show the current exchange status (PENDING / ACCEPTED / COMPLETED / CANCELLED) alongside each user.
- Given an offer is full or cancelled, the action button shall be hidden for visitors.
- Given an in-person listing is displayed on the public feed or detail page, the location shall be shown as a 500m approximate area only; precise coordinates, street addresses, or digital meeting links shall be revealed only after the viewer's exchange or participation status reaches ACCEPTED.
- The detail page shall include a Public Discussion tab where authenticated users can post comments visible to all visitors.

### Functional Requirements

| ID      | Requirement                                                                                                                                                                              | Priority | Notes         |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------------|
| FR-E31a | The system shall display the full details of an offer or request: title, description, duration, schedule (one-time or recurrent with days/times), location type, maximum participants, tags, and creation date. | High     |               |
| FR-E31b | The detail page shall display a profile card for the posting user showing their display name, karma score, and member-since date.                                                        | High     |               |
| FR-E31c | For offer detail pages, an "Express Interest" button shall be shown to authenticated non-owners provided the offer has available slots and is not cancelled.                              | High     | Offer only    |
| FR-E31d | For request detail pages, a "Respond to Request" button shall be shown to authenticated non-owners provided no exchange has yet been initiated on the request.                           | High     | Request only  |
| FR-E31e | Clicking "Express Interest" or "Respond to Request" shall create the exchange in PENDING state per Feature 4 and open the private chat per Feature 6.                                   | High     |               |
| FR-E31f | The action button shall be hidden for anonymous users; attempting to interact shall redirect to the login page.                                                                          | High     |               |
| FR-E31g | The action button shall be hidden when the offer has no available slots (all slots in ACCEPTED or COMPLETED state) or when the listing is in CANCELLED state.                            | High     |               |
| FR-E31h | When the listing owner views their own offer or request, the system shall display an Interests panel listing all users who have expressed interest or responded, in place of the action button. | High     | Owner view    |
| FR-E31i | Each entry in the Interests panel shall show the user's display name, karma score, and member-since date as a clickable profile summary, and the current exchange status (PENDING / ACCEPTED / COMPLETED / CANCELLED) for that user. | High     | Owner view    |
| FR-E31j | Clicking a user entry in the Interests panel shall navigate to that user's public profile page.                                                                                         | Medium   | Owner view    |
| FR-E31k | The detail page shall include a Public Discussion tab hosting a comment section visible to all visitors; only authenticated users shall be able to post comments.                        | Medium   |               |
| FR-E31l | **Location Privacy & Disclosure:** For all in-person listings, the system shall apply a 500m "privacy blur" on public feeds and the detail page — displaying only an approximate area on the map. Precise coordinates, street addresses, or digital meeting links shall remain hidden from all users until their specific exchange or participation status is updated to ACCEPTED. | High     | In-person only |
| FR-E31m | The Interests panel shall include a **"Mark as Complete"** action (fallback per FR-E27i) next to each ACCEPTED in-person exchange, enabling the listing owner to manually trigger the COMPLETED state when QR code scanning is not possible. | High     | Owner view / In-person fallback |

### Nonfunctional Requirements

| Type        | Description                                                                                        | Priority |
|-------------|-----------------------------------------------------------------------------------------------------|----------|
| Performance | The offer or request detail page shall load within 2 seconds under normal load.                   | High     |
| Security    | Only authenticated users shall be able to initiate an exchange or post a public comment.          | High     |
| Security    | The Interests panel shall be visible only to the listing owner; other users shall not see it.     | High     |
| Security    | Precise location data for in-person listings shall never be transmitted to clients whose exchange status is below ACCEPTED. | High     |
| Usability   | The detail page shall be responsive and accessible on desktop and mobile devices.                 | Medium   |

## 1. Standard Services Evaluation (Offers & Needs)
> These requirements govern the 1-to-1 TimeBank transactions negotiated via the Handshake protocol.

* **FR-SRV-EVAL-31 (Trigger Condition):** The system shall unlock the feedback module for both the Provider and the Receiver strictly upon the mutual confirmation of a completed Handshake.
* **FR-SRV-EVAL-32 (Trait Selection):** The system shall require users to evaluate their counterpart using predefined categorical traits (Positive: Punctual, Helpful, Kind / Negative: Late, Unhelpful, Rude). (48 hours after the completed service?)
* **FR-SRV-EVAL-33 (Negative Trait Privacy):** The system shall record submitted negative traits internally to impact the Hot Score but must strictly hide them from all public user profiles.
* **FR-SRV-EVAL-34 (Comments):** The system shall allow users receiving the service to submit a written text review, which will be saved in a "post-transaction review" state and attached to the original service post.
* **FR-SRV-EVAL-35 (Hot Score Application):** The system shall immediately recalculate and update the evaluated user's Hot Score using the standard formula upon the submission of a review.


## 2. Events Module Evaluation
>These requirements dictate the asymmetric evaluation logic for Events.

* **FR-EVT-EVAL-36 (Evaluation Access - Revised):** The system shall restrict access to the Event evaluation module strictly to participants whose status is ATTENDED. Users whose status remains in JOINED or CHECK-IN are strictly barred from submitting reviews.
* **FR-EVT-ATT-37 (Manual Override - Revised):** The system shall provide the Organizer with a digital roster interface, allowing them to manually trigger a state transition for a participant from CHECK-IN to ATTENDED, bypassing the primary QR code scanning requirement.
* **FR-EVT-ATT-38 (No-Show State Transition):** Upon the Organizer marking an Event as COMPLETED, the system shall automatically sweep all participants who are still in the CHECK-IN state (having failed to scan the QR code or receive manual verification) and transition their status to NO-SHOW.
* **FR-EVT-ATT-39 (No-Show Penalty):** If a user accumulates three (3) NO-SHOW statuses within a rolling 90-day period, the system shall automatically restrict them from joining any future quota-limited events for a duration of 14 days.
* **FR-EVT-EVAL-40 (Average Aggregation):** Upon the closure of an Event's feedback window, the system shall calculate the mathematical average of all submitted positive and negative traits from verified participants. 


## 3. System-Wide Evaluation Windows
>These requirements define the temporal constraints for submitting feedback across the entire platform.

* **FR-EVAL-WIN-41 (48-Hour Constraint):** The system shall enforce a strict 48-hour "Feedback Window" that commences immediately upon the mutually confirmed completion of a Service Handshake or the official closure of an Event.
* **FR-EVAL-WIN-42 (Evaluation Lock):** The system shall permanently lock the evaluation module for a specific transaction or event exactly 48 hours after completion. No further reviews or trait selections shall be accepted.
* **FR-EVAL-WIN-43 (Score Processing):** Upon the closure of the 48-hour window for an Event, the system shall execute the final average calculation of all submitted traits and apply it to the Organizer's profile.
* **FR-EVAL-WIN-44 (Asynchronous Review Processing):** The system shall independently process and publish submitted reviews at the exact closure of the 48-hour Feedback Window. If User A submits a review but User B does not, the system shall successfully publish User A's review and update User B's Service Hot Score without requiring reciprocal feedback.

## 4. Event Hot Score & Comments
>These requirements decouple Event reputation from the TimeBank economy.

* **FR-EVT-HS-45 (Isolated Event Score):** The system shall maintain a distinct and separate "Event Hot Score" for users, which operates entirely independently from the standard TimeBank "Service Hot Score".
* **FR-EVT-HS-46 (Score Calculation Isolation):** The system shall calculate the mathematical average of all submitted Event traits (from verified attendees) and apply it only to the Organizer's "Event Hot Score." No event evaluations shall impact the standard TimeBank Service Hot Score.
* **FR-EVT-EVAL-47 (Optional Comments):** The system shall make text comments optional for participants evaluating an Event Organizer.
* **FR-EVT-EVAL-48 (Public Comment Display):** The system shall display all submitted Event comments publicly on the Organizer's profile, chronologically attached to the specific Event's historical record, to foster community transparency.

## 7. Event Cancellation & Penalties
>These requirements dictate the lifecycle of an Event prior to its start and enforce community accountability.

* **FR-EVT-CANC-49 (Zero Participant Cancellation):** The system shall allow an Organizer to cancel an Event at any time without penalty if the number of verified RSVPs/participants is exactly zero.
* **FR-EVT-CANC-50 (Standard Cancellation):** The system shall allow an Organizer to cancel an Event without penalty if there is at least one registered participant AND the cancellation occurs strictly more than 24 hours before the scheduled start time.
* **FR-EVT-CANC-51 (Late Cancellation Penalty):** The system shall allow an Organizer to cancel an Event within 24 hours of the scheduled start time (when participants are registered); however, the system shall automatically trigger a penalty.
* **FR-EVT-CANC-52 (Penalty Enforcement):** Upon a late cancellation penalty being triggered, the system shall automatically revoke the Organizer's privileges to create new Events for a period of exactly one month (30 days). Standard Services (Offers/Needs) shall remain unaffected by this ban.
FR-E-SPAM-01: "The system shall reject the creation of a listing if the authenticated user already has an active post with the same title, requiring the user to either edit the existing post or use a unique title."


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

# 5. Discovery, Search, and Ranking SRS

## 5.1 Homepage & Interface Architecture

- **FR-DIS-53 (Multi-Entity Dashboard):** The homepage shall feature three primary tabs: **Marketplace** (Offers/Needs), **Community** (Events), and **Discussions** (Forum).
    
- **FR-DIS-54 (Offline Resilience):** The mobile client shall cache data for active handshakes and joined events, ensuring users can access location details, instructions, and QR codes without an active internet connection.
    
- **FR-DIS-55 (Curation Layer):** Moderators shall have the ability to "Pin" or "Showcase" specific community events via the Admin Dashboard, placing them at the top of the "Featured" section.
    
- **FR-DIS-56 (Proximity-Based Discovery):** By default, the feed shall prioritize listings within a **10km radius** of the user's current GPS location.
    
- **FR-DIS-57 (Social Integration):** Users shall be able to **Follow** other members. Activity from followed users shall be highlighted in the discovery feed.
    

## 5.2 Ranking Logic & The Hot Score

The platform uses a dynamic ranking engine to balance quality, urgency, and community impact.

### FR-RANK-58: Service Hot Score (1-to-1)

For standard offers and needs, ranking prioritizes established quality and successful exchanges:

ScoreService​=(HoursExchanged​+2)1.5PositiveRep−NegativeRep+Comments​

### FR-RANK-59: Event & Group Hot Score (1-to-Many)

To prevent the "Long Event Penalty," the duration variable is fixed, and the formula focuses on verified community impact:

ScoreEvent​=(1+2)1.5Avg(PositiveTraits)−Avg(NegativeTraits)+VerifiedParticipants​

### FR-RANK-60: The "Filling the Gap" Multiplier

To maximize community utility, the system shall apply a **1.5x boost** to any listing (Event or Group Offer) that has reached **75% capacity** but is not yet full, flagging it as "Urgent: Last Spots."

### FR-RANK-61: Recency & Frequency Decay

The system shall calculate a **Similarity Score** for recurring events. If an event occurs frequently but lacks "Verified Attendance" growth, its ranking weight shall decay by 10% weekly to ensure fresh content remains visible.

## 5.3 Advanced Search & Social Graph

- **FR-SEA-62 (Weighted Semantic Search):** The search engine shall prioritize results based on a weighted hierarchy:
    
    1. **Title Match** (Weight 1.0)
        
    2. **Wikidata Tag Match** (Weight 0.8)
        
    3. **Social Proximity** (Weight 0.5 — Boosts results if the provider is followed by the user or their friends).
        
- **FR-SEA-63 (Graph-Powered Recommendations):** Utilizing a **Graph Database structure**, the recommendation engine shall suggest services based on "Friends-of-Friends" interactions and shared transaction histories.
    

## 5.4 Location-Based Visualization & Verification

- **FR-VIS-64 (PostGIS Privacy Blur):** For discovery, the map shall display a 500m "fuzzed" radius for all in-person listings. Exact coordinates are never transmitted to the client until a handshake is accepted.
    
- **FR-VER-65 (Dual-Factor Attendance):** Attendance verification requires **both** a successful QR code scan and a **GPS proximity check**; the user must be within 100m of the event's defined PostGIS coordinates for the scan to be valid.
    
- **FR-NOT-66 (Proximity Push):** The system may trigger push notifications for "Hot Events" or "Urgent Needs" when a user is within 2km of the listing.