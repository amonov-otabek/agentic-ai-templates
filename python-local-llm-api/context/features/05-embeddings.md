# Feature 05 — Embeddings

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-03
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Embeddings for search and RAG: batched, with the model and dimension reported so callers never mix vector spaces.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /embeddings` accepts one or many inputs (batch limit in config) and returns vectors with `model` and `dimensions`.
- [ ] Only models marked embedding-capable are accepted; over-long inputs are rejected with the token limit, not truncated silently.
- [ ] Batches are split to fit the model and run through the limiter; usage is recorded.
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
