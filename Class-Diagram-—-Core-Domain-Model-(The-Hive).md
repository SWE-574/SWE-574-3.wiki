---
Class Diagram - Core Domain Model (The Hive)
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
        +list~string~ featured_badges
        +JSON notification_preferences
        +bool is_verified
        +bool is_onboarded
        +DateTime is_event_banned_until
        +DateTime is_organizer_banned_until
        +int no_show_count
        +int failed_login_attempts
        +DateTime locked_until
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

    class NegativeRep {
        +UUID id
        +bool is_late
        +bool is_unhelpful
        +bool is_rude
        +string comment
    }

    class Tag {
        +string id
        +string name
        +string parent_qid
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

    class ServiceMedia {
        +UUID id
        +string media_type
        +string file_url
        +int display_order
    }

    class Comment {
        +UUID id
        +string body
        +bool is_verified_review
        +bool is_deleted
        +DateTime created_at
    }

    class CommentMedia {
        +UUID id
        +string file_url
    }

    class EventQRToken {
        +UUID id
        +string token
        +string attendance_code
        +DateTime expires_at
    }

    class EventEvaluationSummary {
        +UUID id
        +int total_attended
        +int positive_feedback_count
        +int negative_feedback_count
    }

    class ChatRoom {
        +UUID id
        +string type
    }

    class PublicChatMessage {
        +UUID id
        +string body
        +DateTime created_at
    }

    class GroupChatSession {
        +UUID id
        +DateTime session_time
    }

    class ServiceGroupChatMessage {
        +UUID id
        +string body
        +DateTime created_at
    }

    class EmailVerificationToken {
        +UUID id
        +string token
        +DateTime expires_at
        +bool is_used
    }

    class PasswordResetToken {
        +UUID id
        +string token
        +DateTime expires_at
        +bool is_used
    }

    class Report {
        +UUID id
        +string status
        +string report_type
        +string reason
        +DateTime created_at
    }

    class AdminAuditLog {
        +UUID id
        +string action_type
        +string target_entity
        +string reason
        +DateTime created_at
    }

    class PlatformSetting {
        +int id
        +bool ranking_debug_enabled
    }

    class SavedService {
        +UUID id
        +DateTime created_at
    }

    class Endorsement {
        +UUID id
        +DateTime created_at
    }

    class DevicePushToken {
        +UUID id
        +string token
        +bool is_active
    }

    class ScoreAuditLog {
        +UUID id
        +int positive_rep_count
        +int negative_rep_count
        +float quality
        +float activity
        +float final_score
        +string formula_version
        +string formula_kind
        +DateTime created_at
    }

    class UserFollow {
        +UUID id
        +DateTime created_at
    }

    class UserFollowEvent {
        +UUID id
        +string action
        +DateTime created_at
    }

    User "1" --> "*" Service : owns
    User "1" --> "*" Handshake : requested_handshakes
    Service "1" --> "*" Handshake : handshakes
    Handshake "*" --> "*" ChatMessage : messages
    User "1" --> "*" Notification : receives
    User "1" --> "*" TransactionHistory : transactions
    Handshake "1" --> "*" TransactionHistory : transactions
    Handshake "1" --> "*" ReputationRep : reps
    Handshake "1" --> "*" NegativeRep : reps
    User "*" --> "*" Tag : skills
    Service "*" --> "*" Tag : tags
    User "*" --> "*" Badge : UserBadge
    Badge "1" --> "*" UserBadge : badges
    Service "1" --> "*" ServiceMedia : media
    Service "1" --> "*" Comment : comments
    Comment "1" --> "*" CommentMedia : attachments
    Comment "1" --> "0..1" Handshake : verified_review_for
    Service "1" --> "0..1" EventQRToken : event_qr
    Service "1" --> "0..1" EventEvaluationSummary : event_summary
    Service "1" --> "0..1" ChatRoom : public_room
    ChatRoom "1" --> "*" PublicChatMessage : messages
    Service "1" --> "*" GroupChatSession : group_sessions
    GroupChatSession "1" --> "*" ServiceGroupChatMessage : messages
    User "1" --> "*" EmailVerificationToken : tokens
    User "1" --> "*" PasswordResetToken : tokens
    User "1" --> "*" Report : reports_filed
    User "1" --> "*" AdminAuditLog : admin_actions
    User "1" --> "*" SavedService : saves
    Service "1" --> "*" SavedService : saved_by
    User "1" --> "*" Endorsement : endorsements_given
    User "1" --> "*" DevicePushToken : push_tokens
    Service "1" --> "*" ScoreAuditLog : score_history
    User "1" --> "*" UserFollow : following
    User "1" --> "*" UserFollow : followers
    User "1" --> "*" UserFollowEvent : follow_events
