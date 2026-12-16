---
name: optimize-client-bundle-imports
description: Use when writing or reviewing imports in a React, Next.js, or other bundled web app and the client bundle or server trace is larger than it should be — barrel-file imports of icon or utility libraries, heavy components loaded on first paint, analytics loaded before hydration, feature code shipped to users who never enable it, or dynamic paths built from variables.
source: web.dev — "Reduce JavaScript payloads with code splitting" and "Efficiently load third-party JavaScript"; React documentation — lazy and Suspense; Next.js documentation — Lazy Loading (next/dynamic), optimizePackageImports, Script component, output file tracing; webpack, Rollup, Vite and esbuild documentation on dynamic import analysis and tree shaking; vercel-labs/agent-skills vercel-react-best-practices bundle-* rules (MIT)
tags: [bundle-size, code-splitting, barrel-files, dynamic-imports, tree-shaking, third-party-scripts, preloading]
related: [audit-bundle-size, optimize-react-performance, optimize-frontend-asset-loading, profile-web-vitals, prevent-async-request-waterfalls]
---

# Optimize Client Bundle Imports

Write imports so the bundler ships only the code a user needs for the current screen: import modules directly instead of through barrels, split heavy and conditional features behind dynamic imports, defer third-party code until after hydration, keep import paths statically analyzable, and preload split chunks on user intent.

## Why This Is Best Practice

**Adopted by:** web.dev's guidance on reducing JavaScript payloads recommends route- and component-level code splitting; React ships `lazy`, Next.js ships `next/dynamic`, `optimizePackageImports`, and a `Script` component with loading strategies; every major bundler documents that dynamic imports must be statically analyzable. Vercel's React best-practice rules rank bundle size as a critical category alongside waterfalls.
**Impact:** JavaScript is the most expensive byte on the web — it must be downloaded, parsed, compiled, and executed on the main thread, delaying interactivity (INP, TTI) and often LCP. Barrel imports from large icon and component libraries can pull thousands of modules into development builds and, when tree shaking fails on side-effectful modules, into production bundles.
**Why best:** Auditing a bundle after the fact (`audit-bundle-size`) finds the problem; these import-level habits prevent it from being written in the first place and keep budgets from regressing.

Sources: web.dev — Reduce JavaScript payloads, Efficiently load third-party JavaScript; react.dev — lazy; Next.js docs — Lazy Loading, optimizePackageImports, Script, output; webpack, Rollup, Vite, esbuild docs; vercel-labs/agent-skills vercel-react-best-practices

## Steps

### 1. Import from the module, not the barrel

```ts
// Barrel: may evaluate every icon/component in the package
import { Check, X } from 'lucide-react'
import { Button } from '@/components'

// Direct: only what is used
import Check from 'lucide-react/dist/esm/icons/check'
import { Button } from '@/components/button'
```

For third-party libraries, prefer the framework's automatic rewrite (`optimizePackageImports` in Next.js, `babel-plugin-transform-imports`) over hand-written deep paths. Avoid creating internal `index.ts` re-export files in large app code.

### 2. Split heavy components out of the initial bundle

Editors, charts, maps, syntax highlighters, and video players rarely render on first paint. Load them with `React.lazy` / `next/dynamic` and a sized placeholder so layout does not shift. Disable SSR for browser-only widgets.

### 3. Load feature code only when the feature is active

Modules and large data (locale tables, emoji sets, PDF generators) used behind a toggle, permission, or route should be dynamically imported inside the branch that needs them — not imported at the top of a shared file.

### 4. Defer non-critical third-party code

Analytics, session replay, chat widgets, and error-reporting extras should load after hydration or on idle (`<Script strategy="afterInteractive" | "lazyOnload">`, or a dynamic import in an effect). Load critical ones (consent, payments) as early as needed and no earlier.

### 5. Keep dynamic paths statically analyzable

Bundlers and file tracers must know which files are reachable. A variable path forces them to include everything that might match:

```ts
// Unanalyzable — may bundle/trace the whole folder
const Page = await import(PAGES[name])
// Analyzable — explicit map of allowed modules
const PAGES = { home: () => import('./pages/home'), settings: () => import('./pages/settings') }
const Page = await PAGES[name]()
```

The same applies to server `fs` paths: prefer literal paths per branch over `path.join(dir, variable)`.

### 6. Preload on intent

After splitting, hide the latency: start the dynamic import on `pointerenter`/`focus` of the trigger (or when a feature flag resolves) so the chunk is ready by the click.

### 7. Verify with the analyzer

Build with a bundle analyzer and compare before/after; confirm the moved code now lives in an async chunk and that no barrel re-entered the main chunk.

## Rules

- No barrel imports from large libraries in client code.
- Components not visible on first paint are split.
- Feature- and permission-gated code is imported inside the gate.
- Third-party scripts load after hydration unless they are critical.
- Dynamic imports use explicit maps or literal paths.
- Every split chunk that a user is about to need is preloaded on intent.

## Examples

**Settings page:** A large rich-text editor was imported at the top of the settings route but used only in a modal. Moving it to `next/dynamic` with a skeleton and preloading on hover of "Edit bio" removed it from the initial chunk without a visible delay.

**Icon barrel:** `import { ... } from '@/icons'` re-exported 1,200 icons; development builds slowed and the production chunk included icons with side effects. Switching to direct imports and enabling `optimizePackageImports` for the icon library cut the chunk and dev compile time.

## Common Mistakes

- **Dynamic import with no placeholder**, causing layout shift.
- **Splitting tiny modules**, adding requests without saving bytes.
- **Loading analytics in `<head>` synchronously.**
- **Template-string dynamic imports** that pull an entire directory.
- **Assuming tree shaking works** on CommonJS or side-effectful packages without checking the analyzer.

## When NOT to Use

- Measuring and budgeting the bundle as a whole — use `audit-bundle-size`.
- Images, fonts, and CSS delivery — use `optimize-frontend-asset-loading`.
- Code that every route renders on first paint — splitting it only adds a request.
