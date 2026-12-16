---
name: design-cloud-landing-zone
description: Use when an organization is starting on a cloud provider or untangling an existing sprawl — projects or accounts created ad hoc under one billing owner, no organization-wide guardrails, audit logs scattered or missing, prod and dev mixed together, or every new team asks how to get a cloud account.
source: Google Cloud, "Landing zone design in Google Cloud" and "Enterprise foundations blueprint"; AWS, "Organizing Your AWS Environment Using Multiple Accounts" whitepaper and AWS Control Tower docs; Microsoft, Cloud Adoption Framework — "Azure landing zones"; google/skills google-cloud-recipe-foundation-builder (Apache-2.0)
tags: [landing-zone, cloud-foundation, resource-hierarchy, organization-policy, guardrails, centralized-logging]
related: [design-cloud-network-segmentation, design-cloud-workload-identity, design-terraform-project-structure, apply-iac-security, optimize-cloud-spend, design-security-logging]
---

# Design Cloud Landing Zone

Build the organization-level foundation before workloads arrive: a resource hierarchy that mirrors environments and ownership, preventive guardrails at the top, centralized identity, audit logging and billing, and a self-service vending path for new accounts or projects — all as code.

## Why This Is Best Practice

**Adopted by:** All three major providers publish a landing-zone reference — Google's enterprise foundations blueprint, AWS multi-account guidance with Control Tower, and Azure landing zones in the Cloud Adoption Framework — and they converge on the same building blocks.
**Impact:** Guardrails set at the organization root apply to every future project or account automatically; retrofitting them after hundreds of workloads exist means breaking changes, exceptions, and audit findings.
**Why best:** The alternative — one shared account or projects created by hand — has no blast-radius isolation between environments, inconsistent controls, unattributable cost, and audit logs that a compromised workload admin can delete.

Sources: Google Cloud landing zone design and enterprise foundations blueprint; AWS multi-account whitepaper and Control Tower; Microsoft Cloud Adoption Framework (Azure landing zones)

## Steps

### 1. Design the hierarchy

Top-level folders/OUs by environment (production, non-production, development) plus a shared/common area for central services (logging, security tooling, networking hub, CI). Below that, one project/account per workload per environment. Keep it shallow — policy inheritance is the point, not org-chart fidelity.

### 2. Centralize identity

Federate the cloud org to the corporate identity provider. Grant access to groups, never individuals. Reserve org-admin roles for a small break-glass set with MFA and alerting on use. Plan for workload identities separately (`design-cloud-workload-identity`).

### 3. Apply preventive guardrails at the root

Use organization policies / service control policies / Azure Policy for controls that should never vary, such as:
- Disallow service-account or access-key creation where workload identity exists.
- Restrict resource locations to approved regions.
- Block public access on storage buckets and require uniform bucket-level access.
- Disallow external IPs on VMs by default; require OS login / SSM-style access.
- Restrict which identity domains can be granted IAM roles.
Allow exceptions only at a lower node with a documented owner and expiry.

### 4. Centralize audit logging

Route organization-wide admin and data-access audit logs to a dedicated logging project/account that workload admins cannot modify. Use retention locks or immutable storage for compliance needs. Add a security-tooling account with read access across the org.

### 5. Design shared networking

Hub-and-spoke or shared VPC with centrally managed connectivity, egress, DNS, and firewall policy; workload teams get subnets, not network admin. See `design-cloud-network-segmentation`.

### 6. Wire billing and cost attribution

One billing account linked at the org, billing export to a warehouse, required labels/tags (owner, cost center, environment) enforced by policy, and budgets with alerts per project.

### 7. Build a vending path

New projects/accounts come from a pipeline (Terraform module, Account Factory, subscription vending) that applies hierarchy placement, baseline IAM, logging, network attachment, budgets and labels. Hand-created projects outside the pipeline are drift.

### 8. Keep it all in code

Manage the foundation in a dedicated repo with its own CI, plan review, and restricted deploy identity (`design-terraform-project-structure`, `apply-iac-security`). Re-run drift detection regularly.

## Rules

- Hierarchy by environment first, then workload.
- Guardrails are preventive and set at the highest sensible node.
- Audit logs land in an account workload admins cannot alter.
- Groups, not users; break-glass admin is alerted.
- New projects/accounts come only from the vending pipeline.
- Foundation is code with its own review path.

## Examples

**Startup with 40 hand-made projects:** Created folders `common`, `prod`, `nonprod`, `dev`; moved projects in; applied org policies for region restriction, no service-account keys, uniform bucket access and public-access prevention, with two time-boxed exceptions; org-wide audit-log sink to a locked logging project; billing export plus required `owner`/`env` labels. New projects now come from a Terraform module in under an hour, already compliant.

**Enterprise on AWS:** OUs for Security, Infrastructure, Workloads/Prod, Workloads/NonProd, Sandbox; SCPs deny leaving the organization, disabling CloudTrail, and non-approved regions; org trail to a log-archive account; Account Factory vends accounts with baseline networking attached to a transit gateway.

## Common Mistakes

- **Mirroring the org chart** — reorganizations force mass moves; mirror environments and trust levels instead.
- **Guardrails as documentation** instead of enforced policy.
- **Audit logs in the same project as the workload.**
- **Exceptions without owners or expiry** — they become the norm.
- **Building workloads first, foundation "later".**

## When NOT to Use

- Onboarding a single workload into an existing, well-run foundation — follow the vending path.
- Network topology detail — use `design-cloud-network-segmentation`.
- Kubernetes tenancy inside a cluster — use `design-kubernetes-multi-tenancy`.
