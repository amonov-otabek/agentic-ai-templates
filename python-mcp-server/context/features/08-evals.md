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

- [ ] `evals/datasets/` holds a smoke set (≤ 20) and a full set: user request → expected tool and key arguments, or "no tool"; every registered tool has at least three cases, including one where a neighbouring tool is the wrong choice.
- [ ] `uv run python -m evals.run --suite smoke` gives the model (id from `EVAL_MODEL`, TBD (set at /setup)) the real `tools/list` taken in-process and scores tool-selection accuracy, key-argument accuracy and wrong-write rate; no tool runs against a real backend.
- [ ] Results are saved under `evals/baselines/` with the hash of the tool surface that produced them; a regression beyond the tolerance in `context/ai-rules.md` fails the run.
- [ ] A spec fails when the tool surface (names, descriptions, schemas) differs from the hash of the last accepted baseline, so a surface change cannot ship without an eval run.
- [ ] A write tool chosen where a read or no tool was expected fails the gate regardless of other scores.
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
