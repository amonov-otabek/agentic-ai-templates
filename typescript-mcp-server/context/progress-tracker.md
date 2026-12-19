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
| FEAT-01 | MCP Server Setup & Scaffold | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-02 | Authorization & Tenancy | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-03 | Read Tools | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-04 | Write Tools | todo | 0/7 | 0 | 2026-12-19 |
| FEAT-05 | Resources | todo | 0/6 | 0 | 2026-12-19 |
| FEAT-06 | Prompts | todo | 0/5 | 0 | 2026-12-19 |
| FEAT-07 | Limits, Audit & Observability | todo | 0/6 | 0 | 2026-12-19 |
| FEAT-08 | Tool-Selection Evals & Gate | todo | 0/6 | 0 | 2026-12-19 |
| FEAT-09 | Testing | todo | 0/7 | 0 | 2026-12-19 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-19: template created (MCP server (TypeScript)); every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
