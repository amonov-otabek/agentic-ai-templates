# Feature 11 — Training Data Export

- Feature ID: FEAT-11
- Status: todo
- Depends on: FEAT-06 (conversations), FEAT-07 (guardrails)
- App: `rag-python-api`
- Contract: pending

> Build it with "build FEAT-11"; `/review 11` records what works.

## Goal

Turn real usage into clean training data: export questions, answers, sources and feedback as datasets for fine-tuning an LLM, an embedding model or a reranker — with consent, PII removed and a manifest.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `POST /exports` (owner/admin) queues an export job; `GET /exports`, `GET /exports/:id` report status; the result is a downloadable archive in object storage with a signed, expiring URL.
- [ ] Dataset `sft` (for LLM fine-tuning): JSONL chat records `{messages:[system,user,assistant], meta}` built from answers with a thumbs-up (or all answers, by option), including the retrieved context the answer used.
- [ ] Dataset `retrieval` (for embedding / reranker fine-tuning): JSONL `{query, positive, negatives[]}` where the positive is a cited chunk and hard negatives are retrieved-but-uncited chunks.
- [ ] Dataset `preference`: JSONL `{prompt, chosen, rejected}` from thumbs-up vs thumbs-down answers to similar questions.
- [ ] PII is redacted before export (emails, phones, card numbers, names where detectable); only workspaces with the `training_data_consent` flag can export; every export is recorded in the audit trail with who and what.
- [ ] Every archive has a `manifest.json`: schema version, counts, filters, source date range, content hash — the format `finetune` (agentic-ml-templates) reads.
- [ ] Train / validation / test splits are deterministic (hash of the conversation id), so a conversation never crosses splits.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tables in `context/database.md` (`exports`, the `training_data_consent` workspace flag); endpoints
registered in `context/api-context.md`; dataset formats above are the contract with the
`finetune` template — change them only together.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). AI behaviour per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
