---
name: run-threat-hunt
description: Use when proactively searching for attacker activity that existing alerts would miss — after threat intelligence reports a campaign or technique relevant to your environment, when new IOCs arrive and you need to know if you were already hit, or when a periodic hunt program needs a structured, repeatable method.
source: Sqrrl / David Bianco, "A Framework for Cyber Threat Hunting" (Hunting Maturity Model, Pyramid of Pain); SANS Institute threat hunting surveys and FOR508 material; Splunk, PEAK Threat Hunting Framework (2023); MITRE ATT&CK; Google SecOps threat hunting docs; google/skills secops-hunt (Apache-2.0)
tags: [threat-hunting, hypothesis-driven, mitre-attack, ioc-sweep, security-operations, detection-gaps]
related: [write-siem-detection-rule, triage-security-alert, design-security-logging, plan-incident-response, design-threat-model]
---

# Run Threat Hunt

Hunt from a written, testable hypothesis about an attacker behavior, search bounded data, separate baseline noise from anomalies, escalate real findings, and turn every hunt — successful or not — into a detection, a visibility fix, or documented baseline knowledge.

## Why This Is Best Practice

**Adopted by:** Hypothesis-driven hunting is the model in the Sqrrl/Bianco hunting framework and Hunting Maturity Model, Splunk's PEAK framework, and SANS hunting curricula; hunts are commonly expressed in MITRE ATT&CK terms.
**Impact:** Detections only catch what someone anticipated. Hunting finds intrusions that evaded alerting and — just as valuable — exposes missing telemetry and produces new automated detections.
**Why best:** Unstructured "look around the SIEM" sessions are unrepeatable and rarely end in durable improvements. A hypothesis loop gives a defined scope, a stopping point, and artifacts the team can reuse.

Sources: Bianco, "A Framework for Cyber Threat Hunting" and Pyramid of Pain; Splunk PEAK framework; SANS; MITRE ATT&CK

## Steps

### 1. Choose the hunt type

| Type | Trigger | Starts from |
|------|---------|-------------|
| Hypothesis (TTP) | Threat intel, threat model, ATT&CK gap | "If attacker did X, we'd see Y in log Z" |
| IOC sweep | New indicators from intel or an incident | Hashes, domains, IPs, URLs over a lookback |
| Baseline/anomaly | Program cadence | Rare values, outliers, first-seen events |

### 2. Write the hypothesis

Specific and falsifiable: "An actor has used LSASS memory access from a non-security process to dump credentials on servers in the last 30 days (T1003.001)." Name the data sources needed and confirm they exist and cover the scope.

### 3. Bound the search

Set time range, asset scope, and result limits. Start narrow and broaden. Record queries as you go so the hunt is reproducible.

### 4. Execute and separate noise from signal

Run queries; for each cluster of results, decide: known-legitimate (document it as baseline), suspicious (pivot), or malicious (escalate). Use stacking (count by value, look at the rare tail), parent-child process lineage, and first-seen analysis.

### 5. Pivot and enrich

From suspicious events, pivot on host, user, process, and network destination; enrich with asset criticality, identity context, and threat intel reputation. For IOC sweeps, remember that indicator age matters — old IPs may now belong to someone else.

### 6. Escalate per the incident process

If you find malicious activity, stop hunting and hand over to incident response with timeline, entities, and queries (`plan-incident-response`). Preserve evidence; don't tip off the attacker with disruptive actions.

### 7. Close out with outputs

Every hunt ends with a short report: hypothesis, data searched, queries, findings, conclusion (confirmed / refuted / inconclusive due to visibility), and follow-ups:
- New or tuned detection (`write-siem-detection-rule`).
- Logging gaps to close (`design-security-logging`).
- Baseline exclusions documented for future hunts.

## Rules

- No hunt without a written hypothesis or indicator set.
- Confirm data coverage before concluding "nothing found".
- Record every query; hunts must be repeatable.
- Real findings go to incident response immediately.
- Every hunt produces at least one durable output.

## Examples

**Intel-driven hunt:** A report describes an actor using renamed `rclone` for exfiltration (T1567.002). Hypothesis: renamed rclone executed on file servers in 60 days. Query process events where the original filename or command-line flags match rclone but the image name doesn't. One hit on a backup server — confirmed as a sanctioned job, documented as baseline. Outputs: a detection rule with that job excluded, and a finding that two file servers lacked process telemetry.

**IOC sweep:** 40 domains from a sector advisory swept across 90 days of DNS and proxy logs: no matches, but the proxy logs only covered 30 days — conclusion recorded as "no evidence in 30 days; retention gap filed".

## Common Mistakes

- **Concluding "clean" when the data wasn't there.**
- **Unbounded queries** that time out or bury the signal.
- **Hunting forever** without a stopping point.
- **Remediating mid-hunt** and alerting the attacker.
- **No output** — the same hunt is redone from scratch next quarter.

## When NOT to Use

- Responding to a specific alert — use `triage-security-alert`.
- An active confirmed incident — use `plan-incident-response`.
- Writing the resulting rule — use `write-siem-detection-rule`.
