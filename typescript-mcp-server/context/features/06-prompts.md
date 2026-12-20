# Feature 06 — Prompts

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-03
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

The product ships a small set of reusable prompts (e.g. "summarise this customer", "prepare a shipment status update") that a user picks in their client and that steer the assistant towards the right tools.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Each prompt is one file in `src/mcp/prompts/`, registered through `definePrompt`, with a name, title, description and a Zod `argsSchema` whose fields are all described; prompts appear in `prompts/list` in a stable order.
- [ ] `prompts/get` returns messages built only from the versioned prompt text and the validated arguments; an invalid argument is rejected with the protocol's invalid-params error.
- [ ] A prompt never embeds backend data: it names the tools to call and passes ids, so data arrives later as tool results. Its tenant-isolation spec proves the handler does not call the backend client and returns the same messages for a tenant A and a tenant B identity; an argument containing instruction-like text does not change the instruction part.
- [ ] Prompt text carries a version header and names tools only from the registry (a spec fails on an unknown tool name); changing it re-runs the eval smoke suite (gate 8).
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 06` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

Prompts are user-controlled: they do nothing until a user selects one.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
