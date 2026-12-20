# Feature 03 — Read Tools

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-02
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

An assistant can find and read the user's business objects: list, get and search tools over the backend, paginated and size-capped.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `app/backend/client.py` has one typed method per backend read used here, with a timeout, retry on idempotent reads only, and the envelope parsed into Pydantic models or a typed `BackendError`; the cursor ↔ backend page translation lives in `app/shared/pagination.py`.
- [ ] `search_customers` (example) returns one page — `items` (ids and key fields) and `nextCursor` when more exist — for `limit` 1–50 and an opaque `cursor`; `limit` above the maximum is rejected by the schema; no page number, total or backend paging field reaches the model.
- [ ] `get_order` (example) returns one object as structured output matching its output model, plus the same JSON as a text block; an unknown id returns an error result `NOT_FOUND`.
- [ ] `list_shipments` (example) pages through results with `cursor`; every result is bounded by `respond()` + `app/limits/size.py` (from FEAT-02) — no tool module bounds its own output: long text truncated with a marker, and a list that cannot fit returns `RESULT_TOO_LARGE` telling the model to narrow the query.
- [ ] A backend error becomes an error result through the one mapping: 401 / 403 → `FORBIDDEN`, 404 → `NOT_FOUND`, any other 4xx the backend's `code`, message and `fields`; a timeout or 5xx becomes `BACKEND_UNAVAILABLE`; no stack trace or backend URL reaches the client.
- [ ] Every read tool declares `read_only_hint=True`, has every parameter described, and has no tenant or user parameter — asserted from `tools/list` in a spec.
- [ ] Tenant isolation: for every read tool, a token of tenant A asking for tenant B's object gets `NOT_FOUND` (or an empty page) and the stub backend sees no request for tenant B.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

Customers, orders and shipments are placeholders — `/setup` replaces them with the product's
real objects and backend endpoints. Tool names, descriptions and schemas are contract text:
change them only through `/contract` and re-run the evals (gate 8).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
