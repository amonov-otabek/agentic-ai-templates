# Database Context — State this server owns

HARD CONTRACT: this server has **no relational database**. Business data lives in the product
backend and is read and changed only through `src/backend/client.ts`. The only state this
server owns is short-lived and lives in Redis. Feature files reference their keys from this
file; `/review` checks the code against it (gate 7). A change here is a developer decision,
made before the code changes.

> Fill the TBD parts before the first feature that owns a key is built. Each feature's
> `## Contract` names its keys; their format and TTL live here, once.

## Engine and tooling

- Engine: Redis (version TBD at `/setup`), client `ioredis`, one connection from `src/config/redis.ts`
- Migrations: none — keys are created on use and always carry a TTL
- Seeds: none

## Conventions

- Key naming: `mcp:<purpose>:<tenantId>:<…>` — lower-case, colon-separated; the tenant id is
  always the first variable part of a key that holds user or tenant state
- TTL: every key has one; a key without a TTL is a bug
- Values: JSON strings validated with Zod on read; never an access token, never a backend credential
- Personal data: ids only where possible; a stored tool result (idempotency) is the bounded
  result already returned to the same user
- Money: not stored here

## Tables by feature

Redis keys, one `### NN <module>` per feature, in feature order:

```
### NN <module>

| Key pattern | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
```

### 04 write-tools

| Key pattern | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:confirm:<tenantId>:<confirmToken>` | `{ userId, tool, argsHash, state: "pending" \| "done", result? }` | TBD (e.g. 5 min pending; 24 h after execution) | `src/limits/confirm.ts` | the token is random (≥ 128 bits); it is also the idempotency key sent to the backend |

### 07 limits-audit-observability

| Key pattern | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:rl:<tenantId>:<window>` | counter | window length (TBD) | `src/limits/rate-limit.ts` | per-tenant limit |
| `mcp:rl:<tenantId>:<userId>:<window>` | counter | window length (TBD) | `src/limits/rate-limit.ts` | per-user limit |

There are no session or resumability keys: the protocol revision this server speaks has no
sessions.

## Integrity rules (HARD)

- Executing a confirmation is atomic: the `pending` → `done` transition happens in one Redis
  operation (a Lua script or `SET … NX` guard), so two parallel confirmed calls execute the
  backend write once.
- A confirmation is valid only for the same tenant, user, tool and `argsHash` it was created for.
- A counter is incremented and given its TTL atomically.
- Losing Redis loses no business data: pending confirmations expire, limits reset.
- Nothing else is persisted by this server — no files, no local cache of tenant data.

## Migrations log

Dated, newest first: which key pattern changed and which feature asked for it.
