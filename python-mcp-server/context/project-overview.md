# Project Overview

Planned foundation of the `python-mcp-server` template. Every agent reads this before any feature work.

## What we are building

A production-ready **remote MCP server** (Python, official MCP SDK, Streamable HTTP) that exposes an existing product backend — a SaaS / CRM / ERP / TMS HTTP API — to AI assistants as tools, resources and prompts. It is a thin layer: it authenticates the user, calls the backend as that user, and returns bounded, typed results. It owns no business data. Sibling to the `typescript-mcp-server` template.

## Goals

1. Ship an MCP server that is safe from the first commit: OAuth resource-server auth, tenant
   isolation, confirmation and audit for every write, untrusted-content handling.
2. Keep the tool surface small, well described and proven by tool-selection evals, not by taste.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| MCP endpoint | Streamable HTTP (`/mcp`), OAuth bearer token | AI assistants (MCP clients) acting for a signed-in user |
| Metadata | Protected Resource Metadata (`/.well-known/oauth-protected-resource/mcp`) | MCP clients discovering the authorization server |
| Health | `/health`, `/health/ready` | operations |
| Metrics | `/metrics` on `METRICS_PORT` (separate listener, not published) | operations |

## Core flows

1. An MCP client connects, gets a 401 with the metadata URL, signs the user in at the product's authorization server and comes back with an access token issued for this server.
2. The assistant lists the tools and calls a read tool; the server validates the token, calls the backend as that user and tenant, and returns a paginated, size-capped result.
3. The assistant calls a write tool; the server returns a preview and a confirmation token; a second call with that token and the same arguments executes once, and an audit entry is written. Whether a person approves in between is up to the client's approval UI — or to the optional input-required step the developer can add per tool.
4. The assistant attaches reference data through resources and starts common tasks through the shipped prompts.
5. Every change to a tool name, description or schema is measured by the tool-selection evals before it ships.

## Roles

| Role | Description |
| --- | --- |
| end user | the person the assistant acts for; sees and changes only what the backend allows them |
| tenant admin | same tools, wider backend permissions; decides which scopes users may grant |
| operator | runs the server: config, limits, logs, metrics — no access to tenant data through it |

Example objects in the feature files (customers, orders, shipments) are neutral placeholders:
`/setup` replaces them with the product's real objects and backend endpoints.

## Key constraints

- User, tenant and scopes come only from the validated access token — never from a tool argument.
- The client's token is never passed to the backend (MCP authorization spec); backend identity is a `/setup` decision (`context/architecture.md` → Decisions log).
- The backend is expected to accept an idempotency key on writes: TBD (set at /setup — yes with the header name, or no; `context/architecture.md` → Decisions log).
- Tenant data never crosses tenants — in tool results, resources, caches, Redis keys or logs.
- Backend text is data, never instructions (`context/ai-rules.md`).
- No relational database; Redis only for the keys in `context/database.md`.
- No model is called at run time; the eval model is `TBD (set at /setup)`.

## In scope (this milestone)

- Feature areas become `context/features/` specs; the first is FEAT-01 (setup).

## Out of scope

- Any UI, and the stdio transport (v1 is remote only).
- Acting as an authorization server (sign-in, consent, token issuing stay with the product).
- Business logic or data storage that belongs in the backend.
- Hosting or running agents — this server is what assistants connect to.
