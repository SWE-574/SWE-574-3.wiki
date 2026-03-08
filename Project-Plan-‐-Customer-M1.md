# Project Plan — Milestone 1

This page summarizes the project plan for **Customer Milestone 1** (SWE 574).

## Objectives and scope

- Deliver a **pre-release** of The Hive with core web functionality demonstrable to the customer.
- Cover core requirements: authentication, profiles, offers/requests, handshakes, TimeBank, chat, forum, admin moderation, events, and evaluations.
- Provide **Dockerized** deployment and clear build/run documentation so a reviewer can run the system from the repository.

## Milestone timeline



## Backlog and ownership

High-level ownership aligns with the [RAM (RACI) Matrix](https://github.com/SWE-574/SWE-574-3/wiki/RAM-(RACI)-Matrix). Core workstreams for M1:

- **Backend / API:** Core models, views, services, TimeBank, handshake, chat, forum, events, evaluations.
- **Frontend:** React app, pages, components, auth, dashboard, service/event flows, chat, forum, admin.
- **DevOps / CI:** Docker, GitHub Actions, deployment documentation.
- **Test:** Unit, integration, E2E coverage and CI integration.
- **Documentation / Wiki:** SRS, design, scenarios, this plan, communication plan, RAM, weekly reports.

## Dependencies

- PostgreSQL (PostGIS), Redis, MinIO for storage; all orchestrated via Docker Compose.
- Backend and frontend depend on a single root `.env`; see [DEPLOYMENT.md](https://github.com/SWE-574/SWE-574-3/blob/main/DEPLOYMENT.md) in the repo.

## Risks and mitigations

| Risk | Mitigation |
|------|------------|
| Recurrence logic incomplete | Scoped as partial for M1; documented in report and demo. |
| E2E flakiness | E2E currently non-blocking; stabilize and consider blocking for M2. |

## Acceptance gates for M1

- [ ] Pre-release tag and release created.
- [ ] Report `reports/m1_group3.md` complete with all sections and wiki links.
- [ ] Docker-based run instructions verified by a fresh clone.
- [ ] Demo covers implemented requirements; known limitations stated.
- [ ] Individual contributions filled with GitHub evidence.

---

*Last updated: 2026-03-08*
