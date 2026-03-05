---
name: speckit-artifacts-and-traceability
description: Use when starting a Spec Kit feature cycle or when workflow artifacts, IDs, or file paths are missing or inconsistent
---

# Speckit Artifacts and Traceability

## Overview

Establish the file layout and ID system before planning or implementation. This skill prevents silent drift between spec, plan, tasks, and verification evidence.

**Core principle:** If artifacts and IDs are inconsistent, every downstream gate is unreliable.

## When to Use

Use when:
- Starting a new `NNN-feature-name` cycle
- Importing a plan from another session
- Seeing mismatched IDs between spec, tasks, and tests
- You are unsure where a workflow artifact should live

Do not use when:
- You only need code-level debugging
- The workflow artifacts are already validated and current

## Required Structure

```text
specs/NNN-feature-name/
  spec.md
  plan.md
  tasks.md
  checklists/review.md
  verification.md
  handoff.md
```

If Prior-Work mode is active, require:

```text
specs/NNN-feature-name/sources/
  source-catalog.md
  related-work-matrix.md
  merge-matrix.md
  evidence-log.md
  (one baseline spec per in-scope source, for example `repo-<slug>-baseline-prd.md`, `repo-<slug>-baseline-tsd.md`, `paper-<slug>-spec.md`)
```

## Traceability Contract

Use stable IDs:
- `US-*` user stories
- `FR-*` functional requirements
- `SC-*` success criteria
- `T*` tasks
- `CHK-*` checks/tests
- `SRC-*` source references
- `CLM-*` source claims

Chains:
- Default: `US -> FR -> Plan -> Task -> Test/Evidence`
- Prior-Work: `SRC -> CLM -> FR -> Plan -> Task -> Test/Evidence`

## Gate Reference (Do Not Mix)

- G2 = spec quality
- G3 = clarification
- G4 = technical plan
- G5 = task decomposition
- G6 = cross-artifact consistency
- G7 = implementation execution
- G8 = verification/handoff evidence

This skill enforces artifact and ID foundations only. It does not replace gate-specific review skills.

## Checklist

1. Verify feature branch naming (`NNN-feature-name`)
2. Verify required artifact files/directories exist
3. Verify ID schema appears consistently in artifacts
4. Verify no orphan `FR-*` without tasks
5. Verify no task without story/requirement linkage
6. In Prior-Work mode, verify `CLM-*` appears in merge/evidence artifacts

## Common Mistakes

- Creating `plan.md` outside feature directory
- Mixing ad-hoc IDs with stable IDs
- Updating code/tests without updating traceability artifacts
- Using Prior-Work mode without `sources/` artifacts
- Confusing G3 (clarification) with G6 (consistency)

## Integration

- **REQUIRED SUB-SKILL:** Use superpowers:speckit-spec-quality-and-clarification-gate for G2/G3
- **REQUIRED SUB-SKILL:** Use superpowers:speckit-technical-plan-and-validation-gate for G4
- **REQUIRED SUB-SKILL:** Use superpowers:speckit-handoff-and-evidence-packaging for G8
