---
name: design-terminal-user-interface
description: Use when building or reviewing a full-screen terminal app, interactive prompt, picker, or REPL (Bubble Tea, Ratatui, Textual, Ink, ncurses) and it leaves the terminal broken on exit, flickers or freezes, garbles at narrow widths or with wide characters, is cluttered with borders and colors, or cannot be driven by scripts or screen readers.
source: Command Line Interface Guidelines (clig.dev); NO_COLOR convention (no-color.org); Unicode Standard Annex #11 — East Asian Width; The Elm Architecture (Model-View-Update, as used by Bubble Tea); WCAG 2.2 — use of color, keyboard; gfargo/tui-design-skill tui-design (MIT)
tags: [tui, terminal, cli-ux, keyboard-navigation, responsive-layout, accessibility]
related: [design-cli-command-surface, apply-keyboard-accessibility, design-empty-states, design-text-overflow-behavior, apply-accessible-color]
---

# Design Terminal User Interface

Pick the right output contract for a terminal tool, then design its layout, states, keys, and lifecycle so it restores the terminal on every exit, stays responsive, survives narrow windows, and remains usable without color or a full-screen UI.

## Why This Is Best Practice

**Adopted by:** Widely used TUIs such as lazygit, k9s, fzf, htop/btop, and helix share these conventions: alternate screen for sessions, inline for pickers, stable panels, keyboard-first, contextual help. clig.dev codifies the stream and exit-code contract; the NO_COLOR convention is honored by hundreds of tools.
**Impact:** A TUI that leaves raw mode on after a crash breaks the user's shell; one that blocks on I/O freezes; one that measures string length instead of cell width corrupts every row containing CJK or emoji. These are the failures users notice first and forgive least.
**Why best:** Classifying the product shape first prevents building a full-screen app where an inline prompt would compose better in pipelines, and a fixed review checklist catches lifecycle and width bugs before users do.

Sources: clig.dev; no-color.org; Unicode UAX #11; WCAG 2.2 SC 1.4.1, 2.1.1

## Steps

### 1. Classify the product shape

| Shape | Contract |
|---|---|
| One-shot command | No live UI; results on stdout, diagnostics on stderr, meaningful exit codes |
| Summon–choose–exit (picker) | Inline; draw UI on stderr or `/dev/tty`, print the chosen result to stdout |
| Full-screen session | Alternate screen, stable spatial layout, resize and suspend handled |

### 2. Find the core loop

Name the dominant workflow and its 5–8 most frequent actions; those get single-key bindings and permanent on-screen hints.

### 3. Sketch layout and every state

Draw ASCII wireframes at wide, 80×24, and a 60-column split. Include initial, loading, empty, partial, error, disconnected, stale, and "terminal too small" states. Every multi-pane layout needs a single-pane fallback.

### 4. Separate state from rendering

Keep model/update logic independent of drawing (MVU or equivalent). Never block the event loop on disk, network, or subprocesses — return results as messages. Redraw on input, data, resize, or an intentional tick, not in a busy loop.

### 5. Guarantee terminal restoration

Restore raw mode, cursor, mouse capture, and screen buffer on normal exit, Ctrl+C, errors, and panics — prefer the framework's managed cleanup. Handle suspend/resume (Ctrl+Z, launching `$EDITOR`) by restoring, waiting, re-entering, reloading data, and fully redrawing.

### 6. Measure width in cells

Use a wcwidth/grapheme library for every truncation and alignment. Truncate inside tables and show full values in a detail view. Virtualize lists beyond a few hundred rows.

### 7. Make meaning survive without color

Use semantic style tokens; honor `NO_COLOR`; pair color with text or symbols; provide an ASCII fallback for box-drawing and icons; offer a plain/`--no-tui` linear mode for scripts and screen readers.

### 8. Keep keys conventional

Every action keyboard-reachable; Ctrl+C cancels or quits; Esc backs out; `?` shows help; `/` searches. Don't let navigation aliases (j/k) steal keys from text inputs.

### 9. Run a clutter audit

Count border nesting depth (more than one border between the edge and content is usually too much), redundant encodings of one state (color + icon + label + marker), markers present on every row, and the share of cells spent on chrome. Name what to remove.

### 10. Test bottom-heavy

Unit-test state transitions; golden-test rendered frames at pinned sizes and color profiles; keep one or two PTY end-to-end tests for lifecycle; check non-TTY output and exit codes.

## Rules

- Choose the shape before the framework.
- No blocking work on the UI thread.
- Restore the terminal on every exit path.
- Width in terminal cells, never bytes or code units.
- Never color alone; honor `NO_COLOR`.
- Never print logs into the screen the TUI owns.

## Examples

**Picker that composes:** A branch picker drawn on stderr and printing the selected branch to stdout works as `git checkout $(pick-branch)`; the same tool as a full-screen app could not.

**Narrow split:** A three-pane log viewer at 60 columns collapses to a list with Enter to drill into details, instead of three unreadable 18-column panes.

**Clutter audit:** Each test row showed `[PASS]`, green text, a ✓, and a left marker — four signals for one bit. Keeping the ✓ plus color (with `PASS` in NO_COLOR mode) freed eight columns.

## Common Mistakes

- Full-screen UI for a task that should be a one-shot command.
- `len(s)` for alignment, breaking every row with emoji or CJK.
- Custom signal handling that fights the framework's cleanup.
- Debug prints written to stdout inside the alternate screen.
- Keyboard shortcuts with no discoverable help.

## When NOT to Use

- Pure one-shot CLI design (flags, exit codes, JSON output) — use a CLI command surface skill.
- Browser or native GUI interfaces.
- Shell scripts with no interactive interface.
