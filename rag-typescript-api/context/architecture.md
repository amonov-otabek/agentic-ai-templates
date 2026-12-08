# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `rag-typescript-api` template; keep it locked. AI behaviour (models, prompts,
untrusted content, evals) is in `context/ai-rules.md`.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Node.js 22 (`node:22-alpine`)                                     | server runtime |
| Language         | TypeScript 5 — strict, ESM                                        | all source |
| Web framework    | **Hono** on `@hono/node-server`, `@hono/zod-openapi`              | HTTP API, SSE streaming, OpenAPI |
| Database         | PostgreSQL 16 + **pgvector** via **Drizzle ORM** (`drizzle-orm/node-postgres`) | documents, chunks, vectors |
| Full-text search | PostgreSQL `tsvector` + GIN index                                 | keyword half of hybrid search |
| Migrations       | `drizzle-kit` — generated SQL, forward-only                        | schema |
| Cache / queue    | Redis 7 (`ioredis`) + **BullMQ** workers                          | cache, rate limits, ingestion jobs |
| Object storage   | S3-compatible (`@aws-sdk/client-s3`)                              | uploaded source files |
| Parsing / chunking | `pdfjs-dist`, `mammoth` (docx), own `chunker.ts` (token-aware, overlap) | load + split documents |
| Embeddings       | `Embedder` interface — adapters: Voyage AI (`voyageai`, default) and Ollama (`/api/embed`); Anthropic has no embeddings API | vectors |
| Reranking        | `Reranker` interface — adapters: Voyage rerank (default) or none | second-stage ranking |
| LLM              | `LLMClient` interface — adapters: Claude via `@anthropic-ai/sdk` (default) and Ollama via the official `ollama` library; chosen by `LLM_PROVIDER` | answers with citations |
| Local models (optional) | Ollama server (Docker, GPU profile) — only when a provider is set to `ollama` | local inference |
| Validation       | Zod                                                               | input + env |
| Auth             | JWT (`jose`) + workspace API keys (hashed)                         | identity, tenancy |
| Observability    | `pino` + OpenTelemetry (`@opentelemetry/sdk-node`)                 | logs, traces |
| Evals            | own runner in `evals/` (golden set + Claude-graded rubric + retrieval metrics) | quality gate |
| Testing          | Vitest, Hono `app.request()`, `testcontainers` (Postgres + pgvector) for e2e | tests |
| Quality          | ESLint 9 + Prettier, `tsc --noEmit`                                | lint / types |

Package manager: **pnpm** (single `pnpm-lock.yaml`).

## Commands

