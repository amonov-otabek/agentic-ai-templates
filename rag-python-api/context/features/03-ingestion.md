# Feature 03 — Document Ingestion

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Upload documents, parse and chunk them, embed the chunks, and keep each document's processing status — asynchronously and idempotently.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /documents` accepts PDF, DOCX, Markdown, HTML and plain text up to a configured size; the file goes to object storage and a job is queued; the response returns the document with `status=queued`.
- [ ] The job parses, chunks (token-aware, configurable size and overlap, headings kept as metadata), embeds in batches, and stores chunks with vectors and `tsvector`; status moves `queued → processing → ready | failed` with an error reason.
- [ ] Re-uploading the same content (same hash) in a workspace does not duplicate chunks; re-processing a document replaces its chunks atomically.
- [ ] `GET /documents` (paginated, filter by status / tag), `GET /documents/:id`, `DELETE /documents/:id` (removes chunks and the stored file).
- [ ] Each chunk stores `embedding_model`; a `re-embed` job re-creates vectors for a workspace when the embedding provider or model changes, without downtime for search on the old vectors.
- [ ] Embedding calls are batched, rate-limit aware, and their token usage is recorded per workspace.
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
