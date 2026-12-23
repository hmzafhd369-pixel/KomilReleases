# KOMIL update channel

This repository is the public metadata and artifact channel for KOMIL Android releases. It does not contain application source code.

## Manifest contract

`stable/manifest.json` is a schema template, not a valid published release. The app must reject it while `versionCode` is zero, required URLs or hashes are missing, or the detached signature is absent or invalid.

A production manifest must identify:
- Package name `com.komil.assistant`.
- Monotonically increasing `versionCode` and human-readable `versionName`.
- Minimum supported base version.
- Full APK URL, SHA-256, and byte size as a recovery path.
- Optional delta URL, exact base `versionCode`, SHA-256, and byte size.
- A cryptographic signature over the canonical manifest payload.

## Client verification requirements

1. Fetch the manifest over HTTPS.
2. Verify its signature using the public verification key embedded in the app.
3. Reject wrong package names, downgrade versions, missing fields, invalid hashes, and unsupported base versions.
4. Download in resumable chunks and verify the downloaded artifact SHA-256.
5. Apply a delta only with a matching base APK and a vetted patch format. Verify the resulting APK's package identity, version, and signing certificate.
6. If delta is unavailable or fails validation, offer the full APK fallback.
7. Hand the verified APK to Android's package installer. The user must approve installation where Android requires it.
8. Preserve app data; never clear application storage as part of an update.

## Release signing

Use one stable Android release signing key for every production APK. Keep the private key and passwords in protected CI secrets or offline secure storage. Never commit them here or to the source repository. Do not publish debug-signed APKs as production updates.

## Current status

This repository is initialized with a manifest template and policy documentation. No production APK, signing key, signed manifest, or working delta patch is published yet.
