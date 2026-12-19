# Feature 02 — API Keys & Admin Access

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `python-local-llm-api`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Control who can call the models: hashed service API keys with per-key model allowlists and quotas, and JWT sign-in for admins.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Admin sign-in issues access + refresh JWTs; passwords hashed with Argon2id.
- [ ] Service keys: create (shown once), list (prefix only), rotate, revoke; stored hashed; each has allowed models and a daily token quota.
- [ ] Requests without a valid key → 401; a key calling a model it may not use → 403.
- [ ] Per-key rate limits (Redis) on chat and embeddings.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

See `context/architecture.md` and `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
