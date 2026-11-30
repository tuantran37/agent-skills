# Agent Skills

Portable agent skills for planning, implementation, review, testing,
documentation, and Jira-based team delivery across projects.

## Workflow

Use the skills individually or as a delivery sequence. Small changes can skip
steps that add no value.

| Stage | Skill | Result |
| --- | --- | --- |
| Plan | [tt-plan](skills/tt-plan/SKILL.md) | Scope, acceptance criteria, approach, dependencies, and verification |
| Refine and track | [tt-jira](skills/tt-jira/SKILL.md) | Draft or authorized Jira stories/tasks with meaningful blockers |
| Implement | [tt-implement](skills/tt-implement/SKILL.md) | Working changes with an independent review and repair loop |
| Test | [tt-test](skills/tt-test/SKILL.md) | Behavioral and regression coverage with executed evidence |
| Review | [tt-code-review](skills/tt-code-review/SKILL.md) | Standards and spec findings, already part of tt-implement |
| Document | [tt-docs](skills/tt-docs/SKILL.md) | Guides, API docs, runbooks, ADRs, or release notes |
| Commit | [tt-commit](skills/tt-commit/SKILL.md) | Scoped local commit with a Jira key when available |
| Lead the team | [tt-team-status](skills/tt-team-status/SKILL.md) | Sprint/release progress, blockers, review queues, and decisions |

[tt-coding-guidelines](skills/tt-coding-guidelines/SKILL.md) supplies the shared
engineering discipline. Testing and documentation belong within implementation
when required by the change, their dedicated skills also support standalone work.
Use standalone review for teammates' PRs or changes outside the implementation
loop, rather than automatically repeating the same review.

## Installation

Requires Node.js 22.20 or later, including `npx`. Run these commands from the
project where you want to use the skills.

Install all skills in this repository:

```sh
npx skills add tuantran37/agent-skills --skill '*'
```

Keep `'*'` quoted so your shell passes it to the CLI. Choose the target agents
when prompted. Installation is project-scoped by default, add `--global` to make
the skills available across projects:

```sh
npx skills add tuantran37/agent-skills --skill '*' --global
```

To preview the available skills without installing:

```sh
npx skills add tuantran37/agent-skills --list
```

Use the per-skill commands below to install only what you need. Add
`--agent <agent-name>` to target a particular agent, or use `--all` instead of
`--skill '*'` to install every skill to every supported agent without prompts.
See the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)
for installation options.

## CLI Guides

Run the installation commands from the project where you will use these skills.
The examples install project skills, add `--global` for your personal collection
across projects. To target both CLIs in one command:

```sh
npx skills add tuantran37/agent-skills --skill '*' --agent codex --agent claude-code
```

To try unpublished changes from this checkout, replace `tuantran37/agent-skills`
with its local directory path:

```sh
npx skills add /absolute/path/to/agent-skills --skill '*' --agent codex --agent claude-code
```

Replace the example path with this checkout's actual path. The remote command
installs the published repository state, not uncommitted local changes.

### Codex CLI

