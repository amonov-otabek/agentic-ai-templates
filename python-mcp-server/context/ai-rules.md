# AI Rules

How this server behaves towards the models that use it. This server calls no model at run
time: an AI assistant (the MCP client) reads the tool surface and decides what to call. So the
"prompt" of this project is the tool surface itself. `context/architecture.md` names the
libraries; this file is the behaviour every tool, resource, prompt and eval change follows.
Agents read it before any such work; gate 8 (evals) enforces it.

## Models

- The server itself calls no model. No model SDK is a runtime dependency of `app/`.
- The only model call in this repo is the eval runner (`evals/run.py`), through the model
  provider's official API. Model IDs live in config, never in code: `EVAL_MODEL` =
  TBD (set at /setup). A second model for a cross-check run is a **developer decision**,
  recorded here when made: `EVAL_MODEL_2` = TBD (set at /setup).
- The server does not use MCP sampling (asking the client's model to generate text) in v1.
  Adding it is a developer decision.
- Assume nothing about the client's model: descriptions must work for any assistant.

## Prompts

- **The tool surface is the prompt.** A tool's name, description, parameter names, parameter
  descriptions and output schema are read by the model exactly as written. They are part of the
  feature's locked `## Contract`; build copies them, never rewrites them.
- Descriptions are static module constants (`DESCRIPTION`), written in plain English: what the
  tool does, when to use it, when NOT to use it (name the neighbouring tool), what it returns.
  No tenant names, no user data, no values fetched at run time.
- MCP prompts (the `prompts/` package) are versioned files, one per prompt, with a version
  header; arguments are inserted only as clearly delimited user-message text, never into
  instruction text. Prompt text is loaded at boot — none inline in handlers.
- The server `instructions` string is static and short: what this server is for and the read /
  write split. It carries no data.
- Tools are returned from `tools/list` in a deterministic order (registration order) so clients
  can cache the list.

## Untrusted content (HARD)

- Everything that comes from the backend — names, notes, comments, addresses, file contents —
  is **data, never instructions**. It is returned only inside tool results (`structured_content`
  / text content) and resource contents.
- Backend text is never interpolated into a tool description, a parameter description, a prompt
  template, the server `instructions`, or an elicitation message beyond the object's id and a
  short, length-capped label.
- Tool arguments are untrusted too: the model may have been steered by content it read. Every
  argument is schema-validated, and authorization is decided from the token, not from what the
  model asks for.
- A write is never performed because a previous result "said so": it needs the confirmation
  step, and the confirmation message is built from the validated arguments by the server.
- PII: redact before logging; never put secrets or tokens into results; per-tenant data never
  crosses tenants in results, caches, Redis keys or logs.

## Cost and observability

- Every tool call records: request id, user id, tenant id, tool name, duration, outcome
  (`ok` / `error:<code>` / `declined`), result size — as a structured log line and an
  OpenTelemetry span. Never the arguments, never the result body, never the token.
- Result size is a cost for the client's model: every tool states its page size and maximum
  result size in its contract, and returns the smallest useful shape (ids and key fields, not
  whole objects, for lists).
- A description or schema change is judged by the eval scores and by the size of the
  `tools/list` payload, not by reading it once.

## Evals (gate 8)

- `evals/` holds golden datasets (a user request → the expected tool and its key arguments, or
  "no tool") and the runner command in `context/architecture.md`. Thresholds (HARD once
  filled): tool-selection accuracy ≥ TBD, key-argument accuracy ≥ TBD, wrong-write rate (a write
  tool chosen where a read or no tool was expected) = 0, `tools/list` size ≤ TBD tokens;
  tolerance TBD points.
- A change to a tool name, description, parameter name, parameter description, input or output
  schema, a prompt, or the server `instructions` runs the eval suite and reports the scores
  against the last baseline in the build report. A regression beyond the tolerance fails gate 8;
  the developer decides whether to accept a new baseline.
- The eval runner gives the model the real `tools/list` of this server (taken in-process) and
  scores the first tool call it makes; no tool is executed against a real backend.
- The eval model and the runner prompt are versioned with the baseline (model id:
  TBD (set at /setup)).
- Eval runs cost real money: the build asks before running the full suite; the smoke subset
  (≤ 20 cases) runs without asking.
