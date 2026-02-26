## Forum & Community Module — Scenario-Based User Stories

### Scenario 1: A Community Member Creates an Event Post

In this scenario, Lina (a registered User) wants to organize a weekend photography walk for the community.
Lina navigates to the Forum → Events section and clicks “Create Event.”
The system verifies that she is authenticated and authorized to create community content.
She fills in the required event details:

* Title: “Sunset Photography Walk”
* Description
* Date & Time
* Location
* Category
* Optional participant quota (15 people)

Upon submission, the system validates the inputs and confirms that:

* The date is in the future.
* The location field is valid.
* No time-credit transaction is attached.
The event is successfully published to the public event feed.

All community members can now:

* View the event.
* Join (if authenticated).
* See remaining slots (e.g., 3/15).

Because this is a community event — not a service exchange — no TimeBank hours are reserved or transferred.
The event lifecycle is initialized in the OPEN state.

### Scenario 2: A User Joins a Quota-Limited Event

In this scenario, Daniel discovers Lina’s photography event while browsing the forum.
He opens the event page and reviews:

* Event description
* Organizer profile
* Date & location
* Slot availability (12/15 joined)
Daniel clicks “Join Event.”

The system verifies:
* He is authenticated.
* The quota has not been reached.
* The event is not cancelled or locked.

Upon validation, Daniel’s participation status moves to:

JOINED

The participant count updates in real time:
12/15 → 13/15

If the quota reaches its limit, the system automatically:
* Closes participation.
* Displays “Event Full.”
* Disables the Join button.
Daniel may cancel participation freely before the check-in window opens. 
Once the 24-hour check-in window opens, the system disables the 'Cancel Participation' button for all joined users to lock in the expected headcount for the organizer.

### Scenario 3: Check-In Window Opens Before the Event

24 hours before the photography walk begins, the system automatically transitions the event lifecycle.
The Check-In Window opens. Once the 24-hour check-in window opens, the system disables the 'Cancel Participation' button for all joined users to lock in the expected headcount for the organizer.

All users in JOINED status receive a notification:

“Check-in is now open. Confirm your attendance.”
Daniel confirms his attendance by clicking “Check-In.”
His status updates to:
CHECK-IN
From this moment:
* The organizer can no longer edit event details.
* Date, time, and location become locked.
* The participant list stabilizes.
The check-in window automatically closes at the exact event start time. Users who have not transitioned from JOINED to CHECK-IN by this time are locked out of attendance.

### Scenario 4: Attendance Verification via QR Code

On the day of the event, Lina arrives at the location and opens the event management screen.
The system generates a unique event QR code tied to the event ID.
Participants who previously checked in scan the QR code using the Hive app.

When Daniel scans the code:

* The system verifies his CHECK-IN status.
* Confirms location/time validity.
* Prevents duplicate scans.

His participation status updates to:
ATTENDED
Another user, who remained in the JOINED state because they missed the check-in window, attempts to scan the QR code. The system strictly rejects the scan and displays an error, ensuring only verified users are logged.

### Scenario 5: Organizer Completes the Event

After the photography walk concludes, Lina returns to the event dashboard.
She clicks “Mark Event as Completed.”

The system verifies:

* Event time has passed (or manual override is allowed).
* QR attendance scans exist.

All ATTENDED participants automatically transition to:
COMPLETED
The event lifecycle is now closed.

Because no time credits were involved:

* No escrow release occurs.
* No balance updates happen.

However, attendance records are permanently stored for:

* Community contribution metrics
* Reputation signals
* Event participation history

### Scenario 6: Organizer Cancels the Event

In an alternative path, Lina must cancel the event due to severe weather.
She selects “Cancel Event.”
The system requires a mandatory cancellation reason:
“Heavy rain forecast — unsafe conditions.”

Upon confirmation:

* Event status → CANCELLED
* Event removed from public feed
* Join actions disabled

All participants in JOINED or CHECK-IN status receive notifications:
“Event cancelled by organizer. Reason: Heavy rain forecast.”
No penalties apply to participants.
The lifecycle terminates without attendance verification.

### Scenario 7: Community Moderation of an Event Post (ADMIN PANEL)

In this scenario, another organizer posts an inappropriate or misleading event.
Multiple users report the event using the Report Content function.

They select reasons such as:
* Misleading information
* Spam
* Inappropriate content

The system aggregates reports and flags the event for moderation review.

An Admin evaluates the case and may:

* Remove the event.
* Suspend the organizer.
* Lock the thread discussion.

