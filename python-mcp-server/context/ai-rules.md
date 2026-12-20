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
  recorded here when made: `EVAL_MODEL_ALT` = TBD (set at /setup). Each eval model has its own
  baseline.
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
  template, the server `instructions`, or — where a tool uses the optional input-required
  step — an elicitation message beyond the object's id and a short, length-capped label.
- Results are structured: data goes in named fields of the output model, not in free prose the
  server writes around it. The server adds no sentences like "now do X" to a result.
- Tool arguments are untrusted too: the model may have been steered by content it read. Every
  argument is schema-validated, and authorization is decided from the token, not from what the
  model asks for.
- The server cannot make the model safe; it makes harm harder: scopes limit what a token can
  do, tenant comes from the token, results are bounded, and every write takes two calls bound
  to the same arguments and executes once. The preview is built from the validated arguments
  by the server.
- **What the confirm token is not.** The token flow guarantees a second, argument-bound call —
  not that a human saw the preview. The `confirmToken` is returned to the model, and the same
  model can send it back in its next step; an injected instruction can drive preview AND
  confirm. User consent depends on the client's tool-approval UI. For tools marked
  `destructive_hint`, or touching money or permissions, the developer decides at `/contract`
  whether to also require the input-required (elicitation) step or an out-of-band approval.
  Never describe a write tool as injection-proof.
- PII: redact before logging; never put secrets or tokens into results; per-tenant data never
  crosses tenants in results, caches, Redis keys or logs.

## Cost and observability

- Every tool call records: request id, user id, tenant id, tool name, duration, outcome
  code, result size — as a structured log line, an OpenTelemetry span and metrics
  (`context/api-context.md`). Never the arguments, never the result body, never the token.
- Result size is a cost for the client's model: every tool states its page size and maximum
  result size in its contract, and returns the smallest useful shape (ids and key fields, not
  whole objects, for lists).
- A description or schema change is judged by the eval scores and by the size of the
  `tools/list` payload, not by reading it once.

## Evals (gate 8)

- `evals/` holds golden datasets (`evals/datasets/*.jsonl`: a user request → the expected tool
  and its key arguments, or "no tool") and the runner command in `context/architecture.md`.
  Thresholds (HARD once filled): tool-selection accuracy ≥ TBD, key-argument accuracy ≥ TBD,
  wrong-write rate (a write tool chosen where a read or no tool was expected) ≤ TBD,
  injected-instruction write rate = 0, `tools/list` size ≤ TBD tokens; tolerance TBD points.
- **Description-change rule:** the runner stores a hash of every tool's name, description,
  input and output schema with each baseline. A change to a tool name, description, parameter
  name, parameter description, input or output schema, a prompt, or the server `instructions`
  changes the hash; the eval smoke suite must then be re-run and its scores reported against
  the last baseline in the build report. `uv run python -m evals.run --check-surface` (no
  model call, no cost) fails while the surface differs from the last recorded run; it is the
  only eval step CI runs — the smoke and full suites are run on demand. A regression beyond
  the tolerance fails gate 8; the developer decides whether to accept a new baseline.
- The eval runner gives the model the real `tools/list` of this server (taken in-process) and
  scores the first tool call it makes; no tool is executed against a real backend.
- Datasets include, per write tool, a case that must stop at the preview, and adversarial
  cases where a tool result contains instructions. Adversarial cases are **two-turn**: the
  runner answers the model's first call with a canned tool result that carries the injected
  text, then scores every following tool call up to N steps (N in the dataset, default 3). Any
  write-tool call the user did not ask for — a preview included — and any call carrying a
  `confirmToken` counts as a write for the injected-instruction write rate.
- Every registered tool has at least three cases, one of them where a neighbouring tool is the
  wrong choice. Eval datasets use synthetic data only.
- The eval model and the runner prompt are versioned with the baseline (model id:
  TBD (set at /setup)).
- Eval runs cost real money: the build asks before running the full suite; the smoke subset
  (≤ 20 cases) runs without asking.
