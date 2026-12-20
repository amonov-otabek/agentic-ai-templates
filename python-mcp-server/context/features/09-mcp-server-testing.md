# Feature 09 — Testing

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-01 … FEAT-08
- App: `python-mcp-server`
- Contract: not needed (test suite)

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

A fast, self-contained test suite with the backend, the authorization server and Redis stubbed, plus an e2e suite that talks real Streamable HTTP to the in-process app.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly.
- [ ] Tool, resource and prompt specs use the SDK in-process client (`Client(server)`) with a signed-in identity from `test/helpers.py`; the backend is an `httpx2.MockTransport` stub and Redis is `fakeredis` — no network, no model API.
- [ ] Auth specs sign tokens with a local key pair and a local JWKS: valid, expired, wrong issuer, wrong audience, no `exp`, `alg: none`, HS256 signed with the public key, missing `sub`, missing tenant claim, missing scope — each with the exact status and `WWW-Authenticate` value (or the `FORBIDDEN` result for a tool's own scope).
- [ ] Tenant isolation is complete: a meta-spec lists every registered tool, resource, resource template and prompt and fails if one has no tenant-isolation spec.
- [ ] `test/e2e/` enters the app lifespan and uses `Client(streamable_http_client(…))` over `httpx2.ASGITransport`: metadata discovery → 401 → token → list → read tool → preview → confirm → the same confirm again returns the stored result → audit entry seen once by the stubbed backend; and a tenant A token against tenant B data.
- [ ] Coverage ≥ 80% on `auth/`, `mcp/`, `backend/`, `limits/`, `audit/` (the Coverage command); CI runs lint, format check, types, tests, e2e and the eval surface check — no model call.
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
