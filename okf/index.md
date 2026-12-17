---
okf_version: "0.3"
title: Oriz native apps knowledge
description: How the Android and Windows wrappers of oriz.in are built.
license: "AGPL-3.0-or-later"
---

# Oriz native apps knowledge

- Android: Capacitor 6, `server.url` = https://oriz.in/. The `android/android` project is generated in CI by `npx cap add android`. Debug-signed APK.
- Windows: Tauri v2, window `url` = https://oriz.in/, NSIS installer, `csp` null, no IPC permissions for the remote site.
- Release: `.github/workflows/release.yml` on tag `v*`.
- Local Android build is not possible without JDK and Android SDK; CI builds it.
