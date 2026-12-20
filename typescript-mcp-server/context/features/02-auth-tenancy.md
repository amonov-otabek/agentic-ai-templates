# Feature 02 — Authorization & Tenancy

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

The server is an OAuth 2.1 resource server: it publishes Protected Resource Metadata, accepts only access tokens issued for it, and gives every tool a trusted identity (user, tenant, scopes) that comes from the token alone. Calls to the backend carry that identity the way the developer decided.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `GET /.well-known/oauth-protected-resource/mcp` returns the Protected Resource Metadata (RFC 9728): `resource` = `MCP_RESOURCE_URL`, `authorization_servers` = the configured issuer, `scopes_supported` = the registry's scopes.
- [ ] Every `/mcp` request is validated before the MCP server sees it: signature against the issuer's JWKS (`jose`) with an algorithm from `AUTH_ALGORITHMS` (asymmetric only, never taken from the token header), `iss`, `aud` = `MCP_RESOURCE_URL` (RFC 8707), and `exp`, `sub` and the tenant claim required. One spec case each gets 401 with `WWW-Authenticate: Bearer … resource_metadata="…"`: missing, malformed, expired, wrong issuer, wrong audience, no `exp`, `alg: none`, HS256 signed with the public key, no `sub`, no tenant claim; a token in the query string is never read.
- [ ] `src/auth/verifier.ts` puts user and tenant in `AuthInfo.extra`; `src/auth/identity.ts` is the only place that turns `ctx.http?.authInfo` into `{ userId, tenantId, scopes }` and throws when it is missing — never a default or partial identity; no tool schema has a user or tenant field, and a `tenantId` sent as an argument changes nothing.
- [ ] Every registration declares its scope with `scopeChallenge: requireScopes(…)`; a `tools/call` whose tool needs a scope the token lacks is answered 403 with `WWW-Authenticate: Bearer error="insufficient_scope", scope="…", resource_metadata="…"`, and the backend is not called.
- [ ] The backend client attaches the backend identity chosen at `/setup` (`context/architecture.md` → Decisions log: token exchange or service credential + signed context); the client's own access token is never forwarded to the backend — a spec proves the outgoing request does not contain it; exchanged tokens are not cached unless the developer chose the Redis cache in `context/database.md`.
- [ ] JWKS keys are cached and re-fetched on an unknown `kid` (rate-limited); an unreachable authorization server gives 401 for new tokens and a `/health/ready` failure, never a pass.
- [ ] `src/mcp/define.ts` (`defineTool` / `defineResource` / `definePrompt`) is the only caller of `server.register*`: it supplies the identity, bounds the output through `src/limits/output.ts` (`TOOL_RESULT_MAX_BYTES`), maps `BackendError` to the coded results of `context/api-context.md` (401 / 403 → `FORBIDDEN`, 404 → `NOT_FOUND`, other 4xx unchanged, 5xx / timeout → `BACKEND_UNAVAILABLE`) and turns any other exception into `INTERNAL_ERROR` with the details only in the log; every result is built by `src/shared/result.ts`. A spec proves a throwing handler returns `INTERNAL_ERROR` without the exception text, and a lint rule or spec fails on `register*` used elsewhere.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 02` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

The server is not an authorization server: no login, no token endpoint, no client registration.
Claim names for user and tenant are set at `/setup` (`context/api-context.md` → Auth model).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
