# ENGINEERING OS (EOS) — CLAUDE CODE EDITION
## Version 2.1 — Optimized for Claude AI Development + Automation/PLC Controls

**Goal:** Every project becomes self-documenting, maintainable for years, understandable by future engineers and future AI without chat history.

**This edition assumes most projects here involve PLCs, machine I/O, cameras/sensors, or other physical automation** — where a software bug doesn't just crash a program, it can move machinery. Phase 0 below tiers each project by physical risk so the ceremony matches the blast radius.

---

## PHASE 0: RISK TIER (do this first, before Phase 1)

Every automation project gets a tier. The tier determines which artifacts in Phase 3.5 (Controls Layer) are **mandatory** vs **skippable**.

| Tier | Definition | Example | Required Controls Layer artifacts |
|------|-----------|---------|-----------------------------------|
| **T1 — Motion/Actuation** | Code writes to PLC outputs, selects/fires actuators, controls motion | Saw selection, valve control, motor drives | **All 6** — ICD, Safe-States, Sequence Spec, Calibration Registry, Simulation, Commissioning Checklist |
| **T2 — Sensing/Measurement** | Code reads PLC/sensors, measures, but doesn't command actuation | Vision measurement, read-only PLC polling, data logging | ICD + Simulation + Calibration Registry (skip Safe-States/Sequence/Commissioning unless it gates a T1 system) |
| **T3 — Supervisory/UI** | Dashboards, APIs, log viewers, documentation tooling | Web dashboard, REST API wrapper, relay tools | Standard EOS only (Phases 1-8) — no Controls Layer needed |

**Record the tier at the top of `Project_DNA.md`.** If a project spans tiers (e.g., this one: T2 measurement feeding a T1 saw decision), tier by the **highest-risk output** — the vision math doesn't move steel, but the `wSawWord` it produces does, so the project is T1.

---

## PHASE 1: PROJECT DISCOVERY

**Objective:** Understand the project deeply before writing code.

### Discovery Checklist

- [ ] **Project Purpose:** What problem does this solve?
- [ ] **Customer & Business Goal:** Who uses it? What's the success metric?
- [ ] **Engineering Objective:** What are we actually building?
- [ ] **Hardware & I/O:** Cameras, sensors, PLCs, GPIO, USB, Ethernet, etc.
- [ ] **Software Stack:** Languages, frameworks, libraries, versions
- [ ] **Operating System:** Windows/Linux/RaspPi/Docker/Cloud?
- [ ] **External Systems:** APIs, databases, cloud services, PLCs, dashboards
- [ ] **Protocols:** RTSP, Modbus, HTTP, MQTT, etc.
- [ ] **Networking:** Local network, internet, VPN, credentials management
- [ ] **Build & Deployment:** How does code get to production?
- [ ] **Dependencies & Constraints:** Known limitations, safety requirements, performance targets

### Output: `Discovery_Report.md`

Store findings in a single file. Format:
```markdown
# Discovery Report: [Project Name]

## Executive Summary
[1 paragraph: what is this project?]

## Project Details
- **Purpose:** 
- **Customer:** 
- **Success Metric:** 

## Technical Stack
- Hardware: 
- Software: 
- Languages: 
- Key Dependencies: 

## External Systems
- APIs: 
- Databases: 
- Protocols: 
- PLCs: 

## Known Constraints
- Performance: 
- Safety: 
- Network: 

## Open Questions
- [ ] Question 1
- [ ] Question 2
```

---

## PHASE 2: PROJECT IDENTITY (Project DNA)

**Objective:** Create the project's constitutional document.

### Output: `CLAUDE.md` + `Project_DNA.md`

**CLAUDE.md** is the project's instruction file (stored in `.claude/projects/...` by Claude Code).

**Project_DNA.md** is the master reference document.

### CLAUDE.md Contents

```markdown
# [Project Name] — Claude Project Instructions

## Critical Rules

**DO NOT modify without explicit request:**
- [List of protected files — main.py, config.yaml, etc.]

## Safe to Modify
- [Documentation, test files, etc.]

## Before Making Changes
Always ask the user first if unsure.

## Glossary
[Define domain-specific terms: PLC, RTSP, GPIO, etc.]

## Contact
[User's email or communication channel]
```

