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

`POST /chat` with `stream: true` responds with `text/event-stream`:

```
event: text   data: { … }
event: done   data: { "usage": { "input_tokens", "output_tokens", "cache_read_input_tokens" } }
event: error  data: { "code", "message" }
```

Every stream ends with exactly one `done` or `error` event. Clients reconnect with
`Last-Event-ID`; the server resumes without losing events.

## Auth model

- **Service API keys** (`Authorization: Bearer <key>`, stored hashed, shown once) for chat and
  embeddings; each key has a model allowlist and a daily token quota.
- **JWT** (`pyjwt`) for the admin surface (models, keys, usage).
- Default: **protected**. Public: health only.

## Pagination convention

`?page=1&limit=20` (`limit` 1–100); response `meta: { page, limit, total, totalPages }`.

## Validation convention

Pydantic v2 schemas in the module's `schemas/`. Failure → 400 `VALIDATION_ERROR` with `error.fields`.

## Error codes (AI-specific, in addition to the generic ones)

| Code | Status | When |
| --- | --- | --- |
| `QUOTA_EXCEEDED` | 429 | the key's daily token quota is used up |
| `BUSY` | 429 | the generation queue is full (`Retry-After` set) |
| `MODEL_NOT_ALLOWED` | 404 | the model is not on the allowlist |
| `CONTEXT_TOO_LONG` | 400 | prompt + output do not fit the model's context |
| `INVALID_MODEL_OUTPUT` | 422 | structured output failed its schema after one retry |
| `MODEL_UNAVAILABLE` | 503 | Ollama is unreachable or the model failed to load |

## Background work

Model pulls and `ollama create` run as background jobs with progress over SSE; nothing else is queued besides generations (see the limiter in `context/ai-rules.md`).

## Endpoint registry (living document)

Updated by the build with every endpoint it adds or changes; checked before adding new ones;
audited by `/review`. Health endpoints are exempt.

| Method | Path | Auth | Feature | Purpose |
| --- | --- | --- | --- | --- |
| _(empty — first row added by the first module feature)_ |

## Invariants

1. No `/api/v1` endpoint outside the registry and the OpenAPI document.
2. No JSON response outside the envelope; no stream without a final `done` / `error` event.
3. Every endpoint that calls a model enforces the key's quota and the concurrency limiter before the call.
4. The OpenAI-compatible routes under `/v1` return OpenAI's response shapes (no envelope) and are the only exception to invariant 2.
