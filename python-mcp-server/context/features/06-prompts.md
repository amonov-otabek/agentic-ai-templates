# Feature 06 — Prompts

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-03
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

A user can start common tasks from their assistant with prompts the product ships: reusable, versioned, with validated arguments.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `prompts/list` returns each shipped prompt with its name, description and described arguments (example: `summarize_customer_activity`, `prepare_shipment_report`).
- [ ] `prompts/get` with valid arguments returns the messages built from the versioned prompt file; a missing or invalid argument is rejected.
- [ ] Arguments are inserted only as delimited user-message data; a spec proves an argument containing instruction-like text does not change the instruction part of the prompt.
- [ ] Prompt text lives in versioned files loaded at boot; a prompt names tools only from the registry (a spec fails on an unknown tool name).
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
