# Database Context — State This Server Owns

HARD CONTRACT: this server has **no relational database** and owns no business data. Every
business object lives in the product backend. The only state it keeps is the short-lived Redis
keys below; `/review` checks the code against this file (gate 7). A change here is a
developer decision, made before the code changes.

> Fill the TBD parts before the first feature that owns a key is built. Each feature's
> `## Contract` names its keys; their format and TTL live here, once.

## Engine and tooling

- Engine: Redis 7 (`redis` async client, one pool created in `app/config/redis.py`)
- Migrations: none — keys are created on use and expire by TTL
- Seeds: none
- Persistence: not required; losing Redis loses rate-limit windows, pending confirmations and
  stored write results, nothing else

## Conventions

- Key naming: `mcp:<tenant_id>:<purpose>:<…>` — lower-case, colon-separated, tenant first:
  every key that holds user or tenant state starts `mcp:<tenant_id>:`. The one key without a
  tenant is the pending-audit list (it spans tenants; each entry carries its own tenant id)
- Every key has a TTL; no key is written without one
- Values: small JSON validated with Pydantic on read; never the client's access token, never a
  full backend object. A backend credential is stored only in the `bx` key below, and only if
  the developer chose that cache
- Hashes of arguments, not the arguments (they may hold personal data); a stored tool result
  is the bounded result already returned to the same user

## Keys by feature

One `### NN <module>` per feature, in feature order:

### 02 auth-tenancy (only if the developer chose to cache exchanged backend tokens)

| Key | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:<tenant>:bx:<user>` | the backend-audience token from the token exchange | its remaining lifetime minus a skew | `app/auth/backend_identity.py` (through `app/limits/`) | default is NO cache; with it, Redis is a secret store (TLS + auth required) |

### 04 write-tools

| Key | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:<tenant>:confirm:<confirmToken>` | `{ user_id, tool, args_hash, state: "pending" \| "executing" \| "done", result? }` | TBD (e.g. 5 min pending; 24 h once executing or done) | `app/limits/confirm.py` | the token is random (≥ 128 bits); it is the idempotency record and the idempotency key sent to the backend |

### 07 limits-audit-observability

| Key | Value | TTL | Written by | Notes |
| --- | --- | --- | --- | --- |
| `mcp:<tenant>:rl:tenant:<window>` | counter | window length (TBD) | `app/limits/rate_limit.py` | per-tenant tool calls |
| `mcp:<tenant>:rl:user:<user>:<window>` | counter | window length (TBD) | `app/limits/rate_limit.py` | per-user tool calls |
| `mcp:audit:pending` | list of audit entries (ids and codes only — never argument values) whose delivery failed | TBD (e.g. 7 days, refreshed on push) | `app/limits/audit_queue.py` | drained by the retry loop in `app/audit/audit.py`; bounded length (TBD) — on overflow the oldest entry is dropped and logged at `error` |

There are no session or resumability keys: the protocol revision this server speaks has no
sessions.

## Integrity rules (HARD)

1. Claiming a confirmation is atomic: the `pending` → `executing` transition happens in one
   Redis operation (a Lua script), so two parallel confirmed calls send the backend write once.
   `executing` → `done` stores the result (success or the backend's rejection).
2. A confirmation is valid only for the same tenant, user, tool and `args_hash` it was
   created for.
3. A repeat with a `done` token returns the stored result. A repeat with an `executing` token
   (the first call timed out or crashed — outcome unknown) re-sends the same write with the
   same idempotency key only if the backend honours that key (`/setup` decision); otherwise it
   returns `BACKEND_UNAVAILABLE` and re-sends nothing.
4. A counter is incremented and given its TTL atomically.
5. Redis down (default, changeable at `/setup`): write tools fail closed with
   `BACKEND_UNAVAILABLE` and the backend is not called; read tools work without rate limiting.
6. The audit trail is NOT stored here: each entry is sent to the backend's audit endpoint (TBD
   at `/setup`) and written as a structured log line. Only an entry whose delivery failed waits
   in `mcp:audit:pending`; it is also in the `error` log (`audit=True`).
7. Nothing else is persisted by this server — no files, no local cache of tenant data, no
   in-memory queue.

## Migrations log

Dated, newest first: what key changed and which feature asked for it.
