# Jira adapter

Via the Atlassian MCP server. Tools are named `mcp__atlassian__*` below; if that server is missing,
down or times out, use the same operation on the other Atlassian server
(e.g. `mcp__claude_ai_Atlassian_MCP__*`).

## Resolve context

1. `.claude/jira.json`: `{ "projectKey": "ABC", "cloudId": "…", "siteUrl": "https://your-org.atlassian.net" }`
2. Otherwise infer: `projectKey` from the ticket reference, else from `[A-Z][A-Z0-9]+-\d+` in the
   current branch or `git log -20 --oneline`. `cloudId` and `siteUrl` from
   `getAccessibleAtlassianResources` — one site → use it; several → the one whose projects include
   `projectKey`, else ask. Confirm the result briefly.
3. Otherwise ask. Offer to write `.claude/jira.json`.

A bare number gets the project key prepended (`42` → `ABC-42`).

## Operations

- **Read** — `getJiraIssue` with the issue key: summary, description, issue type, priority, status,
  comments.
- **Create** — `createJiraIssue` with `cloudId`, `projectKey`, `issueTypeName`, `summary`,
  `description`, and `contentFormat: "markdown"`.
  Issue type: Story (new functionality, the default), Bug (something is broken), Task (technical
  work), Epic (only when asked for).
- **Write** — `editJiraIssue` with `cloudId`, `issueKey`, `summary` (if changed), `description`, and
  `contentFormat: "markdown"`.
- **Check off** — rewrite the description with the met criteria prefixed `✅ ` (see Markup).
- **Set status** — list the issue's transitions, pick the one leading to the nearest state
  (*in progress*: "In Progress"; *in review*: "In Review", "Code Review", "Review"), then
  `transitionJiraIssue`. No fitting transition → skip and say so.
- **Comment** — the add-comment operation, Markdown body, `contentFormat: "markdown"`.
- **Link** — the issue key in the branch name (`feature/ABC-123-…`) and at the start of the PR
  title; Jira's development panel picks both up. No write to the ticket needed.

## Markup

- Always pass `contentFormat: "markdown"`. Without it Jira shows the Markdown as literal text.
- **No task-list checkboxes.** Jira's converter escapes `- [ ]` to literal brackets. Write the
  acceptance criteria of the canonical format as plain bullets:
  - open: `- <criterion> — *<check type>*`
  - met: `- ✅ <criterion> — *<check type>*`
  When reading, a bullet without `✅` is open.
- No HTML (`<details>` and the like); headings, bullets, bold, italics, inline code and fenced code
  blocks are safe.
- The description is one field: all sections of the ticket format go into it, in order.
- **Lost on a rewrite:** images and attachments shown inline, tables, user mentions, panels
  (info, warning, note), status lozenges, expand blocks, smart links and embedded macros. Read the
  description in a format that shows them (`responseContentFormat: "html"` where the server offers
  it) before deciding that there are none.

## Link format

`<siteUrl>/browse/<issueKey>`
