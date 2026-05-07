---
title: Use Case Diagram - The Hive TimeBank Platform
---
```mermaid
flowchart LR
    subgraph Actors
        U((User))
        A((Admin))
    end

    subgraph Authentication
        UC1[Register]
        UC2[Login / Logout]
        UC3[Verify Email]
        UC4[Reset Password]
    end

    subgraph Services
        UC5[Post Offer]
        UC6[Post Need]
        UC7[Post Event]
        UC8[Search / Browse Services]
        UC9[View Service Detail]
    end

    subgraph Handshake
        UC10[Express Interest]
        UC11[Initiate Session Details]
        UC12[Approve / Decline Session]
        UC13[Cancel Handshake]
        UC14[Confirm Completion]
    end

    subgraph TimeBank
        UC15[View Balance]
        UC16[View Transaction History]
    end

    subgraph Reputation
        UC17[Leave Evaluation]
        UC18[View Reputation]
    end

    subgraph Community
        UC19[Comment on Service]
        UC20[Join Public Chat]
        UC21[Send Private Message]
    end

    subgraph Forum
        UC22[Create Topic]
        UC23[Reply to Post]
        UC24[Report Content]
    end

    subgraph Admin
        UC25[Moderate Reports]
        UC26[Manage Users]
        UC27[Audit Log]
    end

    U --> UC1 & UC2 & UC3 & UC4
    U --> UC5 & UC6 & UC7 & UC8 & UC9
    U --> UC10 & UC11 & UC12 & UC13 & UC14
    U --> UC15 & UC16 & UC17 & UC18
    U --> UC19 & UC20 & UC21 & UC22 & UC23 & UC24
    A --> UC25 & UC26 & UC27
    A --> UC2
