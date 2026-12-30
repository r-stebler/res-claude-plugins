# Ticket format

What a refined ticket contains. `refine` writes it, `implement` and `review` read it. The whole
plan lives in the ticket; nothing of it is stored in the repository.

The format below is the canonical Markdown. The tracker adapter (`../trackers/<tracker>.md`) says
how it maps to the tracker's fields and markup.

## Sections

```
## Summary
<2-4 lines a human grasps in seconds: what the ticket wants, and how it will be done.>

## Decisions
- <decision> — <why>

## Out of scope
- <what this ticket deliberately does not do>

## Assumptions
- <what was assumed instead of asked, so the user can object>

## Implementation plan
### Design
<the approach in a few lines: which existing concept it extends, what is new>
### Entry points
- `path/to/file.ext` · `Symbol` — <what changes there>
### Contracts
- <interface, schema, event or config that changes, with before → after>
### Tests
- <what gets a test, at which level>
### Verification
- `<command>` — <what a green run proves>

## Acceptance criteria
- [ ] <criterion> — *test*
- [ ] <criterion> — *command: `<command>`*
- [ ] <criterion> — *manual*

## Metadata
- **Tier:** <S|M|L> — <one-line reason>
- **Depends on:** <ticket refs | none>
- **Touched areas:** <repository paths>
- **Refined against:** `<short sha of the default branch>` (<YYYY-MM-DD>)
```

Variants of **Summary** by ticket type; everything below it stays the same:

- **Story** — add the line `As a <role>, I want <goal>, so <benefit>.`
- **Bug** — `**Current:**` what happens · `**Expected:**` what should happen · `**Steps:**` 1 → 2 → 3
- **Task** — one line: what and why

## Rules

- **Language:** ticket content in English, whatever language the conversation is in.
- **Brevity:** short sentences, bullets over prose, no filler, no restating the title. Omit a
  section that has nothing to say; never write "N/A".
- **Preserve:** refining restructures, it does not discard. Real information that fits no section
  goes into Assumptions or Decisions.
- **Summary** is for a human, the **Implementation plan** for the implementing agent. Keep the
  summary free of file names unless they are the point.
- **Implementation plan** is design level: decisions, entry points, contracts, test strategy. No
  step-by-step code and no line numbers — both are stale by the time the work starts. Entry points
  name file and symbol.
- **Verification** names the project's own commands (from its CLAUDE.md, README, Makefile, package
  manifest). Never invent a command; if the project has none for an area, say so in Assumptions.
- **Acceptance criteria:** specific, observable, one line each, usually 3-7. Each carries exactly one
  check type:
  - *test* — an automated test proves it (new or existing).
  - *command* — a named command proves it; give the command.
  - *manual* — only the user can judge it. Phrase it as an observable outcome; `implement` turns
    these into the manual test instructions.
- **Tier** is set by risk — how hard the change is to reverse and what it touches — never by its
  size in lines:
  - **S** — local and reversible, no contract touched.
  - **M** — a feature within existing concepts.
  - **L** — data model, persistence, auth, infrastructure, a cross-system contract, production, a
    new concept, or anything hard to reverse.
  Project or user instructions that define the tiers differently take precedence.
- **Depends on** lists tickets that must be merged first. **Touched areas** lets `implement` see
  that two tickets overlap; overlapping tickets are treated as dependent.
- **Touched areas** are repository paths (directories or files) that git accepts as a pathspec, not
  module or feature names — the drift check passes them to `git log`.

## Refine marker

The Metadata line below marks a ticket as refined and pins the code state the plan was made for:

```
- **Refined against:** `<sha>` (<YYYY-MM-DD>)
```

Trackers store it in their own markup (HTML in Azure DevOps, converted Markdown in Jira), so
recognise it by its text, not by its formatting: the words `Refined against:`, then a commit hash
of 7-40 hex characters, then a date — whatever emphasis, code or tag markup surrounds them.

- No marker → the ticket is unrefined.
- Marker present → `refine` only checks for deviations, and `implement` runs its drift check:
  `git fetch origin`, then
  `git log --oneline <sha>..origin/<default branch> -- <touched areas and entry-point files>`.
  Compare against the remote branch, never the local one — it may be days behind. No output → no
  drift. A `<sha>` git cannot resolve counts as drift.
- `refine` rewrites the marker whenever it changes the plan.

## Example

```
## Summary
Customers can download the order list as CSV. A new export endpoint streams the rows the list
already shows, with the same filters.

As a shop manager, I want the order list as CSV, so I can reconcile it in a spreadsheet.

## Decisions
- Streamed response, no background job — lists stay below 50k rows, a job would add a status UI.
- Same filter object as the list — one definition of "what the user sees".

## Out of scope
- Excel format, scheduled exports.

## Assumptions
- Column order follows the list view.

## Implementation plan
### Design
Extends the existing order query; adds one endpoint and one button.
### Entry points
- `orders/api.py` · `OrderListView` — extract the filter parsing so the export can reuse it
- `orders/export.py` · new `stream_orders_csv` — row serialisation
- `web/orders/OrderList.tsx` · `Toolbar` — download button, passes the active filters
### Contracts
- New `GET /orders/export.csv`, same query parameters as `GET /orders`; no existing contract changes.
### Tests
- Unit: serialisation incl. quoting and empty list. API: filters applied, auth required.
### Verification
- `make test` — unit and API tests
- `make lint` — conventions

## Acceptance criteria
- [ ] The export contains exactly the rows of the filtered list — *test*
- [ ] Values with commas, quotes and line breaks are quoted correctly — *test*
- [ ] An unauthenticated request gets 401 — *test*
- [ ] `make lint` passes — *command: `make lint`*
- [ ] The downloaded file opens in a spreadsheet with correct columns and umlauts — *manual*

## Metadata
- **Tier:** M — new endpoint within the existing order concept, no contract changed
- **Depends on:** none
- **Touched areas:** `orders/`, `web/orders/`
- **Refined against:** `a1b2c3d` (2026-12-30)
```
