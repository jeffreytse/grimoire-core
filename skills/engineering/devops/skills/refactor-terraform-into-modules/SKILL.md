---
name: refactor-terraform-into-modules
description: Use when a Terraform or OpenTofu root configuration has grown into a monolith — repeated resource blocks per subnet, region, or service, copy-pasted stanzas across environments — and you need to extract reusable modules without destroying or recreating live infrastructure.
source: HashiCorp, "Refactoring" — moved blocks (developer.hashicorp.com/terraform/language/modules/develop/refactoring); HashiCorp, "Module Creation – Recommended Pattern" and "Standard Module Structure"; HashiCorp, "Module Composition"; Yevgeniy Brikman, "Terraform — Up & Running" (3rd ed., O'Reilly, 2022); hashicorp/agent-skills refactor-module (MPL-2.0)
tags: [terraform, refactoring, modules, state-migration, infrastructure-as-code, opentofu]
related: [design-terraform-project-structure, write-terraform-tests, audit-infra-drift, apply-iac-security, apply-deep-module-design]
---

# Refactor Terraform Into Modules

Extract cohesive groups of resources from a monolithic Terraform configuration into typed, documented modules, and migrate state with `moved` blocks so the final plan shows zero creates and destroys.

## Why This Is Best Practice

**Adopted by:** HashiCorp's refactoring documentation introduced `moved` blocks (Terraform 1.1) specifically so module extraction is declarative and reviewable; HashiCorp's module-composition guidance and *Terraform: Up & Running* recommend small, focused modules composed in the root.
**Impact:** Moving a resource into a module changes its address; without a state migration Terraform plans to destroy the old resource and create a new one — a database or VPC replacement in production. Ad hoc `terraform state mv` commands are unreviewed, environment-specific, and easy to get wrong.
**Why best:** `moved` blocks live in code, go through review, apply consistently in every environment and workspace, and can be validated by a no-change plan before anything is applied.

Sources: HashiCorp, Refactoring (moved blocks); HashiCorp, Standard Module Structure and Module Composition; Brikman, *Terraform: Up & Running* (2022); hashicorp/agent-skills refactor-module

## Steps

### 1. Baseline the current state

Run `terraform plan` and confirm it shows no changes before refactoring — never mix refactoring with pending drift or feature changes. Record addresses with `terraform state list`. Do not print state contents to logs; state holds secrets in plain text.

### 2. Find module boundaries

Group resources that change together and serve one purpose (network, database, service). Prefer a few cohesive modules over one generic "everything" module or dozens of one-resource wrappers.

### 3. Design the module interface

- Typed inputs: `object({...})` and specific types, not `map(any)`; `validation` blocks for constrained values; sensible defaults.
- Outputs for everything consumers need (IDs, ARNs, endpoints), marked `sensitive` where applicable.
- Replace copy-pasted blocks with `for_each` over a map keyed by stable names (AZ, service name), not `count` over a list whose order can change.
- Standard files: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`.

### 4. Keep coupling in the root

Modules should not reach into each other; the root module passes one module's outputs to another's inputs. This keeps modules independently testable and reusable.

### 5. Write moved blocks for every address change

```hcl
moved {
  from = aws_subnet.public_1
  to   = module.network.aws_subnet.public["us-east-1a"]
}
```

One `moved` block per resource (or per module call when moving a whole module). For Terraform versions before 1.1, script `terraform state mv` commands per environment and review them like code.

### 6. Prove a no-op plan

Run `terraform plan` in each environment. The only acceptable result is moves and no create/destroy/replace. Any replacement means a missing or wrong `moved` mapping or an attribute that changed during extraction — fix and re-plan.

### 7. Apply, then add tests and versioning

Apply the moves in lower environments first, then production. Add `terraform test` coverage for the new module, document inputs and outputs, and if the module is shared, publish it with semantic versions and pin consumers to exact versions in production.

### 8. Retire moved blocks deliberately

Keep `moved` blocks until every environment and consumer has applied them; for shared modules keep them across at least one major version, since removing them early reintroduces destroy/create plans for lagging users.

## Rules

- NEVER combine a module extraction with functional changes in the same plan.
- NEVER apply a refactor whose plan contains destroy or replace actions.
- ALWAYS use `moved` blocks (or reviewed `state mv` scripts) for address changes.
- PREFER `for_each` with stable keys over `count` for collections.
- PREFER specific typed variables over catch-all maps.

## Examples

**VPC extraction:** A root `main.tf` defined one VPC, six subnets, route tables, and gateways inline (~400 lines). Extracted `modules/network` with `var.azs` and `var.cidr`; subnets moved to `for_each` keyed by AZ; ten `moved` blocks mapped old addresses. Plan in staging and production: "0 to add, 0 to change, 0 to destroy", only moves.

**Count to for_each:** `aws_iam_user.devs[2]` would have shifted every user when one was removed from the middle of the list. Converted to `for_each = toset(var.dev_usernames)` with `moved { from = aws_iam_user.devs[0] to = aws_iam_user.devs["alice"] }` for each user.

## Common Mistakes

- **Over-generic modules** taking `map(map(any))` that nobody can validate or document.
- **Deleting `moved` blocks immediately** after one environment applied them.
- **Changing defaults during extraction** (encryption, instance size), turning a no-op into replacements.
- **Module-to-module references** that make modules impossible to use separately.
- **Running `state mv` by hand** in production without a reviewed script.

## When NOT to Use

- Greenfield layouts of modules, environments, and state — use `design-terraform-project-structure`.
- Importing unmanaged resources into Terraform — use `import` blocks rather than moves.
- A configuration small enough that a module would only add indirection.
