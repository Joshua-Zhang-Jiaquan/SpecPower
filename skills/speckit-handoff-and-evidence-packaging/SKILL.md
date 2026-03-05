---
name: speckit-handoff-and-evidence-packaging
description: Use when implementation is finishing and you must package verification evidence and handoff artifacts before completion claims
---

# Speckit Handoff and Evidence Packaging

## Overview

Close G8 with fresh, reproducible evidence and a continuation-ready handoff packet.

**Core principle:** No done claim without verification evidence another engineer can reproduce.

## Required Sub Skills

- **REQUIRED SUB-SKILL:** Use superpowers:verification-before-completion before any completion claim
- **REQUIRED SUB-SKILL:** Use superpowers:finishing-a-development-branch after artifacts are complete

## Required Outputs

- `specs/NNN-feature-name/verification.md`
- `specs/NNN-feature-name/handoff.md`

## verification.md Minimum Content

1. Commands run (exact)
2. Exit codes and result summary
3. Failing checks (if any) and disposition
4. Environment assumptions
5. Timestamp of verification run

## handoff.md Minimum Content

1. Current state and what is complete
2. Key decisions and rationale
3. Open risks/issues
4. Exact next 1 to 3 actions
5. Reproduction commands

## G8 Checklist

1. Run verification commands fresh
2. Record evidence in `verification.md`
3. Validate `handoff.md` can be followed by another engineer
4. Run setup sanity check (`specify check` if available)
5. Only then declare completion

## Red Flags

- "Tests passed earlier today"
- Handoff contains vague next steps
- Missing reproduction commands
- Completion claim before evidence write-up

## Integration

- Use this skill immediately before branch completion/PR preparation
