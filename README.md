# oriz-apps-native

Installable wrappers around https://oriz.in.

- `android/`: Capacitor app that loads oriz.in. CI builds a release-signed APK and AAB.
- `windows/`: Tauri v2 app that opens oriz.in. Builds an NSIS setup EXE.

Build in CI: push a tag `v0.1.0` or run the `release` workflow. Artifacts attach to the run and the release.

Local Windows build: `cd windows && npm install && npx tauri build --bundles nsis`.
Local Android build needs JDK 17 and the Android SDK: `cd android && npm install && npx cap add android && npx cap sync android && cd android && ./gradlew assembleDebug`.

Keystores are never committed. The release keystore lives outside git and is stored as the CI secrets ORIZ_KEYSTORE_BASE64, ORIZ_KEYSTORE_PASSWORD, ORIZ_KEY_PASSWORD and ORIZ_KEY_ALIAS.

License: AGPL-3.0-or-later
