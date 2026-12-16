---
name: configure-redis-client-connections
description: Use when setting up or reviewing a Redis client in application code — connections opened per request, many sequential round trips, KEYS or HGETALL on large data in production, missing or default timeouts, hot keys read on every request, or read-heavy traffic overloading the primary.
source: Redis documentation — "Connection pools and multiplexing", "Pipelining", SCAN, "Client-side caching" (RESP3 tracking), "Production usage" client guides, "Replication"; redis/agent-skills redis-connections and redis-clustering (MIT)
tags: [redis, connection-pooling, pipelining, timeouts, client-side-caching, latency]
related: [design-redis-key-schema, diagnose-redis-latency-and-memory, design-caching-strategy, apply-singleton-pattern, run-load-test]
---

# Configure Redis Client Connections

Reuse connections through a pool or multiplexer, batch independent commands with pipelining, replace whole-keyspace commands with incremental scans, set explicit timeouts, and add client-side caching or replica reads only where the read pattern justifies them.

## Why This Is Best Practice

**Adopted by:** The official Redis client documentation for redis-py, Jedis, Lettuce, go-redis, and NRedisStack prescribes pooling or multiplexing, pipelining, and `SCAN` over `KEYS`; RESP3 client-side caching with server-assisted invalidation is documented by Redis as the way to cut round trips for hot keys.
**Impact:** Redis commands typically execute in microseconds, so network round-trip time and connection setup (TCP, TLS, `AUTH`) dominate latency. Pipelining N independent commands turns N round trips into one. A single `KEYS *` or `HGETALL` on a huge structure blocks every other client while it runs.
**Why best:** Opening a connection per request and issuing commands one at a time is the default in naive code and fails only under load. These are configuration choices made once in a shared client module.

Sources: redis.io/docs — Pools and multiplexing, Pipelining, SCAN, Client-side caching, Replication, client production-usage guides; redis/agent-skills

## Steps

### 1. Create one shared client per process

- **Pool** (redis-py, Jedis, go-redis): size the pool to peak concurrent Redis calls per process; leases block when exhausted, so monitor wait time.
- **Multiplex** (Lettuce, NRedisStack/StackExchange.Redis): one connection shared by all callers; do **not** run blocking commands (`BLPOP`, `XREAD BLOCK`) on it — use a dedicated connection.
Create the client at startup (dependency injection or a module-level singleton), never inside a request handler.

### 2. Set explicit timeouts and retries

Set a short connect timeout (fail fast on dead nodes) and a socket/command timeout matched to the slowest legitimate command on that path. Retry only idempotent commands, with backoff and jitter. Enable health checks or keepalive so half-open connections are detected.

### 3. Pipeline independent commands

When a request issues several commands whose inputs don't depend on each other's results, send them in one pipeline. Use transactional `MULTI`/`EXEC` only when atomicity is required; use Lua/functions when you need read-then-write atomicity. Keep each pipeline bounded (thousands, not millions, of commands) to cap memory on both sides.

### 4. Never walk large data in one command

| Avoid in production | Use |
|---|---|
| `KEYS pattern` | `SCAN` cursor loop with `MATCH`/`COUNT` |
| `SMEMBERS` / `HGETALL` / `ZRANGE 0 -1` on large keys | `SSCAN` / `HSCAN` / `ZSCAN` or ranged reads |
| `LRANGE 0 -1` on long lists | Paginated `LRANGE` |
| `DEL` on huge keys | `UNLINK` |
Blocking pops for queue consumers are fine — always with a timeout.

### 5. Add client-side caching only for read-mostly hot keys

For config, feature flags, or per-request lookups that rarely change, enable RESP3 client-side caching (server-assisted invalidation) with a bounded local size. Skip it for write-heavy or rapidly changing keys — invalidation traffic outweighs the savings.

### 6. Route reads to replicas only when staleness is acceptable

Replicas are asynchronously updated. Send reads that tolerate slight staleness (dashboards, recommendations, cache reads) to replicas; keep read-your-own-writes, balances, locks, and idempotency checks on the primary.

### 7. Load test the configuration

Verify pool size, timeouts, and pipelining under realistic concurrency, including a failover, before production.

## Rules

- One long-lived client per process; never connect per request.
- Explicit connect and command timeouts on every client.
- Pipeline independent commands; transactions only when atomicity is needed.
- No `KEYS`, unbounded `HGETALL`/`SMEMBERS`, or `DEL` of huge keys in production paths.
- No blocking commands on a multiplexed connection.
- Replica reads only for staleness-tolerant data.

## Examples

**Product page.** Handler fetched 30 product hashes sequentially: 30 round trips × ~0.5 ms in-region = 15 ms of pure network wait. One pipeline of 30 `HGETALL`s on small hashes: one round trip.

**Cleanup job outage.** A nightly job ran `KEYS session:*` on 40M keys, blocking Redis for seconds and timing out the API. Rewritten as a `SCAN` loop with `COUNT 1000` and `UNLINK` in pipelined batches.

## Common Mistakes

- **Client constructed in the request handler** — connection churn, TLS handshakes, exhausted file descriptors.
- **Default timeouts of tens of seconds** — a stalled node hangs every request thread.
- **Retrying non-idempotent `INCR`** on timeout — double counts.
- **Huge single pipeline** — memory spike and long head-of-line blocking.
- **`BLPOP` on a shared multiplexed connection** — stalls every caller.

## When NOT to Use

- Choosing data types and key names — use `design-redis-key-schema`.
- Server-side incident triage (memory, slowlog, evictions) — use `diagnose-redis-latency-and-memory`.
- Serverless functions with very short lifetimes — use the provider's connection-reuse pattern or an HTTP-based Redis API instead of large pools.
