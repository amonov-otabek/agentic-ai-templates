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
| FEAT-01 | AI Backend Setup & Scaffold | todo | 0/9 | 0 | 2026-12-06 |
| FEAT-02 | Identity & Workspaces | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-03 | Document Ingestion | todo | 0/7 | 0 | 2026-12-06 |
| FEAT-04 | Hybrid Retrieval & Reranking | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-05 | Answers with Citations | todo | 0/7 | 0 | 2026-12-06 |
| FEAT-06 | Conversations & Memory | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-07 | Guardrails & Safety | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-08 | Usage, Cost & Observability | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-09 | Evals & Quality Gate | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-10 | Testing | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-11 | Training Data Export | todo | 0/8 | 0 | 2026-12-08 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-06: template created (RAG API (TypeScript)); every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
