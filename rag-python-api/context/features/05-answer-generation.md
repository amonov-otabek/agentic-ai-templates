# Feature 05 — Answers with Citations

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-04
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Answer a question from retrieved knowledge with Claude, citing the sources, streaming tokens to the client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /chat/answer` retrieves chunks, sends them to Claude as `search_result` / `document` blocks with citations enabled, and returns the answer with a `citations` list (document, location, cited text).
- [ ] `POST /chat/answer?stream=true` streams over SSE: text deltas, then a final event with citations and usage.
- [ ] With no relevant chunks above the threshold, the answer says the knowledge base has no answer — no unsupported claim.
- [ ] The system prompt and instructions come from the versioned prompt file and are cached (`cache_read_input_tokens` > 0 on repeated calls in tests with a recorded response).
- [ ] With `LLM_PROVIDER=ollama` the same endpoints work: the adapter asks for JSON with source ids, validates them against the retrieved chunks, and returns the same `citations` shape; invalid sources are retried once, then `NO_ANSWER`.
- [ ] `refusal` and `max_tokens` stop reasons return defined error codes / partial-answer flags instead of crashing.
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
