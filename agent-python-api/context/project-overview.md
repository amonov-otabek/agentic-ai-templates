# Project Overview

Planned foundation of the `agent-python-api` template. Every agent reads this before any feature work.

## What we are building

A production-ready **agent API** (Python / FastAPI) on Claude Managed Agents: workspaces chat with agents that use this app's business tools and data, with human approval for risky actions, budgets, and evals.

## Goals

1. Ship an AI backend that is safe and measurable from the first commit: tenant isolation,
   untrusted-content handling, cost tracking, and an eval gate.
2. Keep model, prompt and retrieval choices configurable and proven by evals, not by taste.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| HTTP API | REST + SSE (`/api/v1`) | web/mobile clients |
| MCP server | this app's tenant data | the agents |
| API docs | OpenAPI (`/api/docs`) | developers |

## Core flows

1. A user starts a conversation with a named agent; the backend opens a Managed Agents session.
2. The agent reasons, reads data through MCP and calls custom tools that this backend executes.
3. High-risk actions wait for a human approval; the decision is sent back to the session.
4. Events stream to the client; usage and cost are recorded per workspace.
5. Scenario evals measure task success and safety before any agent or tool change ships.

## Roles

| Role | Description |
| --- | --- |
| owner / admin | manage the workspace, members, keys, budgets, approvals |
| member | chat with agents |
| viewer | read-only access |

## Key constraints

- Claude via the official Anthropic SDK; model IDs in config (`context/ai-rules.md`).
- Tenant data never crosses workspaces — in queries, caches, memory or retrieval.
- Every model-backed change is measured by the eval suite before it ships.

## In scope (this milestone)

- Feature areas become `context/features/` specs; the first is FEAT-01 (setup).

## Out of scope

- Frontend/UI (`context/ui-rules.md` / `context/ui-context.md` are inert here).
- Model training or fine-tuning (that belongs to a separate ML template).
