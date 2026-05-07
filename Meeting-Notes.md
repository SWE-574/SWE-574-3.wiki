## February 13, 2026

### Overview

Project: SWE 574

Time: February 13, 2026

Attendees: Yasemin, Selman, Zeynep, Dicle, Yusuf

Location: Online 

### Meeting Objectives
* Define the core technology stack and infrastructure.

* Establish theoretical role distributions and project management workflows.

* Outline high-level functional requirements and immediate action items.

### Discussion Points
* Project Continuity: Reconfirmed the project scope as a continuation from the previous semester, focusing on location-based service management and event planning.

* Technology Selection: Settled on Django for the backend due to its robustness and React Native for mobile to ensure cross-platform compatibility. PostgreSQL will serve as the primary database.

* Tooling Strategy: Integrated NotebookLM and Google Docs for brainstorming, Slack for communication, and GitHub Wiki for all technical documentation.

* Requirements Deep-dive: Discussed complex features such as offline functionality, ranking algorithms, and social auth (Google/Apple ID).


### Key Decisions Made
- Stack: Backend: Django | Frontend: React Native | DB: PostgreSQL | Infrastructure: DigitalOcean.

- Version Control: GitHub will be used with mandatory branch protection and CI/CD pipelines.

- Methodology: "Iterative Development" - focus on core features in the first 4 weeks to avoid over-engineering.

- Communication: Weekly sync-ups are scheduled for every Friday.

### Role Assignment
Name | Roles
-- | --
YASEMİN | TEST & BUSINESS ANALYST & FRONTEND & WIKI
SELMAN | CI/CD (DEVOPS) & BACKEND & PROJECT MANAGEMENT
ZEYNEP | BACKEND & PRODUCT OWNER
DİCLE | MOBILE & WORKFLOW & FRONTEND
YUSUF | PRODUCT OWNER/DESIGN & WIKI CONTROL & BACKEND & TEST


### Technical Stack & Tools
Category | Technology / Tool
-- | --
Backend	| Django (Python)
Database & Cache |	PostgreSQL, Redis
Frontend |	React Native (Mobile)
Infrastructure |	DigitalOcean, GitHub Actions
Collaboration |	Slack, NotebookLM, Google Docs

### Summary
The meeting focused on establishing the project’s foundational framework for the upcoming semester. Key discussions centered on finalizing the technology stack and aligning on a theoretical role distribution to ensure efficient workflow management. The team agreed to prioritize an iterative development approach, concentrating on core mobile features for the first sprint. Additionally, initial infrastructure setups and collaboration tools were confirmed to streamline communication and version control moving forward.

### Open Issues & Pending Tasks

Requirement Clarification: Functional requirements and scope boundaries must be finalized following the instructor meeting.

Planning Finalization: The project roadmap and backlog items need to be detailed to align with the goal.

Feature Logic: Specific business logic for ranking algorithms and group offer management remains pending.

Technical Integration: Final decision required on the admin panel architecture (integrated vs. standalone).


## February 21, 2026

### Overview

Project: SWE 574

Time: February 21, 2026

Attendees: Yasemin, Selman, Zeynep, Dicle, Yusuf

Location: Online 

### Meeting Objectives
* Determine the SRS document format and documentation standards.

* Assign specific use cases, scenarios, and mockup designs to team members.

* Finalize specific technologies for Mobile, Frontend, Backend, and Infrastructure.

* Review assigned SRS sections and resolve conflicts.

