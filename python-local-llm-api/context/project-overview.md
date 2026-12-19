# Project Overview

Planned foundation of the `python-local-llm-api` template. Every agent reads this before any feature work.

## What we are building

A production-ready **private LLM API** (Python / FastAPI) in front of Ollama: your own chat,
embeddings and structured-output service running open models on your own hardware, with API
keys, quotas, usage tracking and evals. Data never leaves your servers.

## Goals

1. Give products a safe, measurable API over local models: auth, limits, GPU protection,
   usage and an eval gate.
2. Make models swappable and provable: pinned tags, an allowlist, and a baseline per model —
   including models produced by the `finetune` template.

## Platforms

| Surface | Tech | Who uses it |
| --- | --- | --- |
| HTTP API | REST + SSE (`/api/v1`) | backend services, the RAG templates (`LLM_PROVIDER=ollama`) |
| OpenAI-compatible API | `/v1/chat/completions`, `/v1/embeddings` | existing OpenAI-client code |
| Admin API | model management, keys, usage | operators |

## Core flows

1. An operator pulls or registers a model and adds it to the allowlist after its evals pass.
2. A client calls chat or embeddings with an API key; the request waits in a bounded queue if the GPU is busy.
3. Tokens stream back; usage and speed are recorded; quotas apply per key.
4. A fine-tuned model arrives as GGUF + Modelfile, is registered, evaluated against the base model, then allowed.

## Roles

| Role | Description |
| --- | --- |
| admin | manage models, keys, quotas, see all usage |
| service key | call chat / embeddings within its quota |

## Key constraints

- Ollama is never exposed directly; this API is the only door.
- Open-model licences differ (some forbid commercial use) — each allowed model records its licence.
- Capacity is finite: every generation is limited and queued.

## In scope (this milestone)

- Feature areas become `context/features/` specs; the first is FEAT-01 (setup).

## Out of scope

- Frontend/UI. Training or fine-tuning (see `agentic-ml-templates`). RAG (see `python-rag-api`).
