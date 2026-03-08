# Activity Diagram — Evaluation Window Flow

Post-completion evaluation: 48-hour window opens when a handshake (Offer/Need) or an event is completed; participants submit positive/negative traits and optional comments; window closes and scores are updated.

```mermaid
flowchart TD
    Start([Handshake completed or Event completed]) --> OpenWindow[Open 48-hour evaluation window]
    OpenWindow --> Notify[Notify both parties]
    Notify --> Wait[Window open: up to 48 hours]

    Wait --> ProviderEval{Provider submits?}
    ProviderEval -->|Yes| StoreP[Store ReputationRep / NegativeRep]
    ProviderEval -->|No| SkipP[No provider evaluation]
    StoreP --> CheckReceiver
    SkipP --> CheckReceiver

    CheckReceiver{Receiver submits?}
    CheckReceiver -->|Yes| StoreR[Store ReputationRep / NegativeRep]
    CheckReceiver -->|No| SkipR[No receiver evaluation]
    StoreR --> WindowEnd
    SkipR --> WindowEnd

    WindowEnd[Window ends: 48h elapsed] --> Close[Set evaluation_window_closed_at]
    Close --> Recalc[Recalculate hot scores]
    Recalc --> NotifyOrganiser[Notify organiser if event]
    NotifyOrganiser --> End([End])
```

## Notes

- **Offer/Need:** Each completed handshake gets one evaluation window; both provider and receiver can submit (optional); negative traits are stored but not shown publicly.
- **Event:** When organiser marks the event completed, evaluation windows are opened for handshakes in `attended` status; only attendees can evaluate the organiser.
- **Window close:** Handled by the management command `process_feedback_windows` (or equivalent); after close, submissions are rejected and hot scores are updated.