### Project_DNA.md Contents

```markdown
# [Project Name] — Project DNA

## Identity
- **Name:** 
- **Version:** 
- **Owner:** 
- **Created:** 
- **Risk Tier:** [T1 Motion/Actuation · T2 Sensing/Measurement · T3 Supervisory/UI — see Phase 0]

## Mission & Purpose
[1-2 sentences]

## Customer Problem
[What problem does this solve?]

## Success Criteria
[How do we know it's working?]

## Out of Scope
[What are we deliberately NOT doing?]

## Current Phase
[Alpha/Beta/Production/Maintenance]

## Target Hardware
[Raspberry Pi / Windows / Docker / etc.]

## Target Software
[Ubuntu 22.04 / Python 3.10 / etc.]

## Programming Languages
[Python, JavaScript, Bash, etc.]

## Key Dependencies
[opencv-python, flask, snap7, etc.]

## Safety Requirements
[Any SIL ratings, fault tolerance, etc.]

## Performance Targets
[Latency, throughput, accuracy, etc.]

## Known Constraints
[Hardware limitations, network restrictions, etc.]

## Known Risks
[What could go wrong?]

## Future Roadmap
[Features planned for future versions]
```

---

## PHASE 3: ARCHITECTURE ANALYSIS

**Objective:** Map complete system flow.

### Output: `Architecture.md`

```markdown
# Architecture: [Project Name]

## System Diagram
[ASCII diagram or description of major components]

## Startup Sequence
1. [Step 1]
2. [Step 2]
...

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
- [PLC: purpose, protocol]
- [Camera: purpose, connection]

## Shutdown Procedure
[How does the app clean up?]

## Error Handling Strategy
[How do we handle failures?]
```

---

## PHASE 3.5: THE CONTROLS LAYER (Tier T1/T2 projects — mandatory)

**Objective:** Software engineering documentation (Phases 1-3) captures *what the code does*. The Controls Layer captures *what the machine does* — the part that's hard to undo. Skip this phase entirely for T3 (Supervisory/UI) projects.

The reasoning: in a pure software app, a bug means a wrong answer or a crash. In automation, a bug can mean a saw drops in the wrong place, an actuator fires when it shouldn't, or a machine stops mid-cycle in an unsafe position. These six artifacts exist to force the questions a controls engineer asks by habit, before a line of code is written.

### 3.5.1 — Interface Control Document (ICD)

**The single source of truth for every byte/register exchanged with a PLC, drive, or external controller.** Code and hardware config are two independently-maintained things; this document is the contract between them.

**Rule: if code and the ICD disagree, stop and flag it — never guess an offset, type, or bit meaning.**

**Output:** `ICD.md` — see `templates/ICD.md` for the blank format. Required fields per point: offset, name, data type, endianness, owned-by (which side writes it), meaning/units, and a version number at the top of the document. Any change to the ICD requires updating both the Pi/software side and the controller/PLC side — never one without the other.

### 3.5.2 — Safe-State & Failure-Mode Table (FMEA-lite)

**For every plausible failure, define the machine's safe state.** Comms drop, sensor/camera dead, timeout waiting for a result, power loss mid-cycle, unexpected value out of range — each gets an explicit answer, not an implicit one buried in a try/except.

**Output:** `Safe_States.md` — one row per failure mode: trigger condition, detection method, safe state/action, recovery path, and who/what watches for it (software watchdog vs. PLC-side watchdog vs. human).

### 3.5.3 — Sequence / State-Machine Spec + Timing Budget

