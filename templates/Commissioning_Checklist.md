# Commissioning / I/O Checkout Checklist: [Project Name]

**Run this:** before first go-live, and after any change to `ICD.md`.

## Pre-Checks

- [ ] `ICD.md` version matches what's actually deployed on the controller side
- [ ] `Calibration_Registry.md` entries are all "verified" (none stale or "guessed")
- [ ] Simulated hardware stand-in tests pass

## Physical I/O Verification

| Signal / Bit | Expected Physical Result | Verified? | Notes |
|--------------|---------------------------|-----------|-------|
|              |                           |           |       |

<!-- One row per output/input that drives or reads real hardware — verify it does what the ICD says it does, not just that the code compiles. -->

## Connection / Protocol Settings

- [ ] [Protocol-specific prerequisite, e.g., remote access permission enabled and re-downloaded]
- [ ] [Network reachability confirmed from deployment host]
- [ ] [Credentials/config confirmed on deployment host, not just dev machine]

## Handshake Verification

- [ ] Full cycle (trigger → process → result → release) exercised end-to-end at least once with real hardware
- [ ] Timeout/failure path exercised deliberately (e.g., disconnect mid-cycle) and safe state confirmed per `Safe_States.md`

## Sign-Off

| Item | Result | Run By | Date |
|------|--------|--------|------|
| Commissioning complete | Pass / Fail | | |
