# Privacy — code walkthrough

[← All features](../README.md) · [How it works](FUNCTIONALITY.md)

- The release `AndroidManifest.xml` declares one permission, `INTERNET`, for the exchange rates. The CI step "Permissions stay minimal" fails if any other appears.
- `android:allowBackup` is not set, so it is on. Setting it to `false` would also block recovery after switching phones: left open on purpose.
- `tools/build_apks.sh` reads each APK's permissions with `aapt2` and refuses any `android.permission.*` other than `INTERNET` (a library could add one).
