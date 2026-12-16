---
name: audit-entry-point-control-parity
description: Use when a service has many routes, RPC methods, queue consumers, webhooks, or jobs and you suspect broken function-level authorization — one endpoint missing the authentication, authorization, tenant scoping, CSRF, rate-limit, or replay check its peers have — or a proxy, router, and authorization check reading the same path or header in different forms.
source: OWASP API Security Top 10 (2023) API5 Broken Function Level Authorization and API1 Broken Object Level Authorization; OWASP ASVS 4.0.3 V4 Access Control; MITRE CWE-862 Missing Authorization and CWE-436 Interpretation Conflict; Orange Tsai, "Breaking Parser Logic" (Black Hat USA 2018); cloudflare/security-audit-skill security-audit entry-point pass (MIT)
tags: [access-control, broken-function-level-authorization, endpoint-inventory, parser-differential, security-audit, api-security]
related: [apply-authorization-control, run-multi-phase-security-audit, apply-variant-analysis, prevent-csrf, apply-api-rate-limiting, prevent-path-traversal, review-owasp-api-checklist]
---

# Audit Entry Point Control Parity

Inventory every entry point with the controls on its path, group entry points that do the same kind of thing, and investigate the outliers — the peer missing a control the others have, the control no peer has, and the authorization that reads a field in a different form than the router.

## Why This Is Best Practice

**Adopted by:** OWASP API Security Top 10 lists broken object- and function-level authorization as leading API risks; ASVS V4 requires access control enforced on every endpoint at a trusted layer. Orange Tsai's Black Hat research showed proxies and applications disagreeing on path normalisation bypass access rules in widely used servers. Cloudflare's security-audit skill runs a dedicated entry-point pass: an inventory agent builds the control matrix, a script groups peers and finds outliers, and reviewers check only the outliers.
**Impact:** Authorization bugs are rarely in the shared middleware — they are in the one route added later, wired differently, or matched by a proxy rule that decodes `%2F` while the auth check reads raw bytes. Handler-by-handler review misses them because each handler looks fine in isolation.
**Why best:** A control matrix turns "did someone forget?" into a diff between peers. Checking only outliers is cheap and targets exactly where omissions hide.

Sources: OWASP API Security Top 10 2023; OWASP ASVS 4.0.3 V4; CWE-862; CWE-436; Orange Tsai (2018); cloudflare/security-audit-skill

## Steps

### 1. Inventory every entry point

Start from routers, route tables, RPC/queue registrations, framework config, and proxy/gateway config (nginx, Envoy, ingress, API gateway). Include HTTP routes per method, RPC methods, queue/event consumers, scheduled jobs, webhooks, CLI commands, and documented public library functions.

### 2. Record the controls on each path, with file:line

For each entry point: `authentication`, `authorization`, `tenant_scope`, `csrf_origin`, `rate_limit`, `input_bounds`, `replay` (nonce/timestamp consumed), `state_guard`. A control counts only if code on that path enforces it (handler, middleware, wrapper, decorator, base class, framework setting). A name in a comment or import is not a control. Unknown → `null`, not a guess.

### 3. Record how each reader reads the authorization field

For the field the authorization decision reads (path, host, header, parameter), list each component that reads it — proxy, router, framework, authorization, handler, upstream — and its form: `raw`, `decoded`, `cleaned` (dot segments, slashes, trailing slash), `case-folded`, `first`/`last` of repeated values.

### 4. Group peers by kind

Kinds: browser-session state change, session read, pre-login form, login/callback, second-factor step, token/API-key request, OAuth endpoint, internal service call, RPC method, actor method, queue consumer, scheduled job, webhook, public read, CLI/library entry. Peers are entries a reader would expect to share controls.

### 5. Find outliers

- **missing** — most peers have a control, this one does not.
- **only** — this one has a control most peers lack (the peers may all be missing it).
- **form** — authorization reads a field in a different form from the router or upstream.

### 6. Investigate each outlier

Read the path: is the control truly absent, or applied by a wrapper the map missed? Decide whether this entry point needs it — peer behaviour is evidence of intent, not proof; a browser state change needs CSRF protection and a secret guess needs rate limiting regardless of peers. For a form outlier, build the input both readers see differently (`%2F`, `%2e%2e/`, `//`, case change, trailing dot, duplicate header) and check whether authorization approves one object while the request reaches another.

### 7. Report and fix at the choke point

Report each real gap with the path from attacker input to operation, then verify independently. Prefer fixes that make the control default-on (router-level guard, deny-by-default) over adding it to one handler; normalise once, before both routing and authorization.

## Rules

- Every entry point is listed, not just HTTP routes.
- A control needs a file:line on that path; otherwise it is absent or unknown.
- Investigate outliers first; peers are evidence, not proof.
- Some controls are required regardless of peers (CSRF on browser state changes, rate limits on secret guessing).
- Routing and authorization must read the same canonical form.
- Fix by making the control default, not by patching the one route.

## Examples

**Missing control:** Twelve `/api/projects/:id/*` routes use `requireMember`; `POST /api/projects/:id/export` was added in a separate module with only `requireLogin`. Outlier → any user exports any project. Fix: apply the guard at the `/api/projects/:id` router.

**Parser differential:** The proxy rule `^/admin` blocks external requests on the decoded, cleaned path; the app's allow-list check reads the raw path. `/%61dmin/users` passes the proxy check and is routed to `/admin/users` by the app. Fix: normalise once at the edge and match the normalised form everywhere.

## Common Mistakes

- **Trusting that shared middleware covers everything** without checking each route's mount point.
- **Ignoring non-HTTP entries** — queue consumers and cron jobs that act on behalf of tenants.
- **Accepting "all peers lack it"** as proof a control is not needed.
- **Fixing the outlier only**, leaving the next new route to repeat the mistake.
- **Testing only one encoding** of a path when checking parser differentials.

## When NOT to Use

- A single endpoint's authorization logic — use `apply-authorization-control`.
- Services with a handful of routes, where reading each handler is faster than building a matrix.
- Object-level checks inside one handler (IDOR on a specific query) — use `review-owasp-api-checklist`.
