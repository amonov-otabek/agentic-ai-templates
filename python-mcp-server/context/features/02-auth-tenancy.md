# Feature 02 — Auth & Tenancy

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Only a signed-in user of a tenant can reach the MCP endpoint: the server acts as an OAuth 2.1 resource server, and every tool gets the user, tenant and scopes from the validated token.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `GET /.well-known/oauth-protected-resource/mcp` returns the Protected Resource Metadata (`resource` = `MCP_RESOURCE_URL`, `authorization_servers` = the configured issuer, `scopes_supported`, `bearer_methods_supported`).
- [ ] Every `/mcp` request is validated before the MCP server sees it: signature against the issuer's JWKS with an algorithm from `AUTH_ALGORITHMS` (asymmetric only, never taken from the token header), `iss`, `aud` = `MCP_RESOURCE_URL` (RFC 8707), and `exp`, `sub` and the tenant claim required (`options={"require": […]}`; `AccessToken.expires_at` always set). One spec case each gets 401 with `WWW-Authenticate: Bearer … resource_metadata="…"`: missing, malformed, expired, wrong issuer, wrong audience, no `exp`, `alg: none`, HS256 signed with the public key, no `sub`, no tenant claim; a token in the query string is never read.
- [ ] `app/auth/identity.py` `current_identity()` is the only place that turns the validated token into `{ user_id, tenant_id, scopes }` and raises when there is none — never a default or partial identity; no tool has a user or tenant parameter, a `tenant_id` sent as an argument changes nothing, and no code path reads identity from arguments, headers or `_meta`.
- [ ] Scopes: a valid token that lacks the server-wide required scope (`AuthSettings.required_scopes`) returns 403 `insufficient_scope` naming the needed scope; a token that lacks a tool's own scope gets the error result `FORBIDDEN` from `respond()` and the backend is not called (the SDK has no per-tool 403 — `context/api-context.md` → Known differences).
- [ ] `app/auth/backend_identity.py` produces the backend credential in the mode chosen at `/setup` (token exchange, or service credential + signed context); a spec proves the client's own token never appears in a backend request; exchanged tokens are not cached unless the developer chose the Redis cache in `context/database.md`.
- [ ] JWKS keys are fetched off the event loop, cached, and refreshed on an unknown key id (rate-limited); an unreachable authorization server gives 401 for new tokens and a `/health/ready` failure, never a pass; the token and its claims never appear in a log line.
- [ ] The result path exists once: `app/shared/result.py` (`ok` / `error` / `preview` → `CallToolResult`, code first), `app/mcp/respond.py` (scope check → backend call → output bound through `app/limits/size.py` and `TOOL_RESULT_MAX_BYTES` → `BackendError` mapped: 401 / 403 → `FORBIDDEN`, 404 → `NOT_FOUND`, other 4xx unchanged, 5xx / timeout → `BACKEND_UNAVAILABLE`) and `app/mcp/middleware.py` (the SDK's masked crash result → `INTERNAL_ERROR`, details only in the log). A spec proves a crashing tool returns `INTERNAL_ERROR` without the exception text and that an error result's text starts with its code.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

Backend identity (token exchange vs. service credential + signed context) is a developer
decision recorded at `/setup` (`context/architecture.md` → Decisions log); until it is decided
this feature's contract cannot be locked. This server never issues tokens. Claim names for
user and tenant are set at `/setup` (`context/api-context.md` → Auth model).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
