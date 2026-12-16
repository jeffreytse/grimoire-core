---
name: prevent-async-request-waterfalls
description: Use when a page, API route, server component tree, or client view is slow because independent requests run one after another — sequential awaits, awaits placed before cheap guards, nested per-item fetches, a parent component that fetches before its children can start, or the same client request fired by several components.
source: MDN, "Promise.all()" and "Using promises"; React documentation — Suspense, "Server Components" and streaming; Next.js documentation — Data Fetching patterns (parallel and sequential fetching, streaming with loading.js); web.dev, "Optimize Time to First Byte"; SWR and TanStack Query documentation — request deduplication; vercel-labs/agent-skills vercel-react-best-practices async-* and server-parallel-* rules (MIT)
tags: [request-waterfalls, promise-all, parallel-fetching, react-server-components, suspense-streaming, latency, data-fetching]
related: [optimize-react-performance, optimize-react-server-components, profile-web-vitals, design-loading-states, design-caching-strategy]
---

# Prevent Async Request Waterfalls

Start every independent asynchronous operation as early as possible, await it as late as possible, and structure components so their fetches run in parallel and stream independently, so total latency equals the slowest dependency chain instead of the sum of all requests.

## Why This Is Best Practice

**Adopted by:** The Next.js data-fetching guide documents parallel fetching (start promises, then `Promise.all`) and streaming with Suspense as the default pattern; the React team designed Server Components and Suspense so sibling subtrees fetch concurrently. Vercel's React best-practice rules rank waterfall elimination as their single highest-impact category, above bundle size.
**Impact:** A waterfall's latency is the *sum* of its steps; parallel work costs only the *longest* step. Three independent 200 ms calls in series take about 600 ms; started together they take about 200 ms. On the server this directly raises Time to First Byte; on the client it delays every paint that waits on data.
**Why best:** Caching, faster databases, and CDN tuning only shrink each step — they cannot remove the serialization itself. Restructuring the await graph is free at runtime and usually the biggest latency win available.

Sources: MDN, Promise.all; react.dev — Suspense, Server Components; Next.js docs — Data Fetching; web.dev — Optimize TTFB; SWR docs; vercel-labs/agent-skills vercel-react-best-practices

## Steps

### 1. Draw the dependency graph

For the slow handler or page, list every async call and what input it truly needs. Mark calls that need nothing from another call — those are independent and must not wait on each other. Confirm with the network panel or server traces: a staircase of requests is a waterfall.

### 2. Start independent work together

```ts
// Waterfall: 3 round trips
const user = await getUser(id)
const posts = await getPosts(id)
const flags = await getFlags()

// Parallel: 1 round trip
const [user, posts, flags] = await Promise.all([getUser(id), getPosts(id), getFlags()])
```

Use `Promise.allSettled` when one failure must not reject the others.

### 3. Chain partial dependencies instead of awaiting in stages

When B depends on A but C does not, don't `await Promise.all([A, C])` then fetch B — B waits for C needlessly. Create every promise first, chaining only the real dependency:

```ts
const userP = getUser(id)
const profileP = userP.then(u => getProfile(u.profileId))
const [user, config, profile] = await Promise.all([userP, getConfig(), profileP])
```

### 4. Start early, await late

In API routes and server actions, kick off promises at the top and `await` them only where the value is used. Move an `await` into the branch that needs it, so early returns don't pay for data they never read.

### 5. Check cheap synchronous guards first

```ts
// Pays for the flag service even when isAdmin is false
if ((await getFlag('beta')) && isAdmin) { ... }
// Skips the network call on the cold path
if (isAdmin && (await getFlag('beta'))) { ... }
```

Keep the original order only if the guard is expensive, depends on the async value, or side effects must run in a fixed order.

### 6. Parallelize per-item work

For lists, map each item to its *whole* chain, then await once: `await Promise.all(items.map(async i => enrich(await getDetail(i.id))))`. Never `for … of` with `await` inside unless the operations must be sequential (rate limits, ordering).

### 7. Fetch in sibling components, not parent-then-child

In React Server Components, a parent that awaits data and then renders a child that awaits its own data forms a waterfall. Move each fetch into the component that uses it and render them as siblings, or start promises in the parent and pass them down (`use(promise)` in the child).

### 8. Stream with Suspense boundaries

Wrap independently slow sections in `<Suspense fallback={...}>` so the shell renders immediately and each section streams in when ready, instead of blocking the whole page on its slowest query. Place boundaries around regions users perceive as separate.

### 9. Deduplicate client requests

When several client components need the same resource, use a request-deduplicating cache (SWR, TanStack Query, React Query keys) rather than each component calling `fetch` in its own effect.

## Rules

- Independent operations never await each other.
- Create all promises first; await at the point of use.
- Cheap synchronous conditions run before remote calls.
- No `await` inside loops unless order or rate limiting requires it.
- Each component fetches its own data; siblings fetch in parallel.
- Slow regions stream behind their own Suspense boundary.

## Examples

**API route, 3 sequential calls:** `session`, `config`, and `user` were awaited in order (≈ 3 × RTT). Config does not need the session; user does. Rewritten as `sessionP`, `configP`, `userP = sessionP.then(...)`, then one `Promise.all` — latency drops to the longest chain (session → user).

**Dashboard page:** The layout awaited `getTeam()` before rendering `<Stats>` and `<Activity>`, each of which awaited its own query. Moving the team fetch into a sibling and wrapping Stats and Activity in separate Suspense boundaries lets the shell paint immediately and the three queries run concurrently.

## Common Mistakes

- **`await` on every line by habit**, even for unrelated calls.
- **Staged `Promise.all`** that makes a dependent call wait for unrelated work.
- **Awaiting before an early return** that never uses the value.
- **`for` loops with `await`** fetching item details one by one.
- **One Suspense boundary around the whole page**, so the slowest query blocks everything.
- **Parallelizing calls that do depend on each other**, producing race conditions or wrong data.

## When NOT to Use

- Operations that must run in order (writes that depend on prior writes, transactional steps) — keep them sequential.
- Calls to a rate-limited API where bursting causes throttling — use a bounded concurrency pool instead of unbounded `Promise.all`.
- The latency is inside a single slow query — profile the database or service, not the await graph.
