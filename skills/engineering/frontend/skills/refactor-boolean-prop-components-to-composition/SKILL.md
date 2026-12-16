---
name: refactor-boolean-prop-components-to-composition
description: Use when a React component has grown a pile of boolean or mode props (isThread, isEditing, showAttachments, hideFooter) or renderX props, its body is a maze of conditionals, sibling UI outside it needs its internal state, or the same UI must work with different state sources — and you need to split it into compound parts, explicit variants, and a provider with an injectable state interface.
source: React documentation — "Passing Data Deeply with Context", "Sharing State Between Components" (lifting state up), "Passing JSX as children", React 19 release notes (ref as a prop, use(Context)); Kent C. Dodds, "Compound Components" and "Inversion of Control" (kentcdodds.com); Radix UI and Headless UI component architectures; Martin Fowler, "Refactoring" (2nd ed., 2018) — Replace Conditional with Polymorphism, Remove Flag Argument; vercel-labs/agent-skills vercel-composition-patterns (MIT)
tags: [react, component-composition, compound-components, boolean-props, context, dependency-injection, refactoring]
related: [design-component-api, design-component, apply-composition-over-inheritance, prevent-unnecessary-react-rerenders]
---

# Refactor Boolean-Prop Components to Composition

Replace a configurable monolith with small compound parts that read a shared context, explicit variant components that assemble only the parts they need, and providers that are the only place knowing how state is stored — so new cases are added by composing, not by adding flags.

## Why This Is Best Practice

**Adopted by:** Radix UI, Headless UI, Reach UI, and shadcn/ui all expose compound components (`<Dialog.Root>`, `<Dialog.Trigger>`, `<Dialog.Content>`) instead of flag props; the React docs teach lifting state up, context for deep sharing, and `children` for composition. Fowler's *Remove Flag Argument* refactoring targets the same smell at function level. Vercel publishes these as its composition rules for AI agents, noting that explicit compositions are easier for agents to modify correctly.
**Impact:** Each boolean doubles the possible states; a component with eight independent flags has 256 combinations, most never tested and some contradictory. Every new requirement adds another conditional inside one file that every consumer depends on.
**Why best:** Variant enums (see `design-component-api`) help when options are few and stable. When behavior and layout diverge per use case, composition keeps each variant explicit and self-contained while sharing parts — and lets state live wherever the use case needs it.

Sources: react.dev — Context, Sharing State, children, React 19 notes; Dodds, Compound Components; Radix UI docs; Fowler, *Refactoring* (2018); vercel-labs/agent-skills vercel-composition-patterns

## Steps

### 1. Inventory the flags

List every boolean, mode, and `renderX` prop and which call sites use which combination. Each distinct combination in real use is a candidate variant; combinations never used are dead branches.

### 2. Extract compound parts

Split the monolith into parts that each own one region or behavior — `Composer.Frame`, `Composer.Input`, `Composer.Footer`, `Composer.Submit`. Parts read shared state from context rather than props.

### 3. Define a generic context interface

Give the context a contract independent of any storage, in three groups:

```ts
interface ComposerContextValue {
  state: { input: string; attachments: Attachment[]; isSubmitting: boolean }
  actions: { update: (fn: (s: State) => State) => void; submit: () => void }
  meta: { inputRef: React.RefObject<HTMLTextAreaElement> }
}
```

Parts depend only on this interface.

### 4. Put state management in providers

Write one provider per state source — local `useState` for an ephemeral form, a global store for a synced channel draft, server state for an edit. Each implements the same interface. UI parts never import the store or sync hook directly.

### 5. Lift state so siblings can reach it

If a button or preview *outside* the visual frame needs the composer's state, wrap both in the provider rather than using refs, effects, or callbacks to pull state up. The provider boundary defines who can access the state, not the visual nesting.

### 6. Replace flags with explicit variants

```tsx
// Before
<Composer isThread channelId="abc" showAttachments showFormatting={false} />
// After
<ThreadComposer channelId="abc" />
<EditMessageComposer messageId="xyz" />
```

Each variant composes its provider and the parts it needs; differences are visible in JSX, not hidden in conditionals.

### 7. Prefer children over render props

Use `children` and part components for structure (`<Composer.Footer><Composer.Emojis/></Composer.Footer>`). Keep render props only when the parent must pass data back to the rendered content (e.g., list item renderers).

### 8. Adopt React 19 APIs when available

On React 19+, accept `ref` as a normal prop instead of `forwardRef`, and read context with `use(Context)`, which can also be called conditionally.

### 9. Migrate call sites incrementally

Keep the old component as a thin wrapper that maps flags onto the new variants, migrate call sites one by one, then delete the wrapper.

## Rules

- No new boolean props to customize behavior — add a part or a variant.
- Parts depend on the context interface, never on a concrete store.
- Providers are the only code that knows how state is stored or synced.
- State is lifted to the lowest provider that encloses every reader.
- Variant names describe the use case (`EditMessageComposer`), not flags.
- `children` for structure; render props only to pass data back.

## Examples

**Message composer:** One `Composer` had `isThread`, `isEditing`, `isForwarding`, `showAttachments`, and `hideSubmit`, with 40 conditionals. It became `Composer.*` parts, a `ComposerContext` interface, three providers (channel store, edit mutation, local state), and three variants. Adding "schedule message" meant one new part and one variant — no edits to existing variants.

**Forward dialog:** The dialog's "Forward" button sat outside the composer frame and used a ref to read its input. Wrapping the dialog in `ForwardMessageProvider` let the button call `actions.submit()` from context.

## Common Mistakes

- **Context that exposes the store itself** instead of an interface, re-coupling parts to one implementation.
- **One giant context value** that re-renders every part on every keystroke — split state and actions or use selectors.
- **Compound parts used outside their provider** without a clear error — throw a helpful message when context is missing.
- **Converting every two-flag component** — small, stable components don't need this.

## When NOT to Use

- A leaf component with one or two stable visual options — a `variant` prop is simpler (see `design-component-api`).
- Designing a brand-new component's public API from scratch — start with `design-component-api`, then apply this if flags appear.
- Re-render performance is the only issue — use `prevent-unnecessary-react-rerenders`.
