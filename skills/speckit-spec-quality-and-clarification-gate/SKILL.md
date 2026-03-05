---
name: speckit-spec-quality-and-clarification-gate
description: Use when drafting or refining Spec Kit specifications and ambiguities must be resolved before technical planning
---

# Speckit Spec Quality and Clarification Gate

## Overview

Enforce G2 and G3 before planning. This skill turns a draft spec into a planning-ready contract.

**Core principle:** No planning with unresolved ambiguity.

## Required Background

- **REQUIRED SUB-SKILL:** Use superpowers:brainstorming before drafting major spec sections

## G2 Checklist (Spec Quality)

1. `spec.md` contains independently testable user stories
2. Functional requirements are explicit and measurable
3. Edge cases and failure cases are documented
4. Ambiguities are explicitly marked (not silently assumed)
5. Run setup sanity checks (`specify check` if available)

## G3 Checklist (Clarification)

1. Resolve blocking ambiguities via focused questions/answers
2. Update `spec.md` with final clarified wording
3. Update review checklist with accepted assumptions
4. In Prior-Work mode, close or defer source conflicts with rationale

## Exit Criteria

- G2 PASS: spec quality is planning-ready
- G3 PASS: no unresolved blockers for planning

## Red Flags

- "We can clarify during coding"
- Hidden assumptions not captured in spec
- Requirements that cannot be tested
- Prior-Work conflicts carried forward without decision

## Integration

- Next skill: **superpowers:speckit-technical-plan-and-validation-gate**
