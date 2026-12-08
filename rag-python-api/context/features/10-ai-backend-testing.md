# Feature 10 — Testing

- Feature ID: FEAT-10
- Status: todo
- Depends on: FEAT-01 … FEAT-09
- App: `rag-python-api`
- Contract: not needed (test suite)

> Build it with "build FEAT-10"; `/review 10` records what works.

## Goal

A fast, self-contained test suite plus an e2e suite against real Postgres/pgvector, with model APIs mocked or replayed.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Unit tests never call real model APIs: Anthropic and Voyage are mocked (recorded responses for realistic shapes).
- [ ] Retrieval tests run against Postgres + pgvector (container) with fixture documents and assert tenant isolation.
- [ ] E2E covers upload → ready → answer with citations → conversation follow-up.
- [ ] Coverage ≥ 80% on modules, `llm/` and `retrieval/`; CI runs lint, types, tests and the eval smoke suite.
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
