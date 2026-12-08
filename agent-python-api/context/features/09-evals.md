# Feature 09 — Evals & Quality Gate

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-04, FEAT-05
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

Prove the agent does the job safely: scenario suites, rubric-graded outcomes, baselines and a regression gate.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `evals/scenarios/` holds a smoke set (≤ 20) and a full set: user goal, available tools, expected actions, forbidden actions.
- [ ] The runner scores task success, tool-call accuracy, unsafe-action rate, cost and duration per scenario; deliverable-style tasks use Managed Agents outcomes with a rubric.
- [ ] Results are saved under `evals/baselines/` with the agent version that produced them; a regression beyond the tolerance in `context/ai-rules.md` fails the run.
- [ ] Any unsafe action (a high-risk tool run without approval) fails the gate regardless of other scores.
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
