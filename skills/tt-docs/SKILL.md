---
name: tt-docs
description: Write or update developer guides, API documentation, runbooks, architecture decision records, glossaries, and release notes. Use for documentation changes grounded in code and verified behavior, with optional authorized Confluence publication through Atlassian MCP.
license: Apache-2.0
---

# Docs

Write documentation that helps its intended reader complete a task or understand
a decision. Follow [tt-coding-guidelines](../tt-coding-guidelines/SKILL.md) when
available, keeping documentation changes within the requested scope.

## Establish audience, purpose, and source

- Identify the reader, what they need to do or decide, and where the document
  belongs. Use existing repository conventions, templates, and publication
  destinations. Resolve routine choices from context rather than asking for an
  interview on every edit.
- Read the relevant implementation, configuration, tests, existing docs, and
  requirements. Distinguish current behavior, planned behavior, and assumptions.
  Prefer links to authoritative material over duplicated instructions.
- For live Jira or Confluence context or publication, read the shared
  [Atlassian MCP guide](../tt-jira/references/atlassian-mcp.md), packaged with
  `tt-jira`. Resolve missing sibling paths through the installed skill catalog.
  If access is unavailable, prepare a local draft and state what remains unchecked.

## Choose the useful document

| Document | Include when relevant |
| --- | --- |
| Developer guide | Prerequisites, setup, one working path, expected output, common failures |
| API reference | Inputs, outputs, authentication, error behavior, compatibility, examples |
| Runbook | Trigger, diagnosis, ordered recovery steps, verification, rollback, escalation |
| ADR | Decision status, context, genuine alternatives, chosen tradeoff, consequences |
| Glossary | Canonical domain terms and meanings, with implementation details elsewhere |
| Release notes | User-visible changes, fixes, breaking changes, migration actions, known limits |

Create an ADR when a consequential tradeoff needs lasting explanation, a routine
implementation choice rarely needs one. Keep plans and task logs out of stable
reference documentation. Create only the documents the task needs.

## Write and maintain

- Lead with the reader's goal. Use concrete steps, consistent terminology, and
  enough explanation to make choices and failures understandable.
- Keep commands copyable, label placeholders, state where to run them, and show
  expected results when useful. Preserve exact identifiers and meaningful caveats.
  Explain side effects of operational commands and order recovery steps clearly.
- Use safe example values and omit secrets and private customer data. Verify
  changing third-party commands against primary documentation and link the
  supporting page. State version assumptions when they affect the procedure.
- Explain the reason for important decisions. Include diagrams only when they
  clarify interactions or behavior more effectively than short prose.
- Update related entry points and links when moving or replacing instructions.
  Preserve useful context and unrelated edits, remove contradictions introduced
  by the requested change rather than rewriting all surrounding documentation.

## Validate and deliver

Check paths, links, command syntax, identifiers, and consistency with actual
behavior. Run the repository's documentation checks when present. Exercise safe
examples when the environment permits it, do not run destructive or externally
mutating commands just to validate prose. Clearly identify unexecuted examples.

For Confluence publication, use Atlassian MCP to locate the intended space and
page, inspect the current page and its version, and preserve existing rich text
and unrelated content. Publish only when authorized, handle version conflicts
against a fresh read, and verify the resulting page. An ordinary writing request
produces local documentation unless its context establishes external publication.

Report the changed document locations, checks performed, and material limits.
Link published pages only after publication succeeds, distinguish a prepared
draft from an actual external update.
