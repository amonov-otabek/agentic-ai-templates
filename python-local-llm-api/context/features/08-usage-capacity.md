# Feature 08 — Usage, Quotas & Capacity

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-04
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

See and control load: usage per key and model, quotas, queue behaviour and GPU health.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `GET /usage` returns tokens, requests, queue wait, time to first token and tokens/s per day, key and model.
- [ ] Daily token quotas per key are enforced before the call (429 `QUOTA_EXCEEDED`).
- [ ] Queue depth, in-flight generations, GPU utilisation and VRAM are exposed as metrics.
- [ ] One trace spans request → queue → Ollama call, with token counts on spans.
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
