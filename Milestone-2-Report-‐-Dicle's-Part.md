## Planning and Team Process

During the period between **Customer Milestone 1 and Customer Milestone 2**, our team made several adjustments to improve both our development workflow and coordination, building on the experience gained during Milestone 1.

### Process Improvements and Changes

One of the main changes was transitioning from a loosely defined task distribution to a more structured, issue-driven workflow. Until CM1, work distribution was more segmented, with each member focusing on separate parts of the project. After CM1, we adopted a more collaborative approach, where team members took responsibility across multiple areas of the project. To support this, we began defining clearer GitHub issues for each feature and breaking them down into smaller, trackable tasks. This significantly reduced ambiguity and made it easier for team members to work independently without blocking each other.

We also improved our **alignment with the Software Requirements Specification (SRS)**. Development tasks were explicitly mapped to SRS requirements to ensure consistency across the system. This alignment was particularly important given the complexity of core flows such as transaction state transitions and TimeBank credit handling.

Another key improvement was in **mobile–frontend synchronization**. The mobile client was initially behind the backend and frontend implementations. To address this, we:
- Opened targeted “catch-up” issues for mobile features  
- Standardized API usage and type definitions  
- Shifted focus toward completing end-to-end flows rather than isolated screens  

We also continued our **communication and coordination process**, with further refinements:
- Maintained regular weekly meetings and produced more detailed meeting notes and task distributions  
- Organized discussions around specific features  
- Built a shared understanding of critical flows (e.g., handshake process, exchange lifecycle)  
- Improved task distribution with more forward-looking planning  

### Impact of These Changes

These changes had several positive impacts:

- **Better clarity and ownership:** Clearly defined issues and smaller tasks made responsibilities more explicit  
- **Reduced integration problems:** Alignment with the SRS minimized inconsistencies between frontend, backend, and mobile implementations  
- **Faster development cycles:** Team members were able to work in parallel more effectively  
- **Improved quality:** Defining flows (such as PENDING → ACCEPTED → COMPLETED transitions) before implementation reduced rework  

There is still room for improvement, particularly in **earlier detection of integration issues** and increasing the frequency of end-to-end testing.

---

### Plan for Completing the Project

For the remaining period, the plan focuses on **completing core features, ensuring system consistency, and preparing for final delivery**.

The key priorities are:

1. **Completing Core Functional Flows and Adding Improvements**
   - Fully implementing handshake and transaction mechanics  
   - Ensuring TimeBank credit logic works correctly across all edge cases  
   - Adding **QR Code Check-in** functionality  
   - Improving the **Recommendation Algorithm** based on collected feedback and metrics  

2. **Mobile Client Completion**
   - Bringing the mobile app to feature parity with backend capabilities  
   - Completing missing modules  
   - Improving UI/UX consistency and navigation  

3. **Integration and Testing**
   - Performing end-to-end testing of all main user flows  
   - Fixing inconsistencies between modules  
   - Handling edge cases (e.g., cancellations, concurrent actions, credit conflicts)  

4. **Documentation and Finalization**
   - Updating the SRS and related documentation where necessary  
   - Preparing the final report and user manual  
   - Cleaning up the codebase to improve maintainability  
---

### Project Plan and Tracking

The detailed project plan, including task breakdowns and progress tracking, is maintained in our repository:

We are using **GitHub Issues and Projects** to track progress, where:
- Each feature is represented as a set of issues  
- Tasks are organized into columns (To Do, In Progress, Done)  
- Progress is continuously updated by team members  


## Individual Contributions

### Member: Dicle Naz Özdemir

### Responsibilities
I was mainly responsible for the **mobile client**, especially the native setup, map feature, and push notification system. I also focused on making sure the mobile app works smoothly with backend APIs and follows the overall project architecture.

---

### Main Contributions
During this period, I focused on making the mobile app closer to a usable MVP:

- Set up the **mobile project infrastructure** (iOS + Android) so the team could start developing without setup issues  
- Implemented the **Map feature**, where users can discover offers, needs, and events based on location  
- Built the **push notification system** (Expo), including handling notification clicks and deep linking  
- Improved **privacy on the map** by avoiding exact location sharing  

These contributions helped make the mobile app functional and ready for demo.
---

### API Contributions
I mainly worked as an API consumer on the mobile side.

## Commit trail

| Commit | Date | Message |
|---|---|---|
| `2e5af99` | 2026-03-30 | Setup architecture, folder structure and tooling to prepare project for contribution. |
| `94748bc` | 2026-03-30 | Setup architecture, folder structure and tooling to prepare project for contribution. |
| `9381428` | 2026-04-11 | On dev: map imp *(WIP stash)* |
| `a385926` | 2026-04-11 | index on dev: aab3e77 Merge pull request #386 from SWE-574/fix/mobile-messages *(WIP stash)* |
| `40b4e19` | 2026-04-11 | untracked files on dev: aab3e77 Merge pull request #386 from SWE-574/fix/mobile-messages *(WIP stash)* |
| `3d5c65e` | 2026-04-12 | feat(mobile): integrate Firebase Cloud Messaging (FCM) for push notifications |
| `8c591c5` | 2026-04-12 | add map view — update BottomTabNavigator and MapStack for service detail navigation |
| `ea6a639` | 2026-04-12 | Change map markers to hide exact location of the service. |

### Conflicts encountered and how they were resolved

- **`MapScreen.tsx` on `map-view`:** an early scaffold of `MapScreen.tsx` had shipped with the 30 Mar setup commit, but by the time I built out the real feature on `map-view`, other navigation tweaks had landed on `dev`. Resolution: stash-synced local WIP onto dev (visible in `On dev: map imp`, `index on dev`, `untracked files on dev` WIP commits from `git stash` snapshots on 11 Apr) before doing a clean reimplementation on top of the latest dev — then replaced the entire MapScreen (+578 / −46 net in `8c591c5`) rather than threading small diffs through a stale base.
- **`BottomTabNavigator.tsx`:** the map feature needed to remove a `tabPress` listener that collided with the new `MapStack`. Resolved inline by deleting the 6-line listener during the `map-view` branch so that tapping the Map tab routes through the stack (which now hosts `ServiceDetail`) instead of resetting to root.
- **`firebase-setup` vs mobile app entrypoint:** `index.ts` and `App.tsx` both needed changes for Firebase init while `mobile-create-flow` and `mobile-messages` were touching the same files. Resolved by rebasing `firebase-setup` onto the latest `dev` right before merge (single-commit PR `3d5c65e` lands cleanly on top of `aab3e77`), and keeping all mobile init logic idempotent so teammate PRs that merged first did not need to be re-touched.