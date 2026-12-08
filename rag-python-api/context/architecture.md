# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `rag-python-api` template; keep it locked. AI behaviour (models, prompts,
untrusted content, evals) is in `context/ai-rules.md`.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Python 3.12 (`python:3.12-slim`)                                  | server runtime |
| Web framework    | FastAPI (ASGI) + uvicorn / gunicorn                               | HTTP API, SSE streaming |
| Database         | PostgreSQL 16 + **pgvector** via async SQLAlchemy 2.0 + asyncpg + `pgvector` | documents, chunks, vectors |
| Full-text search | PostgreSQL `tsvector` + GIN index                                 | keyword half of hybrid search |
| Migrations       | Alembic — forward-only                                            | schema |
| Cache / queue    | Redis 7 (`redis` async) + **arq** workers                         | cache, rate limits, ingestion jobs |
| Object storage   | S3-compatible (`aioboto3`)                                        | uploaded source files |
| Parsing / chunking | LlamaIndex **core only** (`llama-index-core` readers + node parsers), `pypdf`, `python-docx` | load + split documents |
| Embeddings       | `Embedder` interface — adapters: Voyage AI (`voyageai`, default) and Ollama (`/api/embed`); Anthropic has no embeddings API | vectors |
| Reranking        | `Reranker` interface — adapters: Voyage rerank (default) or none | second-stage ranking |
| LLM              | `LLMClient` interface — adapters: Claude via `anthropic` (default) and Ollama via the official `ollama` library; chosen by `LLM_PROVIDER` | answers with citations |
| Local models (optional) | Ollama server (Docker, GPU profile) — only when a provider is set to `ollama` | local inference |
| Validation       | Pydantic v2 + pydantic-settings                                   | input + env |
| Auth             | JWT (`pyjwt`) + workspace API keys (hashed)                        | identity, tenancy |
| Observability    | `structlog` + OpenTelemetry (`opentelemetry-instrumentation-fastapi`) | logs, traces |
| Evals            | Ragas + a golden dataset in `evals/`                               | quality gate |
| Testing          | pytest + pytest-asyncio + httpx `ASGITransport`, `respx` for HTTP mocks | tests |
| Quality          | ruff (lint + format) + mypy (strict)                               | lint / types |

Dependency manager: **uv** (`uv.lock`). Do not mix it with `requirements*.txt`.

## Commands

| Action | Command |
| --- | --- |
| Dev server | `uv run uvicorn app.main:app --reload` |
| Worker (ingestion) | `uv run arq app.workers.settings.WorkerSettings` |
| Lint | `uv run ruff check .` |
| Format check | `uv run ruff format --check .` |
| Typecheck (native gate) | `uv run mypy app` |
| Tests | `uv run pytest --ignore=test/e2e` |
| E2E | `uv run pytest test/e2e` |
| Evals (smoke, ≤ 20 cases) | `uv run python -m evals.run --suite smoke` |
| Evals (full — costs money, ask first) | `uv run python -m evals.run --suite full` |
| Migrate | `uv run alembic upgrade head` |
| New migration | `uv run alembic revision --autogenerate -m "<desc>"` |
| Full dev stack | `docker compose -f docker/compose/docker-compose.dev.yml up` |
| Dev stack with local models | `docker compose -f docker/compose/docker-compose.dev.yml --profile ollama up` |
| Pull a local model | `docker compose exec ollama ollama pull <model:tag>` |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
app/
├── main.py                    ← create_app() + lifespan (pools, workers' clients, OTel)
├── configs/                   ← settings (pydantic-settings), database, redis, storage, llm, embeddings
├── database/                  ← engine/session, base (mixins), migrations/ (Alembic)
├── prompts/                   ← versioned prompt files (answer.md, rewrite.md, …) + loader
├── llm/                       ← client.py (LLMClient interface), anthropic.py, ollama.py, usage.py (cost + spans)
├── retrieval/                 ← embedder.py, reranker.py, hybrid.py (vector + keyword + RRF)
├── workers/                   ← arq settings + ingestion jobs
├── modules/<name>/            ← one package per domain module (see Module shape)
├── routes/__init__.py         ← includes every module router under /api/v1
└── shared/                    ← dependencies (auth, tenant, rate limit), middleware, errors, schemas (envelope), utils
evals/                         ← datasets/*.jsonl, metrics, run.py (Ragas), baselines/
test/                          ← mirrors app/ (see Test structure)
Dockerfile   docker/compose/   docker/environments/
```

### Module shape (every `modules/<name>/`)

```
__init__.py   module.py (APIRouter)   router/   service/   repository/   models/   schemas/   jobs/ (optional)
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
├── configs/  llm/  retrieval/  workers/   ← mirror app/ (settings_spec.py, client_spec.py, hybrid_spec.py, …)
├── database/                  ← migrations_spec.py
├── modules/<name>/            ← mirrors the module: service/, repository/, router/, schemas/, …
├── shared/                    ← mirrors app/shared: dependencies/, middleware/, utils/, …
└── e2e/                       ← app_e2e_spec.py, <module>_e2e_spec.py, migrate_e2e_spec.py
```

Source → spec mapping:

```
app/main.py                                → test/main_spec.py
app/configs/settings.py                    → test/configs/settings_spec.py
app/retrieval/hybrid.py                    → test/retrieval/hybrid_spec.py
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

1. Routers stay thin — validate, authorize, delegate, respond. No business logic, no SQL, no model calls.
2. Model calls go only through `app/llm/client.py`; embeddings and reranking only through `app/retrieval/`. Services never import a provider SDK directly.
3. All SQL lives in repositories; vector and keyword queries live in `app/retrieval/hybrid.py` and always filter by `workspace_id`.
4. No ORM rows to the client — map to response schemas inside the envelope.
5. Modules do not import each other's repositories; shared needs go through services or `shared/`.
6. Ingestion is asynchronous: the upload request stores the file and enqueues a job; it never parses or embeds inline.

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

- **pgvector in Postgres, not a separate vector DB** — one database, transactional with metadata, tenant filters in SQL.
- **Hybrid retrieval** — vector + full-text, fused with reciprocal rank fusion, then reranked.
- **Official Anthropic SDK for generation** — LlamaIndex is used for loading and chunking only.
- **Provider interfaces for generation, embeddings and reranking** — Claude + Voyage are the defaults; Ollama is the local option, chosen by config. Swapping providers changes one adapter and requires its own eval baseline.
- **arq on Redis for jobs** — no Kafka/RabbitMQ in this template; add them only by developer decision.
