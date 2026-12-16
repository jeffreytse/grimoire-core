---
name: design-redis-key-schema
description: Use when designing how an application stores data in Redis — choosing between strings, hashes, sets, sorted sets, lists, streams, or JSON, naming keys, setting TTLs and an eviction policy, avoiding big or hot keys, or planning hash tags so multi-key operations work in Redis Cluster without CROSSSLOT errors.
source: Redis documentation — "Compare data types", "Keys and values" (keyspace), "Key eviction" (maxmemory-policy), EXPIRE, "Redis cluster specification" (hash slots and hash tags); Redis, "Redis Best Practices" guides; redis/agent-skills redis-core and redis-clustering (MIT)
tags: [redis, data-modeling, key-naming, ttl, eviction, redis-cluster, caching]
related: [design-caching-strategy, configure-redis-client-connections, diagnose-redis-latency-and-memory, design-data-model, prevent-redis-unauthorized-access]
---

# Design Redis Key Schema

Model each Redis entity by its access pattern — pick the data type that makes the hot operation O(1) or O(log n), name keys with a consistent `entity:id:attribute` hierarchy, give every non-permanent key a TTL under a deliberate eviction policy, and group keys with hash tags only where multi-key operations require it.

## Why This Is Best Practice

**Adopted by:** Redis's own documentation (data-type comparison, keyspace conventions, eviction policies, cluster specification) and the official Redis client guidance converge on these rules; the colon-separated key convention is used by Redis tooling such as Redis Insight to display keyspace trees.
**Impact:** Redis is memory-bound and single-threaded per shard for command execution. A wrong type (whole objects serialized into strings) multiplies bandwidth and race conditions; a missing TTL grows memory until eviction or OOM; one multi-megabyte "big key" blocks the server when read or deleted; untagged related keys break transactions and Lua scripts in cluster mode.
**Why best:** Treating Redis as a generic key-value blob store ignores the data structures that make it fast. Designing the key schema up front is cheap; renaming keys in production requires dual-reads and migrations.

Sources: redis.io/docs — Compare data types, Keys and values, Key eviction, EXPIRE, Cluster specification; redis/agent-skills

## Steps

### 1. List access patterns per entity

For each entity write the hot reads and writes: "get one field", "increment counter", "top 10 by score", "is member?", "last 50 events", "consume with acknowledgment".

### 2. Pick the type by operation

| Access pattern | Type |
|---|---|
| Single value, counter, flag, lock | String (`INCR`, `SET NX PX`) |
| Object with independently updated fields | Hash (`HSET`/`HGET` per field) |
| Unique membership, set algebra | Set |
| Ranking, time-ordered index, rate windows | Sorted Set (score = rank or timestamp) |
| Recent-N, simple queue | List (`LPUSH` + `LTRIM`) |
| Durable event log, consumer groups | Stream |
| Nested documents with path updates | JSON (if the module is available) |

Avoid serializing a whole object into one string when fields are updated separately — that forces read-modify-write races.

### 3. Name keys consistently

`service:entity:id[:attribute]`, lowercase, colon-separated: `cart:user:1001`, `rate:api:ip:203.0.113.5:60s`. Keep keys short but readable; hash long natural identifiers (URLs) to a digest. Prefix by tenant where tenants must be scanned, flushed, or ACL-restricted separately (`t:42:...`).

### 4. Decide expiry and eviction together

- Every cache or session key gets a TTL at write time (`SET key val EX 3600`), with small random jitter to avoid synchronized mass expiry.
- Choose `maxmemory` and `maxmemory-policy` per instance purpose: `allkeys-lru`/`allkeys-lfu` for pure caches; `volatile-*` when only TTL'd keys may be evicted; `noeviction` for data you cannot lose (writes then fail instead of silently dropping data).
- Don't mix must-keep data and evictable cache on one instance unless the policy reflects that.

### 5. Bound key size and fan-out

Keep collections bounded (`LTRIM`, sorted-set range removal, time-bucketed keys like `events:2025-06-01`). Split very large hashes/sets into buckets. Delete large keys with `UNLINK` (non-blocking) rather than `DEL`.

### 6. Plan for cluster from the start

Redis Cluster places keys by slot (CRC16 of the key mod 16384). Multi-key commands, `MULTI`/`EXEC`, and Lua scripts must touch one slot. Put the shared part in a hash tag — `{user:1001}:profile`, `{user:1001}:cart` — scoped to the entity, not a bare `{1001}`. Tag only keys that are actually used together; over-tagging creates hot slots.

### 7. Document the schema

Keep a table of key patterns, type, TTL, owner service, and expected cardinality next to the code.

## Rules

- Type follows the hot operation, not the data's shape.
- One naming convention per service: lowercase, colon-separated.
- Cache keys always have a TTL; instance has an explicit eviction policy.
- No unbounded collections; no multi-megabyte values on hot paths.
- Hash tags only for keys used together in multi-key operations.

## Examples

**Leaderboard.** `ZADD lb:game:42 <score> user:1001`; top 10 via `ZREVRANGE lb:game:42 0 9 WITHSCORES`; rank via `ZREVRANK` — O(log n), versus sorting a serialized list in the app.

**Session store on a cluster.** `{sess:abc123}:data` (hash, `EX 1800`) and `{sess:abc123}:csrf` (string, same TTL) share a hash tag so logout deletes both atomically in one `MULTI`. Instance policy `volatile-lru`, because the same instance also holds non-expiring feature flags.

## Common Mistakes

- **JSON blob in a string for mutable objects** — lost updates under concurrency.
- **No TTL on cache keys** with `noeviction` — writes start failing at `maxmemory`.
- **Same TTL for millions of keys set at once** — synchronized expiry spikes load on the backing database.
- **Bare numeric hash tags** like `{1001}` — unrelated entities pile onto one slot.
- **`DEL` on a huge key** — blocks the event loop; use `UNLINK`.

## When NOT to Use

- Deciding *whether* and *where* to cache (HTTP, CDN, application tiers) — use `design-caching-strategy` first.
- Data requiring relational queries, joins, or ad-hoc analytics — use a relational store.
- Client connection setup and command batching — use `configure-redis-client-connections`.
