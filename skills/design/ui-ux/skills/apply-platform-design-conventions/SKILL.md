---
name: apply-platform-design-conventions
description: Use when building an app for iOS, Android, web, or desktop — especially a cross-platform app sharing one design — and controls, navigation, typography, or motion follow one platform's idioms everywhere, so users on the other platforms find it foreign or broken.
source: Apple Human Interface Guidelines; Google Material Design 3 and Material Adaptive guidance; Microsoft Fluent 2 Design System; Jakob Nielsen, "Jakob's Law of Internet User Experience" (2000); ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [platform-conventions, human-interface-guidelines, material-design, cross-platform, native-controls, consistency]
related: [apply-jakobs-law, design-touch-interactions, design-navigation-patterns, design-app-navigation-behavior, design-visual-style-direction]
---

# Apply Platform Design Conventions

Keep the brand consistent across platforms but adopt each platform's conventions for navigation, controls, typography, gestures, and motion — use native or native-equivalent components, and customize only where the brand truly requires it.

## Why This Is Best Practice

**Adopted by:** Apple, Google, and Microsoft each publish design systems (HIG, Material 3, Fluent) that app-store reviewers and users treat as the expected behavior. Major cross-platform apps (e.g., Airbnb, Spotify) keep brand visuals shared while adapting navigation and controls per platform. Frameworks like Flutter and React Native ship platform-adaptive widgets.
**Impact:** Jakob's Law: users spend most of their time in other apps, so they expect yours to work the same way. Native controls inherit accessibility (VoiceOver/TalkBack), Dynamic Type, keyboard support, and future OS updates for free. Apple's App Review Guidelines cite non-standard UI as grounds for rejection in some cases.
**Why best:** The alternatives — one identical custom UI everywhere, or fully custom controls — save design effort but break muscle memory and accessibility. Platform conventions reduce learning cost and bugs.

Sources: Apple HIG; Material Design 3; Fluent 2; Nielsen, NN/g (2000); Apple App Review Guidelines §4; nextlevelbuilder/ui-ux-pro-max-skill quick reference §4, §9

## Steps

### 1. List the platforms and their key differences

| Area | iOS | Android | Web/desktop |
|------|-----|---------|-------------|
| Top-level nav | Bottom tab bar | Navigation bar / rail, top app bar | Top nav or sidebar |
| Back | Edge swipe, back button top-left | System back / predictive back | Browser back, breadcrumbs |
| Type | SF Pro, Dynamic Type styles | Roboto/brand, Material type roles | System or brand web fonts |
| Controls | Switches, action sheets | Material switches, bottom sheets, FAB | Native form controls |

### 2. Separate brand from behavior

Share colors, typography personality, iconography, and voice. Adapt structure and behavior per platform.

### 3. Prefer native or native-equivalent components

Date pickers, switches, sheets, menus, share sheets, text fields. Customize visuals within the component, not its behavior.

### 4. Respect system settings

Dynamic Type / font scale, dark mode, reduced motion, increased contrast, locale and RTL.

### 5. Follow platform motion and gestures

Platform transitions (push vs shared-axis), back gestures, pull-to-refresh, haptics conventions.

### 6. Test on each platform with its users

Review on real devices; ask platform-native users what feels wrong.

## Rules

- Brand shared; behavior native.
- Use system components before custom ones.
- Never break system back, gestures, or text scaling.
- Customize only with a clear brand or usability reason.
- Test on every target platform.

## Examples

**Cross-platform banking app:** Shared palette, icons, and illustrations. iOS uses a bottom tab bar, large titles, and action sheets; Android uses a Material navigation bar, top app bar, bottom sheets, and supports predictive back; web uses a sidebar with breadcrumbs. Date selection uses the native picker on each.

## Common Mistakes

- **iOS design shipped to Android:** back chevrons and no system-back handling.
- **Custom switches** that ignore accessibility.
- **Ignoring Dynamic Type** with fixed font sizes.
- **Over-customization:** reinventing standard controls.
- **Mixing paradigms** on one platform.

## When NOT to Use

- Games and immersive experiences with their own interaction model.
- Brand-led marketing sites where expression outweighs convention.
- Defining the visual style itself — use `design-visual-style-direction`.
