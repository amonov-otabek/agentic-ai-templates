# API Context — MCP Surface

Machine-readable contract: the transport, the auth model, error mapping, shared conventions,
and the living TOOL / RESOURCE / PROMPT registry. `context/api-rules.md` says how to design
tools; this file IS the contract. Keep it consistent with `context/architecture.md`.

## Transport

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/mcp` | bearer token | MCP over Streamable HTTP (JSON-RPC), revision `2026-07-28`, stateless — no `Mcp-Session-Id` |
| `GET`, `DELETE` | `/mcp` | bearer token | 405 with `Allow: POST` (the SDK's answer in stateless mode: no standalone stream, no session to end) |
| `GET` | `/.well-known/oauth-protected-resource/mcp` | public | Protected Resource Metadata (RFC 9728), served by the SDK |
| `GET` | `/health`, `/health/ready` | public | liveness / readiness (envelope); readiness probes Redis, the backend and the JWKS URL |
| `GET` | `/metrics` on `METRICS_PORT` only | not published | Prometheus metrics — a separate listener; the same path on the main port is 404 |

- Every request is independent (`stateless_http=True`); any replica can answer any request.
- Clients of the 2025 revisions: served statelessly on the same endpoint or rejected —
  `MCP_LEGACY_CLIENTS` = `stateless` | `reject`, TBD at `/setup`
  (`context/architecture.md` → Decisions log).
- Before anything else (`TransportSecuritySettings`): a `Host` not in `ALLOWED_HOSTS` → 421; an
  `Origin` header, when present, not in `ALLOWED_ORIGINS` → 403; a body over
  `MCP_MAX_BODY_BYTES` (`max_request_body_size`) → 413.
- No stdio transport, no server-initiated requests, no sampling, no subscriptions, no
  list-changed notifications, no resumability.

## Config keys (the same names in the TypeScript sibling)

`PORT`, `METRICS_PORT`, `MCP_RESOURCE_URL`, `AUTH_ISSUER`, `AUTH_JWKS_URL`, `AUTH_ALGORITHMS`
(allow-list, asymmetric only, e.g. `RS256,ES256`), `AUTH_TENANT_CLAIM`, `BACKEND_BASE_URL`,
`REDIS_URL`, `ALLOWED_HOSTS`, `ALLOWED_ORIGINS`, `MCP_LEGACY_CLIENTS` (`stateless` | `reject`),
`MCP_MAX_BODY_BYTES`, `TOOL_RESULT_MAX_BYTES`, `LOG_LEVEL`; eval runner only: `EVAL_MODEL`,
`EVAL_MODEL_ALT`. Rate-limit, TTL and backend-identity keys are added by the feature that
needs them and listed in `.env.example`.

## Known differences from the TypeScript sibling (SDK-given — everything else is the same design)

1. **Per-tool scope.** The Python SDK answers HTTP 403 `insufficient_scope` only for the
   server-wide required scopes (`AuthSettings.required_scopes`). It has no per-tool scope
   challenge, so a tool whose own scope the token lacks returns an error result with code
   `FORBIDDEN` (HTTP 200) and the backend is not called. The TypeScript SDK answers HTTP 403
   per tool (`scopeChallenge`), which lets a client step up.
2. **Authorization-server metadata copy.** The TypeScript adapter also serves
   `/.well-known/oauth-authorization-server`; this SDK serves only the Protected Resource
   Metadata. Clients need only the latter.
3. **`Host` not allowed.** 421 here; 403 in the TypeScript adapter.

## Backend envelope (what the product API returns)

Parsed once in `app/backend/client.py` into Pydantic models (`app/backend/models.py`).

```
success:   { "success": true,  "data": <T>, "meta"?: { "page", "limit", "total", "totalPages" } }
error:     { "success": false, "error": { "code": "<CODE>", "message": "<localized>", "fields"?: { "<field>": ["…"] } } }
```

Branch on `error.code`, never on message text. The health routes of this server use the same
envelope.

## Tool results

```
success:   { "structuredContent": <matches the output model>, "content": [ { "type": "text", "text": "<the same JSON>" } ] }
error:     { "isError": true, "content": [ { "type": "text", "text": "<CODE>: <message a model can act on>" } ],
             "structuredContent": { "code": "<CODE>", "message": "…", "fields"?: { … }, "retryAfterSeconds"?: <n> } }
