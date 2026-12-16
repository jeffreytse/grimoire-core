---
name: design-entity-actor-coordination
description: Use when a stateless or serverless system needs strongly consistent per-entity state or coordination — chat rooms, collaborative documents, game sessions, inventory or booking counters, per-user rate limits, WebSocket fan-out, per-entity timers — and you are choosing between a global lock or database row contention and an actor-per-entity design such as Durable Objects, Orleans grains, or Akka cluster sharding.
source: Carl Hewitt, Peter Bishop, Richard Steiger, "A Universal Modular ACTOR Formalism for Artificial Intelligence" (IJCAI 1973); Bernstein et al., "Orleans — Distributed Virtual Actors for Programmability and Scalability" (Microsoft Research MSR-TR-2014-41); Akka documentation — Cluster Sharding; Cloudflare Durable Objects documentation — "Rules of Durable Objects"; cloudflare/skills durable-objects (Apache-2.0)
tags: [actor-model, stateful-coordination, durable-objects, virtual-actors, consistency, websockets]
related: [apply-shared-state-separation, apply-shared-nothing-architecture, apply-idempotent-operations, apply-edge-function-runtime-patterns, design-event-driven-architecture, design-caching-strategy]
---

# Design Entity Actor Coordination

Model each unit of coordination — one room, document, user, or order — as an addressable single-threaded actor that owns its state, persists before it caches, and schedules its own future work, instead of funnelling all requests through one global coordinator or contended rows.

## Why This Is Best Practice

**Adopted by:** The actor model (Hewitt, 1973) underpins Erlang/OTP and Akka. Microsoft's Orleans introduced "virtual actors" — always addressable by id, activated on demand — used in Halo and Azure services. Akka Cluster Sharding, Dapr actors, and Cloudflare Durable Objects apply the same pattern: one instance per id, single-threaded execution, colocated storage.
**Impact:** One actor per entity gives serialised access to that entity's state without distributed locks, and scales horizontally because entities are independent. A single global coordinator becomes a throughput bottleneck and single point of failure; row-level locking on hot entities produces contention and retries.
**Why best:** Locks and optimistic retries on shared rows push concurrency reasoning into every caller. An actor makes the entity the unit of consistency, so correctness is local and capacity grows with the number of entities.

Sources: Hewitt et al. (1973); Bernstein et al., Orleans (2014); Akka Cluster Sharding docs; Cloudflare "Rules of Durable Objects"; cloudflare/skills durable-objects

## Steps

### 1. Choose the coordination atom

Pick the smallest entity whose state must be consistent: one chat room, one document, one user's quota, one auction. One actor per atom — never one global actor for everything. If the workload is stateless or needs high fan-out of independent requests, do not use actors.

### 2. Route deterministically by name

Derive the actor id from the entity key (`room:123` → same instance every time). Use random ids only when the entity is new and you store the mapping elsewhere. For large hierarchies, use parent/child actors (a tenant actor that tracks its room actors) rather than one actor holding everything.

### 3. Persist first, cache second

The actor may be evicted or restarted at any time. Write to durable storage before updating in-memory state or replying; treat in-memory fields as a cache reconstructible from storage. Group related writes in one transaction, and do not interleave unrelated awaits (external I/O) between writes that must be atomic.

### 4. Keep initialisation and blocking narrow

Run schema setup and state loading once at activation, with the platform's "block other events during init" primitive. Do not hold that block across network I/O or apply it per request — it serialises everything and kills throughput.

### 5. Watch for interleaving at await points

Single-threaded does not mean no races: while the actor awaits an external call, other messages may run. Re-read state after external awaits, or use the platform's input/output gates and transactions; make check-then-act sequences synchronous over local storage.

### 6. Expose typed methods, validate inputs

Prefer typed RPC methods over a generic request router. Validate every message — the actor is a trust boundary for its entity. Authorize the caller before routing to the actor; the actor's address is not a capability.

### 7. Schedule per-entity work with durable timers

Use the actor's durable alarm/reminder for timeouts, renewals, and retries. Many platforms allow one alarm per actor — keep a schedule table in storage and set the alarm to the earliest due item. Make alarm handlers idempotent: they may run more than once.

### 8. Hibernate long-lived connections

For WebSocket-heavy actors, use the platform's hibernation API so idle connections do not keep the actor resident, and store per-connection metadata so it can be restored after wake.

## Rules

- One actor per coordination atom; no global singleton actor.
- Deterministic id from the entity key.
- Durable write before in-memory update or reply.
- In-memory state must be reconstructible.
- No external I/O inside init blocks or between atomic writes.
- Alarm and message handlers are idempotent.
- Authorize before routing to the actor.

## Examples

**Seat booking:** Instead of `SELECT ... FOR UPDATE` on a hot `events` row, each event is an actor `event:{id}`. `reserve(seat, user)` checks and writes the seat in one synchronous storage transaction, then replies. Throughput scales with the number of events; no cross-event locks.

**Per-entity timeout:** A game actor stores `{turnDeadline}` and sets an alarm. On wake it re-reads state; if the turn already advanced, it does nothing (idempotent); otherwise it forfeits the turn and sets the next alarm.

## Common Mistakes

- **One global actor** for all users — a single-threaded bottleneck.
- **State only in memory** — lost on eviction or deploy.
- **Init block around every request** or around external fetches.
- **Assuming no interleaving** across awaits on external calls.
- **Overwriting the single alarm** and losing earlier scheduled work.
- **Treating the actor id as authorization.**

## When NOT to Use

- Stateless request handling — use `apply-edge-function-runtime-patterns`.
- Analytics or queries across many entities — use a database or event stream.
- When sharing can be removed entirely — see `apply-shared-nothing-architecture`.
