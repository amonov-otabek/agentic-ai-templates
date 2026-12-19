# Feature NN — <Title>

<!-- Copy this file to NN-<module>.md (e.g. 03-billing.md), zero-padded NN matching FEAT-NN.
     Write the Goal and the capabilities (all [ ]), then build it or run /review NN. -->

- Feature ID: FEAT-NN
- Status: todo
- Depends on: FEAT-MM | none
- App: `typescript-mcp-server`
- Contract: pending
- Out of scope: anything ambiguous you explicitly do NOT want built (and which feature owns it)

## Goal

One or two sentences: who can do what when this feature is done.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Capability name (`tool_name`, resource URI or prompt name) — what proves it works
- [ ] Another capability — one line each, small enough to build and test on its own

## Contract

The tool surface, drafted by `/contract NN`: `### Tools` (name, one-line purpose, description
text exactly as the model will see it, input schema with every field described, output shape,
read-only or write, the backend endpoint it calls, who may call it — scope), plus
`### Resources` and `### Prompts` when the feature has them. Every write tool states its
confirmation step and its audit entry; every tool states how the tenant is taken from the
token — never from an argument. Error codes; state keys (from `context/database.md`).

## Notes

Rules and edge cases that remove guesswork: validation, permissions (scope), statuses,
money, what must never happen.

## Implementation home

Where the code lives, per `context/architecture.md` (tool / resource / prompt files, test files).

## Check log

<!-- Written by /review. Leave empty. -->
