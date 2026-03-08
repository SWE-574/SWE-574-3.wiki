Responsibility Assignment Matrix for **SWE 574**, aligned with roles from [Meeting Notes](https://github.com/SWE-574/SWE-574-3/wiki/Meeting-Notes).

**Legend:** R = Responsible, A = Accountable, C = Consulted, I = Informed.

## Team members (from Meeting Notes)

| Name    | Primary roles |
|---------|----------------|
| Yasemin | Test & Business Analyst & Frontend & Wiki |
| Selman  | CI/CD (DevOps) & Backend & Project Management |
| Zeynep  | Backend & Product Owner |
| Dicle   | Mobile & Workflow & Frontend |
| Yusuf   | Product Owner / Design & Wiki Control & Backend & Test |

## Workstreams vs. members

| Workstream / area        | Yasemin | Selman | Zeynep | Dicle | Yusuf |
|---------------------------|---------|--------|--------|-------|-------|
| Requirements / SRS       | C       | I      | A      | I     | R     |
| Backend / API             | I       | R      | R      | I     | R     |
| Frontend (web)            | R       | R      | C      | C     | C     |
| Mobile                    | I       | I      | C      | A/R   | I     |
| CI/CD, Docker, deployment | I       | A/R    | C      | I     | I     |
| Testing (unit, E2E)      | A/R     | C      | I      | I     | R     |
| Wiki & documentation      | R       | I      | I      | I     | A     |
| Project management / plan | C       | A      | R      | C     | C     |

*R = Responsible (does the work), A = Accountable (owns outcome), C = Consulted, I = Informed.*

## Review and approval

- **PRs:** At least one review from another team member before merge; branch protection as configured in the repo.
- **Wiki changes:** Wiki controller ensures consistency; major SRS/design changes are agreed in sync or Slack.
- **Releases / tags:** Coordinated by DevOps/PM with team confirmation; release notes reflect known limitations.

## Backup

- If a primary owner is unavailable, the next responsible person in the same workstream takes the lead; escalation via Slack or weekly sync.

---

*Last updated: 2026-03-08*
