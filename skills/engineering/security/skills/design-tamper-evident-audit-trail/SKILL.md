---
name: design-tamper-evident-audit-trail
description: Use when a system must prove who did what, when, and why to money, permissions, customer data, or configuration — for auditors, regulators, disputes, or incident response — especially when the current "audit log" is ordinary application logging that admins can edit, rotate away, or that omits the before and after values.
source: NIST SP 800-92 "Guide to Computer Security Log Management"; NIST SP 800-53 Rev. 5 AU family (AU-2, AU-3, AU-9, AU-10, AU-11); PCI DSS v4.0 Requirement 10; RFC 6962 Certificate Transparency (Merkle-tree append-only logs); Crosby & Wallach, "Efficient Data Structures for Tamper-Evident Logging" (USENIX Security 2009); felipealvarenga/fintech-skills audit-trail (MIT)
tags: [audit-trail, audit-logging, tamper-evidence, compliance, non-repudiation, security]
related: [design-double-entry-ledger, design-data-retention, apply-cryptographic-storage, design-threat-model, design-gdpr-compliance-program]
---

# Design Tamper Evident Audit Trail

Record every security- or money-relevant action as a structured, append-only event that captures actor, action, target, before/after values, and reason, stored so that any alteration or deletion is detectable.

## Why This Is Best Practice

**Adopted by:** NIST SP 800-53 AU controls require defined auditable events (AU-2), specific record content (AU-3), protection of audit information (AU-9), and non-repudiation (AU-10). PCI DSS Requirement 10 mandates logging access to cardholder data with user, event type, time, outcome, and origin, and protecting logs from modification. Certificate Transparency (RFC 6962) proved Merkle-tree append-only logs at internet scale.
**Impact:** An audit log that the subjects of the audit can edit proves nothing. Missing before/after values make it impossible to reverse an unauthorized change or answer a dispute.
**Why best:** Debug logs are optimized for developers and are sampled, rotated, and mutable. A dedicated audit trail with integrity protection and fixed retention is the only form that holds up in an audit, dispute, or forensic investigation.

Sources: NIST SP 800-92; NIST SP 800-53 Rev. 5 AU family; PCI DSS v4.0 Req. 10; RFC 6962; Crosby & Wallach (2009); felipealvarenga/fintech-skills

## Steps

### 1. Enumerate auditable events

List actions that change money, permissions, authentication state, customer data, or configuration, plus privileged reads (viewing full card or ID data, exporting customer lists). Agree on the list with security, compliance, and finance; it is a requirement, not a logging choice.

### 2. Fix the record schema

Each event: unique id, timestamp (UTC, from a trusted clock), actor (user id, service identity, and the *real* human behind an impersonation or support session), action, target type and id, before and after values (or a diff), reason/ticket reference, outcome (success/denied/failed), source IP/device, request/correlation id. Omit or tokenize secrets and full card numbers.

### 3. Write it in the same transaction as the change

The audit event commits atomically with the business change (same database transaction, or a transactional outbox). An audit write that can fail independently will eventually be missing for exactly the event you need.

### 4. Make it append-only and tamper-evident

- The application role can insert but not update or delete audit rows.
- Chain records: each event stores a hash of its content plus the previous event's hash (or batch into a Merkle tree), and periodically publish/anchor the head hash somewhere the operators cannot rewrite (a separate account, WORM/object-lock storage, a signed checkpoint).
- Ship copies to a separate system with different administrators.

### 5. Separate access

Auditors and security can read; few can administer; no one can edit. Access to the audit trail is itself audited.

### 6. Set retention and verification

Define retention per regulation (PCI DSS requires at least one year with three months immediately available). Run scheduled chain verification and alert on any gap or mismatch.

### 7. Make it queryable

Index by actor, target, and time so "everything user X did last week" and "every change to account Y" are fast. An audit trail nobody can query in an incident is a liability.

## Rules

- Audit events are distinct from debug/application logs.
- Every event has actor, action, target, time, outcome, and before/after.
- Writes are atomic with the business change.
- Storage is append-only with cryptographic chaining or WORM storage.
- Impersonation and support access record the real operator.
- No secrets or full PANs in audit records.

## Examples

**Support impersonation:** A support agent changed a customer's payout bank account while impersonating them. The old log showed only the customer's id. The new record stores `actor=agent_17`, `on_behalf_of=cust_42`, `reason=ticket_8812`, before/after account (last 4 digits), and is hash-chained.

**Detected deletion:** The nightly chain verifier failed at event 1,203,449; the previous anchor proved a row had been removed via direct database access, triggering the incident process.

## Common Mistakes

- **Using application logs** (sampled, rotated, mutable) as the audit trail.
- **Logging only "updated record 42"** without before/after values.
- **Async audit writes** that are lost on crash.
- **DBAs and app admins able to delete** audit rows without trace.
- **Logging sensitive data** into the audit trail, creating a new breach target.

## When NOT to Use

- Operational debugging and performance tracing — use regular logging and observability.
- Full data versioning of every field for product features — use temporal tables or event sourcing, and keep the audit trail focused on accountable actions.
