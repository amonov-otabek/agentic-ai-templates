# Feature 01 — AI Backend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `rag-python-api`
- Contract: not needed (project scaffold — health endpoints only)

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the service: validated config, Postgres with pgvector, Redis + the job worker, object storage, the Anthropic client wrapper with usage tracking, the envelope, health endpoints, OpenTelemetry, and the test + eval harness.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The project installs from the lockfile; `.env.example` lists every key (`DATABASE_URL`, `REDIS_URL`, `S3_*`, `ANTHROPIC_API_KEY`, `LLM_MODEL`, `VOYAGE_API_KEY`, `EMBEDDING_MODEL`, `RERANK_MODEL`, JWT secrets); config validation fails fast on a missing key.
- [ ] `docker compose -f docker/compose/docker-compose.dev.yml up` brings up Postgres (with the `vector` extension), Redis and MinIO on one named network.
- [ ] Migrations create the `vector` extension and the base tables; re-running is a no-op.
- [ ] `app/llm/` defines the `LLMClient` interface with an Anthropic adapter and an Ollama adapter selected by `LLM_PROVIDER`; the Anthropic adapter covers: model from config, streaming helper, refusal + `max_tokens` handling, server-side fallbacks enabled, and one `llm_calls` row + span per call.
- [ ] With `--profile ollama` the stack starts an Ollama container (GPU when available); `/health/ready` probes it only when a provider is set to `ollama`; `.env.example` documents `LLM_PROVIDER`, `EMBEDDING_PROVIDER`, `RERANK_PROVIDER`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_EMBED_MODEL`.
- [ ] `GET /health` and `GET /health/ready` (Postgres, Redis, storage) work; every response uses the envelope; errors carry codes.
- [ ] The ingestion worker starts, picks up a no-op job, and shuts down gracefully.
- [ ] `test/` harness exists per Test structure and passes with no `.env` (Anthropic and Voyage mocked); `evals/` runner exists with an empty smoke suite.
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
