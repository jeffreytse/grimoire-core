---
name: audit-firestore-security-rules
description: Use when reviewing Firebase Security Rules for Cloud Firestore or Cloud Storage (or similar client-direct database rules) before launch or after a change — clients write directly to the database, roles or ownerIds come from request data, create and update rules differ, or fields lack type and size checks.
source: Firebase documentation, "Security Rules" — "Fix insecure rules", "Control access with custom claims", "Writing conditions" (firebase.google.com/docs/rules); Firebase Local Emulator Suite, rules unit testing; OWASP Top 10 (2021) A01 Broken Access Control; OWASP API Security Top 10 (2023) API3 Broken Object Property Level Authorization; firebase/agent-skills firebase-security-rules-auditor (Apache-2.0)
tags: [firebase, firestore, security-rules, access-control, privilege-escalation, backend-as-a-service]
related: [apply-authorization-control, audit-state-changing-entry-points, review-owasp-api-checklist, write-codebase-threat-model, design-postgres-schema]
---

# Audit Firestore Security Rules

Audit Firebase Security Rules adversarially — try to find a sequence of client writes that bypasses each rule — against a fixed checklist of update bypasses, client-supplied authority, ownership, types, and size limits, and score the result by severity.

## Why This Is Best Practice

**Adopted by:** Firebase's official documentation and its security-rules auditor agent skill; the same checks map to OWASP's Broken Access Control and Broken Object Property Level Authorization categories, which top the web and API risk lists.
**Impact:** With Firestore and Cloud Storage, rules are the entire backend authorization layer — any authenticated (or anonymous) user can send arbitrary writes with the client SDK. A rule that trusts `request.resource.data.role` lets users make themselves admins; a missing size check lets one user fill storage and run up costs.
**Why best:** Rules that look complex are not necessarily safe. Thinking like an attacker — create a valid document, then update it into a malicious one — and verifying with emulator tests finds the gaps that reading rules line by line misses.

Sources: firebase.google.com/docs/rules (insecure rules, custom claims, conditions); Firebase Emulator rules testing; OWASP Top 10 2021 A01; OWASP API Security Top 10 2023 API3; firebase/agent-skills firebase-security-rules-auditor

## Steps

### 1. Map the data and the intended access

For each collection: who may read, create, update, delete, and which fields each role may change. Note what the app actually needs (collaborators must be able to read shared docs) so you flag rules that are broken as well as insecure.

### 2. Run the mandatory checklist

1. **Update bypass:** compare `create` and `update` (and `write`) rules. Can a user create a valid doc and then update it to change role, owner, or limits, or break types?
2. **Authority source:** do sensitive decisions (`role`, `isAdmin`, `ownerId`, `plan`) rely on `request.resource.data`? Authority must come from `request.auth` (uid, verified custom claims) or a server-written document.
3. **Ownership on every write:** `hasOnly()` / `diff().affectedKeys()` restrict *which* fields change, not *who* changes them — pair them with `resource.data.ownerId == request.auth.uid`.
4. **Immutability:** fields like `ownerId` and `createdAt` must be unchanged on update.
5. **Types:** each field checked with `is string`, `is int`, `is timestamp`, `is bool`.
6. **Size limits:** string lengths, list sizes, map key counts, and Storage object size and content type bounded — otherwise flag resource exhaustion.
7. **Read exposure:** no `allow read: if true` or `if request.auth != null` on collections holding PII; list queries cannot enumerate other users' data.
8. **Admin bootstrap:** hard-coded admin emails require `email_verified == true` and offer no path for others to grant themselves admin.
9. **Defaults:** no leftover test-mode rule (`allow read, write: if request.time < ...`) and no broad recursive wildcard overriding narrower rules.

### 3. Prove findings with emulator tests

For each suspected hole, write a rules unit test in the Firebase Emulator that performs the attack sequence and expect it to fail after the fix. Keep these tests in CI.

### 4. Score and report

Rate overall security 1–5 and each finding by severity:

| Score | Meaning |
|---|---|
| 1 Critical | Unauthorized data access, privilege escalation, total validation bypass |
| 2 Major | Broken business logic, self-assigned roles, bypassed controls |
| 3 Moderate | PII exposure, inconsistent create/update validation on critical fields |
| 4 Minor | Self-only data corruption, missing size limits or minor type checks |
| 5 Secure | Comprehensive validation, strict ownership, role checks via trusted claims |

For each finding give the check, the attack sequence, and the corrected rule.

## Rules

- NEVER trust client-written fields for authorization decisions.
- ALWAYS check ownership on update and delete, not only on create.
- ALWAYS validate types and bound sizes on every writable field.
- ALWAYS verify fixes with emulator tests that perform the attack.
- Rules that block legitimate app use are a finding too — they push developers toward insecure workarounds.

## Examples

**Self-promotion:** `allow update: if request.auth.uid == userId;` on `/users/{userId}` let users set their own `role: "admin"`. Fix: `request.resource.data.diff(resource.data).affectedKeys().hasOnly(['displayName','photoURL'])`, with roles granted only through custom claims set by a trusted server.

**Create-then-mutate:** `create` validated `title.size() < 200` but `update` only checked ownership, so posts could be updated to 1 MB titles. Shared a `isValidPost()` function across create and update.

**Field-only check:** `allow update: if request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes'])` let any signed-in user overwrite another user's `likes` with any value. Added a type and increment-by-one constraint and moved likes to per-user subdocuments.

## Common Mistakes

- **Testing only the happy path** in the emulator.
- **Validating on `create` and forgetting `update`.**
- **Using `request.auth != null` as authorization** rather than authentication.
- **Leaving test-mode expiry rules** in production.
- **Storing roles in a user-writable document.**

## When NOT to Use

- Server-side APIs where the backend enforces authorization — use `apply-authorization-control` or `review-owasp-api-checklist`.
- Postgres Row-Level Security design — use `design-postgres-schema`.
- Full application threat modeling — use `write-codebase-threat-model`.
