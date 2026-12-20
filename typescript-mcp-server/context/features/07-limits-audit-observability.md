# Feature 07 — Limits, Audit & Observability

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-04
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

The server protects itself and the backend and leaves a trail: per-tenant and per-user rate limits, size limits proven for every tool and resource, an audit trail that survives a failed delivery or a crash, structured logs and metrics.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Rate limits in Redis per tenant and per user (fixed window, limits from config), applied in `src/mcp/define.ts` before the handler: over the limit a `tools/call` returns `isError` with `RATE_LIMITED` and the seconds to wait, and the backend is not called; one tenant's traffic never consumes another tenant's limit; when Redis is down the limiter fails closed for write tools and open for read tools (default, changeable at `/setup`).
- [ ] Size limits hold for everything registered: a meta-spec walks `tools/list`, `resources/list` and `resources/templates/list` and proves each one returns `RESULT_TOO_LARGE` or a bounded result for an oversized backend answer — the bound exists in one place (`src/limits/output.ts`), no tool file has its own.
- [ ] One pino log line per MCP request with request id, user id, tenant id, method, tool / resource / prompt name, duration, outcome code and result size, written by `src/mcp/define.ts`; a spec proves tool arguments, tool results and the `Authorization` header never appear in logs.
- [ ] Audit delivery failure: an entry the backend's audit endpoint did not accept is logged at `error` with `audit: true` and pushed to the Redis list `mcp:audit:pending` (`src/limits/audit-queue.ts`); a drain loop retries it with backoff and stops on shutdown; nothing is queued in memory, and a kill -9 between the write and the delivery loses no entry. By default the tool call still returns its result (changeable at `/setup`).
- [ ] `GET /metrics` on `METRICS_PORT` exposes request count, error count by code, latency histogram per tool, rate-limit hits, backend latency and the pending-audit length; a spec proves `GET /metrics` on `PORT` is 404.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

Drafted by `/contract 07` as the tool surface (`### Tools`, plus `### Resources` / `### Prompts`
when the feature has them — `AGENTS.md` → Contract); locked rows go to the registry in
`context/api-context.md`, state keys to `context/database.md`. Example objects (customers,
orders, shipments) are placeholders — `/setup` replaces them with the product's real objects.

## Notes

Personal data: ids are logged, values are not.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
