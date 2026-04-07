# 16.02.2026 - Software Project Guidelines & Course Notes

## 1. Core Feature Requirements
Connectivity & Social Integration
• Offline Access: Users must be able to view details of an existing/current event even without an active internet connection.
• Social & Accessibility:
Following System: A "Follow/Add Friend" feature must be implemented.
Privacy: Users must have the option to set their profiles/activities to Public or Private.
SSO: Google SSO is not a strict requirement. Focus on Email Verification instead.
Event & Offer Management

Capacity & Urgency: The ranking algorithm should prioritize "filling the gap." For example, if an event is at 3/4 capacity, it should be boosted as "urgent" because only one more person is needed.
Lifecycle of Events: For short-term or "flash" events, the logic is "whoever wants to go, goes."
Curation: Moderators should have the ability to showcase/curate events to improve visibility.
Quotas: Organizers should have an optional feature to set a participant quota for events.
Reporting: A mechanism to report/complain about an event must be included.


## 2. Business Logic & Algorithms
Group Logic

Voting/Posting: When an offer is posted as a group, the receiver is defined as the entire group (all members).
Notification Triggers

Proximity: Push notifications based on proximity to a "hot event" are a desired feature ("olsa güzel olur").
Ranking & Discovery

Search & Ranking: This is a high-priority area. The system needs strong ranking capabilities.
Recency vs. Frequency: The algorithm should consider how often an event occurs and when it last happened to avoid stale content.
Technical Focus: Use similarity scores and distinct attributes to power the recommendation engine.


## 3. Technical & Administrative Requirements
Verification & Handshake

Task Completion: To prove a user was actually at an event, the system should use a combination of QR Codes and GPS/Location verification.
Admin & Management

Interface: Administrative management of users and offers will not be handled within the mobile app. A dedicated external method (likely a web dashboard) is expected.
Data & Tech Stack Priorities

Database/Logic: Use Graph structures for tracking user transactions to better map relationships and interactions.
Engine: The core value of the app lies in the Recommendation and Search systems. These must be robust and sophisticated.


# 23.02.2026 - Software Project Guidelines & Course Notes
## 1. Software Requirements Specification (SRS) & Documentation
The Core Purpose: The ultimate goal of an SRS document is to eliminate the excuses "we didn't know" or "we forgot."

Key Pillars: Consistency, specificity, and organization are crucial for success.

Shared Language: Establish a clear terminology dictionary so the whole team speaks the same language.

Keep it Lean: Skip writing detailed scenarios for standard features (like a basic login) unless they have unique or custom mechanics.

## 2. Mockups & User Journeys
A Thinking Tool: Mockups are not just pictures; they are a thinking tool. Ask yourself, "If I were using this, what would I do next?"

Real Data over Filler: Base your mockups on real scenarios. Avoid using "lorem ipsum" or keyboard smashes ("asd").

Early Detection: Initial mockups show how the system will evolve and help catch missing features early. Skipping mockups leads to wasted coding time later.

Purposeful Journeys: Define exactly what happens when a new offer is made, a request is submitted, or an event is created. Every action must have a clear purpose.

Anticipate Everything: Map out all anomalies. You must design for both the Happy Path (everything works) and the Unhappy Path (e.g., an offer is sent but fails to deliver).

## 3. Milestone Planning & Customer Demos
Milestone Separation: Define separate milestones for internal organizational goals and customer-facing deliverables.

The First Customer Milestone: This is your first major checkpoint. The primary goal is to make the customer feel heard and confident that the team understands the project.

Lay the Foundation: The first milestone must show realistic, connected functionality: basic login/register, backend services running, and frontend/mobile communicating with the backend successfully.

Zero Tolerance for Crashes: Especially on mobile, the demo must not crash. No fatal errors.

Demo Strategy: Write a specific script for the demo. Decide exactly who will present and how. Every demo scenario must have a purpose (e.g., "I am showing you this specific workflow because I need your feedback on X").

## 4. Feature Development: Algorithms & Recommendations
Parallel Development: Never leave core requirements, like the recommendation engine, to the very end. Develop features in parallel.

User Visibility: Research and implement algorithms to balance user visibility. Use probability and statistics to highlight new users while still rewarding power users (frequent service providers).

Recommendation Pipeline: Approach this logically: Identify required data -> Research -> Estimate the effort -> Implement.

Recommendation Milestone: Set a specific internal milestone for the recommendation engine. It must be completed before the Minimum Viable Product (MVP) launch.

## 5. Testing & Quality Assurance
Test Definitions: Understand the distinction between Unit Tests (testing specific code-level features) and Acceptance Tests (testing if business requirements are met).

Acceptance Formats: Ensure testing protocols align with your acceptance criteria.