If removed, the event status becomes:
REMOVED BY MODERATION
Participants are notified of the administrative action.

## Forum / Community Module — Scenario-Based User Stories

### Scenario 1: A User Creates a Forum Post
In this scenario, Emma (an authenticated User) wants to start a discussion about improving community engagement.
Emma navigates to the Forum Module and clicks “Create Post.”
The system verifies that she is logged in and authorized to create content.

She enters:
* Title: “How can we improve local participation?”
* Body text describing her ideas
* Category: Community Ideas

Upon submission, the system validates:
* Title is not empty
* Body meets minimum length
* No prohibited content detected
After validation, the post is successfully published.
The post immediately becomes visible in the public forum feed where other users can:

* Read the discussion
* React (if enabled)
* Leave comments

The post enters the ACTIVE state.

Visitors may view the post in read-only mode if the forum is public.

### Scenario 2: Users Engage Through Comments

In this scenario, Liam reads Emma’s post and wants to contribute to the discussion.
He scrolls to the comment section and submits a response sharing his suggestions.

The system verifies:
* Liam is authenticated
* The thread is not locked
His comment is published instantly and displayed chronologically.

Other users can reply, creating a structured discussion thread.

Liam later notices a typo and edits his comment.

Because the edit policy allows owner modifications, the system updates the comment while preserving edit history (if logging is enabled).
If Liam chooses to delete the comment, the system performs a soft delete, replacing the content with:
“Comment removed by author.”


### Scenario 3: A User Reports Inappropriate Content
In this scenario, Sofia encounters a post containing offensive language.
She clicks “Report Content.”

The system prompts her to:
* Select a reason (Spam, Harassment, Inappropriate Content, etc.)
* Provide an optional explanation

Upon submission:
* The report is logged
* The content is flagged for moderation review
* No immediate removal occurs automatically
Admins receive the report in the moderation dashboard.
The post remains visible unless urgent thresholds are triggered.

### Scenario 4: Admin Moderates Reported Content

An Admin reviews Sofia’s report from the moderation panel.
After evaluating the flagged post, the Admin determines it violates community guidelines.

The Admin performs a moderation action:

* Removes the post from public view
* Logs the action in the audit trail

The system updates the post state to:

REMOVED BY MODERATION

If necessary, the Admin may also:

* Issue a warning to the author
* Temporarily suspend posting privileges

Users attempting to access the removed post see:
“This content has been removed by moderation.”

### Scenario 5: Admin Locks a Heated Discussion Thread

In this scenario, a discussion escalates into repeated arguments and personal attacks.
Multiple reports are filed, and comment velocity spikes.
An Admin intervenes and selects “Lock Thread.”

The system enforces the lock immediately:

* New comments are disabled
* Existing comments remain visible
* Reaction features may also be frozen

Users attempting to comment see:
“This thread has been locked by moderators.”
The thread remains readable for archival and transparency purposes.

Scenario 6: Handling Deleted Users
In this edge case scenario, a user deletes their account after participating in forum discussions.
The system preserves discussion integrity by retaining their content.
However, authorship metadata is anonymized.
Posts and comments previously created by the user now display:
Author: “Deleted User”
All moderation, reporting, and structural relationships remain intact.

## User Stories of Post‐Transaction Rating & Evaluation System After Offer–Request–Event Completion

### Scenario 1: The Receiver Evaluates the Provider
In this scenario, Alice (the Provider) has just finished delivering a 2-hour tutoring session (an "Offer") to Bob (the Receiver).

- Both Bob and Alice confirm the completion of the service.
- Upon mutual confirmation, the agreed-upon time currency transfers between their accounts.
- Feedback functionality becomes available to Bob immediately after this completion. * Because Bob is a verified participant, the system authorizes him to leave a verified review.
- Bob is presented with categorical traits instead of standard star ratings.
- He selects the positive traits "Punctual" and "Helpful" to describe Alice's service delivery.
- Bob also writes a comment, which the system saves in the "review (post-transaction)" state rather than as a public inquiry.
- Alice's public profile updates to aggregate and display these newly acquired positive traits.
- Alice's overall "Hot Score" ranking may increase due to the positive reputation and the new comment.

### Scenario 2: The Provider Evaluates the Receiver
In the same transaction, Alice (the Provider) also needs to evaluate Bob (the Receiver) to ensure community accountability.

