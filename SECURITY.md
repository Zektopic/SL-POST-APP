# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in **SL Post Stamps** (`Zektopic/SL-POST-APP`), please report it responsibly rather than opening a public issue:

1. Use **GitHub Private Vulnerability Reporting** on this repository (**Security** → **Advisories** → **Report a vulnerability**), or contact the repository maintainers directly.
2. Include a clear description of the issue, steps to reproduce, affected files or Android versions, and any proof-of-concept details.
3. Allow reasonable time for investigation and a fix before disclosing the details publicly.

## Supported Versions

Security fixes target the default branch (`master`) and the latest tagged `v*` release.

## Security Model & Implemented Controls

Because this application wraps a third-party storefront (`https://stamps.slpost.gov.lk/`) inside an Android `WebView` with an injected JavaScript bridge, the following controls are enforced in the codebase:

- **Transport security**: `app/src/main/res/xml/network_security_config.xml` sets `cleartextTrafficPermitted="false"` globally and restricts trust anchors to the system CA store (`<certificates src="system" />`).
- **WebView hardening**: `MainActivity.kt` disables file access (`allowFileAccess`, `allowContentAccess`, `allowFileAccessFromFileURLs`, `allowUniversalAccessFromFileURLs`), blocks mixed content (`MIXED_CONTENT_NEVER_ALLOW`), enables Safe Browsing on API 26+, and restricts script/stylesheet injection strictly to `https://stamps.slpost.gov.lk`.
- **Navigation & downloads**: `Storefront.kt` enforces exact/suffix host matching (rejecting lookalike domains), upgrades `http://` and `www.stamps.slpost.gov.lk` links to canonical `https://stamps.slpost.gov.lk`, hands external `http`/`https` and approved external schemes to the system browser/apps, drops unknown schemes (`intent://`, `file://`, `blob:`, etc.), and restricts `DownloadManager` requests to trusted `https://*.slpost.gov.lk` URLs.
- **Untrusted JS bridge inputs**: `WebContentBridge.kt` treats all data from `SLPBridge` as untrusted. `MainActivity.kt` validates `accountUrl` against the storefront host and `/users/view/` path before persisting or loading it, clamps cart counts (`0..999`), and truncates page-supplied strings shown in native UI.
- **Session & backup protection**: `AndroidManifest.xml` sets `android:allowBackup="false"`, and `backup_rules.xml` / `data_extraction_rules.xml` explicitly exclude `slp_state.xml` and `app_webview/` from cloud backup and device-to-device transfer.
- **Release signing**: Signing keystores and passwords are never stored in git; release builds in `.github/workflows/build-apk.yml` read signing secrets from GitHub Actions Secrets and remove temporary keystore files after building.
