---
name: design-figma-file-foundations
description: Use when creating or taking over a Figma file — by hand or through an AI agent using the Figma MCP or Plugin API — and screens are built with typed hex values, loose font sizes, absolute positioning, unnamed layers, and duplicated elements, so a rebrand, dark mode, or handoff means editing every frame by hand.
source: Figma Help Center — "Guide to variables in Figma", "Modes for variables", "Variable scopes", "Guide to auto layout", "Create and apply text styles", "Create components and variants"; Nathan Curtis (EightShapes), "Naming Tokens in Design Systems" (2020); W3C Design Tokens Community Group format; Brad Frost, "Atomic Design" (2016); elayadesign/ai-design-skills figma-designer skill (MIT)
tags: [figma, design-tokens, variables, auto-layout, text-styles, design-systems, file-hygiene]
related: [write-design-system-token, design-color-system, design-component-state-matrix, apply-design-to-code-fidelity, design-dark-mode-theme, apply-typography-hierarchy, design-spacing-and-layout-scale]
---

# Design Figma File Foundations

Before drawing screens, check what the file and its libraries already provide, then set up variables (spacing, radius, primitive colors, semantic colors with light and dark modes), named text styles, and a visible Foundations page; build every screen with auto layout bound to those tokens, components with full states, and named layers.

## Why This Is Best Practice

**Adopted by:** Figma introduced variables with modes and scopes (2023) as the native way to store tokens and theme designs; design-system teams at large product companies publish libraries built on variables, text styles, and component variants. The two-layer primitive → semantic token structure follows Nathan Curtis's naming guidance and the W3C Design Tokens format.
**Impact:** When every fill, padding, gap, and radius is bound to a variable, a rebrand edits the primitive palette once and dark mode is a mode switch, not a second set of frames. Auto layout makes frames resize with content, and named layers and components make Dev Mode handoff and AI agents' reads of the file accurate.
**Why best:** The alternatives — typed values everywhere, or a token set that lives in a doc but isn't bound — drift within weeks. Binding at creation time keeps the file the source of truth.

Sources: Figma Help Center (variables, modes, scopes, auto layout, text styles, components); Curtis (2020); W3C DTCG; Frost (2016); elayadesign/ai-design-skills (MIT)

## Steps

### 1. Inventory before creating

List local variable collections, text styles, and components; search connected libraries. Reuse what exists; extend rather than duplicate.

### 2. Create the variable collections

| Collection | Type / scope | Contents |
|------------|--------------|----------|
| `spacing` | Number, `GAP` | 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96 |
| `radius` | Number, `CORNER_RADIUS` | 0, 2, 4, 6, 8, 12, 16, 24, full |
| `Core Colors` | Color, one mode | Brand, neutral, and status palettes (≥10 shades each); alpha palette for overlays |
| `Color System` | Color, `Light` + `Dark` modes | Role tokens (`Surface/`, `Text/`, `Border/`, `Action/`, `Icon/`, `Overlay/`) aliasing Core Colors |

Scope variables to their use (fills, text, strokes) — never leave "all scopes" so pickers stay short.

### 3. Create named text styles

A fixed set on the type scale — e.g., Heading 1–6, Title 1–5, Body 1–6, Button sizes, Caption 1–5 — grouped in folders. Every text layer uses one; no loose sizes or weights.

### 4. Build a Foundations page

Show each collection: color swatches (both modes side by side), spacing bars, radius samples, one line per text style — each sample bound to its variable or style so it updates when tokens change. Label tokens and aliases; re-sync labels after edits.

### 5. Build screens with auto layout and bindings

Auto layout on every frame with children; padding, gap, radius, fills, and strokes bound to variables; designs bind to semantic (`Color System`) tokens only. Build section by section, screenshot, fix, continue.

### 6. Componentize and name

Anything used twice is a component with text properties and full state variants (`design-component-state-matrix`). Name layers by meaning (`Pricing / Card / Pro`); pages per area (`Foundations`, `Components`, `Screens`). Place new frames in empty canvas space; never move or delete existing work unasked.

### 7. Self-check

Search for unbound values, detached styles, default layer names, and contrast failures in both modes before reporting.

## Rules

- Reuse before create.
- Bind, don't type: every fill, stroke, radius, padding, and gap.
- Designs use semantic tokens; semantic tokens alias primitives.
- Light and dark are variable modes, not duplicate frames.
- Every text layer uses a text style.
- Auto layout on every container.
- Meaningful layer and page names.

## Examples

**Agent-built landing page in Figma:** First pass had 140 raw hex fills and 37 loose font sizes. Rebuilt: collections created, 26 text styles, Foundations page with bound samples; every section in auto layout bound to spacing tokens. Switching the `Color System` mode to Dark produced a working dark version with no extra frames; the brand color change later touched only `Core Colors/Primary`.

## Common Mistakes

- **Binding designs straight to primitives** (`Blue/500`), so themes and rebrands need re-binding.
- **Hardcoding opacity** on overlay layers instead of alpha variables.
- **Overriding weight on a styled text layer**, detaching the style.
- **Absolute positioning** inside content frames.
- **`Frame 427`, `Group 3`** layer names.
- **Token docs on the canvas that aren't bound** and silently go stale.

## When NOT to Use

- Quick throwaway sketches and moodboards.
- Defining the token values and naming policy itself — use `write-design-system-token`.
- Translating a finished Figma design into code — use `apply-design-to-code-fidelity`.
