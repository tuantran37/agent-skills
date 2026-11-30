# Atlassian MCP access

Use this guide when a workflow needs live Jira or Confluence data. Skills define
the process, the host's connected Atlassian MCP server supplies access. Installing
a skill does not configure a server, authenticate a user, or grant permissions.
See the repository [CLI setup guides](https://github.com/tuantran37/agent-skills#cli-guides)
for setup.

## Resolve the connection

1. Inspect the tools exposed by the current host and reuse its existing Atlassian
   connection. Tool names may have a host-specific prefix, match the actual
   schema, not a hardcoded prefix.
2. Use the provided Jira or Confluence site context. If no site is established,
   call `getAccessibleAtlassianResources` when exposed and reuse the selected
   resource's `cloudId`. Ask which site only when available context cannot
   distinguish multiple candidates. Some schemas accept a site URL as `cloudId`,
   use it only when the current schema permits that form.
3. If the connection is absent or authentication fails, explain the specific
   setup or sign-in step. Continue from supplied issue text or exports when
   useful, stating that live state was not checked. Do not silently replace MCP
   with browser automation, shell credentials, or another account.

## Choose the available operation

Call an exposed primary tool directly. Typical names include:

| Need | Primary tools when exposed |
| --- | --- |
| Read an issue and comments | `getJiraIssue`, `listJiraIssueComments` |
| Find work with JQL | `searchJiraIssuesUsingJql` |
| Create, edit, or comment | `createJiraIssue`, `editJiraIssue`, `addOrEditJiraIssueComment` |
| Change workflow state | `transitionJiraIssue` |
| Read documentation | `searchConfluence`, `getConfluenceContent` |
| Publish documentation | `createConfluenceContent`, `updateConfluenceContent` |

These are examples, not a guarantee that every server version exposes them.
Use the current tool descriptions for argument names and pagination.

When the server exposes `discover` and an operation is not already available,
describe the specific goal, such as reading project issue types, finding required
creation fields, listing transitions, linking blockers, or retrieving sprint
issues. Inspect the returned exact operation name and inputs. Route it through
the returned execution family: `executeRead`, `executeWrite`, or
`executeDestructive`, subject to the task's authorization. For these tools, pass
`cloudId` at the top level beside `name` and `inputs`. Never invent operation
names. On versions with another discovery mechanism, follow that mechanism.

## Retrieve enough evidence

- Scope JQL to the intended project, board, sprint, or release. Distinguish an
  explicitly selected sprint from all open sprints. Use stable IDs where names
  are ambiguous and follow the project's timezone and custom-field conventions.
- Follow pagination for issues, comments, and history until the requested scope
  is covered. If capped or unavailable, identify partial results, do not present
  page counts as whole-project totals.
- Fetch linked issues or relevant comments when they affect acceptance or
  blocking status. An issue response may contain a comment count without bodies.
- Request only needed fields. Compact responses may omit sprint, story points,
  and other custom fields. Discover the site's field IDs or use an available
  evidence/full view, missing fields do not establish empty values. Some versions
  return mapped values under `fields.customFields`, inspect the actual response.
- Use paginated changelog operations when reporting historical changes. A recent
  history fragment or today's issue state cannot prove last week's status.
- Follow the server's content-format and access-link rules for Confluence.
  Preserve rich-text structure when updating existing issues or pages.

## Keep writes within scope

Read-only planning, testing, and status reports do not publish comments, send
messages, assign work, or change Jira. An explicit request to create tickets,
update a field, or publish a page authorizes those specified writes, subject to
host controls. Prepare the concrete result first, ask for additional permission
only when the existing request does not authorize a needed side effect.

Inspect required fields, allowed values, identities, and transitions before
writing. Treat field IDs and workflow names as site-specific. Do not infer that
passing local tests means the issue can be resolved or the team accepts a date.

Verify writes by reading back the resulting object. If a response is ambiguous,
check for an existing result before retrying a non-idempotent operation. Correct
validation errors using the schema, rediscover a missing operation rather than
repeating an unchanged call. Report access limits and partial success precisely.

Official setup: [Atlassian MCP server](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/).
