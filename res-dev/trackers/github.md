# GitHub Issues adapter

Via the `gh` CLI. Pass `-R <owner>/<repo>` on every call.

## Resolve context

1. `.claude/github.json`: `{ "repo": "owner/name", "project": 2 }` — `project` is the number of a
   GitHub Project (v2) and optional.
2. Otherwise `gh repo view --json nameWithOwner -q .nameWithOwner` in the working directory.
3. Otherwise ask. Offer to write `.claude/github.json`.

**Sandbox:** `gh` needs the sandbox disabled (keychain access); inside it `gh auth status` reports
"invalid" although the login is fine, and piped calls fail with a TLS error.

**Bodies go through a file.** Write the body with the file-writing tool (not `echo` or a heredoc)
to a temporary file outside the repository and outside `$TMPDIR`, and pass `--body-file <file>`.
Never put ticket text into the command line or a heredoc: it contains text other people wrote, and
a line reading `EOF` would end the heredoc and hand the rest to the shell. A file under `$TMPDIR`
written in a sandboxed run is invisible to an unsandboxed `gh`.

## Operations

- **Read** — `gh issue view <n> -R … --json number,title,body,state,labels,assignees,comments,url`.
- **Create** — `gh issue create -R <owner>/<repo> --title "<title>" --body-file <file>`.
  Add `--label bug` for a bug when the label exists (`gh label list`), and `--project "<title>"`
  when the config names a project (`gh project list --owner <owner>` gives the title). GitHub has no
  issue types by default: say Story, Bug or Task through the Summary variant of the ticket format.
- **Write** — `gh issue edit <n> -R … --title "<title>" --body-file <file>`.
- **Check off** — rewrite the body with `- [ ]` → `- [x]` for the met criteria.
- **Set status** — an issue only knows open and closed. With a project in the config, set the
  project's Status field:
  1. `gh project item-list <project> --owner <owner> --limit 1000 --format json` → the item id of
     the issue (the default limit is 30 items). Not on the board yet →
     `gh project item-add <project> --owner <owner> --url <issue url> --format json` returns it.
  2. `gh project field-list <project> --owner <owner> --format json` → id of the `Status` field and
     of its options.
  3. `gh project item-edit --project-id <project node id> --id <item id> --field-id <field id>
     --single-select-option-id <option id>` (project node id: `gh project view <project> --owner
     <owner> --format json -q .id`).
  Nearest option for *in progress*: "In Progress"; for *in review*: "In Review", else skip.
  The `gh project` commands need the `project` token scope; on a scope error ask the user to run
  `gh auth refresh -s project` — do not run it yourself.
  Without a project: not supported — skip and say so. Never close an issue.
- **Comment** — `gh issue comment <n> -R … --body-file <file>`.
- **Link** — `Closes #<n>` in the PR body (GitHub links the PR and closes the issue on merge); the
  issue number in the branch name (`feature/<n>-<slug>`).

## Markup

- GitHub-flavoured Markdown; the canonical format works unchanged, task-list checkboxes included.
- **Lost on a rewrite:** nothing. The body is Markdown already — write back the text as read, with
  only your sections changed; do not regenerate the parts you do not own.
- Fold the agent-facing part so the summary stays readable. The blank lines around the content are
  required, or the Markdown inside is not rendered:
  ```
  <details>
  <summary>Implementation plan</summary>

  ### Design
  …

  </details>
  ```
  Keep the `## Implementation plan` heading out; the `<summary>` replaces it. When reading, treat
  the folded block as that section.
- `#<n>` anywhere in the text links to that issue or pull request — check that a number you write
  is the one you mean.

## Link format

`https://github.com/<owner>/<repo>/issues/<n>`
