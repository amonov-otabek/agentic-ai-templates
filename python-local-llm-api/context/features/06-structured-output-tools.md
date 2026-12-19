# Feature 06 — Structured Output & Tools

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-04
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Reliable machine-readable output from local models: JSON-schema output with validation and retry, and tool calling for capable models.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /chat` with `response_schema` uses Ollama structured outputs (`format`), validates the result, retries once on failure, then returns 422 `INVALID_MODEL_OUTPUT`.
- [ ] Tool calling: tools are declared with JSON schemas; tool calls are returned to the caller (this API never executes caller tools); only tool-capable models accept them.
- [ ] The JSON-valid rate per model is recorded and visible in usage.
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
