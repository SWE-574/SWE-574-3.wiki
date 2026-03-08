Service (Offer, Need, or Event) status transitions. Aligns with the [Service model](https://github.com/SWE-574/SWE-574-3/blob/main/backend/api/models.py) `STATUS_CHOICES`.

```mermaid
stateDiagram-v2
    [*] --> Active: Create offer / need / event

    Active --> Agreed: At least one handshake accepted
    Active --> Cancelled: Owner cancels or no participants

    Agreed --> Completed: All relevant handshakes completed or event completed
    Agreed --> Active: All accepted handshakes cancelled (Offer/Need)
    Agreed --> Cancelled: Owner cancels event with reason

    Completed --> [*]
    Cancelled --> [*]
```

## Notes

- **Offer/Need:** `Agreed` means the service has at least one accepted handshake; when the last one is completed or cancelled, the service may return to `Active` (e.g. recurrent or one-to-one slot free).
- **Event:** `Agreed` indicates the event has participants; organiser can mark the event `Completed` (which finalises attended/no_show for participants) or `Cancelled` (with reason and participant notification).
- **Recurrent** services often stay `Active` so new participants can join future occurrences.
