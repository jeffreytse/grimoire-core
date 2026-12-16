---
name: design-application-observability
description: Use when shipping a feature that runs in production, adding logging, metrics, tracing, or alerts, or when an incident happens and the available logs and dashboards can't tell you what happened, for which requests, or why.
source: Google, "Site Reliability Engineering" (2016) — four golden signals; Tom Wilkie, RED method (2015); Brendan Gregg, USE method (2012); OpenTelemetry specification (CNCF); Charity Majors, Liz Fong-Jones & George Miranda, "Observability Engineering" (2022); addyosmani/agent-skills observability-and-instrumentation (MIT)
tags: [observability, structured-logging, metrics, distributed-tracing, alerting, opentelemetry, production-debugging]
related: [design-slo, write-sre-runbook, design-security-logging, design-serverless-observability, plan-production-launch]
---

# Design Application Observability

Define what "working" means for the feature, pick the right signal for each question (structured log, metric, or trace), propagate a correlation ID everywhere, alert on user-facing symptoms, and verify the telemetry actually arrives before calling the feature shipped.

## Why This Is Best Practice

**Adopted by:** Google SRE's four golden signals (latency, traffic, errors, saturation), the RED and USE methods, and OpenTelemetry — the CNCF vendor-neutral standard for logs, metrics, and traces supported by every major observability vendor.
**Impact:** Without request-level context, incidents are debugged by guesswork; structured events with correlation IDs let teams answer new questions without shipping new code. Symptom-based alerting (Google SRE) cuts pager noise compared with alerting on every cause.
**Why best:** The alternatives — printf-style prose logs, averages instead of percentiles, high-cardinality metric labels, alerts on CPU — are unqueryable, hide tail latency, blow up costs, and page people for non-problems.

Sources: Beyer et al., *Site Reliability Engineering* (2016); Wilkie, "The RED Method" (2015); Gregg, "The USE Method" (2012); OpenTelemetry docs; Majors et al., *Observability Engineering* (2022); addyosmani/agent-skills

## Steps

### 1. Define "working" first

Write the questions you'll need answered: "Are payments succeeding? How fast? Which provider fails?" Instrument for those, not everything.

### 2. Pick the signal per question

| Signal | Answers | Example |
|--------|---------|---------|
| Structured log | What happened in this case? | `payment_failed` with provider error code |
| Metric | How often / how fast in aggregate? | p99 latency of provider calls |
| Trace | Where did time go across services? | One slow checkout, broken down by hop |

### 3. Log events, not prose

JSON with a stable `event` name and fields; consistent levels (error = act, warn = degraded but handled, info = business event, debug off in prod). Never log secrets, tokens, or full PII — allowlist fields.

### 4. Propagate a correlation ID

Generate or accept a request ID at the boundary; attach it to every log line, span, outbound call, and queue message. Name the entry point when several paths share a log.

### 5. Metrics: RED and USE

RED (rate, errors, duration histogram) per endpoint and dependency; USE (utilization, saturation, errors) for resources. Labels from small fixed sets only (route template, status class) — never user IDs or URLs. Read percentiles, never averages.

### 6. Trace with OpenTelemetry

Auto-instrument HTTP/DB clients; add spans for key business steps; sample sensibly.

### 7. Alert on symptoms

Page on SLO burn and user-facing errors/latency (`design-slo`); each alert links to a runbook (`write-sre-runbook`).

### 8. Verify the telemetry

Trigger the path in staging; confirm the log, metric, and trace appear with the expected fields and IDs.

## Rules

- Instrument for named questions.
- Structured events with stable names.
- Correlation ID across every boundary.
- Low-cardinality labels; percentiles over averages.
- Alert on symptoms with runbooks.
- No secrets or raw PII in telemetry.

## Examples

**Checkout feature:** Questions: success rate, p95 latency, failing provider. Added `checkout_completed`/`payment_failed` events with `requestId` and `provider`; RED histogram labeled by route and status class; OTel spans for cart, tax, payment. Alert on success rate < 99% over 10 minutes. Staging test confirmed all three signals linked by one request ID.

## Common Mistakes

- **Prose logs** with interpolated strings.
- **User IDs as metric labels** — cardinality explosion.
- **Averages** hiding tail latency.
- **Alerting on causes** (CPU) instead of symptoms.
- **Never checking telemetry arrives.**

## When NOT to Use

- Security audit trails — use `design-security-logging`.
- Setting reliability targets — use `design-slo`.
- Serverless-specific setup — use `design-serverless-observability`.
