# API Context — MCP Surface

Machine-readable contract: the transport, the auth model, error mapping, shared conventions,
and the living tool / resource / prompt registry. `context/api-rules.md` says how to build
tools; this file IS the contract. Keep it consistent with `context/architecture.md`.

## Transport

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/mcp` | bearer token | MCP over Streamable HTTP (JSON-RPC), revision `2026-07-28`, stateless — no `Mcp-Session-Id` |
| `GET`, `DELETE` | `/mcp` | bearer token | 405 `Allow: POST` (no standalone stream, no session to end) |
| `GET` | `/.well-known/oauth-protected-resource/mcp` | public | Protected Resource Metadata (RFC 9728) |
| `GET` | `/.well-known/oauth-authorization-server` | public | read-only copy of the authorization server's metadata — `mcpAuthMetadataRouter` always serves it next to the document above (loaded from the issuer at boot; the issuer must be HTTPS outside localhost). SDK-given; see Known differences |
| `GET` | `/health`, `/health/ready` | public | liveness / readiness (envelope); readiness probes Redis, the backend and the JWKS URL |
| `GET` | `/metrics` on `METRICS_PORT` only | not published | Prometheus metrics — a separate listener; the same path on `PORT` is 404 |

- Every request is independent: `createMcpHandler(buildMcpServer)` builds a fresh `McpServer`
  per request; Express reaches it through `toNodeHandler(handler)`. Each request carries its
  protocol version and client capabilities itself (`MCP-Protocol-Version`, `Mcp-Method`,
  `Mcp-Name` headers and `_meta`); there is no `initialize` handshake. `server/discover` is
  answered by the SDK.
- Clients of the 2025 revisions: served statelessly from the same factory or rejected —
  `MCP_LEGACY_CLIENTS` = `stateless` | `reject`, TBD at `/setup`
  (`context/architecture.md` → Decisions log).
- Before anything else: `Host` must be in `ALLOWED_HOSTS` (403); an `Origin` header, when
  present, must have a host in `ALLOWED_ORIGINS` (403); the body is at most
  `MCP_MAX_BODY_BYTES` (413).
- Results carry `resultType: "complete"` and the SDK's cache fields. Cache hints stay at the
  SDK default (`ttlMs: 0`, `cacheScope: "private"`): nothing this server returns may be cached
  by a shared intermediary.
- No server-initiated requests, no sampling, no `subscriptions/listen` use, no list-changed
  notifications, no resumability.

## Config keys (the same names in the Python sibling)

`PORT`, `METRICS_PORT`, `MCP_RESOURCE_URL`, `AUTH_ISSUER`, `AUTH_JWKS_URL`, `AUTH_ALGORITHMS`
(allow-list, asymmetric only, e.g. `RS256,ES256`), `AUTH_TENANT_CLAIM`, `BACKEND_BASE_URL`,
`REDIS_URL`, `ALLOWED_HOSTS`, `ALLOWED_ORIGINS`, `MCP_LEGACY_CLIENTS` (`stateless` | `reject`),
`MCP_MAX_BODY_BYTES`, `TOOL_RESULT_MAX_BYTES`, `LOG_LEVEL`; eval runner only: `EVAL_MODEL`,
`EVAL_MODEL_ALT`. Rate-limit, TTL and backend-identity keys are added by the feature that
needs them and listed in `.env.example`.

## Known differences from the Python sibling (SDK-given — everything else is the same design)

1. **Per-tool scope.** Here a `tools/call` whose tool needs a scope the token lacks is answered
   with HTTP 403 `insufficient_scope` (`scopeChallenge: requireScopes(…)`), so a client can
   step up. The Python SDK can answer 403 only for the server-wide required scopes
   (`AuthSettings.required_scopes`); a missing per-tool scope is an `isError` result with code
   `FORBIDDEN` there.
2. **Authorization-server metadata copy.** `mcpAuthMetadataRouter` also serves
   `/.well-known/oauth-authorization-server`; the Python SDK serves only the Protected Resource
   Metadata. Clients need only the latter.
3. **`Host` not allowed.** 403 here; the Python SDK answers 421.

## Response envelope (the plain HTTP endpoints this server owns, and the backend)

Defined once in `src/shared/envelope.ts` (Zod schemas); used to answer the health endpoints
and to parse every backend response.

```
success:   { "success": true,  "data": <T>, "meta"?: { "page", "limit", "total", "totalPages" } }
error:     { "success": false, "error": { "code": "<CODE>", "message": "<localized>", "fields"?: { "<field>": ["…"] } } }
```

Branch on `error.code`, never on message text.

## Tool results

```
success:   { "structuredContent": <matches outputSchema>, "content": [ { "type": "text", "text": "<the same JSON>" } ] }
error:     { "isError": true, "content": [ { "type": "text", "text": "<CODE>: <message a model can act on>" } ],
             "structuredContent": { "code": "<CODE>", "message": "…", "fields"?: { … }, "retryAfterSeconds"?: <n> } }
