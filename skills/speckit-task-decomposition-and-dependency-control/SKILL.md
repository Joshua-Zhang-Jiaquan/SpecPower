---
name: speckit-task-decomposition-and-dependency-control
description: Use when converting a Spec Kit technical plan into tasks grouped by user stories with explicit dependencies and coverage checks
---

# Speckit Task Decomposition and Dependency Control

## Overview

Generate `tasks.md` that can be executed safely, reviewed reliably, and traced back to requirements.

**Core principle:** Every critical requirement must map to at least one task.

## Inputs

- `plan.md`
- `spec.md`
- design artifacts (`contracts/`, `data-model.md`, `research.md` when present)

## Outputs

- `tasks.md` grouped by user story
- dependency ordering
- parallel markers `[P]` for truly independent tasks

## G5 Checklist

1. Group tasks by `US-*` story
2. Map each critical `FR-*` to at least one task
3. Mark dependencies explicitly (`depends on Txxx`)
4. Use `[P]` only when tasks do not share mutable state/files
5. Include verification step per task group

## Parallel Safety Rules

Allow `[P]` only when all are true:
- No overlapping files
- No shared migration/state transitions
- No hidden ordering constraints

If uncertain, do not mark parallel.

## Exit Criteria

- G5 PASS: requirement coverage and dependency order confirmed

## Red Flags

- Task list organized by file type instead of user story
- Missing requirement coverage mapping
- Overusing `[P]` without independence proof
- Verification deferred to "end only"

## Integration

- Next skill: **superpowers:speckit-cross-artifact-consistency-and-review-checklist**
