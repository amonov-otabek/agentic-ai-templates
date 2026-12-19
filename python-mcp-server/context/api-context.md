# API Context — MCP Surface

Machine-readable contract: the transport, the auth model, error mapping, shared conventions,
and the living TOOL / RESOURCE / PROMPT registry. `context/api-rules.md` says how to design
tools; this file IS the contract. Keep it consistent with `context/architecture.md`.

## Transport

- One MCP endpoint: `POST /mcp` (Streamable HTTP), stateless. Protocol revision `2026-07-28`;
  older clients are answered by the SDK on the same endpoint.
- Non-MCP routes: `GET /health`, `GET /health/ready`,
  `GET /.well-known/oauth-protected-resource/mcp` (served by the SDK). Nothing else.
- `Origin` present and not in `ALLOWED_ORIGINS` → 403; `Host` not in `ALLOWED_HOSTS` → rejected;
  request body over `MAX_REQUEST_BODY_BYTES` → rejected. No stdio transport.

## Backend envelope (what the product API returns)

Parsed once in `app/backend/client.py` into Pydantic models (`app/backend/models.py`).

```
success:   { "success": true,  "data": <T>, "meta"?: { "page", "limit", "total", "totalPages" } }
error:     { "success": false, "error": { "code": "<CODE>", "message": "<localized>", "fields"?: { "<field>": ["…"] } } }
```

Branch on `error.code`, never on message text. The health routes of this server use the same
envelope.

## Auth model

- This server is an OAuth 2.1 **resource server**. Resource identifier: `MCP_RESOURCE_URL`
  (the public URL of `/mcp`, no trailing slash). Authorization server: `OAUTH_ISSUER_URL`
  (keys at `OAUTH_JWKS_URL`).
- Protected Resource Metadata (RFC 9728) at `/.well-known/oauth-protected-resource/mcp`:
  `resource`, `authorization_servers`, `scopes_supported`, `bearer_methods_supported: ["header"]`.
- Every `/mcp` request carries `Authorization: Bearer <access token>`. The token is checked for:
  signature (JWKS), `iss` = the configured issuer, `exp`, `aud` = this server's resource
  identifier (RFC 8707), `sub` present. Any failure → 401 with
  `WWW-Authenticate: Bearer resource_metadata="<metadata URL>"`. Tokens in the query string are
  never accepted.
- Scopes: TBD at `/setup` (example: `mcp:read`, `mcp:write`). Missing a required scope → 403
  with `error="insufficient_scope"` and the needed `scope`. A per-tool scope is checked in the
  tool and returns an error result with code `FORBIDDEN`.
- Identity = `{ user_id: sub, tenant_id: <claim TBD at /setup>, scopes }` — from the validated
  token only. Objects of another tenant read as `NOT_FOUND`.
- Calling the backend: never with the client's token. Mode: TBD (`context/architecture.md` →
  Decisions log, backend identity).
- Default: **protected**. Public: the health routes and the metadata document.

## Error mapping (backend → tool result)

A failed tool call is an error **result** (`is_error: true`) whose text starts with the code,
e.g. `NOT_FOUND: Customer not found`. Protocol errors are reserved for malformed MCP requests.

| Source | Tool error code | Notes |
| --- | --- | --- |
| backend `error.code` (any 4xx) | the same code, unchanged | message passed through, `fields` listed |
| backend 401 / 403 | `FORBIDDEN` | never reveals whether the object exists |
| backend 404, or another tenant's object | `NOT_FOUND` | |
| backend 5xx, timeout, bad envelope | `BACKEND_UNAVAILABLE` | reads retried first; details only in the log |
| argument fails the input schema | SDK validation error result | no backend call |
| rate limit hit | `RATE_LIMITED` | includes seconds until retry |
| result over the size cap | `RESULT_TOO_LARGE` | tells the model to narrow the query or page |
| confirmation declined or cancelled | `NOT_CONFIRMED` | nothing was changed |
| confirm token unknown, expired or for other arguments | `CONFIRMATION_INVALID` | nothing was changed |
| unexpected exception | SDK text `Error executing tool <name>` | traceback only in the log |

## Pagination convention

List and search tools take `page` (default 1) and `limit` (1–`MAX_PAGE_SIZE`, default 20) and
return `{ items, page, limit, total, has_more }`. They forward `?page=&limit=` to the backend
and never fetch "all pages".

## Limits

| Limit | Default | Config key |
| --- | --- | --- |
| page size | 20, max 50 | `MAX_PAGE_SIZE` |
| tool result size | TBD bytes | `MAX_RESULT_BYTES` |
| request body | SDK default (4 MiB) or lower | `MAX_REQUEST_BODY_BYTES` |
| tool calls per user / tenant per minute | TBD / TBD | `RATE_LIMIT_USER_PER_MIN`, `RATE_LIMIT_TENANT_PER_MIN` |
| backend timeout | 10 s | `BACKEND_TIMEOUT_SECONDS` |

## Validation convention

Tool parameters are `Annotated[<type>, Field(description=…)]`; the SDK turns them into the input
JSON Schema and rejects invalid arguments before the function runs. Outputs are Pydantic models
(structured output + output schema).

## Registry (living document)

Updated by the build with every tool, resource or prompt it adds or changes; checked before
adding new ones; audited by `/review`. A name that is not here does not exist. The example rows
of the feature files (customers, orders, shipments) are placeholders — `/setup` replaces them.

### Tools

| Name | Read / write | Scope | Backend endpoint | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty — first row added by FEAT-03)_ |

### Resources

| URI / template | MIME type | Scope | Backend endpoint | Feature | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty — first row added by FEAT-05)_ |

### Prompts

| Name | Arguments | Version | Feature | Purpose |
| --- | --- | --- | --- | --- |
| _(empty — first row added by FEAT-06)_ |

## Invariants

1. No tool, resource or prompt outside this registry; no registry row without a locked contract.
2. No tool, resource or prompt takes a tenant or user identifier as an argument.
3. Every write tool confirms, is idempotent within its window, and writes an audit entry.
4. Every tool call passes the rate limit and the size limits; every failure is an error result
   with a code from the mapping above.
