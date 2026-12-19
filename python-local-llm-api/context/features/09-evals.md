# Feature 09 — Evals & Model Acceptance

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-04, FEAT-06
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

Decide with numbers which model to run: golden sets, per-model baselines, side-by-side comparison, and an acceptance gate.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `evals/datasets/` holds a smoke set (≤ 20) and a full set per use case, built with the developer.
- [ ] The runner scores task accuracy, JSON-valid rate, latency (first token, total) and tokens/s per case, and saves results under `evals/baselines/<model-tag>/`.
- [ ] Two models (or a base model and its fine-tune, or two quantisations) can be compared side by side in one report.
- [ ] A regression beyond the tolerance in `context/ai-rules.md` fails the run; a model without an accepted baseline cannot be added to the allowlist.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
