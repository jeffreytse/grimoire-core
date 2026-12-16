---
name: write-codebase-threat-model
description: Use when asked to threat model an existing repository, service, or code path — and the risk is producing a generic STRIDE checklist or an architecture summary that is not grounded in what the code actually does, inflates severity, or ignores how the system is really deployed.
source: Adam Shostack, "Threat Modeling — Designing for Security" (Wiley, 2014); Threat Modeling Manifesto (threatmodelingmanifesto.org, 2020); OWASP Threat Modeling Cheat Sheet and Threat Modeling Process; MITRE ATT&CK and CAPEC (attacker techniques and attack patterns); openai/skills security-threat-model (Apache-2.0)
tags: [threat-modeling, appsec, attack-surface, abuse-cases, trust-boundaries, security-review, code-audit]
related: [design-threat-model, review-owasp-checklist, design-secure-sdlc, design-security-logging, audit-code-ownership-risk]
---

# Write Codebase Threat Model

Produce a concise, evidence-anchored threat model of an existing codebase: map its real entry points and trust boundaries from the code, calibrate attacker capabilities to the actual deployment, enumerate a small set of concrete abuse paths, confirm key assumptions with the owner, and tie each mitigation to a specific location.

## Why This Is Best Practice

**Adopted by:** The Threat Modeling Manifesto's four questions ("What are we working on? What can go wrong? What are we going to do about it? Did we do a good enough job?") are the shared basis of Microsoft SDL, OWASP, and most AppSec programs; OWASP explicitly recommends threat modeling existing systems, not only new designs.
**Impact:** Most code already exists when security review happens. A model derived from the repository finds where untrusted input actually enters and which boundaries lack controls, instead of listing threats for components that do not exist. Explicit non-capabilities and assumptions keep severity honest, so the team fixes the few findings that matter.
**Why best:** Generic checklists produce long, unranked lists that teams ignore; ungrounded claims ("the API has no auth") destroy credibility when wrong. Evidence plus owner-validated context produces a short, defensible, prioritized list.

Sources: Shostack, *Threat Modeling* (2014); Threat Modeling Manifesto (2020); OWASP Threat Modeling Cheat Sheet; MITRE CAPEC

## Steps

### 1. Scope the target

Name the repo or path in scope and what is out of scope. Determine how it runs (web service, CLI, library, worker, mobile app) and how it is deployed — internet-facing, internal, multi-tenant, local-only. Separate runtime code from CI/build tooling, tests, and examples; model them separately or exclude them explicitly.

### 2. Build the system model from evidence

Inventory components, data stores, and external integrations by reading the code and config: routers, handlers, queue consumers, schedulers, IaC, Dockerfiles. Every architectural claim cites a file (and line where useful). If you cannot find evidence, record it as an assumption — never as fact.

### 3. Enumerate entry points and trust boundaries

Entry points: HTTP routes, RPC methods, file uploads, parsers/decoders, webhooks, message consumers, CLI args, admin tools, env/config inputs. For each boundary edge (client→API, API→DB, service→third party, tenant→tenant), note protocol, authentication, authorization, validation, encryption, and rate limiting as observed in code.

### 4. Identify assets and calibrate the attacker

List the assets that drive risk: credentials and keys, PII, integrity-critical state (balances, permissions), availability-critical components, build artifacts, audit logs. Describe realistic attacker capabilities for this exposure (anonymous internet user, authenticated low-privilege user, malicious tenant, compromised dependency) and explicitly state **non-capabilities** (e.g., "no attacker access to the internal network is assumed").

### 5. Write threats as abuse paths

For each threat: attacker → entry point → boundary crossed → asset → impact. Prefer attacker goals (exfiltrate data, escalate privilege, tamper with state, deny service). Use STRIDE or CAPEC as a coverage check, not as the output format. Keep the list short — roughly 5–15 high-quality threats beat 60 generic ones.

### 6. Prioritize with stated reasoning

Rate likelihood and impact (low/medium/high) with one-line justifications, adjust for existing controls, and derive priority. Typical high: pre-auth RCE, auth bypass, cross-tenant access, secret theft, sensitive data exfiltration. Typical low: issues requiring unlikely preconditions or exposing non-sensitive data. Name the assumptions that most influence the ranking.

### 7. Validate assumptions with the owner

Before finalizing, ask 1–3 targeted questions about what most changes the ranking: internet exposure, tenancy model, data sensitivity, authn/authz model, deployment environment. If unanswered, keep the assumption visible and mark dependent recommendations as conditional.

### 8. Recommend located mitigations

Separate existing controls (with evidence) from recommended ones. Each recommendation names a location and control type — "enforce schema and size limit on `POST /uploads` in `upload_handler.py` before parsing" rather than "validate input".

### 9. Quality-check and write it up

Confirm every discovered entry point and boundary is represented, runtime vs. tooling is separated, and assumptions and open questions are listed. Output a Markdown document: scope, system model, boundaries, assets, attacker model, threats table, mitigations, assumptions, open questions. Version it with the code.

## Rules

- Every claim about the system cites code or config; otherwise it is an assumption.
- State attacker non-capabilities to prevent severity inflation.
- Threats are abuse paths tied to assets, not category labels.
- Fewer, ranked threats over exhaustive lists.
- Recommendations name a location and a control type.
- Re-run when entry points, boundaries, or data sensitivity change.

## Examples

**Internal invoice service:** Evidence shows a FastAPI app with JWT auth middleware, a `/webhooks/payment` route excluded from auth, and an S3 client with a bucket-wide role. Attacker model: anonymous internet user can reach webhooks (ingress config confirms public). Top threat: forged payment webhook → marks invoices paid (integrity, high/high) — no signature check found in `webhooks.py`. Mitigation: verify provider HMAC signature and timestamp in `webhooks.py` before processing. Owner confirmed the service is single-tenant, which downgraded a cross-tenant S3 read path to medium.

## Common Mistakes

- **Generic STRIDE dump** — six rows per component, none specific.
- **Claiming components or controls without evidence** — one false claim discredits the model.
- **Mixing CI and test code into runtime threats** — inflates and confuses scope.
- **No attacker model** — every finding becomes "critical".
- **Unlocated advice** — "validate inputs" with no file or boundary.
- **Skipping owner validation** — ranking rests on silent guesses.

## When NOT to Use

- Designing a new system on a whiteboard before code exists — use `design-threat-model`.
- Line-level vulnerability review against a checklist — use `review-owasp-checklist`.
- General architecture summaries with no security question.
