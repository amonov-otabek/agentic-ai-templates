# Feature 05 — Resources

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-03
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

An assistant can attach stable reference data as context: fixed resources and resource templates backed by the backend.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] A fixed resource (example: the order-status catalogue) is listed by `resources/list` and read with its declared MIME type.
- [ ] A resource template (example: `customer://{customer_id}`) is listed by `resources/templates/list` and returns the object for the token's tenant; an unknown id is a not-found error.
- [ ] Resource contents are size-capped and contain only the fields in the contract; backend text is returned as content, never placed in the resource name or description.
- [ ] Tenant isolation: a token of tenant A reading a template URI of tenant B's object gets not-found and the stub backend sees no request for tenant B.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
