# HyperFragz — Antigravity Project Guide

Personal Android app (Kotlin, Jetpack Compose, Material 3, minSdk 26, compile/target 37) that gives `fragrantica.com` a native UI. Sideloaded via GitHub Releases, not the Play Store.
Owner: Hosni (GitHub `hystericmoon`). Public repo: https://github.com/hystericmoon/hyperfragz

> **Project status:** Parked at **v1.2.1** (2026-12-01). No active feature work planned unless Hosni revisits it.

## How it works

- A **hidden WebView** (`SiteController.kt`) loads `fragrantica.com` and is the only data source. It stays composed full-size under the opaque Compose screens (`ui/App.kt`) so the site's lazy loading keeps working.
- Document-start scripts (injected with `androidx.webkit` `addDocumentStartJavaScript`):
  - `assets/bridge.js` — search page: reads Algolia InstantSearch (Vue 3) state, applies filters/sort/query, posts `PageState` JSON to `VitrineNative.onState`.
  - `assets/extract.js` — perfume page: extracts every section into JSON, posts to `VitrineNative.onDetail` (`detail-partial` while streaming, `detail` when complete). Selectors live in the `X` object at the top; patch them there when the site changes.
  - `assets/skin.css` — styling for the visible fallback ("Open on Fragrantica") and hides ads; `html.hf-hidden` turns off all animations while the page is hidden.
- `assets/adhosts.txt` — blocked hosts (suffix match), `host/path` prefixes, and `*/path` (any non-fragrantica host). Checked in `SiteController.isAd`.
- Native screens: `ui/IndexScreen.kt` (The Index, `design/1+3`), `ui/RefineSheet.kt` (`design/2`), `ui/DetailScreen.kt` (`design/4`), `ui/SavedScreen.kt`, `ui/UpdateUi.kt`. Tokens in `ui/Theme.kt` ("Night Vitrine"; fonts Instrument Serif italic + Geist). The PNGs in `design/` are the spec.
- `Detail.kt` models; `Detail.mergedOver` keeps sections the site briefly drops while re-rendering.
- `Favorites.kt` — saved perfumes in SharedPreferences. `Updater.kt` — GitHub Releases update check/download/install (`FileProvider` + `REQUEST_INSTALL_PACKAGES`).
- Links: `MainActivity` handles `VIEW` intents for `fragrantica.com` `/perfume/` + `/search` and `SEND` text containing a link → `SiteController.openLink`.

## Hard-won lessons (don't undo these)

- **Eager sections** (`extract.js`, top): on perfume pages, `IntersectionObserver` reports every non-ad target visible immediately, and `requestIdleCallback` fires at once. Without this, sections took 6–7 s; with it, ~2–3 s. `loadAll` only scrolls as a fallback after 2.5 s.
- `extract.js` must never declare a function named `performance` (it shadowed `performance.now()` and silently broke the eager trigger). The longevity/sillage reader is `perfCounts`.
- **Ad-shield** (anti-adblock) loads from an inline loader with rotating domains (`butcornyyet.com`, `neverveto.com`, `html-load.cc`…). It's blocked by its path `*/script/d3d3lmzyywdyyw50awnhlmnvbq` (base64 `"www.fragrantica.com"`). When it ran it cost ~60% CPU continuously. If CPU climbs again, profile first (`tools/cdp.py --profile`).
- The hidden page's animations made the app redraw at 120 fps → `html.hf-hidden` CSS.
- `MainActivity.onPause/onResume` pause the WebView (timers + rendering) in the background.
- Renderer death (memory pressure) → `onRenderProcessGone` recreates the WebView; the UI is keyed on `site.webView`. Hidden-page drift is corrected by `resyncIfDrifted`.
- Refine sheet: fixed height + `sheetGesturesEnabled = false` (otherwise it jiggles when scrolled).
- **Bar colours (WCAG 1.4.11, 3:1):** `V.Ramp` (`#CFA53B` → `#6B6345`, every step ≥ 3:1 on ground) for the rating split, `V.BarMid` (`#8C7942`, 3.41 on track) for skin meters ≥ 12% and Best worn rows 4+, `V.Olive` for minor skin buckets. Segment bars carry a `contentDescription` with every bucket's share. Don't reintroduce colours under 3:1 for data marks.

