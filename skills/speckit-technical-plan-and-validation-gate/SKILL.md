---
name: speckit-technical-plan-and-validation-gate
description: Use when converting a clarified Spec Kit specification into an executable technical plan with explicit validation strategy
---

# Speckit Technical Plan and Validation Gate

## Overview

Enforce G4 by converting accepted requirements into a concrete plan, constraints, and validation flow.

**Core principle:** If validation is vague, the plan is incomplete.

## Required Sub Skills

- **REQUIRED SUB-SKILL:** Use superpowers:writing-plans for bite-sized plan construction

## Inputs

- `spec.md` (G2/G3 passed)
- Architecture constraints and tech stack decisions
- Prior-Work artifacts if mode is active

## Outputs

- `plan.md`
- `research.md` (when relevant)
- `data-model.md` (when relevant)
- `contracts/` (when relevant)
- `quickstart.md` (when relevant)

## G4 Checklist

1. Constraints are concrete (not generic)
2. Validation strategy includes explicit commands and expected outcomes
3. Plan tasks are traceable to `US-*` / `FR-*`
4. Run consistency precheck (`/speckit.analyze` or equivalent)
5. Run setup checks (`specify check` if available)
6. In Prior-Work mode, refresh `related-work-matrix.md` and record deltas

## Exit Criteria

- G4 PASS: technical plan is executable and verifiable

## Red Flags

- "We will decide tests later"
- Tasks that are not linked to requirements
- Architecture decisions without tradeoff rationale
- Prior-Work deltas ignored after related-work refresh

## Integration

- Next skill: **superpowers:speckit-task-decomposition-and-dependency-control**