preview:   { "structuredContent": { "status": "confirmation_required", "preview": { … }, "confirmToken": "…", "expiresInSeconds": <n> }, "content": [ … ] }
```

Built only by `src/shared/result.ts`, called from `src/mcp/define.ts`. The code comes first in
the text and is always in `structuredContent.code`. The exact `outputSchema` of each tool
(including the preview and error variants) is fixed in its feature's locked `## Contract`.
The one result this server does not build is the SDK's own input-validation error.

## Auth model

- This server is an **OAuth 2.1 resource server**. Authorization server: the product's
  (issuer `AUTH_ISSUER`, keys at `AUTH_JWKS_URL`). Resource identifier: `MCP_RESOURCE_URL`
  (the canonical URL of `/mcp`, no trailing slash, no fragment).
- Every `/mcp` request needs `Authorization: Bearer <access token>`; a token in the query
  string is ignored. Validation: signature against the issuer's JWKS with an algorithm from
  `AUTH_ALGORITHMS` (asymmetric only — the list comes from config, never from the token
  header), `iss` = `AUTH_ISSUER`, `aud` contains `MCP_RESOURCE_URL` (RFC 8707), and the claims
  `exp`, `sub` and the tenant claim must be present (`jwtVerify` with `algorithms` and
  `requiredClaims`). A token issued for another audience — the backend's included — is
  rejected; so is a token without `exp` (the SDK refuses an `AuthInfo` without `expiresAt`),
  with `alg: none`, or signed with a symmetric algorithm.
- Failure → 401 with `WWW-Authenticate: Bearer error="invalid_token", …,
  resource_metadata="<metadata URL>"` (the verifier throws `OAuthError` with
  `OAuthErrorCode.InvalidToken` — also when `sub` or the tenant claim is missing; it must fill
  `AuthInfo.expiresAt` and `AuthInfo.resource`, and puts user and tenant in `AuthInfo.extra`).
  Missing scope → 403 with `error="insufficient_scope"`, `scope="<needed>"`,
  `resource_metadata="…"`, produced by the registration's `scopeChallenge: requireScopes(…)`.
- Identity = `{ userId, tenantId, scopes }` from the token only. Claims: user = `sub`;
  tenant = `AUTH_TENANT_CLAIM`, TBD at `/setup` (e.g. `tenant_id`); scopes = `scope`
  (space-separated). `src/auth/identity.ts` throws when the request has no `authInfo`.
- Calling the backend: never with the client's token. Method: TBD at `/setup`
  (`context/architecture.md` → Decisions log).
- Default: **protected**. Public: health and the metadata documents.

### Scopes

| Scope | Allows | Feature |
| --- | --- | --- |
| _(empty — filled by `/contract`; e.g. `orders:read`, `orders:write`)_ |

## Pagination convention

