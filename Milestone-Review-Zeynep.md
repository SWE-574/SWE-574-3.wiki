# Milestone Review
This report is a synthesis and reflection of your work so far. It should be based on the software artifacts produced and your reflections on the process. Customer milestones allow you to align your work with the customer's expectations and adjust your plan accordingly.

## A summary of the project status and any changes planned for moving forward

### Project Overview

**The Hive** is a community-driven time-banking and service exchange platform. Members offer and request skills and services — teaching a language, helping with a repair, organising a workshop — and the value of each exchange is tracked in time credits rather than money. The goal is to lower barriers to mutual aid and build trust within a community.

This report covers **Customer Milestone 1 (M1)**, delivered in March 2026 as part of the SWE 574 course. M1 represents the first pre-release of the platform, demonstrating end-to-end functionality across the core user journeys and providing a working deployment for the customer demo.

---

### What Has Been Delivered (M1)

The following capabilities were implemented and verified through a full end-to-end demo scenario:

| Feature | Description |
|---|---|
| **Authentication & Roles** | Secure sign-up, login, and JWT-based session management. Separate roles for regular users and administrators. |
| **User Profiles** | Public profiles with time credit balance, reputation score, and service history. Users can edit their own profile. |
| **Forum** | Threaded posts and comments organised by category. Includes moderation tools and a user reporting mechanism. |
| **Service Offers & Requests** | Users can publish offers (skills/services they provide) or requests (things they need). Both 1-to-1 and group formats are supported. |
| **Handshake Flow** | A state machine governing the full lifecycle of a service exchange: PENDING → ACCEPTED → COMPLETED. Handles applicant management and notifications. |
| **Map-Based Discovery** | Location-based search powered by Mapbox and PostGIS, allowing users to find services near them. |
| **Real-Time Chat** | Private and group chat using WebSockets (Django Channels), available within the context of a service or event. |
| **Review & Evaluation** | Post-completion ratings and written reviews. Feeds into each user's visible reputation score. |
| **Events** | Group participation events with capacity limits. Members can join, attend, and follow up in chat. |
| **Admin Backoffice** | Tools for administrators to manage users, moderate content, review reports, and inspect audit logs. |
| **Dockerised Deployment** | Full-stack deployment with Docker Compose (development and production configurations). A production environment is live and demo-ready. |

> **Mobile client**: The React Native mobile app is scaffolded and partially functional but is not fully integrated for M1. It will be completed in a subsequent milestone.

The demo scenario walks through a realistic time-banking exchange — a group of users discovering and learning board games from a community member — and exercises all of the above features in sequence.

---

### Current Deployment State

The platform is deployed using Docker Compose with three configurations:

- **Local development**: infrastructure (database, cache, storage) runs in Docker; backend and frontend run natively for fast iteration
- **Full Docker development**: entire stack containerised, matching production topology
- **Production**: multi-stage build with HTTPS termination, Daphne ASGI server, and Nginx reverse proxy

The technology stack is: Django 4.2 (backend API and WebSocket server), React 19 with TypeScript (web frontend), PostgreSQL 15 with PostGIS (relational data and geolocation), Redis 7 (caching and real-time channel layer), MinIO (file/image storage), and Nginx (reverse proxy).

Setup and deployment instructions are documented in `DEPLOYMENT.md`. A `Makefile` provides short commands for common developer tasks (`make dev`, `make test`, `make setup-demo`, etc.).

---

### Known Limitations at M1

**For all stakeholders**

- Event recurrence (repeating events on a schedule) was scoped out of M1 and is not yet available.
- The mobile client is scaffolded but not feature-complete or CI-tested.
- A small number of UI and logic bugs are documented and tracked. None block the core demo flow, but all are targets for resolution in the coming two weeks.

**For engineering decisions**

The following specific issues are tracked and have known solutions:

