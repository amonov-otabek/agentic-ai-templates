# Feature 04 — Chat & Generation

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-03
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

The core endpoint: multi-turn chat with streaming, bounded by the model's context and the GPU's capacity.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /chat` (messages, model, options) returns the reply in the envelope with usage; `stream: true` streams tokens over SSE and ends with a `done` event (usage, tokens/s).
- [ ] Every request passes the limiter; a full queue → 429 `BUSY` with `Retry-After`; a client disconnect cancels generation and frees the slot.
- [ ] Prompt tokens are counted before the call; prompt + `max_tokens` beyond `num_ctx` → 400 `CONTEXT_TOO_LONG`.
- [ ] System prompts come from versioned files; per-request options (temperature, top_p, seed, stop) are validated against allowed ranges.
- [ ] Stop reasons (`end`, `length`, `cancelled`, `error`) are reported consistently.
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
