---
name: diagnose-frontend-bug-with-devtools
description: Use when a web page or front-end feature misbehaves — broken layout, JavaScript errors, failed or slow network requests, wrong state, poor performance — and debugging is happening by reading code and guessing instead of inspecting the running page in the browser's developer tools (by hand or through an AI agent with browser access).
source: Chrome DevTools documentation (Google, developer.chrome.com/docs/devtools); Firefox DevTools documentation (Mozilla); Chrome DevTools MCP server documentation (Google, 2025); Addy Osmani agent-skills (browser-testing-with-devtools), MIT
tags: [devtools, frontend-debugging, browser-testing, network-debugging, web-performance, ai-browser-agents]
related: [profile-web-vitals, apply-hypothesis-driven-debugging, audit-accessibility, apply-verification-status-reporting, design-agent-context]
---

# Diagnose Frontend Bug with DevTools

Reproduce the problem in a real browser, then gather runtime evidence from DevTools — console, DOM and styles, network, application state, performance — before changing code, and confirm the fix the same way.

## Why This Is Best Practice

**Adopted by:** Browser developer tools (Chrome DevTools, Firefox DevTools, Safari Web Inspector) are the standard front-end debugging environment, documented extensively by Google and Mozilla and taught in web development courses. Google's Chrome DevTools MCP server (2025) gives AI coding agents the same access, and agent-workflow collections (Addy Osmani's agent-skills) instruct agents to verify front-end work in a real browser.
**Impact:** Runtime inspection shows the actual DOM, computed styles, network responses and errors, rather than what the code is assumed to do — most front-end bugs (CSS cascade issues, failed requests, CORS errors, race conditions) are visible directly in DevTools panels. Verifying in the browser catches issues that unit tests and type checks can't see, such as layout and real network behavior.
**Why best:** The alternative — reading code and guessing, or trusting that tests passing means the UI works — wastes time and misses environment-specific problems. Evidence from the running page points straight to the cause and proves the fix.

Sources: Chrome DevTools documentation (developer.chrome.com/docs/devtools); Firefox Source Docs, DevTools user docs; Chrome DevTools MCP (github.com/ChromeDevTools/chrome-devtools-mcp); addyosmani/agent-skills `browser-testing-with-devtools`

## Steps

### 1. Reproduce reliably

Find exact steps, URL, browser, viewport and account state. Try an incognito window to rule out extensions and cached state.

### 2. Check the console first

Read errors, warnings and failed assertions with their stack traces; click through to source (with source maps). Note CORS, CSP and mixed-content errors.

### 3. Inspect the network

In the Network panel: failed requests (4xx/5xx), wrong payloads, missing headers, slow or blocked requests, caching. Compare request and response with what the code expects. Throttle to reproduce slow-network bugs.

### 4. Inspect DOM and styles

For layout bugs, select the element: check computed styles, which rule wins the cascade, box model, overflow, and responsive breakpoints. Edit styles live to test a fix.

### 5. Inspect state and storage

Check application storage (cookies, localStorage, IndexedDB), framework DevTools (React/Vue) for component state and props, and set breakpoints or logpoints to watch values change.

### 6. Profile performance when it's slow

Record a Performance trace or Lighthouse report; look for long tasks, layout thrashing, large bundles and slow LCP/INP (`profile-web-vitals`).

### 7. Fix and verify in the browser

Apply the fix, repeat the reproduction steps, confirm console and network are clean, and check other browsers and viewports where relevant. Report what was actually observed (`apply-verification-status-reporting`).

## Rules

- Reproduce before diagnosing.
- Gather runtime evidence before changing code.
- Console and network first; they explain most bugs.
- Test style fixes live before editing source.
- Verify the fix in the browser, not only with unit tests.
- Report only what you observed.

## Examples

**"Save button does nothing":** Console is clean; Network shows the POST returning 403 with a CSRF error because a recent change moved the API to a subdomain and the cookie is no longer sent. Fix: correct cookie domain and `credentials: 'include'`. Verified: POST returns 200 and the saved state appears after reload.

## Common Mistakes

- **Guessing from code:** hours spent on the wrong cause.
- **Ignoring the network panel:** backend errors mistaken for UI bugs.
- **Testing only with extensions and cache:** unreproducible results.
- **Declaring fixed after tests pass:** the page still broken.
- **No mobile/viewport check:** layout fixed on desktop only.

## When NOT to Use

- Backend-only bugs with no browser involvement — use server logs and debuggers.
- Systematic performance work across a site — use `profile-web-vitals` and performance budgets.
- Accessibility audits — use `audit-accessibility`.
