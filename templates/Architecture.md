# Architecture: [Project Name]

## System Diagram
[ASCII diagram or description of major components]

## Startup Sequence
1. [Step 1]
2. [Step 2]

## Configuration Loading
- Config file: [path]
- Environment variables: [list]
- Fallbacks: [defaults]

## Main Execution Loop
[Describe the primary processing loop]

## Threads & Background Tasks
- [Thread 1: purpose, lifetime]
- [Thread 2: purpose, lifetime]

## Data Flow
[Show how data moves through the system]

## External Integrations
- [API: purpose, protocol]
- [PLC: purpose, protocol — see ICD.md for byte-level detail]
- [Camera/Sensor: purpose, connection]

## Shutdown Procedure
[How does the app clean up?]

## Error Handling Strategy
[How do we handle failures? See Safe_States.md for T1/T2 projects]
