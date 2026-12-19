# Feature 03 — Model Management

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Operate the model catalogue safely: an allowlist of pinned models, pulls with progress, custom model registration, and warm-up.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `GET /models` lists allowed models with tag, digest, context size, capabilities (tools, structured output, embeddings), licence and whether it is loaded.
- [ ] Admin: `POST /models/pull` pulls a pinned tag as a background job with progress over SSE; `DELETE /models/:name` removes it; neither runs inside a user request.
- [ ] Admin: register a custom model from a GGUF + `Modelfile` (as produced by the `finetune` template) via `ollama create`; the model card and licence are stored.
- [ ] A model becomes callable only after it is added to the allowlist; the default chat and embedding models are config.
- [ ] Warm-up on boot loads the default model; `keep_alive` and the max loaded models follow config.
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
