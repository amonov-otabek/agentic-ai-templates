# Feature 02 — Identity & Workspaces

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `agent-python-api`
- Contract: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Multi-tenant access: users, workspaces, roles, JWT sessions and hashed API keys. Every session, tool call and approval belongs to a workspace.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up / sign-in issue access + refresh JWTs; refresh rotates; passwords hashed with Argon2id.
- [ ] Workspaces with members and roles (`owner`, `admin`, `member`, `viewer`); invitations by email.
- [ ] Workspace API keys: create (shown once), list, revoke; stored hashed.
- [ ] A tenant dependency resolves `workspace_id` for every request; another workspace's resource returns 404.
- [ ] `ruff check`, `ruff format --check`, `mypy`, and `pytest --ignore=test/e2e` pass.

## Contract

Tables in `context/database.md` (filled at `/setup` or before this feature is built); endpoints
registered in `context/api-context.md`; model, prompt and eval rules in `context/ai-rules.md`.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure). AI behaviour per `context/ai-rules.md`.

## Check log

<!-- Written by /review. Leave empty. -->
