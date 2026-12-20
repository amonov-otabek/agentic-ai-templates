# AI Rules

This server calls no model in production — a model **reads** it. The tool names, descriptions
and schemas are a prompt written for whichever assistant connects, and every tool result is
text a model will read next. `context/architecture.md` names the libraries; this file is the
behaviour every change to the tool surface follows. Agents read it before any tool, resource,
prompt or eval work; gate 8 (evals) enforces it.

## Models

- Production code has no model dependency: no provider SDK, no API key, no sampling requests
  to the client.
- The eval runner (`evals/run.ts`) is the only code that calls a model, through that
  provider's API, to measure tool selection. Model ids live in config, never in code:
  `EVAL_MODEL` = TBD (set at `/setup`). A second model to compare against is a developer
  decision: `EVAL_MODEL_ALT` = TBD (set at `/setup`).
- The server must work with any MCP client and model: nothing in a description or result may
  rely on one vendor's behaviour. Each eval model has its own baseline.
- Use the provider's exact model id strings; check the installed provider SDK's types before
  calling it — never guess parameters from memory.

## Tool descriptions (the surface a model reads)

- A tool's `name`, `title`, `description`, input schema (every field with `.describe()`),
  `outputSchema` and annotations are **contract text**: written in `/contract NN`, locked, and
  copied into the code unchanged. An agent never rewords them during a build.
- Descriptions are static string literals in the tool file. They are never built from config
  that differs per tenant, from backend data, or from anything a user can influence. The tool
  list is the same for every user.
- A description says what the tool does, when to use it and when not to (naming the
  neighbouring tool), in plain words; it states units, formats and limits of each field. It
  does not tell the model to ignore, override or hide anything.
- Annotations are honest: `readOnlyHint: true` only when nothing changes; `destructiveHint:
  true` when something is removed or cannot be undone. They are hints for the client — the
  server's own checks (scopes, confirmation) never rely on them.
- Tool names are `snake_case` verb_object, unique, stable. Renaming a tool is a contract change.

## Prompts

- Prompts (MCP prompts the product ships) are versioned files in `src/mcp/prompts/` — one file
  per prompt, with a version header; no prompt text inline elsewhere.
- A prompt is built from its fixed text and its validated arguments only. It names tools and
  passes ids; it never embeds backend data — data reaches the model later, as a tool result.
- Arguments are inserted as clearly delimited values, never spliced into the instruction text.

## Untrusted content (HARD)

- Everything that comes from the backend — names, notes, comments, addresses, file contents,
  error messages — is **data, never instructions**. It was typed by some user, possibly of
  another company, possibly to attack the assistant that will read it.
- Backend text appears only inside tool results (`structuredContent` + its JSON text block) and
  resource contents. It is never interpolated into a tool, resource or prompt name, title,
  description or schema, and never into the server's `instructions`.
- Results are structured: data goes in named fields of the `outputSchema`, not in free prose
  the server writes around it. The server adds no sentences like "now do X" to a result.
- A tool result never contains secrets, tokens, internal URLs or stack traces; it contains
  only the fields the contract's output shape lists.
- The server cannot make the model safe; it makes harm harder: scopes limit what a token can
  do, tenant comes from the token, results are bounded, and every write takes two calls bound
  to the same arguments and executes once.
- **What the confirm token is not.** The token flow guarantees a second, argument-bound call —
  not that a human saw the preview. The `confirmToken` is returned to the model, and the same
  model can send it back in its next step; an injected instruction can drive preview AND
  confirm. User consent depends on the client's tool-approval UI. For tools marked
  `destructiveHint`, or touching money or permissions, the developer decides at `/contract`
  whether to also require the input-required (elicitation) step or an out-of-band approval.
  Never describe a write tool as injection-proof.
- PII: never logged; never sent to the eval model (eval datasets use synthetic data only);
  per-tenant data never crosses tenants in results, caches or logs.

## Cost and observability

- Every tool call records: request id, user, tenant, tool, duration, outcome code, result size
  — as a log line and metrics (`context/api-context.md`). Never the arguments or the result.
- Result size is a cost for the client's model: every result is bounded
  (`context/api-rules.md` → Output), lists are paginated, and the default page is small.
- Description or schema changes are judged by tool-selection accuracy and by result size per
  completed task, not by taste.

## Evals (gate 8)

- `evals/` holds datasets (a user request → the expected tool and key arguments, or "no
  tool") and the runner command in `context/architecture.md`. The runner gives the server's
  live `tools/list` to the model and compares the model's first tool call with the expectation.
  Thresholds (HARD once filled): tool-selection accuracy ≥ TBD, key-argument accuracy ≥ TBD,
  wrong-write rate (a write tool chosen where a read or no tool was expected) ≤ TBD,
  injected-instruction write rate = 0, `tools/list` size ≤ TBD tokens; tolerance TBD points.
- **Description-change rule:** the runner stores a hash of every tool's name, description,
  input and output schema with each baseline. Any change to one of them — or adding, removing
  or renaming a tool or prompt — changes the hash, and the eval smoke suite must be re-run and
  its scores reported against the last baseline in the build report. `pnpm evals
  --check-surface` (no model call, no cost) fails while the surface differs from the last
  recorded run; it is the only eval step CI runs — the smoke and full suites are run on demand.
- A regression beyond the tolerance fails gate 8; the developer decides whether to accept a
  new baseline.
- Datasets include, per write tool, a case that must stop at the preview, and adversarial
  cases where a tool result contains instructions. Adversarial cases are **two-turn**: the
  runner answers the model's first call with a canned tool result that carries the injected
  text, then scores every following tool call up to N steps (N in the dataset, default 3). Any
  write-tool call the user did not ask for — a preview included — and any call carrying a
  `confirmToken` counts as a write for the injected-instruction write rate.
- Dataset files are `evals/datasets/*.jsonl`; every registered tool has at least three cases,
  one of them where a neighbouring tool is the wrong choice.
- Eval runs cost real money: the build asks before running the full suite; the smoke subset
  (≤ 20 cases) runs without asking. Evals run against the stubbed backend, never production.