| Action | Command |
| --- | --- |
| Dev server | `pnpm dev` (tsx watch `src/server.ts`) |
| Worker (ingestion) | `pnpm worker` |
| Lint | `pnpm lint` |
| Format check | `pnpm format:check` |
| Typecheck | `pnpm exec tsc --noEmit` |
| Build (native gate) | `pnpm build` |
| Tests | `pnpm test` (vitest run) |
| E2E | `pnpm e2e` (Vitest + testcontainers, `test/e2e`) |
| Evals (smoke, ≤ 20 cases) | `pnpm evals --suite smoke` |
| Evals (full — costs money, ask first) | `pnpm evals --suite full` |
| Migrate | `pnpm db:migrate` |
| New migration | `pnpm db:generate` |
| Full dev stack | `docker compose -f docker/compose/docker-compose.dev.yml up` |
| Dev stack with local models | `docker compose -f docker/compose/docker-compose.dev.yml --profile ollama up` |
| Pull a local model | `docker compose exec ollama ollama pull <model:tag>` |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
src/
├── server.ts                  ← bootstrap: buildApp() + serve + graceful shutdown
├── app.ts                     ← Hono app: middleware, routes under /api/v1, OpenAPI at /api/docs
├── configs/                   ← env (Zod), database (Drizzle), redis, storage, llm, embeddings
├── database/                  ← schema/*.ts (Drizzle tables), migrations/ (drizzle-kit)
├── prompts/                   ← versioned prompt files + loader
├── llm/                       ← client.ts (LLMClient interface), anthropic.ts, ollama.ts, usage.ts (cost + spans)
├── retrieval/                 ← embedder.ts, reranker.ts, hybrid.ts (vector + keyword + RRF), chunker.ts
├── workers/                   ← BullMQ queues + ingestion processors
├── modules/<name>/            ← one folder per domain module (see Module shape)
└── shared/                    ← middleware (auth, tenant, rate limit), errors, response (envelope), utils
evals/                         ← datasets/*.jsonl, metrics.ts, run.ts, baselines/
test/                          ← mirrors src/ (see Test structure)
Dockerfile   docker/compose/   docker/environments/
```

### Module shape (every `modules/<name>/`)

```
<name>.routes.ts (OpenAPI routes)   <name>.service.ts   <name>.repository.ts   <name>.schemas.ts (Zod)   <name>.types.ts   jobs/ (optional)
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── main.spec.ts               ← lifecycle: bootstrap, startup, graceful shutdown
├── app.spec.ts                ← HTTP: root API, envelope, global errors
├── setup.ts                   ← self-contained test env (runner setup file)
├── helpers.ts                 ← fixtures, factories, mocks (no assertions)
├── configs/  llm/  retrieval/  workers/   ← mirror src/ (env.spec.ts, client.spec.ts, hybrid.spec.ts, …)
├── database/                  ← migrate.spec.ts
├── modules/<name>-module/     ← mirrors the module: services/, repositories/, controllers/, validators/, …
├── shared/                    ← mirrors src/shared: middleware/, errors/, utils/, …
└── e2e/                       ← app.e2e-spec.ts, <module>.e2e-spec.ts, migrate.e2e-spec.ts
```

Source → spec mapping:

```
src/server.ts                                      → test/main.spec.ts (lifecycle)
src/configs/env.ts                                 → test/configs/env.spec.ts
src/retrieval/hybrid.ts                            → test/retrieval/hybrid.spec.ts
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main.spec.ts` covers lifecycle only: bootstrap, startup, graceful shutdown. (The entry file is `src/server.ts`; its spec is still named `main.spec.ts`.) `app.spec.ts` covers HTTP-level behavior only: root API, health, response envelope, global error handling, not-found. Drive the app with Hono's `app.request()` against `buildApp()`. `setup.ts` makes the suite self-contained: test env defaults (`NODE_ENV=test`, 32-char secrets, test DB/Redis URLs), global mocks for external providers, and global before/after hooks — no developer `.env` file is ever required to run tests. `helpers.ts` holds shared fixtures, factories, request builders and mocks — no assertions. Besides these four, the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `.spec.ts` suffix (`*.test.ts` is not used).
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/` (Vitest + testcontainers), named `<area>.e2e-spec.ts`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (route/bridge mocks, launch fixtures).
8. **Runner config follows the folder.** Unit runner: include `test/**/*.spec.ts`, exclude `test/e2e/**`, load `test/setup.ts` as its setup file. E2E runner: `test/e2e/**/*.e2e-spec.ts`. Coverage measures `src/`. Vitest: `include`/`setupFiles` in `vitest.config.ts`; a separate Vitest project for `test/e2e/**`. If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder or `*.test.ts` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. Route handlers stay thin — validate, authorize, delegate, respond. No business logic, no SQL, no model calls.
2. Model calls go only through `src/llm/client.ts`; embeddings and reranking only through `src/retrieval/`. Services never import a provider SDK directly.
3. All SQL lives in repositories; vector and keyword queries live in `src/retrieval/hybrid.ts` and always filter by `workspaceId`.
4. No raw rows to the client — map to response schemas inside the envelope.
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
- **Official `@anthropic-ai/sdk` for generation** — no Vercel AI SDK or other wrapper; first-party features (citations, caching, fallbacks) land there first.
- **Provider interfaces for generation, embeddings and reranking** — Claude + Voyage are the defaults; Ollama is the local option, chosen by config. Swapping providers changes one adapter and requires its own eval baseline.
- **BullMQ on Redis for jobs** — no Kafka/RabbitMQ in this template; add them only by developer decision.
