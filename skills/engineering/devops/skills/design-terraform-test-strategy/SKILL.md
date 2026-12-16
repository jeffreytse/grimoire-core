---
name: design-terraform-test-strategy
description: Use when Terraform or OpenTofu modules ship with no tests beyond `terraform plan`, when module changes break consumers or production after merge, or when choosing between static checks, `terraform test`, mock providers, Terratest, and policy-as-code for an infrastructure codebase.
source: HashiCorp, "Tests — terraform test" documentation (Terraform 1.6+) and "Mock providers" (1.7+); OpenTofu testing documentation; Gruntwork, Terratest documentation; Open Policy Agent / Conftest documentation; Anton Babenko, terraform-best-practices.com; antonbabenko/terraform-skill terraform-skill (Apache-2.0)
tags: [terraform, opentofu, infrastructure-testing, terratest, policy-as-code, iac]
related: [design-terraform-project-structure, apply-iac-security, configure-pre-commit-hooks, design-gitops-workflow, design-test-strategy]
---

# Design Terraform Test Strategy

Layer infrastructure tests from free static checks, through plan-mode and mocked unit tests, to a few real-apply integration tests and policy gates, so module changes fail in CI instead of in a consumer's apply.

## Why This Is Best Practice

**Adopted by:** HashiCorp added a native `terraform test` framework in 1.6 and mock providers in 1.7; OpenTofu ships the same capability; Terratest is widely used for apply-and-verify integration tests; OPA/Conftest and Sentinel are standard policy-as-code gates.
**Impact:** `terraform validate` and `plan` prove syntax and graph shape, not behavior — wrong CIDRs, public buckets, and broken outputs all plan cleanly. Real-apply tests catch those but cost money and minutes, so running only them is slow and running none is blind.
**Why best:** A test pyramid matches cost to coverage: most assertions run in seconds for free, and the expensive real-cloud tests are reserved for what only a real provider can answer.

Sources: HashiCorp Terraform testing docs; OpenTofu docs; Terratest docs; OPA/Conftest docs

## Steps

### 1. Static layer on every commit

`fmt -check`, `validate`, `tflint` (with provider rulesets), and a security scanner (trivy, checkov) in pre-commit and CI. Free and fast.

### 2. Validate inputs in the module itself

`variable` `validation` blocks, `precondition`/`postcondition` on resources and outputs, and `check` blocks for runtime assertions. These run for every consumer, not just in tests.

### 3. Plan-mode unit tests

`terraform test` files with `command = plan` for logic derived from inputs: naming, tags, counts, conditional resources, `for_each` keys. Include negative cases with `expect_failures` for invalid variables.

### 4. Mock providers for cheap coverage

Use `mock_provider` (1.7+) to test modules without credentials or spend, especially for computed attributes you can fake.

### 5. Apply-mode tests only where needed

`command = apply` (or Terratest) for computed values (ARNs, generated IDs), set-typed nested blocks you cannot index in plan, and real behavior (the bucket actually rejects public access, the endpoint actually answers). Run in an isolated sandbox account with automatic teardown and unique name prefixes.

### 6. Policy-as-code gates

Run OPA/Conftest or Sentinel against the plan JSON for organization rules: encryption on, no `0.0.0.0/0` ingress, required tags, allowed regions.

### 7. Test examples as contracts

Each module's `examples/` directory is applied by integration tests, so documented usage cannot silently break.

### 8. Schedule by cost

Static + plan + mocked tests on every PR; apply tests on merge, nightly, or on module release; drift detection (`plan -detailed-exitcode`) on a schedule against live environments.

## Rules

- Never treat a clean `plan` as a test.
- Assert on real schema attributes — check the provider docs before writing assertions.
- Apply tests run in a disposable account and always clean up.
- Policy checks run against plan output, before apply.
- Every module release is gated by its tests.

## Examples

**Plan-mode test:**
```hcl
run "rejects_bad_env" {
  command = plan
  variables { environment = "prod1" }
  expect_failures = [var.environment]
}
```

**Set-typed block:** An assertion `aws_s3_bucket_server_side_encryption_configuration.this.rule[0]` fails because `rule` is a set. Use a `for` expression over the set, or run that assertion with `command = apply`.

**Policy gate:** Conftest on `terraform show -json plan.out` blocks a PR that opens SSH to the internet, before anyone applies it.

## Common Mistakes

- Only Terratest, so the suite takes 40 minutes and runs rarely.
- Only plan tests, so computed values and real provider behavior are never checked.
- Integration tests in a shared account without teardown, leaking resources and cost.
- Hallucinated attribute names in assertions because the provider schema was not checked.
- Testing the root configuration but not the reusable modules consumers depend on.

## When NOT to Use

- Throwaway sandbox configurations with no consumers.
- Repository and state layout questions — use a Terraform project-structure skill.
- Non-Terraform IaC (CloudFormation, Pulumi) — the principles transfer, the tools do not.
