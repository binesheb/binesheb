# BNSH android update framework
Version 1.0 | SES-010 | 2026-12-28
Baseline: 18ee69ae1868edcb89590af248ccaaba3bf5a7b1
Parent: [BNSH-SES-001](./BNSH-SES-001.md), [AGENTS](./AGENTS.md), [Roadmap](./ROADMAP-FRAMEWORK.md), [Issue/PR](./ISSUE-PR-FRAMEWORK.md).
Canonical guidance only; local approved exceptions and platform protections apply. Adoption requires separate approval.

## Foundation
Independently distributed Android apps should begin at v0.0.1 with minimal installable APK and in-app updater where feasible. Store-distributed apps use approved store update mechanisms. Use stable package ID and protected signing key; monotonic versionCode and semantic versionName. GitHub commits alone are not installable releases.
## Secure update flow
Fetch approved GitHub release metadata over HTTPS; select compatible stable artifact by package, ABI and OS; compare versionCode; display version, notes, size and consent. Download to app-private temporary storage with progress, cancellation, retry and bounded size. Verify SHA-256 against authenticated metadata and APK signing identity against trusted signer (support authorized key rotation); validate package and version before handing to OS installer. Never bypass Android install permissions or user consent. No embedded private GitHub tokens; private distribution needs authorized backend or scoped access. Reject tampered, incompatible, stale or unintended downgrade artifacts. Preserve installed app/data on failure; clean temporary files.
## Verification
Test fresh install, update from prior signed version, data preservation, no update, interrupted download, hash/signature mismatch, wrong package, insufficient space, offline, permission denial, cancellation and OS compatibility. Record device/OS and actual results. Release only verified signed APKs with immutable metadata; distinguish build from device test. Rollback via compatible forward release where downgrade restricted.
## Record template
Package; versionName/code; release SHA; artifact/hash/signer; channel; compatibility; test matrix; limitations; recovery. No updater code or release workflow changes authorized here.
