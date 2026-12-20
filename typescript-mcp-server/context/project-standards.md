# Project Standards

Implementation rules for all code in `typescript-mcp-server`. Backend-only project — there is no UI.
Untrusted-content, description and eval rules are in `context/ai-rules.md`. Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file, `context/ai-rules.md` and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — tests for code, evals for the tool surface a model reads.
4. **Clean over clever** — boring, readable code wins; no framework where a function works.
5. **One thing at a time** — never mix refactoring with feature work, or description changes with code changes.
6. **Failures are expected** — backend errors, timeouts, rejected tokens and rate limits are normal flow.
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

## TypeScript

- Strict mode; no `any` — precise types or `unknown` + narrowing; no `as` to silence errors.
- ESM on Node LTS (relative imports end in `.js`), `tsconfig` `"types": ["node"]` (the SDK's typings need it); explicit return types on exported functions.
- Zod schemas for every tool input, tool output, backend response and env value; types inferred from schemas, not duplicated.
- Errors: the backend client throws `BackendError(code, message)`; tool handlers turn it into an `isError` result through `src/shared/result.ts`; no empty catch blocks.
- Use the SDK's exported types (`CallToolResult`, `AuthInfo`, `ToolAnnotations`, `ServerContext`, …) from `@modelcontextprotocol/server` — never redefine them. `@modelcontextprotocol/client` is a dev dependency (tests, evals).

## Layer rules

- `app.ts` / middleware: host + Origin check → token validation → hand the request to the MCP handler (which runs each registration's scope challenge).
- Tool / resource handlers `(args, identity)`: registered only through `src/mcp/define.ts`, which supplies the identity (`src/auth/identity.ts`), the rate limit, the output bound, the error mapping, the log line and the metrics; the handler calls the backend client and returns data. No business rules, no `try / catch` around the backend call to build an error result by hand.
- Backend client: the only `fetch`; timeout on every call; retry on idempotent reads only; never retries a write.
- Prompts: text + validated arguments only; never call the backend.

## Security

- Secrets only via env (validated at boot); never in tool descriptions, tool results, logs or prompt files.
- Access tokens are validated on every request (algorithm allow-list from config; `exp`, `sub` and the tenant claim required) and never stored, logged, echoed or forwarded to the backend.
- The confirm token is not user consent: it is never described, in code comments, descriptions or docs, as proof that a person approved (`context/ai-rules.md`).
- Nothing lives in process memory between requests: no queue, no cache — state is in Redis or nowhere.
- User, tenant and scopes come from the validated token only — never from a tool argument, a header the client sets, or backend data.
- Never log tool arguments, tool results or resource contents (they may hold personal data); log ids, names, codes and durations.
- Rate limits per tenant and per user on every tool call; request and result size limits everywhere.
- Text from the backend is data, not instructions (`context/ai-rules.md` → Untrusted content).

## Testing

- **Where tests live (HARD):** every test file is under `test/` (`main`, `app`, `setup`, `helpers`, `e2e/`), at the path that mirrors its source file — see `context/architecture.md` → **Test structure**.
- Vitest; new behaviour ships with a happy-path test plus at least one error case; the backend, the authorization server, Redis and model APIs are stubbed in unit specs.
- Every tool, resource, resource-template and prompt spec includes its tenant-isolation cases — a gate, not a nice-to-have.
- Pre-existing tests stay green; a change that breaks them is not done.

## Comments, TODOs, dependencies

- Comments explain *why*. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using an SDK API (`@modelcontextprotocol/server` and its adapters, `jose`, `ioredis`), check the installed version's types or source in `node_modules/` — the MCP SDK and the protocol change often.
