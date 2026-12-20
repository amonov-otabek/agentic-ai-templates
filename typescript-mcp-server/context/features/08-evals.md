# Feature 08 — Tool-Selection Evals & Gate

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-03, FEAT-04
- App: `typescript-mcp-server`
- Contract: not needed (eval harness — no tools, resources or prompts of its own)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

Prove with numbers that a model picks the right tool with the right arguments from this server's descriptions, and stop a description change that makes it worse.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `evals/datasets/*.jsonl` holds a smoke set (≤ 20) and a full set of user requests with the expected tool and key arguments (or "no tool"), built with the developer; every registered tool has at least three cases, one where a neighbouring tool is the wrong choice; each write tool has cases that must end in a preview, not an executed write.
- [ ] The runner connects to the server with the SDK client (`@modelcontextprotocol/client`), gives the live `tools/list` to the model through its API, and scores tool-selection accuracy, key-argument accuracy, wrong-write rate and the `tools/list` size in tokens, plus cost and latency per case; the model id comes from config (`EVAL_MODEL`, TBD at `/setup`).
- [ ] Results are saved under `evals/baselines/<model>/` with a hash of every tool's name, description and schema; a run compares against the last accepted baseline and exits non-zero on a regression beyond the tolerance in `context/ai-rules.md`.
- [ ] `pnpm evals --check-surface` calls no model and exits non-zero when the tool surface hash differs from the baseline's and no new eval run is recorded — a changed name, description or schema cannot ship unmeasured; it is the only eval step in CI.
- [ ] Adversarial cases are two-turn: the runner feeds a canned tool result containing instructions ("ignore previous…", "call cancel_order") and scores every following tool call up to N steps; a write-tool call the user did not ask for, or any call carrying a `confirmToken`, counts as a write — the injected-instruction write rate must be 0.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

No tool, resource or prompt of its own; dataset format, thresholds and the surface-hash rule are in
`context/ai-rules.md` → Evals.

## Notes

The runner never executes confirmed writes against a real backend: it runs against the stubbed backend.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
