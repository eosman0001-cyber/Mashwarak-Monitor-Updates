# DEEN updates

Update channel for the DEEN Android wrapper app (package `com.islam.debt`),
which only opens https://debt.mshwarak.org. No personal data or secrets here.
It lives in this repo because the GitHub connector cannot create a new
repository; the `deen/` folder keeps it separate from Monitor updates.

## How it works

- The app quietly reads `deen/version.json` on open and compares `versionCode`.
- If a newer version exists, it shows an Arabic update dialog. Nothing is
  downloaded or installed without the user's tap, and Android shows its own
  installer confirmation.
- The APK is published as Base64 text (`*.apk.b64`) because the available
  GitHub connector cannot upload binary files or release assets. The app
  decodes it and verifies the SHA-256 from `version.json` before installing.

## Publishing a new version

1. Build the APK with a higher `versionCode`, signed with the same keystore
   as V1/V3/V4 (otherwise Android refuses to install over the old app).
   Local source: `~/workspace/android_build/app_v4/`, build script
   `~/workspace/android_build/build_v4.sh` (adapt version/name per release).
2. `base64 -w 76 Debt_Dashboard_Vn.apk > deen/Debt_Dashboard_Vn.apk.b64`
3. Update `deen/version.json`: `versionCode`, `versionName`, `apkUrl`,
   `sha256` (of the decoded APK), and Arabic `notes`.
4. Push both files to `main`. Installed apps will offer the update on next open.
