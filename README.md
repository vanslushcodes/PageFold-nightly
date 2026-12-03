# Pagefold Nightly

Artifact-only repo for the Pagefold nightly channel. Source lives in the
private `vanslushcodes/pagefold` repo; this repo only holds the rolling
`nightly` prerelease.

## What is here

The `nightly` release is rebuilt on every push to the `nightly` branch and
its assets are replaced in place:

- `pagefold-nightly-setup.exe` — Windows (NSIS) installer
- `pagefold-nightly.apk` — Android (arm64)
- `latest.json` — desktop update manifest
- `nightly-android.json` — Android update manifest
- matching `.sig` files

## Install

Download the newest installer or APK from the
[`nightly` release](https://github.com/vanslushcodes/PageFold-nightly/releases/tag/nightly).

- **Windows**: run `pagefold-nightly-setup.exe`. It installs beside stable as
  **Pagefold Nightly**.
- **Android**: open `pagefold-nightly.apk` and allow install from this source.
  It installs as a separate app (`com.pagefold.app.nightly`).

Once installed, the app checks this release for updates and updates itself.
Stable clients never read this repo.