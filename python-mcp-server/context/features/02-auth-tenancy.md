# Feature 02 — Auth & Tenancy

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `python-mcp-server`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Only a signed-in user of a tenant can reach the MCP endpoint: the server acts as an OAuth 2.1 resource server, and every tool gets the user, tenant and scopes from the validated token.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `GET /.well-known/oauth-protected-resource/mcp` returns the Protected Resource Metadata (`resource`, `authorization_servers`, `scopes_supported`, `bearer_methods_supported`).
- [ ] `POST /mcp` with no token, a bad signature, a wrong issuer, an expired token or a token issued for another audience returns 401 with `WWW-Authenticate: Bearer resource_metadata="…"` — one spec case each.
- [ ] A valid token that lacks the required scope returns 403 `insufficient_scope` naming the needed scope.
- [ ] `app/auth/identity.py` `current_identity()` returns `{ user_id, tenant_id, scopes }` from the validated token only; a token without the tenant claim is refused; no code path reads identity from arguments, headers or `_meta`.
- [ ] `app/auth/backend_identity.py` produces the backend credential in the mode chosen at `/setup` (token exchange, or service credential + signed context); a spec proves the client's own token never appears in a backend request.
- [ ] JWKS keys are fetched off the event loop, cached, and refreshed on an unknown key id; the token and its claims never appear in a log line.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tools, resources and prompts are drafted by `/contract NN` (for each tool: name, purpose,
description text exactly as the model sees it, input schema with every field described, output
shape, read-only or write, backend endpoint, who may call it, how the tenant is taken from the
token) and registered in `context/api-context.md`; Redis keys in `context/database.md`;
description and eval rules in `context/ai-rules.md`.

## Notes

Backend identity (token exchange vs. service credential + signed context) is a developer
decision recorded at `/setup` (`context/architecture.md` → Decisions log); the capability that
uses it is not built until it is decided. This server never issues tokens.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). Tool surface per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
