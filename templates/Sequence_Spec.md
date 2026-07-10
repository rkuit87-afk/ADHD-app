# Sequence / State-Machine Spec: [Project Name]

## States

| State | Description | Entry Condition | Exit Condition |
|-------|-------------|------------------|-----------------|
| Idle | | | |
| Triggered | | | |
| Processing | | | |
| Result Written | | | |
| Wait-Release | | | |

<!-- Adjust states to match the actual handshake/cycle for this project. -->

## State Diagram

```
Idle
  ↓ [trigger condition]
Triggered
  ↓ [ack sent]
Processing
  ↓ [result computed]
Result Written
  ↓ [consumer acknowledges]
Wait-Release
  ↓ [trigger cleared]
Idle (re-armed)
```

## Timing Budget

| Transition | Max Allowed Time | On Timeout |
|------------|-------------------|------------|
| Trigger → Ack | | |
| Ack → Result Written | | |
| Result Written → Release | | |

## Notes

- Timing budgets should be set tighter than any external watchdog (e.g., PLC-side timeout) so software fails loudly before the controller times out silently.
- If this spec conflicts with `ICD.md` watchdog values, reconcile before deployment — they describe the same handshake from two sides.
