# Feature 07 — Limits, Audit & Observability

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-04
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Operators can run the server safely: per-tenant and per-user rate limits, size limits, a complete audit trail of writes, structured logs and metrics.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Tool calls are rate-limited per user and per tenant with Redis counters; over the limit returns an error result `RATE_LIMITED` with the seconds to wait, and one tenant's traffic never consumes another tenant's limit.
- [ ] Request body and tool result size limits are enforced from config for every tool through the shared middleware, not per tool.
- [ ] Every tool call writes one structured log line and one span with request id, user id, tenant id, tool name, duration and outcome; a spec proves arguments, results and tokens are absent.
- [ ] Metrics expose call count, error count by code and latency per tool.
- [ ] The audit module is the single writer of audit entries; if the backend audit endpoint fails, the write tool reports it and the entry is still logged.
- [ ] Behaviour when Redis is down follows `context/database.md` (reads / writes as decided at `/setup`) and is covered by specs.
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