- Alice gains access to the feedback mechanism immediately after the transaction completion is confirmed.
- As a participant in the completed handshake, she initiates a verified review for Bob.
- Alice evaluates Bob using the same categorical traits system.
- Bob was difficult to coordinate with and arrived significantly behind schedule, so Alice selects the negative traits "Late" and "Unhelpful".
- Because negative traits are strictly for internal use, they are recorded in the database but are not displayed to the community.
- Bob's public profile continues to show only his positive reputation.
- However, Bob's overall "Hot Score" ranking may decrease internally due to the negative reputation variables in the ranking formula.

### Scenario 3: The Receiver (Owner of the Need) Evaluates the Provider
In this scenario, David has received the help he requested, and Elena has finished assembling the furniture.

- Completion & Transfer: Both David and Elena confirm through the Handshake protocol that the service has been completed. The TimeBank hours held in escrow are officially transferred from David's account to Elena's account.
- Review Authorization: Immediately upon completion, the system unlocks the verified feedback mechanism for David.
- Trait Selection: Because David is evaluating the person who did the work, he focuses on her service delivery. He is presented with our categorical traits. He selects "Punctual" (since she arrived on time) and "Helpful."
- Verified Comment: David writes a brief text review ("Elena was incredibly efficient and brought her own tools!"). The system categorizes this as a post-transaction verified review, permanently linking it to David's original "Need" post.
- Profile Update: Elena's public profile immediately updates to reflect these new positive traits. Her overall "Hot Score" increases, making any future "Offers" she posts more visible on the platform's service map.

### Scenario 4: The Provider Evaluates the Receiver (Owner of the Need)
Even though David is the one who asked for help, Elena must also evaluate him. In a time-banking community, how a user behaves when receiving a service (e.g., being communicative, providing a safe environment) is just as important as how they provide one.

- Review Authorization: Upon mutual confirmation of the Handshake, Elena is also prompted by the system to evaluate David.
- Trait Selection: Elena uses the same categorical trait system. David was very polite and offered her water while she worked, so she selects the positive trait "Kind."
- Handling Negative Experiences (Alternative Path): If David had been disrespectful or grossly misrepresented the amount of work required, Elena could select negative traits (e.g., "Rude" or "Unhelpful"). As dictated by our SRS, these negative traits would be stored internally in the NegativeRep entity. They would invisibly lower David's Hot Score without displaying a public mark of shame on his profile.
- Profile Update: Assuming the positive path, David's public profile aggregates the "Kind" trait, building his reputation as a good community member to work with, making it easier for him to find help for his "Needs" in the future.


### Scenario 5: The Participant Evaluates the Organizer and Event
In this scenario, Sarah (the Participant) is attending a "Community Garden Cleanup" event hosted by Mark (the Organizer).

