---
name: optimize-cloud-logging-costs
description: Use when logging or observability bills are growing faster than traffic, one service or log stream dominates ingestion, DEBUG or per-request access logs are retained in production, or finance asks why the log platform costs more than the compute it monitors.
source: Google Cloud, "Cloud Logging cost controls" and "Exclusion filters" docs; AWS, CloudWatch Logs pricing and log-class docs; FinOps Foundation, FinOps Framework (usage optimization); OpenTelemetry docs — sampling; google/skills cloud-logging-finops (Apache-2.0)
tags: [logging, finops, log-volume, cost-optimization, retention, sampling, observability-cost]
related: [optimize-cloud-spend, design-application-observability, design-security-logging, calculate-cloud-costs]
---

# Optimize Cloud Logging Costs

Attribute log spend to the streams that drive it, then cut volume at the source, sample or exclude low-value streams, and tier retention — without deleting the logs security, audit, or incident response depend on.

## Why This Is Best Practice

**Adopted by:** Every major cloud logging service prices on ingestion and retention and ships the same levers — exclusion filters, sampling, routing to cheaper storage, retention tiers — and the FinOps Framework treats usage optimization of observability as a standard workstream.
**Impact:** Log spend is typically concentrated in a small number of streams (access logs, debug output, chatty health checks, flow logs), so attribution followed by a handful of targeted changes usually removes most of the waste.
**Why best:** Blanket cuts (lower retention everywhere, turn logging off) remove the evidence needed for incidents and audits. Attribution-first changes remove only what nobody reads.

Sources: Google Cloud Logging cost-control docs; AWS CloudWatch Logs docs; FinOps Foundation framework; OpenTelemetry sampling docs

## Steps

### 1. Attribute spend

Break billed ingestion and storage down by project/account, service, log name/stream, and severity, using billing export plus the platform's volume metrics. Reconcile with the bill — byte counts from query engines can differ from billed volume.

### 2. Read samples of the top streams

For the top ~10 streams by cost, read real entries. Ask: who reads this, in what incident or report? Typical waste: DEBUG/TRACE in production, health-check and readiness-probe access logs, per-request logs duplicated by a load balancer and the app, stack traces logged repeatedly in a loop, verbose third-party library logs.

### 3. Protect the must-keep set

Mark logs that must not be excluded or sampled: admin and security audit logs, authentication events, logs required by regulation or contract (`design-security-logging`). These get retention tuning only.

### 4. Fix at the source first

Change log levels (INFO default in production, DEBUG behind a dynamic flag), stop logging successful health checks, deduplicate repeated errors, and convert high-frequency log lines that are only ever counted into metrics.

### 5. Exclude or sample what remains low-value

Use ingestion-time exclusion filters for noise you can't fix at source, and sampling for high-volume streams where statistics are enough (e.g. keep 10% of 2xx access logs, 100% of 4xx/5xx). Use trace-based sampling to keep logs correlated with sampled traces.

### 6. Tier storage and retention

Keep a short hot-search window; route long-term data to cheaper archive storage (object storage, archive log classes) with a lifecycle policy. Align retention per stream with an actual requirement, not a platform default.

### 7. Clean up routing

Find duplicate sinks/subscriptions shipping the same logs to several destinations, sinks to destinations nobody queries, and stale exclusion rules that no longer match anything.

### 8. Guard against regression

Add a budget alert and a per-stream volume anomaly alert; review the top streams monthly; make log-level changes part of code review.

## Rules

- Attribute before you cut.
- Audit and security logs are never excluded or sampled — only retention-tuned.
- Fix volume at the source before filtering it downstream.
- Sample success paths, keep all errors.
- Retention per stream matches a stated requirement.
- Volume anomalies alert someone.

## Examples

**Log bill tripled in a quarter:** Attribution showed 60% from one service's INFO-level per-request logs and 15% from load-balancer logs of health checks. Moved request logging to 10% sampling for 2xx (100% for errors), excluded health-check paths at ingestion, and set a 7-day hot / 365-day archive policy. Spend fell by more than half; incident investigations were unaffected because all errors were retained.

**VPC flow logs everywhere at full rate:** Reduced to the subnets security actually monitors, with the provider's sampling rate lowered on internal-only subnets, and routed to archive storage queried on demand.

## Common Mistakes

- **Cutting retention globally** — destroys audit evidence while the noisy stream keeps flowing.
- **Excluding by service instead of by content** — drops the errors with the noise.
- **Trusting payload byte counts** as billed volume without reconciling to the invoice.
- **DEBUG left on after an incident.**
- **No alert** — the same stream regrows within months.

## When NOT to Use

- Designing what to log in the first place — use `design-application-observability`.
- Security audit trail requirements — use `design-security-logging`.
- Whole-account cloud cost programs — use `optimize-cloud-spend`.
