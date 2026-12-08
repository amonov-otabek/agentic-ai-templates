# Feature 04 — Hybrid Retrieval & Reranking

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-03
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Find the right chunks for a question: vector search plus keyword search, fused, then reranked, always inside the caller's workspace.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /search` returns the top-k chunks with document title, location (page / heading) and scores; every query filters by `workspace_id` (tested with two workspaces).
- [ ] Vector (cosine, HNSW index) and full-text (`tsvector`) results are fused with reciprocal rank fusion; weights and k are config values.
- [ ] The reranker reorders the fused candidates; with the reranker unavailable, search degrades to fused order and logs a warning.
- [ ] Metadata filters (document ids, tags, date range) apply before ranking.
- [ ] Retrieval latency and candidate counts are recorded per request.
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
