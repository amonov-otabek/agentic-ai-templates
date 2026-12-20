# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the `typescript-mcp-server` template; keep it locked. Untrusted content, tool
descriptions and evals are in `context/ai-rules.md`.

**Contract kind: MCP server.** The contract of a feature is its tool surface (`### Tools`,
`### Resources`, `### Prompts`), not HTTP endpoints — `AGENTS.md` → Contract.

This service is a thin layer: tools, resources and prompts in front of an EXISTING product
backend (an HTTP API that answers in the kit's envelope). It owns no business data.

## Stack

| Layer | Technology | Role |
| ----- | ---------- | ---- |
| Runtime          | Node.js — active LTS (22 or newer; version pinned in `.nvmrc` and the Dockerfile at `/setup`) | server runtime |
| Language         | TypeScript — strict, ESM (`module` / `moduleResolution`: `NodeNext`), a version the installed `typescript-eslint` supports | all source |
| MCP              | Official MCP TypeScript SDK, **v2 line**: `@modelcontextprotocol/server` — `McpServer` (`registerTool` / `registerResource` / `registerPrompt`), `createMcpHandler`, `requireScopes`; protocol revision `2026-07-28` | protocol, tools, resources, prompts |
| Web framework    | **Express 5** with the SDK's adapters: `@modelcontextprotocol/express` (`requireBearerAuth`, `mcpAuthMetadataRouter`, `hostHeaderValidation`, `originValidation`) and `@modelcontextprotocol/node` (`toNodeHandler`) | HTTP: `/mcp`, metadata, health |
| Transport        | Streamable HTTP only, **stateless**: `createMcpHandler(factory)` builds a fresh server per request; the protocol has no sessions | remote access, horizontal scale |
| Auth             | OAuth 2.1 **resource server**: `jose` (`jwtVerify` + `createRemoteJWKSet`) behind the SDK's `OAuthTokenVerifier` + `requireBearerAuth` — algorithm allow-list from config, `exp` / `sub` / tenant claim required; Protected Resource Metadata (RFC 9728) via `mcpAuthMetadataRouter` | identity, tenancy, scopes |
| Backend client   | Node's built-in `fetch` + Zod-parsed responses — one module, `src/backend/` | the only way to the product backend |
| Validation       | Zod (the version range the SDK accepts)                           | tool input / output schemas, env, backend responses |
| State            | Redis (`ioredis`) — rate-limit counters, confirmation tokens with their stored results (the idempotency record), the pending-audit list. **No relational database** | `context/database.md` |
| Observability    | `pino` structured logs; `prom-client` metrics on a separate listener (`METRICS_PORT`) | logs, metrics |
| Evals            | own runner in `evals/` (tool-selection accuracy; model through its API, model id TBD at `/setup`) | quality gate |
| Testing          | Vitest; `@modelcontextprotocol/client` (`Client`, `StreamableHTTPClientTransport`) — in process against the handler's `fetch` for tool specs, over a real port for e2e; `ioredis-mock` as the Redis double (unit and e2e); `@vitest/coverage-v8` | tests |
| Quality          | ESLint (flat config) + `typescript-eslint`, Prettier, `tsc --noEmit`; `tsx` runs the dev server and the eval runner | lint / types |

Versions: latest stable of each, pinned by the lockfile at `/setup`. Package manager:
**pnpm** (single `pnpm-lock.yaml`).

## Commands

| Action | Command |
| --- | --- |
| Install | `pnpm install --frozen-lockfile` |
| Dev server | `pnpm dev` (`tsx watch src/main.ts`) |
| Start (built) | `pnpm start` (`node dist/main.js`) |
| Lint | `pnpm lint` (`eslint .`) |
| Format check | `pnpm format:check` (`prettier --check .`) |
| Typecheck | `pnpm exec tsc --noEmit` |
| Build (native gate) | `pnpm build` (`tsc -p tsconfig.build.json` — `src/` only; `test/` and `evals/` are type-checked by `tsc --noEmit`) |
| Tests | `pnpm test` (`vitest run --project unit`) |
| E2E | `pnpm e2e` (`vitest run --project e2e`) |
| Coverage | `pnpm coverage` (`vitest run --project unit --coverage`, provider `v8`) |
| Evals (smoke, ≤ 20 cases) | `pnpm evals --suite smoke` (`tsx evals/run.ts`) |
| Evals (full — costs money, ask first) | `pnpm evals --suite full` |
| Tool-surface check (no model call, no cost — the only eval step CI runs) | `pnpm evals --check-surface` |
| Manual check (MCP Inspector) | `npx @modelcontextprotocol/inspector` — then connect to `http://localhost:<PORT>/mcp` with a bearer token |
| Full dev stack | `docker compose -f docker/compose/docker-compose.dev.yml up` |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
src/
├── main.ts                    ← bootstrap: loadEnv() + buildApp() + listen on `PORT` + metrics listener on `METRICS_PORT` + graceful shutdown
├── app.ts                     ← buildApp(): Express app — host / Origin checks, health, metadata, auth, `/mcp` → toNodeHandler(createMcpHandler(…))
├── config/                    ← env.ts (Zod), redis.ts, logger.ts, metrics.ts (prom-client registry + the `METRICS_PORT` listener)
├── auth/                      ← verifier.ts (jose → OAuthTokenVerifier; rejects a token without `exp`, `sub` or the tenant claim), metadata.ts, identity.ts, scopes.ts (scope names)
├── mcp/
│   ├── server.ts              ← buildMcpServer(deps): registers every tool, resource and prompt in a fixed order
│   ├── define.ts              ← defineTool / defineResource / definePrompt — the ONLY callers of `server.register*`: identity → rate limit → handler → output bound → error mapping → log line + metrics
│   ├── tools/read/            ← one file per read tool (`list-customers.ts` → tool `list_customers`)
│   ├── tools/write/           ← one file per write tool (preview → confirm, audit)
│   ├── resources/             ← one file per resource or resource template
│   └── prompts/               ← one file per prompt (versioned text)
├── backend/                   ← client.ts (fetch, timeout, retry, envelope → BackendError, cursor ↔ backend page), identity.ts (backend-call identity), schemas/
├── limits/                    ← rate-limit.ts, output.ts (result size bound), confirm.ts (confirmation tokens = idempotency records: pending → executing → done), audit-queue.ts (the Redis pending-audit list)
├── audit/                     ← audit.ts (entry → backend audit endpoint before the result is returned + log line; on failure: error log + pending list; the drain loop)
└── shared/                    ← middleware/ (request-id), errors.ts, result.ts (tool result helpers), envelope.ts
evals/                         ← datasets/*.jsonl, run.ts, surface.ts (tool-surface hash), baselines/
test/                          ← mirrors src/ (see Test structure)
Dockerfile   docker/compose/   docker/environments/
```

### Feature shape (one tool, resource or prompt = one file)

```
src/mcp/tools/read/<tool-name>.ts     exports register<ToolName>(server, deps), which calls defineTool(server, deps, { name, title,
                                      description, inputSchema / outputSchema (z.object, every field .describe()d), annotations,
                                      scopeChallenge: requireScopes(…), handler (args, identity) }) — never server.registerTool itself
src/mcp/tools/write/<tool-name>.ts    the same + confirmation (limits/confirm.ts) + audit (audit/audit.ts)
src/mcp/resources/<name>.ts           exports register<Name>(server, deps) → defineResource(…)
src/mcp/prompts/<name>.ts             exports register<Name>(server) → definePrompt(…) — no deps: a prompt never calls the backend
src/backend/schemas/<object>.ts       Zod schemas of the backend objects the tools return
```

File name = tool name in kebab-case; tool name = `snake_case` verb_object (`list_orders`).
Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── main.spec.ts               ← lifecycle: bootstrap, startup, graceful shutdown
├── app.spec.ts                ← HTTP: health, envelope, metadata, 401 / 403 / 405 / 413, host + Origin checks
├── setup.ts                   ← self-contained test env (runner setup file)
├── helpers.ts                 ← fixtures, factories, mocks (no assertions)
├── config/  auth/  backend/  limits/  audit/   ← mirror src/ (env.spec.ts, verifier.spec.ts, client.spec.ts, …)
├── mcp/                       ← server.spec.ts, tools/read/, tools/write/, resources/, prompts/ — one spec per file
├── shared/                    ← mirrors src/shared: middleware/, errors.spec.ts, …
└── e2e/                       ← app.e2e-spec.ts, <area>.e2e-spec.ts
```

Source → spec mapping:

```
src/main.ts                                        → test/main.spec.ts (lifecycle)
src/config/env.ts                                  → test/config/env.spec.ts
src/mcp/tools/read/list-orders.ts                  → test/mcp/tools/read/list-orders.spec.ts
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main.spec.ts` covers lifecycle only: bootstrap, startup, graceful shutdown. `app.spec.ts` covers HTTP-level behavior only: health, response envelope, Protected Resource Metadata, token rejection (401 + `WWW-Authenticate`), 405 / 413, host and Origin checks, not-found. Drive the app by `buildApp()` listening on port 0 and Node's `fetch`. `setup.ts` makes the suite self-contained: test env defaults (`NODE_ENV=test`, test issuer / resource / backend URLs), `ioredis-mock` in place of Redis and global mocks for external services, and global before/after hooks — no developer `.env` file is ever required to run tests. `helpers.ts` holds shared fixtures and factories — a local key pair + JWKS and a token signer, an identity factory, the in-process client connector, the stubbed backend — no assertions. Besides these four, the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `.spec.ts` suffix (`*.test.ts` is not used).
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change. The spec of a tool, resource or resource template always contains its tenant-isolation cases (a tenant A identity can never read or change tenant B, and the stubbed backend records no call scoped to tenant B); the spec of a prompt proves it returns the same messages for a tenant A and a tenant B identity and makes no backend call. A tool, resource, template or prompt without them fails gate 4.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/`, named `<area>.e2e-spec.ts`: they boot the HTTP server on a free port and talk to it with the SDK `Client` (`versionNegotiation: { mode: { pin: '2026-07-28' } }`) over `StreamableHTTPClientTransport`, against the stubbed backend and locally signed tokens. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (backend stub routes, launch fixtures).
8. **Runner config follows the folder.** `vitest.config.ts` defines two projects under `test.projects`: `unit` — include `test/**/*.spec.ts`, exclude `test/e2e/**`, `setupFiles: ['test/setup.ts']`; `e2e` — include `test/e2e/**/*.e2e-spec.ts`, the same `setupFiles: ['test/setup.ts']` (env defaults and the Redis double — e2e needs no running Redis). Coverage measures `src/`. If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder or `*.test.ts` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

Tool-level specs run in process, with no socket: the helper wraps the server factory in
`createMcpHandler(factory, { legacy: 'reject' })` and connects an SDK `Client` (pinned to
`2026-07-28`) through `StreamableHTTPClientTransport` with its `fetch` option set to
`(input, init) => handler.fetch(new Request(input, init), { authInfo })`. The identity is
injected there, never by a tool argument. (`InMemoryTransport` + `server.connect()` speaks only
the 2025 handshake, so it is not the default for specs.)

## Boundary rules (HARD)

1. Tool, resource and prompt handlers stay thin — they receive the identity from `src/mcp/define.ts`, call the backend client and return data. Identity, rate limit, output bound, error mapping (`BackendError` → coded result, anything else → `INTERNAL_ERROR`), the log line and the metrics happen once, in `define.ts`; `server.registerTool` / `registerResource` / `registerPrompt` are called nowhere else. No business rules: those live in the backend.
2. The backend is reached only through `src/backend/client.ts`. No `fetch`, no HTTP library and no backend URL anywhere else.
3. User id, tenant id and scopes come only from `src/auth/identity.ts`, which reads `ctx.http?.authInfo` (the validated token) and throws when it is missing — it never returns a default or partial identity. The verifier has already rejected (401) a token without `sub` or the tenant claim. No tool, resource or prompt schema has a user or tenant field.
4. The client's access token never leaves `src/auth/`: it is not forwarded to the backend, not logged, not returned. The backend identity is built in `src/backend/identity.ts`.
5. Write tools go through `src/limits/confirm.ts` (confirmation + idempotency) and `src/audit/audit.ts`; a write tool file that calls the backend without both fails review.
6. Text that comes from the backend is data: it appears only in tool results and resource contents — never in a tool / resource / prompt name, title, description or schema (`context/ai-rules.md`).
7. `src/mcp/` does not import Express; `src/app.ts` does not import a tool. They meet in `buildMcpServer()`, the factory given to `createMcpHandler`.
8. Redis is reached only through `src/limits/` (and `src/config/redis.ts`); no other state is kept between requests — no module-level caches of tenant data, no in-memory queue. The one exception is named in `context/database.md`: the backend-token cache, and only if the developer chose it at `/setup`.

## Cross-cutting invariants

- **Config validated at boot**; a missing or invalid key stops the process with the key's name.
- **Stateless**: `createMcpHandler` calls `buildMcpServer()` for every request and holds
  nothing between requests; `GET` / `DELETE /mcp` answer 405; no `Mcp-Session-Id` exists.
  Nothing depends on a previous request, so any instance can serve any request.
- **Response envelope** on the plain HTTP endpoints this server owns (health): success
  `{ "success": true, "data": …, "meta"?: … }`, error
  `{ "success": false, "error": { "code", "message", "fields"? } }`. `/mcp` speaks JSON-RPC as
  the protocol defines; OAuth errors on `/mcp` use the RFC 6750 shape the SDK emits. The
  backend's envelope is parsed in one place and mapped to tool results (`context/api-context.md`).
- **Tool errors are results, not exceptions**: `isError: true` with the code; an unexpected
  exception is logged with the request id and returned as `INTERNAL_ERROR` without details.
- **Tenancy**: every backend call carries the tenant from the token; every Redis key that
  holds user or tenant state starts `mcp:<tenantId>:` (`context/database.md`).
- **Deterministic lists**: tools, resources and prompts are registered in a fixed order and do
  not vary per user; what a user may *call* is decided by scopes at call time.
- **Transport security**: `hostHeaderValidation(ALLOWED_HOSTS)` and
  `originValidation(ALLOWED_ORIGINS)` (both lists of hostnames) run first — a wrong `Host`, or a
  present `Origin` whose host is not allowed, gets 403; request body size limited
  (`maxRequestBodySize` = `MCP_MAX_BODY_BYTES`, 413); HTTPS is terminated in front of the service in every non-local
  environment.
- **Scopes**: every tool, resource and prompt registration carries `scopeChallenge:
  requireScopes(…)`; the SDK answers a missing scope with HTTP 403 `insufficient_scope` before
  the handler runs.
- **Health**: `/health`, `/health/ready` (Redis, the backend and the authorization server's JWKS probed; 503 if one is down).
- **Metrics**: served only on `METRICS_PORT`, a separate listener that the ingress and the compose port mapping do not publish; `GET /metrics` on `PORT` is 404.
- **Graceful shutdown**: stop accepting requests, finish in-flight calls (with a timeout),
  stop the audit drain loop, close Redis. Nothing is lost by stopping: undelivered audit
  entries are in Redis, not in memory.
- **Redis down**: write tools fail closed (`BACKEND_UNAVAILABLE`, nothing changed); read tools
  keep working without rate limiting. Default — changeable at `/setup`.
- **Docker networking**: in Docker, reach infra by Compose service name, never `localhost`.

## Decisions log

Locked decisions agents must not re-litigate.

- **Resource server only** — this service validates tokens; it never issues them, never shows
  a login page and never registers clients. The authorization server is the product's.
- **Stateless Streamable HTTP, no stdio** — one remote endpoint, horizontally scalable.
  Revision `2026-07-28` has no protocol sessions, no standalone GET stream and no resumability.
  A stdio entry point is a developer decision.
- **Clients of the 2025 revisions** — `createMcpHandler`'s `legacy` option: `'stateless'`
  (the SDK default: the same factory also answers 2025-era clients, statelessly) or `'reject'`
  (2026-07-28 only; a 2025 `initialize` gets the unsupported-protocol-version error). Developer
  decision at `/setup`: **TBD** — (A, recommended) `'stateless'` while assistants in use still
  speak a 2025 revision; (B) `'reject'`.
- **Confirmation by `preview` → `confirmToken`, always** — works with every client and both
  eras. The token guarantees a second, argument-bound call and exactly-once execution — not
  that a human saw the preview: the token is returned to the model, which can send it back
  itself. Whether a person approves depends on the client's tool-approval UI
  (`context/ai-rules.md` → Untrusted content). The protocol's input-required flow is an
  optional add-on the developer decides per tool at `/contract`.
  Server-initiated elicitation no longer exists in `2026-07-28` (`ctx.mcpReq.elicitInput`
  throws there); its replacement is the multi-round-trip result: a handler returns
  `inputRequired({ inputRequests: { … inputRequired.elicit(…) } })` and reads the answer with
  `acceptedContent(ctx.mcpReq.inputResponses, key, schema)` on the retried call. That works
  statelessly, but only with a client that declares the elicitation capability — otherwise the
  call fails. Adding it on top of the token flow is a developer decision; `requestState`, if
  used, must be integrity-protected (HMAC) because it comes back from the client.
- **No token passthrough** — the MCP specification forbids sending the client's token to an
  upstream API. How the backend is called as the user is a developer decision recorded at
  `/setup`: **TBD** — (A, recommended) OAuth token exchange (RFC 8693) for a backend-audience
  token; (B) a service credential plus a signed user / tenant context, on a private network
  only, with the backend verifying the signature. Until it is decided, FEAT-02 cannot be locked.
  Caching exchanged tokens (option A) is a second decision, default **no cache** (exchange per
  request): a cache is allowed only as the Redis key in `context/database.md`, never in memory.
- **Backend idempotency key** — TBD at `/setup`: does the backend accept an idempotency key on
  writes, and under which header? The confirm token is sent as that key. If the backend does not
  honour one, a repeat after an unknown outcome is never re-sent (`context/api-rules.md` →
  Write tools).
- **Audit delivery** — the entry is sent before the tool result is returned; a failed delivery
  is logged at `error` and parked in Redis for the drain loop, and by default does **not** fail
  the tool call (changeable at `/setup`: fail the call instead). No in-memory queue.
- **Express with the SDK's own adapter** — bearer auth, metadata router, host and Origin
  validation and the scope challenge are used as shipped, not re-implemented.
- **v2 SDK line chosen; v1 (`@modelcontextprotocol/sdk`) is not used.** Packages:
  `@modelcontextprotocol/server`, `@modelcontextprotocol/express`, `@modelcontextprotocol/node`,
  and `@modelcontextprotocol/client` (tests and evals only). Sibling to the `python-mcp-server`
  template, which targets the same revision.
- **Not used, because `2026-07-28` deprecates or removes them:** sampling, roots, protocol
  logging (`ctx.mcpReq.log`), sessions, resumability. Logs go to pino.
- **No database** — Redis for short-lived state only; business data and the audit trail live in
  the backend.
