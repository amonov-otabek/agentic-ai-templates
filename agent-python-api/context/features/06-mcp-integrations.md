# Feature 06 — MCP & Integrations

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-04 (tools)
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Connect the agent to data through MCP: this app's own MCP server for tenant data, plus external MCP servers with credentials kept in vaults.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `app/mcp/server.py` (FastMCP) exposes read tools over tenant data; every call is authenticated and scoped to one workspace.
- [ ] The app's MCP server is served over HTTPS at a URL Anthropic's platform can reach (hosted sessions cannot call `localhost`), with per-workspace auth.
- [ ] The agent config attaches the app's MCP server; external MCP servers are added per agent with credentials in a Managed Agents vault, never in prompts or files.
- [ ] Tool and resource descriptions are written for the model (clear names, when to use, limits) and covered by tests.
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