preview:   { "structuredContent": { "status": "confirmation_required", "preview": { … }, "confirmToken": "…", "expiresInSeconds": <n> }, "content": [ … ] }
```

Built only by `app/shared/result.py` (`ok()`, `error()`, `preview()`), which returns a
`CallToolResult`. A tool is annotated `-> Annotated[CallToolResult, <OutputModel>]` — the SDK
derives the output schema from `<OutputModel>`, validates `structured_content` against it for
success results, and passes an `is_error` result through unchanged. A tool never raises
`ToolError` for a coded failure: the SDK prefixes a raised error with
`Error executing tool <name>: `, so the code would no longer come first. The one result this
server does not build is the SDK's own input-validation error.

## Auth model

- This server is an OAuth 2.1 **resource server**. Resource identifier: `MCP_RESOURCE_URL`
  (the canonical URL of `/mcp`, no trailing slash, no fragment). Authorization server:
  `AUTH_ISSUER` (keys at `AUTH_JWKS_URL`).
- Protected Resource Metadata (RFC 9728) at `/.well-known/oauth-protected-resource/mcp`:
  `resource`, `authorization_servers`, `scopes_supported`, `bearer_methods_supported: ["header"]`.
- Every `/mcp` request carries `Authorization: Bearer <access token>`; a token in the query
  string is never accepted. Validation, in `app/auth/token_verifier.py`:
  `jwt.decode(token, key, algorithms=<AUTH_ALGORITHMS>, audience=MCP_RESOURCE_URL,
  issuer=AUTH_ISSUER, options={"require": ["exp", "iss", "aud", "sub"]})` — the algorithm list
  comes from config (asymmetric only), never from the token header — and the tenant claim must
  be present. The verifier returns `None` on any failure and always sets
  `AccessToken.expires_at`: PyJWT checks `exp` only when the claim exists, and the SDK accepts
  an `AccessToken` without `expires_at`, so without `require` a token with no `exp` would be
  valid forever. A token for another audience — the backend's included — is rejected, as is
  `alg: none` or a symmetric algorithm.
- Failure → 401 with `WWW-Authenticate: Bearer … resource_metadata="<metadata URL>"`.
- Scopes: TBD at `/setup` (example: `mcp:read`, `mcp:write`). The server-wide required scope
  (`AuthSettings.required_scopes`) missing → HTTP 403 with `error="insufficient_scope"` and
  the needed `scope`. A tool's own scope missing → error result `FORBIDDEN` (Known
  differences, 1).
- Identity = `{ user_id, tenant_id, scopes }` from the validated token only. Claims: user =
  `sub`; tenant = `AUTH_TENANT_CLAIM`, TBD at `/setup` (e.g. `tenant_id`); scopes = `scope`
  (space-separated). `current_identity()` raises when there is no validated token.
- Calling the backend: never with the client's token. Mode: TBD (`context/architecture.md` →
  Decisions log, backend identity).
- Default: **protected**. Public: the health routes and the metadata document.

### Scopes

| Scope | Allows | Feature |
| --- | --- | --- |
| _(empty — filled by `/contract`; e.g. `orders:read`, `orders:write`)_ |

## Pagination convention

Tools: input `limit` (1–50, default 20) and `cursor` (opaque string from the previous
result); output `items` and `nextCursor` (absent on the last page; wire name `nextCursor`, set
with a Pydantic alias). The backend's `?page=&limit=` / `meta` is translated in
`app/shared/pagination.py`, used only by the backend client; page numbers and totals never
reach the model. A tool never fetches "all pages".

## Validation convention

Tool parameters are `Annotated[<type>, Field(description=…)]`; the SDK turns them into the input
JSON Schema and rejects invalid arguments before the function runs. Outputs are Pydantic models
named in the return annotation (structured output + output schema). Backend validation errors
(`VALIDATION_ERROR` with `error.fields`) are passed on as an error result with `fields`.

## Error codes (this server's own, in addition to the backend's codes passed through)

A failed tool call is an error **result** (`isError: true`) with the code first in its text and
in `structuredContent.code`. Protocol errors are reserved for malformed MCP requests.

Backend mapping: 401 / 403 → `FORBIDDEN`; 404 → `NOT_FOUND`; any other 4xx keeps the backend's
`code`, message and `fields`; 5xx, timeout or an unparseable envelope → `BACKEND_UNAVAILABLE`.

| Code | Where | When |
| --- | --- | --- |
| `NOT_FOUND` | tool result | the object does not exist **or** belongs to another tenant |
| `FORBIDDEN` | tool result | the backend refused the user (401 / 403), or the token lacks the tool's own scope; never says whether the object exists |
| `CONFIRMATION_INVALID` | tool result | `confirmToken` unknown, expired, or not for this user / tenant / tool / arguments |
| `RATE_LIMITED` | tool result | per-tenant or per-user limit; carries `retryAfterSeconds` |
| `RESULT_TOO_LARGE` | tool result | the result cannot be reduced under the size limit; says how to narrow the query |
| `BACKEND_UNAVAILABLE` | tool result | backend timeout or 5xx after read retries; for a write: outcome unknown; also a write tool while Redis is down (nothing changed) |
| `INTERNAL_ERROR` | tool result | unexpected exception in this server (details only in the log). The SDK masks a crash as the text `Error executing tool <name>`; `app/mcp/middleware.py` replaces that result with this coded one |
| `invalid_token` / `insufficient_scope` | HTTP 401 / 403 | OAuth errors on `/mcp`, RFC 6750 shape |

## Limits

| Limit | Default | Config key |
| --- | --- | --- |
| page size | 20, max 50 | fixed in the pagination convention |
| tool result / resource content size | TBD bytes | `TOOL_RESULT_MAX_BYTES` |
| request body | SDK default (4 MiB) or lower | `MCP_MAX_BODY_BYTES` |
| tool calls per user / tenant per window | TBD / TBD | added by FEAT-07 |
| backend timeout | 10 s | added by FEAT-02 |

## Audit entry (sent to the backend's audit endpoint for every confirmed write attempt)

```
{ "id", "at", "requestId", "userId", "tenantId", "clientId", "tool", "targetType", "targetId", "outcome": "success" | "<CODE>", "confirmToken" (hash) }
```

Never argument values. Backend audit endpoint: TBD at `/setup`. One entry per confirmed call
that was sent to the backend or failed trying (success, backend rejection, unknown outcome);
previews and `CONFIRMATION_INVALID` calls are not audited. Sent before the result is returned;
a failed delivery is logged at `error` with `audit=True` and parked in the Redis list
`mcp:audit:pending` for the drain loop (`context/database.md`) — by default it does not fail
the tool call (changeable at `/setup`).

## Registry (living document)

Rows are added as `planned` at `/contract NN lock` (developer-approved) and switched to `built`
by the build that adds the code; checked before adding new ones; audited by `/review`. A name
that is not here does not exist. The example rows of the feature files (customers, orders,
shipments) are placeholders — `/setup` replaces them.

### Tools

| Name | Read / write | Scope | Backend endpoint | Status (planned / built) | Feature | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| _(empty — first row added by FEAT-03)_ |

### Resources

| URI / template | MIME type | Scope | Backend endpoint | Status | Feature | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| _(empty — first row added by FEAT-05)_ |

### Prompts

| Name | Arguments | Version | Status | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty — first row added by FEAT-06)_ |

## Invariants

1. No tool, resource or prompt outside this registry; the rows marked `built` match
   `tools/list`, `resources/list`, `resources/templates/list` and `prompts/list` exactly; no
   registry row without a locked contract.
2. No tool, resource or prompt takes a tenant or user identifier as an argument; no backend
   call carries the client's token.
3. Every tool call passes token validation, the scope check and the rate limit before the
   backend is called; every write passes confirmation, executes at most once per confirm token
   and leaves an audit entry.
4. No tool result outside the shapes above; every failure this server produces is an error
   result with a code from the table above; no stack trace reaches the client.
