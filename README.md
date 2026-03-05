# SMI SpecPowers

**A personal, specification-first workflow for AI-assisted software engineering.**

SMI SpecPowers is my edited version of superpowers: a full delivery system that combines the composable skill model from [obra/superpowers](https://github.com/obra/superpowers) with specification discipline inspired by [Spec Kit](https://github.com/github/spec-kit.git).

This is not a "diff" project or a loose set of prompts. It is a complete workflow from idea to handoff, with explicit gates, traceability, and verification evidence.

## What This Project Is

SMI SpecPowers is designed for real delivery work where "looks good" is not enough.

- It starts from requirements and ambiguity reduction, not immediate coding.
- It enforces planning and dependency-aware task decomposition before implementation.
- It executes with TDD and systematic debugging discipline.
- It closes work with reproducible verification and handoff artifacts.

In short: **specify -> plan -> decompose -> execute -> verify -> handoff**.

## Who It Is For

- Solo engineers who want reliable AI workflows without losing control.
- Teams that need traceability from user story to test evidence.
- Projects where work must survive handoffs across sessions or people.
- Builders who want speed without skipping rigor.

## End-to-End Workflow

### Default Feature Flow

1. **Establish artifact and ID foundations**
2. **Draft and clarify the specification**
3. **Produce a technical plan with explicit validation strategy**
4. **Convert plan into dependency-aware tasks**
5. **Run cross-artifact consistency checks**
6. **Implement by story slices with test discipline**
7. **Package verification evidence and handoff context**

### Prior-Work Flow (when reusing repos/papers)

Before normal planning, run source synthesis gates:

1. **Source coverage** (one source -> one baseline spec)
2. **Evidence grading** (claim IDs, confidence, evidence quality)
3. **Merge traceability** (every requirement has provenance + rationale)

Then continue with the default feature flow.

## Gate Model

This repo applies a gate system across the full lifecycle.

### Core Gates

| Gate | Goal | Primary Skill |
|------|------|---------------|
| **G2** | Spec quality is planning-ready | `speckit-spec-quality-and-clarification-gate` |
| **G3** | Blocking ambiguity resolved | `speckit-spec-quality-and-clarification-gate` |
| **G4** | Technical plan is executable and verifiable | `speckit-technical-plan-and-validation-gate` |
| **G5** | Tasks are complete, atomic, and dependency-aware | `speckit-task-decomposition-and-dependency-control` |
| **G6** | Spec/plan/tasks consistency is enforced | `speckit-cross-artifact-consistency-and-review-checklist` |
| **G7** | Implementation stays aligned with approved scope | `speckit-implementation-execution-discipline` |
| **G8** | Verification evidence and handoff are complete | `speckit-handoff-and-evidence-packaging` |

### Prior-Work Gates

| Gate | Goal | Primary Skill |
|------|------|---------------|
| **GS1** | Full source coverage with baseline specs | `speckit-prior-work-synthesis` |
| **GS2** | Claims are evidence-graded and confidence-tagged | `speckit-prior-work-synthesis` |
| **GS3** | Merged requirements have provenance and rationale | `speckit-prior-work-synthesis` |

## Skill Inventory

### SpecKit Integration Skills (new in this fork)

1. `speckit-artifacts-and-traceability`
2. `speckit-spec-quality-and-clarification-gate`
3. `speckit-technical-plan-and-validation-gate`
4. `speckit-task-decomposition-and-dependency-control`
5. `speckit-cross-artifact-consistency-and-review-checklist`
6. `speckit-implementation-execution-discipline`
7. `speckit-handoff-and-evidence-packaging`
8. `speckit-prior-work-synthesis`

### Core Superpowers Skills (retained and integrated)

- `using-superpowers`
- `brainstorming`
- `using-git-worktrees`
- `writing-plans`
- `subagent-driven-development`
- `executing-plans`
- `dispatching-parallel-agents`
- `test-driven-development`
- `systematic-debugging`
- `requesting-code-review`
- `receiving-code-review`
- `verification-before-completion`
- `finishing-a-development-branch`
- `writing-skills`

## Complete Workflow by Phase

### Phase 0: Session Discipline

- Start with `using-superpowers` to enforce skill-first behavior.
- Use `brainstorming` for design-level clarity before implementation.

### Phase 1: Specification Foundation

- Run `speckit-artifacts-and-traceability` to establish files, IDs, and chains.
- Run `speckit-spec-quality-and-clarification-gate` to close G2/G3.

### Phase 2: Technical Planning

- Run `speckit-technical-plan-and-validation-gate` for G4.
- Use `writing-plans` to generate bite-sized, executable tasks.
- Run `speckit-task-decomposition-and-dependency-control` for G5.

### Phase 3: Consistency and Implementation

- Run `speckit-cross-artifact-consistency-and-review-checklist` for G6.
- Execute with `speckit-implementation-execution-discipline` for G7.
- During implementation, enforce `test-driven-development` and `systematic-debugging`.
- Use `subagent-driven-development` or `executing-plans` based on session strategy.

### Phase 4: Verification and Handoff

- Run `verification-before-completion` to block premature completion claims.
- Run `speckit-handoff-and-evidence-packaging` to close G8.
- Use `finishing-a-development-branch` for merge/PR/cleanup decisions.

## Repository Scope

This repository is intentionally focused on the personal skill workflow itself.

- Core assets live under `skills/`.
- Root `README.md` describes the workflow and operating model.
- Platform packaging and upstream distribution artifacts are excluded from this personal edition.

## Required Artifact Layout

```text
specs/NNN-feature-name/
  spec.md
  plan.md
  tasks.md
  checklists/review.md
  verification.md
  handoff.md
```

Prior-Work mode adds:

```text
specs/NNN-feature-name/sources/
  source-catalog.md
  related-work-matrix.md
  merge-matrix.md
  evidence-log.md
  repo-<slug>-baseline-prd.md
  repo-<slug>-baseline-tsd.md
  paper-<slug>-spec.md
```

## Traceability Contract

Stable IDs used throughout artifacts:

- `US-*` user stories
- `FR-*` functional requirements
- `SC-*` success criteria
- `T*` tasks
- `CHK-*` checks/tests
- `SRC-*` source references
- `CLM-*` source claims

Traceability chains:

- Default: `US -> FR -> Plan -> Task -> Test/Evidence`
- Prior-Work: `SRC -> CLM -> FR -> Plan -> Task -> Test/Evidence`

## Quick Start

1. Open a feature branch or dedicated worktree.
2. Create `specs/NNN-feature-name/` artifacts.
3. Run the workflow in order:

   - `speckit-artifacts-and-traceability`
   - `speckit-spec-quality-and-clarification-gate`
   - `speckit-technical-plan-and-validation-gate`
   - `speckit-task-decomposition-and-dependency-control`
   - `speckit-cross-artifact-consistency-and-review-checklist`
   - `speckit-implementation-execution-discipline`
   - `speckit-handoff-and-evidence-packaging`

4. If the feature depends on external repos/papers, run `speckit-prior-work-synthesis` before G2/G3 planning.

## Design Intent of This Fork

This fork exists to prevent common AI development failures:

- Coding before ambiguity is resolved
- Plans with vague or missing validation
- Task lists disconnected from requirements
- Scope drift during implementation
- "Done" claims without reproducible evidence

The workflow optimizes for **predictability, explainability, and repeatable handoff**, while keeping the speed benefits of agent-driven execution.

## Acknowledgments and Attribution

This project is built on ideas from:

- [Spec Kit](https://github.com/github/spec-kit.git)
- [obra/superpowers](https://github.com/obra/superpowers)

Both are foundational influences for methodology and structure.

**Important attribution note:** the authors/maintainers of Spec Kit and obra/superpowers are **not contributors** to this repository. This is an independent, personal integration and adaptation.

## License

This project follows the licensing terms in this repository and preserves upstream attribution where required.
