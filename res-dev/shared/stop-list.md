# Stop list

What the agent never decides alone while implementing or fixing review findings — and what it
decides itself. Read by `implement` and `review`.

## Stop and ask

Stop before doing any of these, unless the ticket's Decisions or Implementation plan already
covers exactly this step:

1. **Data model and persistence** — schema, migration, stored format, anything that changes data
   at rest.
2. **Contracts between systems** — public API, event, message or file format, shared config that
   another component reads.
3. **Auth and secrets** — authentication, permissions, roles, secrets, security-relevant settings.
4. **Irreversible actions** — deleting data, files outside the change, branches or resources;
   anything on infrastructure or production.
5. **New dependency or new concept** — a library, service, pattern or abstraction the plan does not
   name.
6. **Deviation from a decision** — the ticket decided A and the code suggests B.
7. **A criterion that cannot be met as written** — unachievable, contradictory, or only achievable
   by weakening a test or rewording the criterion.
8. **Scope growth** — a necessary change outside the ticket's touched areas, or work the ticket
   lists as out of scope.
9. **Cost** — anything that starts paid resources: CI runs, cloud deployments, paid APIs.
10. **Tests that were already red** before the change, or a test whose expectation would have to
    change to get green.

Project or user instructions may add to this list; they never shorten it.

## Decide and document

Decide these alone and record the non-obvious ones (ticket comment or handover note):

- Names, file layout, internal structure within the touched areas.
- Test design: which cases, which level, which fixtures.
- The choice between equivalent implementations within the project's conventions.
- Small refactorings inside files the change already touches, when the change needs them.
- A shifted entry point (file moved, symbol renamed) when no decision is affected — note it as a
  deviation.

## Blocker or collected question

- **Blocker** — further work builds on the answer. Stop now, ask, wait.
- **Collected question** — the rest of the work is independent of it (typically a review finding
  that needs a choice). Keep working, ask all of them together at the end.

How to ask, in both cases: the question in one sentence, the options with their consequence in one
line each, a recommendation when there is one. No retelling of the background.
