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

- Key naming: `mcp:<tenantId>:<purpose>:<…>` — lower-case, colon-separated, tenant first: every
  key that holds user or tenant state starts `mcp:<tenantId>:`. The one key without a tenant is
  the pending-audit list (it spans tenants; each entry carries its own `tenantId`)
- TTL: every key has one; a key without a TTL is a bug
- Values: JSON strings validated with Zod on read; never the client's access token. A backend
  credential is stored only in the `bx` key below, and only if the developer chose that cache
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
| `mcp:<tenantId>:confirm:<confirmToken>` | `{ userId, tool, argsHash, state: "pending" \| "executing" \| "done", result? }` | TBD (e.g. 5 min pending; 24 h once executing or done) | `src/limits/confirm.ts` | the token is random (≥ 128 bits); it is the idempotency record and the idempotency key sent to the backend |

### 02 auth-tenancy (only if the developer chose to cache exchanged backend tokens)

| Key pattern | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:<tenantId>:bx:<userId>` | the backend-audience token from the token exchange | its remaining lifetime minus a skew | `src/backend/identity.ts` (through `src/limits/`) | default is NO cache; with it, Redis is a secret store (TLS + auth required) |

### 07 limits-audit-observability

| Key pattern | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:<tenantId>:rl:tenant:<window>` | counter | window length (TBD) | `src/limits/rate-limit.ts` | per-tenant limit |
| `mcp:<tenantId>:rl:user:<userId>:<window>` | counter | window length (TBD) | `src/limits/rate-limit.ts` | per-user limit |
| `mcp:audit:pending` | list of audit entries (ids and codes only — never argument values) whose delivery failed | TBD (e.g. 7 days, refreshed on push) | `src/limits/audit-queue.ts` | drained by the retry loop in `src/audit/audit.ts`; bounded length (TBD) — on overflow the oldest entry is dropped and logged at `error` |

There are no session or resumability keys: the protocol revision this server speaks has no
sessions.

## Integrity rules (HARD)

- Claiming a confirmation is atomic: the `pending` → `executing` transition happens in one
  Redis operation (a Lua script), so two parallel confirmed calls send the backend write once.
  `executing` → `done` stores the result (success or the backend's rejection).
- A repeat with a `done` token returns the stored result. A repeat with an `executing` token
  (the first call timed out or crashed — outcome unknown) re-sends the same write with the same
  idempotency key only if the backend honours that key (`/setup` decision); otherwise it
  returns `BACKEND_UNAVAILABLE` and re-sends nothing.
- A confirmation is valid only for the same tenant, user, tool and `argsHash` it was created for.
- A counter is incremented and given its TTL atomically.
- Losing Redis loses no business data: pending confirmations expire, limits reset; undelivered
  audit entries are also in the `error` log (`audit: true`).
- Redis down (default, changeable at `/setup`): write tools fail closed with
  `BACKEND_UNAVAILABLE` and the backend is not called; read tools work without rate limiting.
- Nothing else is persisted by this server — no files, no local cache of tenant data, no
  in-memory queue.

## Migrations log

Dated, newest first: which key pattern changed and which feature asked for it.
