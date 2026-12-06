# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `agent-python-api` template; keep it locked. AI behaviour (models, prompts,
untrusted content, evals) is in `context/ai-rules.md`.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Python 3.12 (`python:3.12-slim`)                                  | server runtime |
| Web framework    | FastAPI (ASGI) + uvicorn / gunicorn                               | HTTP API, SSE relay |
| Agent engine     | **Claude Managed Agents** (beta): Anthropic runs the agent loop and a per-session sandbox; agents are versioned configs | agent loop |
| Agent config     | `agents/<name>/` files synced with the `ant` CLI (`ant apply`, IDs in `claude-lock.json`) | agent definitions |
| SDK              | `anthropic` (Python) — `client.beta.agents`, `client.beta.sessions`, events stream | API access |
| Custom tools     | tools the agent calls and **this backend executes** (CRM lookup, create ticket, …), strict JSON schemas | business actions |
| MCP              | `mcp` Python SDK (FastMCP) for this app's own MCP server; agents attach MCP servers via config | tool integration |
| Credentials      | Managed Agents **vaults** (credentials substituted at egress, never in the sandbox) | secrets |
| Database         | PostgreSQL 16 via async SQLAlchemy 2.0 + asyncpg                   | tenants, conversations, approvals, usage |
| Migrations       | Alembic — forward-only                                            | schema |
| Cache            | Redis 7 (`redis` async)                                           | rate limits, stream fan-out |
| Validation       | Pydantic v2 + pydantic-settings                                   | input + env + tool schemas |
| Auth             | JWT (`pyjwt`) + workspace API keys (hashed)                        | identity, tenancy |
| Observability    | `structlog` + OpenTelemetry; Console session viewer for transcripts | logs, traces |
| Evals            | scenario suite in `evals/` + Managed Agents outcomes (rubric-graded) | quality gate |
| Testing          | pytest + pytest-asyncio + httpx `ASGITransport`, `respx` to mock the Anthropic API | tests |
| Quality          | ruff (lint + format) + mypy (strict)                               | lint / types |

Dependency manager: **uv** (`uv.lock`). Do not mix it with `requirements*.txt`.

## Commands

