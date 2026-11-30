---
name: tt-team-status
description: Produce read-only team delivery reports from Jira through Atlassian MCP. Use for sprint or release status, blockers, dependencies, review queues, delivery risks, and decisions needed from a team lead. Requires tt-jira for the shared MCP access guide.
license: Apache-2.0
---

# Team Status

Give the team lead a current, evidence-based picture of delivery and the next
decisions or interventions that matter. Reporting is read-only by default.

## Load the shared access guide

Read [Atlassian MCP](../tt-jira/references/atlassian-mcp.md), installed with
`tt-jira`, before querying Jira. Resolve a missing sibling through the host's
installed skill catalog. If the companion or connection is unavailable, state
the limit and summarize supplied exports or issue text where useful, identifying
their timestamp and coverage. Do not claim a live Jira report from stale inputs.

## Establish the reporting scope

- Resolve the site, project or board, sprint or release, reporting period,
  audience, and timezone from the request or established project context.
  Ask only when competing scopes materially change the report.
- Record the retrieval time and exact scope. Read the sprint goal or release
  objective when available, if absent, say so instead of inventing one.
- Use bounded JQL and relevant board/sprint operations, following pagination.
  Fetch status, assignee, priority, dates, dependency links, and project-specific
  fields needed for the report. Read comments or history when needed to establish
  a blocker, a change during the period, or an unresolved decision.

## Analyze delivery and exceptions

- Summarize progress toward the stated goal with counts by the team's actual
  status categories. Label what “done” means in Jira, it does not prove deployment
  or acceptance outside that workflow.
- Identify explicit blockers, unfinished dependencies, review queues, unassigned
  work, and risks supported by issue evidence. Separate a confirmed blocker from
  a possible risk. A dependency link alone does not prove an active blocker.
- Use the project's stale-work threshold when defined. Otherwise show the age
  since last activity and label any chosen threshold as an assumption. Lack of a
  Jira update does not establish that development has stopped.
- Show period changes only when supported by dated events or a comparable prior
  snapshot. Today's totals alone cannot establish added scope, completed work,
  velocity, or a trend. Distinguish scope removed from work completed.
- Use story points or delivery forecasts only with the team's definition,
  complete relevant data, and an explicit basis. Do not invent estimates or
  dates, compare individual productivity, or treat ticket counts as performance.
- For each material exception, state its consequence and the next action or
  decision. Name the recorded owner when present and distinguish a proposed
  owner or action from an existing commitment.

## Produce an actionable report

Keep routine items compact and expand only material risks. Use this structure
when the team has no existing format:

```markdown
# <Team / sprint / release> status
As of: <timestamp and timezone>
Scope: <project, board, sprint/release, period, and query/filter>
## Goal and delivery outlook
## Progress
## Blockers, dependencies, and review queue
| Issue | Evidence and impact | Recorded owner | Next action |
| --- | --- | --- | --- |
## Decisions needed from the lead
## Data limits
```

Link each material claim to its issue or source. Include unknown owners and
missing dates as unknown, not fabricated values. Separate observed facts from
recommendations, and disclose partial queries or inaccessible issues before
presenting aggregates as complete.

Return the report in chat or save it locally when requested. Do not post it to
Jira, Confluence, Slack, or email, notify people, or change issues unless the user
explicitly requests those actions. When publication is requested, reuse the
prepared report, follow the destination's tool and authorization rules, and
verify the resulting artifact.
