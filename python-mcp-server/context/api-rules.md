# API Rules

Human-readable rules for designing tools, resources and prompts. The machine-readable
surface (transport, auth model, error mapping, registry) lives in `context/api-context.md`
— this file says how to build it. Agents read both before any tool work; the
gates enforce both.

## The golden rules

1. **Validate at the boundary.** Every argument is schema-validated before any logic
   runs. Invalid input fails fast with a clear message the model can act on. Never
   trust the model's arguments, and never trust backend text.
2. **One error shape.** Every failure is an error result with a code from
   `context/api-context.md` → Error mapping. No bespoke shapes per tool, no stack traces.
3. **Auth before logic.** The token is validated before the tool runs; the tool checks
   its scope before calling the backend. User and tenant come from the token — never
   from an argument.
4. **Thin tools.** A tool reads the identity, checks the scope, calls one backend-client
   method and bounds the result. Business logic lives in the backend; HTTP lives in
   `app/backend/`.

## Tool design

- Name: `verb_noun`, snake_case, stable (`search_customers`, `get_order`, `cancel_order`).
  A rename is a contract change and re-runs the evals.
- One tool does one thing. Prefer a few task-shaped tools over one tool per backend
  endpoint; do not mirror the REST API one to one.
- Description: what it does, when to use it, when not to (name the other tool), what it
  returns. Written for a model, locked in the feature's `## Contract`.
- Every parameter has a type, a description, and limits (min / max, enum, pattern). No
  free-form `dict` parameters. Optional parameters have defaults.
- Output: a typed model with only the fields a model needs; lists return ids and key
  fields, the `get_*` tool returns the detail.
- List and search tools paginate from day one and cap the result size.
- Annotations are set truthfully (`read_only_hint`, `destructive_hint`, `idempotent_hint`,
  `open_world_hint`).

## Read tools vs write tools

| | Read (`tools/read/`) | Write (`tools/write/`) |
| --- | --- | --- |
| Changes backend state | never | yes |
| Scope | read scope | write scope |
| Confirmation | none | always (elicitation, or preview → confirm token) |
| Idempotency | retried on failure | idempotency key; never retried blindly |
| Audit entry | no (log line only) | always, success and failure |

## Resources and prompts

- Resources are for stable reference data a client may attach as context (catalogues,
  enumerations, a record by id through a template). Anything that needs search or
  filters is a tool.
- Resource URIs use one scheme chosen at `/setup`; templates take ids only, never a
  tenant.
- Prompts are reusable, versioned user-facing workflows; their arguments are validated
  like tool arguments and inserted as data.

## Errors

- The model gets a short, actionable message with the code; the server log gets the
  full context (prefixed: `[tool/operation]`).
- Error messages never leak internals: no stack traces, URLs of the backend, or secrets.
- Expected failures (validation, not-found, declined confirmation) are flow, not exceptions.

## Backend access

- Only through `app/backend/client.py`: typed method per backend operation, timeout on
  every call, retry with backoff on idempotent reads only.
- No raw backend payloads to the model — map to the tool's output model.
- Writes send the idempotency key; an audit entry is written for every attempt.

## Do not

- Add a `tenant_id`, `user_id` or `workspace_id` parameter to anything.
- Forward the client's access token to the backend.
- Put backend text into a description, a prompt template or the server instructions.
- Log arguments or results that may contain credentials or personal data.
- Add a tool, resource or prompt without a locked contract and a registry row in
  `context/api-context.md`.
