---
name: speckit-cross-artifact-consistency-and-review-checklist
description: Use when Spec Kit artifacts may contradict each other or before implementation lock to enforce consistency and review readiness
---

# Speckit Cross Artifact Consistency and Review Checklist

## Overview

Enforce G6 by checking consistency across spec, plan, tasks, and technical artifacts before implementation lock.

**Core principle:** Contradictions found before coding are cheap; contradictions found after coding are expensive.

## Required Sub Skills

- **REQUIRED SUB-SKILL:** Use superpowers:requesting-code-review for structured review requests
- **REQUIRED SUB-SKILL:** Use superpowers:receiving-code-review for rigorous feedback handling

## Inputs

- `spec.md`
- `plan.md`
- `tasks.md`
- `contracts/`, `data-model.md`, `research.md` when present

## Outputs

- `checklists/review.md`
- consistency findings list (blocking/non-blocking)

## G6 Checklist

1. No requirement-task contradiction
2. No interface mismatch between `contracts/` and tasks
3. No data-model assumption mismatch with implementation plan
4. No story scope drift from `spec.md` to `tasks.md`
5. Blocking findings resolved or explicitly deferred with owner
6. Run setup checks (`specify check` if available)

## Two Stage Review Order

1. Spec compliance review
2. Code/plan quality review

Never swap order.

## Exit Criteria

- G6 PASS: critical contradictions resolved, checklist complete

## Red Flags

- "Looks consistent enough"
- Implementation starts while blockers are open
- Review comments accepted without updating artifacts
- Deferrals without owner/date/rationale

## Integration

- Next skill: **superpowers:speckit-implementation-execution-discipline**
