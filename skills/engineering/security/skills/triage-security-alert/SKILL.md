---
name: triage-security-alert
description: Use when a SIEM, EDR, or cloud security alert fires and someone must decide whether it is a true positive, benign true positive, or false positive — analysts close alerts without consistent evidence, duplicates pile up, or escalation decisions vary by who is on shift.
source: NIST SP 800-61 Rev. 3, "Incident Response Recommendations and Considerations for Cybersecurity Risk Management" (2025); SANS Incident Handler's Handbook; MITRE ATT&CK; Palantir ADS framework (triage guidance per detection); Google SecOps alert triage docs; google/skills secops-triage, secops-investigate (Apache-2.0)
tags: [alert-triage, security-operations, soc, false-positive, incident-escalation, entity-enrichment]
related: [plan-incident-response, write-siem-detection-rule, run-threat-hunt, validate-security-finding, design-security-logging]
---

# Triage Security Alert

Work every alert through the same short loop — understand the detection, deduplicate, reconstruct what actually happened, enrich the entities, decide with evidence, and record the disposition so detections improve.

## Why This Is Best Practice

**Adopted by:** NIST SP 800-61 and the SANS incident handling process place detection-and-analysis as the gate before response; mature SOCs use standard disposition categories and per-detection triage guides (as in Palantir's ADS framework).
**Impact:** Inconsistent triage is how real intrusions get closed as "probably admin activity". A repeatable loop with recorded evidence makes dispositions reviewable and feeds tuning back to detection engineering.
**Why best:** Gut-feel triage scales poorly and can't be audited; escalating everything burns responders. Evidence-based dispositions are fast for clear cases and rigorous for ambiguous ones.

Sources: NIST SP 800-61 Rev. 3; SANS Incident Handler's Handbook; MITRE ATT&CK; Palantir ADS

## Steps

### 1. Understand what fired

Read the rule logic, its ATT&CK mapping, severity, and triage guide. Extract key entities: users, hosts, IPs, domains, hashes, cloud principals, and the triggering event IDs and timestamps.

### 2. Check for duplicates and related cases

Search open and recently closed cases for the same rule and entities. If an active investigation already covers it, link and close as duplicate; if several alerts share entities, handle them as one case.

### 3. Reconstruct the activity

Query the raw events around the trigger (e.g. ±1 hour, widen as needed). Build a short timeline: what led up to it (parent process, logon source, API caller), what happened, what came after (network connections, child processes, file writes, new credentials).

### 4. Enrich every key entity

- Asset criticality and owner; is it a server, a dev laptop, a domain controller?
- Identity context: role, normal working hours and locations, recent MFA or password changes.
- Threat intel reputation and prevalence: how many hosts in the org have seen this hash/domain? Rare + bad reputation is strong signal.
- Recent change tickets or deployments that explain the activity.

### 5. Decide with explicit evidence

| Disposition | Meaning |
|-------------|---------|
| True positive — malicious | Attacker or policy-violating activity; escalate |
| Benign true positive | Rule worked; activity authorized (pen test, admin task) — cite the authorization |
| False positive | Rule logic matched something that isn't the behavior — feed back to tuning |
| Undetermined | Insufficient evidence — escalate or request data; never silently close |

Write the evidence that supports the decision, not just the label.

### 6. Escalate or contain per playbook

For true positives, raise severity based on scope and asset criticality and hand over to incident response with timeline and entities (`plan-incident-response`). Apply only the containment the playbook authorizes at triage level.

### 7. Feed back

Send false positives and benign true positives with their distinguishing features to the detection owner for tuning (`write-siem-detection-rule`). Note missing telemetry that slowed triage.

## Rules

- Read the detection logic before judging the alert.
- Deduplicate before investigating.
- Raw events and a timeline, not just the alert summary.
- Every disposition cites evidence; "benign" cites an authorization or known baseline.
- Undetermined is escalated, never closed.
- False positives go back to the rule owner.

## Examples

**Impossible travel alert:** User signed in from two countries 20 minutes apart. Timeline: second sign-in came from a known corporate VPN egress IP; same device ID and MFA method as the first. Disposition: benign true positive — VPN egress, linked to the VPN IP list; tuning note sent to add corporate egress ranges.

**Encoded PowerShell on a finance laptop:** Parent was Outlook; child process downloaded from a first-seen domain with no prior prevalence in the org; new scheduled task created minutes later. Disposition: true positive — escalated as high severity with timeline, host isolated per playbook.

## Common Mistakes

- **Closing on the alert title** without looking at raw events.
- **"Probably admin"** without a ticket or owner confirmation.
- **Triaging duplicates separately** and missing that they form one intrusion.
- **No feedback loop** — the same false positive fires daily.
- **Containment beyond triage authority** that destroys evidence.

## When NOT to Use

- Proactive searching with no alert — use `run-threat-hunt`.
- Validating a vulnerability report or scanner finding — use `validate-security-finding`.
- Running a confirmed incident — use `plan-incident-response`.
