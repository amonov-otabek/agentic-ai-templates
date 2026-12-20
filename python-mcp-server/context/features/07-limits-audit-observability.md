# Feature 07 — Limits, Audit & Observability

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-04
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Operators can run the server safely: per-tenant and per-user rate limits, size limits proven for every tool and resource, an audit trail that survives a failed delivery or a crash, structured logs and metrics.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Rate limits in Redis per tenant and per user (fixed window, limits from config), applied in `app/mcp/middleware.py` before the tool runs: over the limit a `tools/call` returns the error result `RATE_LIMITED` with the seconds to wait, and the backend is not called; one tenant's traffic never consumes another tenant's limit; when Redis is down the limiter fails closed for write tools and open for read tools (default, changeable at `/setup`).
- [ ] Size limits hold for everything registered: a meta-spec walks `tools/list`, `resources/list` and `resources/templates/list` and proves each one returns `RESULT_TOO_LARGE` or a bounded result for an oversized backend answer — the bound exists in one place (`app/limits/size.py`, with the middleware's hard cap), no tool module has its own.
- [ ] One structured log line and one span per MCP request with request id, user id, tenant id, method, tool / resource / prompt name, duration, outcome code and result size, written by the middleware; a spec proves arguments, results and the `Authorization` header are absent.
- [ ] Audit delivery failure: an entry the backend's audit endpoint did not accept is logged at `error` with `audit=True` and pushed to the Redis list `mcp:audit:pending` (`app/limits/audit_queue.py`); a drain loop retries it with backoff and stops on shutdown; nothing is queued in memory, and a kill -9 between the write and the delivery loses no entry. By default the tool call still returns its result (changeable at `/setup`).
- [ ] `GET /metrics` on `METRICS_PORT` exposes request count, error count by code, latency histogram per tool, rate-limit hits, backend latency and the pending-audit length; a spec proves `GET /metrics` on the main port is 404.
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
