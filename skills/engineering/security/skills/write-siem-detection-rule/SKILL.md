---
name: write-siem-detection-rule
description: Use when writing or tuning a SIEM or EDR detection rule (Sigma, YARA-L, KQL, SPL, EQL) — after an incident or threat hunt reveals an attacker technique with no alert, when threat intelligence describes a new TTP, or when existing rules are so noisy that analysts ignore them.
source: MITRE ATT&CK framework; SigmaHQ, Sigma rule specification and contribution guidelines; Palantir, "Alerting and Detection Strategy (ADS) Framework" (2017); Florian Roth & SigmaHQ detection engineering guidance; Google SecOps detection engineering docs; google/skills secops-detection-engineering, detection-engineering-coverage-evaluation (Apache-2.0)
tags: [detection-engineering, siem, sigma, mitre-attack, alert-tuning, security-monitoring]
related: [design-security-logging, write-yara-rule, run-threat-hunt, triage-security-alert, plan-incident-response]
---

# Write SIEM Detection Rule

Write each detection as a documented, tested artifact: one attacker behavior mapped to ATT&CK, logic built on fields you have verified exist, tested against both malicious and historical benign data, tuned to an actionable volume, and shipped with a triage guide.

## Why This Is Best Practice

**Adopted by:** MITRE ATT&CK is the common language for detection coverage across SOCs and vendors; Sigma is the vendor-neutral rule format maintained by SigmaHQ with thousands of community rules; Palantir's Alerting and Detection Strategy framework is widely used to document detections.
**Impact:** Untested rules either never fire (wrong field names, missing log source) or fire constantly, and noisy rules train analysts to ignore alerts — the failure mode behind many missed intrusions.
**Why best:** Treating detections as code — versioned, tested, reviewed, measured — gives predictable coverage and alert quality instead of a pile of one-off queries.

Sources: MITRE ATT&CK; SigmaHQ specification; Palantir ADS framework; Google SecOps detection engineering docs

## Steps

### 1. State the behavior and map it

One rule, one behavior. Write it as a sentence ("process dumps LSASS memory via a non-standard tool") and map to an ATT&CK technique/sub-technique. Check the existing rule set first to avoid duplicates.

### 2. Confirm the telemetry exists

Identify the log source and fields required (e.g. process creation with command line and parent process). Query recent data to confirm the source is ingested, the fields are populated, and you know their real formats. No telemetry → log a visibility gap instead of a rule.

### 3. Detect the behavior, not the indicator

Prefer invariant behavior (access rights requested on LSASS, parent-child anomalies, sequence of events) over brittle indicators (one hash, one filename) that the attacker changes trivially. Use correlation windows and thresholds for multi-event behaviors.

### 4. Test for true positives

Reproduce the technique in a lab or with emulation (Atomic Red Team, Caldera) or replay sample events, and confirm the rule fires with the expected entities.

### 5. Test against history for false positives

Run the rule over a representative lookback (e.g. 30 days). Examine matches: administrative tools, backup agents, deployment systems. Tune with precise exclusions (signed binary + path + parent), never broad ones (`user != "admin"`).

### 6. Set severity and volume targets

Severity reflects impact and confidence. Decide the routing: high-confidence → alert/page; low-confidence → enrichment signal for correlation or hunting. A rule that would produce hundreds of alerts a day is not ready to alert.

### 7. Document using ADS fields

Goal, ATT&CK mapping, technical context, blind spots and assumptions, false-positive sources, validation method, priority, and response steps — so a triage analyst knows what to check.

### 8. Ship as code and measure

Store rules in version control with peer review and CI validation (syntax, test events). After deployment, track alert volume, true-positive rate, and time-to-triage; retire or retune rules that analysts consistently close as benign.

## Rules

- One behavior per rule, mapped to ATT&CK.
- Verify fields and log sources against real data before writing logic.
- Behavior over brittle IOCs.
- Every rule has a true-positive test and a historical false-positive run.
- Exclusions are narrow and commented.
- Every rule ships with triage guidance.

## Examples

**Gap found in an incident:** The attacker created a scheduled task via `schtasks.exe /create` from an Office process. Rule: process creation where image is `schtasks.exe` with `/create` and parent is an Office application (T1053.005). Atomic test fired; 30-day history showed 2 matches from a signed IT-management agent, excluded by signer + path. ADS doc lists the blind spot (task creation via COM API) as a follow-up hunt.

**Noisy rule rescued:** "PowerShell encoded command" produced 400 alerts/day from a config-management tool. Added an exclusion on that tool's signed parent and path, raised severity only when combined with network download indicators; volume dropped to a handful per week, each worth reviewing.

## Common Mistakes

- **Writing logic against field names from documentation** that differ in your pipeline.
- **IOC-only rules** that expire with the campaign.
- **Broad exclusions** that blind the rule to real attacks from the same host or user.
- **No owner or metrics** — noisy rules live forever.
- **Shipping without a triage guide.**

## When NOT to Use

- File/malware content signatures — use `write-yara-rule`.
- Deciding which logs to collect — use `design-security-logging`.
- Investigating an alert that already fired — use `triage-security-alert`.
