# Feature 08 — Usage, Cost & Observability

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

See and control what the service costs: per-workspace usage, budgets, and traces across ingestion, retrieval and generation.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `GET /usage` returns tokens (input / output / cache read), embedding tokens and estimated cost per day and per route for the workspace.
- [ ] Per-workspace daily budgets are enforced before model calls; over budget → 429 `BUDGET_EXCEEDED`.
- [ ] One trace spans upload → job → embedding, and question → retrieval → rerank → generation, with token counts on spans.
- [ ] Cache hit rate and p95 latency per route are exposed as metrics.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tables in `context/database.md` (filled at `/setup` or before this feature is built); endpoints
registered in `context/api-context.md`; model, prompt and eval rules in `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). AI behaviour per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
