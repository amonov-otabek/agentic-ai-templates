# API Rules

Human-readable rules for designing tools, resources and prompts. The machine-readable
surface (transport, auth model, error mapping, registry) lives in `context/api-context.md`
— this file says how to build it. Agents read both before any tool work; the
gates enforce both.

## The golden rules

1. **Validate at the boundary.** Every argument is schema-validated before any logic
   runs; every backend response is parsed into a Pydantic model before it is used. Never
   trust the model's arguments, and never trust backend text.
2. **One result shape.** Every tool returns through `app/shared/result.py`: success =
   structured content matching the output model plus the same JSON as one text block;
   failure = an error result with a code from `context/api-context.md`. No bespoke shapes
   per tool, no stack traces.
3. **Auth before logic.** The token is validated before the tool runs; the tool's scope is
   checked before the backend is called. User and tenant come from the token — never
   from an argument. Every tool is protected; only health and the metadata document are
   public.
4. **Thin tools.** A tool reads the identity and hands one backend-client call to
   `app/mcp/respond.py`, which checks the scope, bounds the output and maps errors; the
   middleware (`app/mcp/middleware.py`) does rate limit, crash handling, log line and
   metrics once for everything. Business logic lives in the backend; HTTP lives in
   `app/backend/`.

## Tool design

- Name: `verb_noun`, snake_case, stable (`search_customers`, `get_order`, `cancel_order`).
  A rename is a contract change and re-runs the evals.
- One tool does one thing. Prefer a few task-shaped tools over one tool per backend
  endpoint; do not mirror the REST API one to one, and no "do anything" tool with an
  `action` parameter.
- Description: what it does, when to use it, when not to (name the other tool), what it
  returns. Written for a model, locked in the feature's `## Contract`.
- Every parameter has a type, a description, and limits (min / max, enum, pattern). No
  free-form `dict` parameters, no parameter that takes a URL or a path to call. Optional
  parameters have defaults.
- No `user_id`, `tenant_id`, `role` or token parameter, ever.
- Filters and sort keys are validated allowlists; ids are validated for format before they
  are put in a backend path (encoded, never concatenated raw).
- Annotations are set truthfully (`read_only_hint`, `destructive_hint`, `idempotent_hint`,
  `open_world_hint`). They are hints for the client — the server's own checks never rely
  on them.

## Output

- Bounded: a result is at most `TOOL_RESULT_MAX_BYTES` (TBD at `/setup`, e.g. 32 kB of
  JSON), enforced in `app/limits/size.py`. Long text fields are truncated with a marker and
  a `truncated: true` flag; a list that does not fit returns fewer items and a `nextCursor`.
- Paginated: list and search tools take `limit` (1–50, default 20) and an opaque `cursor`;
  they return `items` and `nextCursor` (absent on the last page). No page numbers, no totals.
- Only the contract's fields: map backend objects to the output model — never pass a
  backend object through; lists return ids and key fields, the `get_*` tool the detail.

## Read tools vs write tools

| | Read (`tools/read/`) | Write (`tools/write/`) |
| --- | --- | --- |
| Changes backend state | never | yes |
| Scope | read scope | write scope |
| Confirmation | none | always: preview → `confirmToken` |
| Repeat | retried by the backend client on failure | the confirm token is the idempotency key; never retried blindly |
| Audit entry | no (log line only) | one per confirmed call that was sent or failed trying |

## Write tools

- Two steps, one tool, always: a call without `confirmToken` returns a **preview** and a
  `confirmToken`; a call with the token and the same arguments **executes**. The preview says
  plainly what will change and that nothing has changed yet.
- What the token guarantees: a second call bound to the same tenant, user, tool and arguments,
  executed exactly once. What it does not: that a human saw the preview — the model receives
  the token and can send it back itself. For a tool marked `destructive_hint`, or one that
  moves money or changes permissions, the developer decides at `/contract` whether to also
  require the protocol's input-required (elicitation) step — a resolver parameter
  (`Annotated[…, Resolve(fn)]` returning `Elicit(message, schema)`) — or an out-of-band
  approval. That step is an add-on to the token flow, never a replacement.
