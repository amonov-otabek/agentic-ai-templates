# Agentic AI Templates

AI backend templates for the build kit (`agentic-features`): each folder is a project starting
point with `CLAUDE.md`, `AGENTS.md`, `context/` (architecture, rules, feature specs, tracker)
and `.claude/skills/` (`setup`, `build`, `review`, `solve`).

| Template | Stack | What it is |
| --- | --- | --- |
| `python-rag-api` | FastAPI · PostgreSQL + pgvector · arq · Voyage embeddings + rerank · Claude (`anthropic`) · Ragas | multi-tenant RAG API: ingestion, hybrid retrieval, cited answers, conversations, guardrails, cost tracking, evals |
| `typescript-rag-api` | Hono · Drizzle + pgvector · BullMQ · Voyage · Claude (`@anthropic-ai/sdk`) | the same RAG API for TypeScript teams |
| `python-agent-api` | FastAPI · Claude Managed Agents · custom tools · approvals · MCP (FastMCP) | multi-tenant agent API: sessions + streaming, business tools, human approval, memory, budgets, scenario evals |
| `python-local-llm-api` | FastAPI · Ollama (GPU Docker) · API keys + quotas · concurrency limiter · OpenAI-compatible routes | private LLM API over open models on your own hardware: model management, chat, embeddings, structured output, usage, per-model evals |
| `typescript-mcp-server` | official MCP SDK v2 (`@modelcontextprotocol/server`) · Express · Streamable HTTP, stateless · OAuth resource server (`jose`) · Zod · Redis | remote MCP server in front of an existing product API: read tools, confirmed write tools, resources, prompts, tenant isolation, limits + audit, tool-selection evals |
| `python-mcp-server` | official MCP SDK v2 (`mcp`) · uvicorn · Streamable HTTP, stateless · OAuth resource server (`PyJWT`) · Pydantic · Redis | the same MCP server for Python teams |

Every AI template adds `context/ai-rules.md` (models, prompts, untrusted content, cost, evals)
and gate 8 — **evals**: a change to a prompt, model, retrieval setting, agent or tool must keep
the eval scores within tolerance of the accepted baseline.

The RAG templates switch providers by config (`LLM_PROVIDER=anthropic|ollama`,
`EMBEDDING_PROVIDER=voyage|ollama`) and export training data (FEAT-11) for the `finetune`
template in `agentic-ml-templates`.

Start: copy a template folder, run `/setup`, then `build FEAT-01`.
Skills are synced from `agentic-features` (`python3 scripts/sync_skills.py`); never edit the copies here.
