---
name: tt-implement
description: Implement a feature, fix, or refactor using tt-coding-guidelines, then run an independent tt-code-review subagent and iterate through worker fixes and reviewer verification. Use for /tt-implement requests or when the user asks for an implementation with a worker-reviewer feedback loop.
license: Apache-2.0
---

# Implement

Deliver the requested change through an implementation, review, and repair loop. The main agent is the **worker** and owns edits and verification. A separate subagent is the **reviewer** and owns independent review and confirmation of fixes. Keep the same reviewer across follow-up rounds when possible.

## Load the shared skills

Read [tt-coding-guidelines](../tt-coding-guidelines/SKILL.md) before implementing and have the reviewer read [tt-code-review](../tt-code-review/SKILL.md) before reviewing. Resolve these paths relative to this skill, not the consuming project's working directory. If a sibling is missing, look for the named skill in the host's available catalog. Report a missing dependency if it cannot be found, do not claim to have followed an unread skill.

Apply tt-coding-guidelines throughout: grounded decisions, simple designs, focused changes, proportionate verification, and durable tracking for substantial work. This workflow explicitly requests an independent reviewer, so it is an exception to that skill's general advice to avoid automatic reviewer agents. Do not copy either skill's instructions into this file or create additional reviewer layers by default.

## Prepare the task and review boundary

- Extract the intended outcome, acceptance criteria, constraints, and source of truth from the user's request and relevant repository instructions. The request itself can be the spec, a separate issue or document is optional.
- Inspect the affected implementation and choose the smallest useful plan and verification. Resolve routine uncertainty from available evidence, ask only for material missing decisions while continuing independent work.
- Record the starting revision and existing staged, unstaged, and untracked changes before editing. Preserve unrelated work. When a relevant file already has edits, retain a before-state or patch so the reviewer can distinguish this task's contribution without resetting, stashing, or committing the user's work.
- Keep the original task boundary across rounds. For a branch task, pin the base as described by tt-code-review. For local work, include the task's actual staged, unstaged, and new-file changes, a branch-only diff will miss an uncommitted implementation. Use the captured starting state to attribute changes when HEAD already differs from that state.

For substantial work, use the tt-coding-guidelines task record to retain acceptance criteria, review round, findings, responses, verification evidence, and next action. Keep one record rather than competing plans or full message transcripts.

## Implement and verify

The worker implements the complete requested behavior, including affected callers, tests, types, configuration, or documentation as needed. Run relevant acceptance checks and required repository checks, fix regressions introduced by the change, and record the actual results and environment limits. Do not weaken checks to obtain a passing result.

Prepare a stable review snapshot: the revision or captured patch, task file list, and relevant file contents, including new files. Pause edits to those files while the reviewer inspects them. In a shared workspace, identify the snapshot with a round number and content hashes or equivalent revision evidence, use captured copies if files change concurrently. A review of stale contents cannot close findings on the current implementation.

## Start the reviewer subagent

Use the host's subagent facility to create a reviewer with a fresh context. Give it the original requirements, applicable standards, review boundary, stable snapshot, and the resolved path to tt-code-review. Let it inspect implementation and tests independently before sending the worker's conclusions or proposed explanations. Share check results as evidence, clearly distinguishing executed checks from planned ones.

Use a brief such as:

```text
Act as the independent reviewer for this implementation. Read and apply the
tt-code-review skill at <resolved skill path>. Review both Standards and Spec.
Do both passes yourself, do not spawn further agents for this task.

Task and acceptance criteria: <original request and relevant spec sources>
Applicable standards: <sources>
Review scope and exclusions: <pinned base or task before-state, file list>
Round and stable snapshot: <round, revision/patch and content locations>
Verification evidence and limits: <actual check results>

Do not edit implementation files or post to external services. You may run
focused non-destructive checks within the task's existing permissions, coordinate
checks that could alter the snapshot. Assign stable finding IDs. For each finding
give its axis, location, impact, evidence, proposed correction, and whether it
blocks completion. Separate material defects and documented-rule/spec violations
from optional suggestions and questions. Return both axis results and coverage
limits to the worker. Be available to discuss responses and recheck fixes.
```

