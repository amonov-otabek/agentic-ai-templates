# Feature 07 — Guardrails & Safety

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-05 (answers)
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Keep answers safe and grounded: prompt-injection resistance, PII handling, content limits, and an audit trail.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Retrieved text and uploads never reach the system prompt; a test document containing injected instructions does not change the answer's behaviour.
- [ ] PII (emails, phone numbers, card numbers) is redacted from logs and `llm_calls`; raw prompts are not logged in production.
- [ ] Input limits: question length, attachments, and request rate per user; violations return clear error codes.
- [ ] Every answer stores which chunks and prompt version produced it (for audit and eval replay).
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
