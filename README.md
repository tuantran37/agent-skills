# Agent Skills

Portable agent skills for applying consistent coding practices across projects.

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

## Available Skills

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

## Removing A Skill

Run from the project where the skill is installed. Remove a specific skill by
name:

```sh
npx skills remove tt-commit
```

To remove all four skills from this repository:

```sh
npx skills remove tt-commit tt-implement tt-code-review tt-coding-guidelines
```

For a global installation, add `--global`:

```sh
npx skills remove --global tt-commit
```

Run `npx skills remove` without names to select installed skills interactively.
See the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove)
for removal options.