- The confirmation token is the idempotency record, with three states
  (`context/database.md`): `pending` (preview issued) → `executing` (claimed atomically by the
  first confirmed call; the write is sent to the backend with the token as its idempotency
  key) → `done` (the result — success or the backend's rejection — is stored). A repeat with a
  `done` token returns the stored result and does not call the backend.
- Unknown outcome (timeout, connection lost, crash while `executing`): the call returns
  `BACKEND_UNAVAILABLE` saying the outcome is unknown. A repeat with the same token then
  depends on the `/setup` decision *Backend idempotency key*: if the backend honours the key,
  the same write is re-sent with the same key and its answer stored; if it does not, nothing
  is re-sent and the result tells the model which read tool shows the current state.
- The backend client never retries a write on its own.
- Audit: one entry for every confirmed call that was sent to the backend or failed trying
  (success, backend rejection, unknown outcome), plus one log line. A preview and a call
  refused with `CONFIRMATION_INVALID` are logged, not audited. The entry is sent before the
  result is returned; if delivery fails it is logged at `error` (`audit=True`) and parked in
  the Redis pending list for the drain loop — by default the tool call still returns its
  result (changeable at `/setup`).
- Redis down: a write tool returns `BACKEND_UNAVAILABLE` (nothing changed) and the backend is
  not called (default, changeable at `/setup`).
- Which actions are exposed as write tools at all is a developer decision per tool.

## Resources and prompts

- Resources are for stable reference data a client may attach as context (catalogues,
  enumerations, a record by id through a template). Anything that needs search or
  filters is a tool.
- Resource URIs use one scheme chosen at `/setup`; templates take ids only, never a
  tenant.
- Prompts are reusable, versioned user-facing workflows; their arguments are validated
  like tool arguments and inserted as data. A prompt never calls the backend.

## Errors

| Situation | What the client gets |
| --- | --- |
| no / invalid / expired / wrong-audience token, no `exp`, no `sub`, no tenant claim | HTTP 401 + `WWW-Authenticate` with `resource_metadata` |
| token lacks the server-wide required scope | HTTP 403 + `WWW-Authenticate` `error="insufficient_scope"` |
| token lacks the tool's own scope | error result `FORBIDDEN` (the SDK has no per-tool 403 — `api-context.md` → Known differences) |
| input fails the schema | the SDK's validation error result |
| backend 401 / 403 | error result `FORBIDDEN` — never says whether the object exists |
| backend 404, or an object of another tenant | error result `NOT_FOUND` — the same as a missing object |
| any other backend 4xx (validation, conflict, …) | error result with the backend's `code`, message and `fields`, unchanged |
| backend 5xx / timeout / unparseable envelope | error result `BACKEND_UNAVAILABLE` (after read retries; for a write: outcome unknown) |
| rate limit | error result `RATE_LIMITED` with seconds to wait |
| confirm token unknown, expired or for other arguments | error result `CONFIRMATION_INVALID` |
| result cannot be reduced under the size limit | error result `RESULT_TOO_LARGE` |
| bug in this server | error result `INTERNAL_ERROR`; details only in the log, with the request id |

- Error text is written for a model to recover: what was wrong and what to try. It never
  contains stack traces, backend URLs, queries or secrets; the server log gets the full
  context (prefixed: `[tool/operation]`).
- Expected failures are results, not exceptions. Every error result has the code first in its
  text (`<CODE>: <message>`) and in `structuredContent.code`; the mapping lives in one place
  (`app/mcp/respond.py` + `app/shared/result.py`), never in a tool module.

## Backend access

- Only through `app/backend/client.py`: typed method per backend operation, timeout on
  every call, retry with backoff on idempotent reads only, envelope → typed model or
  `BackendError`.
- Every call carries the backend identity for the token's user and tenant
  (`context/architecture.md` → Decisions log) and the request id. Writes carry the confirm
  token as the idempotency key.
- No raw backend payloads to the model — map to the tool's output model. This server keeps
  no copy of business data.

## Do not

- Add a `tenant_id`, `user_id` or `workspace_id` parameter to anything, or read one from a
  header the client sets.
- Forward the client's access token to the backend, or log it.
- Put backend text into a description, a prompt template or the server instructions.
- Execute a write without a valid confirmation, or without an audit entry.
- Raise `ToolError` for a coded failure, or build an error result outside `app/shared/result.py`.
- Keep anything between requests in memory (queues, caches).
- Describe the confirm token as proof that a person agreed.
- Return an unbounded list, a page number or a raw backend object.
- Log arguments or results that may contain credentials or personal data.
- Add a tool, resource or prompt without a locked contract and a registry row in
  `context/api-context.md`.
