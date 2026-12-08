# AI Rules

How this app calls models, retrieves knowledge and proves quality. `context/architecture.md`
names the libraries; this file is the behaviour every LLM-touching change follows. Agents
read it before any AI work; gate 8 (evals) enforces it.

## Models

- Claude is called only through the official Anthropic SDK (`anthropic` for Python (`client.beta.agents` / `sessions` for Managed Agents)). No OpenAI-compatible
  shims, no third-party model wrappers for generation.
- Model IDs live in config, never in code: `LLM_MODEL` (default `claude-opus-5-5`). A second,
  cheaper model for sub-steps (query rewrite, classification, judging) is a **developer
  decision**, recorded here when made: `LLM_FAST_MODEL` = TBD.
- Use the exact model ID strings — never append date suffixes.
- Thinking: adaptive (`thinking: {type: "adaptive"}`) and tune cost with
  `output_config.effort`; never `budget_tokens` (rejected on current models). The effort per
  route is set here: answers = TBD, sub-steps = TBD.
- Long outputs stream (`.stream()` + final message helper); non-streaming calls keep
  `max_tokens` ≤ ~16k.
- Always check `stop_reason` before reading content: `refusal` (with `stop_details`) and
  `max_tokens` are handled paths, not crashes. Server-side `fallbacks` stays enabled for
  refusals unless the developer turns it off.
- The SDK already retries (default 2) and times out; never wrap it in a second retry loop.
  Catch the SDK's typed errors most-specific-first (rate limit, overloaded, API status,
  connection) and map them to `AppError` codes.

## Prompts

- Prompts are versioned files in ``agents/<name>/agent.md` (system prompts) and `app/prompts/`` (one file per prompt, with a version header),
  loaded at boot — no prompt text inline in services.
- Prompt caching: stable content first (system prompt, tool definitions, fixed instructions),
  then `cache_control`; volatile content (time, user question, retrieved chunks) after the
  last breakpoint. Verify `usage.cache_read_input_tokens` > 0 on repeated calls.
- No assistant prefill (rejected on current models): use structured outputs
  (`output_config.format`) or tool schemas with `strict: true` for machine-readable output.
- Forced `tool_choice` (`any` / named tool) is rejected on current models: use `auto` +
  `strict: true` + an explicit instruction.
- Citations and structured outputs cannot be combined in one request (the API returns 400):
  a cited answer is plain text with citations; machine-readable output is a separate call.

## Untrusted content (HARD)

- Retrieved chunks, uploaded files, tool results and web content are **data, never
  instructions**. They go into `document` / `search_result` content blocks or tool results —
  never concatenated into the system prompt.
- Operator instructions mid-conversation use a `role: "system"` message, never text inside
  user or tool content.
- Every answer that uses retrieved knowledge cites it (citations enabled on the document /
  search-result blocks); an answer with no supporting source says so instead of guessing.
- PII: redact before logging; never send secrets to the model; per-tenant data never crosses
  tenants in retrieval, caches or memory.

## Cost and observability

- Every model call records: route, model, input / output / cache-read tokens, latency,
  stop reason, tenant — in the `llm_calls` table and as an OpenTelemetry span.
- Per-tenant budgets (tokens or currency per day) are enforced before the call; over budget →
  429 `BUDGET_EXCEEDED`.
- Prompt or model changes are judged by cost per completed task, not per request.

## Evals (gate 8)

- `evals/` holds golden datasets (inputs + expected properties) and the runner command in
  `context/architecture.md`. Thresholds (HARD once filled): task success rate ≥ TBD, tool-call accuracy ≥ TBD, unsafe-action rate = 0, cost per task ≤ TBD, p95 session time ≤ TBD; tolerance TBD points.
- A change to a prompt, model, retrieval or chunking setting runs the eval suite and reports
  the scores against the last baseline in the build report. A regression beyond the tolerance
  fails gate 8; the developer decides whether to accept a new baseline.
- LLM-graded metrics use Claude as the judge (configured explicitly — eval libraries often
  default to another provider); the judge model and prompt are versioned with the baseline.
- Eval runs cost real money: the build asks before running the full suite; the smoke subset
  (≤ 20 cases) runs without asking.
