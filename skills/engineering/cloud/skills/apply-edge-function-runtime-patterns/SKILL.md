---
name: apply-edge-function-runtime-patterns
description: Use when writing or reviewing request handlers for isolate-based edge or serverless runtimes (Cloudflare Workers, Vercel and Netlify Edge Functions, Deno Deploy, Lambda@Edge, Fastly Compute) — especially when you see module-level mutable variables, fire-and-forget promises, whole-body buffering, heavy synchronous CPU work, fail-open error handling, or chatty calls to a distant regional database.
source: Cloudflare Workers documentation — "Workers best practices", "How Workers works", platform limits; AWS Lambda Developer Guide — "Best practices for working with AWS Lambda functions" (execution environment reuse); WHATWG Streams Standard; Vercel Edge Runtime documentation; cloudflare/skills workers-best-practices (Apache-2.0)
tags: [edge-computing, serverless, request-isolation, streaming, background-tasks, cloudflare-workers]
related: [apply-serverless-function-security, design-serverless-observability, apply-twelve-factor-app, design-serverless-cost-protection, apply-shared-state-separation, design-entity-actor-coordination]
---

# Apply Edge Function Runtime Patterns

Write edge and isolate-based handlers that keep request state out of global scope, tie every promise to a lifetime, stream unbounded bodies, stay within CPU and memory limits, fail closed, and run close to the data they query.

## Why This Is Best Practice

**Adopted by:** Cloudflare's Workers best practices flag module-level request state, floating promises, unbounded `response.text()`, and `passThroughOnException` as anti-patterns; AWS's Lambda best practices tell developers that the execution environment is reused and must not hold user-specific data; Vercel, Netlify, and Deno document the same isolate reuse and CPU/memory limits for their edge runtimes.
**Impact:** Runtimes reuse one isolate for many requests, so a module-level `let currentUser` leaks one user's data into another's response. Promises not awaited or registered with the platform are cut off when the response ends — lost analytics, cache writes, and webhooks with no error. Buffering an unbounded body against a fixed memory limit (128 MB on Workers) crashes on large inputs.
**Why best:** These runtimes trade a long-lived process for instant start-up and global placement. Code written as if it owned a server gets intermittent, load-dependent failures that do not reproduce locally.

Sources: Cloudflare Workers docs (developers.cloudflare.com/workers/best-practices/); AWS Lambda Developer Guide; WHATWG Streams Standard; Vercel Edge Runtime docs; cloudflare/skills workers-best-practices

## Steps

### 1. Keep request state out of module scope

Module scope is shared across requests in the same isolate. Allowed there: constants, immutable config, compiled schemas, lazily-created clients that are safe to share. Not allowed: anything assigned inside a handler (current user, tenant, request id, per-request caches). Pass request state through arguments.

### 2. Give every promise a lifetime

Each async call must be awaited, returned, or registered with the platform's background-work API (`ctx.waitUntil()` on Workers and Vercel, equivalent elsewhere). Use background registration for work the response does not need (analytics, cache fills). Enable a floating-promise lint rule. Do not detach platform methods (`const { waitUntil } = ctx` loses its receiver).

### 3. Stream large or unbounded bodies

Pass `response.body` through, or pipe through a `TransformStream`, instead of `await res.text()` / `arrayBuffer()` on data of unknown size. Buffer only bounded payloads (known-size JSON, small config). Enforce request size limits before reading.

### 4. Respect CPU and wall-clock budgets

Heavy synchronous work (large JSON parsing, crypto loops, image processing) can hit per-request CPU limits. Chunk it, move it to a queue or durable workflow, or use WebAssembly. Return `202 Accepted` and finish long work asynchronously.

### 5. Place compute near the data it chats with

Edge placement helps when the handler is mostly cache or static work. A handler making several sequential queries to one regional database pays the round trip per query — run it in or near the database's region (smart/explicit placement, regional functions), use a connection pool or HTTP-based driver, or batch queries.

### 6. Fail closed with explicit errors

Wrap handlers in try/catch and return structured error responses with logs. Avoid "pass through to origin on exception" as general error handling — it hides failures and can bypass the edge's security checks.

### 7. Use runtime-native primitives for security

Web Crypto `crypto.randomUUID()` / `getRandomValues()` for tokens, never `Math.random()`. Compare secrets in constant time (hash both to a fixed length, then a timing-safe compare). Keep secrets in the platform's secret store, not source or config.

### 8. Call internal services over private bindings

Use service bindings, internal RPC, or private networking for worker-to-worker and platform-service calls rather than public URLs or the provider's REST API.

## Rules

- No mutable request state at module scope.
- Every promise is awaited, returned, or registered for background completion.
- Stream anything whose size you do not control.
- Offload work that can exceed the CPU budget.
- Co-locate chatty data access with the database.
- Fail closed with explicit error responses.
- Cryptographic randomness and constant-time comparison for secrets.

## Examples

**Cross-request leak:**
```ts
// Bad — shared across requests in the isolate
let tenant: string;
export default { async fetch(req) { tenant = req.headers.get("x-tenant")!; return handle(); } };

// Good — passed explicitly
export default { async fetch(req, env, ctx) { return handle(req.headers.get("x-tenant")!, env); } };
```

**Dropped webhook:** `fetch(webhookUrl, {...})` with no `await` after the response returns sometimes never arrives. Fix: `ctx.waitUntil(fetch(webhookUrl, {...}))`.

**Regional DB:** An edge handler makes five sequential queries to a Postgres in one region; p50 latency from distant users is dominated by round trips. Moving the handler next to the database cut the chain to five local round trips plus one long-haul hop.

## Common Mistakes

- **Module-level caches keyed by nothing** — the last request's data served to the next.
- **Fire-and-forget logging** that silently disappears under load.
- **`await req.json()` on uploads** with no size check.
- **Assuming edge is always faster** for database-heavy handlers.
- **Fail-open fallbacks** that route errors to an origin without the edge's auth checks.

## When NOT to Use

- Long-running servers or containers with one process per tenant — standard server patterns apply.
- Stateful coordination (chat rooms, counters, locks) — use `design-entity-actor-coordination`.
- IAM and secrets design for functions — use `apply-serverless-function-security`.
