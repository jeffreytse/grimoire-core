---
name: apply-typescript-best-practices
description: Use when writing, reviewing, or configuring TypeScript (.ts/.tsx) code — and the codebase leans on `any`, unchecked `as` assertions, loose compiler settings, or types that allow impossible states, so the type checker catches far fewer bugs than it could.
source: TypeScript Handbook and TSConfig reference (Microsoft); typescript-eslint recommended and strict configurations; Dan Vanderkam, "Effective TypeScript" (O'Reilly, 2nd ed. 2024); pstack (typescript-best-practices, principle-type-system-discipline), MIT
tags: [typescript, type-safety, strict-mode, discriminated-unions, static-typing, frontend-engineering]
related: [apply-illegal-states-unrepresentable, apply-boundary-validation, configure-pre-commit-hooks, apply-source-driven-development, design-component-api]
---

# Apply TypeScript Best Practices

Turn on strict compiler settings, keep `any` and unchecked assertions out, model data so illegal states can't be represented, and validate untrusted data at boundaries so the types inside can be trusted.

## Why This Is Best Practice

**Adopted by:** The TypeScript team's TSConfig reference recommends `strict` mode, and `tsc --init` enables it by default; typescript-eslint's recommended and strict configs are standard in TypeScript projects at companies such as Microsoft, Google, Airbnb and Stripe. Vanderkam's "Effective TypeScript" is a widely used practitioner reference.
**Impact:** Gao, Bird & Barr's study "To Type or Not to Type" (ICSE 2017) found that adding TypeScript or Flow annotations would have detected about 15% of public bugs in a sample of JavaScript projects — and that benefit depends on the type system actually being used strictly. Loose settings and pervasive `any` silently turn the checker off where bugs live.
**Why best:** The alternatives — non-strict configs, `any` to silence errors, and `as` casts on external data — give the appearance of type safety without the guarantees. Strict settings, precise types and boundary validation let the compiler catch errors before runtime.

Sources: TypeScript TSConfig reference (typescriptlang.org/tsconfig); typescript-eslint shared configs (typescript-eslint.io); Vanderkam, "Effective TypeScript" (2024); Gao, Bird & Barr, "To Type or Not to Type: Quantifying Detectable Bugs in JavaScript," ICSE (2017); backnotprop/pstack `typescript-best-practices`

## Steps

### 1. Configure strictly

Enable `"strict": true`, plus `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` (where practical), and `noImplicitOverride`. Run `tsc --noEmit` in CI and pre-commit (`configure-pre-commit-hooks`). Use typescript-eslint's recommended-type-checked config.

### 2. Ban unsafe escapes

- Prefer `unknown` over `any`; narrow before use.
- Avoid `as` assertions and non-null `!`; when unavoidable, isolate and comment why.
- Never use `@ts-ignore`; use `@ts-expect-error` with a reason if you must.

### 3. Validate at boundaries

Parse untrusted data (API responses, form input, environment variables, JSON) with a runtime validator (e.g., Zod, Valibot) and derive types from the schema. Inside the boundary, trust the types (`apply-boundary-validation`).

### 4. Make illegal states unrepresentable

Use discriminated unions instead of bags of optional fields; exhaustive `switch` with a `never` check; literal unions instead of loose strings; branded types for semantic primitives (UserId vs OrderId) (`apply-illegal-states-unrepresentable`).

### 5. Let inference work; annotate boundaries

Annotate exported function parameters and return types; let local variables infer. Use `satisfies` to check object literals without widening. Prefer `readonly` for data that shouldn't change.

### 6. Keep types simple

Prefer clear types over clever type-level programming; extract named types; avoid deeply nested generics unless they pay for themselves in a library.

## Rules

- `strict` on, checked in CI.
- No `any`; use `unknown` and narrow.
- No unchecked `as` on external data — validate it.
- Discriminated unions and exhaustive checks for variant data.
- Annotate public boundaries; infer locals.
- Prefer simple, named types over type gymnastics.

## Examples

**Before:** `const user = (await res.json()) as User; if (user.status === 'active' && user.deletedAt) ...` with `status: string` and optional fields. **After:** a Zod schema parses the response; `type User = { status: 'active' } | { status: 'deleted'; deletedAt: Date }`; a `switch (user.status)` with a `never` default makes adding a new status a compile error until handled.

## Common Mistakes

- **Non-strict config:** null and implicit-any bugs slip through.
- **`any` to silence errors:** the checker turned off where it matters.
- **Casting API data:** runtime shape differs from the type.
- **Optional-field soup:** states like "deleted but no deletedAt."
- **Over-engineered types:** unreadable generics nobody can maintain.

## When NOT to Use

- Quick throwaway scripts — strictness still helps, but don't over-model.
- Generated code (API clients) — configure the generator instead of editing output.
- Library type-definition authoring with advanced generics — follow library-specific guides.
