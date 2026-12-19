# Progress Tracker

Single source of truth for build state. Every stage that changes state updates this file
before finishing. Sessions resume from this file, not from chat history.

---

## Next

> The single next action. Every stage updates this line as its last step.

- Run `/setup`, then `build FEAT-01`.

---

## Features

Statuses: `todo` · `in-progress` · `done` (derived from the capability checkboxes and open bugs).

| Feature | Title | Status | Capabilities ([x]/total) | Open bugs | Updated |
| ------- | ----- | ------ | ------------------------ | --------- | ------- |
| FEAT-01 | Agent Backend Setup & Scaffold | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-02 | Identity & Workspaces | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-03 | Sessions & Streaming | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-04 | Custom Tools | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-05 | Approvals & Permissions | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-06 | MCP & Integrations | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-07 | Memory & Knowledge | todo | 0/4 | 0 | 2026-12-06 |
| FEAT-08 | Usage, Budgets & Observability | todo | 0/4 | 0 | 2026-12-06 |
| FEAT-09 | Evals & Quality Gate | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-10 | Testing | todo | 0/6 | 0 | 2026-12-06 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-06: template created (Agent API (Python)); every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
