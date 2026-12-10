# SL Post Stamps — Android WebView Wrapper

[![Build APK](https://github.com/Zektopic/SL-POST-APP/actions/workflows/build-apk.yml/badge.svg)](https://github.com/Zektopic/SL-POST-APP/actions/workflows/build-apk.yml)
![Android API](https://img.shields.io/badge/Android-API%2024--36%20(compileSdk%2037)-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/JDK-17%2B%20(CI%2021)-007396?logo=openjdk&logoColor=white)

An Android wrapper around the [Sri Lanka Philatelic Bureau storefront](https://stamps.slpost.gov.lk/).
The site is rendered in a `WebView`; the app supplies native chrome (toolbar,
bottom navigation, drawer) and injects CSS and JavaScript to adapt the desktop
site for mobile.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
  - [The JavaScript bridge](#the-javascript-bridge)
  - [Two palettes that must agree](#two-palettes-that-must-agree)
- [Repository structure](#repository-structure)
- [Build requirements](#build-requirements)
- [Building & testing](#building--testing)
- [Security](#security)
- [CI and releases](#ci-and-releases)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Native chrome around the site** — toolbar, bottom navigation bar with a live
  cart badge, and a drawer for account and information pages.
- **Toolbar actions** — search the catalogue from any page, share the current
  page or product, refresh, and open in the browser.
- **Light and dark themes** — the app follows the system theme, and the page
  follows the app: `MainActivity` marks `<html>` with `slp-dark` and
  `inject.css` swaps its palette.
- **Page-aware UI** — `page-detector.js` classifies each page (home, product,
  cart, sign-in, register, account, information) and reports it to the app over
  a JavaScript bridge, which drives the toolbar subtitle, the cart badge, the
  selected tab and the signed-in/signed-out menu state.
- **Injected styling** — `inject.css` and `inject.js` reflow the desktop site
  for a phone: a two-column product grid, a card-per-line cart, a collapsible
  search, quantity steppers, a full-screen image viewer, and the site's own
  header and footer hidden so the native toolbar can take over.
- **Session persistence** — cookies are flushed on pause, so a sign-in survives
  an app restart, and the last on-site page is restored on cold start (filtering
  out state-changing GET routes and POST-only endpoints via `ResumePolicy`).
- **Failure handling** — separate offline, unreachable and server-error
  screens; an offline screen reloads by itself when the connection returns; a
  WebView renderer killed by the system is rebuilt instead of crashing the app.
- **Downloads and uploads** — downloads are handed to `DownloadManager` with the
  session cookie attached (restricted to trusted `https://*.slpost.gov.lk` URLs);
  `<input type="file">` opens the system picker.
- **Pull to refresh and web-history back navigation.**

## Architecture

```text
MainActivity.kt        WebViewClient/WebChromeClient, navigation, toolbar,
                       drawer and bottom bar, error states, downloads, file
                       chooser, lifecycle and asset injection
Storefront.kt          The site's URLs and host rules; which tab a page is on
ResumePolicy.kt        Which pages are safe to reopen on a cold start
WebContentBridge.kt    @JavascriptInterface bridge exposed to the page as
                       `SLPBridge` — page type, auth state, cart count, product
PageType.kt            The page classification enum

assets/page-detector.js   Classifies the page, reports cart/auth/product
                          context to the bridge
assets/inject.js          Behaviour, gated by page type
assets/inject.css         Styling; all colours are tokens in its first block

res/layout/activity_main.xml   DrawerLayout > app bar + (WebView | error
                               screen | loading screen) + bottom bar
res/values/colors.xml          Light palette; values-night/ redefines it
```

### The JavaScript bridge

`page-detector.js` and `inject.js` are injected into a **third-party site that
this project does not control**. Consequences worth keeping in mind when
editing them:

- Selectors are assumptions. If the site's markup changes they stop matching,
  usually silently. Each block in `inject.css` starts with a comment recording
  the markup it expects.
- `SLPBridge` is reachable from page JavaScript, so anything it accepts is
  untrusted input. URLs coming across the bridge are validated against the
  storefront host before being stored or loaded, and text is length-limited
  before it is shown.
- The scripts and the stylesheet are injected only into pages on
  `stamps.slpost.gov.lk` itself, not into other hosts that happen to load in
  the WebView.

### Two palettes that must agree

The same colours live in two places: `res/values/colors.xml` (and
`values-night/`) for the native chrome, and the `:root` / `html.slp-dark`
blocks of `inject.css` for the page. Change them together.

## Repository structure

```text
.
├── .github/
│   ├── dependabot.yml                 Weekly updates for Gradle & GitHub Actions
│   └── workflows/build-apk.yml        CI build/test/lint & signed tag releases
├── app/
│   ├── build.gradle.kts               App module config (minSdk 24, targetSdk 36, compileSdk 37)
│   ├── proguard-rules.pro             R8 keep rule for WebContentBridge @JavascriptInterface
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml    Permissions, backup flags, MainActivity entry
│       │   ├── assets/                inject.css, inject.js, page-detector.js
│       │   ├── java/com/zektopic/slpoststamps/
│       │   └── res/                   Layouts, menus, themes, colors, XML security configs
│       ├── test/java/com/zektopic/slpoststamps/
│       │                              JVM unit & Robolectric smoke tests
│       └── androidTest/               Instrumentation test template
├── docs/RELEASING.md                  Keystore setup and tag-based release process
├── gradle/libs.versions.toml          Centralized Gradle dependency version catalog
├── build.gradle.kts                   Top-level Gradle build file
├── settings.gradle.kts                Repositories and module inclusion
└── SECURITY.md                        Vulnerability disclosure & security model
```

## Build requirements

- **Android SDK 37** (`compileSdk = 37`, `targetSdk = 36`, `minSdk = 24`)
- **JDK 17 or newer** (CI and `gradle/gradle-daemon-jvm.properties` use JDK 21).
  The Gradle (9.9.3) and Android Gradle Plugin (9.5.3) versions in this
  repository will not run on JDK 11.

## Building & testing

```bash
./gradlew assembleDebug          # debug APK
./gradlew testDebugUnitTest      # unit tests
./gradlew lintDebug              # Android Lint
```

The unit tests run on the JVM (`StorefrontTest`, `ResumePolicyTest`,
`WebContentBridgeTest`, `MainActivitySmokeTest`). `MainActivitySmokeTest` starts
the real Activity under Robolectric, so a layout, menu or theme that fails to
inflate is caught there rather than on a device. It downloads an Android runtime
jar the first time it runs.

## Security

Key hardening measures built into the app:

- **HTTPS-only & system CAs** (`app/src/main/res/xml/network_security_config.xml`):
  cleartext traffic is disabled globally and only system CA anchors are trusted.
- **WebView isolation** (`MainActivity.kt`): file/content/universal URL access
  and mixed content are disabled; Safe Browsing is enabled on API 26+.
- **Host & scheme allowlisting** (`Storefront.kt`, `MainActivity.kt`): only
  `https://*.slpost.gov.lk` stays in the WebView or triggers `DownloadManager`;
  unknown schemes (`intent://`, `file://`, `blob:`, etc.) are dropped.
- **Backup & transfer exclusions** (`AndroidManifest.xml`, `backup_rules.xml`,
  `data_extraction_rules.xml`): `android:allowBackup="false"`, and `slp_state.xml`
  plus `app_webview/` are excluded from cloud backup and device-to-device
  transfers.

See [SECURITY.md](SECURITY.md) for responsible disclosure instructions and
additional details.

## CI and releases

`.github/workflows/build-apk.yml` runs tests, lint and a debug build on every
push to `master`, `v*` tag, and pull request. Pushing a `v*` tag additionally
builds and publishes a **signed release APK** to GitHub Releases.

Debug APKs are CI artifacts only and are never published — they are debuggable
and signed with a throwaway key. See [docs/RELEASING.md](docs/RELEASING.md) for
keystore setup and the required repository secrets.

## Contributing

1. Fork or branch off `master` and keep changes focused.
2. Run `./gradlew testDebugUnitTest` and `./gradlew lintDebug` before opening a
   pull request.
3. Keep native palette updates (`res/values/colors.xml` & `values-night/colors.xml`)
   synchronized with CSS tokens in `app/src/main/assets/inject.css`.
4. Never commit signing keystores (`*.jks`, `*.keystore`, `*.p12`) or secrets.

## License

No `LICENSE` file is currently present in this repository. All rights remain
with the repository owner unless a license is added.
