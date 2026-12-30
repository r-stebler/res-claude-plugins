# Azure DevOps Boards adapter

Via the Azure CLI (`az boards`). Pass `--org https://dev.azure.com/<org>` on every call, and
`--project "<project>"` where the command takes it.

## Resolve context

1. `.claude/azuredevops.json`: `org`, `project`, optionally `areaPath`, `iterationPath`,
   `workItemType`, `defaultParent`.
2. Otherwise from `git remote -v`:
   SSH `git@ssh.dev.azure.com:v3/<org>/<project>/<repo>` ·
   HTTPS `https://<org>@dev.azure.com/<org>/<project>/_git/<repo>`.
   URL-decode the project (`Web%20Platform` → `Web Platform`). Confirm briefly.
3. Otherwise ask. Offer to write `.claude/azuredevops.json`.

**Auth:** the existing `az` session. On an auth error ("Before you can run Azure DevOps
commands…", TF400813) ask the user to run `az devops login` (PAT with Work Items: Read/Write) or
`az login`. Never store credentials.

## Operations

- **Read** — `az boards work-item show --id <id> --org … -o json`: `System.Title`,
  `System.WorkItemType`, `System.State`, `System.Description`,
  `Microsoft.VSTS.Common.AcceptanceCriteria`, `System.AreaPath`, `System.IterationPath`,
  `System.Parent`. Comments: `az devops invoke --area wit --resource comments --route-parameters
  project="<project>" workItemId=<id> --org … --api-version 7.1-preview`.
- **Create** —
  ```
  az boards work-item create --title "<title>" --type "<workItemType>" \
    --org https://dev.azure.com/<org> --project "<project>" \
    --description "$DESC" \
    --fields 'System.AreaPath=<areaPath>' 'System.IterationPath=<iterationPath>' \
             "Microsoft.VSTS.Common.AcceptanceCriteria=$AC" \
    --query id -o tsv
  ```
  Then the parent, if any: `az boards work-item relation add --id <newId> --relation-type parent
  --target-id <parent> --org …`.
  Defaults not in the config file — learn the team's convention, then confirm with the user:
  - Type: `Product Backlog Item` / `User Story` (default), `Bug`, `Task`. Work with testable
    acceptance criteria is a PBI or User Story even when it is technical.
  - Area and parent: from a recent item
    (`az boards query --wiql "SELECT [System.Id] FROM WorkItems WHERE [System.TeamProject]=@project ORDER BY [System.ChangedDate] DESC"`,
    then `work-item show`), or `az boards area project list`.
  - Iteration: the team's current one — never copy a past item's sprint.
  - Nothing readable → project root for area and iteration, no parent, and tell the user these are
    placeholders.
- **Write** — `az boards work-item update --id <id> --org … --title "<title>" --description "$DESC"
  --fields "Microsoft.VSTS.Common.AcceptanceCriteria=$AC"`.
- **Check off** — rewrite the acceptance-criteria field with the met items prefixed `✅ `.
- **Set status** — `az boards work-item update --id <id> --org … --state "<state>"`. States depend
  on the process (*in progress*: "Active", "Committed", "In Progress"; *in review*: often none).
  Read the current item's type and try the nearest; an invalid state is rejected — then skip and
  say so.
- **Comment** — `az boards work-item update --id <id> --org … --discussion "<html>"`.
- **Link** — `AB#<id>` in the PR title or description links the work item; on Azure Repos also
  `az repos pr work-item add --id <pr> --work-items <id> --org …`.

## Markup

- Fields are **HTML**, not Markdown. The mapping, used in both directions:
  `## Heading` ↔ `<h2>` · `### Heading` ↔ `<h3>` · bullets ↔ `<ul><li>` · bold ↔ `<b>` ·
  italics ↔ `<i>` · inline code ↔ `<code>` · code block ↔ `<pre>`.
- **Two fields.** `System.Description` holds every section except the acceptance criteria;
  `Microsoft.VSTS.Common.AcceptanceCriteria` holds them as an ordered list:
  `<ol><li><criterion> — <i><check type></i></li>…</ol>`, a met one as `<li>✅ <criterion> — …</li>`.
  A Task has no acceptance-criteria field in some processes: keep the criteria in the description
  then.
- **Quoting.** Write each HTML field with the file-writing tool (not `echo` or a heredoc) to a
  temporary file outside the repository, and load it into a variable: `DESC=$(cat <file>)`,
  `AC=$(cat <file>)`, then pass `"$DESC"` / `"$AC"`. Never put field text into the command line or
  a heredoc: it contains text other people wrote, inline HTML with `"`, backticks or `$` breaks the
  command, and a line reading `EOF` would end a heredoc and hand the rest to the shell.
- `System.AreaPath` includes the project as its root (`Web Platform\Webshop Team`); single-quote
  values with backslashes.
- When reading, apply the mapping in reverse — do not just strip the tags: heading levels, inline
  code and bold carry meaning (sub-sections of the plan, entry points, metadata labels).
- **Lost on a rewrite:** everything outside that mapping — images (`<img>`), tables, user mentions,
  links to other work items, colours, font styling, nested or checked lists. Check the stored HTML
  for such tags before deciding that there are none.

## Link format

`https://dev.azure.com/<org>/<project-url-encoded>/_workitems/edit/<id>`
