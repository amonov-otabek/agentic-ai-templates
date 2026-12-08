# Feature 09 — Evals & Quality Gate

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-05, FEAT-06
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

Prove answer quality with numbers: a golden dataset, automatic metrics, baselines, and a regression gate.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `evals/datasets/` holds a smoke set (≤ 20) and a full set of questions with expected sources / key facts, built with the developer.
- [ ] The runner reports faithfulness, answer relevancy, context precision and citation coverage, plus cost and latency per case.
- [ ] Results are saved under `evals/baselines/<llm-provider>-<model>__<embedding-model>/` with the prompt version and retrieval settings; each provider/model combination has its own baseline and the runner can compare two combinations side by side.
- [ ] A run compares against the last accepted baseline and exits non-zero on a regression beyond the tolerance in `context/ai-rules.md`.
- [ ] Thumbs-down answers from FEAT-06 can be exported into the dataset after developer review.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tables in `context/database.md` (filled at `/setup` or before this feature is built); endpoints
registered in `context/api-context.md`; model, prompt and eval rules in `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). AI behaviour per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
