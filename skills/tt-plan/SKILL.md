---
name: tt-plan
description: Plan a feature, fix, or refactor from a request, Jira issue, or spec. Use for implementation plans, technical discovery, acceptance criteria, dependencies, and risk assessment before coding. Produces a local plan without publishing tracker changes.
license: Apache-2.0
---

# Plan

Produce an actionable plan that another developer can implement and verify.
Scale detail to the change: a small fix needs a short plan, a cross-service
feature may need milestones and explicit decisions.

## Gather requirements and evidence

- Read the request, applicable repository instructions, relevant code, callers,
  tests, and existing design docs. Follow
  [tt-coding-guidelines](../tt-coding-guidelines/SKILL.md) when available.
- For live Jira requirements, read the shared
  [Atlassian MCP guide](../tt-jira/references/atlassian-mcp.md), packaged with
  `tt-jira`. Resolve a missing sibling through the installed skill catalog.
  Fetch the issue, relevant comments, and dependencies before planning. If access
  or the companion is unavailable, work from supplied material and identify the
  resulting coverage limit.
- Identify the source of truth, intended outcome, acceptance criteria, non-goals,
  and material constraints. Distinguish confirmed behavior, assumptions, and
  unresolved decisions. Check disputed facts against code or authoritative docs.
- Investigate facts yourself. Ask only about decisions whose answers materially
  affect behavior, scope, compatibility, or delivery. Give a recommendation and
  continue independent discovery while waiting.

## Design the delivery path

- Prefer the existing architecture and dependencies when they fit. Explain a
  material alternative only when there is a real tradeoff to decide.
- Break substantial work into deliverable vertical slices. Each slice should
  produce observable behavior through the necessary layers and include its
  verification and relevant documentation.
- Name actual blocking dependencies and work that can proceed independently.
  Keep technical ordering separate from suggested ownership, do not assign people
  or commit the team to dates or estimates without supporting context.
- For a broad migration, sequence compatible expansion, consumer migration, and
  removal. State when intermediate steps require an integration branch rather
  than independently releasable changes.
- Map each acceptance criterion to evidence: a regression test, unit or
  integration check, UI interaction, operational check, or a justified manual
  step. Include failure paths and rollout or rollback needs where material.

## Record a usable plan

For substantial work, use the durable task record defined by
`tt-coding-guidelines`, unless the project already specifies a planning location.
Maintain one authoritative local plan and link existing specs, Jira issues, and
ADRs rather than copying them. Include:

```markdown
# <Task title>
## Goal and source requirements
## Acceptance criteria and non-goals
## Current behavior and relevant evidence
## Proposed approach and material decisions
## Delivery steps and dependencies
## Verification and documentation
## Risks, open decisions, and next action
```

Use concrete module names and current file references when they help an
implementer navigate, treat those references as a snapshot, not a permanent
contract. Mark proposed decisions and checks as proposed until confirmed or run.

## Finish

Check that every acceptance criterion has a delivery step and verification
method, dependencies are consistent, and unresolved decisions are visible.
Report the plan location, material assumptions, and next action. A plan can be
complete while implementation remains unstarted, a plan with an unresolved
blocking decision is a draft.

Planning alone does not authorize implementation or Jira publication. If the
user also requests implementation, continue within that scope. Use `tt-jira`
when ticket creation or updates are requested, reusing the plan rather than
starting another requirements interview.
