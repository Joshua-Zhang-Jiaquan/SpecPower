---
name: speckit-prior-work-synthesis
description: Use when requirements depend on existing repositories, papers, or related work and each source must be translated into baseline specs before merging
---

# Speckit Prior Work Synthesis

## Overview

Translate each external source into its own baseline spec, grade evidence, then merge with your product requirements. Never merge sources directly into implementation tasks.

**Core principle:** One source, one baseline spec, then controlled merge.

## Iron Rule

```
NO DIRECT SOURCE-TO-IMPLEMENTATION COPY FOR PRODUCT TASKS
```

If someone asks to "copy best ideas/code directly," do not proceed to implementation tasks until GS1-GS3 are satisfied.

## When to Use

Use when:
- Building on top of an existing repository
- Adapting an academic paper to product requirements
- Doing related-work review before planning
- Reconciling conflicting claims across multiple sources

Do not use when:
- Requirements are greenfield and self-contained

## Artifacts (Mandatory)

Under `specs/NNN-feature-name/sources/`:
- `source-catalog.md`
- `related-work-matrix.md`
- `merge-matrix.md`
- `evidence-log.md`
- `repo-<slug>-baseline-prd.md`
- `repo-<slug>-baseline-tsd.md`
- `paper-<slug>-spec.md`

## Required Immediate Decision Pattern

When asked to skip process due deadline pressure:
1. State: "GS1-GS3 are mandatory before planning/implementation"
2. Create/update source artifacts first
3. Refuse direct merge into `spec.md`, `tasks.md`, or code

## GS1 to GS3 Checklist

### GS1 Source Coverage
1. Register every source with immutable reference and license
2. Create one baseline spec per source
3. Mark intended reuse scope (`adopt`, `adapt`, `reference-only`)

### GS2 Evidence Gate
1. Assign `CLM-<SRC-ID>-NNN` claim IDs
2. Log confidence (`Verified`, `Needs Confirmation`, `Assumed`)
3. Log evidence grade (`A`, `B`, `C`) with evidence pointer
4. Do not use grade `C` for high-impact requirements unless explicitly accepted

### GS3 Merge Traceability
1. Map each `FR-*` to provenance tag and cited `CLM-*`
2. Record merge decision (`adopt`, `adapt`, `reject`, `defer`)
3. Record rationale and decision owner

## Forbidden Shortcuts

- Copying repository code into feature tasks before baseline spec translation
- Copying paper hyperparameters/method settings without evidence logging
- Skipping license review because "we only borrowed ideas"
- Using untagged claims (no `CLM-*`) in requirement decisions
- Declaring synthesis complete without `source-catalog.md`, `evidence-log.md`, and `merge-matrix.md`

## Rationalization Prevention

| Excuse | Required Response |
|--------|-------------------|
| "Deadline is too tight for GS1-GS3" | Keep GS gates, reduce scope instead |
| "We can add evidence later" | No, evidence log is part of GS2 |
| "It is just inspiration, no need for licensing" | Record license/reuse scope in source catalog |
| "Let's merge now and clean up docs later" | Block; complete merge matrix first |

## Related Work Refresh Rule

Refresh related-work entries:
1. Before technical planning (G4)
2. Before implementation lock (after G6, before G7)

## Red Flags

- Merging source ideas directly into `spec.md`
- Copying paper settings without evidence grade
- Ignoring license constraints from inherited repos
- Skipping source-level baseline specs

## Exit Criteria

- GS1 PASS: one-source-one-spec complete for all in-scope sources
- GS2 PASS: all adopted claims have confidence, grade, and evidence pointer
- GS3 PASS: all `FR-*` requirements mapped with provenance and rationale

## Integration

- **REQUIRED SUB-SKILL:** Use superpowers:speckit-spec-quality-and-clarification-gate after merge matrix is ready
- **REQUIRED SUB-SKILL:** Use superpowers:speckit-technical-plan-and-validation-gate after GS1-GS3 pass
