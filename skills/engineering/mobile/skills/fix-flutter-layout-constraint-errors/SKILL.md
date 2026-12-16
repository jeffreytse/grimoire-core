---
name: fix-flutter-layout-constraint-errors
description: Use when a Flutter screen throws "RenderFlex overflowed", "Vertical viewport was given unbounded height", "InputDecorator cannot have an unbounded width", "Incorrect use of ParentDataWidget", or "RenderBox was not laid out", or shows yellow-and-black overflow stripes, and you need the root-cause fix rather than a hard-coded size.
source: Flutter documentation, "Understanding constraints" (docs.flutter.dev/ui/layout/constraints); Flutter docs, "Common Flutter errors" (docs.flutter.dev/testing/common-errors); Flutter DevTools, "Flutter Inspector" layout explorer; flutter/skills flutter-fix-layout-issues (BSD-3-Clause)
tags: [flutter, layout, constraints, mobile-ui, debugging, overflow]
related: [design-mobile-project-structure, write-mobile-ui-test, apply-responsive-text, audit-mobile-performance]
---

# Fix Flutter Layout Constraint Errors

Resolve Flutter layout errors by finding the first constraint violation in the log and fixing the parent–child constraint mismatch it describes, using the rule "constraints go down, sizes go up, parent sets position".

## Why This Is Best Practice

**Adopted by:** The Flutter team's "Understanding constraints" guide and "Common Flutter errors" page, and the official Flutter agent skill, prescribe this exact diagnosis-by-error-message approach.
**Impact:** Layout errors in debug builds become clipped content, blank areas, or grey error widgets in release builds. Patching them with fixed heights or wrapping everything in `SingleChildScrollView` hides the mismatch and breaks on other screen sizes, text scales, and locales.
**Why best:** Every one of these errors is a specific negotiation failure — a child got unbounded constraints it cannot handle, or asked for more space than its parent has. Naming the failing pair and choosing the widget that supplies the missing constraint fixes the cause and keeps the layout responsive.

Sources: docs.flutter.dev/ui/layout/constraints; docs.flutter.dev/testing/common-errors; Flutter DevTools Inspector; flutter/skills flutter-fix-layout-issues

## Steps

### 1. Capture the first error

Run in debug mode and read the console from the top. "RenderBox was not laid out" and similar follow-on errors are cascades — scroll up to the first exception and the widget it names ("The relevant error-causing widget was ...").

### 2. Identify the parent–child pair

Open the Flutter Inspector (DevTools) layout explorer on that widget. Note what constraints the parent passes (bounded or unbounded on each axis) and what size the child wants.

### 3. Apply the fix for the error type

| Error | Cause | Fix |
|---|---|---|
| Vertical viewport was given unbounded height | `ListView`/`GridView` inside a `Column` (or other unbounded vertical parent) | Wrap the list in `Expanded`/`Flexible`, or give it a bounded `SizedBox` height |
| InputDecorator ... unbounded width | `TextField` inside a `Row` | Wrap the field in `Expanded` or `Flexible` |
| RenderFlex overflowed by N pixels | Children of `Row`/`Column` want more than the available space | Wrap the flexible child in `Expanded`/`Flexible`; for text, set `overflow`/`maxLines` or allow wrapping; for genuinely long content, make the region scrollable |
| Incorrect use of ParentDataWidget | `Expanded`/`Flexible` not a direct child of a `Flex`, or `Positioned` not a direct child of a `Stack` | Move it to be the direct child of the required parent |

### 4. Prefer flexible constraints over magic numbers

Use `Expanded`, `Flexible`, `LayoutBuilder`, `ConstrainedBox`, or `FittedBox` to adapt to the available space. Use fixed `SizedBox` dimensions only when the design truly calls for a fixed size.

### 5. Re-run and stress the layout

Hot reload, confirm the error and stripes are gone, then check a small screen, landscape, a large text scale factor, and a long-string locale. Fix any new error with the same loop.

### 6. Lock it in

Add a widget test that pumps the screen at a narrow size and large text scale and asserts no exceptions (`tester.takeException()` is null).

## Rules

- Fix the first error in the log; ignore cascades until it is resolved.
- `Expanded`/`Flexible` must be direct children of `Row`/`Column`/`Flex`; `Positioned` of `Stack`.
- NEVER silence an overflow by hard-coding a height that only fits one device.
- NEVER wrap a whole screen in `SingleChildScrollView` to hide a flex overflow.
- Nested scrollables need a bounded size on the scroll axis.

## Examples

**List in a column:** A header `Text` plus `ListView` inside `Column` threw "Vertical viewport was given unbounded height". Wrapping the `ListView` in `Expanded` let it take the remaining space and scroll.

**Search row:** `Row(children: [Icon(...), TextField(...)])` threw the unbounded-width InputDecorator error. `Expanded(child: TextField(...))` fixed it.

**Long names:** A `Row` with avatar, name, and timestamp overflowed for long German names. The name became `Flexible(child: Text(name, overflow: TextOverflow.ellipsis, maxLines: 1))`.

## Common Mistakes

- **Chasing "RenderBox was not laid out"** instead of the earlier constraint error.
- **`Expanded` inside a `Container` or `Padding`** that sits inside the `Row` — it must be the direct child.
- **`shrinkWrap: true` on long lists** to make them fit a `Column`, which lays out every item and hurts performance.
- **Testing only on one emulator** at default text scale.

## When NOT to Use

- Structuring app layers, state, and data access — use `design-mobile-project-structure`.
- Jank or slow frames rather than layout exceptions — use `audit-mobile-performance`.
- Web or CSS layout problems — this skill is specific to Flutter's constraint model.
