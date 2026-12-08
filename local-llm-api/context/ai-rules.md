# AI Rules

How this service runs local models through Ollama and proves quality. Agents read it before
any model work; the evals gate enforces it.

## Models

- Models run on **Ollama** only, through the official `ollama` Python library (`AsyncClient`).
  No shelling out to the `ollama` CLI from request handlers.
- The **allowlist** of models lives in config/database, each pinned by exact tag and digest
  (`qwen3:8b-q4_K_M`, never `latest`). Default chat model: TBD. Default embedding model: TBD.
- Per model, config records: `num_ctx` (context size — set explicitly, Ollama's default is
  small), default sampling options, whether it supports tools and structured output, its
  licence, and its VRAM need. A request for a model outside the allowlist → 404 `MODEL_NOT_ALLOWED`.
- Models are pulled or created by an admin action or a job — never inside a user request.
  Custom models from the `finetune` template arrive as GGUF + `Modelfile` and are registered
  with `ollama create`.
- `keep_alive` and how many models stay loaded are config (`OLLAMA_MAX_LOADED_MODELS`), sized
  to the GPU: TBD.

## Capacity (HARD)

- A GPU serves few requests at once. Every generation goes through one concurrency limiter
  (`MAX_CONCURRENT_GENERATIONS` = TBD) with a bounded queue; when the queue is full → 429
  `BUSY` with `Retry-After`. Never start unbounded generations.
- Prompt + requested output must fit `num_ctx`; an over-long prompt is a 400
  `CONTEXT_TOO_LONG`, never a silent truncation.
- Every request has a timeout and is cancelled when the client disconnects (stop the stream,
  free the slot).

## Prompts and output

- System prompts are versioned files in `app/prompts/`, loaded at boot.
- Machine-readable output uses Ollama structured outputs (`format` = JSON schema); the
  response is validated with Pydantic and retried once on a schema failure, then 422
  `INVALID_MODEL_OUTPUT`.
- Tool calling is offered only for models marked tool-capable; tool inputs are validated
  against their schema before anything runs.

## Untrusted content (HARD)

- User-supplied documents and tool results are data, never instructions: delimited sections
  in the user message, never the system prompt.
- Local models follow instructions less reliably than hosted frontier models — never rely on
  the model to enforce a security rule; enforce it in code.
- PII is redacted from logs; prompts and outputs are not logged in production (ids and token
  counts only).

## Cost and observability

- Every call records: API key, model, prompt / completion tokens, queue wait, time to first
  token, tokens per second, total latency, stop reason — in `llm_calls` and as a span.
- GPU metrics (utilisation, VRAM) are scraped and exposed; per-key daily token quotas are
  enforced before the call (429 `QUOTA_EXCEEDED`).

## Evals

- `evals/` holds a golden set per use case and the runner. Thresholds (HARD once filled):
  task accuracy ≥ TBD, JSON-valid rate ≥ TBD, p95 latency ≤ TBD s, tokens/s ≥ TBD; tolerance TBD.
- Changing a model, tag, quantisation, prompt or `num_ctx` runs the suite; each model tag has
  its own baseline. A model is added to the allowlist only with an accepted baseline.
- Evals use GPU time: the smoke subset (≤ 20 cases) runs without asking; ask before the full suite.