*Authentication & rate limiting*
- The API endpoint `/users/me/` (used to load the current user's profile) is incorrectly throttled with a strict "sensitive operation" policy, even for read-only GET requests. Under normal usage this can trigger HTTP 429 (Too Many Requests) errors and create auth loops.
- The React frontend performs redundant auth checks across multiple component layers. In development mode, React StrictMode doubles these mount effects, amplifying the rate-limit problem. A single-flight fetch pattern in the auth store will resolve both issues.

*Event and reporting data integrity*
- The event participant list can include duplicate rows when a user has multiple historical handshakes (e.g., one accepted, one attended). The deduplication logic needs to keep only the highest-priority status per user.
- Behaviour reports submitted through the report modal currently arrive with a blank description. A generated summary (combining the target and reason label) should be populated automatically before submission.

*UI and form behaviour*
- A global scroll-lock applied to full-screen pages unintentionally affects long forms (e.g., creating a new forum post or service). Compose and create pages need explicit exemptions.
- The report modal can render behind the event chat overlay due to mismatched z-index values.

*Validation consistency*
- Service duration rules differ between the frontend form and the backend serializer. Offers and Needs should round to the nearest 0.5 hours and be capped at 1–3 hours; Events allow any decimal duration ≥ 1 hour. Both sides need to enforce the same rules.

*Testing infrastructure*
- Async Django tests using database access require the `transaction=True` flag on the `django_db` marker to avoid connection lifecycle errors.
- The global coverage threshold (`--cov-fail-under=70`) causes non-zero exits even for quick targeted test runs that do not exercise the full suite. Teams should run the full suite for coverage compliance.
- Frontend Vitest tests for Chakra UI components must wrap rendered output in `<ChakraProvider>` to avoid context errors.
- Long-lived feature branches can produce duplicate migration numbers on merge; these are resolved by adding a no-op merge migration.

---

### Immediate Plan — Next 1–2 Weeks

These items are prioritised for resolution before the customer demo and to close out the M1 acceptance gates.

1. **Fix auth throttle on GET `/users/me/`** — swap `SensitiveOperationThrottle` for the standard `UserRateThrottle` on safe-method profile reads.
2. **Eliminate frontend 429 loops** — consolidate auth fetch logic into a single-flight call in the Zustand auth store; remove redundant `checkAuth()` + `refreshUser()` chains in route and page effects.
3. **Deduplicate event participant rows** — in `ServiceDetailPage`, group handshakes by requester and retain only the latest or highest-priority status before rendering the participant list and report target IDs.
4. **Auto-populate report descriptions** — construct a generated summary string from the target and reason label/description before the report is submitted, so admin report detail is never blank.
5. **Fix scroll-lock on form pages** — add explicit route exemptions to the `FULL_SCREEN_PREFIXES` logic in `App.tsx` for `/forum/new` and service creation routes.
6. **Align service duration validation** — update frontend `ServiceForm` and backend `ServiceSerializer.validate_duration` to enforce the same rules (Offer/Need: 0.5-hour increments, 1–3 hours; Event: decimal ≥ 1 hour).
7. **Fix `ReportModal` z-index** — raise the report modal's z-index above the event chat overlay (`z-index > 1000`) or expose it as a configurable prop.
8. **Complete M1 acceptance gates** — create the pre-release tag, verify Docker run instructions end-to-end, ensure all individual contributions are documented, and confirm all wiki links are in place.

---

### Medium-Term Roadmap — Rest of Semester (Post-M1)

Progress after M1 is grouped into five themes. Exact sequencing will be adjusted based on customer feedback received at the demo.

**1. Feature Completion**
- Implement event recurrence logic (repeating events on a schedule).
- Complete and integrate the mobile React Native client, including authentication, service browsing, and chat.
- Stabilise Playwright end-to-end tests and integrate them into the CI pipeline as a non-flaky gate.

**2. Technical Debt**
- Resolve Chakra UI v3 TypeScript issues by replacing polymorphic `Box as='...'` patterns with native elements or dedicated Chakra form components wherever they cause build-time type errors.
- Resolve any outstanding migration number conflicts from long-lived branch merges.

**3. Quality & Testing**
- Add PostGIS-capable PostgreSQL to the CI environment so backend tests can run without relying on a local database.
- Revisit coverage enforcement so that targeted test runs and full-suite runs are treated differently, reducing noise without lowering standards.
- Expand unit and integration test coverage for the reporting, evaluation, and admin modules.

**4. Performance**
- Audit and reduce redundant API calls, particularly around authentication and profile fetching, using Redis caching and server-side response deduplication.
- Profile database query counts on the service listing and map discovery endpoints under realistic load.

**5. Security Hardening**
- Audit the alignment between frontend `user.is_admin` and backend `role == 'admin'` / `is_staff` checks to ensure no privilege escalation path exists at any boundary.
- Review per-endpoint throttle policies and ensure sensitive write operations (profile update, password change) have stricter limits than safe read operations.

**6. Customer Feedback Integration**
- Gather structured feedback from the M1 demo.
- Triage feedback into M2 requirements, distinguishing between must-have adjustments and enhancements for later milestones.
- Update the SRS and project plan accordingly before committing to M2 scope.
