# Feature 04 — Write Tools

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-03
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

An assistant can change things in the product for the signed-in user — create, update, cancel — and nothing changes without an explicit confirmation, a second identical call changes nothing twice, and every change is audited.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `create_order` / `update_shipment` / `cancel_order` are annotated `readOnlyHint: false` (and `destructiveHint: true` where they remove or cancel) and each needs its own write scope.
- [ ] Confirmation, always: a call without `confirmToken` changes nothing and returns a preview (what will change, for which object) plus a `confirmToken` bound to the user, tenant, tool and exact arguments, valid for the TTL in `context/database.md`; only a call with that token and the same arguments executes. Whether a tool also requires the input-required (elicitation) step is taken from its locked contract.
- [ ] A changed argument, another user's or tenant's `confirmToken`, an expired or unknown one is rejected with `CONFIRMATION_INVALID` and the backend is not called.
- [ ] Exactly once: `src/limits/confirm.ts` moves the token `pending` → `executing` atomically, sends the write with the token as the backend idempotency key, and stores the result as `done`; two parallel confirmed calls send one write; a repeat with a `done` token returns the stored result without calling the backend.
- [ ] Unknown outcome: a timeout or lost connection on the write returns `BACKEND_UNAVAILABLE` (outcome unknown) and leaves the token `executing`; a repeat follows the `/setup` decision — re-sent with the same idempotency key when the backend honours it, otherwise nothing is re-sent and the result names the read tool to check with. Specs cover both branches.
- [ ] `src/audit/audit.ts` (created here) sends one audit entry to the backend's audit endpoint before the result is returned, and writes one structured log line, for every confirmed call that was sent to the backend or failed trying — success, backend rejection, unknown outcome: user, tenant, tool, target id, outcome, request id — never the argument values. A preview and a `CONFIRMATION_INVALID` call are not audited.
- [ ] With Redis unavailable a write tool returns `BACKEND_UNAVAILABLE` (nothing changed) and the backend is not called.
- [ ] Each write tool has a tenant-isolation spec: a tenant A token can never preview, confirm or change a tenant B object.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 04` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

Writes are never retried automatically by the backend client. Confirmation through the protocol's
input-required result (`inputRequired.elicit`) is an optional addition the developer decides per
tool at `/contract` (`context/architecture.md` → Decisions log); the `confirmToken` flow is
always there. The token proves a second, argument-bound call — not that a person agreed: the
model receives it and can send it back itself (`context/ai-rules.md` → Untrusted content).
Needs the `/setup` answer on the backend idempotency key before lock. Delivery failures of the
audit entry are FEAT-07.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
