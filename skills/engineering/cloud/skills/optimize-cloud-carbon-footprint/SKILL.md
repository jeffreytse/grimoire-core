---
name: optimize-cloud-carbon-footprint
description: Use when an organization must report or reduce the emissions of its cloud workloads, sustainability targets now include IT, or engineers choosing regions, instance types, batch schedules, or data retention want to factor in carbon alongside cost and latency.
source: Google Cloud Well-Architected Framework — Sustainability pillar; AWS Well-Architected Framework — Sustainability Pillar; Green Software Foundation, "Software Carbon Intensity (SCI) Specification" (ISO/IEC 21031:2024) and Green Software Patterns; GHG Protocol Corporate Standard (Scope 2/3); google/skills google-cloud-waf-sustainability (Apache-2.0)
tags: [sustainability, carbon-aware-computing, green-software, cloud-efficiency, region-selection, finops]
related: [optimize-cloud-spend, calculate-carbon-footprint, configure-kubernetes-workload-autoscaling, calculate-cloud-costs]
---

# Optimize Cloud Carbon Footprint

Measure workload emissions with the provider's carbon data and a per-unit-of-work metric, then reduce them by using less (rightsizing, idle cleanup, data lifecycle), using cleaner (low-carbon regions), and shifting flexible work in time — tracking the metric like any other SLO.

## Why This Is Best Practice

**Adopted by:** Google Cloud and AWS both added a sustainability pillar to their Well-Architected Frameworks; the Green Software Foundation's Software Carbon Intensity specification is published as ISO/IEC 21031; the major providers expose per-account carbon footprint reports.
**Impact:** Electricity carbon intensity varies widely between grid regions and across hours of the day, and most cloud waste (idle, overprovisioned, over-retained resources) is both cost and emissions — so the same actions usually cut both.
**Why best:** Buying offsets or reporting totals without a per-unit metric changes nothing in the architecture. Measuring intensity per unit of work makes efficiency improvements visible even as the business grows.

Sources: Google Cloud WAF Sustainability pillar; AWS WAF Sustainability Pillar; Green Software Foundation SCI specification (ISO/IEC 21031:2024); GHG Protocol

## Steps

### 1. Establish the baseline

Export the provider's carbon footprint data (location-based and, where offered, market-based) by project/account and service. Join it with billing data so cost and carbon are viewed together.

### 2. Define a per-unit intensity metric

Following the SCI approach: emissions per functional unit (per request, per active user, per GB processed, per training run). Totals rise with growth; intensity shows whether engineering is improving.

### 3. Eliminate waste first

Delete idle VMs, unattached disks, forgotten environments and snapshots; rightsize overprovisioned instances and pods; scale to zero where the platform allows; schedule non-production environments off outside working hours. These are the largest, lowest-risk wins.

### 4. Choose lower-carbon regions where constraints allow

For new workloads and for latency-tolerant ones (batch, analytics, training, backups), prefer regions the provider reports as low-carbon or high carbon-free-energy percentage — after data-residency, latency, and availability requirements are satisfied.

### 5. Shift flexible work in time and place

Run deferrable batch jobs when and where grid intensity is lower (carbon-aware scheduling), using grid-intensity signals where available. Use spot/preemptible capacity for interruptible jobs.

### 6. Use efficient hardware

Prefer newer instance generations and ARM-based instances where the software supports them; use accelerators sized to the model; avoid running large GPUs at low utilization.

### 7. Reduce data footprint

Apply lifecycle policies (tier to colder storage, delete after retention), deduplicate and compress, avoid unnecessary replicas and copies, and keep datasets and logs only as long as required (`optimize-cloud-logging-costs`).

### 8. Write efficient software

Cache, batch, avoid polling, reduce payload sizes, and remove unused features and dependencies. Treat efficiency regressions like performance regressions.

### 9. Report and govern

Track the intensity metric per team on a dashboard next to cost; include sustainability in architecture reviews and region-selection decisions.

## Rules

- Measure with provider carbon data; report per unit of work, not only totals.
- Waste removal before region moves.
- Region choice for carbon only after residency, latency and availability are met.
- Deferrable work is scheduled carbon-aware where possible.
- Data has a lifecycle; nothing is kept "just in case" forever.
- Offsets are not a substitute for reduction.

## Examples

**Analytics platform:** Baseline showed nightly batch and an always-on dev cluster as the largest contributors. Dev cluster scaled to zero outside work hours; nightly batch moved to a lower-carbon region in the same jurisdiction and onto spot capacity; raw data tiered to archive after 90 days. Emissions per GB processed fell substantially and cost fell alongside.

**ML team:** Training jobs ran on oversized GPUs at low utilization. Profiling led to a smaller accelerator type and mixed-precision training; jobs are queued for a low-carbon region with flexible start times.

## Common Mistakes

- **Reporting only totals** — growth hides every improvement.
- **Moving latency-sensitive workloads** to a distant clean region and hurting users.
- **Ignoring embodied emissions** of hardware by overprovisioning "for headroom".
- **Counting offsets as reduction.**
- **One-off cleanup** with no ongoing metric.

## When NOT to Use

- Organization-wide greenhouse gas inventories beyond IT — use `calculate-carbon-footprint`.
- Pure cost reduction programs — use `optimize-cloud-spend`.
