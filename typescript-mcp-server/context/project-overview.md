# Project Overview

Planned foundation of the `typescript-mcp-server` template. Every agent reads this before any feature work.

## What we are building

A production-ready **remote MCP (Model Context Protocol) server** (TypeScript / Express, official MCP SDK v2, protocol revision `2026-07-28`): it exposes an EXISTING product backend — a SaaS, CRM, ERP or TMS HTTP API — to AI assistants as tools, resources and prompts. It is a thin, secured layer; it owns no business data.

The objects used in this template (customers, orders, shipments) are neutral examples. `/setup` replaces them with the product's real objects and endpoints.

## Goals

1. Let a user's AI assistant read and change the product on that user's behalf — and only within that user's tenant and permissions.
2. Ship it safe and measurable from the first commit: token validation on every request, tenant isolation, confirmation and audit for every write, untrusted-content handling, and an eval gate on the tool surface.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| MCP endpoint | Streamable HTTP (`POST /mcp`), stateless | MCP clients: AI assistants, IDEs, agent runtimes |
| Protected Resource Metadata | `GET /.well-known/oauth-protected-resource/mcp` | MCP clients discovering the authorization server |
| Health | `GET /health`, `/health/ready` | operators |
| Metrics | `GET /metrics` on `METRICS_PORT` (separate listener, not published) | operators |

## Core flows

1. A client calls `/mcp` without a token, gets 401 with a pointer to the metadata, signs the user in at the product's authorization server and comes back with an access token issued for this server.
2. The assistant lists the tools and calls a read tool; the server validates the token, takes user and tenant from it, calls the backend as that user and returns a bounded, structured result.
3. The assistant calls a write tool; the server returns a preview and a confirmation token; a second call with that token and the same arguments executes once, and an audit entry is written. Whether a person approves in between is up to the client's approval UI — or to the optional input-required step the developer can add per tool.
4. The user attaches a resource or picks a prompt the product ships.
5. Evals measure whether a model picks the right tool with the right arguments before any tool name, description or schema change ships.

## Roles

| Role | Description |
| --- | --- |
| end user | signs in through their MCP client; can do through tools exactly what their scopes and the backend's own permissions allow |
| tenant admin | same, with admin scopes — which scopes exist is set at `/setup` |
| operator | runs the service: config, limits, logs, metrics; has no tool access by role |

## Key constraints

- OAuth 2.1 resource server per the MCP authorization specification; never an authorization server.
- The client's token is never passed to the backend; how the backend is called as the user is decided at `/setup` (`context/architecture.md` → Decisions log).
- The backend is expected to accept an idempotency key on writes: TBD (set at /setup — yes with the header name, or no; `context/architecture.md` → Decisions log).
- Tenant data never crosses tenants — in tool results, resources, caches, Redis keys or logs.
- Backend data is untrusted content for the model that reads it (`context/ai-rules.md`).
- Every change to a tool name, description or schema is measured by the eval suite before it ships.

## In scope (this milestone)

- Feature areas become `context/features/` specs; the first is FEAT-01 (setup).

## Out of scope

- Frontend/UI — this template has none.
- The product backend itself and its authorization server (sibling templates cover backends).
- A stdio entry point (a developer decision); sampling, roots and protocol-level logging.
- The agent or assistant that uses this server.
