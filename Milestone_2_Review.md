# Milestone Review - Customer Milestone 2 - Group 3

**Course:** SWE 574 — Software Development as a Team · **Group:** 3

**Repositories:** [SWE-574-3](https://github.com/SWE-574/SWE-574-3) (backend/frontend/mobile) · **Wiki:** [SWE-574-3 Wiki](https://github.com/SWE-574/SWE-574-3/wiki) · **Deployment:** [apiary.selmangunes.com](https://apiary.selmangunes.com/)

---

## Deliverables

*List and status of all deliverables added or updated between Customer Milestone 1 and Customer Milestone 2. Progress is categorized as: not started, in progress, or completed (completed means the feature is implemented, tested, documented, and deployed).*

| Deliverable | Description | Change since CM1 | Location | Status |
|---|---|---|---|---|
| Software Requirements Specification (SRS) | Updated with customer feedback from CM1 demo: photo attachments in reviews, refined evaluation window rules, clarified login/registration requirements. See [SRS](https://github.com/SWE-574/SWE-574-3/wiki/Software-Requirements-Specification). | Updated | Wiki | Completed |
| Customer Milestone 2 Demo Scenario | End-to-end demo script covering forum → event → check-in → evaluation → review flows, written and enhanced ahead of the April 14 presentation. See [Milestone-2-scenario](https://github.com/SWE-574/SWE-574-3/wiki/Milestone-2-scenario). | New | Wiki | Completed |
| Weekly Reports and Meeting Notes | Continued; March 27 meeting notes document the requirements review process and feature assignments for this milestone. | Updated | Wiki | Ongoing |
| Milestone Review | Customer Milestone 2 synthesis and reflection report (this document). | New | Wiki | Completed |
| Individual Contributions | Member-level substantiated contribution reports for CM1–CM2 period. | New | Wiki | Completed |
| Admin Panel — User Detail View (FR-03b) | New admin page showing comprehensive user data (profile, karma, time balance, activity, transactions). Missing in CM1, implemented in CM2. | New | Repository | Completed |
| Admin Panel — Role Assignment (FR-03d) | New `PATCH /api/users/{id}/assign-role/` endpoint and UI for superadmin to promote/demote users. Missing in CM1, implemented in CM2. | New | Repository | Completed |
| Review Photo Attachments | New `CommentMedia` model, MinIO upload pipeline, and lightbox UI allowing up to 3 images per evaluation comment. | New | Repository | Completed |
| Event Review Visibility Fix | Fixed event reviews not appearing in user profile history and reviews sections; added evaluation-pending status indicator. | Fixed | Repository | Completed |
| Backend Test Gap Closure | Integration and unit tests closing gaps across FR-01, FR-03, FR-04, FR-08, FR-09, FR-14, FR-15, FR-16, FR-17 identified post-CM1. | New | Repository | Completed |
| Frontend E2E Test Gap Closure | Playwright E2E tests for authentication, admin panel, forum, and service/event evaluation — all new since CM1. | New | Repository | Completed |
| Mobile App — Forum Module (FR-04) | Full forum implementation in React Native (categories, topic list, topic detail, create/edit/delete, report flow). Not present in CM1. | New | Repository | Completed |
| Report Handling Fixes | Backend timing rules for event participant reports; `remove_from_event` admin action; report entry points on chat and service detail pages. | Fixed | Repository | Completed |

*Note:* Deliverables carried over unchanged from CM1 (UML diagrams, project plan, communication plan, RACI) are not listed here. The reflection section identifies remaining partial areas.

---

### UX Design

*UX design with a focus on the domain-specific nature of the features.*

The Hive's UX reflects the domain-specific nature of a time-banking and community service platform. Key design decisions for Milestone 2:

- **Admin user detail page:** A full-page admin view (`/admin/users/:id`) consolidates profile info, karma sparkline, time balance, activity history, transaction log, and role management into a single scrollable layout. This mirrors the operational workflow of a community moderator reviewing a flagged user without jumping between screens.
- **Review photo attachments:** Images in evaluation comments are displayed as inline thumbnails with a lightbox viewer, matching the review UX of community platforms. The upload flow is progressively disclosed (button appears only in evaluation mode) to avoid visual noise on read-only review cards.
- **Event review grouping in profile:** On the user profile, event organizer reviews are grouped by event in collapsible cards rather than mixed into a flat list. This reflects the domain distinction between a service-level evaluation and an event-level experience.
- **Evaluation pending indicator:** Completed events in the History tab display a blue "Evaluation Pending" badge when the evaluation window is still open, giving users a clear time-sensitive action cue.
- **Mobile forum:** Category and topic list screens use consistent spacing and typography with the web client. The report and edit/delete flows are surfaced via long-press and action sheet patterns, following platform conventions for React Native.

---

### Standards

*Description of the standard(s) being utilized, with examples. Standards established at CM1 (REST conventions, Conventional Commits, GitHub flow) continued unchanged; new or notably extended standards in this milestone are listed below.*

- **pytest and factory-boy (extended):** Backend tests use pytest with factory-boy fixtures for deterministic test data. A new team rule formalised after CM1 requires integration tests to hit the real PostgreSQL + PostGIS database — no mock database is permitted. This was applied across all test-gap closure PRs in this milestone (#343, #345, #346, #350, #351).
- **Playwright E2E testing (new):** Frontend E2E tests use Playwright, newly added this milestone for authentication, admin panel, forum, and evaluation flows. Tests run in CI via GitHub Actions on every PR targeting `dev`.
- **S3-compatible media storage (new):** Review photo attachments follow the S3 multipart upload convention against MinIO. Server-side validation enforces allowed MIME types (`image/jpeg`, `image/png`, `image/gif`, `image/webp`) and a 10 MB per-file cap at the API layer before the object is written to storage.
- **Role-based permission enforcement (extended):** New admin endpoints introduced this milestone (`GET /api/admin/users/{id}/`, `PATCH /api/users/{id}/assign-role/`) enforce a two-tier check: `is_staff` for admin access, plus a superadmin flag for role assignment. Permission failures return 403 with a structured error body.

---

### API Documentation

*API documentation with examples.*

Key new or extended endpoints introduced in this milestone:

#### `GET /api/admin/users/{id}/`
Returns comprehensive user data for the admin user detail page. Accessible to admin and superadmin only (403 for all others).

**Example response (200 OK):**
```json
{
  "id": 42,
  "username": "elif",
  "email": "elif@demo.com",
  "role": "user",
  "karma": 87,
  "time_balance": { "available": 5.5, "blocked": 1.0 },
  "recent_activity": [...],
  "penalty_history": []
}
```

#### `PATCH /api/users/{id}/assign-role/`
Promotes or demotes a user's platform role. Accessible to superadmin only. Audit columns (`role_assigned_by`, `role_assigned_at`) are written atomically.

**Example call:**
```
PATCH /api/users/42/assign-role/
Authorization: Bearer <superadmin-token>
Content-Type: application/json

{ "role": "moderator" }
```

**Example response (200 OK):**
```json
{
  "id": 42,
  "username": "elif",
  "role": "moderator",
  "is_staff": true
}
```

#### `GET /api/admin/users/{id}/transactions/`
Paginated, filterable transaction history for a specific user. Used on the admin user detail page transaction tab.

#### `POST /api/reputation/add-review/` *(extended)*
Now accepts up to 3 image attachments (JPG/PNG/GIF/WebP, ≤10 MB each). Images are stored in MinIO and returned as URLs in the comment object. Also fixed: submitting images to an already-saved text review no longer returns "Review already submitted".

#### `ForumTopicViewSet` — `most_active` sort *(extended)*
Added `?ordering=most_active` to the forum topic list endpoint, sorting by comment count descending. Fixed a pre-existing bug where this sort order was declared but not correctly applied in the queryset.

---

## Testing

*The general test plan for the project, describing your product's testing strategy (e.g., unit testing, integration testing, mock data).*

### Test Strategy

The Hive uses a three-layer test approach:

1. **Backend unit tests** (`backend/api/tests/unit/`) — test individual model methods, utility functions, and serializer logic in isolation with factory-boy fixtures and no external services.
2. **Backend integration tests** (`backend/api/tests/integration/`) — test API endpoints end-to-end against a real PostgreSQL/PostGIS database and Redis. No mock database is used. Test isolation is achieved via Django's `TestCase` transaction rollback.
3. **Frontend E2E tests** (`frontend/tests/e2e/`) — Playwright tests that exercise full browser flows against a running stack. Run in CI on every PR to `dev`.
4. **Mobile unit tests** (`mobile-client/`) — Jest tests for individual components and hooks.

A key decision from Milestone 1 was to ban mock databases in integration tests after discovering mock/prod divergence masked a broken migration. All integration tests now hit a real database.

### Milestone 2 Test Coverage Additions

Milestone 2 closed the largest test gaps identified during the post-Milestone-1 requirements review:

| Test Area | PR | Issues |
|---|---|---|
| Authentication — logout, session persistence, route protection E2E | #343 | #220, #221 |
| Admin panel — audit log immutability, forum lock/pin, featured events, penalty listing, E2E flows | #345 | #199–203 |
| Forum — most-active sort, reporting, admin moderation, deleted-user placeholder, latency/read-state | #346 | #222–226 |
| Service evaluation — NegativeRep privacy E2E, hot-score window-close integration | #350 | #204, #205 |
| Event evaluation / evaluation window — window-close exactly-once, event trait isolation, blocked-state evaluation, mark-attended transitions | #351 | #206–213, #227–231 |
| Review photo attachments — upload, render, validation | #382 | #187 |
| Feature 17 (ranking/hot score) | #320 | — |
| Feature 6, 7, 8, 9, 13 tests | #256, #287, #294, #296, #297 | — |

*Test reports are generated via `make coverage` (backend HTML report) and Playwright HTML reporter.*

---

## Planning and Team Process

*Describe any changes made since Milestone 1 or planned for the future to improve the development process. Explain the impact of these changes.*

### Changes Since Milestone 1

- **Requirements review before implementation:** After Milestone 1, we ran a structured requirements validation pass (issues #194–#196) where each team member was assigned a feature cluster to review against the existing implementation. This identified the admin panel gaps (FR-03b, FR-03d missing entirely) and the bulk of the Feature 14–16 test gaps before any new development began. This prevented requirement drift during Milestone 2.
- **SRS updates before coding:** Customer feedback from the Milestone 1 demo was converted into explicit SRS deltas (e.g. photo attachment requirement, evaluation window rule clarifications) before the corresponding implementation PRs were opened.
- **Monorepo consolidation:** The mobile client was migrated from a Git submodule to the main monorepo (PR #191) at the start of this milestone, enabling unified CI and shared tooling.

### Plan for Completing the Project

- Close remaining partial features: FR-18 (penalty management flow), FR-19 (offline cache, social graph recommendations).
- Increase mobile feature parity with web, focusing on offer/request/event creation and evaluation flows.
- Address any gaps or new requirements identified from Milestone 2 customer feedback before implementation begins.

*Detailed project plan and timeline:* [Project Plan]() · [GitHub Issues](https://github.com/SWE-574/SWE-574-3/issues)

---

## Evaluation

### Summary of Customer Feedback and Reflections

*A summary of customer feedback and reflections.*

> *(To be filled in after the April 14 customer presentation. Summarize what the customer highlighted as strong points, what they flagged as missing or unclear, and any explicit requirement changes requested.)*

### Evaluation of the Status of Deliverables

*Evaluation of the status of deliverables and their impact on your project plan (reflection).*

For Milestone 2, we closed the main implementation gaps from Milestone 1 (admin panel user detail and role assignment), resolved a large test gap across six features, delivered the full forum module on mobile, and added photo upload support to reviews. The requirements review process at the start of the milestone helped ensure we addressed the right things before expanding scope.

The main area that remains partial is the HiveMind ranking/discovery slice (FR-17e–17h at full formula level, FR-19b mobile offline cache, FR-19e/g social graph recommendations) and the complete event penalty-management flow (FR-18d–f). These will be prioritized in the next cycle.

### Evaluation of Tools and Processes

*Evaluation of tools and processes used to manage your team project.*

The GitHub Issues/PR workflow, wiki documentation, and CI pipeline continued to support structured collaboration. The additions of the requirements review process and the upfront demo scenario significantly reduced late-milestone surprises compared to Milestone 1.

Remaining process weaknesses: some PRs accumulated large diffs due to migration conflict resolution overhead (PR #382 required three fix commits for the migration dependency chain). In the next cycle, we will enforce shorter-lived branches and more frequent rebases onto `dev` to reduce merge friction.

---

## Requirements Addressed in This Milestone

*List the requirements addressed between Customer Milestone 1 and Customer Milestone 2 (details also in individual contributions). All features fully implemented and verified at CM1 remain in place; this table covers only new implementations, gap closures, and SRS-driven additions since March 9, 2026.*

| Feature | SRS refs | Milestone 2 additions |
|---|---|---|
| 1 – Login / Authentication | FR-01b, FR-01c, FR-01d, NFR-01d | Added integration test for logout/cookie invalidation; added frontend E2E for route protection and session persistence |
| 3 – Admin Panel | FR-03b, FR-03d, FR-03e, FR-03f | Implemented missing admin user profile detail view and role assignment endpoint; added integration tests for forum lock/pin operations and audit log immutability |
| 4 – Forum / Community | FR-04a, FR-04e, FR-04f, FR-04g, NFR-04a, NFR-04c | Added most-active sort; added integration/E2E tests for reporting, admin moderation, deleted-user placeholder, latency/read-state; implemented full forum module in mobile client |
| 14 – Service Evaluation | FR-14c, FR-14f, NFR-14c | E2E test verifying NegativeRep is never exposed publicly; integration test for hot-score recalculation at window close |
| 15 – Event Evaluation | FR-15b, FR-15c, FR-15d, FR-15e, FR-15f | Integration tests for blocked evaluation states, mark-attended/complete-event transitions, organizer comment history, event trait isolation from Service Hot Score |
| 16 – Evaluation Window Rules | FR-16c, FR-16e, NFR-16a, NFR-16b | Exactly-once score processing test; window-close timing proof; appropriate context scoping tests |
| 17 – Ranking and Hot Score | FR-17b, FR-17h | Capacity multiplier isolation test; E2E for hot-score sort order stability |
| New – Review Photo Attachments | (SRS updated Apr 11) | `CommentMedia` model; MinIO upload pipeline; lightbox viewer in frontend and mobile; event review visibility fix |

---

## Individual Contributions

*This section should only include contributions made between Customer Milestone 1 and Customer Milestone 2. Provide relevant references (pull requests, issues) on GitHub.*

---

### Member: M.Zeynep Çakmakcı (mzyavuz)

**Responsibilities:**
- Admin panel completions: user profile detail view and role assignment (FR-03b, FR-03d)
- Test gap analysis and implementation across Features 1, 3, 4, 14, 15, 16, 17 (authentication, admin panel, forum, service evaluation, event evaluation, evaluation window rules, ranking)
- Full forum module implementation in the mobile client (FR-04, React Native)
- Event review improvements: visibility fixes and photo attachment support in reviews
- Report handling fixes (report flow for services and events, event participant removal)
- Mobile monorepo migration (submodule → monorepo)

**Main contributions:**
Between Customer Milestone 1 and Customer Milestone 2, I contributed 10 merged PRs spanning the backend (Django REST Framework), frontend (Playwright E2E and React), and mobile (React Native / Expo) layers. Key highlights include completing the two missing admin panel features (user detail view and role assignment), implementing the entire forum module from scratch in the mobile client, closing a large test gap across six features with integration and E2E tests, and adding photo upload support to reviews (both the backend model changes and the UI in frontend and mobile) while also fixing event reviews not appearing in the profile/history sections.

**API contributions:**

Other endpoints I developed or extended in this milestone period:

- `GET /api/admin/users/{id}/` — Admin user profile detail view; returns comprehensive user data (profile, karma, time balance, recent activity, transaction history) accessible only to admin/superadmin accounts. Implemented with `AdminUserDetailSerializer`. (PR #344, issue #197)
- `GET /api/admin/users/{id}/transactions/` — Paginated, filterable transaction history for a specific user, used on the admin user detail page. (PR #344)
- `POST /api/reputation/add-review/` — Extended to accept up to 3 image attachments (JPG/PNG/GIF/WebP, ≤10 MB each) via a new `CommentMedia` model backed by MinIO object storage; also fixed a bug where re-submission rejected image-only updates when the text review already existed. (PR #382, issue #187)
- Event participant report validation — Extended backend report validation logic to distinguish timing rules: `no_show` reports allowed only from event start until 24 h after; chat/behavior reports (harassment, spam, etc.) allowed immediately. Added `remove_from_event` admin resolution capability. (PR #190, issues #184, #185)
- `ForumTopicViewSet` — Added `most_active` sort order (by comment count) to the topic list endpoint and fixed incorrect ordering logic. (PR #346, issue #222)

Complex endpoint — `PATCH /api/users/{id}/assign-role/`:

Implemented in PR #344 (resolves issues #198, #174). This endpoint allows a superadmin to promote or demote a user's platform role (e.g., to `moderator` or back to regular user). It is only accessible to superadmin accounts, validates the role value against an allowed set, and updates `is_staff` and the user's role field atomically. Audit columns (`role_assigned_by`, `role_assigned_at`) are written in the same transaction.

**Example call:**
```
PATCH /api/users/42/assign-role/
Authorization: Bearer <superadmin-token>
Content-Type: application/json

{ "role": "moderator" }
```

**Example response (200 OK):**
```json
{
  "id": 42,
  "username": "elif",
  "email": "elif@demo.com",
  "role": "moderator",
  "is_staff": true
}
```

**Context / scenario:** Used from the Admin Panel → User Detail page. When a superadmin views a user's profile in the admin panel, they can click "Assign Role" to elevate that user to moderator. Moderators then gain permissions to lock/pin forum topics, remove flagged content, and manage event reports. The endpoint is paired with the admin user detail view (`GET /api/admin/users/{id}/`) implemented in the same PR.

**Code-related significant issues:**

1. **#187 / PR #382** — *Allow adding images to reviews*: Added a new `CommentMedia` model and MinIO-backed upload pipeline so that users can attach photos when submitting service or event evaluations. Implemented lightbox display in the frontend review section and in the mobile review flow. Also fixed event reviews not appearing in the user's reviews history and profile page (#362), and added evaluation-pending status to the profile history (#352). Required consolidating several conflicting migrations from parallel branches.

2. **#197, #198 / PR #344** — *Admin user profile detail view and admin role assignment*: Implemented the missing `GET /api/admin/users/{id}/` endpoint and corresponding admin panel UI page showing full user details (stats, penalty history, role). Added the `PATCH /api/users/{id}/assign-role/` endpoint. This closed a gap flagged during requirements review (issue #195).

3. **#222–226 / PR #346** — *Feature 4 forum test gaps and gap implementations*: Added "most active" sort order to the forum topics API (backend change + serializer), then wrote comprehensive integration and Playwright E2E tests for forum reporting, admin moderation (lock/unlock/restore), deleted-user placeholder strategy, and forum latency/read-state reliability (NFR-04a, NFR-04c).

4. **#204, #205 / PR #350** — *Feature 14 service evaluation E2E coverage*: Added explicit E2E tests verifying that `NegativeRep` is never exposed on public frontend endpoints (NFR-14c), and an isolated integration test for service hot-score recalculation at evaluation window close (FR-14f).

5. **#206–213, #227–231 / PR #351** — *Feature 15 and 16 missing test implementation*: Closed the bulk of the evaluation window test gap — event trait mutation regression, window-close exactly-once score processing (NFR-16a, NFR-16b), appropriate evaluation context scoping (FR-16c), blocked event evaluation in ACCEPTED/NO_SHOW statuses (FR-15b), endpoint-level transition tests for mark-attended and complete-event (FR-15c/d), organizer event comment history (FR-15e), and fallback evaluation parity (FR-09g, FR-08i).

6. **#232–237, #337–341 / PR #347** — *Mobile forum module (FR-04)*: Implemented the complete forum feature in the React Native mobile client from scratch: forum home/category screen, topic list with category filter and sort, topic detail with comment posting, create-topic flow, edit/delete for own topics and comments, and report flow for topics and comments.

**Management-related significant issues:**

1. **#194** — *Assign and Review System Requirements*: Coordinated the team-wide requirements review process, distributing features among team members and tracking completion of all requirement validation issues in this milestone.

2. **#195** — *Requirements Review: Admin Panel Requirements Validation*: Reviewed all admin panel requirements (FR-03a–FR-03f) against the existing implementation and identified that FR-03b (user detail view) and FR-03d (role assignment endpoint) were completely missing, which directly drove issues #197 and #198.

3. **#196** — *Requirements Review: Post Service Evaluation Requirements Validation*: Reviewed FR-14, FR-15, FR-16 requirements, identified the test gaps (missing evaluation window tests, missing NegativeRep privacy E2E), and created the tracking issues #204–213, #227–231 that were subsequently resolved in PRs #350 and #351.

**Pull requests:**

PRs I created:

| PR | Title | Merged | Merged by me? | Resolves |
|----|-------|--------|:-------------:|---------|
| [#191](https://github.com/SWE-574/SWE-574-3/pull/191) | chore: migrate mobile-client from submodule to monorepo | Mar 14 | Yes | — |
| [#190](https://github.com/SWE-574/SWE-574-3/pull/190) | fix(report): add report handling and event participant removal | Mar 23 | No | #184, #185 |
| [#343](https://github.com/SWE-574/SWE-574-3/pull/343) | test(auth): integration and E2E tests for auth and session management | Apr 4 | No | #220, #221 |
| [#351](https://github.com/SWE-574/SWE-574-3/pull/351) | test/feature 15-16: missing test implementation | Apr 4 | No | #206–213, #227–231 |
| [#344](https://github.com/SWE-574/SWE-574-3/pull/344) | feat(admin): admin user profile detail view and admin role assignment | Apr 6 | No | #197, #198, #174 |
| [#350](https://github.com/SWE-574/SWE-574-3/pull/350) | test(evaluation): E2E coverage for Feature 14 service evaluation | Apr 6 | No | #204, #205 |
| [#345](https://github.com/SWE-574/SWE-574-3/pull/345) | test(admin): admin panel E2E tests, user detail, and follow system | Apr 9 | No | #199–203 |
| [#346](https://github.com/SWE-574/SWE-574-3/pull/346) | test(forum): Feature 4 E2E tests and gap implementations | Apr 9 | No | #222–226 |
| [#347](https://github.com/SWE-574/SWE-574-3/pull/347) | feat(forum)[mobile]: implement full forum module in mobile client | Apr 11 | No | #232–237, #337–341 |
| [#382](https://github.com/SWE-574/SWE-574-3/pull/382) | feat(reviews): fix event review visibility and add photo uploads to reviews | Apr 11 | No | #187, #352, #362 |

PRs I reviewed:

| PR | Title | Merged | Merged by me? | My Review |
|----|-------|--------|:-------------:|-----------|
| [#256](https://github.com/SWE-574/SWE-574-3/pull/256) | Tests/feature 6 test implementation | Mar 30 | No | Reviewed |
| [#287](https://github.com/SWE-574/SWE-574-3/pull/287) | Tests/feature 7 test implementation | Mar 30 | No | Reviewed |
| [#294](https://github.com/SWE-574/SWE-574-3/pull/294) | Tests/feature 8 test implementation | Mar 30 | No | Reviewed |
| [#296](https://github.com/SWE-574/SWE-574-3/pull/296) | Tests/feature 9 implementation tests | Mar 30 | No | Changes requested |
| [#297](https://github.com/SWE-574/SWE-574-3/pull/297) | Tests/feature 13 test implementations | Mar 30 | No | Reviewed |
| [#331](https://github.com/SWE-574/SWE-574-3/pull/331) | Setup architecture, folder structure and tooling for mobile project | Mar 30 | No | Approved |
| [#270](https://github.com/SWE-574/SWE-574-3/pull/270) | feat: add integration tests for event handshake endpoints | Apr 1 | Yes | Approved |
| [#342](https://github.com/SWE-574/SWE-574-3/pull/342) | Feature/20 follow system | Apr 1 | Yes | Approved |
| [#320](https://github.com/SWE-574/SWE-574-3/pull/320) | feat(tests): feature 17 test gap | Apr 6 | Yes | Approved |
| [#327](https://github.com/SWE-574/SWE-574-3/pull/327) | feat: implement xfail tests for QR and GPS check-in validation | Apr 6 | No | Approved |
| [#260](https://github.com/SWE-574/SWE-574-3/pull/260) | feat(tests): enhance chat and handshake integration tests | Apr 6 | Yes | Approved |
| [#380](https://github.com/SWE-574/SWE-574-3/pull/380) | Feature/featured section | Apr 11 | Yes | Changes requested |
| [#386](https://github.com/SWE-574/SWE-574-3/pull/386) | Fix/mobile messages | Apr 11 | No | Approved |
| [#411](https://github.com/SWE-574/SWE-574-3/pull/411) | feat(mvp2): MVP 2 readiness | Apr 12 | No | Reviewed |

**Conflicts encountered:** PR #382 had the most significant merge friction. Several parallel branches had added migrations simultaneously, causing a broken dependency chain. This was resolved by consolidating the conflicting migrations into merge migrations across three fix commits before the final merge. PRs #345 and #346 also required rebasing onto dev mid-review as concurrent feature branches had landed in the meantime.

**Additional information:**
- **Mobile monorepo migration (PR #191):** Moved the `mobile-client` from a separate Git submodule into the main repository. This eliminated the two-repo contributor workflow, enabled unified CI, and allowed shared tooling configuration (ESLint, Prettier) to apply to mobile code. This was a prerequisite for the mobile forum work in PR #347.
- **Forum sort bug fix:** While writing the forum E2E tests in PR #346, identified and fixed a backend bug in `ForumTopicViewSet` where the "most active" sort was not correctly ordering results. The fix was included in the same PR alongside the tests.
- **Inline forum topic editing (backend):** Implemented inline editing for forum topics including server-side validation in serializers (included in PR #346 scope).
- **Customer Milestone 2 demo scenario:** Designed and wrote the full demo scenario for the Customer Milestone 2 presentation (wiki: `Milestone-2-scenario.md`), collaborating with Selman and Yusuf on the implementation. The scenario covers characters, scenes, and end-to-end user flows demonstrated during the April 14 presentation. Enhanced it the day before the demo with detailed check-in window explanation and evaluation trait walkthroughs.
- **SRS updates:** Updated `Software-Requirements-Specification.md` to document the new photo attachment requirement for reviews/evaluations (Apr 11), and refined login/registration/password-reset requirements and evaluation score recalculation rules (Apr 7).
- **Admin Panel Traceability Matrix:** Created `Admin-Panel-Traceability-Matrix.md` (Mar 18) mapping all FR-03 requirements to their implementation evidence, used to drive the requirements validation issue (#195) and identify gaps.
- **Meeting and course notes:** Documented the March 27 team meeting notes (requirements review process and feature assignments) and contributed two rounds of course notes covering customer presentation fundamentals, mobile-first UX design principles, recommendation algorithm details, and feature clarifications (Mar 30, Apr 7).

---

### Member: [Name] ([GitHub username])

*(To be filled in by the team member.)*

**Responsibilities:** ...

**Main contributions:** ...

**API contributions:** ...

**Code-related significant issues:** ...

**Management-related significant issues:** ...

**Pull requests:** ...

**Additional information:** ...

---

### Member: [Name] ([GitHub username])

*(To be filled in by the team member.)*

**Responsibilities:** ...

**Main contributions:** ...

**API contributions:** ...

**Code-related significant issues:** ...

**Management-related significant issues:** ...

**Pull requests:** ...

**Additional information:** ...

---

### Member: [Name] ([GitHub username])

*(To be filled in by the team member.)*

**Responsibilities:** ...

**Main contributions:** ...

**API contributions:** ...

**Code-related significant issues:** ...

**Management-related significant issues:** ...

**Pull requests:** ...

**Additional information:** ...

---

### Member: [Name] ([GitHub username])

*(To be filled in by the team member.)*

**Responsibilities:** ...

**Main contributions:** ...

**API contributions:** ...

**Code-related significant issues:** ...

**Management-related significant issues:** ...

**Pull requests:** ...

**Additional information:** ...
