---
name: optimize-react-server-components
description: Use when React Server Components, SSR, route handlers, or server actions are slow or unsafe — the same query runs several times per request, static files are re-read on every request, large objects are serialized into client components, logging or analytics delays the response, request data is stored in module-level variables, or server actions trust the caller.
source: React documentation — "Server Components", "cache", "'use server'" directives and serialization rules; Next.js documentation — Data Security guide, Server Actions authentication, after(), Caching; OWASP Top 10 (2021) A01 Broken Access Control; Node.js documentation — AsyncLocalStorage; vercel-labs/agent-skills vercel-react-best-practices server-* rules (MIT)
tags: [react-server-components, ssr, server-actions, request-deduplication, rsc-serialization, server-caching, request-isolation]
related: [prevent-async-request-waterfalls, optimize-react-performance, design-caching-strategy, apply-authorization-control, design-application-observability]
---

# Optimize React Server Components

Make server rendering do each piece of work once and send the client only what it needs: deduplicate per request, cache across requests deliberately, hoist static I/O, keep request data out of shared module state, defer non-critical work until after the response, and authenticate every server action.

## Why This Is Best Practice

**Adopted by:** The React docs define `cache()` for per-request memoization in Server Components and document that props crossing the server/client boundary are serialized. The Next.js Data Security guide tells teams to treat Server Actions as public HTTP endpoints and verify auth inside each one, and ships `after()` for post-response work. Vercel's React best-practice rules rate server-side performance as high impact, behind only waterfalls and bundle size.
**Impact:** Duplicate queries and per-request file reads add directly to Time to First Byte and database load. Oversized RSC payloads inflate HTML and slow hydration. Shared mutable module state in a concurrent server can leak one user's data into another's response — a correctness and security bug, not just a slowdown.
**Why best:** Adding a global cache or a bigger server hides symptoms while keeping duplicate work, leaks, and unauthenticated mutations. These rules remove the work at its source and keep the server/client boundary explicit.

Sources: react.dev — Server Components, cache, use server; Next.js docs — Data Security, after, Caching; OWASP Top 10 A01; Node.js AsyncLocalStorage docs; vercel-labs/agent-skills vercel-react-best-practices

## Steps

### 1. Deduplicate within a request

Wrap data loaders used by several components in `React.cache` so one render calls the database once:

```ts
import { cache } from 'react'
export const getCurrentUser = cache(async () => {
  const session = await auth()
  return session ? db.user.findUnique({ where: { id: session.userId } }) : null
})
```

Call it with primitive arguments — `cache` compares arguments by identity, so a fresh object literal on every call misses the cache.

### 2. Cache across requests deliberately

For data that is identical across users and changes rarely, add a cross-request cache (an LRU with TTL, the framework's data cache, or Redis when you run many instances). Key it on every input that changes the result, bound its size, and define invalidation. Never cache per-user data under a shared key.

### 3. Hoist static I/O to module scope

Fonts, logos, templates, and config that never change per request should be loaded once when the module is first imported, not inside the handler:

```ts
const fontData = readFile(new URL('./Inter.ttf', import.meta.url)) // starts once
export async function GET() {
  const font = await fontData // reused on every request
}
```

### 4. Keep request data out of module state

Module scope on the server is process-wide memory shared by concurrent renders. Never write the current user, locale, or request to a module-level `let`. Pass it through props, a cached per-request loader (step 1), or `AsyncLocalStorage`. Module scope is safe only for immutable config, static assets, and correctly keyed caches.

### 5. Minimize what crosses to the client

Everything passed from a Server Component to a Client Component is serialized into the payload. Pass only the fields the client renders (`name`, `avatarUrl`), not whole records. Serialization deduplicates by reference: passing `users` and `users.filter(...)` sends the overlapping data twice — pass the source once and derive on the client, unless the derivation is expensive or the client never needs the original.

### 6. Do non-critical work after the response

Logging, analytics, cache warming, and notifications should not block the user. Use the framework's post-response hook (`after()` in Next.js, `waitUntil` on edge/serverless platforms) or a queue, rather than awaiting them before returning.

### 7. Authenticate and authorize every server action

A `'use server'` function is a publicly reachable endpoint, regardless of which UI calls it. Inside each action: validate input with a schema, verify the session, and check that this user may act on this resource — before any mutation. Do not rely on middleware or on the button being hidden.

## Rules

- One query per resource per request — wrap shared loaders in `cache()`.
- Cross-request caches have explicit keys, size bounds, and invalidation.
- Static, non-request I/O runs at module scope, once.
- No request- or user-specific data in mutable module variables.
- Send the client the minimum serialized data, each object once.
- Logging and analytics never delay the response.
- Every server action validates input and checks authorization itself.

## Examples

**Profile page, four identical user queries:** Header, sidebar, page body, and metadata each called `db.user.findUnique`. Wrapping the loader in `cache()` collapsed them into one query per request with no prop drilling.

**Data leak under load:** A layout set `currentUser = await auth()` in a module variable read by a child component. Under concurrent traffic, user B occasionally saw user A's name. Passing `user` as a prop fixed it; a lint rule now bans top-level `let` in server component files.

**Server action exploit:** `deletePost(id)` checked only that the delete button was rendered for owners. A crafted request deleted another user's post. The fix verified session and ownership inside the action.

## Common Mistakes

- **`cache()` called with object arguments**, which never hit.
- **Shared caches keyed without the user or tenant**, returning one user's data to another.
- **Re-reading fonts and templates per request** in OG-image or PDF routes.
- **Passing entire ORM records** to client components "just in case".
- **Awaiting analytics** before returning the response.
- **Trusting the UI** to restrict who can call a server action.

## When NOT to Use

- Purely client-rendered SPAs with no server rendering — use `optimize-react-performance` and `prevent-async-request-waterfalls`.
- Sequential request latency is the bottleneck — fix the waterfall first with `prevent-async-request-waterfalls`.
- Designing the overall caching tiers and TTL policy — use `design-caching-strategy`.
