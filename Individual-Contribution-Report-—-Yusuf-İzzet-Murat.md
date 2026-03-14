**Member:** Yusuf İzzet Murat (Github username: `yusufizzetmurat`)  

From the start, I treated my role as both a builder and an integrator. During this period, I contributed around 120 commits in the main repository, 28 commits in the wiki repository, created 25 PRs in `SWE-574-3`, and reviewed/merged PRs across both web and mobile tracks. My contribution was less about one isolated feature and more about connecting moving parts into a stable milestone outcome.

## Responsibilities

According to our [RAM (RACI) Matrix](https://github.com/SWE-574/SWE-574-3/wiki/RAM-(RACI)-Matrix), my formal scope was **Product Owner / Design**, **Wiki Control** (Accountable), **Backend** (Responsible), and **Test** (Responsible), with additional responsibility on **Requirements / SRS** and consultation on web frontend.

At the beginning of the milestone, the team decided to reuse the SWE-573 backend as the starting point because it already covered the required core functionality and had been tested in prior work. I had implemented that backend base previously, and in this milestone I focused on adapting it to the updated SWE-574 product scope while coordinating web/mobile integration.

My recurring ownership areas were:
- backend and API implementation,
- test reliability and CI stability,
- wiki structure and design artifacts,
- issue decomposition and planning,
- PR review and integration across the two repositories.
## Main Contributions

My overall contribution for Customer Milestone 1 was to turn that backend starting point into a stable, demo-ready integrated product across backend, web frontend, mobile integration points, and documentation.

I contributed in four major layers:

1. **Core product implementation**  
   I delivered and integrated backend capabilities for event lifecycle, chat behavior, notification flow, handshake/session-detail logic, and related business-rule updates.

2. **Integration and stabilization**  
   I handled difficult integration areas (session-detail flow, recurring/group behavior, event modal/chat behavior, and late demo fixes) and reduced regressions during rapid parallel development.

3. **Quality and delivery infrastructure**  
   I strengthened CI/E2E reliability, improved API documentation, and refined Makefile/developer workflow so branches stayed stable under milestone pressure.

4. **Documentation and coordination**  
   I maintained a major portion of the wiki/design baseline (plans, UML diagrams, SRS/scenarios, and milestone communication pages), which kept implementation and presentation aligned.
  
## Code-Related Significant Issues

Below are the most significant code-impacting issues I resolved or reviewed for the demoed codebase, with issue to PR mapping.
### 1) Backend foundation and event core

- [#27](https://github.com/SWE-574/SWE-574-3/issues/27), [#29](https://github.com/SWE-574/SWE-574-3/issues/29), [#33](https://github.com/SWE-574/SWE-574-3/issues/33) -> [PR #34](https://github.com/SWE-574/SWE-574-3/pull/34).
- I built the backend foundation and auth model that the rest of the milestone features relied on.
- [#71](https://github.com/SWE-574/SWE-574-3/issues/71) -> [PR #75](https://github.com/SWE-574/SWE-574-3/pull/75).
- I implemented the core event lifecycle that enabled end-to-end event flows in the demo.
### 2) Chat/event-chat/cancellation and transaction behavior

- [#76](https://github.com/SWE-574/SWE-574-3/issues/76), [#83](https://github.com/SWE-574/SWE-574-3/issues/83) -> [PR #82](https://github.com/SWE-574/SWE-574-3/pull/82), [PR #86](https://github.com/SWE-574/SWE-574-3/pull/86), key commit [`f818cd3`](https://github.com/SWE-574/SWE-574-3/commit/f818cd3).
- I stabilized chat and cancellation behavior so service interactions remained consistent under real user scenarios.

- [#112](https://github.com/SWE-574/SWE-574-3/issues/112) -> [PR #143](https://github.com/SWE-574/SWE-574-3/pull/143), merged by me in commit [`5610388`](https://github.com/SWE-574/SWE-574-3/commit/5610388b646154bf7c14c59566fa263354748168).

- [#113](https://github.com/SWE-574/SWE-574-3/issues/113) -> [PR #152](https://github.com/SWE-574/SWE-574-3/pull/152), merged by me in commit [`ecf1e50`](https://github.com/SWE-574/SWE-574-3/commit/ecf1e5084320441503b97773c90de5fc944c834d).
- I reviewed, validated, and merged teammate implementations for negotiated-hours and cancellation rules so the final behavior remained consistent with issue requirements.
### 3) Notification and UX correctness in demo paths

- [#121](https://github.com/SWE-574/SWE-574-3/issues/121) -> [PR #123](https://github.com/SWE-574/SWE-574-3/pull/123), commit [`2a3eb1b`](https://github.com/SWE-574/SWE-574-3/commit/2a3eb1b).
- I implemented the notification flow so users are informed of state changes as they happen.

- [#66](https://github.com/SWE-574/SWE-574-3/issues/66) -> [PR #135](https://github.com/SWE-574/SWE-574-3/pull/135), commit [`6e51c77`](https://github.com/SWE-574/SWE-574-3/commit/6e51c77).
- I handled the Mapbox/WebGL failure path so location-based views remained usable instead of breaking during demo scenarios.

- [#118](https://github.com/SWE-574/SWE-574-3/issues/118) -> [PR #137](https://github.com/SWE-574/SWE-574-3/pull/137), commit [`118eb75`](https://github.com/SWE-574/SWE-574-3/commit/118eb75).
- I enforced role-aware participant limits so Offer/Event and Need flows behaved correctly and consistently.

- [#115](https://github.com/SWE-574/SWE-574-3/issues/115) -> [PR #132](https://github.com/SWE-574/SWE-574-3/pull/132), commit [`deaaf25`](https://github.com/SWE-574/SWE-574-3/commit/deaaf25).
- I fixed recurring participant-state reset so each new cycle started with correct availability and counts.

- [#120](https://github.com/SWE-574/SWE-574-3/issues/120) -> [PR #133](https://github.com/SWE-574/SWE-574-3/pull/133), commit [`1cc44b0`](https://github.com/SWE-574/SWE-574-3/commit/1cc44b0).
- I implemented admin pinning to make critical events visible and easier to discover from the main feed.

- [#117](https://github.com/SWE-574/SWE-574-3/issues/117) -> [PR #140](https://github.com/SWE-574/SWE-574-3/pull/140), commit [`55bb9c4`](https://github.com/SWE-574/SWE-574-3/commit/55bb9c4).
- I moved event chat into the detail modal to keep users in the same view instead of navigating away.

### 4) Session-detail, profile-review taxonomy, and test stability

- [#114](https://github.com/SWE-574/SWE-574-3/issues/114) -> [PR #149](https://github.com/SWE-574/SWE-574-3/pull/149).
- I separated review perspectives (provider vs taker) so profile trust signals became clearer for users.

- [#146](https://github.com/SWE-574/SWE-574-3/issues/146) -> [PR #151](https://github.com/SWE-574/SWE-574-3/pull/151), commit [`ba6c7c5`](https://github.com/SWE-574/SWE-574-3/commit/ba6c7c5).
- I improved handshake modal UX to reduce ambiguity and speed up agreement flow completion.

- [#162](https://github.com/SWE-574/SWE-574-3/issues/162) -> [PR #163](https://github.com/SWE-574/SWE-574-3/pull/163), commits [`56c203e`](https://github.com/SWE-574/SWE-574-3/commit/56c203e), [`9835342`](https://github.com/SWE-574/SWE-574-3/commit/9835342).
- I refined session-detail and recurrence handling so handshake/location behavior matched practical usage.

- [#155](https://github.com/SWE-574/SWE-574-3/issues/155) -> [PR #156](https://github.com/SWE-574/SWE-574-3/pull/156).
- I fixed mobile seed-image compatibility and related UI regressions so demo content rendered correctly across devices.

### 5) CI/DevEx and release readiness

- [#65](https://github.com/SWE-574/SWE-574-3/issues/65) -> [PR #67](https://github.com/SWE-574/SWE-574-3/pull/67).
- I hardened the CI pipeline so integration branches were validated earlier and with fewer regressions.

- [#109](https://github.com/SWE-574/SWE-574-3/issues/109) -> [PR #110](https://github.com/SWE-574/SWE-574-3/pull/110), commit [`41dc77e`](https://github.com/SWE-574/SWE-574-3/commit/41dc77e).
- I expanded WebSocket documentation so backend behavior and frontend expectations stayed aligned.

- [#80](https://github.com/SWE-574/SWE-574-3/issues/80) -> [PR #125](https://github.com/SWE-574/SWE-574-3/pull/125), [PR #128](https://github.com/SWE-574/SWE-574-3/pull/128), commit [`7b8ac3d`](https://github.com/SWE-574/SWE-574-3/commit/7b8ac3d).
- I improved test reliability and frontend responsiveness together, so repeat runs produced consistent results before release.

- Makefile/help and local workflow fixes in [PR #111](https://github.com/SWE-574/SWE-574-3/pull/111), commit [`00c5740`](https://github.com/SWE-574/SWE-574-3/commit/00c5740).
- I simplified developer setup and command discoverability to speed up onboarding and reduce environment errors.

- Playwright E2E + CI flow in commit [`5b21a17`](https://github.com/SWE-574/SWE-574-3/commit/5b21a172bba1da48d3bac8dc759e4e944a0102a6).
- I improved release confidence by combining CI hardening with deterministic E2E coverage.

## Non-Code-Related Significant Issues

### 1) Documentation and wiki ownership

- As wiki controller, I handled key content architecture and milestone documentation consistency.
- I led a major scenario-doc restructure by migrating and iterating `User Scenarios` into `User Scenarios 1-1`, which improved scope clarity and removed ambiguity between 1-1 and group flow descriptions.
- I expanded the SRS narrative with additional requirement detail and alignment notes so implementation and documentation stayed synchronized during late integration.
- I also prepared and maintained core planning/design pages (Project Plan, RACI, Communication Plan, UML set, weekly updates), which gave the team a single reference point during milestone delivery.
### 2) Planning and issue decomposition
I authored and/or drove many milestone-defining issues, including:
- initialization/core architecture: [#1](https://github.com/SWE-574/SWE-574-3/issues/1), [#2](https://github.com/SWE-574/SWE-574-3/issues/2), [#5](https://github.com/SWE-574/SWE-574-3/issues/5), [#6](https://github.com/SWE-574/SWE-574-3/issues/6), [#7](https://github.com/SWE-574/SWE-574-3/issues/7), [#8](https://github.com/SWE-574/SWE-574-3/issues/8), [#9](https://github.com/SWE-574/SWE-574-3/issues/9), [#10](https://github.com/SWE-574/SWE-574-3/issues/10), [#12](https://github.com/SWE-574/SWE-574-3/issues/12), [#27](https://github.com/SWE-574/SWE-574-3/issues/27), [#29](https://github.com/SWE-574/SWE-574-3/issues/29), [#33](https://github.com/SWE-574/SWE-574-3/issues/33);
- product and milestone implementation stream: [#60](https://github.com/SWE-574/SWE-574-3/issues/60), [#65](https://github.com/SWE-574/SWE-574-3/issues/65), [#66](https://github.com/SWE-574/SWE-574-3/issues/66), [#71](https://github.com/SWE-574/SWE-574-3/issues/71), [#72](https://github.com/SWE-574/SWE-574-3/issues/72), [#73](https://github.com/SWE-574/SWE-574-3/issues/73), [#109](https://github.com/SWE-574/SWE-574-3/issues/109), [#112](https://github.com/SWE-574/SWE-574-3/issues/112), [#113](https://github.com/SWE-574/SWE-574-3/issues/113), [#114](https://github.com/SWE-574/SWE-574-3/issues/114), [#115](https://github.com/SWE-574/SWE-574-3/issues/115), [#116](https://github.com/SWE-574/SWE-574-3/issues/116), [#117](https://github.com/SWE-574/SWE-574-3/issues/117), [#118](https://github.com/SWE-574/SWE-574-3/issues/118), [#119](https://github.com/SWE-574/SWE-574-3/issues/119), [#120](https://github.com/SWE-574/SWE-574-3/issues/120), [#121](https://github.com/SWE-574/SWE-574-3/issues/121), [#146](https://github.com/SWE-574/SWE-574-3/issues/146), [#155](https://github.com/SWE-574/SWE-574-3/issues/155), [#160](https://github.com/SWE-574/SWE-574-3/issues/160), [#161](https://github.com/SWE-574/SWE-574-3/issues/161), [#162](https://github.com/SWE-574/SWE-574-3/issues/162), [#174](https://github.com/SWE-574/SWE-574-3/issues/174), [#175](https://github.com/SWE-574/SWE-574-3/issues/175).
## Disputes, Problems, and Conflict Resolution

This section summarizes the most meaningful development frictions I handled and how I resolved them.

1. **Frontend/backend contract drift in session and location flows**

- Problem: session-detail and address/location changes introduced TypeScript/lint breakages and integration regressions.

- Evidence: commits [`7fa8b4b`](https://github.com/SWE-574/SWE-574-3/commit/7fa8b4b4d44ab22f6f73129744953c2c633f6b03), [`70a8b00`](https://github.com/SWE-574/SWE-574-3/commit/70a8b00440d3b258a750ef4a335f456219ba6c37), [`5dc5e9e`](https://github.com/SWE-574/SWE-574-3/commit/5dc5e9e720d464bd4b86ce560d139846c21efb5b).

- Resolution: I synchronized with latest `dev`, fixed contract/type issues, and re-ran checks before merge.

2. **CI/test flakiness under concurrent changes**

- Problem: CI and E2E reliability dropped while many features were merging in parallel.

- Evidence: [#80](https://github.com/SWE-574/SWE-574-3/issues/80), [PR #125](https://github.com/SWE-574/SWE-574-3/pull/125), [PR #128](https://github.com/SWE-574/SWE-574-3/pull/128), commit [`5b21a17`](https://github.com/SWE-574/SWE-574-3/commit/5b21a172bba1da48d3bac8dc759e4e944a0102a6).

- Resolution: I hardened E2E/CI and reduced flaky paths before final milestone integration.

3. **Wiki naming/structure inconsistencies**

- Problem: documentation pages had naming drift (dash/slug variants and duplicated titles), making navigation and traceability harder.

- Evidence: component diagram pages were created under variant naming/slug conventions and scenario pages diverged structurally during parallel edits, which caused navigation and traceability friction.

- Resolution: I normalized page structure and kept updates consistent through follow-up wiki commits.

4. **Branch sync, rebase, and merge-conflict handling under moving `dev`**

- Problem: while `dev` was moving quickly, long-lived feature branches frequently diverged and produced integration conflicts.

- Evidence: repeated sync/rebase-style commits such as [`b9bef93`](https://github.com/SWE-574/SWE-574-3/commit/b9bef93) (merge remote-tracking `origin/dev`), [`b2cd857`](https://github.com/SWE-574/SWE-574-3/commit/b2cd857) (merge `dev` into feature branch), [`6ac90f0`](https://github.com/SWE-574/SWE-574-3/commit/6ac90f0) (resolve merge conflicts while preserving event group-chat behavior), and [`067a6dc`](https://github.com/SWE-574/SWE-574-3/commit/067a6dc) (sync `origin/dev` into CI-hardening branch).

- Resolution: I repeatedly rebased/synced with `dev`, resolved conflicts locally, and merged only after lint/type-check/E2E were green.

Across these conflicts, I followed the same approach: preserve momentum, make integration decisions explicit, and leave the branch cleaner than I found it. That approach was critical in the final week when small regressions could have directly affected the live demo narrative.
## Pull Requests

### Pull requests I created

I created **25** PRs in `SWE-574-3` during the M1 period.

- **Merged:** [#30](https://github.com/SWE-574/SWE-574-3/pull/30), [#34](https://github.com/SWE-574/SWE-574-3/pull/34), [#67](https://github.com/SWE-574/SWE-574-3/pull/67), [#75](https://github.com/SWE-574/SWE-574-3/pull/75), [#82](https://github.com/SWE-574/SWE-574-3/pull/82), [#86](https://github.com/SWE-574/SWE-574-3/pull/86), [#110](https://github.com/SWE-574/SWE-574-3/pull/110), [#111](https://github.com/SWE-574/SWE-574-3/pull/111), [#123](https://github.com/SWE-574/SWE-574-3/pull/123), [#125](https://github.com/SWE-574/SWE-574-3/pull/125), [#128](https://github.com/SWE-574/SWE-574-3/pull/128), [#132](https://github.com/SWE-574/SWE-574-3/pull/132), [#133](https://github.com/SWE-574/SWE-574-3/pull/133), [#135](https://github.com/SWE-574/SWE-574-3/pull/135), [#137](https://github.com/SWE-574/SWE-574-3/pull/137), [#140](https://github.com/SWE-574/SWE-574-3/pull/140), [#149](https://github.com/SWE-574/SWE-574-3/pull/149), [#151](https://github.com/SWE-574/SWE-574-3/pull/151), [#156](https://github.com/SWE-574/SWE-574-3/pull/156), [#163](https://github.com/SWE-574/SWE-574-3/pull/163), [#169](https://github.com/SWE-574/SWE-574-3/pull/169), [#173](https://github.com/SWE-574/SWE-574-3/pull/173), [#176](https://github.com/SWE-574/SWE-574-3/pull/176).
- I opened and drove these PRs from implementation through review feedback to final merge-ready state.

- **Closed (not merged):** [#28](https://github.com/SWE-574/SWE-574-3/pull/28), [#147](https://github.com/SWE-574/SWE-574-3/pull/147).
### Pull requests I merged and reviewed

#### SWE-574-3

I reviewed teammates' PRs continuously and also performed maintainer merges during final integration.

- **Representative reviewed PRs:** [#36](https://github.com/SWE-574/SWE-574-3/pull/36), [#38](https://github.com/SWE-574/SWE-574-3/pull/38), [#69](https://github.com/SWE-574/SWE-574-3/pull/69), [#77](https://github.com/SWE-574/SWE-574-3/pull/77), [#84](https://github.com/SWE-574/SWE-574-3/pull/84), [#122](https://github.com/SWE-574/SWE-574-3/pull/122), [#124](https://github.com/SWE-574/SWE-574-3/pull/124), [#129](https://github.com/SWE-574/SWE-574-3/pull/129), [#134](https://github.com/SWE-574/SWE-574-3/pull/134), [#138](https://github.com/SWE-574/SWE-574-3/pull/138), [#143](https://github.com/SWE-574/SWE-574-3/pull/143), [#145](https://github.com/SWE-574/SWE-574-3/pull/145), [#152](https://github.com/SWE-574/SWE-574-3/pull/152), [#166](https://github.com/SWE-574/SWE-574-3/pull/166), [#177](https://github.com/SWE-574/SWE-574-3/pull/177).

- **Representative merge commits by me:** [`daaea77`](https://github.com/SWE-574/SWE-574-3/commit/daaea77c3459a962728702896f6c9abf279fd199), [`27db47c`](https://github.com/SWE-574/SWE-574-3/commit/27db47ccb088dc3a721bed7d17500d96754f93b3), [`89d33c4`](https://github.com/SWE-574/SWE-574-3/commit/89d33c4c18303d6534bc93faa403bf2cb9fb5d08), [`5610388`](https://github.com/SWE-574/SWE-574-3/commit/5610388b646154bf7c14c59566fa263354748168), [`ecf1e50`](https://github.com/SWE-574/SWE-574-3/commit/ecf1e5084320441503b97773c90de5fc944c834d), [`5c1f11a`](https://github.com/SWE-574/SWE-574-3/commit/5c1f11adb8252d2db3e0d97d1566eb3386e6ca4a).
- I took maintainer responsibility by merging high-impact teammate branches after conflict resolution and validation.

#### mobile-client

- **Approved/reviewed PRs:** [#1](https://github.com/SWE-574/mobile-client/pull/1), [#3](https://github.com/SWE-574/mobile-client/pull/3), [#4](https://github.com/SWE-574/mobile-client/pull/4), [#7](https://github.com/SWE-574/mobile-client/pull/7).

- **Review evidence links:** [#1 review](https://github.com/SWE-574/mobile-client/pull/1#pullrequestreview-3880655108), [#3 review](https://github.com/SWE-574/mobile-client/pull/3#pullrequestreview-3911217741), [#4 review](https://github.com/SWE-574/mobile-client/pull/4#pullrequestreview-3911320110), [#7 review](https://github.com/SWE-574/mobile-client/pull/7#pullrequestreview-3911846827).

- **Merged PR in mobile-client:** [PR #1](https://github.com/SWE-574/mobile-client/pull/1), merge commit [`262a6e9`](https://github.com/SWE-574/mobile-client/commit/262a6e99d10c79a2b1b9d31c1cf4c702af689efe).
- I supported the mobile track by reviewing early architecture PRs and merging the initial setup branch.

### Merge conflicts and how I resolved them

As the deadline approached, most conflicts came from simultaneous edits in chat/session-detail UI, serializers, and CI scripts. My approach was:

1. sync with latest `dev` before final merge,

2. keep both needed behaviors when teammate and my changes solved different edge-cases,

3. run lint/type-check/E2E before merge,

4. push a final cleanup commit only after verification.

This is visible in repeated integration commits and final merges (for example around [#143](https://github.com/SWE-574/SWE-574-3/pull/143), [#145](https://github.com/SWE-574/SWE-574-3/pull/145), [#152](https://github.com/SWE-574/SWE-574-3/pull/152), [#163](https://github.com/SWE-574/SWE-574-3/pull/163)).