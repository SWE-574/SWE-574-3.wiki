Handshake status transitions for **Offer/Need** and **Event** flows. States and transitions align with the backend [Handshake model](https://github.com/SWE-574/SWE-574-3/blob/main/backend/api/models.py).

## Offer / Need handshake

```mermaid
stateDiagram-v2
    [*] --> pending: Express interest / Respond to need

    pending --> accepted: Requester approves session details
    pending --> denied: Requester declines
    pending --> cancelled: Either party cancels

    accepted --> completed: Both confirm completion
    accepted --> cancelled: Cancellation request approved
    accepted --> reported: Report issue
    accepted --> paused: Admin pauses

    reported --> accepted: Resolved
    reported --> cancelled: Resolved
    paused --> accepted: Resolved
    paused --> cancelled: Resolved

    completed --> [*]
    denied --> [*]
    cancelled --> [*]
```

## Event participation (handshake for Event service)

```mermaid
stateDiagram-v2
    [*] --> accepted: Join event

    accepted --> checked_in: Participant checks in (within 24h window)
    accepted --> cancelled: Participant leaves (before lockdown)

    checked_in --> attended: Organizer marks attended
    checked_in --> no_show: Organizer completes event without marking

    attended --> [*]
    no_show --> [*]
    cancelled --> [*]
```

## State summary

| Status | Used in | Description |
|--------|---------|-------------|
| **pending** | Offer/Need | Interest expressed; provider may initiate session details. |
| **accepted** | Offer/Need, Event | Agreement reached (Offer/Need: credits provisioned; Event: joined). |
| **denied** | Offer/Need | Requester declined session details. |
| **cancelled** | Both | Handshake cancelled; credits refunded when applicable. |
| **completed** | Offer/Need | Both confirmed completion; credits transferred. |
| **reported** | Offer/Need | Dispute reported; admin may pause or resolve. |
| **paused** | Offer/Need | Admin paused during investigation. |
| **checked_in** | Event | Participant checked in during lockdown window. |
| **attended** | Event | Organizer confirmed attendance. |
| **no_show** | Event | Marked no-show when event completed. |
