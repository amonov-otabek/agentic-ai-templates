# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `python-local-llm-api` template; keep it locked. Model behaviour is in
`context/ai-rules.md`.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Python 3.12 (`python:3.12-slim`)                                  | server runtime |
| Web framework    | FastAPI (ASGI) + uvicorn / gunicorn                               | HTTP API, SSE streaming |
| Model server     | **Ollama** (Docker `ollama/ollama`, NVIDIA GPU profile; CPU fallback for dev) | local inference |
| Model client     | official `ollama` Python library (`AsyncClient`)                  | chat, generate, embed, model management |
| Database         | PostgreSQL 16 via async SQLAlchemy 2.0 + asyncpg                   | keys, model registry, usage |
| Migrations       | Alembic — forward-only                                            | schema |
| Cache / limits   | Redis 7 (`redis` async)                                           | rate limits, quotas, queue state |
| Validation       | Pydantic v2 + pydantic-settings                                   | input, env, model output schemas |
| Auth             | workspace API keys (hashed) + JWT (`pyjwt`) for the admin surface  | identity |
| Observability    | `structlog` + OpenTelemetry; GPU metrics via `nvidia-smi` / DCGM exporter | logs, traces, metrics |
| Evals            | golden sets + runner in `evals/`                                   | quality gate |
| Testing          | pytest + pytest-asyncio + httpx `ASGITransport`, `respx` to mock Ollama | tests |
| Quality          | ruff (lint + format) + mypy (strict)                               | lint / types |

Dependency manager: **uv** (`uv.lock`). Do not mix it with `requirements*.txt`.

## Commands

| Action | Command |
| --- | --- |
| Dev server | `uv run uvicorn app.main:app --reload` |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck (native gate) | `uv run mypy app` |
| Tests | `uv run pytest --ignore=test/e2e` |
| E2E (needs a running Ollama with a small model) | `uv run pytest test/e2e` |
| Evals (smoke, ≤ 20 cases) | `uv run python -m evals.run --suite smoke` |
| Evals (full — GPU time, ask first) | `uv run python -m evals.run --suite full` |
| Migrate | `uv run alembic upgrade head` |
| Dev stack (CPU) | `docker compose -f docker/compose/docker-compose.dev.yml up` |
| Dev stack (GPU) | `docker compose -f docker/compose/docker-compose.dev.yml --profile gpu up` |
| Pull a model | `docker compose exec ollama ollama pull <model:tag>` |
| Register a fine-tuned model | `docker compose exec ollama ollama create <name> -f /models/<name>/Modelfile` |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
app/
├── main.py                    ← create_app() + lifespan (pools, Ollama client, limiter, OTel)
├── configs/                   ← settings, database, redis, ollama
├── database/                  ← engine/session, base, migrations/ (Alembic)
├── prompts/                   ← versioned system prompts + loader
├── llm/                       ← client.py (Ollama wrapper), limiter.py (concurrency + queue), usage.py, schemas.py
├── modules/<name>/            ← identity, models, chat, embeddings, compat (OpenAI-compatible), usage
├── routes/__init__.py         ← includes every module router under /api/v1 (+ /v1 for compat)
└── shared/                    ← dependencies (api key, admin, rate limit), middleware, errors, schemas (envelope), utils
evals/                         ← datasets/*.jsonl, run.py, baselines/<model-tag>/
models/                        ← Modelfiles for custom models (GGUF files are NOT in git)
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
├── configs/  llm/             ← mirror app/ (settings_spec.py, client_spec.py, limiter_spec.py, …)
├── database/                  ← migrations_spec.py
├── modules/<name>/            ← mirrors the module: service/, repository/, router/, schemas/, …
├── shared/                    ← mirrors app/shared: dependencies/, providers/, outbox/, i18n/, …
└── e2e/                       ← app_e2e_spec.py, <module>_e2e_spec.py, migrate_e2e_spec.py
```

Source → spec mapping:

```
app/main.py                                → test/main_spec.py
app/llm/limiter.py                         → test/llm/limiter_spec.py
app/modules/chat/service/chat_service.py   → test/modules/chat/service/chat_service_spec.py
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

1. Routers stay thin — validate, authorize, delegate, respond. No business logic, no SQL, no Ollama calls.
2. Ollama is called only through `app/llm/client.py`, and every generation passes through `app/llm/limiter.py`.
3. All SQL lives in repositories.
4. The Ollama port is never exposed publicly; only this API talks to it (internal Docker network).
5. No ORM rows to the client — map to response schemas inside the envelope (the OpenAI-compatible routes return OpenAI's shapes instead, and only there).
6. GGUF weights and model blobs never enter git or the app image; they live in the Ollama volume or object storage.

## Cross-cutting invariants

- **Config validated at boot**; a missing or invalid key stops the process with the key's name.
- **Response envelope** on `/api/v1`: success `{ "success": true, "data": … }`, error
  `{ "success": false, "error": { "code", "message", "fields"? } }`; streams use SSE and end
  with one `done` or `error` event carrying usage.
- **Health**: `/health`, `/health/ready` (Postgres, Redis, Ollama reachable and default model present).
- **Graceful shutdown**: stop accepting requests, let in-flight streams finish (timeout), close pools.
- **Docker networking**: reach `ollama`, `postgres`, `redis` by Compose service name, never `localhost`.

## Decisions log

- **Ollama as the model server** — simple model management and GGUF support; moving to vLLM
  for higher throughput is a developer decision (the `llm/client.py` boundary makes it one adapter).
- **A gateway in front of Ollama** — Ollama has no auth, quotas or usage tracking; this API adds them.
- **One concurrency limiter with a bounded queue** — protects the GPU; overload returns 429, never a pile-up.
- **Pinned model tags + allowlist** — reproducible behaviour and licence control.
- **OpenAI-compatible routes as a compatibility surface only** — for existing clients; our own
  `/api/v1` is the primary contract.
