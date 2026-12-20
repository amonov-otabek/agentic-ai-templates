# Project Standards

Implementation rules for all code in `python-mcp-server`. Server-only project — there is no UI.
AI-specific rules are in `context/ai-rules.md`. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file, `context/ai-rules.md` and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — tests for code, evals for what a model does with the tool surface.
4. **Clean over clever** — boring, readable code wins; no framework where a function works.
5. **One thing at a time** — never mix refactoring with feature work, or description changes with code changes.
6. **Failures are expected** — backend errors, timeouts, rejected tokens, rate limits and invalid confirmations are normal flow.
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

- Python 3.12+, full type hints, `mypy --strict` clean; no `Any` without a comment saying why.
- Async all the way down: no blocking I/O in tool handlers (`asyncio.to_thread` for blocking calls such as the JWKS fetch).
- Pydantic v2 models for every tool input, tool output and backend response; settings via pydantic-settings.
- Absolute imports from the `app` package; no `..` chains.
- Errors: the backend client raises the typed errors in `app/shared/errors.py` (`BackendError(code, message, fields)`); `app/mcp/respond.py` converts them to a coded result built by `app/shared/result.py`. A tool never raises `ToolError` for a coded failure (the SDK would prefix its text). Never bare `except:`; no empty except blocks.

## Layer rules

- Tools / resources: `current_identity()` → `respond(identity, SCOPE, <one backend-client call>)`, which does the scope check, the output bound and the error mapping. Prompts: text + validated arguments only; never call the backend. One module each, one `register()` export.
- Backend client: the only module that does HTTP; returns typed models or raises `BackendError`.
- Auth: the only place that reads token claims; everything else receives an `Identity`.
- Limits and audit: called from the shared middleware, `respond()` and the write-tool path (`app/limits/confirm.py`, `app/audit/audit.py`) — not re-implemented per tool. Redis is touched only by `app/limits/`.

## Security

- Secrets only via env (validated at boot); never in tool results, resources, prompts, logs or error messages.
- Access tokens are validated on every request (algorithm allow-list from config; `exp`, `iss`, `aud`, `sub` and the tenant claim required), never stored, never logged, never forwarded to the backend.
- The confirm token is not user consent: it is never described, in code comments, descriptions or docs, as proof that a person approved (`context/ai-rules.md`).
- Nothing lives in process memory between requests: no queue, no cache — state is in Redis or nowhere.
- User, tenant and scopes come from the token only; a tool argument can never widen what the token allows.
- Never log tool arguments or results that may contain personal data; log ids, tool name, duration, outcome.
- Rate limits per tenant and per user on every tool call; payload and result size limits on every request.

## Testing

- **Where tests live (HARD):** every test file is under `test/` (`main`, `app`, `setup`, `helpers`, `e2e/`), at the path that mirrors its source file — see `context/architecture.md` → **Test structure**.
- pytest; new behaviour ships with a happy-path test plus at least one error case; the backend, the authorization server and Redis are stubbed in unit tests.
- Every tool, resource, resource-template and prompt spec has its tenant-isolation case (`context/architecture.md` → Tenant isolation) — a gate, not a nice-to-have.
- Pre-existing tests stay green; a change that breaks them is not done.

## Comments, TODOs, dependencies

- Comments explain *why*. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using an SDK API (`mcp`, `httpx2`, `jwt`, `redis`), check the installed version's source in `site-packages/` — the MCP SDK changed names between 1.x and 2.x and marks some APIs provisional.
