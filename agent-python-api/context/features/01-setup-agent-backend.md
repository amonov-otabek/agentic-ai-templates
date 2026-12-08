# Feature 01 — Agent Backend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `agent-python-api`
- Contract: not needed (project scaffold — health endpoints only)

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the backend that drives Managed Agents: validated config, Postgres, Redis, the Anthropic client, the `agents/` config folder synced with `ant apply`, envelope, health, tracing, and the test + eval harness.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The project installs from the lockfile; `.env.example` lists every key (`DATABASE_URL`, `REDIS_URL`, `ANTHROPIC_API_KEY`, JWT secrets); local development documents `ant auth login`.
- [ ] `agents/assistant/agent.md` + `environment.yaml` define a first agent (model `claude-opus-5-5`, system prompt, no tools yet); `ant apply` creates it and writes `claude-lock.json`, which is committed.
- [ ] `app/agents/registry.py` resolves an agent name to its ID and version from `claude-lock.json`; the app never creates agents at runtime.
- [ ] `GET /health` and `GET /health/ready` (Postgres, Redis, Anthropic API reachable) work; every response uses the envelope.
- [ ] `test/` harness exists per Test structure and passes with no `.env` (Anthropic API mocked); `evals/` runner exists with an empty smoke suite.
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
