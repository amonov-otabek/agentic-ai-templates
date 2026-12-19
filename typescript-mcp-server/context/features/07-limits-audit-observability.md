# Feature 07 — Limits, Audit & Observability

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-02
- App: `typescript-mcp-server`
- Contract: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

The server protects itself and the backend and leaves a trail: per-tenant and per-user rate limits, size limits, an audit entry for every tool call that changes data, structured logs and metrics.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Rate limits in Redis per tenant and per user (fixed window, limits from config): over the limit a `tools/call` returns `isError` with `RATE_LIMITED` and the seconds to wait, and the backend is not called; when Redis is down the limiter fails closed for write tools and open for read tools.
- [ ] Size limits: request body limit on `/mcp` (413), tool result limit (bytes) enforced in one place (`src/limits/output.ts`) for tools and resources.
- [ ] One pino log line per MCP request with request id, user id, tenant id, method, tool / resource / prompt name, duration and outcome code; a spec proves tool arguments, tool results and the `Authorization` header never appear in logs.
- [ ] `src/audit/` sends audit entries to the backend's audit endpoint; a failed delivery is logged with the entry id and retried from a bounded in-memory queue — it never turns a successful write into an error.
- [ ] `GET /metrics` (private network only) exposes request count, error count by code, latency histogram per tool, rate-limit hits and backend latency.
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
