# Feature 10 — Testing

- Feature ID: FEAT-10
- Status: todo
- Depends on: FEAT-01 … FEAT-09
- App: `python-local-llm-api`
- Contract: not needed (test suite)

> Build it with "build FEAT-10"; `/review 10` records what works.

## Goal

A fast test suite with Ollama mocked, plus an e2e suite against a real Ollama with a tiny model.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Unit tests never need Ollama: responses and streams are replayed from fixtures (`respx`).
- [ ] The limiter has tests for the concurrency cap, queue overflow (429) and cancellation on disconnect.
- [ ] E2E runs against Ollama with a tiny model on CPU: pull → chat stream → structured output → embeddings.
- [ ] Coverage ≥ 80% on `llm/` and `modules/`; CI runs lint, types and tests.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
