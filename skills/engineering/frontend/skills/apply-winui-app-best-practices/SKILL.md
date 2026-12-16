---
name: apply-winui-app-best-practices
description: Use when building, reviewing, or fixing a WinUI 3 / Windows App SDK desktop app in C# — and the UI uses hand-built toolbars and card borders instead of native controls, hardcodes light-only colors, freezes during I/O, has no plan for narrow windows, or is declared done because it compiled rather than because a window actually launched and worked.
source: Microsoft Learn — WinUI 3 and Windows App SDK documentation, "Design guidelines for Windows apps" (Fluent Design System), "Optimize your XAML markup and UI performance", and "Packaging overview"; microsoft/WinUI-Gallery; microsoft/WindowsAppSDK-Samples; Windows Community Toolkit documentation; openai/skills winui-app (Apache-2.0)
tags: [winui, windows-app-sdk, desktop-apps, xaml, csharp, fluent-design, dark-mode]
related: [apply-platform-design-conventions, design-dark-mode-theme, design-component-state-matrix, review-ui-before-delivery, apply-keyboard-accessibility]
---

# Apply WinUI App Best Practices

Make packaging explicit, structure the app around a single shell window with centralized resources, build from native WinUI controls and Fluent theme resources before customizing, keep the UI thread free, design for light, dark, and narrow widths, and verify every change by building and launching the app to a real, responsive window.

## Why This Is Best Practice

**Adopted by:** These are Microsoft's documented defaults for WinUI 3 and the Windows App SDK, demonstrated in the WinUI Gallery and WindowsAppSDK-Samples; Fluent Design is the system Windows' own inbox apps follow.
**Impact:** Native controls bring keyboard, narrator, high-contrast, theme, and input behavior for free; theme resources make light, dark, and high-contrast modes work without per-page fixes; keeping I/O off the UI thread prevents the "Not Responding" freezes users notice most. Launch verification catches the common class of WinUI failures (XAML compile or activation errors) that a green build does not.
**Why best:** Custom chrome and bespoke control systems look foreign on Windows, regress accessibility, and multiply maintenance; light-only colors break in dark mode; "it built" is not evidence the app starts.

Sources: Microsoft Learn WinUI / Windows App SDK docs; WinUI Gallery; WindowsAppSDK-Samples; Windows Community Toolkit docs

## Steps

### 1. Classify the task and verify the environment

Setup, new app, design, implementation, review, or troubleshooting? For setup, verify the toolchain (Windows App SDK workload, `dotnet new list winui` or the Visual Studio template) rather than assuming. Treat uncertain signals as uncertain.

### 2. Make packaging explicit

Decide packaged (MSIX; Store-like deployment, package identity for notifications and some APIs, Visual Studio F5) vs. unpackaged (repeatable CLI build-and-run, xcopy-style distribution) before scaffolding or refactoring. The choice affects launch, identity-dependent APIs, and deployment.

### 3. Structure the app

`App.xaml` for app-wide resources, startup, and unhandled-exception handling; one main window owning the shell (title bar, `NavigationView`, frame); `Pages/`, `Controls/`, `ViewModels/` (only if MVVM will be maintained), `Styles/` resource dictionaries, `Services/`. Prefer compiled `x:Bind` for typed bindings; use `Binding` only where the data context is genuinely dynamic.

### 4. Native controls first

Use stock WinUI controls and shell patterns: `NavigationView`, `CommandBar` for grouped actions, `InfoBar`, `ContentDialog`, `TeachingTip`, `ItemsView`/`ListView`/`GridView`. When customization is needed, compose, restyle, or re-template built-in controls with system resources before adding CommunityToolkit, and only then author a custom control. Avoid wrapping every section in extra `Border`s ("double cards").

### 5. Theme with resources

Support light and dark (and high contrast) by default. Use `ThemeResource` brushes and system typography styles; no hardcoded hex colors in pages. Apply Mica/Acrylic backdrops per Fluent guidance; use Segoe Fluent Icons.

### 6. Design for window sizes

Plan wide, medium, and narrow layouts with `VisualStateManager` adaptive triggers: collapse navigation, reduce padding, and hide or move nonessential commands at narrow widths rather than just shrinking them. Make scroll ownership explicit — don't nest a scrolling collection inside a vertically scrolling page and expect a horizontal rail to work.

### 7. Keep the UI thread free

Async I/O and background work with `await`; marshal UI updates back via the `DispatcherQueue`. Use virtualizing items controls for long lists and keep visual trees shallow. Profile (Visual Studio, or WPR/WPA with XAML frame analysis) before claiming a performance fix.

### 8. Accessibility and input

Set `AutomationProperties.Name` where content isn't self-describing, preserve keyboard focus order and visible focus, add `KeyboardAccelerator`s for common commands, and localize strings via resource files.

### 9. Build, launch, and verify

Build after each meaningful edit. Launch via the correct path for the packaging model and confirm objective success — a responsive top-level window with the expected title and content — not just a spawned process. For opaque XAML compiler errors, simplify back toward the template scaffold to isolate the cause. Check light and dark themes and a narrow width before signoff.

## Rules

- Packaging model decided explicitly, up front.
- Native WinUI controls and Fluent resources before custom UI or toolkit dependencies.
- Light and dark mode by default; no hardcoded theme colors.
- No blocking work on the UI thread.
- Explicit layouts for narrow, medium, and wide windows.
- Done means the app launched to a working window, not that it compiled.

## Examples

**Toolbar and theme fix:** A document page used a `StackPanel` of `Button`s in a `Border` with `Background="#FFFFFF"` and loaded files synchronously on click. Replaced with a `CommandBar` (primary and secondary commands, `KeyboardAccelerator`s), switched to `{ThemeResource LayerFillColorDefaultBrush}`, made loading `async` with an `InfoBar` for errors, added a narrow-width visual state that moves secondary commands into the overflow. Built, launched unpackaged, verified both themes at 1200px and 500px widths.

## Common Mistakes

- **Custom toolbars and chrome** — lose keyboard, overflow, and accessibility behavior.
- **Hardcoded colors** — unreadable in dark or high-contrast mode.
- **Synchronous file or network calls in event handlers** — frozen window.
- **Nested scroll viewers** — collapsed or unscrollable collections.
- **Packaging chosen by accident** — identity-dependent APIs fail at runtime.
- **Stopping at a green build** — activation errors only show at launch.

## When NOT to Use

- WPF, WinForms, UWP, or cross-platform frameworks (.NET MAUI, Avalonia) — guidance differs.
- Cross-platform design consistency questions — use `apply-platform-design-conventions`.
