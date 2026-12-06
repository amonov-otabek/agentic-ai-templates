# API Context — Backend Surface

Machine-readable contract: the envelope, auth model, streaming, shared conventions, and the
living endpoint registry. `context/api-rules.md` says how to build endpoints; this file IS the
contract. Keep it consistent with `context/architecture.md`.

## Response envelope (every JSON endpoint, no exceptions)

Defined once in `app/shared/schemas/api.py` (Pydantic models); emitted via `app/shared/utils/response.py`.

```
success:   { "success": true,  "data": <T>, "meta"?: { "page", "limit", "total", "totalPages" } }
error:     { "success": false, "error": { "code": "<CODE>", "message": "<localized>", "fields"?: { "<field>": ["…"] } } }
```

Branch on `error.code`, never on message text.

## Streaming (SSE)

`GET /conversations/:id/stream` responds with `text/event-stream`:

```
event: text | tool_use | tool_result | approval_required | status   data: { … }
event: done   data: { "usage": { "input_tokens", "output_tokens", "cache_read_input_tokens" } }
event: error  data: { "code", "message" }
```

Every stream ends with exactly one `done` or `error` event. Clients reconnect with
`Last-Event-ID`; the server resumes without losing events.

## Auth model

- **JWT** access token (15 min) + rotating refresh token (`pyjwt`), passwords Argon2id — for people.
- **Workspace API keys** (`Authorization: Bearer <key>`, stored hashed, shown once) — for machines.
- A tenant dependency resolves `workspace_id` on every request; resources of other workspaces
  return 404.
- Default: **protected**. Public: health, sign-up / sign-in / refresh, invitation accept.

## Pagination convention

`?page=1&limit=20` (`limit` 1–100); response `meta: { page, limit, total, totalPages }`.

## Validation convention

Pydantic v2 schemas in the module's `schemas/`; tool inputs are Pydantic models exported as strict JSON Schema. Failure → 400 `VALIDATION_ERROR` with `error.fields`.

## Error codes (AI-specific, in addition to the generic ones)

| Code | Status | When |
| --- | --- | --- |
| `BUDGET_EXCEEDED` | 429 | the workspace's daily budget is used up |
| `RATE_LIMITED` | 429 | per-workspace request limit |
| `MODEL_REFUSED` | 422 | the model returned `stop_reason: "refusal"` (after fallbacks) |
| `MODEL_UNAVAILABLE` | 503 | the model API is overloaded or unreachable after SDK retries |
| `APPROVAL_REQUIRED` | 202 | a high-risk tool call is waiting for a human decision |

## Background work

Managed Agents sessions run on Anthropic's side; this backend relays events, executes custom tools and records usage. No local job queue in this template.

## Endpoint registry (living document)

Updated by the build with every endpoint it adds or changes; checked before adding new ones;
audited by `/review`. Health endpoints are exempt.

| Method | Path | Auth | Feature | Purpose |
| --- | --- | --- | --- | --- |
| _(empty — first row added by the first module feature)_ |

## Invariants

1. No `/api/v1` endpoint outside the registry and the OpenAPI document.
2. No JSON response outside the envelope; no stream without a final `done` / `error` event.
3. Every endpoint that calls a model enforces rate limits and budgets before the call.