**The handshake between software and controller is a state machine — document it as one.** States, transitions, and the timing budget for each transition (so a slow vision pipeline doesn't silently blow a PLC-side watchdog).

**Output:** `Sequence_Spec.md` — state diagram (idle → triggered → processing → result-written → wait-release → idle, or equivalent), plus a timing budget table: max allowed time for each transition and what happens on timeout.

### 3.5.4 — Physical Constants & Calibration Registry

**Every physical constant gets a unit, a source, and a last-verified date.** Pixel-to-mm ratios, origin offsets, axis flips, machine positions, sensor thresholds — anything that translates between "what the code sees" and "where things are in the real world." Getting one of these wrong silently is the most dangerous class of automation bug: the code runs fine, the numbers are just wrong.

**Output:** `Calibration_Registry.md` — table of constant name, value, unit, how it was derived (measured/calibrated/datasheet/guessed), date last verified, and who verified it. A "guessed" or stale-dated entry is a flag, not a footnote — surface it, don't bury it in a YAML comment.

### 3.5.5 — Simulation Requirement (mandatory, not optional)

**Every hardware dependency ships with a simulated stand-in.** PLC, camera, sensor — whatever it is, there must be a way to exercise the code's logic with zero risk to physical equipment. This is the rule that lets an AI (or a new engineer) validate a change without needing access to the live machine.

**Output:** No separate document — this is a code requirement. Note in `Module_Index.md` which module provides the simulated version of each hardware dependency, and confirm it's exercised by the test suite.

### 3.5.6 — Commissioning / I/O Checkout Checklist

**A one-time, per-deployment checklist run before the system goes live** (and after any ICD change). Verifies the wiring, addressing, and configuration actually match the documentation — not just that the code compiles.

**Output:** `Commissioning_Checklist.md` — physical I/O checks (does bit N actually fire the physical device it's supposed to?), connection settings (protocol-specific prerequisites), calibration validity, and sign-off fields (who ran it, when, result).

---

## PHASE 4: DIRECTORY STRUCTURE & INDEX

**Objective:** Every folder has a clear purpose and owner.

### Output: `Directory_Index.md`

```markdown
# Directory Structure

## /src (or similar)
**Purpose:** Core application code  
**Contents:** main entry points, business logic  
**Owner:** [team/person]  
**Priority:** Critical  
**Dependencies:** opencv-python, flask, etc.  
**Notes:** Production code — changes require review

## /tests
**Purpose:** Unit and integration tests  
**Contents:** test_*.py files  
**Owner:** [team/person]  
**Priority:** High  
**Notes:** Run before every commit

## /config
**Purpose:** Configuration files  
**Contents:** *.yaml, *.env templates  
**Owner:** [team/person]  
**Priority:** Critical  
**Notes:** Credentials stored in env vars, NOT git

## /docs
**Purpose:** Documentation  
**Contents:** *.md files, diagrams  
**Owner:** [team/person]  
**Priority:** Medium  
**Notes:** Keep synchronized with code

## /sandbox (or similar)
**Purpose:** Experimental code NOT in production  
**Contents:** prototype scripts, tools  
**Owner:** [team/person]  
**Priority:** Low  
**Notes:** Safe to delete or modify

[... repeat for each directory]
```

---

## PHASE 5: MODULE ANALYSIS

**Objective:** Every Python module (or equivalent) is documented.

### Output: `Module_Index.md`

For each module (e.g., `camera_stream.py`, `plc_control.py`):

```markdown
## Module: [module_name.py]

**Purpose:** [One sentence]

**Exports:**
- Function/Class 1: [description]
- Function/Class 2: [description]

**Dependencies:**
- Internal: [modules it imports]
- External: [packages it imports]

**Configuration:** [Any config options? Env vars?]

**Inputs:** [What data flows in?]

**Outputs:** [What data flows out?]

**Error Modes:** [How can it fail?]

**Performance Notes:** [Speed? Memory? Limits?]

**Testing:** [How is it tested?]

**Status:** [Stable / In Progress / Stale]

**Owner:** [Who maintains it?]

**Related Files:** [Link to related modules]

**Example Usage:**
\`\`\`python
[code snippet]
\`\`\`
```

---

## PHASE 6: APPLICATION FLOW

**Objective:** Complete end-to-end flow diagram.

### Output: `Application_Flow.md`

```markdown
# Application Flow: [Project Name]

## Primary Flow: [Flow Name]

\`\`\`
[User Action]
    ↓
[Input Validation]
    ↓
[Processing Step 1]
    ↓
[Processing Step 2]
    ↓
[Database/Storage]
    ↓
[Output/Response]
    ↓
[Logging/Audit]
\`\`\`

### Step-by-Step Details

**1. User Action**
- Trigger: [How does it start?]
- Parameters: [What inputs?]
- Location: [File/Function]

**2. Input Validation**
- Schema: [Expected format]
- Validation Rules: [What checks?]
- Error Handling: [What if invalid?]

[... continue for each step]

## Alternative Flows

**Error Path:**
[How are errors handled?]

**Fallback Path:**
[What happens if primary fails?]

**Async Path:**
[Any background processing?]
```

---

## PHASE 7: ENGINEERING DOCUMENTATION

**Objective:** Standard docs that support understanding and maintenance.

### Required Files

| File | Purpose | Audience |
|------|---------|----------|
| `README.md` | Project overview, quick start | Everyone |
| `Developer_Guide.md` | How to set up dev environment, run tests | Developers |
| `Deployment_Guide.md` | How to deploy to production | DevOps/Deployment |
| `Testing_Guide.md` | How to write/run tests, coverage targets | QA/Developers |
| `Troubleshooting.md` | Common issues and solutions | Support/Users |
| `Configuration.md` | All config options, env vars, defaults | Deployment/Ops |
| `Known_Issues.md` | Bugs, limitations, workarounds | Everyone |
| `Future_Improvements.md` | Planned features, tech debt | Product/Engineering |

---

## PHASE 8: CODE QUALITY REVIEW

**Objective:** Identify technical debt without rushing to fix it.

### Output: `Technical_Debt.md`

Use Claude Code's `/code-review` skill to analyze:

```markdown
# Technical Debt: [Project Name]

## Critical
- [ ] [Issue]: [File:line] — [Impact]

## High Priority
- [ ] [Issue]: [File:line] — [Impact]

## Medium Priority
- [ ] [Issue]: [File:line] — [Impact]

## Low Priority / Nice-to-Have
- [ ] [Issue]: [File:line] — [Impact]

## Duplicate Code
- [Location 1]: [File] vs [File]

## Dead Code
- [Function/Module]: [File:line] — [Why it's unused]

## Unsafe Patterns
- [Pattern]: [File:line] — [Why unsafe]

## Missing Tests
- [Module/Feature]: [Coverage %]

## Performance Issues
- [Bottleneck]: [File:line] — [Impact]

## Documentation Gaps
- [Module/Function]: [What's missing]
```

---

## PHASE 9: CLAUDE CODE INTEGRATION

**Objective:** Leverage Claude Code's built-in capabilities.

### Available Tools & Skills in Claude Code

| Tool | Use Case |
|------|----------|
| `/code-review` | Audit diff for bugs (run BEFORE committing) |
| `/verify` | Test code works end-to-end |
| `/loop` | Run recurring checks |
| `/schedule` | Schedule future work |
| `TodoWrite` | Track tasks across sessions |
| `Bash` / `PowerShell` | Run commands |
| `Grep` / `Glob` | Search codebase |
| `Edit` / `Write` | Modify files |
| `Agent` | Spawn specialized research agents |
| Git commands | Commit, push, create PRs |

### Handoff Protocol

When handing off to another AI agent:
- Use `HANDOFF_SPEC.md` format (see PiVisionCapture project)
- Include exact line numbers and file paths
- Provide one-line fixes, not suggestions
- Mark issues by priority (P0/P1/P2/P3)
- Include testing instructions
- Verify findings before handing off

### Memory System

Claude Code stores persistent memory at:
```
~/.claude/projects/[project-id]/memory/
```

Track in memory:
- **user.md:** Project owner's role, preferences
- **project.md:** Current status, blockers, deadlines
- **feedback.md:** Lessons learned, what works
- **reference.md:** Where to find external info (Linear, Grafana, etc.)

---

## PHASE 10: ENGINEERING STANDARDS

**Apply to all code:**

- **SOLID:** Single responsibility, Open/closed, Liskov, Interface segregation, Dependency inversion
- **DRY:** Don't repeat yourself — no duplicate business logic
- **KISS:** Keep it simple — solve the problem, not the hypothetical problem
- **YAGNI:** You aren't gonna need it — no premature abstractions
- **Composition > Inheritance:** Favor composition over class hierarchies
- **Explicit > Implicit:** Clear is better than clever
- **Reliability > Speed:** Correctness before optimization
- **Maintainability > Cleverness:** Future you will thank present you

### Code Review Checklist

Before pushing:

- [ ] Code follows project style guide
- [ ] All new functions have docstrings
- [ ] No hardcoded values (use config)
- [ ] Logging is present at key points
- [ ] Error handling is explicit
- [ ] No magic numbers
- [ ] Related code is grouped
- [ ] Tests pass
- [ ] `/code-review` shows no critical issues

---

## PHASE 11: LESSONS LEARNED & DECISIONS

**Objective:** Build institutional memory.

### Directory Structure

```
lessons/
├── 2026-07-08_camera_redundancy.md
├── 2026-07-07_rtsp_timeout_fix.md
└── 2026-07-05_storage_filenames.md
```

### Format for Each Lesson

```markdown
# [Title]

**Date:** 2026-07-08  
**Engineer/AI:** Claude  
**Status:** Resolved / Open

## What Happened?
[Symptom/problem]

## Why?
[Root cause analysis]

## Root Cause
[The actual issue]

## Fix Applied
[What was changed]

## Prevention
[How to prevent this in future]

## Related Files
- [file.py:line]
- [document.md]

## References
- [Link to related code]
- [Link to issue tracker]

## Time Invested
- Discovery: [X hours]
- Implementation: [X hours]
- Testing: [X hours]

## Reusable Knowledge
[Is this useful elsewhere? Should it go into EngineeringOS?]
```

---

## PHASE 12: PROJECT COMPLETION

**When development ends, generate:**

1. **Project Summary** — What was built, why, results
2. **Architecture Summary** — Simplified overview for future devs
3. **Deployment Checklist** — Steps to run in production
4. **Maintenance Guide** — How to keep it running
5. **Lessons Learned** — What worked, what didn't
6. **Future Roadmap** — What's next
7. **Reusable Components** — Extract and document
8. **Engineering Improvements** — How process improved

---

## AI OPERATING RULES FOR CLAUDE CODE

When working on this project:

### Before Coding

- [ ] Read all docs, especially `CLAUDE.md` and `Project_DNA.md`
- [ ] Check `Lessons/` directory for context
- [ ] Review recent git commits
- [ ] Ask if unsure about protected files
- [ ] If Tier T1/T2: check `Project_DNA.md` risk tier and read `ICD.md` before touching any hardware-interface code

### Automation & Controls Rules (Tier T1/T2 projects)

These apply whenever code talks to a PLC, drive, sensor, or actuator — in addition to the general rules above.

- **Never write to a live PLC or actuator** without explicit human go-ahead *and* confirmation the machine is in a known, safe state (stopped/manual). Reads are safe by default; writes move machinery.
- **Validate against the simulated stand-in first, always.** Real hardware is the last step before commissioning, never the first step of development.
- **The ICD is the source of truth for every offset, type, and bit.** If code and `ICD.md` disagree, stop and surface it — do not silently reconcile by guessing which one is right.
- **Never invent byte offsets, register addresses, data types, or endianness.** Read them from `ICD.md`; if it's not documented there, ask before writing code that assumes it.
- **Preserve the ownership split on shared memory.** Every shared DB/register byte belongs to exactly one writer (PLC or software, never both) — a new field needs an explicit owner before it's used, to avoid read-modify-write races.
- **Treat calibration constants as data, not code.** Never hardcode a pixel-to-mm ratio, origin offset, or position table inline without also updating `Calibration_Registry.md` with its source and verification date.
- **A timeout or missing heartbeat is a failure mode, not an edge case.** Check `Safe_States.md` for the defined behavior — don't invent a new fallback on the spot.

### During Coding

- [ ] Use `/code-review` before committing
- [ ] Run `/verify` for non-trivial changes
- [ ] Update docs if changing architecture
- [ ] Commit frequently with clear messages
- [ ] Reference files as `[file.py:42](file.py#L42)`

### Handoff Protocol

- [ ] Use `HANDOFF_SPEC.md` format
- [ ] Include exact line numbers
- [ ] Verify findings with actual code
- [ ] Mark priority (P0/P1/P2/P3)
- [ ] Provide testing instructions

### Documentation

- [ ] Never invent APIs, hardware, or PLC addresses
- [ ] Always inspect before changing
- [ ] Always explain assumptions
- [ ] Always preserve compatibility
- [ ] Always test edge cases

### Git Workflow

- [ ] Create descriptive commit messages
- [ ] Include "Fixes [issue]" when applicable
- [ ] Never force-push to main/master
- [ ] Create PRs for review before merge
- [ ] Run full test suite before merge

---

## FINAL PRINCIPLES

| Principle | Why |
|-----------|-----|
| **Self-Documenting** | Future you won't remember why you did this |
| **Traceable Decisions** | Every choice should have context |
| **Maintainable** | Code lives longer than you expect |
| **Testable** | You can't fix what you can't test |
| **Reliable > Clever** | Production cares about correctness |
| **Explicit > Implicit** | Debugging implicit behavior is hell |

---

## PROJECT MEMORY STRUCTURE

Claude Code will maintain this in `~/.claude/projects/[id]/memory/`:

```
memory/
├── MEMORY.md                 # Index of all memories (updated)
├── user_role.md             # User's role and preferences
├── project_status.md        # Current state, blockers, deadlines
├── feedback_[topic].md      # Lessons learned and patterns
├── reference_[system].md    # External systems (APIs, databases)
└── assumptions.md           # Current assumptions about the project
```

Every new session, Claude reads these to understand context WITHOUT chat history.

---

## CHECKLIST: EOS SETUP COMPLETE

**Phase 0 — do this first:**
- [ ] Risk tier assigned (T1/T2/T3) in `Project_DNA.md`

**Standard EOS (all tiers):**
- [ ] `Discovery_Report.md` created
- [ ] `CLAUDE.md` created (stored in `.claude/`)
- [ ] `Project_DNA.md` created
- [ ] `Architecture.md` created
- [ ] `Directory_Index.md` created
- [ ] `Module_Index.md` created
- [ ] `Application_Flow.md` created
- [ ] `README.md`, `Developer_Guide.md`, etc. created
- [ ] `Technical_Debt.md` created (via `/code-review`)
- [ ] Git repo initialized with `.gitignore` and first commit
- [ ] Memory system initialized in Claude Code
- [ ] Handoff protocol documented

**Controls Layer (Tier T1 mandatory, T2 partial — see Phase 0 table):**
- [ ] `ICD.md` created and versioned — matches actual PLC/controller config
- [ ] `Safe_States.md` created — every failure mode has a defined safe state
- [ ] `Sequence_Spec.md` created — state machine + timing budget documented
- [ ] `Calibration_Registry.md` created — every physical constant has unit + source + verified date
- [ ] Simulated hardware stand-in exists and is exercised by tests
- [ ] `Commissioning_Checklist.md` created and run before go-live

**When all applicable boxes are checked, the project is ready for sustainable development.**

---

## WHY THIS MATTERS

Without this framework:
- New developers spend 2 weeks just understanding the codebase
- Future AI loses context from previous sessions
- Decisions made have no recorded rationale
- Technical debt accumulates invisibly
- The project becomes harder to understand over time

With this framework:
- New developers onboard in 1 day
- AI agents understand the project immediately
- Every decision is traceable
- Technical debt is visible and prioritized
- The project becomes easier to understand over time

**The goal is NOT to finish the project. The goal is to leave it in a better state than you found it.**
