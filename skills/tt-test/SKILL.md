---
name: tt-test
description: Test features, fixes, and refactors against acceptance criteria. Use for test plans, behavioral or regression tests, test-first development, and validation of existing changes. Reports executed evidence and coverage limits without expanding a verification-only request into product fixes.
license: Apache-2.0
---

# Test

Choose the smallest sufficient evidence that the requested behavior works and
important surrounding behavior remains intact. Follow
[tt-coding-guidelines](../tt-coding-guidelines/SKILL.md) when available. This skill
adds testing discipline, it does not replace the implementation or review loop.

## Establish the contract and mode

- Identify the acceptance criteria and source of truth from the request, plan,
  issue, or documented public contract. Inspect changed code, callers, existing
  tests, and the repository's configured checks.
- For live Jira inputs, read the shared
  [Atlassian MCP guide](../tt-jira/references/atlassian-mcp.md), packaged with
  `tt-jira`, resolve missing sibling paths through the installed skill catalog.
  If unavailable, disclose the limit and use supplied criteria where possible.
- Distinguish a test plan, test authoring, test-first implementation, and
  verification-only work. A request to run checks does not authorize product
  fixes, a request to add tests permits the test and fixture changes it needs.
- Map meaningful criteria to a public interface and observable expected result.
  Choose unit, integration, end-to-end, or manual checks according to the failure
  being caught. Use existing test boundaries, ask about a new boundary only when
  it requires a material design decision.

## Write tests that can fail for the right reason

- Test behavior rather than private helpers, internal call counts, or snapshots
  copied from the implementation. Derive expected results independently from
  requirements, worked examples, or known-good fixtures.
- Cover the important normal path and relevant boundaries or failures. For a
  refactor, establish preservation evidence before changing structure. For a bug,
  reproduce the reported symptom and add a regression test when practical.
- Keep inputs deterministic: control time, randomness, concurrency, filesystem,
  and external services when they affect the verdict. Mock external boundaries
  when needed, while retaining integration evidence for behavior mocks cannot
  establish. Use isolated test resources rather than live customer data.
- In test-first implementation, work one behavior at a time: failing test,
  minimal implementation, then refactoring when useful while keeping tests green.
  Confirm the initial failure is the promised behavior, not a broken test setup.
- For already implemented work, report what was actually observed. Do not claim
  a test failed before the fix unless that was checked against a safe baseline,
  preserve user edits when obtaining such evidence.

## Execute proportionate checks

Use the project's configured commands and existing environment. Run focused
checks first, then required repository gates and additional checks justified by
the affected behavior. A browser interaction may be needed for UI behavior,
passing compilation alone does not demonstrate that it works.

Reuse still-current evidence tied to the same relevant code and environment.
Re-run affected checks after repairs. Classify a failure as a regression, known
baseline problem, test defect, or environment limitation only when evidence
supports that classification. Do not skip assertions, loosen expectations,
disable safeguards, or keep retrying a flaky test to manufacture a pass.

If fixes are authorized, resolve in-scope causes and verify again. Otherwise,
report the failure and the concrete next action. Stop when required checks and
acceptance evidence are complete, avoid unrelated cleanup and redundant runs.

## Report evidence

Return a concise result with:

- Criteria covered and any material gap.
- Commands or interactions actually executed, results, and relevant environment.
- Tests added or changed, with locations.
- Failures, unavailable checks, and checks not run, kept distinct from passes.

Tie evidence to the tested revision or local change scope. Local test success
does not establish production readiness, reviewer approval, or Jira completion.
Publishing a Jira comment or changing issue status requires that requested scope.
