# Feature 03 — Sessions & Streaming

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Run conversations with an agent: one Managed Agents session per conversation, user messages in, events streamed out to the client.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /conversations` creates a session for a named agent (pinned version) and stores the mapping; `GET /conversations` lists the user's conversations.
- [ ] `POST /conversations/:id/messages` sends a user message; `GET /conversations/:id/stream` relays session events to the client over SSE (text, tool use, status) and survives reconnects without losing events.
- [ ] `POST /conversations/:id/interrupt` stops the current turn; idle and terminated states are reported correctly.
- [ ] Session transcripts are retrievable via the API; deleting a conversation deletes its session only when the developer's retention setting says so.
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
