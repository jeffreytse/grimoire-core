---
name: diagnose-redis-latency-and-memory
description: Use when Redis latency spikes, commands time out, memory approaches maxmemory, evictions or OOM errors appear, the cache hit ratio drops, connections are rejected, or when setting up the Redis metrics and alerts that would catch these before users do.
source: Redis documentation — "Diagnosing latency issues", "Latency monitoring" (LATENCY DOCTOR), SLOWLOG, INFO, "Memory optimization", MEMORY DOCTOR/USAGE, redis-cli --bigkeys/--memkeys; Brendan Gregg, USE method (2012); redis/agent-skills redis-observability (MIT)
tags: [redis, latency, memory, monitoring, slowlog, incident-triage, cache-hit-ratio]
related: [configure-redis-client-connections, design-redis-key-schema, design-application-observability, write-sre-runbook, design-caching-strategy]
---

# Diagnose Redis Latency and Memory

Separate client-side, network, command, and server-side causes of Redis slowness using the built-in `SLOWLOG`, `LATENCY`, `INFO`, and `MEMORY` tools, and keep a small set of metrics and alerts that surface memory pressure, evictions, and blocked clients early.

## Why This Is Best Practice

**Adopted by:** The Redis documentation's latency-diagnosis guide prescribes this sequence (intrinsic latency, slow commands, fork/persistence, swapping, expiry storms); Prometheus `redis_exporter`, Datadog, and cloud provider dashboards export the same `INFO` fields this skill alerts on.
**Impact:** Because Redis executes commands on one main thread, a single O(N) command over a big key delays every other client. Memory at `maxmemory` either evicts data (cache misses cascade to the database) or rejects writes with `noeviction`. Fork for RDB/AOF rewrite can stall a large instance on hosts without enough free memory.
**Why best:** Guessing ("add a replica", "bigger instance") often misses the cause — one big key or a `KEYS` call. The built-in tools identify the exact command and key in minutes.

Sources: redis.io/docs — Diagnosing latency, Latency monitor, SLOWLOG, INFO, Memory optimization; Gregg, "The USE Method" (2012); redis/agent-skills

## Steps

### 1. Locate the latency: client, network, or server

Compare application-observed latency with server-side command time. If `SLOWLOG` is empty but clients see slowness, suspect the client (pool exhaustion, sequential round trips), network, or TLS handshakes per request — see `configure-redis-client-connections`. `redis-cli --latency` from the app host measures round-trip baseline; `--intrinsic-latency` on the server measures host/VM jitter.

### 2. Find slow commands

`SLOWLOG GET 25` shows command, arguments, and duration (microseconds) above `slowlog-log-slower-than`. Look for `KEYS`, `HGETALL`/`SMEMBERS`/`LRANGE 0 -1` on large keys, `DEL` of huge keys, heavy Lua scripts, and `SORT`.

### 3. Check latency events

Enable `latency-monitor-threshold` and run `LATENCY DOCTOR` / `LATENCY LATEST` to attribute spikes to `fork`, `expire-cycle`, `aof-fsync`, or `command` events.

### 4. Find big and hot keys

Run `redis-cli --bigkeys` and `--memkeys` (sampling, safe-ish on replicas) and `MEMORY USAGE <key>` for suspects; `--hotkeys` requires an LFU eviction policy. Split big keys into buckets and bound collections.

### 5. Diagnose memory pressure

From `INFO memory`: `used_memory` vs `maxmemory`, `mem_fragmentation_ratio` (much above 1 means fragmentation; below 1 means swapping), `used_memory_rss`. From `INFO stats`: `evicted_keys`, `expired_keys`. Run `MEMORY DOCTOR` for a summary. Fixes: TTLs on cache keys, compact encodings for small hashes/sets, an appropriate `maxmemory-policy`, active defragmentation, or more memory/shards.

### 6. Check persistence and fork cost

Large instances forking for `BGSAVE`/AOF rewrite need copy-on-write headroom; check `latest_fork_usec` in `INFO stats`. Disable transparent huge pages on the host as the Redis docs recommend; schedule persistence on replicas where appropriate.

### 7. Check connections

`INFO clients`: `connected_clients`, `blocked_clients`; `INFO stats`: `rejected_connections`. `CLIENT LIST` shows idle and high-output-buffer clients (slow consumers, large pub/sub backlogs).

### 8. Monitor continuously

Export and alert on: memory > ~80% of `maxmemory`, `evicted_keys` rate > 0 on non-cache instances, hit ratio (`keyspace_hits / (hits + misses)`) dropping from baseline, `rejected_connections` > 0, sustained `blocked_clients`, replication lag/link down, and last successful persistence age vs RPO.

## Rules

- Rule out client and network before tuning the server.
- Check `SLOWLOG` and big keys before scaling hardware.
- Alert on evictions and memory, not CPU alone.
- Use sampling tools (`--bigkeys`, `SCAN`) — never `KEYS` — during triage.
- Hit-ratio alerts compare against the service's own baseline, not a universal number.

## Examples

**p99 spikes every few minutes.** `SLOWLOG` showed `ZRANGE leaderboard 0 -1` on a 2M-member sorted set from an admin export. Replaced with paginated `ZRANGE ... LIMIT` reads on a replica; spikes stopped.

**Evictions on a "database" instance.** `evicted_keys` climbing on an instance holding sessions and job state with `allkeys-lru` — live sessions were evicted. Split caches onto their own instance; set `noeviction` plus memory alerts on the stateful one.

## Common Mistakes

- **Adding replicas for a single slow command** — the primary still blocks.
- **Ignoring fragmentation** — `used_memory` looks fine while RSS hits the container limit.
- **Running `MONITOR` on a busy production instance** — it can significantly reduce throughput.
- **Alerting on a fixed hit-ratio threshold for every service** — workloads differ.
- **Leaving THP enabled** on Redis hosts.

## When NOT to Use

- Designing keys and types for a new service — use `design-redis-key-schema`.
- Managed services where host-level checks (THP, fork) are the provider's responsibility — focus on commands, keys, and memory policy.
- General application performance work unrelated to Redis.
