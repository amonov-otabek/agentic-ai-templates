# Feature 07 — OpenAI-Compatible API

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-04, FEAT-05
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Let existing OpenAI-client code use the gateway unchanged, with the same auth, limits and usage tracking.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /v1/chat/completions` (streaming and non-streaming) and `POST /v1/embeddings` accept OpenAI-shaped requests and return OpenAI-shaped responses and errors.
- [ ] `GET /v1/models` lists the key's allowed models.
- [ ] The same API keys, quotas, limiter and usage records apply; unsupported parameters return a clear 400 instead of being ignored.
- [ ] A test drives the routes with the official `openai` Python client pointed at this API (dev dependency only).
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
