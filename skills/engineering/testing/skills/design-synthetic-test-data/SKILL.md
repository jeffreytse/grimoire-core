---
name: design-synthetic-test-data
description: Use when tests, demos, local development, or staging need data and the team is copying production dumps containing personal data, hand-typing a few unrealistic rows ("test1", "foo@bar"), or using random values that break business rules and foreign keys — so bugs hide behind data that never looks like production, or real customer data leaks into non-production environments.
source: GDPR Art. 5(1)(c), Art. 25 and Art. 32 — data minimisation, data protection by design, pseudonymisation; NIST SP 800-188 "De-Identifying Government Datasets" (2023); Gerard Meszaros, "xUnit Test Patterns" (2007) — fresh fixtures, test data builders; Lisa Crispin & Janet Gregory, "Agile Testing" (2009); ISTQB Foundation Level Syllabus v4.0 (2023) — test data; phuryn/pm-skills dummy-dataset (MIT)
tags: [test-data, synthetic-data, data-privacy, test-fixtures, data-generation, reproducible-tests]
related: [write-integration-test, design-test-pyramid, write-database-migration, run-load-test, apply-digital-twin-testing]
---

# Design Synthetic Test Data

Specify a dataset from its schema and business rules — types, realistic distributions, relationships, constraints, and deliberate edge cases — then generate it with a seeded, versioned script, validate it against the rules, and keep real personal data out of non-production environments.

## Why This Is Best Practice

**Adopted by:** GDPR's data minimisation and data-protection-by-design principles, and NIST SP 800-188's de-identification guidance, push organizations away from copying personal data into test environments; Meszaros' test data builders and fresh fixtures are standard xUnit practice; ISTQB treats test data preparation as a core test activity.
**Impact:** Production copies in dev and staging are a recurring source of breaches; uniform random data misses the skewed distributions, nulls, long strings and unicode where real bugs live. Seeded, rule-aware data gives reproducible tests that still look like production.
**Why best:** Hand-made rows are too few and too clean; production dumps are risky and slow to refresh; naive random generators violate invariants and create flaky tests. A declared spec plus a deterministic generator is safe, realistic, and repeatable.

Sources: GDPR (Regulation (EU) 2016/679); NIST SP 800-188 (2023); Meszaros, *xUnit Test Patterns* (2007); Crispin & Gregory, *Agile Testing* (2009); ISTQB CTFL v4.0 (2023)

## Steps

### 1. State the purpose

Unit/integration test, demo, analytics prototype, or load test — each needs different volume and realism. Demo data must look plausible; load data must match production cardinality and skew; unit fixtures should be minimal.

### 2. Write the data spec

For each entity/column: type, format, allowed range or enum, nullability, uniqueness, and **distribution** (e.g., ratings skew positive; order values are long-tailed; most users have 0–2 orders, a few have hundreds).

### 3. Encode relationships and business rules

Foreign keys reference existing parents; dates are ordered (`created_at <= shipped_at`); conditional rules hold ("refund only for orders with status delivered"); totals equal sums of line items. Generate parents before children.

### 4. Add deliberate edge cases

Include a labelled slice of boundary and hostile values: empty and max-length strings, unicode and RTL text, apostrophes ("O'Brien"), time-zone and DST boundaries, leap days, zero and negative amounts, null optional fields, duplicate-looking names.

### 5. Generate deterministically

Use a generator library (e.g., Faker-style libraries, property-based testing tools) or a script with a fixed seed so the same input produces the same data. Version the script with the code; regenerate rather than hand-edit outputs.

### 6. Keep real personal data out

Never use real names, emails, phone numbers, or IDs. Use reserved domains (`example.com`, RFC 2606) and reserved phone ranges where they exist. If production-derived data is unavoidable, de-identify per policy (pseudonymise, generalize, check re-identification risk) and treat it as personal data.

### 7. Validate the dataset

Run checks: schema conformity, constraint and FK integrity, rule assertions, distribution summaries vs. the spec, edge-case slice present. Fail the build if validation fails.

## Rules

- Spec first, generator second; the spec lives with the code.
- Seeded and reproducible — no unseeded randomness in tests.
- Realistic distributions, not uniform random.
- Edge cases are included on purpose and labelled.
- No real personal data outside production without approved de-identification.

## Examples

**Customer-feedback dataset for a classifier demo:** 1,000 rows; rating skew 40% 5-star, 30% 4-star, 20% 3-star, 10% 1–2; category "Bug" only with ratings 1–3; emails `@example.com`; 3% of texts empty, 2% over 2,000 characters, 5% non-English. Seed 42. Validation script asserts each rule and prints the rating histogram.

**Integration tests:** A test data builder creates `anOrder().withStatus(DELIVERED).withItems(2)` so each test declares only fields it cares about, with valid defaults for the rest — no shared mutable fixture file.

## Common Mistakes

- **Copying production** "just for staging."
- **Uniform random values** that never hit real distributions.
- **Broken referential integrity**, causing failures unrelated to the code under test.
- **Unseeded generation**, making failures irreproducible.
- **Only happy-path values.**

## When NOT to Use

- Model training where synthetic data would distort learning — that needs a dedicated synthetic-data or privacy-engineering review.
- Exploratory search for input-space bugs — use property-based or fuzz testing (`write-fuzz-harness`).
- Load testing that must replay real traffic patterns — use `run-load-test` with anonymized traces.
