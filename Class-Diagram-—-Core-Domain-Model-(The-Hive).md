---
Class Diagram — Core Domain Model (The Hive)
---

```mermaid
classDiagram
    class User {
        +UUID id
        +string email
        +string first_name
        +string last_name
        +Decimal timebank_balance
        +int karma_score
        +string role
        +string featured_achievement_id
        +bool is_verified
        +bool is_onboarded
        --
        +save()
    }

    class Service {
        +UUID id
        +string title
        +string description
        +string type
        +Decimal duration
        +string location_type
        +string status
        +int max_participants
        +string schedule_type
        +DateTime scheduled_time
        +float hot_score
        --
        +is_in_lockdown_window()
        +save()
    }

    class Handshake {
        +UUID id
        +string status
        +Decimal provisioned_hours
        +Decimal exact_duration
        +DateTime scheduled_time
        +bool provider_initiated
        +bool requester_initiated
        +bool provider_confirmed_complete
        +bool receiver_confirmed_complete
        --
        +save()
    }

    class ChatMessage {
        +UUID id
        +string body
        +DateTime created_at
    }

    class Notification {
        +UUID id
        +string type
        +string title
        +string message
        +bool is_read
        +DateTime created_at
    }

    class TransactionHistory {
        +UUID id
        +string transaction_type
        +Decimal amount
        +Decimal balance_after
        +string description
        +DateTime created_at
    }

    class ReputationRep {
        +UUID id
        +bool is_punctual
        +bool is_helpful
        +bool is_kind
        +string comment
    }

    class Tag {
        +string id
        +string name
    }

    class Badge {
        +string id
        +string name
        +string description
    }

    class UserBadge {
        +UUID id
        +DateTime earned_at
    }

    User "1" --> "*" Service : owns
    User "1" --> "*" Handshake : requested_handshakes
    Service "1" --> "*" Handshake : handshakes
    Handshake "*" --> "*" ChatMessage : messages
    User "1" --> "*" Notification : receives
    User "1" --> "*" TransactionHistory : transactions
    Handshake "1" --> "*" TransactionHistory : transactions
    Handshake "1" --> "*" ReputationRep : reps
    User "*" --> "*" Tag : skills
    Service "*" --> "*" Tag : tags
    User "*" --> "*" Badge : UserBadge
    Badge "1" --> "*" UserBadge : badges
