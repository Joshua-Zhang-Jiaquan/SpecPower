---
name: speckit-implementation-execution-discipline
description: Use when executing Spec Kit tasks so implementation stays aligned with story slices, traceability, and gate discipline
---

# Speckit Implementation Execution Discipline

## Overview

Execute planned tasks without drifting from approved scope. This skill defines Spec Kit specific execution constraints for G7.

**Core principle:** Build exactly what the approved stories require, with traceable evidence.

## Required Sub Skills

- **REQUIRED SUB-SKILL:** Use superpowers:test-driven-development before writing implementation code
- **REQUIRED SUB-SKILL:** Use superpowers:systematic-debugging when tests fail or behavior is unexpected
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development or superpowers:executing-plans for task execution workflow

## Execution Checklist (G7)

1. Start from approved `tasks.md` only
2. Execute one story slice at a time
3. Keep `US-*` / `FR-*` references visible in task context
4. Maintain test coverage for each slice
5. Update spec artifacts if behavior changes
6. Do not move to next slice with unresolved review findings

## Drift Prevention Rules

- No features not requested by `US-*`/`FR-*`
- No skipping failing tests to "move faster"
- No silent behavior changes without spec updates

## Exit Criteria

- G7 PASS: story-level implementation complete, testable, and traceable

## Red Flags

- "We can document this change later"
- "This extra flag is harmless"
- Passing local smoke check without requirement traceability
- Advancing while review findings are still open

## Integration

- Next skill: **superpowers:speckit-handoff-and-evidence-packaging**
