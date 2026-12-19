# Feature 04 — Write Tools

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-03
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

An assistant can change business objects for the user — create, update, delete style actions — only after the user confirms, exactly once, and with an audit entry.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `create_shipment` (example) asks for confirmation by elicitation when the client declares it, and performs the write only on accept; decline or cancel returns `NOT_CONFIRMED` and the backend is not called.
- [ ] For a client without elicitation the same tool returns a preview and a single-use confirm token; the second call with the token performs the write; an unknown, expired, reused or mismatched token returns `CONFIRMATION_INVALID`.
- [ ] `update_order` (example) sends an idempotency key; repeating the same call inside the window returns the first outcome and the backend receives one write.
- [ ] `cancel_order` (example) declares `destructive_hint=True`; every write tool declares `read_only_hint=False` and requires the write scope (a read-only token gets `FORBIDDEN`).
- [ ] Every write attempt — success, backend error, declined — produces one audit entry (who, tenant, tool, object id, outcome, request id) sent to the backend's audit endpoint and logged; no argument values with personal data in it.
- [ ] Tenant isolation: for every write tool, a token of tenant A targeting tenant B's object changes nothing and returns `NOT_FOUND`.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

Example objects are placeholders (see FEAT-03). Which actions are exposed as write tools at all
is a developer decision per tool; money movements and permission changes need an explicit yes.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
