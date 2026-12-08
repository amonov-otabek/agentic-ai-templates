# Feature 06 — Conversations & Memory

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-05
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Multi-turn chat: conversations stored per user, follow-up questions rewritten into standalone queries, and history kept within a token budget.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /conversations`, `GET /conversations` (paginated), `GET /conversations/:id` with messages and their citations, `DELETE /conversations/:id`.
- [ ] Follow-up questions are rewritten into a standalone retrieval query using recent turns (prompt file `rewrite`).
- [ ] History sent to the model is trimmed to a configured token budget, oldest first; the stored transcript is never altered.
- [ ] Users give feedback per answer (`thumbs up/down` + comment); feedback is stored for evals.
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
