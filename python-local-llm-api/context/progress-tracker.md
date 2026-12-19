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
| FEAT-01 | Local LLM Backend Setup | todo | 0/6 | 0 | 2026-12-08 |
| FEAT-02 | API Keys & Admin Access | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-03 | Model Management | todo | 0/6 | 0 | 2026-12-08 |
| FEAT-04 | Chat & Generation | todo | 0/6 | 0 | 2026-12-08 |
| FEAT-05 | Embeddings | todo | 0/4 | 0 | 2026-12-08 |
| FEAT-06 | Structured Output & Tools | todo | 0/4 | 0 | 2026-12-08 |
| FEAT-07 | OpenAI-Compatible API | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-08 | Usage, Quotas & Capacity | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-09 | Evals & Model Acceptance | todo | 0/5 | 0 | 2026-12-08 |
| FEAT-10 | Testing | todo | 0/6 | 0 | 2026-12-08 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-08: template created; every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
