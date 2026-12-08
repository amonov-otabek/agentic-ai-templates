# Feature 05 — Approvals & Permissions

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-04
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Keep a human in control of risky actions: permission policies per tool, an approval queue, and an audit trail.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Each tool's risk level maps to a policy (`always_allow` / `always_ask`); high-risk tools always ask.
- [ ] Pending confirmations appear in `GET /approvals` for users with the right role; `POST /approvals/:id` approves or denies with a reason, and the decision is sent to the session.
- [ ] Every approval and denial is stored with who, when, the tool input and the outcome.
- [ ] A denied action makes the agent continue without it (tested with a recorded session).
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
