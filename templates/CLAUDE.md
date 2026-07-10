# [Project Name] — Claude Project Instructions

## Critical Rules

**DO NOT modify production code files without explicit request:**
- [List deployed/production files here — e.g., main.py, config.yaml]

These files are deployed to [target hardware/environment] and any changes will break production.

## Safe to Modify
- Documentation files (*.md)
- Configuration files (only on explicit request)
- New test/debug scripts

## Risk Tier
[T1 Motion/Actuation · T2 Sensing/Measurement · T3 Supervisory/UI — see EOS_FRAMEWORK.md Phase 0]

If T1/T2: **never write to a live PLC/actuator without explicit go-ahead and confirmed safe machine state.** See EOS_FRAMEWORK.md Controls Layer rules.

## Before Making Changes
Always ask the user first. If unsure, ask.

## Glossary
[Define domain-specific terms/acronyms used in this project]

## Contact
If you have questions about the codebase, ask the user directly before taking action.
