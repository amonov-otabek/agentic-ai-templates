# Feature 10 — Testing

- Feature ID: FEAT-10
- Status: todo
- Depends on: FEAT-01 … FEAT-09
- App: `agent-python-api`
- Contract: not needed (test suite)

> Build it with "build FEAT-10"; `/review 10` records what works.

## Goal

A fast, self-contained test suite with the Anthropic API mocked, plus an opt-in e2e suite against real sessions.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Unit tests never call the real API: session events and tool-use requests are replayed from recorded fixtures (`respx`).
- [ ] Every custom tool has tests for valid input, invalid input (schema rejects) and another workspace's data (denied).
- [ ] E2E (opt-in, costs money) runs one real conversation that calls a read tool and an approved write tool.
- [ ] Coverage ≥ 80% on `sessions/`, `tools/`, `approvals/`; CI runs lint, types, tests and the eval smoke suite.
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