Testing Algorithms: Specifically research and define how the recommendation algorithm will be tested for accuracy and fairness.

## 6. Code Management & Repository Structure
Fearless Peer Reviews: Review each other's code without fear. Be ruthless but respectful. Do not hesitate to reject a Pull Request if it doesn't meet standards—there is no room for hard feelings.

Protect the Core: The main branch must be protected at all times.

Repository Organization: Create separate repositories for Mobile and Backend/Frontend. Link these within a master/main repository.

The Main Repo README: The main repository must include a comprehensive explanation: "Who are we?", an introduction to the repo structure, instructions on how to download/install, and all vital project details.


# 02.03.2026 - Software Project Guidelines & Course Notes
## 1. Presenting to Customers vs. Deliverables
Purpose: The main goal of presenting to a customer is to gather feedback, while deliverables focus on requirements, design, and deployment.

Presentation Strategy: It is crucial to decide what to show, which features to highlight, and how to present them. A good presentation should be clear, step-by-step, and easy to follow.

Feedback Loop: Present even the points you are uncertain about to get the customer's perspective. The earlier you receive feedback, the better the final project will be.

## 2. Scenario-Based Presentations
Context: Scenarios should include details like when, how, and on which device the application is used (for example, if the PC is not working, show how it works on a phone).

User Experience (UX): Instead of just listing features, show them through a lived experience (for example, demonstrating track history within a realistic usage context).

Creative Storytelling: Write scenarios based on how the user would actually imagine and interact with the application under specific conditions.

## 3. Milestones and Project Evaluation
Milestone Management: Set clear milestones and document what has been completed versus what is still pending.

Status Assessment: Conduct regular evaluations to see what was overlooked or not initially accounted for.

Inferences: Record and present the key takeaways and conclusions reached during the process.


# 30.03.2026 - Software Project Guidelines & Course Notes

## 1. Customer Presentation Fundamentals
Requirements, design, planning, and elicitation remain critical — these fundamentals are still essential even at the customer presentation stage.

## 2. Elicitation & Feature Clarifications
Messaging Constraint: Messaging will only be allowed through services. Users will NOT be able to send direct messages to someone they simply follow — communication must happen in the context of a service interaction.

## 3. Recommendation Algorithm
Follow Relationships: Users that someone follows are highly important signals and must be heavily utilized within the recommendation algorithm.

Service History: Past interactions with services — such as tags used, people involved, etc. — are also critical inputs for the recommendation engine. Prior service engagement must be factored into recommendations.

## 4. Demo Data Quality
Realistic Data: The demo must contain a realistic and sufficient amount of data — services, people, reviews, messages, and all other entities must be populated meaningfully.

No Test Artifacts: Any test users, test data, or placeholder entries (e.g., "test", "test user", "fdsafads") must be completely removed before the demo.

Scenario-Aligned Data: All data present in the demo must be coherent with and support the demo scenario. Irrelevant or inconsistent data undermines the presentation.

Scenario Reset Capability: The system must support the ability to reset the demo scenario and start fresh if needed.


# 06.04.2026 - Software Project Guidelines & Course Notes

## 1. Mobile-First UX Design
Design UX by leveraging the unique advantages of mobile devices — a pocket-sized tool that can display maps, send messages, and capture photos on the spot.

## 2. Photo Sharing as a Community Driver
Photo sharing is essential for fostering community growth. For example, if a user posted a cookie-baking service and shared a photo of the freshly baked cookies with tea visible in the background, another user might think "this kind of activity would be great for a Saturday" — and be motivated to use the app. Organic, real-life photos drive engagement and discovery far more effectively than plain text.

## 3. Handshake Flow Must Be Seamless on Both Platforms
The full handshake process (the end-to-end lifecycle of a service interaction) must feel fluid and well-designed on both mobile and web. A smooth handshake UX gives users a positive feeling, encourages them to share what they've provided/received through the app, and strengthens the community.

## 4. Prompt Post-Service Reviews
Reviews should be written immediately after a service is completed, while the experience is still fresh. The longer users wait, the less detail and genuine emotion they can recall. Earlier reviews are more detailed, more impactful, and more useful for the community.

## 5. Transaction History Page UX
The personal transaction history page (visible only to the user) is equally important from a UX perspective. A user who has been on the platform for years should be able to explore:
- Which services they received or provided
- What reviews they wrote or received
- Who they interacted with
- What photos they uploaded
- How many hours they gave and received per month/year

**Visualization:** Graphs are more effective than plain lists for showing this kind of historical data.

**Filtering:** Collapsing all filters into a single button (years, reviews, events, etc.) simplifies the page and makes it much easier to navigate.