# Feature 01 — MCP Server Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `typescript-mcp-server`
- Contract: not needed (project scaffold — health endpoints and an empty MCP endpoint)

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the service: validated config, the Express app with host / Origin checks, a stateless Streamable HTTP endpoint at `/mcp` that answers with an empty tool list, health endpoints, structured logs, and the test + eval harness.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The project installs from the lockfile (`pnpm install --frozen-lockfile`); `.nvmrc` pins Node; `.env.example` lists every key (`PORT`, `METRICS_PORT`, `MCP_RESOURCE_URL`, `AUTH_ISSUER`, `AUTH_JWKS_URL`, `AUTH_ALGORITHMS`, `AUTH_TENANT_CLAIM`, `BACKEND_BASE_URL`, `REDIS_URL`, `ALLOWED_HOSTS`, `ALLOWED_ORIGINS`, `MCP_LEGACY_CLIENTS`, `MCP_MAX_BODY_BYTES`, `TOOL_RESULT_MAX_BYTES`, `LOG_LEVEL`); config validation fails fast and names the missing key.
- [ ] `/mcp` is served by `toNodeHandler(createMcpHandler(buildMcpServer, …))` — a new `McpServer` per request, no `Mcp-Session-Id`; `GET` and `DELETE /mcp` answer 405 with `Allow: POST`; an SDK client pinned to `2026-07-28` connects and gets an empty `tools/list`; a 2025-era client is served or rejected as `MCP_LEGACY_CLIENTS` says.
- [ ] A request whose `Host` is not in `ALLOWED_HOSTS`, or whose `Origin` is present with a host not in `ALLOWED_ORIGINS`, is answered 403 before anything else runs; a body over `MCP_MAX_BODY_BYTES` is answered 413.
- [ ] `GET /health` and `GET /health/ready` (Redis, the backend's health endpoint and the JWKS URL probed; 503 if one is down) answer in the envelope and need no token; `GET /metrics` is served only on `METRICS_PORT` and is 404 on `PORT`.
- [ ] `docker compose -f docker/compose/docker-compose.dev.yml up` brings up the server and Redis on one named network (publishing `PORT`, not `METRICS_PORT`); `SIGTERM` stops accepting requests, lets in-flight calls finish (with a timeout) and closes Redis.
- [ ] `test/` harness exists per Test structure and passes with no `.env` and no running Redis (`ioredis-mock` through `test/setup.ts`, wired into both Vitest projects); `evals/` runner exists with an empty smoke suite and `--check-surface`.
- [ ] Every row of `context/architecture.md` → Commands runs: `pnpm lint`, `pnpm format:check`, `pnpm exec tsc --noEmit`, `pnpm build` (`tsconfig.build.json`, `src/` only), `pnpm test`, `pnpm e2e`, `pnpm coverage` (`@vitest/coverage-v8`) and `pnpm evals --check-surface` (`tsx`); a CI workflow runs them on every push — and no eval step that calls a model.

## Contract

Health endpoints only; the MCP endpoint path and the transport rules are in `context/api-context.md`;
state keys in `context/database.md`; untrusted-content and eval rules in `context/ai-rules.md`.

## Notes

No tool, resource or prompt is registered by this feature.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
