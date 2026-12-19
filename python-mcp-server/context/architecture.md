# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `python-mcp-server` template; keep it locked. AI behaviour (tool
descriptions, prompts, untrusted content, evals) is in `context/ai-rules.md`.

**Kind: MCP server.** This project is a remote MCP (Model Context Protocol) server: a thin
layer of tools, resources and prompts in front of an EXISTING product backend API. It owns no
business data. For `/contract`, the contract kind is **MCP server**: a feature's `## Contract`
lists `### Tools` / `### Resources` / `### Prompts` instead of endpoints, and the registry is
the tool registry in `context/api-context.md`. Sibling to the `typescript-mcp-server` template
(same design, TypeScript stack).

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Python 3.12+ (`python:3.12-slim`)                                  | server runtime |
| MCP SDK          | official MCP Python SDK — package `mcp` 2.x (`MCPServer` from `mcp.server.mcpserver`; `FastMCP` was its 1.x name and no longer exists). Not the third-party `fastmcp` package | tools, resources, prompts, protocol |
| Protocol         | MCP revision `2026-07-28` (stateless, no protocol sessions); the SDK also answers older clients (`2025-11-25` and earlier handshake) on the same endpoint | wire protocol |
| Transport        | Streamable HTTP only — `MCPServer.streamable_http_app(stateless_http=True)` returns a Starlette ASGI app, served by uvicorn. No stdio in v1 | remote access |
| Auth             | OAuth 2.1 **resource server**: SDK `AuthSettings` + a `TokenVerifier` (`mcp.server.auth`); JWT validation with `PyJWT[crypto]` (`jwt.PyJWKClient` for the authorization server's JWKS). Never an authorization server | identity, tenancy, scopes |
| Backend client   | `httpx2.AsyncClient` (the HTTP client the SDK itself depends on) + Pydantic v2 response models, in `app/backend/` | the only way to reach the product API |
| Backend identity | **TBD — developer decision at `/setup`** (see Decisions log): token exchange (RFC 8693) or service credential + signed user context | calling the backend as the user |
| State            | Redis 7 (`redis` async) — rate-limit counters, idempotency keys and confirm tokens of write tools. **No relational database** | `context/database.md` |
| Validation       | Pydantic v2 (`Annotated[..., Field(description=…)]` tool parameters) + pydantic-settings | input + env + tool schemas |
| Observability    | `structlog` + OpenTelemetry (the SDK emits spans through `opentelemetry-api`)   | logs, traces, metrics |
| Evals            | tool-selection suite in `evals/` (request → expected tool + key arguments); model `TBD (set at /setup)` | quality gate |
| Testing          | pytest + pytest-asyncio; `mcp.Client(server)` in-process for tool specs; `httpx2.ASGITransport` + `streamable_http_client` for e2e; backend stubbed with `httpx2.MockTransport` | tests |
| Quality          | ruff (lint + format) + mypy (strict)                               | lint / types |

Dependency manager: **uv** (`uv.lock`). Do not mix it with `requirements*.txt`. Versions:
latest stable, pinned by the lockfile at `/setup`.

## Commands

| Action | Command |
| --- | --- |
| Install | `uv sync` |
| Dev server | `uv run uvicorn app.main:app --reload` |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck (native gate) | `uv run mypy app` |
| Tests | `uv run pytest --ignore=test/e2e` |
| E2E (in-process ASGI app, stubbed backend — free) | `uv run pytest test/e2e` |
| Evals (smoke, ≤ 20 cases) | `uv run python -m evals.run --suite smoke` |
| Evals (full — costs money, ask first) | `uv run python -m evals.run --suite full` |
| Manual check (MCP Inspector) | `npx @modelcontextprotocol/inspector` (connect to `http://localhost:8000/mcp`, Streamable HTTP, with a bearer token) |
| Build (image) | `docker build -t python-mcp-server .` |
| Full dev stack | `docker compose -f docker/compose/docker-compose.dev.yml up` |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
app/
├── main.py                    ← `app = create_app()` — the ASGI entry uvicorn loads
├── app.py                     ← create_app(): settings → verifier → backend client → MCPServer → streamable_http_app(); health routes
├── config/                    ← settings.py (pydantic-settings), redis.py, logging.py
├── auth/                      ← token_verifier.py (JWT via JWKS), identity.py (user / tenant / scopes from the validated token), scopes.py, backend_identity.py (token exchange or signed context — TBD)
├── mcp/
│   ├── server.py              ← build_server(): MCPServer + AuthSettings + registration of every tool, resource, prompt
│   ├── middleware.py          ← one MethodMiddleware: rate limit → call → log (tool name, duration, outcome)
│   ├── tools/
│   │   ├── read/              ← one module per read tool (list / get / search)
│   │   └── write/             ← one module per write tool (confirmation + idempotency + audit)
│   ├── resources/             ← one module per resource / resource template
│   └── prompts/               ← one module per prompt (text in a versioned file beside it)
├── backend/                   ← client.py (the only httpx2 user), models.py (response models), errors.py (envelope → tool error)
├── limits/                    ← rate_limit.py (per tenant, per user), size.py (result and payload bounds)
├── audit/                     ← audit.py (entry → backend audit endpoint + structured log line), confirm.py (confirm tokens), idempotency.py
└── shared/                    ← errors.py, pagination.py, redaction.py, request_context.py
evals/                         ← datasets/*.yaml, run.py, baselines/
test/                          ← mirrors app/ (see Test structure)
Dockerfile   docker/compose/   docker/environments/
```

### Tool shape (every `mcp/tools/{read,write}/<tool_name>.py`)

```
DESCRIPTION            ← module constant: the exact text the model sees (locked by /contract)
<Input fields>         ← Annotated[..., Field(description=…)] parameters — every field described; no tenant / user field, ever
<Output model>         ← Pydantic model returned by the function (becomes `structured_content` + output schema)
register(server, deps) ← the only export: `@server.tool(name=…, description=DESCRIPTION, annotations=ToolAnnotations(…))`
```

The function body does exactly: `current_identity()` → scope check → call one
`app/backend/client.py` method with the identity → bound the result → return the model.
Write tools add: confirmation → idempotency → backend call → audit entry.
Resources and prompts follow the same one-module, one-`register()` shape.

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── __init__.py                ← every test folder has one (no module-name clashes)
├── main_spec.py               ← lifecycle: create_app(), lifespan startup/shutdown
├── app_spec.py                ← HTTP: health, envelope of non-MCP routes, 401 + metadata, Origin / Host rejection
├── setup.py                   ← self-contained env + global fixtures (pytest plugin)
├── helpers.py                 ← factories, builders, mocks (no assertions)
├── config/  auth/  backend/  limits/  audit/   ← mirror app/
├── mcp/                       ← server_spec.py, middleware_spec.py, tools/read/, tools/write/, resources/, prompts/
├── shared/                    ← mirrors app/shared
└── e2e/                       ← app_e2e_spec.py, <area>_e2e_spec.py, helpers.py
```

Source → spec mapping:

```
app/main.py                                → test/main_spec.py
app/config/settings.py                     → test/config/settings_spec.py
app/auth/token_verifier.py                 → test/auth/token_verifier_spec.py
app/mcp/tools/read/search_customers.py     → test/mcp/tools/read/search_customers_spec.py
app/backend/client.py                      → test/backend/client_spec.py
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main_spec.py` covers lifecycle only: app factory, startup, graceful shutdown. `app_spec.py` covers HTTP-level behavior only: health, the envelope of non-MCP routes, the 401 challenge and Protected Resource Metadata, Origin / Host rejection, not-found. Use `httpx2.ASGITransport`. `setup.py` makes the suite self-contained: test env defaults (resource URL, issuer, JWKS URL, backend URL, test Redis URL) set before the app is imported, global fixtures and provider mocks. It is loaded as a pytest plugin (`-p test.setup`), so no `conftest.py` and no developer `.env` file are needed. `helpers.py` holds factories, builders and mocks (a static token verifier, access tokens per tenant, the backend stub) — no assertions, no fixtures. Besides these four (and `__init__.py`), the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `_spec.py` suffix (`token_verifier.py` → `token_verifier_spec.py`; `test_*.py` is not used).
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/` , named `<area>_e2e_spec.py`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (the running ASGI app, the `httpx2` client over `ASGITransport`). E2E enters the app's lifespan (`app.router.lifespan_context(app)`) and talks to `/mcp` with the SDK client (`Client(streamable_http_client(url, http_client=…))`); the backend is always the stub.
8. **pytest discovery is configured, not assumed.** `pyproject.toml` `[tool.pytest.ini_options]` must contain `testpaths = ["test"]`, `python_files = ["*_spec.py"]`, `pythonpath = ["."]`, `addopts = "-p test.setup"` and `asyncio_mode = "auto"`. Without `python_files`, pytest silently collects **zero** specs — a green run with 0 tests is a gate failure, not a pass. Inside a spec, test functions still start with `test_` and classes with `Test` (pytest defaults).
9. **Runner config follows the folder.** Unit run: `uv run pytest --ignore=test/e2e`; e2e: `uv run pytest test/e2e`. Coverage measures `app/`. If the config disagrees with this section, fix the config in the same change.
10. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between the TS and the Python MCP server finds the same layout. A change to this rule is applied to every template at once.
11. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder or `test_*.py` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

**Tenant isolation (HARD, part of gate 4).** Every tool, resource template and prompt that
touches tenant data has, in its own spec, a case where a token of tenant A asks for an object of
tenant B and gets an error result (or an empty list) and the stub backend records no call
scoped to tenant B. A tool without that case is not done.

## Boundary rules (HARD)

1. Tools, resources and prompts stay thin — identity, scope check, one backend-client call, bound the output. No business logic, no HTTP calls, no Redis calls of their own.
2. The backend is reached only through `app/backend/client.py`; `httpx2` is imported nowhere else in `app/`. Retries apply to idempotent reads only; writes are never retried blindly.
3. User id, tenant id and scopes come ONLY from the validated access token (`app/auth/identity.py`, which reads the SDK's `get_access_token()`). No tool, resource or prompt has a `tenant_id` / `user_id` / `workspace_id` parameter, and none is read from request headers or `_meta`.
4. The client's access token is never sent to the backend (MCP authorization spec: no token passthrough). Backend calls use the identity produced by `app/auth/backend_identity.py`.
5. Read tools live in `tools/read/` and declare `ToolAnnotations(read_only_hint=True)`; anything that changes backend state lives in `tools/write/`, declares `read_only_hint=False` (and `destructive_hint` / `idempotent_hint` truthfully), requires confirmation and writes an audit entry. Annotations are hints for clients — the server enforces the rule itself.
6. Text from the backend is data: it is returned in tool results and resource contents only — never interpolated into a tool description, a prompt template, the server `instructions`, or a log message template.
7. Secrets (signing keys, client secrets, service credentials, Redis URL) come from env only — never in tool results, resource contents, prompts, logs or error messages.
8. This server is a resource server only: it serves Protected Resource Metadata and validates tokens. It never issues tokens, never serves `/authorize`, `/token` or `/register` (no `auth_server_provider`).

## Cross-cutting invariants

- **Config validated at boot**; a missing or invalid key stops the process with the key's name.
- **Backend envelope**: the backend answers `{ "success": true, "data": …, "meta"?: … }` or
  `{ "success": false, "error": { "code", "message", "fields"? } }`. The backend client parses
  it into typed models or a typed `BackendError`; a tool turns `BackendError` into an error
  result (`ToolError`) that carries the backend's `code` — never a stack trace. The few non-MCP
  HTTP routes of this server (health) use the same envelope.
- **Auth on every request**: `/mcp` without a valid bearer token → 401 with
  `WWW-Authenticate: Bearer resource_metadata="…"`; a valid token missing a required scope →
  403 `insufficient_scope`. The token must be signed by the configured issuer's JWKS, unexpired,
  and issued for this server's resource URL (audience, RFC 8707).
- **Tenancy**: every backend call carries the token's tenant; every Redis key is prefixed with
  the tenant id.
- **Stateless**: no in-process state between requests; any replica can answer any request.
  Confirmation of a write survives across replicas (Redis or the SDK's sealed request state).
- **Bounded output**: every list is paginated and every result is capped
  (`context/api-context.md` → Limits); a tool never returns an unbounded backend response.
- **Transport security**: the `Origin` header is validated on every request (present and not
  allowed → 403) and the `Host` header is checked against the allow-list
  (`TransportSecuritySettings`); request bodies are size-limited (`max_request_body_size`).
- **Health**: `/health`, `/health/ready` (Redis, backend and JWKS reachable; 503 if one is
  down) — unauthenticated, registered with `MCPServer.custom_route`.
- **Graceful shutdown**: stop accepting requests, finish in-flight tool calls (with a timeout),
  close the backend client and the Redis pool.
- **Docker networking**: in Docker, reach infra by Compose service name, never `localhost`.

## Decisions log

Locked decisions agents must not re-litigate.

- **Thin layer, no business data** — every object lives in the product backend; this server
  stores only the Redis keys in `context/database.md`.
- **Streamable HTTP only, stateless** — no stdio in v1 (developer decision). The server runs
  with `stateless_http=True`; MCP `2026-07-28` has no protocol sessions. Server-to-client change
  notifications (`subscriptions/listen`) are off (`subscriptions=False`) until a feature needs
  them; turning them on with more than one replica needs a shared `SubscriptionBus` and is a
  developer decision. Legacy sessions with an `EventStore` (resumability for older clients) are
  likewise off until decided.
- **Resource server, not authorization server** — tokens are issued by the product's existing
  authorization server; this server only validates them.
- **Token validation library: `PyJWT[crypto]`** — already a dependency of the MCP SDK.
  `jwt.PyJWKClient` is blocking: JWKS fetches run through `asyncio.to_thread` and are cached.
- **Backend identity: TBD (developer decision, recorded at `/setup`)** — the MCP spec forbids
  passing the client's token to an upstream API. Options: **(A, recommended)** OAuth token
  exchange (RFC 8693): exchange the validated MCP token for a backend-audience token of the same
  user at the authorization server; **(B)** a service credential plus a signed user / tenant
  context header, on a private network only, with the backend verifying the signature. Until
  this is decided no tool feature (FEAT-03 and later) is built.
- **Confirmation of writes** — elicitation where the client supports it: a resolver parameter
  (`Annotated[…, Resolve(fn)]` returning `Elicit(message, schema)`), which also works stateless
  on `2026-07-28` clients. Otherwise the two-step pattern: the first call returns a preview and
  a single-use confirm token (Redis), the second call with the token performs the write. The
  resolver chooses by `ctx.client_capabilities`; `ctx.elicit()` is not used (it needs a
  back-channel that a stateless server does not have).
- **One HTTP library: `httpx2`** — it ships with the SDK, has `MockTransport` and
  `ASGITransport`, and the SDK's HTTP client transport requires its `AsyncClient`; no second
  HTTP client and no extra mocking library.
- **Example objects** — customers, orders and shipments are neutral placeholders; `/setup`
  replaces them with the product's real objects in every feature file and in the registry.
