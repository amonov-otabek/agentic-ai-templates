# Feature 01 — Local LLM Backend Setup

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `python-local-llm-api`
- Contract: not needed (project scaffold — health endpoints only)

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the gateway: validated config, Postgres, Redis, an Ollama container (CPU for dev, GPU profile for real use), the Ollama client wrapper with the concurrency limiter, envelope, health, tracing, and the test + eval harness.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The project installs from the lockfile; `.env.example` lists every key (`DATABASE_URL`, `REDIS_URL`, `OLLAMA_BASE_URL`, `DEFAULT_CHAT_MODEL`, `DEFAULT_EMBED_MODEL`, `MAX_CONCURRENT_GENERATIONS`, JWT secret); config validation fails fast.
- [ ] `docker compose … up` starts Postgres, Redis and Ollama on one internal network; `--profile gpu` passes the NVIDIA GPU through; the Ollama port is not published outside the network.
- [ ] `app/llm/client.py` wraps `ollama.AsyncClient` (chat, generate, embed, list, show, pull) with timeouts and typed errors; `app/llm/limiter.py` enforces the concurrency limit with a bounded queue.
- [ ] `GET /health` and `GET /health/ready` (Postgres, Redis, Ollama reachable, default model present) work; every response uses the envelope.
- [ ] `test/` harness exists per Test structure and passes with no `.env` and no running Ollama (mocked); `evals/` runner exists with an empty smoke suite.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
