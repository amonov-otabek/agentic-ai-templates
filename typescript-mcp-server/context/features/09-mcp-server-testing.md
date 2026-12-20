# Feature 09 — Testing

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-01 … FEAT-08
- App: `typescript-mcp-server`
- Contract: not needed (test suite)

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

A fast, self-contained test suite plus an e2e suite that boots the real HTTP server and talks to it with the SDK client, against a stubbed backend and locally signed tokens.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Tool, resource and prompt specs use the SDK client in process against the handler's `fetch`, pinned to `2026-07-28`, with an injected identity (`test/helpers.ts`); no spec calls a real backend, authorization server, Redis or model API.
- [ ] Auth specs sign tokens with a local key pair and a local JWKS: valid, expired, wrong issuer, wrong audience, no `exp`, `alg: none`, HS256 signed with the public key, missing `sub`, missing tenant claim, missing scope — each with the exact status and `WWW-Authenticate` value.
- [ ] Tenant isolation is complete: a meta-spec lists every registered tool, resource, resource template and prompt and fails if one has no tenant-isolation spec.
- [ ] E2E (`test/e2e/*.e2e-spec.ts`) boots the HTTP server on a free port (env and the Redis double from `test/setup.ts`) and uses the SDK client (pinned to `2026-07-28`) over Streamable HTTP: metadata discovery → 401 → token → list → read tool → preview → confirm → the same confirm again returns the stored result → audit entry seen once by the stubbed backend.
- [ ] Coverage ≥ 80% on `src/auth/`, `src/backend/`, `src/mcp/`, `src/limits/` and `src/audit/`; CI runs lint, format check, types, build, tests, e2e and the eval surface check — no model call.
- [ ] `pnpm lint`, `pnpm exec tsc --noEmit`, `pnpm build`, and `pnpm test` pass.

## Contract

No tool, resource or prompt of its own.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Untrusted content and evals per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
