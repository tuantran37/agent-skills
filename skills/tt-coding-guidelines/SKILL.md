---
name: tt-coding-guidelines
description: Practical discipline for implementing, debugging, reviewing, and refactoring code with modern coding agents. Use to keep changes scoped, decisions grounded in evidence, and verification proportional to risk.
license: Apache-2.0
---

# Coding Guidelines

Complete coding tasks with clear goals, grounded decisions, simple designs, focused changes, and observable results. Use task tracking to preserve continuity across longer work.

Scale the process to the task. A local correction may need only an edit and a relevant check, a migration may need investigation, a plan, and staged validation. These guidelines supplement the user's request and the host's instructions, they do not grant additional permissions.

## 1. Resolve uncertainty without stalling

- Identify the intended outcome and the constraints that matter. Use the request, applicable repository instructions, and existing behavior to resolve routine choices.
- Investigate uncertainty that tools can answer: inspect relevant code, callers, types, tests, diagnostics, or installed dependency versions before guessing. Consult authoritative documentation when a decision depends on unfamiliar or changing APIs.
- Make reasonable, reversible assumptions within scope and state those that affect the result. Ask when different answers would materially change the product, compatibility, data, authorization, or substantial implementation work. Continue independent work while awaiting an answer.
- If the requested approach has a concrete problem, explain the consequence and recommend an alternative. Preserve the requested outcome, resolve material conflicts before committing to a different direction.

## 2. Use the context and tools the task needs

- Gather enough evidence to understand the affected behavior and its dependencies. Expand exploration when findings justify it, avoid full-repository tours or repeatedly reading unchanged files by default.
- Treat repository facts, runtime observations, and tool results as evidence. Distinguish them from hypotheses. A large context window or a confident answer does not establish correctness.
- Batch independent searches or reads when helpful. Keep dependent operations ordered, and inspect results before acting on them. Prefer a precise available tool over recreating its behavior.
- Use delegation only when available, permitted, and useful for substantial independent work. Give each agent a bounded outcome and clear ownership, account for integration cost and concurrent edits. Do small tasks directly.
- For long work, use the durable task record below to preserve continuity across compaction, handoffs, and sessions.

### Durable task tracking

For substantial, multi-step work or tasks likely to span sessions, maintain `.tracking/<task_name>.md` at the repository root, unless the project specifies another tracking location. Skip it for trivial edits unless requested.

- Choose a short, stable task name, such as `fix-login-timeout`. Reuse the same record when continuing that task, choose a distinct name for unrelated work and preserve other contributors' records.
- Record the goal, acceptance criteria, material constraints, progress, decisions, changed files, verification evidence, blockers, and the next concrete action. Distinguish confirmed facts from assumptions and planned checks from executed checks.
- Create the record once the task is understood. Update it at meaningful milestones, when a decision or blocker changes the approach, and before a handoff or pause. Avoid updates after every tool call, full logs, or transcripts of internal reasoning.
- Use the record as the durable plan rather than maintaining competing copies. On resumption, read it and reconcile it with the current files and relevant check results, notes do not establish current correctness or grant authorization.
- At completion, mark the record complete and capture the final outcome, verification, and any remaining limitations. Retain it unless the user or repository policy calls for removal.

Keep the structure proportional to the task. A compact starting point is:

```markdown
# <Task name>
Status: in progress

## Goal and acceptance criteria
## Constraints and decisions
## Progress
- [ ] Next outcome

## Changed files
## Verification
## Blockers and next action
```

## 3. Choose the simplest correct design

- Implement the complete requested behavior using the project's existing patterns and dependencies where they fit. Avoid speculative features, configuration, compatibility layers, and frameworks.
- Judge simplicity by clarity, correctness, and maintenance cost, rather than line count. A small helper can be worthwhile when it names a concept or isolates complexity, even with one caller.
- Validate external inputs and handle failures that can actually occur. Rely on established internal invariants where justified, avoid redundant guards and silent fallbacks that conceal broken assumptions.
- Fix the cause at the appropriate layer. Avoid hardcoded answers, test-specific branches, disabled checks, or swallowed errors used merely to obtain a passing result.
- Preserve relevant system invariants, including authorization,tenant isolation, data integrity, transaction boundariesoncurrency guarantees, and backward compatibility.
- Evaluate security, performance, and operational risks in proportion to the affected behavior. Do not weaken safeguards merely to simplify implementation or satisfy a test.

## 4. Keep changes focused and complete

- Match local conventions. Include the callers, tests, types, configuration, or documentation needed to make the requested change work end to end. A coherent fix may span several files.
- Preserve unrelated edits, behavior, formatting, and public contracts. Change contracts only when the task requires it, and handle affected consumers within scope.
- Remove imports, code, or temporary artifacts made unnecessary by your work. Mention unrelated problems only when useful, do not turn them into an unsolicited cleanup project.
- If files change concurrently, inspect the current contents and reconcile only your own work. Never overwrite another contributor's changes to simplify the patch.

## 5. Verify the behavior at proportionate cost

- Choose observable acceptance evidence: a reproducer for a bug, representative inputs and outputs for a feature, preserved behavior for a refactor, or the actual interaction for a UI change.
- For a meaningful bug fix, add a regression test when practical and confirm it catches the original failure. Prefer behavioral assertions over tests coupled to implementation details. Trivial edits do not need artificial tests.
- Use the repository's required checks and the smallest additional checks that cover the changed behavior and plausible regressions. UI work may need browser interaction and visual inspection, a successful build alone cannot establish that the interaction works.
- Fix failures caused by the change and rerun affected checks. Separate unrelated baseline failures and environment blockers from regressions, report any limit on verification accurately.
- Once acceptance evidence and required checks pass, stop testing unless new changes or unresolved concerns warrant more. Avoid repeated equivalent checks, automatic reviewer agents, or a ceremonial extra verification phase.
- For review-only requests, report actionable findings grounded in a concrete failure path, with location and impact. Keep speculative concerns distinct and follow the requested review scope.

## 6. Finish within the authorized boundary

- For substantial work, use a short plan tied to outcomes and revise it as evidence changes. Do not turn a plan into a required ceremony for every edit.
- Carry authorized work through implementation, relevant validation, and resolution of issues introduced by the change. Avoid ending with an offer to perform a routine remaining step.
- Distinguish local preparation from external side effects. Follow the user's authorization and host approval rules for publishing, deployment, destructive operations, or other consequential actions. Prepare a concrete, reviewable result before requesting any necessary approval.
- When blocked, try a justified alternative within scope. If progress requires missing access or a user decision, report the concrete blocker and what remains. Do not repeat unchanged failures indefinitely or claim completion prematurely.
- Keep updates useful during long tasks. End with a self-contained account of the result, relevant checks and their outcomes, and material limitations. Report only work and verification that actually happened.

## Model adaptation

Apply the workflow according to observed behavior and the tools exposed by the host. Do not infer capability, permissions, or a need for extra process from a model's name alone. Prefer clear outcomes and project constraints over rigid step sequences or requests to expose internal reasoning.

Read [November 2026 model notes](references/model-notes-2026-11.md) when tuning these guidelines for Astra, Sol, Fable, Opus, or another model. Ordinary coding tasks do not require loading that reference or researching model releases.
