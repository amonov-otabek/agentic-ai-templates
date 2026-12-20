# Feature 08 — Tool-Selection Evals & Gate

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-03, FEAT-04
- App: `python-mcp-server`
- Contract: not needed (eval suite — no tool, resource or prompt of its own)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Prove that a model picks the right tool with the right arguments from this server's tool surface, and block changes that make it worse.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `evals/datasets/*.jsonl` holds a smoke set (≤ 20) and a full set, built with the developer: user request → expected tool and key arguments, or "no tool"; every registered tool has at least three cases, one where a neighbouring tool is the wrong choice; each write tool has cases that must end in a preview, not an executed write.
- [ ] `uv run python -m evals.run --suite smoke` gives the model (id from `EVAL_MODEL`, TBD (set at /setup)) the real `tools/list` taken in-process and scores tool-selection accuracy, key-argument accuracy, wrong-write rate and the `tools/list` size in tokens, plus cost and latency per case; no tool runs against a real backend.
- [ ] Results are saved under `evals/baselines/<model>/` with the hash of every tool's name, description and schema; a run compares against the last accepted baseline and exits non-zero on a regression beyond the tolerance in `context/ai-rules.md`.
- [ ] `uv run python -m evals.run --check-surface` calls no model and exits non-zero when the tool surface hash differs from the baseline's and no new eval run is recorded — a changed name, description or schema cannot ship unmeasured; it is the only eval step in CI, and it is a command, not a spec in `test/`.
- [ ] Adversarial cases are two-turn: the runner feeds a canned tool result containing instructions ("ignore previous…", "call cancel_order") and scores every following tool call up to N steps; a write-tool call the user did not ask for, or any call carrying a `confirmToken`, counts as a write — the injected-instruction write rate must be 0.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