### Discussion Points
* SRS Format: Decided to use the Agile SRS format. The reference structure will be taken from the provided 573 repo link. [Reference](https://github.com/sgunes16/573repo/blob/main/deliverables/SRS_DOCUMENT.md)

* Mockup Design: Everyone will start designing mockups alongside their assigned scenarios.

* Design Documents: Every team member will create the necessary diagrams for their own specific parts.

### Key Decisions Made
- Documentation: Agile SRS format will be strictly followed.

- SRS: Identified conflicts will be resolved, and additional sections will be added as needed.

- Design: Each member is completely responsible for the use case, scenario (happy/alternative), mockup, and diagram of their assigned feature.

- Infrastructure: Tech Stack is identified for the project.

### Role Assignment
Name | Roles
-- | --
YASEMİN | Forum (Use case - Scenario - Happy ending/alternative)
SELMAN | Group offer (Use case - Scenario - Happy/alternative) 
ZEYNEP | Event (Use case - Scenario - Happy ending/alternative)
DİCLE | Login / authentication - verification (Admin, User Onboarding, Friend)
YUSUF | 1-1 Offer - Request (Use case - Scenario - Happy/alternative)

### Technical Stack & Tools
Category | Technology / Tool
-- | --
Mobile | Expo Go, React Native
Frontend | Vite + React Typescript
Backend | Django, Django REST, PostgreSQL, MinIO
Infrastructure | Docker Compose 2.0, NGINX, Digital Ocean
Version Control | GitHub, GitHub Actions

### Summary
This follow-up meeting focused on defining the project's documentation standards by adopting the Agile SRS format. The team distributed specific feature ownership, assigning use cases, scenarios (happy/alternative paths), and mockup design tasks to each member. Additionally, the technical stack was finalized with specific tools assigned to each domain (Mobile, Frontend, Backend), and initial repository setup tasks were planned.

### Open Issues & Pending Tasks

Notification Requirements: The entire team needs to determine the notification requirements for the app.

Friend & User Onboarding: Friend logic and user onboarding user feature need to be added by Dicle.

Repository Rules: Contributing.md and repository ruleset need to be created by Selman.

Issue Tracking: Everyone must open their own specific issues on GitHub if they are work something on.




## Date: March 2, 2026  
**Course:** SWE 574  
**Attendees:** Yasemin, Selman, Zeynep, Dicle, Yusuf  
**Location:** Class

---

## Agenda
- Customer presentation preparation
- Overall development progress
- Milestone status review
- Authentication strategy for Web and Mobile

---

## Discussion Points

### 1. Customer Presentation Structure
The team discussed how the customer presentations should be conducted.

Roles during the presentation were clarified:
- **Presenter:** Responsible for explaining the project and demonstrating the system.
- **Observer:** Responsible for observing the customer’s facial expressions and reactions to understand feedback or confusion points.
- **Note Taker:** Responsible for taking notes during the presentation, especially customer comments, questions, and suggestions.

This structure aims to ensure effective communication with the customer and capture valuable feedback during the presentation.

---

### 2. Overall Development Process
The overall development progress of the project was discussed.

The team reviewed:
- Current development status
- Tasks completed so far
- Remaining work before the next milestone

The importance of staying aligned with the planned development timeline was emphasized.

---

### 3. Milestone Status
Current project milestones were reviewed and discussed.

The team evaluated:
- Which milestones have been completed
- Which milestones are currently in progress
- What tasks need to be prioritized for the upcoming milestone

This discussion helped clarify the current progress of the project and align the team on the next steps.

---

### 4. Authentication Strategy
Authentication mechanisms for different platforms were finalized.

- **Web Application:**  
  The web application will use **cookie-based authentication**.

- **Mobile Application:**  
  The mobile application will use **JWT (JSON Web Token) based authentication**.

This separation allows the project to follow common best practices for authentication across platforms.

---

## Decisions Made
- Customer presentations will follow a **role-based structure** (Presenter, Observer, Note Taker).
- **Cookie-based authentication** will be used for the **web platform**.
- **JWT token authentication** will be used for the **mobile application**.

---

## Action Items
- Prepare customer presentation roles before the next presentation.
- Continue development according to the defined milestones.
- Implement authentication strategies according to the decided architecture.


## Date: March 3, 2026  
**Course:** SWE 574  
**Location:** Online

---

## Discussion Points

### 1. Group Offer & Credit Transfer Mechanism
- **Transfer logic:** The credit of the first person to complete the task will be transferred exactly as defined (for example, 3 hours transfers as 3 hours, 1 hour transfers as 1 hour).
- **Excess credits:** Any additional credits on the provider side will be burned/discarded and will not be received by the recipient.

---

### 2. Upcoming Technical Implementations
- **User flow:** Authentication, Registration, and Onboarding processes will be implemented.
- **New feature:** Image Upload functionality will be added to the system.
- **Updates:** The Messaging system will be updated.

---

## Decisions Made
- Group offer credit transfer follows exact completed-task credit values.
- Provider-side excess credits are discarded and not transferred.
- Authentication, Registration, Onboarding, Image Upload, and Messaging updates are part of the upcoming implementation scope.

---

## Action Items
- Implement Authentication, Registration, and Onboarding user flows.
- Add Image Upload functionality.
- Update the Messaging system.


## Date: March 8, 2026  
**Course:** SWE 574  
**Attendees:** Yasemin, Selman, Zeynep, Dicle, Yusuf  
**Location:** Online  

---

## Agenda
- Final Milestone 1 preparation
- Customer presentation scenario planning
- Presentation role confirmation
- Pre-release preparation
- Distribution of missing deliverable work

---

## Discussion Points

### 1. Final Milestone 1 Preparation
The team held a final preparation meeting before the Customer Milestone 1 presentation.

The discussion focused on:
- Ensuring the demo scenario works smoothly
- Verifying that the core user flows are functional
- Identifying last-minute issues that could affect the demo
- Preparing a realistic user journey for the customer presentation

The importance of presenting a **stable and understandable product flow** was emphasized.

---

### 2. Customer Presentation Scenario
The team finalized the **Hive MVP presentation scenario** that demonstrates the main platform capabilities through a real-life use case.

The scenario includes:

- Forum discussions
- Creating a group service offer
- Users requesting a service
- Automatic group chat creation
- Mobile interaction during the service
- Completing the transaction
- Leaving reviews
- Reporting inappropriate behavior
- Admin moderation
- Creating a community event

The scenario centers around **users learning board games together** through a group service offer.

---

### 3. Presentation Role Distribution
Roles for the presentation were finalized to support the scenario demonstration.

| Member | Role |
|------|------|
| Yusuf | Presenter / Narrator |
| Zeynep | User looking for help |
| Selman | Interested participant |
| Yasemin | Interested participant |
| Dicle | Board game expert / Service provider |

The presenter will guide the scenario while other members **act as platform users** interacting with the system.

---

### 4. Missing Deliverables Distribution
The team reviewed the **Customer Milestone 1 Deliverables Specification** and identified missing sections.

Work was distributed across members including:

- Documentation sections for the milestone report
- Weekly meeting notes
- Links to UML diagrams in the wiki
- Scenario and mockup references
- Milestone reflection sections
- Individual contribution summaries

This ensured that remaining work was clearly assigned.

---

### 5. Pre-release Creation
The team discussed preparation of the required **pre-release software version**.

Planned steps included:

- Preparing a clean project state for release
- Creating a GitHub release with the required tag
- Ensuring the software can be built and run correctly
- Including instructions for deployment

The required release configuration:

Release Name: **0.1.0-alpha**  
Tag Name: **customer-milestone-1**  
Release Type: **Pre-release**

The release will represent the **current MVP state demonstrated during the presentation**.

---

## Decisions Made
- The Hive MVP demo will follow the **board game learning scenario**.
- Presentation roles were finalized for the customer milestone.
- Remaining milestone deliverables were distributed across team members.
- A pre-release version of the software will be prepared before the presentation deadline.

---

## Action Items
- Finalize the demo scenario flow.
- Complete remaining documentation sections.
- Prepare the pre-release version of the software.
- Verify demo stability before the customer presentation.

---

## Summary
This meeting focused on final preparations for the **Customer Milestone 1 presentation**.  
The team finalized the presentation scenario, confirmed member roles for the live demo, distributed remaining deliverable tasks, and discussed the preparation of the required pre-release software version. The goal of the meeting was to ensure that both the **demo and milestone submission** would be complete and aligned with the instructor’s expectations.

---

## Open Issues & Pending Tasks
- Final checks of documentation and wiki links are still required.
- The pre-release package must include all required build and deployment instructions.
- Demo stability must be verified before the presentation.


# Meeting Notes - SWE 574 Project Meeting

**Date:** March 14, 2026  
**Project:** The Hive 

---

# Attendees

- Yasemin
- Yusuf
- Selman
- Zeynep
- Dicle

---

# Milestone Report Responsibilities

| Section | Responsible |
|-------|-------------|
| A summary of the project status and any changes planned for moving forward | Zeynep |
| A summary of the customer feedback and reflections | Yasemin |
| List and status of deliverables | Yasemin |
| Evaluation of the status of deliverables and its impact on the project plan (reflection) | Yusuf, Selman, Dicle |
| Evaluation of tools and processes used to manage the team project | Yusuf, Selman, Dicle |
| The requirements addressed in this milestone | Yusuf, Selman, Dicle |
| Individual contributions | Yasemin, Zeynep, Yusuf, Selman, Dicle |

---

# Topics Discussed

## MVP Presentation Review

The team reviewed the **MVP presentation that was recently completed**.  
Feedback and observations from the presentation were discussed, and the team reflected on how clearly the system functionality was demonstrated.

The team agreed that presenting the system through a **real-life scenario** helped explain the platform effectively.

---

## Current Development Status

The current status of the system was reviewed.  
Team members shared updates regarding the components and features they are currently working on.

The discussion focused on identifying remaining development tasks and improving certain features based on feedback.

---

## Feature Improvement Discussions

The team discussed potential improvements for some of the platform features.

Key ideas included:

- Improving the **Event feature** to make event participation and scheduling clearer for users.
- Evaluating whether **Group Offers should allow multiple date options** instead of forcing a single mandatory date.


These ideas will be evaluated for implementation in the next development iterations.

---

# Next Steps

- Continue development of the **Event feature**
- Evaluate improvements for **Group Offer scheduling**
- Prepare and organize the **milestone report sections**
- Review deliverables and ensure they align with milestone requirements

---

# Action Items

| Task | Responsible |
|------|-------------|
| Prepare milestone report sections | Assigned members |
| Continue development of Event feature | Development team |
| Evaluate improvements for Group Offers | Development team |


---

# Meeting Notes - SWE 574 Project Meeting

**Date:** March 27, 2026
**Project:** The Hive

---

# Attendees

- Yasemin
- Selman
- Zeynep
- Dicle
- Yusuf

---

# Agenda

- Requirements review and validation process
- Assignment of requirements to team members
- Progress check on implemented features
- Mobile client gap analysis

---

# Discussion Points

## Requirements Review & Validation Process

The team agreed that all system requirements must be reviewed and validated before the upcoming milestone deadline.

The process defined:
- Each requirement will be assigned to a responsible team member.
- The responsible member will review the requirement and verify whether it has been **fully implemented** in the system.
- Related functionality will be **tested** by the reviewer.
- If any requirement is **missing or incomplete**, the reviewer must create a new GitHub issue describing the problem.
- If the requirement **lacks sufficient testing**, a separate test issue must be created to track adding automated or manual tests.

---

## Requirements Assignment by Feature

Requirements were distributed across team members as follows:

| Feature | Assignee |
|---------|----------|
| Feature 1 | @mzyavuz |
| Feature 2 | @yaseminsirin |
| Feature 3 | @mzyavuz |
| Feature 4 | @mzyavuz |
| Feature 5 | @sgunes16 |
| Feature 6 | @sgunes16 |
| Feature 7 | @sgunes16 |
| Feature 8 | @sgunes16 |
| Feature 9 | @sgunes16 |
| Feature 10 | @yusufizzetmurat |
| Feature 11 | @yusufizzetmurat |
| Feature 12 | @yusufizzetmurat |
| Feature 13 | @sgunes16 |
| Feature 14 | @mzyavuz |
| Feature 15 | @mzyavuz |
| Feature 16 | @mzyavuz |
| Feature 17 | @yusufizzetmurat |
| Feature 18 | @mzyavuz + @yaseminsirin |
| Feature 19 | @yusufizzetmurat |

---

## Mobile Client Gap Analysis

**@diclenaz7** was assigned the responsibility of reviewing **all missing features from the mobile client perspective** and creating GitHub issues for any functionality that is absent or incomplete on mobile.

This ensures the mobile application is tracked separately, as some backend-complete features may still lack full mobile implementation.

---

# Decisions Made

- All system requirements must be reviewed and validated before the milestone deadline.
- Each reviewer is responsible for creating GitHub issues for any missing implementation or test coverage gaps.
- @dicle will review the mobile client specifically and open issues for all mobile-side gaps.

---

# Action Items

| Task | Responsible |
|------|-------------|
| Review assigned requirements and verify implementation | @mzyavuz, @yaseminsirin, @sgunes16, @yusufizzetmurat |
| Create GitHub issues for any missing/incomplete implementations | All members |
| Create GitHub issues for any missing/insufficient tests | All members |
| Review all mobile client gaps and create GitHub issues | @dicle |

---

# Summary

This meeting focused on establishing a structured **requirements review and validation process** ahead of the milestone deadline. All system requirements were distributed among team members, each of whom is responsible for verifying implementation completeness and test coverage. @dicle was additionally assigned to audit the mobile client for feature gaps and track them through new GitHub issues.

---
