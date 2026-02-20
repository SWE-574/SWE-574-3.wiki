## Scenario 1: The Receiver Evaluates the Provider
In this scenario, Alice (the Provider) has just finished delivering a 2-hour tutoring session (an "Offer") to Bob (the Receiver).

- Both Bob and Alice confirm the completion of the service.
- Upon mutual confirmation, the agreed-upon time currency transfers between their accounts.
- Feedback functionality becomes available to Bob immediately after this completion. * Because Bob is a verified participant, the system authorizes him to leave a verified review.
- Bob is presented with categorical traits instead of standard star ratings.
- He selects the positive traits "Punctual" and "Helpful" to describe Alice's service delivery.
- Bob also writes a comment, which the system saves in the "review (post-transaction)" state rather than as a public inquiry.
- Alice's public profile updates to aggregate and display these newly acquired positive traits.
- Alice's overall "Hot Score" ranking may increase due to the positive reputation and the new comment.

## Scenario 2: The Provider Evaluates the Receiver
In the same transaction, Alice (the Provider) also needs to evaluate Bob (the Receiver) to ensure community accountability.

- Alice gains access to the feedback mechanism immediately after the transaction completion is confirmed.
- As a participant in the completed handshake, she initiates a verified review for Bob.
- Alice evaluates Bob using the same categorical traits system.
- Bob was difficult to coordinate with and arrived significantly behind schedule, so Alice selects the negative traits "Late" and "Unhelpful".
- Because negative traits are strictly for internal use, they are recorded in the database but are not displayed to the community.
- Bob's public profile continues to show only his positive reputation.
- However, Bob's overall "Hot Score" ranking may decrease internally due to the negative reputation variables in the ranking formula.

## Scenario 3: The Receiver (Owner of the Need) Evaluates the Provider
In this scenario, David has received the help he requested, and Elena has finished assembling the furniture.

- Completion & Transfer: Both David and Elena confirm through the Handshake protocol that the service has been completed. The TimeBank hours held in escrow are officially transferred from David's account to Elena's account.
- Review Authorization: Immediately upon completion, the system unlocks the verified feedback mechanism for David.
- Trait Selection: Because David is evaluating the person who did the work, he focuses on her service delivery. He is presented with our categorical traits. He selects "Punctual" (since she arrived on time) and "Helpful."
- Verified Comment: David writes a brief text review ("Elena was incredibly efficient and brought her own tools!"). The system categorizes this as a post-transaction verified review, permanently linking it to David's original "Need" post.
- Profile Update: Elena's public profile immediately updates to reflect these new positive traits. Her overall "Hot Score" increases, making any future "Offers" she posts more visible on the platform's service map.

## Scenario 4: The Provider Evaluates the Receiver (Owner of the Need)
Even though David is the one who asked for help, Elena must also evaluate him. In a time-banking community, how a user behaves when receiving a service (e.g., being communicative, providing a safe environment) is just as important as how they provide one.

- Review Authorization: Upon mutual confirmation of the Handshake, Elena is also prompted by the system to evaluate David.
- Trait Selection: Elena uses the same categorical trait system. David was very polite and offered her water while she worked, so she selects the positive trait "Kind."
- Handling Negative Experiences (Alternative Path): If David had been disrespectful or grossly misrepresented the amount of work required, Elena could select negative traits (e.g., "Rude" or "Unhelpful"). As dictated by our SRS, these negative traits would be stored internally in the NegativeRep entity. They would invisibly lower David's Hot Score without displaying a public mark of shame on his profile.
- Profile Update: Assuming the positive path, David's public profile aggregates the "Kind" trait, building his reputation as a good community member to work with, making it easier for him to find help for his "Needs" in the future.


## Scenario 5: The Participant Evaluates the Organizer and Event
In this scenario, Sarah (the Participant) is attending a "Community Garden Cleanup" event hosted by Mark (the Organizer).

- Attendance Verification: Sarah arrives at the community garden. Mark has his phone out displaying the Event's unique QR Code. Sarah scans it with her Hive app, instantly verifying her attendance in the system.
- Event Completion: The event is scheduled to end at 4:00 PM. Mark finishes everything early and manually clicks "Close Event" at 3:30 PM. (If he hadn't, the system would have automatically triggered completion at 4:01 PM).
- Review Authorization: Immediately upon the event closing, the system unlocks the feedback module for Sarah and all other verified attendees. Users who RSVP'd but did not scan the QR code are locked out of the review process.
- Trait Selection: Sarah is prompted to evaluate Mark as an Organizer. Instead of the standard Service traits, she is presented with Event-specific traits. She selects the positive traits "Well-Organized" and "Welcoming".
- Verified Comment: Sarah leaves a written review: "Great event, Mark had all the gloves and bags ready for us!"
- System Aggregation (Behind the Scenes): The system collects Sarah's review along with the reviews from the 14 other verified attendees.

## Scenario 6: The Organizer Manages the Event and Participants
In this parallel scenario, Mark (the Organizer) is managing the conclusion of the same event.

- Managing Completion: Mark officially closes the event early via the app UI.
- No Participant Evaluation: Unlike a standard 1-to-1 Service Handshake, Mark is not prompted to evaluate Sarah or the other attendees. The system recognizes his role as an Organizer and skips the evaluation phase for him.
- Handling Disruptions: During the event, one attendee, John, showed up, scanned the QR code, but then immediately started harassing other volunteers. Since Mark cannot leave a negative review for John, he navigates to John's profile on the attendee list and uses the "Report User" function. He selects "Disruptive Behavior" and submits it directly to the platform administrators for moderation.
- Hot Score Calculation: Once the event feedback window closes (e.g., after 48 hours), the backend processes the 15 attendee reviews. The system calculates the average of the positive and negative event traits assigned to Mark.
- Profile Update: This aggregated average is then injected into Mark's overall reputation formula as exactly one weighted evaluation. Mark's public profile updates to show his new Event-specific badges, and his Hot Score gets a balanced boost, reflecting a successful community contribution without breaking the platform's ranking economy.