| Action | Command |
| --- | --- |
| Dev server | `uv run uvicorn app.main:app --reload` |
| Sign in locally (once) | `ant auth login` (or set `ANTHROPIC_API_KEY`) |
| Sync agent configs | `ant apply` (from `agents/`; writes `claude-lock.json`) |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck (native gate) | `uv run mypy app` |
| Tests | `uv run pytest --ignore=test/e2e` |
| E2E (real sessions — costs money, ask first) | `uv run pytest test/e2e` |
| Evals (smoke, ≤ 20 scenarios) | `uv run python -m evals.run --suite smoke` |
| Evals (full — costs money, ask first) | `uv run python -m evals.run --suite full` |
| Migrate | `uv run alembic upgrade head` |
| MCP server (dev) | `uv run python -m app.mcp.server` |
| Full dev stack | `docker compose -f docker/compose/docker-compose.dev.yml up` |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
agents/                        ← one folder per agent: agent.md (system prompt + config), environment.yaml
claude-lock.json               ← agent / environment IDs written by `ant apply` (committed)
app/
├── main.py                    ← create_app() + lifespan
├── configs/                   ← settings, database, redis, anthropic client
├── database/                  ← engine/session, base, migrations/ (Alembic)
├── agents/                    ← registry.py (agent name → ID/version from claude-lock.json)
├── sessions/                  ← create, send message, stream relay (SSE), interrupt, resume
├── tools/                     ← registry.py + one file per custom tool (schema + handler)
├── approvals/                 ← tool_confirmation queue, policies, decisions
├── mcp/                       ← this app's MCP server (FastMCP) exposing tenant data safely
├── usage/                     ← cost + budgets + spans
├── modules/<name>/            ← domain modules (identity, conversations, …) — see Module shape
├── routes/__init__.py         ← includes every router under /api/v1
└── shared/                    ← dependencies (auth, tenant, rate limit), middleware, errors, schemas (envelope), utils
evals/                         ← scenarios/*.yaml, rubrics/, run.py, baselines/
test/                          ← mirrors app/ (see Test structure)
Dockerfile   docker/compose/   docker/environments/
```

### Module shape (every `modules/<name>/`)

```
__init__.py   module.py (APIRouter)   router/   service/   repository/   models/   schemas/
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── __init__.py                ← every test folder has one (no module-name clashes)
├── main_spec.py               ← lifecycle: create_app(), lifespan startup/shutdown
├── app_spec.py                ← HTTP: root API, envelope, global errors
├── setup.py                   ← self-contained env + global fixtures (pytest plugin)
├── helpers.py                 ← factories, builders, mocks (no assertions)
├── configs/  agents/  sessions/  tools/  approvals/  mcp/  usage/   ← mirror app/
├── database/                  ← migrations_spec.py
├── modules/<name>/            ← mirrors the module: service/, repository/, router/, schemas/, …
├── shared/                    ← mirrors app/shared: dependencies/, middleware/, utils/, …
└── e2e/                       ← app_e2e_spec.py, <module>_e2e_spec.py, migrate_e2e_spec.py
```

Source → spec mapping:

```
app/main.py                                → test/main_spec.py
app/configs/settings.py                    → test/configs/settings_spec.py
app/tools/create_ticket.py                 → test/tools/create_ticket_spec.py
app/shared/dependencies/tenant.py          → test/shared/dependencies/tenant_spec.py
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main_spec.py` covers lifecycle only: app factory, startup, graceful shutdown. `app_spec.py` covers HTTP-level behavior only: root API, health, response envelope, global exception handlers, not-found. Use httpx `ASGITransport`. `setup.py` makes the suite self-contained: test env defaults (32-char secrets, test DB/Redis URLs) set before the app is imported, global fixtures and provider mocks. It is loaded as a pytest plugin (`-p test.setup`), so no `conftest.py` and no developer `.env` file are needed. `helpers.py` holds factories, builders and mocks — no assertions, no fixtures. Besides these four (and `__init__.py`), the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `_spec.py` suffix (`auth_service.py` → `auth_service_spec.py`; `test_*.py` is not used).
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/` , named `<area>_e2e_spec.py`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (route/bridge mocks, launch fixtures).
8. **pytest discovery is configured, not assumed.** `pyproject.toml` `[tool.pytest.ini_options]` must contain `testpaths = ["test"]`, `python_files = ["*_spec.py"]`, `pythonpath = ["."]` and `addopts = "-p test.setup"`. Without `python_files`, pytest silently collects **zero** specs — a green run with 0 tests is a gate failure, not a pass. Inside a spec, test functions still start with `test_` and classes with `Test` (pytest defaults).
9. **Runner config follows the folder.** Unit run: `uv run pytest --ignore=test/e2e`; e2e: `uv run pytest test/e2e`. Coverage measures `app/`. If the config disagrees with this section, fix the config in the same change.
10. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. A change to this rule is applied to every template at once.
11. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder or `*.test.ts` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. Routers stay thin — validate, authorize, delegate, respond. No business logic, no SQL, no Anthropic calls.
2. Anthropic calls go only through `app/sessions/` and `app/agents/`; agents are never created in the request path — only `ant apply` creates or updates them.
3. Every custom tool is one file in `app/tools/` with a strict Pydantic input schema, a tenant-scoped handler and a declared risk level; the handler re-checks authorization — the model's request is never trusted as permission.
4. High-risk tools (money, deletion, outbound messages, permission changes) always require a human approval (`tool_confirmation`) before they run.
5. All SQL lives in repositories; every query filters by `workspace_id`.
6. Secrets for external services live in vaults or this backend's env — never in agent prompts, files mounted into the sandbox, or tool results.

## Cross-cutting invariants

- **Config validated at boot**; a missing or invalid key stops the process with the key's name.
- **Response envelope**: success `{ "success": true, "data": …, "meta"?: … }`, error
  `{ "success": false, "error": { "code", "message", "fields"? } }`; streaming endpoints
  use SSE with a final `done` event carrying usage.
- **Tenancy**: every table that holds tenant data has `workspace_id`; every query filters by it.
- **Migrations** forward-only; UUID v7 PKs; `TIMESTAMPTZ`; soft delete where the feature says so.
- **Health**: `/health`, `/health/ready` (dependencies probed; 503 if one is down).
- **Graceful shutdown**: stop accepting requests, finish in-flight streams (with a timeout),
  stop workers, close pools.
- **Docker networking**: in Docker, reach infra by Compose service name, never `localhost`.

## Decisions log

Locked decisions agents must not re-litigate.

- **Managed Agents as the agent engine** — Anthropic hosts the loop and the sandbox; it is in beta, bills session runtime on top of tokens, and keeps session history until deleted. Switching to a self-hosted Messages API loop (tool runner or manual loop) is a developer decision — required for zero data retention or HIPAA, or where Managed Agents is not available on the chosen cloud.
- **Agent configs are files** — `agents/<name>/` + `ant apply`; never `agents.create()` at runtime.
- **Custom tools run in this backend** — business data and actions stay behind our auth and audit.
- **Human approval for high-risk actions** — via `tool_confirmation`, recorded in `approvals`.
- **Own MCP server for app data** — tenant-scoped, read-mostly; write actions stay custom tools with approvals.