Install and sign in using the official [Codex CLI guide](https://developers.openai.com/codex/cli).
Confirm that the CLI is on your PATH:

```sh
codex --version
npx skills add tuantran37/agent-skills --skill '*' --agent codex
```

Codex reads project skills from `.agents/skills/` and user skills from
`~/.agents/skills/`. Start Codex in the target project. Use `/skills` to inspect
skills or `$tt-plan` to invoke one explicitly. See the official
[skills documentation](https://developers.openai.com/codex/skills).

For Jira, reuse an existing authenticated Atlassian MCP connection. Otherwise
register the official server and authenticate:

```sh
codex mcp add atlassian --url https://mcp.atlassian.com/v2/mcp
codex mcp login atlassian
codex mcp list
codex
```

Complete the browser sign-in. If Codex was already running, start a fresh session
after changing its MCP configuration. Use `/mcp` inside the session to inspect
the connection. This is separate from signing in to Codex itself. See the official
[Codex MCP documentation](https://developers.openai.com/codex/mcp).

Enter these prompts **inside Codex**, replacing the example issue keys and
board/sprint IDs with your actual values:

```text
$tt-plan Read PAY-123 through Atlassian MCP and prepare an implementation plan.
$tt-jira Draft deliverable child tickets for PAY-123 from that plan.
$tt-jira Create the drafted tickets under PAY-123 with their blocking links.
$tt-implement Implement PAY-124 against its Jira acceptance criteria.
$tt-test Verify the current changes against PAY-124, report coverage gaps.
$tt-docs Update the developer guide and release notes for PAY-124.
$tt-commit
$tt-team-status Report PAY board 7, sprint 42: progress, blockers, and lead decisions.
```

These are conversational prompts, not shell commands: a shell interprets `$`.
`tt-implement` requires host support for subagents to complete its independent
review loop. It reports the limitation when that capability is unavailable.

### Claude Code CLI

Install and sign in using the official [Claude Code quickstart](https://code.claude.com/docs/en/quickstart).
Confirm the CLI is on your PATH, then install the skills:

```sh
claude --version
npx skills add tuantran37/agent-skills --skill '*' --agent claude-code
```

Claude Code reads project skills from `.claude/skills/` and personal skills from
`~/.claude/skills/`. Invoke skills as `/tt-plan`, `/tt-jira`, and so on inside
the session. See the official [skills documentation](https://code.claude.com/docs/en/skills).

Reuse an existing Atlassian connection or add a personal, project-local one:

```sh
claude mcp add --transport http --scope local atlassian https://mcp.atlassian.com/v2/mcp
claude mcp list
claude
```

Inside Claude Code, run `/mcp`, select `atlassian`, and complete its browser
authentication flow. For a team-shared server definition, use `--scope project`
instead of `--scope local`, this writes `.mcp.json` for the project. Each teammate
authenticates with their own account. See the official
[MCP documentation](https://code.claude.com/docs/en/mcp).

Enter these prompts **inside Claude Code**:

```text
/tt-plan Read PAY-123 through Atlassian MCP and prepare an implementation plan.
/tt-jira Draft deliverable child tickets for PAY-123 from that plan.
/tt-jira Create the drafted tickets under PAY-123 with their blocking links.
/tt-implement Implement PAY-124 against its Jira acceptance criteria.
/tt-test Verify the current changes against PAY-124, report coverage gaps.
/tt-docs Update the developer guide and release notes for PAY-124.
/tt-commit
/tt-team-status Report PAY board 7, sprint 42: progress, blockers, and lead decisions.
```

### Using Jira through Atlassian MCP

The skills use the **Atlassian MCP tools** to read issues and comments, search
with JQL, inspect project metadata, and perform requested updates. Installing
skills and connecting MCP are separate steps. The endpoint above is the official
Atlassian Cloud service, Jira Data Center needs a compatible connection supplied
by your organization. See [Atlassian's setup guide](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/).

After authentication, ask the agent to read a known issue through Atlassian MCP
and show its title and status. This verifies access without changing the tracker.
If tools are missing or access is denied, inspect `/mcp`, re-authenticate when
needed, and check site permissions or organization policy. An authenticated server
does not imply access to every Jira project or operation.

Record stable project facts in your existing agent instructions or linked project
documentation: Jira site, project key, board/sprint selection, ticket template,
definition of done, documentation destinations, and team conventions. Codex uses
`AGENTS.md`, Claude Code uses `CLAUDE.md`. Keep shared facts in one referenced
document if using both. Discover custom-field IDs and allowed transitions from
the connected site rather than copying another project's values.

Planning, test reports, and team status are read-only in Jira by default. Ask
explicitly to create tickets, publish a comment, assign work, change a status,
or publish documentation to Confluence. Existing authorization is reused, the
skills do not require a second confirmation for already authorized actions.

The shared [Atlassian MCP access guide](skills/tt-jira/references/atlassian-mcp.md)
covers tool discovery, site selection, pagination, custom fields, and verification
of writes. Install `tt-jira` alongside any skill needing live Jira or Confluence
access, `tt-team-status` requires it. Planning, testing, and docs can also work
from local files or supplied requirements without an MCP connection.

## Available Skills

### `tt-plan`

Turn a request, Jira issue, or spec into a local implementation plan. Covers
acceptance criteria, technical approach, deliverable slices, dependencies,
verification, documentation, and material risks. Planning alone does not publish
tickets or start implementation.

```sh
npx skills add tuantran37/agent-skills --skill tt-plan --skill tt-coding-guidelines --skill tt-jira
```

The complete instruction is in
[`skills/tt-plan/SKILL.md`](skills/tt-plan/SKILL.md).

### `tt-jira`

Refine and triage Jira issues, break plans into stories/tasks, and perform
authorized tracker updates through Atlassian MCP. Discovers the project's real
fields and workflow, preserves team conventions, and verifies resulting issues
and relationships. Also packages the shared MCP access guide.

```sh
npx skills add tuantran37/agent-skills --skill tt-jira
```

The complete instruction is in
[`skills/tt-jira/SKILL.md`](skills/tt-jira/SKILL.md).

### `tt-coding-guidelines`

Practical guidance for implementing, debugging, reviewing, and refactoring code.
Helps agents make evidence-based decisions, keep changes focused, track substantial
work, and verify results in proportion to risk.

```sh
npx skills add tuantran37/agent-skills --skill tt-coding-guidelines
```

The complete instruction is in
[`skills/tt-coding-guidelines/SKILL.md`](skills/tt-coding-guidelines/SKILL.md).

### `tt-code-review`

Review changes against repository standards and the originating spec as separate
axes. Produces concise, evidence-based findings with precise locations, impact,
and concrete fixes, including design-smell checks and explicit coverage limits.

```sh
npx skills add tuantran37/agent-skills --skill tt-code-review
```

The complete instruction is in
[`skills/tt-code-review/SKILL.md`](skills/tt-code-review/SKILL.md).

### `tt-implement`

Implement a feature, fix, or refactor with a worker–reviewer feedback loop. The
worker follows `tt-coding-guidelines`, an independent subagent applies `tt-code-review`,
discusses findings with the worker, and verifies repairs until completion or an
explicit stopping condition. Uses up to three review rounds by default.

Install it together with its required companion skills:

```sh
npx skills add tuantran37/agent-skills \
  --skill tt-implement \
  --skill tt-coding-guidelines \
  --skill tt-code-review
```

The complete instruction is in
[`skills/tt-implement/SKILL.md`](skills/tt-implement/SKILL.md). Keep
[`tt-coding-guidelines`](skills/tt-coding-guidelines/SKILL.md) and
[`tt-code-review`](skills/tt-code-review/SKILL.md) available alongside it. Invoke with
`/tt-implement <task>` in hosts that expose skills as slash commands.

### `tt-commit`

Draft concise commit messages or create scoped local commits when requested.
Reads the current branch and puts its Jira ticket key first, for example
`PAY-123 fix(checkout): handle declined cards`. Adds a body when rationale,
breaking changes, security fixes, migrations, or reverts need context.

```sh
npx skills add tuantran37/agent-skills --skill tt-commit
```

The complete instruction is in
[`skills/tt-commit/SKILL.md`](skills/tt-commit/SKILL.md). Invoke with `/tt-commit` in hosts
that expose skills as slash commands, or ask for a commit message to draft only.

### `tt-test`

Plan and write behavioral or regression tests, support test-first development,
and verify existing changes against acceptance criteria. Reports actual commands,
results, and coverage limits, verification-only requests do not become product
fixes. Reuses current evidence and stops when sufficient checks pass.

```sh
npx skills add tuantran37/agent-skills --skill tt-test --skill tt-coding-guidelines
```

The complete instruction is in
[`skills/tt-test/SKILL.md`](skills/tt-test/SKILL.md). Add `tt-jira` for live issue
requirements.

### `tt-docs`

Write and maintain developer guides, API documentation, runbooks, ADRs,
glossaries, and release notes grounded in the implementation. Checks links and
examples, preserves audience context, and supports explicitly requested
Confluence publication through Atlassian MCP.

```sh
npx skills add tuantran37/agent-skills --skill tt-docs --skill tt-coding-guidelines
```

The complete instruction is in
[`skills/tt-docs/SKILL.md`](skills/tt-docs/SKILL.md). Add `tt-jira` for live Jira or
Confluence access.

### `tt-team-status`

Create read-only sprint or release reports for a team lead using Jira data:
progress toward the goal, blockers, dependencies, review queues, and decisions
needed. Includes issue links, timestamps, query scope, and data limits. Separates
facts from recommendations and avoids unsupported delivery forecasts.

```sh
npx skills add tuantran37/agent-skills --skill tt-team-status --skill tt-jira
```

The complete instruction is in
[`skills/tt-team-status/SKILL.md`](skills/tt-team-status/SKILL.md). Keep `tt-jira`
available alongside it for the shared MCP access guide.

## Alternative: Git Submodule

To keep the skill sources in your project as a Git submodule:

```sh
git submodule add git@github.com:tuantran37/agent-skills.git .agent
```

To pull the latest skill changes later:

```sh
cd ./.agent

git pull
```

The submodule keeps the source available but does not register it as native
skills. Run `npx skills add ./.agent --skill '*' --agent codex --agent claude-code`
from the consuming project to install from that local source.

## Removing A Skill

Run from the project where the skill is installed. Remove a specific skill by
name:

```sh
npx skills remove tt-commit
```

To remove all nine skills from this repository:

```sh
npx skills remove tt-plan tt-jira tt-test tt-docs tt-team-status \
  tt-commit tt-implement tt-code-review tt-coding-guidelines
```

For a global installation, add `--global`:

```sh
npx skills remove --global tt-commit
```

Run `npx skills remove` without names to select installed skills interactively.
See the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove)
for removal options.

## Design References

The workflow draws on [Matt Pocock's composable engineering skills](https://github.com/mattpocock/skills),
especially specification, ticket slicing, behavioral testing, and domain docs,
and [Caveman's focused work patterns](https://github.com/JuliusBrussee/caveman),
especially evidence before edits and stopping after sufficient verification.
These are standalone instructions tailored to this collection, neither upstream
repository nor a Caveman proxy is required.
