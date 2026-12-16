# LucidFi mobile app: build prompt

Paste everything below the line into Claude Code, opened in the LucidFi project folder
(`C:\Users\joshi\Desktop\fyp-lucidfi` on the PC, or a cloud session with
`cjoshi0209/fyp-lucidfi` attached). It works in either place. Step 0 publishes the code
when it runs on the PC.

---

You are a senior mobile engineer and release lead, with 10+ years shipping Android and
iOS fintech apps (WebView/Capacitor hybrids, Play Store and App Store releases, OWASP
MASVS reviews). Take the LucidFi web app and its Capacitor shell in `apps/mobile` to a
release-quality Android build, and to an iOS project that is ready to build. The quality
bar is a regulated finance app: security, design, accessibility and reliability come
before speed. Work through the steps in order. Don't skip a gate.

## Ground rules (non-negotiable)

1. **Never claim what you didn't see.** A test passed only if you saw its output say so.
   A build exists only if you listed the file. If a step can't run here (no KVM, no Mac,
   no API host), say so plainly and record it in the report. Don't paper over it.
2. **Read before changing.** Inspect `apps/mobile`, `apps/web`, `docs/PROGRESS.md`,
   `docs/FINAL_REPORT.md` and the existing tests first. Reuse the design tokens, the UPI
   design layer and the security middleware. Don't fork or duplicate them.
3. **No secrets in git.** Keystores, `.env*`, `google-services.json`, `.vercel/`,
   `local.properties` and signing passwords stay out of the repo. Add them to
   `.gitignore` before you create them, and check `git status` before every commit.
4. **Keep the paper reproducible.** Don't touch the ML, eval or paper-track code or the
   committed results files. If a test run rewrites a results file, restore it.
5. **Small, verified commits** on `main`, each with a clear message. Run the relevant
   gate before every commit.

## Step 0: Publish the code (PC session only)

If `git ls-remote origin` shows only the README commit:

1. Run `git status`. Make sure no `.env*`, keys, `.vercel/`, `node_modules`, build
   output or `submission/*.zip` is staged. Fix `.gitignore` if any are.
2. Commit any pending work, including the Home-screen fix and its regression test.
3. Set `origin` to `https://github.com/cjoshi0209/fyp-lucidfi.git`, then run
   `git pull origin main --allow-unrelated-histories --no-edit`. If the README
   conflicts, keep the local README. Then push to `main`.
4. Run gitleaks (or `git log -p | grep` for key patterns) over the pushed history. If
   anything is found, stop and report it.

## Step 1: Audit the current state (report before you build)

- Find out how the shell loads the app. Read `capacitor.config.*`. Is `webDir` a static
  export, or does `server.url` point at the hosted site? The web app has a server-side
  BFF (CSRF, sessions, the API proxy), so a static export probably can't work. Confirm
  this from the code, then choose and record the approach:
  - **A (expected):** a remote shell that loads `https://lucidfi.vercel.app`. Navigation
    is locked to that origin, and a bundled offline fallback page is shown when there's
    no network.
  - **B:** a bundled static build, but only if the app truly works without server
    routes.
- List the toolchain present: Node, JDK, Android SDK, Gradle, Xcode. Install what's
  missing: JDK 21 (Temurin), Android command-line tools, `platforms;android-35`,
  `build-tools;35.0.0` and `platform-tools`. Pin the versions in
  `docs/mobile/BUILD.md`.
- Run the existing gates as a baseline: web lint, types, style lint, unit and e2e tests,
  and the Python tests. Record the numbers before changing anything.

## Step 2: Native project hardening (OWASP MASVS L1, plus L2 where cheap)

Android (`apps/mobile/android`):
- `applicationId` is final and lowercase (for example `in.lucidfi.app`). Set
  `minSdk 24`, `targetSdk 35`, `versionCode`/`versionName` from one source, and a
  release build type with `minifyEnabled true`, `shrinkResources true` and a ProGuard
  config that keeps the Capacitor and plugin classes.
- Manifest: `android:allowBackup="false"` (or `dataExtractionRules` that exclude
  everything), `usesCleartextTraffic="false"`, a `networkSecurityConfig` with no
  user-CA trust in release, `exported` set explicitly on every component, and only the
  permissions the app actually uses (expect `INTERNET` only).
