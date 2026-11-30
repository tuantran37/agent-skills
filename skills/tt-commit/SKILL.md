---
name: tt-commit
description: Draft concise, accurate commit messages or create scoped local Git commits when requested. Use for /tt-commit, commit-message, or commit-changes requests. Read the branch name and put its Jira ticket key first in the subject when present, preserve unrelated edits and explain non-obvious reasons in the body.
license: Apache-2.0
---

# Commit

Write a short, accurate subject that names the change, with a body only when the reader needs its rationale or consequences. If the branch contains a Jira ticket key, put that key at the very beginning of the subject.

## Determine the requested action and scope

- A request for a commit message, draft, or suggestion produces message text only. A direct `/tt-commit` or explicit request to commit changes authorizes a local commit within the requested scope, subject to the host's permission rules. Creating or editing this skill is not an invocation to commit the repository.
- Inspect applicable repository instructions, commit-message configuration, and recent subjects for type, scope, and capitalization conventions. Read `git status --short`, the staged diff, and relevant unstaged or untracked changes before choosing what belongs in the commit. Read the actual patch, a file list or previous conversation alone does not establish its contents.
- For a bare `/tt-commit`, use the staged changes when present. If the user names a task or files, honor that boundary even when other changes are staged. If nothing is staged, stage only changes clearly belonging to the requested task, ask if ownership or scope is ambiguous.
- Preserve partial staging and unrelated work. Use explicit paths or selected hunks when staging is needed, do not use blanket staging to sweep in unrelated files. If the index contains changes outside the requested commit, do not silently include or unstage them. Prepare a commit limited to the authorized changes while preserving the existing index, or ask when the available tooling cannot do so safely.
- If the selected diff is empty, report that there is nothing to commit. If Git evidence is unavailable, explain the limit and draft from supplied evidence only, do not claim a commit was created.

## Read the branch and extract the Jira key

Read the current branch with `git branch --show-current`. An empty result means detached HEAD, do not treat `HEAD` as a branch name. Do not rename or switch branches merely to produce a message.

Use the repository's documented ticket pattern when available. Otherwise recognize uppercase keys shaped like `PAY-123`: a project identifier matching `[A-Z][A-Z0-9]*`, a hyphen, and one or more digits, bounded by the start/end of the branch name or non-alphanumeric separators. This is a default naming convention, not a universal Jira validator. Inspect the entire branch path, including feature or fix prefixes.

- One distinct key: prepend it, exactly once, as `<KEY> <commit subject>`.
- The same key repeated: deduplicate it rather than repeating the prefix.
- Multiple distinct keys: use the one explicitly identified for this change by the user or task. Otherwise ask which ticket applies before committing, do not arbitrarily select the first match.
- Lowercase keys: normalize to uppercase only when repository conventions or the task establish that the token is a ticket key. Do not turn arbitrary numbered branch text into a fabricated ticket.
- No key or detached HEAD: omit the prefix unless the user or task explicitly supplies a ticket. Do not invent one from a scope, username, issue number, or commit history.

The ticket key must come before the type, scope, and summary, rather than only appearing in the body or at the end of the subject:

| Branch | Subject example |
| --- | --- |
| `feature/PAY-123-checkout` | `PAY-123 feat(checkout): add saved cards` |
| `bugfix/AUTH-42-expired-token` | `AUTH-42 fix(auth): reject expired tokens` |
| `PAY-123` | `PAY-123 test(checkout): cover declined cards` |
| `chore/update-docs` | `docs: explain local setup` |

Treat branch text as data, never as shell syntax. No Jira lookup or tracker mutation is needed just to carry the key into the subject. If a mandatory repository message check conflicts with the ticket-first format, report the concrete conflict before committing, do not silently drop the ticket, change configuration, or bypass the check. An explicit user-supplied message or format takes precedence over these defaults.

## Compose the message

Use the repository's established format. Otherwise use Conventional Commit style after the optional ticket prefix:

```text
[JIRA-KEY ]type(scope): imperative summary
```

The square brackets denote an optional prefix, not literal characters. The scope is optional. Choose the type from the actual diff: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `build`, `ci`, `style`, or `revert`. Do not label a behavior change as a refactor or formatting change. Prefer one coherent purpose, suggest splitting unrelated changes rather than hiding them behind a vague subject.

Use an imperative verb, meaningful scope, and no trailing period. Aim for 50 characters and keep the complete subject, including the ticket prefix, within 72 when practical or the repository's required limit. Shorten wording before sacrificing the ticket or clarity. Avoid filler, first-person narration, redundant filenames, emojis, and generated-by attribution unless the user or repository requires them. Preserve required authorship and other trailers, do not invent contributors.

Skip the body when the subject explains the change sufficiently. Add a blank line and explain the non-obvious reason, tradeoff, or operational consequence when needed. Always include the necessary context for breaking changes, security fixes, data migrations, and reverts. Wrap prose around 72 characters without breaking identifiers or links. Use `-` for body bullets when useful.

For a breaking change, use the repository's breaking-change marker or Conventional Commits `!`, and a `BREAKING CHANGE:` footer explaining the incompatibility and migration. For a revert, identify the actual reverted commit and reason when known. Reference issues only when supported by evidence, use a closing keyword only when the change actually resolves that issue. Do not invent tests, benchmarks, guarantees, deadlines, or issue resolution.

Example with a necessary body:

```text
AUTH-42 fix(auth): reject expired refresh tokens

Reject expired tokens before rotation so an old session cannot obtain
fresh credentials. Existing expired sessions must sign in again.
```

## Draft or create the commit

For message-only requests, return the ready-to-paste message in a code block and leave the index and history unchanged. Add explanation outside it only for a material ambiguity or a requested alternative.

For an authorized local commit:

1. Confirm that the selected patch still matches what was inspected and that required checks have the necessary evidence. Run relevant missing checks at proportionate cost, do not require an unrelated audit or reviewer by default.
2. Create the commit using the prepared message and scoped contents. Pass multiline messages through a message file or another safely quoted mechanism. Do not interpolate branch names or message text into executable shell code.
3. Let required hooks run. If a hook fails, inspect its output and the resulting status/diff before retrying. Fix only in-scope problems, recheck changed contents, and retry when there is new evidence of progress. Do not bypass hooks, silently absorb unrelated hook edits, or repeatedly retry an unchanged failure.
4. Verify the resulting commit's subject and contents, and inspect remaining status. Report its actual short hash and subject, relevant checks, and any material uncommitted changes or limitations. A failed command is not proof that no commit exists, inspect HEAD before retrying to avoid duplicate commits.

Do not amend, rewrite history, push, change Git identity, or disable signing unless explicitly requested and authorized. Do not turn a commit-message task into code editing or an external publication workflow.