## Build, run, release

- **JDK:** Android Studio's JBR (`/Applications/Android Studio.app/Contents/jbr/Contents/Home`) on Mac; CI uses Temurin 21. Gradle 9.8.1, AGP 9.4.1, Kotlin 2.4.21. SDK platform package is `platforms;android-37.0`.
- **Debug:** `./gradlew :app:assembleDebug` → id `com.hosni.hyperfragz.debug`, label "HyperFragz Debug" (installs beside the release build). `./run.sh` builds, installs, and launches on a connected device/emulator.
- **Debug-only:** intent extras `--es open <url>` and `--ez crashPage true`; logcat tag `Vitrine` logs `detail +Nms complete=… sections` for timing; WebView DevTools enabled.
- **Release (from Mac):** Bump `versionCode` + `versionName` in `app/build.gradle.kts`, commit, then tag and push:
  ```bash
  git tag -a vX.Y.Z -m "Plain-language release notes for the user"
  git push origin main vX.Y.Z
  ```
  `.github/workflows/release.yml` (~3.5 min) builds, signs with repo secrets (`KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), and publishes `HyperFragz-X.Y.Z.apk`. Merging a version-bump PR with a `## Release notes` section also auto-tags and publishes. Apps on 1.1.3+ show the Update banner on next launch.
- **Signing key:** **Not in the repo** (`keystore/`, `keystore.properties` are gitignored); exists locally on Hosni's Mac, in backup, and in GitHub secrets. Never commit it. Cert SHA-256: `fa727de5…11ccc6` (changing keys breaks updates).

## Testing

### Screenshot & unit tests (`app/src/test`)
Roborazzi + Robolectric render each screen on the JVM from sample data (`Samples.kt`) at 390×844 dp ×2. Golden images live in `app/src/test/screenshots/`.
- `./gradlew :app:verifyRoborazziDebug` — fails if any screen changed.
- `./gradlew :app:compareRoborazziDebug` — writes `*_compare.png` (`reference | diff | new`) to `app/build/outputs/roborazzi/`.
- `./gradlew :app:recordRoborazziDebug` — accept intended visual changes and commit updated PNGs.
- `.github/workflows/screenshots.yml` runs verify on every PR.

### Saved pages (`tools/pages/`)
When Fragrantica changes its markup, fix `extract.js` / `bridge.js` against offline saved pages:
- Save from the Debug app: **FRAGRANTICA** (or **⋮** on a perfume) → **Share page for testing**.
- Clean before committing (public repo — no member usernames or review text): `node tools/pages/clean.cjs <file>`.
- Put in `tools/pages/saved/<name>.html` (keep first line `<!-- hf-url: … -->`) and run `node tools/pages/check.cjs` (`--update` to accept changes).

### On-device tools (`tools/`)
Requires `adb` to a phone or emulator (`ANDROID_SERIAL` if multiple attached; Samsung A55 `RRCX5049JQF`, emulator AVD `Vitrine_Pixel`):
- `tools/ui.sh tap|list|shot|state`, `tools/open.sh <url>`, `tools/fwd.sh` (DevTools on `:9222`), `tools/cdp.py` (`--profile` / `--reload`), `tools/timing.sh`, `tools/cpu.sh`, `tools/frames.sh`.
- Baselines (phone): sections ≤ ~3 s; idle CPU ~1–2% for app and renderer; 0 idle frames.
- Before a release, smoke-test search, a filter, opening a perfume + Back, Saved, and "Open on Fragrantica" (R8 minification only runs in release builds).

## Working with Hosni

- Explain things in plain, simple language with measured numbers when testing on the phone.
- Keep the "unofficial, not affiliated with Fragrantica" disclaimer; no prefetching or automated/bulk requests.
- Never publish Fragrantica members' usernames or review text (including in README screenshots or saved test pages).
- Release notes should be written in plain language from the user's perspective (what changed on screen).
