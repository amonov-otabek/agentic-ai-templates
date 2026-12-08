# Feature 07 — Memory & Knowledge

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-03
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Let agents remember across sessions and use the workspace's documents, without crossing tenants.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] A memory store per workspace (Managed Agents memory) is attached to that workspace's sessions only.
- [ ] Workspace documents can be mounted as session resources or searched through an MCP tool; the choice per agent is recorded in its config.
- [ ] Users can view and delete what the agent remembers about their workspace.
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