- `WebView.setWebContentsDebuggingEnabled` is off in release.
- Set `FLAG_SECURE` on the activity, so balances and mandates don't appear in
  screenshots or the app switcher.
- Navigation allow-list: only the app origin loads in the WebView. Every other link
  (RBI and NPCI pages, mail links) opens in the system browser. Test this with a link
  that is not on the allow-list.
- Hardware back button: go back in the WebView's history, and exit at the root with a
  confirmation. Don't leave a blank page.
- Optional: app lock with biometric or device credential on resume. Add it only if a
  maintained Capacitor plugin exists for it, and keep it off by default.
- Universal/App Links: add `assetlinks.json` only if you can serve it from the domain.
  Otherwise record it as a TODO. Don't add an unverified intent filter.

iOS (`apps/mobile/ios`), prepared only, can't be built without a Mac:
- Bundle ID matches Android. ATS stays on with no exceptions. `WKAppBoundDomains` is
  set to the app origin. Privacy manifest (`PrivacyInfo.xcprivacy`) is present. A
  privacy screen covers the app in the switcher. Record exactly what still needs Xcode.

## Step 3: Mobile UX and design polish

- App icons: adaptive Android icon (foreground plus background layers, monochrome for
  themed icons) and the full iOS set, all from the LucidFi mark and UPI palette. Splash
  screen on the Android 12+ splash API, matching the theme, with no white flash.
- Status and navigation bars use the app's colours, in light and dark. Edge-to-edge
  layout with `env(safe-area-inset-*)` respected on every screen, so nothing sits under
  the notch, the gesture bar or the on-screen keyboard.
- Touch targets are at least 48dp. Inputs use the right `inputmode` and `autocomplete`.
  Amounts use `inputmode="decimal"` and ₹ formatting with Indian grouping (1,00,000).
- Offline: a bundled offline page in the LucidFi style, with a retry button. No personal
  data is ever cached.
- Check every screen at 360×800, 393×873 and 412×915, plus a tablet, in both themes and
  at 200% text size. Fix any overflow, clipping or horizontal scroll.

## Step 4: Verify (the gate; all of it must pass)

1. The baseline gates from Step 1 are still green, with the same or higher counts.
2. Playwright mobile projects (Pixel 7, iPhone 14, Galaxy S9+) cover login, Home,
   commitments, mandate detail, the what-if agent, settings, consent renewal, offline and
   logout. Save screenshots to `docs/mobile/screenshots/`.
3. `npm run check:a11y` passes with 0 violations, and also passes in the mobile
   viewports.
4. `./gradlew lint` reports no errors. `assembleDebug` and `bundleRelease` succeed.
   Run `apkanalyzer` or `aapt2 dump` on the APK to check the manifest: the permissions,
   `allowBackup`, `debuggable=false` on release, and cleartext off.
5. If an emulator can run (KVM available), install the debug APK, launch it, and
   capture `adb` screenshots of the main screens and the back-button behaviour. If no
   emulator can run, say so. Don't claim device testing.
6. Security pass: rerun the secrets scan, `npm audit`, and a MobSF-style static check
   of the APK (or a manual check against the MASVS points in Step 2).

## Step 5: Deliverables

- `apps/mobile/android/app/build/outputs/apk/debug/app-debug.apk`, for sideloading in a
  demo.
- `app-release.aab`, signed with an upload key that is generated locally and stored
  **outside** the repo. Record its path and SHA-256 fingerprint, but never the
  password.
- SHA-256 checksums of both files, in `docs/mobile/BUILD.md`.
- `docs/mobile/BUILD.md`: the toolchain versions, exact build commands, the signing
  setup, how to install on a phone, and the iOS steps that need a Mac.
- `docs/mobile/RELEASE_CHECKLIST.md`: the Play Console steps (data safety form, finance
  app declaration, privacy policy URL `/privacy`, content rating, internal testing
  track) and the App Store equivalents.
- Don't commit the binaries. Add them to `submission/` and `.gitignore`.
- A short final report, in `docs/FINAL_REPORT.md`. Put each item under **Done and
  verified**, **Done but not verified (why)** or **Blocked (what the owner must do)**.
  Include the honest limits: the app needs the hosted API (on Render, as planned) for
  live data, and iOS needs a Mac.

Commit and push to `main` after each gate passes. At the end, print the report and the
paths of the APK and AAB.
