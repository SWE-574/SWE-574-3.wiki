# Sequence Diagram - Event Join, Check-In, and Complete

Flow for an **Event**: participant joins, checks in within the 24-hour window, organiser marks attendance, then organiser completes the event. Events do not use TimeBank credits.

```mermaid
sequenceDiagram
    participant P as Participant
    participant F as Frontend
    participant API as Backend API
    participant DB as Database
    participant O as Organiser

    Note over P,O: 1. Join event
    P->>F: Click Join event
    F->>API: POST /handshakes/join-event/
    API->>API: Validate: not own event, not banned, capacity, future time
    API->>DB: Create Handshake (status=accepted, provisioned_hours=0)
    API->>DB: Create Notification (organiser)
    API-->>F: Handshake created
    F-->>P: Joined

    Note over P,O: 2. Check-in (within 24h before start)
    P->>F: Click Check in
    F->>API: POST /handshakes/{id}/checkin/
    API->>API: Validate: lockdown window, status=accepted
    API->>DB: Update Handshake (status=checked_in)
    API->>DB: Create Notification (organiser)
    API-->>F: OK
    F-->>P: Checked in

    Note over P,O: 3. Organiser marks attended
    O->>F: Mark participant attended
    F->>API: POST /handshakes/{id}/mark-attended/
    API->>DB: Update Handshake (status=attended)
    API->>DB: Create Notification (participant)
    API-->>F: OK
    F-->>O: Marked attended

    Note over P,O: 4. Organiser completes event
    O->>F: Mark event complete
    F->>API: POST /services/{id}/complete-event/
    API->>DB: Remaining accepted/checked_in -> no_show
    API->>DB: Update no_show_count; apply 14-day ban if >= 3
    API->>DB: Service status=Completed, set evaluation windows
    API->>DB: Create Notifications (feedback window)
    API-->>F: OK
    F-->>O: Event completed
```

## Key constraints

- **Join:** Only when event is Active, has future `scheduled_time`, user not event-banned, capacity available.
- **Leave:** Participant can cancel (Handshake → cancelled) only **before** the 24-hour lockdown window.
- **Check-in:** Allowed only when current time is within 24 hours before `scheduled_time` and before event start; Handshake must be `accepted`.
- **Complete:** Only the organiser; all handshakes still in `accepted` or `checked_in` become `no_show`; evaluation windows open for `attended` participants.
