# API Rules — Tool Design

Human-readable constraints for everything this server exposes. The machine-readable surface
(transport, auth model, error mapping, the tool / resource / prompt registry) lives in
`context/api-context.md` — this file says how to build it. Agents read both before any
server work; the gates enforce both.

## The golden rules

1. **Validate at the boundary.** Every tool input is a Zod schema the SDK validates before
   the handler runs; every backend response is Zod-parsed before it is used. Never trust
   external data — from the client or from the backend.
2. **One result shape.** Every tool returns through the helpers in `src/shared/result.ts`:
   success = `structuredContent` matching the `outputSchema` plus the same JSON as one text
   block; failure = `isError: true` with a code from `context/api-context.md`. No bespoke
   shapes per tool.
3. **Auth before logic.** The token is validated and the scope checked before the handler
   runs; identity comes from the token, never from an argument. Every tool is protected;
   only health and the metadata document are public.
4. **Thin handlers.** A handler reads the identity, calls the backend client, bounds the
   output and returns. Business rules live in the backend.

## Tool design

- One tool does one thing a user would ask for (`list_orders`, `get_order`, `cancel_order`) —
  not one tool per backend endpoint, and not one "do anything" tool with a `action` field.
- One file per tool; read tools in `src/mcp/tools/read/`, write tools in
  `src/mcp/tools/write/`. A tool that changes anything is a write tool.
- Every input field: a type as narrow as possible (enums, min / max, formats), and a
  `.describe()` text. No free-form JSON fields, no field that takes a URL or a path to call.
- No `userId`, `tenantId`, `role` or token field in any schema.
- Filters and sort keys are validated allowlists; ids are validated for format before they
  are put in a backend path (encoded, never concatenated raw).
- The description is copied from the locked contract; changing it is a contract change and
  re-runs the evals (`context/ai-rules.md`).

## Output

- Bounded: a result is at most `TOOL_RESULT_MAX_BYTES` (TBD at `/setup`, e.g. 32 kB of JSON),
  enforced in `src/limits/output.ts`. Long text fields are truncated with a marker and a
  `truncated: true` flag; a list that does not fit returns fewer items and a `nextCursor`.
- Paginated: list and search tools take `limit` (1–50, default 20) and an opaque `cursor`;
  they return `items` and `nextCursor` (absent on the last page).
- Only the contract's fields: map backend objects to the output schema — never pass a backend
  object through.

## Write tools

- Two steps, one tool: a call without `confirmToken` returns a **preview** and a
  `confirmToken`; a call with the token and the same arguments **executes**. The preview says
  plainly what will change and that nothing has changed yet.
- The confirmation token is the idempotency key: bound to tenant, user, tool and a hash of
  the arguments; executes once; a repeat returns the stored result.
- Every executed write produces one audit entry (backend audit endpoint) and one log line.
- The backend client never retries a write. A timeout on a write returns
  `BACKEND_UNAVAILABLE` with the note that the outcome is unknown — the model must check with
  a read tool, not repeat blindly; a repeat with the same `confirmToken` is safe.

## Errors

| Situation | What the client gets |
| --- | --- |
| no / invalid / expired / wrong-audience token | HTTP 401 + `WWW-Authenticate` with `resource_metadata` |
| token lacks the tool's scope | HTTP 403 + `WWW-Authenticate` `error="insufficient_scope"` |
| input fails the schema | the SDK's validation error result (`isError`) |
| backend says no (validation, not found, conflict, forbidden) | `isError` result with the backend's `code` and message |
| object of another tenant | `isError` `NOT_FOUND` — the same as a missing object |
| backend down / timeout | `isError` `BACKEND_UNAVAILABLE` |
| rate limit | `isError` `RATE_LIMITED` with seconds to wait |
| bug in this server | `isError` `INTERNAL_ERROR`; details only in the log, with the request id |

- Error text is written for a model to recover: what was wrong and what to try. It never
  contains stack traces, backend URLs, queries or secrets.
- Expected failures are results, not exceptions.

## Backend access

- Only through `src/backend/client.ts`: base URL from config, timeout on every call, retry
  (with backoff) on idempotent reads only, response Zod-parsed, error envelope →
  `BackendError`.
- Every call carries the backend identity for the token's user and tenant
  (`context/architecture.md` → Decisions log) and the request id.
- This server keeps no copy of business data.

## Do not

- Put a user or tenant identifier in a tool schema, or read one from a header the client sets.
- Forward the client's access token to the backend, or log it.
- Build a tool description, title or name from backend data or per-tenant config.
- Execute a write without a valid confirmation, or without an audit entry.
- Return an unbounded list or a raw backend object.
- Add a tool, resource or prompt without registering it in `context/api-context.md`.
