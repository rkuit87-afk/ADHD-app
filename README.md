# New Project Template

**This folder is a scaffold for starting a NEW automation/PLC project.** It contains no application code — copy it wholesale as the starting point for a new project directory, then fill in the templates as you learn about the new project.

It is not tied to PiVisionCapture or any other specific project; the framework and templates here are generic.

## How to use this for a new project

1. **Copy this whole folder** to a new project directory (rename it to the project name).
2. Read `EOS_FRAMEWORK.md` — it's the operating manual. Start at Phase 0 (assign a risk tier) before writing any code.
3. Fill in the templates from `templates/` into the new project's root as you go through Phases 1-8:
   - `Discovery_Report.md`, `Project_DNA.md`, `Architecture.md`, `Directory_Index.md`, `Module_Index.md`, `Application_Flow.md`, `Technical_Debt.md` — standard docs, every project.
   - `ICD.md`, `Safe_States.md`, `Sequence_Spec.md`, `Calibration_Registry.md`, `Commissioning_Checklist.md` — **Controls Layer**, required for Tier T1 (motion/actuation) projects, partially required for T2 (sensing/measurement). See `EOS_FRAMEWORK.md` Phase 0 for the tier table.
   - `CLAUDE.md` — copy to the new project's root (or `.claude/`) and fill in the protected-files list and risk tier.
4. Use `HANDOFF_SPEC.md` as the standing format any time you hand work between AI agents (e.g., a research agent to an implementation agent). `templates/HANDOFF.md` is the blank form that follows that spec.
5. Create a `lessons/` folder in the new project (see `lessons/README.md` here for the format) as you resolve non-obvious bugs or make notable decisions.

## What's in this folder

| File/Folder | Purpose |
|---|---|
| `EOS_FRAMEWORK.md` | The full framework — discovery, documentation phases, Controls Layer, AI operating rules |
| `HANDOFF_SPEC.md` | Standing spec for how AI-to-AI handoffs should be formatted |
| `templates/` | Blank, fillable versions of every document EOS_FRAMEWORK.md calls for |
| `lessons/` | Format + folder for a new project's lessons-learned log |
| `tests/` | Empty — populate with the new project's actual tests |
| `.gitignore` | Reasonable Python/automation-project defaults |

## Why Controls Layer exists

Generic software engineering docs (architecture, module index, etc.) capture what code does. They don't force anyone to answer what happens when a sensor dies mid-cycle, or whether a `wSawWord`-equivalent bit is documented anywhere before code assumes what it means. The Controls Layer exists because in this kind of work, a bug can move machinery — so the artifacts that would normally be "nice to have" (an interface contract, a failure-mode table, a calibration log) become mandatory for anything that touches actuation.
