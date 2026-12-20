# Feature 05 — Resources

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-02
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

A client can attach stable reference data from the product — status lists, catalogues, a single object by URI — as MCP resources, scoped to the signed-in user's tenant.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Fixed resources (e.g. `ref://order-statuses`) are registered through `defineResource` with a title, description and MIME type and appear in `resources/list` in a stable order.
- [ ] Resource templates (e.g. `product://customers/{customerId}`) appear in `resources/templates/list`; reading one resolves the object through the backend client for the token's tenant.
- [ ] Reading a URI of another tenant, an unknown URI or a malformed id returns the protocol's resource-not-found error (`-32602`), with no hint that the object exists elsewhere.
- [ ] Resource contents are bounded by the same size limit as tool results (`src/limits/output.ts`, from FEAT-02) and carry the correct `mimeType`; text from backend data is returned as content only, never placed in a resource name, title or description.
- [ ] Each resource and template has a tenant-isolation spec.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 05` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

No subscriptions and no list-changed notifications. Resource results keep `cacheScope: "private"`.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
