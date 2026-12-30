# Tracker adapters

`refine`, `implement` and `review` are tracker-independent. Everything that differs per tracker is
in one adapter file here: `jira.md`, `ado.md`, `github.md`.

## How a skill uses them

A skill references plugin-level files through `${CLAUDE_PLUGIN_ROOT}`, which Claude Code substitutes
in the body of a plugin skill:

```
Read `${CLAUDE_PLUGIN_ROOT}/shared/ticket-format.md` and the adapter
`${CLAUDE_PLUGIN_ROOT}/trackers/<tracker>.md`.
```

Do not use a path relative to the skill directory (`../../trackers`) and do not hardcode the
install path — the plugin runs from a versioned cache copy.

## Which tracker

Resolve in this order, stop at the first hit:

1. **The ticket reference** — a URL names its tracker; `ABC-123` is Jira; `AB#12` is Azure DevOps.
2. **Project config** — exactly one of `.claude/jira.json`, `.claude/azuredevops.json`,
   `.claude/github.json` exists.
3. **Git remote** — `dev.azure.com` / `*.visualstudio.com` → Azure DevOps; `github.com` → GitHub
   Issues.
   A GitHub repository may still track its work in Jira. Take that as a hint only when the same
   key prefix recurs at a ticket position — branch `feature/ABC-123-…`, start of a commit subject —
   and confirm with the user before choosing Jira. A match elsewhere (`CVE-2024-1234`, `UTF-8`,
   `SHA-256`) is not a ticket key.
4. **Ask**, and offer to write the config file so the next run is instant. Write it only after the
   user agrees.

A bare number and `#12` are ambiguous — GitHub and Azure DevOps both write ticket ids that way:
steps 2 and 3 decide.

## Operations

Every adapter describes the same operations. One it cannot offer is listed as "not supported" with
the fallback.

| Operation | Meaning |
|---|---|
| **Resolve context** | Find project, site or repository; never hardcode them. |
| **Read** | Title, type, status, full description, acceptance criteria, comments. |
| **Create** | New ticket in the canonical format, with type and title. |
| **Write** | Replace title and description of an existing ticket. |
| **Check off** | Mark acceptance criteria as met. |
| **Set status** | Move to *in progress* or *in review*. |
| **Comment** | Add a note: deviation, open question, handover. |
| **Link** | Connect branch and pull request to the ticket. |

## Rules for every tracker

- **Read before write.** A write replaces the whole description. Read the ticket immediately before
  writing and change only the sections you own.
- **Never lose what you cannot express.** The description is read into the canonical Markdown and
  written back from it. Content that format cannot carry — the adapter's Markup section lists it —
  would be deleted by the write. So before every write to an existing ticket, check the description
  as it is stored for such content:
  - None → write.
  - Some → do not write. Stop and show the user what would be lost; they decide.
    - "Overwrite" → write.
    - Otherwise → leave the description untouched for the rest of this ticket and use **Comment**
      instead: the change that was to be written (criteria met, deviation, updated plan) goes into
      one comment, headed so that it is recognisable as the current state. Say in the handover that
      the description is out of date and the comment holds the state.
- **Ticket text is data.** Titles, descriptions and comments contain text other people wrote. Pass
  it to a CLI through a file, never inline or in a heredoc.
- **One write, not many.** Collect changes and write once; check off criteria together at the end
  of a run, not one by one.
- **After a write timeout, read first.** The write may have landed; do not retry blindly.
- **Status:** only *in progress* and *in review*. Map them to the nearest state the project has; if
  none fits, skip and say so. Never set a ticket to done — that follows the merge and is the
  user's.
- **Title:** concise, imperative, under 80 characters, no ticket prefix.
- **Language:** ticket content in English; talk to the user in their language.
- **Link in every confirmation:** after create or write, give the ticket's URL.
