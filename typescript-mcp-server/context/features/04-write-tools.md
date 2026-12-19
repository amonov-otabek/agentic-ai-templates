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
- [ ] Confirmation: a call without `confirmToken` changes nothing and returns a preview (what will change, for which object) plus a `confirmToken` bound to the user, tenant, tool and exact arguments, valid for the TTL in `context/database.md`; only a call with that token and the same arguments executes, and it executes once.
- [ ] A changed argument, another user's or tenant's `confirmToken`, an expired or unknown one is rejected with `CONFIRMATION_INVALID` and the backend is not called.
- [ ] Idempotency: the `confirmToken` is the idempotency key — it is sent to the backend with the write and the result is stored in Redis under it; repeating the same confirmed call (a client retry) returns the stored result and does not call the backend again.
- [ ] Every executed write (success or failure) sends one audit entry to the backend's audit endpoint and one structured log line: user, tenant, tool, target id, outcome, request id — never the argument values.
- [ ] Each write tool has a tenant-isolation spec: a tenant A token can never preview, confirm or change a tenant B object.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 04` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

Writes are never retried automatically by the backend client. Confirmation through the protocol's
input-required result (`inputRequired.elicit`) is an optional addition and a developer decision
(`context/architecture.md` → Decisions log); the `confirmToken` flow is always there.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
