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
✅ Stack: Backend: Django | Frontend: React Native | DB: PostgreSQL | Infrastructure: DigitalOcean.

✅ Version Control: GitHub will be used with mandatory branch protection and CI/CD pipelines.

✅ Methodology: "Iterative Development" – focus on core features in the first 4 weeks to avoid over-engineering.

✅ Communication: Weekly sync-ups are scheduled for every Friday.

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
✅ Documentation: Agile SRS format will be strictly followed.

✅ SRS: Identified conflicts will be resolved, and additional sections will be added as needed.

✅ Design: Each member is completely responsible for the use case, scenario (happy/alternative), mockup, and diagram of their assigned feature.

✅ Infrastructure: Tech Stack is identified for the project.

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