When the host supports direct agent messaging, let worker and reviewer exchange findings and evidence directly. Otherwise relay their messages faithfully through the main agent. Use the host's follow-up mechanism to resume an idle reviewer, sending a notification alone may not start another review turn. Never replace an independent review with the worker impersonating a reviewer.

If subagents are unavailable or prohibited by the host, complete authorized implementation and checks, perform a clearly labeled self-review, and report that the independent review loop could not run. Do not present the workflow as fully completed. Missing tools do not justify installing services or expanding permissions automatically.

## Run the feedback loop

Use up to **three review rounds** by default, counting the initial review. Honor a different user-specified budget. Each round follows this sequence:

1. **Reviewer → worker:** Return concise findings grouped by Standards and Spec, with stable IDs such as `R1`. Preserve IDs for findings that persist across rounds. Mark a material bug, supported material risk, or applicable rule/spec violation as blocking, mark design heuristics and preference-based improvements as optional unless concrete impact justifies otherwise.
2. **Worker → reviewer:** Address each finding explicitly: **fixed** with changed locations and relevant check evidence, **disputed** with code/spec evidence, or **blocked** with the missing decision, access, or external dependency. Explain optional suggestions that were deferred. Fix accepted findings within the task's scope, do not turn unrelated cleanup or reviewer preferences into new requirements.
3. **Reviewer ↔ worker:** Resolve ambiguity through a focused evidence exchange. The worker can request a reproducer, applicable rule, or failing path, the reviewer can request a targeted check or explain why a fix is incomplete. Discussion is not a new review round until a revised snapshot is submitted. If an exchange repeats without new evidence, end the discussion and record the unresolved point.
4. **Worker → reviewer:** After fixes and affected checks, submit a new stable snapshot and the finding disposition list. Include the changes since the previous round and the complete task diff so the reviewer can inspect interactions. Pause edits again while it is reviewed.
5. **Reviewer → worker:** Recheck each claimed fix against current contents and evidence, mark it **verified fixed**, **withdrawn** with rationale, or **still open**. Inspect the repair's affected paths for new regressions and keep both review axes visible. Do not rerun an unrelated full audit or reopen settled preferences without new evidence.

Do not mark a finding verified merely because the worker says it is fixed or a general test suite passes. Confirmation must address its failure path or violated requirement. Reuse previous check evidence when code and relevant conditions have not changed, rerun checks affected by repairs. If the reviewer must be replaced, give the replacement the current snapshot, original contracts, finding history, and evidence, and have it verify open findings independently.

## Finish or report the remaining blocker

Complete the loop when acceptance criteria are met, required checks pass, and the reviewer has assessed both axes on the final snapshot with no unresolved blocking findings. Optional suggestions may remain with a short rationale. If files change after that review, obtain review of the affected changes before claiming the final implementation was reviewed.

Stop repeated rounds when the budget is exhausted, an exchange makes no progress, or further work requires a user decision or unavailable access. Preserve the implementation and evidence, state that the loop is incomplete, and report the specific unresolved findings and next action. Do not treat a round limit as approval or repeatedly retry an unchanged blocker. Continue independent authorized work when useful.

For a disputed blocking finding, the worker and reviewer should first reconcile the requirement and evidence. If a material disagreement remains, expose both positions and the missing decision to the user rather than silently closing it or changing the requested behavior. Never mark a task record complete while acceptance criteria or blocking findings remain unresolved.

End with a concise account of the implemented behavior, checks and results, review rounds and final Standards/Spec status, and any unresolved findings or coverage limits. Claim independent review only when a subagent actually performed it. The loop authorizes local implementation and review within the task, external publication, deployment, comments, approvals, and destructive operations retain their existing authorization requirements.
