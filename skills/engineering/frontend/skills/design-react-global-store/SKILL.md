---
name: design-react-global-store
description: Use when adding or refactoring client-side global state in React with an external store (Zustand, Redux Toolkit, Jotai, Valtio) — components re-render on unrelated store changes, a single store has grown into a grab bag of state and side effects, server data is copied into the store and goes stale, or non-React code needs to react to store changes.
source: Zustand documentation (TypeScript guide, "Prevent rerenders with useShallow", slices pattern, subscribeWithSelector middleware); Redux Style Guide (redux.js.org — keep state minimal and serializable, derive data with selectors, model actions as events); React documentation, useSyncExternalStore and "Choosing the State Structure"; TanStack Query documentation (server state vs client state); microsoft/skills zustand-store-ts and react-flow-node-ts (MIT)
tags: [react, state-management, zustand, selectors, typescript, rerenders]
related: [prevent-unnecessary-react-rerenders, design-frontend-project-structure, apply-shared-state-separation, design-component-state-matrix, optimize-react-performance]
---

# Design React Global Store

Keep a global store small, typed, and split into state plus named actions, and have every component subscribe through narrow selectors, so updates re-render only the components that read the changed slice.

## Why This Is Best Practice

**Adopted by:** The Redux Style Guide (minimal state, derived data via selectors, logic in reducers/actions not components), the Zustand docs (typed `create<T>()`, slices, `useShallow`), and React's own `useSyncExternalStore` contract — every external store re-renders a subscriber when its selected value changes by reference.
**Impact:** Reading the whole store (`const s = useStore()`) re-renders the component on every update anywhere; in canvas, editor, or dashboard apps this turns one drag event into hundreds of renders. Copying server responses into a global store creates a second cache with no invalidation, the usual source of stale UI.
**Why best:** Selector-based subscriptions give fine-grained updates without sprinkling `memo` everywhere, named actions keep mutation logic testable outside components, and separating server state (a query cache) from client state keeps each tool doing what it is designed for.

Sources: zustand.docs.pmnd.rs; redux.js.org/style-guide; react.dev useSyncExternalStore and "Choosing the State Structure"; tanstack.com/query "Does TanStack Query replace Redux?"

## Steps

### 1. Decide what belongs in the global store

Put in: client state shared by distant components (selection, canvas mode, open panels, drafts, user preferences). Keep out: server data (use a query cache such as TanStack Query/SWR/RTK Query), local UI state used by one subtree (`useState`), URL state (router), and anything derivable.

### 2. Type state and actions separately

```ts
interface CanvasState { nodes: Node[]; selectedId: string | null; mode: 'view' | 'edit' }
interface CanvasActions { select(id: string | null): void; updateNode(id: string, patch: Partial<NodeData>): void }
type CanvasStore = CanvasState & CanvasActions;
```

This makes the serializable part obvious (for persistence, devtools, tests) and keeps the action surface reviewable.

### 3. Keep state minimal and normalized

Store ids and records (`byId` maps) rather than nested copies; derive counts, filtered lists, and "selected node" in selectors. Never store a value that can be computed from other state.

### 4. Put mutation logic in actions

Components call `updateNode(id, patch)`, not `set(...)` with inline logic. Actions are the only writers; they are plain functions you can unit-test by calling them on a fresh store.

### 5. Subscribe with narrow selectors

- One primitive or stable reference per selector: `const mode = useCanvas(s => s.mode)`.
- For several fields, select an object wrapped in shallow comparison (`useShallow` in Zustand, `shallowEqual` in react-redux) — a selector returning a new object each time re-renders every update.
- Select actions individually; they are stable references.
- Pass ids down to list items and let each item select its own record, then wrap the item in `memo`.

### 6. Split large stores into slices

Group by feature (canvas, panels, session) using a slices pattern or separate stores. A slice owns its state and actions; cross-slice reads go through `get()` inside actions, not component wiring.

### 7. React to changes outside React deliberately

For side effects such as autosave, analytics, or syncing to a canvas library, subscribe to a selected value (`subscribeWithSelector` or `store.subscribe` with your own comparison) and unsubscribe on teardown. Keep these subscriptions in one module, not scattered in components.

### 8. Test the store without rendering

Create the store per test (factory function or reset in `beforeEach`), call actions, assert on `getState()`.

## Rules

- No whole-store subscriptions in components.
- Server data lives in a query cache, not the global store.
- Derived data is computed in selectors, never stored.
- Only actions write state; components never call raw `set`.
- Selectors return primitives, stable references, or shallow-compared objects.
- Every out-of-React subscription has an owner that unsubscribes.

## Examples

**Node editor (React Flow + Zustand):** each custom node is wrapped in `memo` and selects only `s.mode` and the `updateNode` action; the canvas selects `nodes` and `edges`. Dragging one node updates `nodes` but property panels that select `s.selectedId` do not re-render.

**Before / after:**

```ts
// Before: re-renders on any change, mutation logic in component
const { nodes, selectedId, set } = useCanvas();
// After
const selected = useCanvas(s => (s.selectedId ? s.byId[s.selectedId] : null));
const updateNode = useCanvas(s => s.updateNode);
const { mode, zoom } = useCanvas(useShallow(s => ({ mode: s.mode, zoom: s.zoom })));
```

**Autosave outside React:** `useCanvas.subscribe(s => s.nodes, debounce(save, 1000))` registered once at app start, returning an unsubscribe used on logout.

## Common Mistakes

- Destructuring from `useStore()` with no selector.
- Mirroring fetched API data into the store and hand-writing refetch/invalidation.
- Storing `filteredItems` alongside `items` and `filter`.
- One monolithic store file mixing unrelated features and async effects.
- Defining selectors that build new arrays/objects without shallow comparison or memoization.
- Sharing a module-level store between tests so state leaks across cases.

## When NOT to Use

- State used by one component or a small subtree — `useState`/`useReducer` and props are simpler.
- Apps whose shared state is almost entirely server data — a query cache alone is enough.
- Rarely-changing values like theme or locale — React context is sufficient.
