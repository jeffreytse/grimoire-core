---
name: apply-ime-composition-handling
description: Use when a web app adds custom keyboard handling to text input — Enter to send a chat message, Enter to search, Enter to add a tag, autocomplete selection — and users typing Chinese, Japanese, Korean, or other languages with an input method editor (IME) get unfinished text submitted when they press Enter to confirm a character.
source: W3C UI Events specification — KeyboardEvent.isComposing and composition events; MDN Web Docs, "KeyboardEvent.isComposing" and "Element — compositionend event"; WebKit Bugzilla issues 165004, 311717, 317127 (event ordering of IME keydown); Chrome for Developers input-handling guidance; ui-ux-pro-max-skill docs/ime-composition (nextlevelbuilder), MIT
tags: [ime, internationalization, keyboard-events, cjk-input, chat-ui, accessibility]
related: [design-form-validation, apply-keyboard-accessibility, apply-accessible-forms, apply-page-language, design-search-ux]
---

# Apply IME Composition Handling

In every custom Enter (or other key) handler on text input, ignore keys that belong to an active IME composition, cancel the default for the handled key first, keep composition confirmation separate from submission, and test with real input methods on every supported browser.

## Why This Is Best Practice

**Adopted by:** The W3C UI Events specification provides `isComposing` and composition events for exactly this case; chat and productivity apps used in East Asian markets (Slack, Discord, Notion, LINE) handle IME composition in their Enter-to-send logic. Browser vendors document event-ordering quirks — notably Safari, where the confirming keydown can arrive after `compositionend`.
**Impact:** Chinese, Japanese, and Korean users — a very large share of global internet users — confirm candidates with Enter. Handlers that ignore composition send half-typed messages, submit searches early, or create wrong tags, a frequent bug report class for chat and search UIs. The WebKit ordering issue means a composition flag alone isn't reliable.
**Why best:** The alternatives — listening only for `key === "Enter"`, or tracking compositionstart/end flags only — break for IME users or on Safari. Checking `isComposing` plus a narrow compatibility fallback, and preventing default before the check, handles all supported cases.

Sources: W3C UI Events; MDN `isComposing` and `compositionend`; WebKit bugs 165004, 311717, 317127; nextlevelbuilder/ui-ux-pro-max-skill docs/ime-composition.md

## Steps

### 1. Find custom key handlers on text input

Enter-to-send, Enter-to-search, tag inputs, comboboxes, inline editors, keyboard shortcuts while focus is in a text field.

### 2. Filter modifiers and decide the handled path

Handle only the exact keys you own (e.g., unmodified Enter); leave Shift+Enter for newlines and Ctrl/Meta combos to their own policy.

### 3. Prevent default, then check composition

```js
textarea.addEventListener('keydown', e => {
  if (e.key !== 'Enter' || e.shiftKey || e.ctrlKey || e.metaKey || e.altKey) return;
  e.preventDefault();                       // no stray newline or implicit submit
  if (e.isComposing || e.keyCode === 229) return;   // IME confirmation, not send
  if (!e.repeat) form.requestSubmit();      // route through the form
});
```
In React, read `event.nativeEvent.isComposing` (and `keyCode`) in `onKeyDown`.

### 4. Never submit from compositionend

Finishing composition is not consent to send.

### 5. Submit through the form

Use `requestSubmit()` so validation and submit handlers run; keep a visible submit button.

### 6. Test with real IMEs

Chinese Pinyin, Japanese, and Korean IMEs on Chrome, Safari, Firefox, and mobile keyboards you support; confirm candidates with Enter, then send with Enter.

## Rules

- Check `isComposing` in every custom text-input key handler.
- Keep the `keyCode === 229` fallback while supporting affected Safari versions.
- Prevent default for handled keys before the composition check.
- Never send on `compositionend`.
- Test with real input methods, not just English keyboards.

## Examples

**Chat app bug:** Japanese users' messages were sent after the first Enter, mid-conversion ("にほ"). Adding the composition check and preventing default first fixed it on Chrome; the 229 fallback fixed Safari, where the confirming keydown arrived after compositionend.

## Common Mistakes

- **Only checking `key === "Enter"`.**
- **Relying on composition flags alone** (Safari ordering).
- **Returning before `preventDefault`**, leaving a newline.
- **Submitting on compositionend.**
- **Testing only with Latin keyboards.**

## When NOT to Use

- Native text fields with default form submission and no custom handlers.
- Native mobile apps — use platform text input APIs.
- General keyboard accessibility — use `apply-keyboard-accessibility`.
