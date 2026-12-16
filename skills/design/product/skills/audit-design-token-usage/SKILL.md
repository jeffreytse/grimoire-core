---
name: audit-design-token-usage
description: Use when a product has design tokens but you suspect drift — hard-coded hex values and pixel sizes in code, near-duplicate grays, components that break in dark mode or a rebrand, or tokens defined but never used — and you need an inventory of where the token system is and isn't actually applied.
source: W3C Design Tokens Community Group, "Design Tokens Format Module" (draft specification); Salesforce, Lightning Design System design tokens (origin of the term, Jina Anne and Jon Levine, 2014); Brad Frost, "Atomic Design" (2016); Nathan Curtis, "Naming Tokens in Design Systems" (EightShapes, 2020); owl-listener/designer-skills design-token-audit (MIT)
tags: [design-tokens, design-system, audit, hard-coded-values, theming, consistency, design-debt]
related: [write-design-system-token, design-theming-architecture, build-design-system-governance, design-dark-mode-theme, design-figma-file-foundations]
---

# Audit Design Token Usage

Inventory every color, spacing, type, radius, shadow, and motion value used in code and design files, classify each as token-backed, hard-coded-but-matching, or off-system, and turn the result into a prioritized remediation list.

## Why This Is Best Practice

**Adopted by:** Teams maintaining Salesforce Lightning, Material, Carbon, and Polaris tokens enforce usage with lint rules and periodic audits; the W3C Design Tokens Community Group format exists precisely so tokens are the single source of truth across platforms.
**Impact:** Every hard-coded value is a place where a rebrand, dark mode, or contrast fix will silently not apply. Near-duplicate values (twelve grays where the palette has six) erode visual consistency and make the system impossible to reason about.
**Why best:** Visual review cannot see whether a correct-looking value is a token or a literal. A systematic, code-level audit is the only way to find drift before a theme change exposes it.

Sources: W3C DTCG format draft; Salesforce Lightning Design System; Frost (2016); Curtis (2020)

## Steps

### 1. Export the token source of truth

List all tokens by tier (primitive/reference, semantic/system, component) with resolved values per theme.

### 2. Extract values in use

Scan stylesheets, style objects, native code, and design files for literal values: colors (hex, rgb, hsl), lengths (px, rem, dp, pt), font sizes and weights, radii, shadows, durations, z-indexes. Record file and component for each hit.

### 3. Classify every value

- **Token** — referenced by token name. Good.
- **Matching literal** — hard-coded but equal to a token's value. Easy fix; still breaks on theme change.
- **Near-miss** — close to a token (#F5F5F6 vs #F5F5F5, 15px vs 16px). Usually drift; map to the nearest token.
- **Off-system** — no reasonable token. Either a missing token or a one-off to remove.
- **Wrong tier** — component code using primitives (`blue-500`) instead of semantic tokens (`color-action-primary`); breaks theming.

### 4. Find unused and duplicate tokens

Tokens never referenced are candidates for deprecation; tokens with identical values and overlapping meaning should be merged.

### 5. Compute coverage and hotspots

Report token coverage per category and per component/area; list the components with the most literals. A single shared component with ten literals is a higher priority than ten one-off pages.

### 6. Prioritize and fix

Order by blast radius: shared components first, then theming-critical categories (color before spacing), then high-traffic screens. Add lint rules that reject new literals so the audit doesn't need repeating for the same problem.

## Rules

- Audit code, not screenshots — correct-looking values may still be literals.
- Semantic tokens in components; primitives only inside the token layer.
- Near-misses are mapped to existing tokens, not turned into new tokens by default.
- Every new token proposed by the audit names the semantic role it serves.
- Close the audit with automated enforcement.

## Examples

**Drift found:** An audit finds 23 distinct grays in CSS against a palette of 8; 15 are within a few RGB units of a palette step. They are mapped to the nearest semantic token; 2 genuinely new needs become a proposal for `color-border-subtle`.

**Theming bug explained:** Dark mode leaves white cards on a dark page. The audit shows the card uses `#FFFFFF` (matching literal) instead of `color-surface-raised`; replacing it fixes dark mode and high-contrast themes at once.

## Common Mistakes

- **Counting only colors** and ignoring spacing, radius, and motion.
- **Turning every near-miss into a new token**, inflating the system.
- **Fixing page by page** instead of shared components first.
- **No lint rule afterward**, so drift returns within months.
- **Treating primitive-token use as compliant** when it bypasses theming.

## When NOT to Use

- No tokens exist yet — define them first with `write-design-system-token`.
- You are designing how themes map through token layers — use `design-theming-architecture`.
