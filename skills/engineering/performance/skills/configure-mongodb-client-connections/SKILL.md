---
name: configure-mongodb-client-connections
description: Use when creating or reviewing MongoDB driver client setup — a new MongoClient per request or per serverless invocation, pool sizes copied from a blog post, connection-count alarms on the cluster, waitQueue timeouts or "connection pool cleared" errors under load, or hanging operations with no socket or server-selection timeout.
source: MongoDB documentation, "Connection Pool Overview" and "Tuning Your Connection Pool Settings" (mongodb.com/docs/manual/administration/connection-pool-overview); MongoDB driver documentation, "Connection Options"; MongoDB Atlas docs, "Manage Connections with AWS Lambda"; mongodb/agent-skills mongodb-connection (Apache-2.0)
tags: [mongodb, connection-pooling, serverless, timeouts, database-clients, performance]
related: [configure-redis-client-connections, configure-postgres-production-guardrails, optimize-mongodb-query-indexes, calculate-capacity-plan]
---

# Configure MongoDB Client Connections

Create one long-lived MongoClient per process, size its pool from measured concurrency and the cluster's connection budget, and set explicit timeouts — justifying every non-default value from the deployment context.

## Why This Is Best Practice

**Adopted by:** MongoDB's official connection-pool guidance and its driver specifications (Connection Monitoring and Pooling, Server Discovery and Monitoring); MongoDB's agent skill opens with "never add pool or timeout settings without first understanding the application's context".
**Impact:** Opening a connection costs a TCP handshake, TLS, and authentication; each open connection also consumes server memory. Creating a client per request multiplies both; an oversized pool across many instances exhausts the cluster's connection limit; missing timeouts turn a network blip into stuck requests.
**Why best:** Connection settings are a capacity calculation, not a style choice. Deriving them from concurrency × latency and the server limit gives predictable behavior and makes the reasoning reviewable.

Sources: MongoDB docs, Connection Pool Overview and Tuning; MongoDB driver Connection Options; Atlas docs, AWS Lambda connections; mongodb/agent-skills mongodb-connection

## Steps

### 1. Gather context before changing anything

Deployment type (long-running server, serverless, batch/analytics), number of app instances or max concurrent function instances, peak concurrent operations per instance, typical operation latency, topology (replica set, sharded via mongos), and the cluster's connection limit.

### 2. Create the client once and reuse it

Instantiate the MongoClient at process start (in serverless, at module scope outside the handler so warm invocations reuse it). Do not close it after each request; close only on shutdown.

### 3. Size maxPoolSize from measured concurrency

Start from `pool ≈ ops/sec × average op duration (s)`, plus headroom (10–20%). If latency varies widely, start conservative, observe pool wait times, and adjust. Faster queries reduce the pool you need — optimize slow queries before growing pools.

### 4. Check the cluster-wide budget

`total ≈ app instances × (maxPoolSize + monitoring connections) × members the driver connects to`. Drivers also open monitoring connections to each replica set member. Keep the total comfortably under the server or tier limit, leaving room for deploy overlap and admin tools.

### 5. Apply a profile for the workload

| Workload | Guidance |
|---|---|
| Serverless functions | Small `maxPoolSize` (single digits), `minPoolSize: 0`, short `maxIdleTimeMS` |
| Long-running OLTP server | Default or measured `maxPoolSize`, modest `minPoolSize` to absorb spikes, `maxIdleTimeMS` in minutes |
| Analytics / batch | Pool matching concurrent heavy operations; `socketTimeoutMS` well above the slowest legitimate operation |
| Bursty traffic | Higher ceiling, keep `maxConnecting` low to avoid connection storms, `waitQueueTimeoutMS` to fail fast when exhausted |

### 6. Set explicit timeouts

`serverSelectionTimeoutMS` (fail fast during failover), `connectTimeoutMS`, `socketTimeoutMS` or the driver's operation timeout (`timeoutMS` in newer drivers), and server-side `maxTimeMS` on expensive operations. Make sure intermediate load balancers and NAT gateways do not drop idle connections sooner than `maxIdleTimeMS`.

### 7. Document and monitor

Comment each non-default value with its reason. Monitor pool checkout wait time, pool-cleared events, and server `connections.current` against the limit.

## Rules

- NEVER create a MongoClient per request or per function invocation.
- NEVER set pool or timeout values without stating the context-based reason.
- ALWAYS check total connections across all instances against the cluster limit.
- ALWAYS set server-selection and operation timeouts explicitly in production.
- Fix slow queries before enlarging the pool.

## Examples

**Lambda connection storm:** Each invocation created a new client with default pool settings; at a few hundred concurrent functions the cluster hit its connection limit. Moving the client to module scope with `maxPoolSize: 5, minPoolSize: 0, maxIdleTimeMS: 15000` cut connections to roughly concurrent instances × a small pool.

**API server sizing:** Peak 400 ops/s at 50 ms average ≈ 20 concurrent operations per instance → `maxPoolSize: 30` (headroom), `minPoolSize: 5`. Twelve instances × (30 + monitoring) stays well within the cluster limit.

## Common Mistakes

- **Huge `maxPoolSize` "to be safe"**, multiplied across dozens of instances.
- **`minPoolSize` high on serverless**, keeping idle connections alive for every cold instance.
- **No timeouts**, so failover pauses turn into hung requests.
- **Treating pool exhaustion as a pool-size problem** when slow queries hold connections.
- **Closing the client in a `finally` block** after every request.

## When NOT to Use

- Query latency caused by missing indexes — use `optimize-mongodb-query-indexes`.
- Redis or PostgreSQL clients — use `configure-redis-client-connections` or `configure-postgres-production-guardrails`.
- Local development scripts where defaults are fine.