Tools: input `limit` (1–50, default 20) and `cursor` (opaque string from the previous
result); output `items` and `nextCursor` (absent on the last page). The backend's
`?page=&limit=` / `meta` is translated inside the backend client; page numbers never reach
the model. Protocol lists (`tools/list`, …) use the SDK's own cursor handling.

## Validation convention

`z.object({ … })` schemas in the tool file (`inputSchema`, `outputSchema`; the raw-shape form
is deprecated in the SDK), every field with `.describe()`. The SDK rejects invalid input
before the handler runs. Backend validation
errors (`VALIDATION_ERROR` with `error.fields`) are passed on as an `isError` result with
`fields`.

## Error codes (this server's own, in addition to the backend's codes passed through)

Backend mapping: 401 / 403 → `FORBIDDEN`; 404 → `NOT_FOUND`; any other 4xx keeps the backend's
`code`, message and `fields`; 5xx, timeout or an unparseable envelope → `BACKEND_UNAVAILABLE`.

| Code | Where | When |
| --- | --- | --- |
| `NOT_FOUND` | tool result | the object does not exist **or** belongs to another tenant |
| `FORBIDDEN` | tool result | the backend refused the user (401 / 403); never says whether the object exists |
| `CONFIRMATION_INVALID` | tool result | `confirmToken` unknown, expired, or not for this user / tenant / tool / arguments |
| `RATE_LIMITED` | tool result | per-tenant or per-user limit; carries `retryAfterSeconds` |
| `RESULT_TOO_LARGE` | tool result | the result cannot be reduced under the size limit; says how to narrow the query |
| `BACKEND_UNAVAILABLE` | tool result | backend timeout or 5xx after read retries; for a write: outcome unknown; also a write tool while Redis is down (nothing changed) |
| `INTERNAL_ERROR` | tool result | unexpected exception in this server (details only in the log) |
| `invalid_token` / `insufficient_scope` | HTTP 401 / 403 | OAuth errors on `/mcp`, RFC 6750 shape |

## Audit entry (sent to the backend's audit endpoint for every confirmed write attempt)

```
{ "id", "at", "requestId", "userId", "tenantId", "clientId", "tool", "targetType", "targetId", "outcome": "success" | "<CODE>", "confirmToken" (hash) }
```

Never argument values. Backend audit endpoint: TBD at `/setup`. One entry per confirmed call
that was sent to the backend or failed trying (success, backend rejection, unknown outcome);
previews and `CONFIRMATION_INVALID` calls are not audited. Sent before the result is returned;
a failed delivery is logged at `error` with `audit: true` and parked in the Redis list
`mcp:audit:pending` for the drain loop (`context/database.md`) — by default it does not fail
the tool call (changeable at `/setup`).

## Tool registry (living document)

Rows are added as `planned` at `/contract NN lock` (developer-approved) and switched to `built`
by the build that adds the code; checked before adding new ones; audited by `/review`. The
description text itself lives in the feature's locked `## Contract`. The same `Status` column is
in the resource and prompt registries.

| Tool | Kind (read / write) | Scope | Backend endpoint | Status (planned / built) | Feature | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| _(empty — first row added by the first tool feature)_ |

## Resource registry (living document)

| Resource (URI or template) | MIME type | Scope | Backend endpoint | Status | Feature | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| _(empty)_ |

## Prompt registry (living document)

| Prompt | Arguments | Version | Status | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty)_ |

## Invariants

1. No tool, resource or prompt outside the registries; the rows marked `built` match
   `tools/list`, `resources/list`, `resources/templates/list` and `prompts/list` exactly. A
   `planned` row is a locked decision with no code yet; no row exists without a locked contract.
2. No tool result outside the shapes above; no thrown error reaches the client as a stack trace.
3. Every tool call passes token validation, the scope check and the rate limit before the
   backend is called; every write passes confirmation, executes at most once per confirm token
   and leaves an audit entry.
4. No schema carries a user or tenant identifier; no backend call carries the client's token.
