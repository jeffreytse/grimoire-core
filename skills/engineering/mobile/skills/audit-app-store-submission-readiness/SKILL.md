---
name: audit-app-store-submission-readiness
description: Use when an iOS or macOS app is about to be submitted to Apple's App Store review, has just been rejected, or adds subscriptions, sign-in, user-generated content, AI features, or third-party SDKs — and nobody has checked the build, metadata, privacy declarations, and review notes against the App Review Guidelines.
source: Apple, "App Store Review Guidelines" (developer.apple.com/app-store/review/guidelines); Apple, "Privacy manifest files" and "Upcoming third-party SDK requirements" (2024); Apple, "Offering account deletion in your app"; truongduy2611/app-store-preflight-skills app-store-preflight-skills (MIT)
tags: [app-store-review, ios, app-rejection, privacy-manifest, in-app-purchase, release-checklist]
related: [design-mobile-privacy-controls, design-in-app-paywall, optimize-app-store-listing, apply-platform-design-conventions, audit-accessibility]
---

# Audit App Store Submission Readiness

Run a guideline-mapped preflight over the build, App Store Connect metadata, privacy declarations, and review notes before submitting, so predictable rejections are fixed in hours instead of discovered after a multi-day review round-trip.

## Why This Is Best Practice

**Adopted by:** Apple publishes the App Review Guidelines and a list of common rejection reasons; mobile teams and release managers routinely keep a pre-submission checklist keyed to guideline numbers.
**Impact:** Each rejection costs at least one more review cycle and can block a launch date. Many rejections are mechanical and detectable in advance — a crash on the reviewer's device, a missing demo account, subscription terms not shown, a missing privacy manifest for a listed SDK.
**Why best:** Mapping each finding to its guideline number makes fixes unambiguous and lets you answer App Review with the exact clause, rather than guessing at what the reviewer meant.

Sources: Apple App Store Review Guidelines; Apple privacy manifest documentation (2024)

## Steps

### 1. Identify the app type and load the matching sections

Every app: 1 (Safety), 2 (Performance), 4 (Design), 5 (Legal/Privacy). Add 3.1 for purchases and subscriptions, 1.2 for user-generated content, 1.3 and 5.1.4 for kids, 5.1.1 and 5.1.3 for health data, 3.1.5 for cryptocurrency, 5.4 for VPN, and the current AI/third-party data-sharing provisions in 5.1.2 for apps that send user content to external AI services.

### 2. Check completeness and stability (2.1)

Release build, no placeholder content, no crashes on a clean install on the oldest supported OS and current device. Provide a working demo account (or demo mode) and review notes explaining non-obvious features, hardware needs, and where flagged features live.

### 3. Check metadata accuracy (2.3)

Screenshots show the real app; name, subtitle, and keywords contain no competitor or unrelated trademarks; no references to other platforms; description matches what the build does; character limits respected in every locale.

### 4. Check purchases and subscriptions (3.1.1, 3.1.2)

Digital goods use In-App Purchase; the paywall shows price, period, and what is included; Terms of Use and Privacy Policy links appear both in the purchase flow and in the App Store metadata; Restore Purchases is available.

### 5. Check privacy (5.1)

- Privacy policy URL in metadata and inside the app.
- Privacy nutrition label matches actual collection, including SDKs.
- `PrivacyInfo.xcprivacy` present, declaring required-reason API usage; every SDK on Apple's listed-SDK set ships its own signed manifest.
- Purpose strings for every permission, requested in context.
- Account deletion available in-app if accounts can be created (5.1.1(v)).
- Explicit consent naming the provider before personal data goes to a third-party AI service.

### 6. Check sign-in and design (4.8, 4.2, 4.0)

If you offer third-party social login, also offer an equivalent privacy-focused option such as Sign in with Apple (4.8). The app must do more than wrap a website (4.2). Follow Human Interface Guidelines for core interactions.

### 7. Check entitlements and APIs (2.5)

Only public APIs; remove unused entitlements and background modes; justify any temporary-exception entitlements on macOS.

### 8. Report, fix, and re-check

List findings as Rejection risk / Warning / Passed, each with guideline number, file or metadata field, and fix. Re-run the affected checks after every fix; mark resolved only when the re-check passes.

## Rules

- Cite the guideline number for every finding.
- Review notes and a working demo account on every submission that needs login.
- Every feature behind a flag must be reachable and described for the reviewer; never gate features on detecting the review environment.
- Privacy declarations must match observed SDK behavior, not intentions.
- Re-verify against the current guidelines; they change several times a year.

## Examples

**Subscription rejection avoided:** The paywall showed price but no link to Terms of Use; metadata lacked the EULA link. Both added before submission (3.1.2).

**SDK manifest:** An analytics SDK on Apple's list was two major versions old and shipped no privacy manifest; upgrading it and declaring `UserDefaults` usage in the app's manifest cleared the upload warning.

**Demo access:** A B2B app requires SSO. Review notes include a demo tenant and credentials, avoiding a 2.1 "unable to sign in" rejection.

## Common Mistakes

- Submitting with a debug or TestFlight-only configuration.
- Treating rejections as reviewer whim instead of mapping them to a clause.
- Filling the privacy label from memory instead of auditing SDKs.
- Hiding features from review with environment checks (bait-and-switch, 2.3.1).
- Relying on a stale checklist after Apple updates the guidelines or SDK minimums.

## When NOT to Use

- Google Play or other stores — their policies differ.
- Enterprise or custom-app distribution outside public App Review.
- App Store listing conversion optimization — use an app store listing skill.
