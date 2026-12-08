# Feature 04 — Custom Tools

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-03
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give the agent business actions that this backend executes: a tool registry with strict schemas, tenant-scoped handlers, and results returned to the session.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `app/tools/registry.py` lists tools with name, description, strict input schema (Pydantic → JSON Schema with `additionalProperties: false`) and risk level; the agent config references them.
- [ ] When the session asks for a custom tool, the backend validates the input, runs the handler for the conversation's workspace, and sends the tool result back; failures return `is_error` results, never a dropped call.
- [ ] Parallel tool calls run concurrently and all results return together.
- [ ] Two example tools ship as references: a read tool (`search_customers`) and a write tool (`create_ticket`) behind approvals (FEAT-05).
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
