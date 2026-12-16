---
name: design-just-in-time-privileged-access
description: Use when engineers or operators hold standing admin, production, or break-glass permissions they use only occasionally, access reviews keep finding dormant privileged grants, or an auditor asks who could change production last month and why.
source: NIST SP 800-53 Rev. 5 — AC-2 (account management, incl. temporary accounts) and AC-6 (least privilege); NIST SP 800-207, "Zero Trust Architecture" (2020); CISA, Zero Trust Maturity Model v2.0 (2023); Microsoft Entra Privileged Identity Management docs; Google Cloud Privileged Access Manager docs; AWS IAM Identity Center temporary elevated access guidance; google/skills iam-helper-for-privileged-access-management (Apache-2.0)
tags: [least-privilege, just-in-time-access, privileged-access-management, zero-standing-privilege, iam, break-glass]
related: [design-zero-trust-architecture, design-access-governance-review, design-security-logging, design-mfa-system, apply-serverless-least-privilege]
---

# Design Just-in-Time Privileged Access

Replace standing privileged permissions with time-bound grants that are requested with a justification, approved according to risk, scoped to the minimum role and resource, logged, and automatically revoked.

## Why This Is Best Practice

**Adopted by:** NIST SP 800-53 (AC-2, AC-6) and NIST SP 800-207 require least privilege and dynamic, per-session access; CISA's Zero Trust Maturity Model describes just-in-time, just-enough access as the advanced identity state. All three major clouds now ship native JIT elevation services (Entra PIM, Google Cloud PAM, AWS temporary elevated access).
**Impact:** Standing admin grants are the permissions attackers want most from a phished credential or stolen token; removing them shrinks the window in which a compromised identity can do damage from "always" to "minutes or hours, with an approval trail".
**Why best:** Periodic access reviews catch dormant privilege months late; shared admin accounts destroy attribution. JIT keeps operators productive while making privileged use rare, visible, and attributable.

Sources: NIST SP 800-53 Rev. 5; NIST SP 800-207; CISA ZTMM v2.0; Entra PIM, Google Cloud PAM, and AWS temporary elevated access docs

## Steps

### 1. Inventory standing privilege

List every principal with admin, owner, production-write, IAM-modify, secrets-read, or data-export rights. Note last-used dates — most such grants are used rarely.

### 2. Define entitlements, not ad hoc grants

Create named entitlements: role + resource scope + maximum duration + eligible group + approval policy. Example: "prod-db-operator: read-write on prod databases, max 2 h, eligible: DBA group, 1 approver". Small scopes beat one "prod-admin".

### 3. Set approval by risk tier

| Tier | Example | Approval |
|------|---------|----------|
| Low | Read prod logs | Self-approve with justification |
| Medium | Restart prod services, read secrets metadata | One peer approver |
| High | IAM changes, data export, org-level admin | Two approvers, not the requester's direct report chain only |

Require MFA at elevation time regardless of tier.

### 4. Require justification and link it

Every request carries a reason and, where possible, a ticket or incident ID. This makes post-hoc review possible.

### 5. Keep durations short and auto-revoking

Default to the shortest duration that covers the task (often 1–4 hours), with extension requiring a new request. Revocation must be automatic — never rely on users to drop access.

### 6. Design break-glass separately

A small number of emergency accounts or entitlements for when the IdP or approval system is down: credentials stored offline/sealed, usage triggers immediate high-priority alerts, every use reviewed afterwards, and tested on a schedule.

### 7. Log and alert on every elevation

Send request, approval, grant, actions taken while elevated, and expiry to the central audit log (`design-security-logging`). Alert on elevations outside business hours, self-approvals of high-tier entitlements, and break-glass use.

### 8. Remove the standing grants

Only after JIT works for real tasks, revoke the standing permissions. Track the count of standing privileged principals as a metric that should trend to near zero.

### 9. Review entitlements periodically

Feed entitlement definitions and usage into access reviews (`design-access-governance-review`): unused entitlements are removed; frequently used ones may need to become narrower standing roles.

## Rules

- No standing admin for humans except monitored break-glass.
- Grants are time-bound and auto-expire.
- Every elevation has a justification, MFA, and an audit record.
- Approval strength scales with risk; high-risk needs a second person.
- Break-glass use always pages someone.
- Remove standing access only after the JIT path is proven.

## Examples

**Platform team with 30 permanent project owners:** Replaced with four entitlements (read-logs self-approve 8 h; service-operator 1 approver 4 h; iam-admin 2 approvers 1 h; org-admin break-glass). After a month of parallel running, standing owner grants dropped to two break-glass accounts. Auditors now get a per-change list of who elevated, why, and who approved.

**Incident response:** On-call requests `prod-db-operator` citing the incident ID; peer approves in chat; access expires after 2 h automatically; the post-incident review links each privileged action to the incident.

## Common Mistakes

- **One giant "admin" entitlement** — JIT without least privilege.
- **Long default durations** (days) — effectively standing access.
- **Self-approval for high-risk roles.**
- **Break-glass credentials nobody tests** — fail when needed.
- **Logging the grant but not the actions taken while elevated.**

## When NOT to Use

- Machine/workload identities — use `design-cloud-workload-identity` or `apply-serverless-least-privilege`.
- Periodic certification of all access — use `design-access-governance-review`.
- Overall zero-trust program design — use `design-zero-trust-architecture`.
