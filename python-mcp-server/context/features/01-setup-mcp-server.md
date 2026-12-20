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

- [ ] The project installs from the lockfile (`uv sync --locked`); `.env.example` lists every key (`PORT`, `METRICS_PORT`, `MCP_RESOURCE_URL`, `AUTH_ISSUER`, `AUTH_JWKS_URL`, `AUTH_ALGORITHMS`, `AUTH_TENANT_CLAIM`, `BACKEND_BASE_URL`, `REDIS_URL`, `ALLOWED_HOSTS`, `ALLOWED_ORIGINS`, `MCP_LEGACY_CLIENTS`, `MCP_MAX_BODY_BYTES`, `TOOL_RESULT_MAX_BYTES`, `LOG_LEVEL`); a missing or invalid key stops the boot and names it.
- [ ] `app/app.py` `create_app()` builds the `MCPServer` and returns `streamable_http_app(stateless_http=True)`; `uv run uvicorn app.main:app` serves `POST /mcp` with no `Mcp-Session-Id`; `GET` and `DELETE /mcp` answer 405 with `Allow: POST`; an SDK `Client` lists tools (an empty list) against it in a spec; a 2025-era client is served or rejected as `MCP_LEGACY_CLIENTS` says.
- [ ] A request with a `Host` not in `ALLOWED_HOSTS` is answered 421, an `Origin` that is present and not in `ALLOWED_ORIGINS` 403, and a body over `MCP_MAX_BODY_BYTES` 413 — before anything else runs, proven in `test/app_spec.py`.
- [ ] `GET /health` and `GET /health/ready` (Redis, backend and JWKS reachable; 503 if one is down) answer without a token, in the envelope; `GET /metrics` is served only on `METRICS_PORT` and is 404 on the main port.
- [ ] `docker build -t python-mcp-server .` succeeds and `docker compose -f docker/compose/docker-compose.dev.yml up` brings up the server and Redis on one named network (publishing `PORT`, not `METRICS_PORT`); `SIGTERM` stops accepting requests, lets in-flight calls finish (with a timeout) and closes the backend client and Redis.
- [ ] `test/` harness exists per Test structure and passes with no `.env` and no running Redis (backend and authorization server stubbed, `fakeredis` through `test/setup.py`); `evals/` runner exists with an empty smoke suite and `--check-surface`.
- [ ] Every row of `context/architecture.md` → Commands runs: `ruff check`, `ruff format --check`, `mypy`, `pytest --ignore=test/e2e`, `pytest test/e2e`, the Coverage command (`pytest-cov`) and `evals.run --check-surface`; a CI workflow runs them on every push — and no eval step that calls a model.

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
