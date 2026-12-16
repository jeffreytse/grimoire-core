---
name: audit-credential-lifecycle-enforcement
description: Use when reviewing an authentication service, OAuth or SAML server, API gateway, or any code that stores sessions, tokens, grants, authorization codes, second factors, API keys, identity links, or cached authorization decisions — to find state that is revoked, expired, consumed, or reassigned yet still accepted, or alternate flows that reach the same grant while skipping a check.
source: IETF RFC 6749 OAuth 2.0 §4.1.2 and §10.5 (2012); IETF RFC 9700 OAuth 2.0 Security Best Current Practice (2025); IETF RFC 7009 Token Revocation (2013); OWASP ASVS 4.0.3 V3 Session Management; OWASP Session Management Cheat Sheet; MITRE CWE-613 Insufficient Session Expiration; cloudflare/security-audit-skill security-audit lifecycle pass (MIT)
tags: [session-management, token-revocation, oauth-security, authentication, state-lifecycle, security-audit]
related: [review-session-management-security, apply-oauth2-security, apply-jwt-security, design-session-management, review-authentication-security, run-multi-phase-security-audit, design-caching-strategy]
---

# Audit Credential Lifecycle Enforcement

Map every stored state that grants access — and every flow that creates, uses, derives, and ends it — then check that each end (revoke, expire, rotate, consume, reassign, disable) is enforced on every use path, including derived copies and alternate creation paths.

## Why This Is Best Practice

**Adopted by:** RFC 6749 requires authorization codes be single-use and recommends revoking tokens issued from a reused code; RFC 9700 (OAuth Security BCP) requires refresh-token rotation or sender-constraining for public clients; RFC 7009 standardises revocation; OWASP ASVS V3 requires sessions be invalidated on logout, expiry, and credential change. Cloudflare's security-audit skill runs a dedicated lifecycle pass per "state family" because these defects span files that a per-file review never sees together.
**Impact:** The classic failures — a password reset that leaves old sessions alive, a revoked token still honoured by a cache, a deleted user whose email is re-registered and inherits their identity link, a second-factor step skipped by a refresh flow — are full authentication bypasses that look correct in every individual function.
**Why best:** Reviewing the login handler checks creation; reviewing middleware checks use. Only following one state family end-to-end asks "after this ends, who still accepts it?".

Sources: RFC 6749; RFC 9700; RFC 7009; OWASP ASVS 4.0.3 V3; OWASP Session Management Cheat Sheet; CWE-613; cloudflare/security-audit-skill

## Steps

### 1. Inventory the state families

A state is a record the code stores or signs that later grants something or decides a check: sessions and cookies; access, refresh, and one-time tokens; authorization codes and grants; nonces and challenges; credentials and second factors; memberships and roles; links from an external identity (email, OIDC `sub`) to a principal; approvals; cached authorization decisions. Group states one flow creates together into a family (e.g. "OAuth grant + code + access + refresh tokens").

### 2. Map each family's flows with file:line

- **stores** — where it lives (DB, KV, cookie, signed token, memory cache, another service).
- **creates** — each flow that creates it and the checks before creation (policy, MFA, approval, client binding).
- **uses** — each flow that accepts it.
- **ends** — revoke, delete, expire, rotate, consume, reassign identity, disable account, policy change.
- **derived** — child states (token minted from a grant, session from a factor, cache entries, tokens passed to other services).
- **paths** — other flows reaching the same result as a creates flow: refresh, token exchange, resume after redirect, retry/fallback, internal RPC route, another credential type.

### 3. Check every end against every use

For each end operation, ask of each use and each derived copy: is the ended state rejected? Typical gaps: signed tokens with no revocation check; caches with TTLs longer than the revocation SLA; sessions not invalidated on password or MFA change; refresh tokens surviving logout; one-time codes not consumed atomically.

### 4. Check alternate paths for skipped checks

Does every `paths` flow enforce the checks the primary creation flow enforces? Refresh honouring a disabled account, a "resume" endpoint skipping MFA, an internal RPC issuing tokens without policy evaluation.

### 5. Check races and timing

Consume single-use values atomically (compare-and-delete, unique constraint). Check use-vs-revoke races, double redemption under concurrency, and clock-skew handling on expiry. Compare secrets in constant time.

### 6. Check identity reassignment

When an account is deleted or an email/subject changes, can a new principal inherit the old one's links, grants, or memberships? Bind links to immutable identifiers (OIDC `iss`+`sub`), not reusable ones like email.

### 7. Report and fix at the state's owner

Verify each gap independently, then fix where the state is owned: central revocation check, version/epoch counters on sessions, cache invalidation on end events, short-lived derived tokens.

## Rules

- Follow a state family end-to-end, across files and services.
- Every end must be enforced on every use and every derived copy.
- Every alternate creation path must enforce the primary path's checks.
- Single-use means atomically consumed.
- Bind identity links to immutable identifiers.
- Cached authorization decisions must expire or be invalidated within the revocation guarantee.

## Examples

**Revocation not propagated:** Logout deletes the session row, but an edge cache keyed by session id holds "authorized" for 15 minutes. A stolen cookie keeps working after logout. Fix: include a session version in the cache key, or check a revocation list on use.

**MFA skipped by alternate path:** Login requires TOTP before issuing a session; the "remember this device" refresh endpoint mints a new session from a device token without checking whether MFA was later enrolled or reset. Fix: refresh re-evaluates the current MFA policy.

**Identity reassignment:** SSO links are keyed by email. A departed employee's address is reassigned to a new hire, who inherits the old account's project memberships. Fix: key links by `iss`+`sub`.

## Common Mistakes

- **Reviewing only the login handler** and treating creation as the whole lifecycle.
- **Stateless JWTs with long lifetimes** and no revocation story.
- **Forgetting derived copies** — caches, downstream tokens, websocket connections authorised at connect time.
- **Non-atomic code redemption** (read, then delete).
- **Session invalidation on logout only**, not on password, MFA, or role change.

## When NOT to Use

- Code that stores no state granting access (pure stateless transforms).
- Cookie flags, fixation, and timeout settings of one session mechanism — use `review-session-management-security`.
- Designing a new session scheme from scratch — use `design-session-management`.
