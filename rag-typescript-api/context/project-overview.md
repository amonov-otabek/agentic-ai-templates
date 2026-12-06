# Project Overview

Planned foundation of the `rag-typescript-api` template. Every agent reads this before any feature work.

## What we are building

A production-ready **retrieval-augmented generation (RAG) API** (TypeScript / Hono): workspaces upload documents, the service parses, chunks and embeds them into PostgreSQL + pgvector, and answers questions with Claude, citing the exact sources.

## Goals

1. Ship an AI backend that is safe and measurable from the first commit: tenant isolation,
   untrusted-content handling, cost tracking, and an eval gate.
2. Keep model, prompt and retrieval choices configurable and proven by evals, not by taste.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| HTTP API | REST + SSE (`/api/v1`) | web/mobile clients, integrations |
| API docs | OpenAPI (`/api/docs`) | developers |

## Core flows

1. A user uploads documents to a workspace; a background job parses, chunks and embeds them.
2. The user asks a question; hybrid search finds candidate chunks, a reranker orders them.
3. Claude answers from those chunks only, with citations; the answer streams to the client.
4. Follow-ups continue the conversation; feedback and usage are recorded.
5. Evals measure quality on a golden set before any prompt, model or retrieval change ships.

## Roles

| Role | Description |
| --- | --- |
| owner / admin | manage the workspace, members, keys, budgets |
| member | upload documents and ask questions |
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
