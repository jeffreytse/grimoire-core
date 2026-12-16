---
name: write-terraform-tests
description: Use when a Terraform or OpenTofu module has no automated tests, changes are verified only by reading plan output by hand, variable validation rules are never exercised, or you need fast checks on every PR without cloud credentials plus slower real-infrastructure tests before release.
source: HashiCorp, "Tests" — terraform test, run blocks, assertions, expect_failures, mock providers (developer.hashicorp.com/terraform/language/tests); HashiCorp, "terraform test" command reference; OpenTofu documentation, "Testing" (opentofu.org/docs/cli/commands/test); hashicorp/agent-skills terraform-test (MPL-2.0)
tags: [terraform, infrastructure-as-code, iac-testing, opentofu, test-automation, ci]
related: [design-terraform-project-structure, refactor-terraform-into-modules, apply-iac-security, design-ci-pipeline, design-test-pyramid]
---

# Write Terraform Tests

Test Terraform modules with the native `terraform test` framework: fast plan-mode unit tests with mocked providers on every PR, negative tests for validation rules, and a small set of apply-mode integration tests that create and destroy real resources.

## Why This Is Best Practice

**Adopted by:** HashiCorp added the native test framework in Terraform 1.6 and provider mocking in 1.7, and its official agent skill recommends plan-mode tests by default; OpenTofu ships a compatible `tofu test`. Module registries and platform teams use these tests as the gate for publishing module versions.
**Impact:** Without tests, a module refactor can silently change resource counts, drop tags, or loosen security settings, and the mistake surfaces only in a production plan — or after apply. Hand-reading plans does not scale across many consumers and variable combinations.
**Why best:** Plan-mode tests with mocks run in seconds without credentials, so they can run on every change; apply-mode tests catch provider-side behavior that plans cannot. Keeping both in the module, in HCL, avoids a separate Go/Terratest toolchain for most cases.

Sources: developer.hashicorp.com/terraform/language/tests; Terraform CLI `test` reference; opentofu.org testing docs; hashicorp/agent-skills terraform-test

## Steps

### 1. Lay out the test files

```
my-module/
  main.tf  variables.tf  outputs.tf
  tests/
    defaults_unit_test.tftest.hcl        # command = plan, mocked
    validation_unit_test.tftest.hcl      # expect_failures
    complete_integration_test.tftest.hcl # command = apply, real provider
```

Name by mode so CI can run unit tests on every PR and integration tests on merge or nightly.

### 2. Write plan-mode tests for logic

Use `command = plan` and assert on computed values: resource counts for conditional resources, required tags, derived names, security-relevant attributes (encryption on, public access off), and outputs. Use file-level `variables {}` for defaults and per-`run` `variables {}` to cover each branch.

### 3. Mock providers for credential-free runs

Use `mock_provider` (Terraform 1.7+) with `mock_resource`/`mock_data` defaults for computed attributes, so unit tests need no cloud account. Use `override_resource`/`override_data` for specific values a test depends on.

### 4. Test validation with expect_failures

For each `validation` block and precondition, add a run that passes an invalid value and lists the variable or check in `expect_failures`. This proves the guardrail rejects bad input.

### 5. Add a few apply-mode integration tests

For behavior only real infrastructure reveals (provider defaults, IAM effects, naming limits), run `command = apply` in an isolated sandbox account. Order run blocks so dependents come later; Terraform destroys in reverse order. Use `state_key` or separate files to isolate state when tests must not share it.

### 6. Write diagnosable assertions

Every `assert` gets an `error_message` naming the expected value and why, so a failing CI log is enough to fix it.

### 7. Wire into CI

Run `terraform fmt -check`, `terraform validate`, and unit tests on every PR; integration tests on merge or schedule with cleanup verification. Use `-filter` to target run blocks and `-verbose` when debugging.

## Rules

- DEFAULT to `command = plan`; use `apply` only when real resources are required.
- ALWAYS cover every validation rule with an `expect_failures` test.
- ALWAYS give assertions specific error messages.
- NEVER run integration tests against shared or production accounts.
- Test-file module sources must be local paths or registry modules.

## Examples

**Conditional NAT gateways:** Unit tests assert `length(aws_nat_gateway.this) == 0` when `enable_nat = false` and `== length(var.azs)` when true with `single_nat = false` — two runs, mocked AWS provider, under a few seconds.

**Validation guardrail:** `variable "environment"` allows only `dev|staging|prod`. A run with `environment = "qa"` and `expect_failures = [var.environment]` locks that in.

**Tag regression caught:** A refactor replaced `merge(var.tags, local.required_tags)` with `var.tags`; the defaults unit test asserting `aws_s3_bucket.this.tags["cost-center"]` failed in the PR.

## Common Mistakes

- **Only apply-mode tests**, so the suite is too slow and costly to run per PR.
- **Asserting on mocked values** you set yourself rather than the module's own logic.
- **Run blocks that silently share state** and pass or fail depending on order.
- **Generic error messages** ("assertion failed").
- **Testing the provider** (that S3 creates a bucket) instead of the module's decisions.

## When NOT to Use

- Choosing module and environment layout — use `design-terraform-project-structure`.
- Policy-as-code and security scanning of plans — use `apply-iac-security`.
- Complex multi-step runtime checks (HTTP probes, SSH) that HCL tests cannot express — a Terratest-style harness may fit better.
