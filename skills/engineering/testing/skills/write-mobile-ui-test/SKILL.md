---
name: write-mobile-ui-test
description: Use when writing or stabilizing native or cross-platform mobile UI tests (Espresso, XCUITest, Appium, Detox, Flutter integration tests) — tests use sleeps or coordinates, locate elements by XPath or visible text that changes with locale, reinstall the app between every test, or pass on one device and fail on another.
source: Android Developers — "Espresso", "Espresso idling resources", "Test your app's accessibility"; Apple Developer — "User Interface Tests" (XCTest/XCUITest) and accessibilityIdentifier docs; Appium docs — locator strategies and best practices; Detox docs — synchronization; Flutter docs — integration testing; LambdaTest/agent-skills appium-skill, espresso-skill, xcuitest-skill, detox-skill, flutter-testing-skill (MIT)
tags: [mobile-testing, espresso, xcuitest, appium, ui-test-synchronization, accessibility-identifiers]
related: [apply-page-object-pattern, fix-flaky-test, design-e2e-test-data-isolation, design-test-pyramid, audit-mobile-performance]
---

# Write Mobile UI Test

Locate elements by stable accessibility identifiers, synchronize on app idleness or explicit conditions instead of sleeping, control app state through launch arguments and APIs rather than UI setup, and run on a deliberate device matrix.

## Why This Is Best Practice

**Adopted by:** Google's Espresso (automatic UI-thread synchronization plus idling resources), Apple's XCUITest (`accessibilityIdentifier`, `waitForExistence`), Appium (accessibility-ID locator recommended over XPath), Detox (gray-box synchronization), and Flutter's integration testing all document the same principles.
**Impact:** Mobile UI tests are expensive to run and maintain; sleeps, coordinates, and XPath make them slow and flaky across devices, OS versions, and locales, which erodes trust in the suite.
**Why best:** Synchronizing on real app state and using identifiers built for testing makes tests fast and deterministic, and accessibility identifiers double as better accessibility hygiene.

Sources: Android Espresso and idling resources docs; Apple XCUITest docs; Appium docs; Detox docs; Flutter integration testing docs

## Steps

### 1. Keep UI tests few and focused

Put logic in unit tests and view-model tests; reserve device UI tests for critical journeys (onboarding, login, purchase) and platform integration (permissions, deep links, push).

### 2. Add stable identifiers in the app

Set `accessibilityIdentifier` (iOS), `testTag`/resource IDs or content descriptions (Android/Compose), `testID` (React Native), `Key` (Flutter). Locate by these first; avoid XPath, index paths, coordinates, and localized text.

### 3. Synchronize, never sleep

- Espresso: relies on UI-thread idleness; register idling resources (or use a counting resource around network/background work) for async work the framework can't see.
- XCUITest: `waitForExistence(timeout:)` or expectations on predicates before interacting.
- Appium: explicit waits on element conditions; zero implicit waits mixed with explicit.
- Detox: trust automatic synchronization; disable it only for known never-idle screens (animations, polling) and wait explicitly there.

### 4. Control app state without the UI

Use launch arguments/environment flags to set test mode, skip onboarding, select a mock backend, or inject a logged-in session; deep links to jump to screens; backend APIs to seed data. Reinstall or clear data only when the test is about first-run behavior — it's slow.

### 5. Handle system UI deliberately

Pre-grant permissions via test tooling or capabilities where possible; when testing the permission flow itself, interact with the system alert explicitly. Disable animations on test devices (Android developer options / test orchestrator settings).

### 6. Use screen/page objects

Encapsulate identifiers and actions per screen; tests read as user journeys and assert outcomes (`apply-page-object-pattern`).

### 7. Choose the device matrix by risk

Cover the minimum supported OS, the latest OS, a small screen, a large screen/tablet if supported, and the most common devices in your analytics. Run emulators/simulators per PR; real devices nightly or pre-release for hardware-dependent behavior (camera, biometrics, performance).

### 8. Capture evidence on failure

Screenshots, screen recordings, device logs (logcat / os_log), and the view hierarchy on failure, attached to CI results.

## Rules

- Accessibility/test identifiers first; no coordinates or XPath paths.
- No fixed sleeps; synchronize on idleness or explicit conditions.
- App state set via launch arguments, deep links, and APIs.
- Animations off on test devices.
- Device matrix chosen from analytics and supported-OS policy.
- Failures always ship screenshots and logs.

## Examples

**Flaky Appium login test:** Used `//XCUIElementTypeButton[2]` and `sleep(5)`. Added `accessibilityIdentifier = "login.submit"`, switched to accessibility-ID locators with explicit waits, and injected a test session via launch argument for all non-login tests. Runtime fell sharply and the flake disappeared.

**Espresso test failing on slow emulators:** Network calls on a custom executor weren't seen by Espresso. Wrapped the repository in a counting idling resource registered in test setup; the test now waits exactly as long as needed.

## Common Mistakes

- **`Thread.sleep` / `sleep()`** as synchronization.
- **Locating by localized text** — breaks in other locales.
- **Full reinstall before every test.**
- **Driving onboarding in every test** instead of skipping via launch args.
- **Only testing on the newest flagship simulator.**

## When NOT to Use

- Web E2E tests — use `design-e2e-test-data-isolation` and `apply-browser-reconnaissance-before-action`.
- Mobile performance profiling — use `audit-mobile-performance`.
- Diagnosing an existing flaky test — use `fix-flaky-test`.
