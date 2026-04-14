Member: M.Zeynep Çakmakcı (mzyavuz)

Responsibilities:
- Admin panel completions: user profile detail view and role assignment (FR-03b, FR-03d)
- Test gap analysis and implementation across Features 1, 3, 4, 14, 15, 16, 17 (authentication, admin panel, forum, service evaluation, event evaluation, evaluation window rules, ranking)
- Full forum module implementation in the mobile client (FR-04, React Native)
- Event review improvements: visibility fixes and photo attachment support in reviews
- Report handling fixes (report flow for services and events, event participant removal)
- Mobile monorepo migration (submodule → monorepo)

Main contributions:
Between Customer Milestone 1 and Customer Milestone 2, I contributed 10 merged PRs spanning the backend (Django REST Framework), frontend (Playwright E2E and React), and mobile (React Native / Expo) layers. Key highlights include completing the two missing admin panel features (user detail view and role assignment), implementing the entire forum module from scratch in the mobile client, closing a large test gap across six features with integration and E2E tests, and adding photo upload support to reviews (both the backend model changes and the UI in frontend and mobile) while also fixing event reviews not appearing in the profile/history sections.

API contributions:
Other endpoints I developed or extended in this milestone period (without full examples):

- `GET /api/admin/users/{id}/` — Admin user profile detail view; returns comprehensive user data (profile, karma, time balance, recent activity, transaction history) accessible only to admin/superadmin accounts. Implemented with `AdminUserDetailSerializer`. (PR #344, issue #197)
- `GET /api/admin/users/{id}/transactions/` — Paginated, filterable transaction history for a specific user, used on the admin user detail page. (PR #344)
- `POST /api/reputation/add-review/` — Extended to accept up to 3 image attachments (JPG/PNG/GIF/WebP, ≤10 MB each) via a new `CommentMedia` model backed by MinIO object storage; also fixed a bug where re-submission rejected image-only updates when the text review already existed. (PR #382, issue #187)
- `GET /api/reports/` (event participant report validation) — Extended backend report validation logic to distinguish timing rules: `no_show` reports allowed only from event start until 24 h after; chat/behavior reports (harassment, spam, etc.) allowed immediately. Added `remove_from_event` admin resolution capability. (PR #190, issues #184, #185)
- Forum `ForumTopicViewSet` — Added `most_active` sort order (by comment count) to the topic list endpoint and fixed incorrect ordering logic for this sort option. (PR #346, issue #222)

Complex endpoint — `PATCH /api/users/{id}/assign-role/`:

Implemented in PR #344 (resolves issues #198, #174). This endpoint allows a superadmin to promote or demote a user's platform role (e.g., to `moderator` or back to regular user). It is only accessible to superadmin accounts, validates the role value against an allowed set, and updates `is_staff` and the user's role field atomically. Audit columns (`role_assigned_by`, `role_assigned_at`) are written in the same transaction.

**Example call:**
```
PATCH /api/users/42/assign-role/
Authorization: Bearer <superadmin-token>
Content-Type: application/json

{
  "role": "moderator"
}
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

**Context / scenario:** Used from the Admin Panel → User Detail page. When a superadmin views a user's profile in the admin panel, they can click "Assign Role" to elevate that user to moderator. Moderators then gain permissions to lock/pin forum topics, remove flagged content, and manage event reports. The endpoint is paired with the admin user detail view (`GET /api/admin/users/{id}/`) which was also implemented in the same PR.

Code-related significant issues:

1. **#187 / PR #382** — *Allow adding images to reviews*: Added a new `CommentMedia` model and MinIO-backed upload pipeline so that users can attach photos when submitting service or event evaluations. Implemented lightbox display in the frontend review section and in the mobile review flow. Also fixed event reviews not appearing in the user's reviews history and profile page (#362), and added evaluation-pending status to the profile history (#352). Required consolidating several conflicting migrations from parallel branches.

2. **#197, #198 / PR #344** — *Admin user profile detail view and admin role assignment*: Implemented the missing `GET /api/admin/users/{id}/` endpoint and corresponding admin panel UI page showing full user details (stats, penalty history, role). Added the `PATCH /api/users/{id}/assign-role/` endpoint (see API contributions). This closed a gap flagged during requirements review (issue #195).

3. **#222–226 / PR #346** — *Feature 4 forum test gaps and gap implementations*: Added "most active" sort order to the forum topics API (backend change + serializer), then wrote comprehensive integration and Playwright E2E tests for forum reporting, admin moderation (lock/unlock/restore), deleted-user placeholder strategy, and forum latency/read-state reliability (NFR-04a, NFR-04c).

4. **#204, #205 / PR #350** — *Feature 14 service evaluation E2E coverage*: Added explicit E2E tests verifying that `NegativeRep` is never exposed on public frontend endpoints (NFR-14c), and an isolated integration test for service hot-score recalculation at evaluation window close (FR-14f).

5. **#206–213, #227–231 / PR #351** — *Feature 15 and 16 missing test implementation*: Closed the bulk of the evaluation window test gap — event trait mutation regression (confirming event traits do not affect Service Hot Score), window-close exactly-once score processing (NFR-16a, NFR-16b), appropriate evaluation context scoping (FR-16c), blocked event evaluation in ACCEPTED/NO_SHOW statuses (FR-15b), endpoint-level transition tests for mark-attended and complete-event (FR-15c/d), organizer event comment history (FR-15e), and fallback evaluation parity (FR-09g, FR-08i).

6. **#232–237, #337–341 / PR #347** — *Mobile forum module (FR-04)*: Implemented the complete forum feature in the React Native mobile client from scratch: forum home/category screen, topic list with category filter and sort, topic detail with comment posting, create-topic flow, edit/delete for own topics and comments, and report flow for topics and comments.

Management-related significant issues:

1. **#194** — *Assign and Review System Requirements*: Coordinated the team-wide requirements review process, distributing features among team members and tracking completion of all requirement validation issues in this milestone.

2. **#195** — *Requirements Review: Admin Panel Requirements Validation*: Reviewed all admin panel requirements (FR-03a–FR-03f) against the existing implementation and identified that FR-03b (user detail view) and FR-03d (role assignment endpoint) were completely missing, which directly drove issues #197 and #198.

3. **#196** — *Requirements Review: Post Service Evaluation Requirements Validation*: Reviewed FR-14, FR-15, FR-16 requirements, identified the test gaps (missing evaluation window tests, missing NegativeRep privacy E2E), and created the tracking issues #204–213, #227–231 that were subsequently resolved in PRs #350 and #351.

Pull requests:

**PRs I created:**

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

**PRs I reviewed:**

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

Additional information:
- **Mobile monorepo migration (PR #191):** Moved the `mobile-client` from a separate Git submodule into the main repository. This eliminated the two-repo contributor workflow, enabled unified CI, and allowed shared tooling configuration (ESLint, Prettier) to apply to mobile code. This was a prerequisite for the mobile forum work in PR #347.
- **Forum sort bug fix:** While writing the forum E2E tests in PR #346, identified and fixed a backend bug in `ForumTopicViewSet` where the "most active" sort was not correctly ordering results. The fix was included in the same PR alongside the tests.
- **Inline forum topic editing (backend):** Implemented inline editing for forum topics including server-side validation in serializers, discovered during the mobile forum implementation work (included in PR #346 scope).
- **Customer Milestone 2 demo scenario:** Designed and wrote the full demo scenario for the Customer Milestone 2 presentation (wiki: `Milestone-2-scenario.md`), collaborating with Selman and Yusuf on the implementation. The scenario covers characters, scenes, and end-to-end user flows demonstrated during the April 14 presentation. Enhanced it the day before the demo with detailed check-in window explanation and evaluation trait walkthroughs.
- **SRS updates:** Updated `Software-Requirements-Specification.md` to document the new photo attachment requirement for reviews/evaluations (Apr 11), and refined login/registration/password-reset requirements and evaluation score recalculation rules (Apr 7).
- **Meeting and course notes:** Documented the March 27 team meeting notes (requirements review process and feature assignments) and contributed two rounds of course notes covering customer presentation fundamentals, mobile-first UX design principles, recommendation algorithm details, and feature clarifications (Mar 30, Apr 7).
