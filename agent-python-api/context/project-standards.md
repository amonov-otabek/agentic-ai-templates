# Project Standards

Implementation rules for all code in `agent-python-api`. Backend-only project — UI rules do not apply.
AI-specific rules are in `context/ai-rules.md`. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file, `context/ai-rules.md` and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — tests for code, evals for model behaviour.
4. **Clean over clever** — boring, readable code wins; no framework where a function works.
5. **One thing at a time** — never mix refactoring with feature work, or prompt changes with code changes.
6. **Failures are expected** — model refusals, timeouts and rate limits are normal flow.
7. **Fix root causes** — never patch symptoms or wrap broken code.

## Write the smallest complete change

Adapted from Ponytail by DietrichGebert (MIT) — https://github.com/DietrichGebert/ponytail.

Before writing, list every place the change must reach (callers, tests, fixtures, config,
exports). Then take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for — and name
   what you skipped in one line.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. The standard library or a platform feature? Use it — unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works — no wrapper, abstraction, config or "for later"
   code nobody asked for. Deleting beats adding.

Be lazy about the solution, never about the change itself. **Never cut:** validation at trust
boundaries, error handling that prevents data loss, security, accessibility, tests for
non-trivial logic, anything the developer asked for.

A known limit taken on purpose gets one comment where it lives:
`shortcut: <the limit>, <when to upgrade>` (e.g. `// shortcut: no rate limit, add before public
launch`). `kit_check.py --debt` lists them all.

## Python

- Python 3.12, full type hints, `mypy --strict` clean; no `Any` without a comment saying why.
- Async all the way down: no blocking I/O in request handlers or workers (`asyncio.to_thread` for CPU-bound parsing).
- Pydantic v2 models for every input, output and tool schema; settings via pydantic-settings.
- Absolute imports from the `app` package; no `..` chains.
- Errors: raise `AppError(code, status, message)`; never bare `except:`; no empty except blocks.

## Layered module rules

- Routers / route handlers: validate → authorize → call a service → envelope response.
- Services: business logic; call `llm/`, `retrieval/`, `sessions/`, `tools/` through their public functions only.
- Repositories: all SQL, always filtered by `workspace_id`.

## Security

- Secrets only via env (validated at boot); never in prompts, logs, tool results or agent files.
- Passwords Argon2id; API keys stored hashed and shown once.
- Never log prompts, retrieved text or tool inputs that may contain PII in production; log ids and token counts.
- Rate limits per workspace on every model-backed endpoint.

## Testing

- **Where tests live (HARD):** every test file is under `test/` (`main`, `app`, `setup`, `helpers`, `e2e/`), at the path that mirrors its source file — see `context/architecture.md` → **Test structure**.
- pytest; new behaviour ships with a happy-path test plus at least one error case; model and embedding APIs are mocked in unit tests.
- Pre-existing tests stay green; a change that breaks them is not done.

## Comments, TODOs, dependencies

- Comments explain *why*. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using an SDK API (Anthropic, Voyage, MCP, pgvector), check the installed version's docs or source — these APIs change often.
