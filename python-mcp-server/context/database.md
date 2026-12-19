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
  idempotency records, nothing else

## Conventions

- Key prefix: `mcp:<tenant_id>:…` — every key carries the tenant id from the token
- Every key has a TTL; no key is written without one
- Values: small JSON; never an access token, never a secret, never a full backend object
- Hashes of arguments, not the arguments (they may hold personal data)

## Keys by feature

One `### NN <module>` per feature, in feature order:

### 04 write-tools

| Key | Value | TTL | Notes |
| --- | --- | --- | --- |
| `mcp:<tenant>:confirm:<token>` | `{ user_id, tool, args_hash }` | TBD (default 300 s) | single use — deleted when redeemed; only for clients without elicitation |
| `mcp:<tenant>:idem:<user>:<tool>:<args_hash>` | `{ status, result_ref }` | TBD (default 600 s) | set with NX before the backend call; a repeat within the window returns the first outcome |

### 07 limits-audit-observability

| Key | Value | TTL | Notes |
| --- | --- | --- | --- |
| `mcp:<tenant>:rl:tenant:<window>` | counter | window length | per-tenant tool calls |
| `mcp:<tenant>:rl:user:<user>:<window>` | counter | window length | per-user tool calls |

## Integrity rules (HARD)

1. A confirm token is redeemed atomically (get-and-delete) and only by the same user, tenant,
   tool and argument hash that created it.
2. An idempotency key is claimed before the backend call (`SET NX`); the write runs only for the
   caller that claimed it.
3. If Redis is down: read tools still work without rate limiting only if `/setup` chose
   fail-open (TBD — recommended: fail closed for writes, fail open for reads); write tools fail
   with `BACKEND_UNAVAILABLE`.
4. The audit trail is NOT stored here: each entry is sent to the backend's audit endpoint (TBD
   at `/setup`) and written as a structured log line.

## Migrations log

Dated, newest first: what key changed and which feature asked for it.
