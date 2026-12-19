# Feature 01 — MCP Server Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `python-mcp-server`
- Contract: not needed (project scaffold — health routes and an empty MCP endpoint only)

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the server every other feature builds on: validated config, the `MCPServer` served over Streamable HTTP by uvicorn, Redis, the backend client skeleton, health routes, and the lint / typecheck / test / eval wiring.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The project installs from the lockfile (`uv sync`); `.env.example` lists every key (`MCP_RESOURCE_URL`, `OAUTH_ISSUER_URL`, `OAUTH_JWKS_URL`, `BACKEND_BASE_URL`, `REDIS_URL`, `ALLOWED_HOSTS`, `ALLOWED_ORIGINS`); a missing or invalid key stops the boot and names it.
- [ ] `app/app.py` `create_app()` builds the `MCPServer` and returns `streamable_http_app(stateless_http=True)`; `uv run uvicorn app.main:app` serves `POST /mcp`, and an SDK `Client` can list tools (an empty list) against it in a spec.
- [ ] `GET /health` and `GET /health/ready` (Redis, backend and JWKS reachable; 503 if one is down) answer without a token, in the envelope.
- [ ] A request with an `Origin` that is not allowed gets 403, a `Host` that is not allowed is rejected, and a body over the size limit is rejected — proven in `test/app_spec.py`.
- [ ] `test/` harness exists per Test structure and passes with no `.env` (backend, authorization server and Redis stubbed); `evals/` runner exists with an empty smoke suite.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
