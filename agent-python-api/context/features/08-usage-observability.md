# Feature 08 — Usage, Budgets & Observability

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-03
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

See and cap what agents cost: per-workspace usage, session budgets, and traces.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Usage per conversation and per workspace (tokens, session runtime, estimated cost) is stored and exposed at `GET /usage`.
- [ ] Session budgets cap each session; per-workspace daily budgets block new turns with 429 `BUDGET_EXCEEDED`.
- [ ] Traces link the HTTP request, the session events and custom tool executions; the Console session viewer link is stored per conversation.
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