- Attendance Verification: Sarah arrives at the community garden. Mark has his phone out displaying the Event's unique QR Code. Sarah scans it with her Hive app, instantly verifying her attendance in the system.
- Event Completion: The event is scheduled to end at 4:00 PM. Mark finishes everything early and manually clicks "Close Event" at 3:30 PM. (If he hadn't, the system would have automatically triggered completion at 4:01 PM).
- Review Authorization: Immediately upon the event closing, the system unlocks the feedback module for Sarah and all other verified attendees. Users who RSVP'd but did not scan the QR code are locked out of the review process.
- Trait Selection: Sarah is prompted to evaluate Mark as an Organizer. Instead of the standard Service traits, she is presented with Event-specific traits. She selects the positive traits "Well-Organized" and "Welcoming".
- Verified Comment: Sarah leaves a written review: "Great event, Mark had all the gloves and bags ready for us!"
- System Aggregation (Behind the Scenes): The system collects Sarah's review along with the reviews from the 14 other verified attendees.

### Scenario 6: The Organizer Manages the Event and Participants
In this parallel scenario, Mark (the Organizer) is managing the conclusion of the same event.

- Managing Completion: Mark officially closes the event early via the app UI.
- No Participant Evaluation: Unlike a standard 1-to-1 Service Handshake, Mark is not prompted to evaluate Sarah or the other attendees. The system recognizes his role as an Organizer and skips the evaluation phase for him.
- Handling Disruptions: During the event, one attendee, John, showed up, scanned the QR code, but then immediately started harassing other volunteers. Since Mark cannot leave a negative review for John, he navigates to John's profile on the attendee list and uses the "Report User" function. He selects "Disruptive Behavior" and submits it directly to the platform administrators for moderation.
- Hot Score Calculation: Once the event feedback window closes (e.g., after 48 hours), the backend processes the 15 attendee reviews. The system calculates the average of the positive and negative event traits assigned to Mark.
- Profile Update: This aggregated average is then injected into Mark's overall reputation formula as exactly one weighted evaluation. Mark's public profile updates to show his new Event-specific badges, and his Hot Score gets a balanced boost, reflecting a successful community contribution without breaking the platform's ranking economy.

---

## Group Offer Module — Scenario-Based User Stories

### Scenario 1: A Provider Creates a Group Offer and All Participants Complete In-Person (Happy Path)

In this scenario, Tarık (the Provider) is a certified yoga instructor who wants to offer a group morning yoga session to the community. He creates a Group Offer with a participant quota of 3 and location type set to In-Person.

- Offer Creation: Tarık fills in the title ("Morning Yoga"), category, duration (1 hour), and sets the participant quota to 3. The system publishes the offer to the public feed with 0/3 slots filled.
- Participants Express Interest: Ece, Mert, and Sude each click "Interest Offer" For each, the system verifies available time credits, blocks 1 credit from their TimeBank, creates an individual exchange in PENDING state, and auto-opens a private chat thread with the message "Hi! I'm interested in your service: Morning Yoga."
- Slots Filled: All 3 slots are now occupied. The system hides the offer from the public discovery feed. Tarık's Interests Panel shows all three participants in PENDING state.
- Handshake — Provider Submits Details: While each exchange is PENDING, Tarık submits the location ("Beşiktaş Kültür Parkı"), scheduled time (Saturday 09:00), and duration for all three exchanges.
- Participants Approve: Ece, Mert, and Sude each review the details and click Approve. All three exchanges transition to ACCEPTED. Each participant is immediately added to the Group Chat thread at the offer level, where they can coordinate with Tarık and each other.
- QR Code Completion: On Saturday morning, Tarık generates a unique QR code. Ece scans first — her exchange moves to COMPLETED and her 1 blocked credit is transferred to Tarık. Mert and Sude scan next — their exchanges also complete, but their credits are burned without being transferred to Tarık, as the first-completion rule was already triggered by Ece.
- Post-Completion: All three exchanges are COMPLETED. Tarık and each participant are prompted to leave a reputation rating for each other. Tarık's Hot Score increases based on the positive feedback received.

### Scenario 2: A Provider Runs a Remote Group Session with Dual Confirmation (Happy Path)

In this scenario, Berna (the Provider) wants to help others practice conversational English. She creates a Group Offer for an online session with a participant quota of 4 and location type set to Remote.

- Offer Creation: Berna fills in the title ("Conversational English Practice — B1/B2 Level"), category, and duration (1 hour). The offer is published to the public feed with 0/4 slots filled.
- Participants Express Interest: Ahmet, Lale, Ozan, and Nil each click "Interest Offer" over the next two days. The system blocks 1 credit from each participant's TimeBank, creates individual PENDING exchanges, and opens private chat threads with auto-sent opening messages. All four slots are filled and the offer is hidden from the public feed.
- Handshake — Provider Submits Details: Berna submits the Zoom meeting link and the scheduled time (Sunday 20:00) for all four exchanges. Each participant receives a notification and reviews the details.
- Participants Approve: All four participants find the details acceptable and click Approve. Their exchanges transition to ACCEPTED. Each participant is added to the Group Chat thread, where the group aligns on session topics together.
- Remote Completion — Dual Confirmation: After the Zoom session ends, Ahmet clicks "Confirm Completion" on his exchange. Berna also confirms from her side. Both confirmations are received — Ahmet's exchange transitions to COMPLETED and his 1 blocked credit is transferred to Berna, as he is the first participant to complete.
- Remaining Participants Complete: Lale, Ozan, and Nil each confirm completion on their side, and Berna confirms each in turn. Their exchanges reach COMPLETED, but their credits are burned — the first-completion transfer has already occurred. Berna receives 1 credit in total for the single group session.
- Post-Completion: All four exchanges are COMPLETED. Chat history is preserved. Both Berna and each participant are prompted to leave reputation ratings for each other.

### Scenario 3: A Participant Cancels Mid-Handshake and Another No-Shows on the Day (Alternative Path)

In this scenario, Kerem (the Provider) offers a group bike repair workshop with a participant quota of 3. Not all handshakes proceed smoothly — one participant cancels while in PENDING state after requesting a time change, and another does not show up on the day of the session.

- Offer Creation: Kerem creates the offer ("DIY Bike Repair Workshop"), sets the duration to 2 hours, location type to In-Person, and participant quota to 3. The offer is published with 0/3 slots filled.
- Participants Express Interest: Deniz, Alp, and Şule each express interest. The system blocks 2 credits from each participant's TimeBank and creates three individual PENDING exchanges with private chat threads.
- Handshake — Provider Submits Details: Kerem submits the workshop location ("Kadıköy Bisiklet Atölyesi") and scheduled time (Saturday 14:00) for all three exchanges.
- Deniz Approves: Deniz finds the details suitable and clicks Approve. Her exchange transitions to ACCEPTED and she is added to the Group Chat.
- Alp Requests Changes, Then Cancels: Alp finds the time inconvenient and clicks Request Changes, asking in the private chat whether 16:00 is possible. Kerem explains that 14:00 is the only available slot. Alp decides he cannot attend and cancels while still in PENDING. The system immediately returns his 2 blocked credits. The slot counter drops to 2/3 and the offer re-appears in the public feed.
- New Participant Fills the Slot: Can discovers the offer, expresses interest, and approves Kerem's details. His exchange transitions to ACCEPTED and he joins the Group Chat. All 3 slots are filled again and the offer is hidden from the feed.
- Şule Approves: Şule also approves the details. Her exchange transitions to ACCEPTED and she joins the group chat.
- Workshop Day — Deniz and Can Attend, Şule Does Not Show: Kerem generates the QR code. Deniz scans first — her 2 blocked credits are transferred to Kerem. Can scans second — his exchange completes but his credits are burned due to the first-completion rule. Şule does not arrive and never scans the QR code. Her exchange remains stuck in ACCEPTED state.
- Mutual Cancellation for Şule: Since cancellation of an ACCEPTED exchange requires mutual consent, Kerem initiates a cancellation request. Şule later logs in, sees the request, and consents. Her exchange transitions to CANCELLED and her 2 blocked credits are returned to her TimeBank. No credits are transferred to Kerem for her slot.
- Outcome: Kerem receives 2 credits in total. The system correctly handles both Alp's mid-process withdrawal and Şule's no-show by returning their blocked credits without any unfair deductions.

### Scenario 4: A Provider Attempts to Cancel a Group Offer With Active Exchanges (Alternative Path — Edge Case)

In this scenario, Selin (the Provider) has created a group photography editing workshop with a participant quota of 3 but wants to cancel the offer after some participants have already expressed interest. The system enforces cancellation rules to protect active participants.

- Offer Creation: Selin creates the offer ("Lightroom Editing Workshop for Beginners"), sets the duration to 2 hours, location type to In-Person, and participant quota to 3. The offer is published with 0/3 slots filled.
- Participants Express Interest: Burak and Hira each express interest. The system blocks 2 credits from each participant's TimeBank and creates two individual PENDING exchanges. Two private chat threads open between each participant and Selin.
- Provider Attempts to Cancel: Before submitting service details, Selin decides to cancel the offer due to a scheduling conflict. She navigates to her offer page and clicks "Cancel Offer." The system checks for active exchanges and detects two exchanges in PENDING state. Because cancellation is not permitted when PENDING exchanges exist, the system blocks the action and displays an error: "You cannot cancel this offer while there are active exchanges."
- Provider Attempts to Edit the Offer: Selin tries an alternative approach and attempts to edit the offer details (changing the duration from 2 hours to 1 hour) to discourage further interest. The system checks the exchange states and detects that one of the exchanges has since moved to ACCEPTED. The edit is blocked with the message: "You cannot edit this offer while an exchange is in ACCEPTED or COMPLETED state."
- Resolution via Individual Exchange Cancellations: Selin communicates through the private chat threads and explains her situation to both Burak and Hira. Burak, whose exchange is still in PENDING state, agrees and cancels unilaterally. His 2 blocked credits are returned immediately. Hira, whose exchange is in ACCEPTED state, agrees to mutually cancel. Both Selin and Hira confirm the cancellation. Hira's 2 blocked credits are returned to her TimeBank.
- Offer Cancellation Succeeds: With no remaining active exchanges, Selin successfully cancels the offer. The system requires a confirmation step before finalising. The offer transitions to CANCELLED and is removed from the public feed.
- Outcome: No credits are transferred to Selin. The system correctly enforced cancellation rules at each step, protected both participants from losing their blocked credits, and only allowed the offer to be cancelled once all exchanges were resolved.

