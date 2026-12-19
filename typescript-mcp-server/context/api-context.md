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
| `GET` | `/.well-known/oauth-authorization-server` | public | read-only copy of the authorization server's metadata, served by `mcpAuthMetadataRouter` (loaded from the issuer at boot; the issuer must be HTTPS outside localhost) |
| `GET` | `/health`, `/health/ready` | public | liveness / readiness (envelope) |
| `GET` | `/metrics` | private network | Prometheus metrics |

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
             "structuredContent"?: { "code": "<CODE>", "message": "…", "fields"?: { … }, "retryAfterSeconds"?: <n> } }
preview:   { "structuredContent": { "status": "confirmation_required", "preview": { … }, "confirmToken": "…", "expiresInSeconds": <n> }, "content": [ … ] }
```

Built only by `src/shared/result.ts`. The exact `outputSchema` of each tool (including the
preview and error variants) is fixed in its feature's locked `## Contract`.

## Auth model

- This server is an **OAuth 2.1 resource server**. Authorization server: the product's
  (issuer `AUTH_ISSUER`, keys at `AUTH_JWKS_URL`). Resource identifier: `MCP_RESOURCE_URL`
  (the canonical URL of `/mcp`, no trailing slash, no fragment).
- Every `/mcp` request needs `Authorization: Bearer <access token>`; a token in the query
  string is ignored. Validation: signature (issuer's JWKS), `iss`, `exp`, `aud` contains
  `MCP_RESOURCE_URL` (RFC 8707). A token issued for another audience — the backend's included
  — is rejected.
- Failure → 401 with `WWW-Authenticate: Bearer error="invalid_token", …,
  resource_metadata="<metadata URL>"` (the verifier throws `OAuthError` with
  `OAuthErrorCode.InvalidToken`; it must fill `AuthInfo.expiresAt` and `AuthInfo.resource`).
  Missing scope → 403 with `error="insufficient_scope"`, `scope="<needed>"`,
  `resource_metadata="…"`, produced by the registration's `scopeChallenge: requireScopes(…)`.
- Identity = `{ userId, tenantId, scopes }` from the token only. Claims: user = `sub`;
  tenant = TBD at `/setup` (e.g. `tenant_id`); scopes = `scope` (space-separated).
- Calling the backend: never with the client's token. Method: TBD at `/setup`
  (`context/architecture.md` → Decisions log).
- Default: **protected**. Public: health and the metadata document.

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

| Code | Where | When |
| --- | --- | --- |
| `NOT_FOUND` | tool result | the object does not exist **or** belongs to another tenant |
| `CONFIRMATION_INVALID` | tool result | `confirmToken` unknown, expired, or not for this user / tenant / tool / arguments |
| `RATE_LIMITED` | tool result | per-tenant or per-user limit; carries `retryAfterSeconds` |
| `RESULT_TOO_LARGE` | tool result | the result cannot be reduced under the size limit; says how to narrow the query |
| `BACKEND_UNAVAILABLE` | tool result | backend timeout or 5xx after read retries; for a write: outcome unknown |
| `INTERNAL_ERROR` | tool result | unexpected exception in this server (details only in the log) |
| `invalid_token` / `insufficient_scope` | HTTP 401 / 403 | OAuth errors on `/mcp`, RFC 6750 shape |

## Audit entry (sent to the backend's audit endpoint for every executed write)

```
{ "id", "at", "requestId", "userId", "tenantId", "clientId", "tool", "targetType", "targetId", "outcome": "success" | "<CODE>", "confirmToken" (hash) }
```

Never argument values. Backend audit endpoint: TBD at `/setup`.

## Tool registry (living document)

Updated by the build with every tool it adds or changes; checked before adding new ones;
audited by `/review`. The description text itself lives in the feature's locked `## Contract`.

| Tool | Kind (read / write) | Scope | Backend endpoint | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty — first row added by the first tool feature)_ |

## Resource registry (living document)

| Resource (URI or template) | MIME type | Scope | Backend endpoint | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty)_ |

## Prompt registry (living document)

| Prompt | Arguments | Version | Feature | Purpose |
| --- | --- | --- | --- | --- |
| _(empty)_ |

## Invariants

1. No tool, resource or prompt outside the registries; the registries match `tools/list`,
   `resources/list`, `resources/templates/list` and `prompts/list` exactly.
2. No tool result outside the shapes above; no thrown error reaches the client as a stack trace.
3. Every tool call passes token validation, the scope check and the rate limit before the
   backend is called; every write passes confirmation and leaves an audit entry.
4. No schema carries a user or tenant identifier; no backend call carries the client's token.
