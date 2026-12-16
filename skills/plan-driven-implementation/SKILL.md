---
name: plan-driven-implementation
description: Use when executing an implementation plan in a plan-driven workflow. Keep each attempt within one selected plan.
---

# Plan-Driven Implementation

Begin implementation only when one plan has been explicitly selected and is ready for execution. Use its boundary when deciding which changes to make and when to stop for replanning.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| 実装 | 選択した実装計画を実行する |

## Read the implementation contract

Before changing implementation code, read the selected `plan.md`, its plan-local `index.md` (or equivalent authoritative state record), relevant shared indexes for dependencies and concurrency constraints, the sections of the requirements and design canon governing the affected behavior (following references to applicable constraints), and relevant repository-level implementation rules.
Treat the current plan and current canon as authoritative for this attempt.
Keep the selected plan as the sole implementation boundary for the attempt.

Before the first edit, match the intended change to the plan’s purpose, scope, exclusions and completion criteria. Identify which guarantees must hold and which changes the plan authorizes. Trace only affected consumers and contracts, including existing data when its interpretation may change. If the contract is unsettled, resolve it through the owning requirements or design workflow. Follow “Stop at an invalidated boundary” if the plan can no longer be fulfilled.

Briefly state the basis for proceeding, linking the selected plan and relevant design rule to the expected effect. A sentence in an existing progress update suffices. Reuse current findings and revisit only decisions affected by new information. This adds no approval step or separate report.

When changing durable plan state on completion or stopping, update its existing authoritative plan-local state entry.
Do not rewrite shared plan lists or ancestor indexes solely to reflect that state change; update them when their own navigation or relationship facts change.
Refer to the plan-local entry for current progress and keep attempt-specific outcomes in `result.md` or `problem.md` as historical evidence.

## Preserve the plan boundary

Choose the simplest implementation satisfying the plan's settled guarantees by comparing the full affected processing—including failure handling, branches, and state—with direct alternatives and existing paths that fulfill the same responsibility, including the decisions and coordination around shared lower-level APIs.
Before introducing path-specific handling for differing requirements, design, or execution constraints, determine whether those differences can be accommodated by the existing responsibility through reuse or restructuring within the selected plan boundary; keep shared behavior in one coherent implementation and separate only what cannot be accommodated there.
A stale implementation assumption may be adapted when it is not a settled plan constraint and the plan's purpose, scope, out-of-scope work, settled constraints, and completion criteria remain valid.
This may include restructuring implementation established by a dependency or ancestor plan when the selected plan's contract and current canon remain valid.
Recorded concurrency conflicts govern which plans may execute simultaneously.
After execution readiness is established, implementation choices follow the selected plan boundary.
Treat the selected plan as fixed for the attempt.
Resolve implementation-time discoveries within the existing boundary and record the resulting implementation in `result.md`.

Within the plan boundary, make implementation and design decisions autonomously.
When a project defines which kinds of canon may be changed, follow that policy.
If no project policy exists, use a conservative default: design canon may be updated within the plan boundary, while requirements, rules, and external-specification canon stay with their owning workflow.

When completing the work requires changing the plan's purpose, scope, out-of-scope work, settled constraints, or completion criteria, move the plan to `replan-required`.

## Choose and bound real-trial validation

When selecting or executing verification that may launch real complete games, simulations, episodes, or similarly costly end-to-end trials, apply [`test-execution-budget`](https://github.com/supersovaa/requirement-driven-testing/blob/main/skills/execution/SKILL.md) before selecting commands to establish whether complete trials are necessary, choose sufficient zero-trial evidence where possible, and bound all trial attempts including indirect runs and retries.
The selected plan defines required verification; the execution budget governs autonomous resource expenditure.

## Record what actually happened

Create or update `result.md` when an execution result exists.
Record the resulting implementation directly rather than expressing it only as deviations from `plan.md`.
Its structure is repository-defined, but it should capture the implementation facts that matter, including as applicable:

- what was actually implemented;
- whether the attempt completed the planned work, or what remains;
- non-trivial implementation decisions, with a short reason;
- provisional decisions that may require later user approval;
- implementation-time discoveries that materially shaped the final implementation;
- the actual form of permitted temporary implementation;
- validation performed and its outcome;
- follow-up work.

Reference canonical requirements or design instead of restating them in `result.md`.
Permanent decisions that matter beyond this work unit belong in the appropriate canon; record in the result what canon was updated.

A provisional decision is a decision made so implementation can proceed even though it may be important enough for later user approval.
Keep provisional decisions distinguishable from ordinary implementation decisions in `result.md`.
Keep approval status with its owning workflow rather than modeling it in `result.md`.

## Audit completion

Immediately before completing the selected plan, reread its `plan.md` and audit these items individually:

- implementation scope;
- implementation constraints that impose requirements on the implementation result;
- completion criteria.

For every applicable item, confirm concrete implementation evidence and validation evidence.

For behavioral or integration responsibilities, confirm the required path actually works.
Types, APIs, helpers, and passing test suites may support that evidence; behavioral and integration responsibilities require evidence of the resulting behavior.

Use subsequent plans only to confirm responsibility boundaries.
Keep responsibilities assigned to the current plan in the current plan, and behavior assigned to later plans with those later plans.

When every audited item has sufficient evidence, set the plan to `completed`.
When an audited item remains unmet, continue within the current boundary, leave the attempt incomplete, or use `replan-required` when the boundary must change.

## Finalize a completed plan

After the completion audit passes:

- validate the plan;
- finalize its `result.md`;
- update relevant canon and indexes so the repository is semantically consistent;
- set its durable state to `completed` from the implementation contract and completion evidence;
- leave a coherent completed state containing the result, completed state, and required documentation synchronization.

Parent plans complete against their own integration-level completion criteria.

## Stop at an invalidated boundary

When the plan boundary becomes invalid, stop implementation against that plan.
Record the causal context in `problem.md`, set the plan to `replan-required`, and finish the attempt as a coherent stopped state.
When the boundary failed because completion requires a newly discovered prerequisite result outside the current plan, record that prerequisite result and why it is required so planning can replan the remaining work from that constraint.

Create or update `result.md` when the attempt produced an execution result.
A replanning requirement by itself does not create an execution result.
Keep `problem.md` focused on the assumptions that failed and the boundary impact needed by later replanning.

## Keep documentation navigable

When this skill adds, deletes, moves, or renames planning or result documents, update the relevant `index.md` in the same change.
Keep newly created `result.md` and `problem.md` reachable from the repository's documentation structure when that structure uses indexes.

This skill owns implementation semantics for the selected plan.
Planning and review belong to their respective skills.
