# Feature 03 — Read Tools

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

An assistant can look things up in the product for the signed-in user: list, get and search the product's objects, with pagination and results small enough for a model's context.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `list_customers` / `list_orders` / `list_shipments` return one page (`limit` 1–50, opaque `cursor`), with `nextCursor` when more exist; each is annotated `readOnlyHint: true`; no page number, total or backend paging field reaches the model.
- [ ] `get_customer` / `get_order` / `get_shipment` return one object by id as `structuredContent` matching the tool's `outputSchema`, plus the same JSON as a text block; an id of another tenant returns `isError` with `NOT_FOUND`.
- [ ] `search_orders` filters by the fields the contract lists (validated allowlist); free-text input is passed to the backend as data, never built into a URL path or a filter expression by hand.
- [ ] Every result is bounded by `src/mcp/define.ts` + `src/limits/output.ts` (from FEAT-02) — no tool file bounds its own output: fields limited to the contract's output shape, long text truncated with a marker, total size under `TOOL_RESULT_MAX_BYTES`; a list that cannot fit returns `RESULT_TOO_LARGE` saying how to narrow the query.
- [ ] A backend error (`{ success:false, error }`) becomes an `isError` result through the one mapping: 401 / 403 → `FORBIDDEN`, 404 → `NOT_FOUND`, any other 4xx the backend's `code`, message and `fields`; a timeout or 5xx becomes `BACKEND_UNAVAILABLE`; no stack trace or backend URL reaches the client.
- [ ] Each tool has a tenant-isolation spec: with a tenant A token the result never contains tenant B data, for every input including ids that belong to B, and the stubbed backend records no call scoped to tenant B.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 03` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

Tool names, descriptions and schemas are contract text: change them only through `/contract` and
re-run the evals (gate 8). The objects here are examples until `/setup` names the real ones.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
