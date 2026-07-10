# Safe-State & Failure-Mode Table: [Project Name]

_For every plausible failure, the safe state must be explicit — not implicit in a try/except._

| Failure Mode | Detection Method | Safe State / Action | Recovery Path | Watched By |
|--------------|------------------|----------------------|----------------|------------|
| Comms/network drop | | | | |
| Sensor/camera dead or no frame | | | | |
| Processing/measurement timeout | | | | |
| Result not acknowledged within budget | | | | |
| Power loss mid-cycle | | | | |
| Unexpected/out-of-range value | | | | |
| Software crash / process restart | | | | |

<!-- Add rows for any other failure specific to this system. -->

## Notes

- "Watched By" should name the specific mechanism: a software watchdog, a PLC-side timer, or "human/manual" if there's no automated detection yet — an empty answer here is itself a finding.
- Cross-reference `Sequence_Spec.md` for the timing budgets these failure modes are measured against.
