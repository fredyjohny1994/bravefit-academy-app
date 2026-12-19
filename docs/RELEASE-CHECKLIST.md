# Release checklist

- Recover the latest complete Android source and identify its version and signing certificate.
- Preserve the original archive in the existing private backup location.
- Audit source, history, assets and dependencies for secrets, personal data and redistribution rights.
- Publish only reviewed client source; keep backend credentials and signing material outside Git.
- Verify clean build using the actual project Gradle wrapper and supported JDK/SDK.
- Run lint, unit tests, dependency and secret scanning; test on a physical device.
- Verify authentication, membership authorization, payment and live class flows with test accounts.
- Produce signed APK/AAB using protected signing credentials; verify certificate and checksums.
- Publish versioned release only after acceptance; retain previous release and rollback instructions.
- Validate OTA metadata, HTTPS download, signature and upgrade compatibility before enabling updates.

Current status: source recovery pending; no build or release has been verified from this repository.
