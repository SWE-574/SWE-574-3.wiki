---
title: Sequence Diagram — Handshake Flow (Offer/Need)
---
```mermaid
sequenceDiagram
    participant R as Requester
    participant F as Frontend
    participant API as Backend API
    participant DB as Database
    participant P as Provider

    Note over R,P: 1. Express interest
    R->>F: Click "Express Interest"
    F->>API: POST /handshakes/ (create handshake)
    API->>DB: Create Handshake (pending, provisioned_hours=service.duration)
    API->>DB: Create Notification (provider)
    API-->>F: Handshake created
    F-->>R: Success

    Note over R,P: 2. Provider initiates session details
    P->>F: Open Initiate Modal, enter location, duration, time
    F->>API: POST /handshakes/{id}/initiate/
    API->>DB: Update Handshake (exact_location, exact_duration, scheduled_time, provider_initiated=true)
    API->>DB: Create Notification (requester)
    API-->>F: OK
    F-->>P: Session details sent

    Note over R,P: 3. Requester approves or declines
    R->>F: Open Session Details, click Approve
    F->>API: POST /handshakes/{id}/approve/
    API->>API: Set provisioned_hours = exact_duration (Offer/Need)
    API->>DB: Provision TimeBank (debit receiver)
    API->>DB: Update Handshake (status=accepted)
    API->>DB: Create TransactionHistory (provision)
    API->>DB: Create Notification (provider)
    API-->>F: OK
    F-->>R: Handshake accepted

    Note over R,P: 4. Both confirm completion
    R->>F: Confirm completion
    F->>API: POST /handshakes/{id}/confirm/
    API->>DB: Update Handshake (receiver_confirmed_complete=true)
    P->>F: Confirm completion
    F->>API: POST /handshakes/{id}/confirm/
    API->>DB: Update Handshake (provider_confirmed_complete=true, status=completed)
    API->>API: complete_timebank_transfer(handshake)
    API->>DB: Credit provider, Create TransactionHistory (transfer)
    API-->>F: OK
    F-->>P: Service completed
