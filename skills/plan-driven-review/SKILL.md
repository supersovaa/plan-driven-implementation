---
name: plan-driven-review
description: Review an implementation plan against settled requirements and design, an implementation attempt against its plan, or both.
---

# Plan-Driven Review

Select the review target from the request and the artifacts under review. A plan can be reviewed before any implementation or result record exists.
When both targets are in scope, report plan gaps and implementation findings separately. A change can satisfy its plan while the plan omits a required behavior.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| レビュー | 実装計画の妥当性をレビューする |
| レビュー | 実装計画に対する実装結果をレビューする |

## Review plan validity

Use [plan-driven-planning](https://github.com/supersovaa/plan-driven-implementation/blob/main/skills/plan-driven-planning/SKILL.md) as the source of plan requirements. Apply its criteria to the proposed plan and the authoritative records for related plans, dependencies, and concurrency constraints.
Establish five linked views:

- the relevant repository baseline;
- the target behavior and responsibilities established by settled requirements and design;
- the implementation delta from that baseline to the target;
- the plan or stage that owns each part of that delta;
- the validation obligation that demonstrates the owned delta at completion.

Before implementation starts, use the latest state of the relevant base branch.
For an ongoing or completed attempt, reconstruct the repository state immediately before that attempt began using revision history and planning records. Exclude changes introduced by the attempt from the plan's baseline, even when reviewing both targets together.
If the baseline is uncertain, identify which conclusions depend on missing evidence.
Treat limitations already present at that baseline as starting conditions.
Evaluate plan quality by tracing every required delta to a concrete owner, completion criterion, and validation obligation.
A planning finding exists when that trace exposes an ownership, dependency, staging, or validation gap.
For staged work, evaluate temporary behavior against the stage that owns it and trace deferred full behavior to its planned owner.
Evaluate validation against the planned completion contract, including planned fixtures or test data when the contract requires them.

Check that pending prerequisites and concrete concurrency conflicts are recorded correctly. Flag design decisions that lack support in settled requirements or design.
Distinguish the plan's validation obligations from execution readiness. Check that applicable test definitions are linked when available. At the execution readiness gate, verify that the required `test-evidence-planning` result is complete, recorded, and linked.
For each finding, identify the affected requirement or planning rule, the gap, its impact, and the correction or upstream decision needed. Leave plan edits to the planning workflow.

## Review implementation outcomes

Use the normal code-review workflow alongside the following checks. Compare the behavior and evidence produced by the attempt with the version of the plan that governed it.

### Review according to plan state

Read the current durable plan state from the selected plan's authoritative plan-local record before judging the implementation outcome.
For an already-completed plan retained under an earlier repository convention, read its existing authoritative historical state record instead.
Read shared indexes as needed for dependencies and concurrency constraints; when the plan has an authoritative plan-local state record, treat any shared status summaries as derived references rather than competing state records.

For a `completed` plan, verify that the implementation satisfies the plan's purpose, scope, out-of-scope boundaries, constraints, and completion criteria.
Treat missing behavior or evidence required by the current plan contract as acceptance-blocking.

For a `replan-required` plan, review the attempt as an intentional stopped state.
Confirm that implementation stopped at the invalidated boundary, `problem.md` records the causal context and boundary impact needed for replanning, and any `result.md` matches what the attempt actually established.
Judge the stopped state against those responsibilities rather than the invalidated completion criteria.

For a `planned` plan, review the current implementation against the active plan boundary and report what remains before it can be completed.

### Preserve the current plan boundary

Judge acceptance at the current plan boundary without treating literal adherence to an implementation recipe as the goal.
For staged work, keep behavior explicitly assigned to later work with that later stage, including cases where the current stage prepares data, hooks, or temporary behavior for it.
Use subsequent plans or explicit deferred-work records as needed to confirm the boundary and evaluate validation against the behavior owned by the current stage.

When the current plan adds another path to a responsibility already present in repository state, compare the new path with existing paths that establish the same responsibility.
Treat semantic differences within the current plan's required behavior, including relevant boundary conditions, as current-boundary review findings.
For each affected use, compare implementation behavior and validation evidence against its settled contract, including any distinct data representation or conversion; an incidental internal representation does not establish that contract.

Keep plan-relative robustness, observability, or future-stage improvements beyond the current contract as follow-up feedback.
Apply normal code-review acceptance criteria independently.

Check that recorded results correspond to what the implementation actually did and state the implementation outcome directly rather than only as deviations from `plan.md`.
Check that relevant canonical documentation remains semantically consistent with the implementation.

### Surface decisions that need human judgment

Review provisional decisions recorded by the implementer and independently notice important implementation or design decisions that may have been omitted from that list.

The project defines what counts as an important decision requiring user approval.
When such a decision exists, present it to the user clearly enough to approve, reject, or redirect it.

Provisional implementation may continue when the plan boundary remains valid.

### Report actionable review outcomes

Identify:

- violations of the plan boundary;
- state-specific completion or stopped-attempt problems;
- result records that do not match the implementation or describe it only as plan deviations;
- canonical documentation that should be synchronized;
- provisional or newly discovered important decisions requiring user judgment;
- concrete corrections needed before the implementation can be accepted.

## Review scope

Keep review-process mechanics outside this skill.
Editing the PR, committing fixes, pushing branches, and merging are separate workflow responsibilities.
