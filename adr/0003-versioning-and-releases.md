# ADR 0003: Independent SemVer Versioning, UniFFI Provenance & GitHub Releases

- **Status**: Accepted
- **Date**: 2026-12-31

## Context

Folio Pulse spans three repositories (`folio-pulse-docs`, `folio-pulse`, and `folio-pulse-android`). Both `folio-pulse` (Linux Desktop + Rust core/UniFFI) and `folio-pulse-android` (Android companion APK) are approaching their first usable releases, with zero Google Play Store or cloud infrastructure by design.

We need a clear, low-friction versioning, binary provenance, and release distribution model that:
- Avoids unnecessary cross-repo releases when only one platform receives a UI or packaging fix.
- Guarantees LAN sync interoperability across independently released Desktop and Android versions.
- Keeps Android release APKs auditable, reproducible, and easy to update without Google Play Services.

## Decision

We adopt **independent Semantic Versioning per app repository**, coupled by protocol compatibility and automated GitHub Releases:

1. **Independent SemVer (`vX.Y.Z`) + Protocol Compatibility Contract**:
   - `folio-pulse` and `folio-pulse-android` version independently (`vX.Y.Z` Git tags).
   - Cross-device LAN sync compatibility is governed strictly by `protocol_version` in [`sync-protocol.md`](../sync-protocol.md) (`v1`), not by matching app version numbers.
   - Initial usable releases target **`v0.1.0`** at the end of Milestone 5; both apps graduate to **`v1.0.0`** once end-to-end home Wi-Fi sync (`#10`) is verified on real hardware.
2. **Deterministic Android `versionCode`**:
   - Compute `versionCode` deterministically from SemVer: `MAJOR * 10000 + MINOR * 100 + PATCH` (e.g., `0.1.0` → `100`, `1.0.0` → `10000`, `1.2.3` → `10203`), guaranteeing monotonic upgrades for sideloaded APKs without manual counter drift.
3. **UniFFI Binary Provenance**:
   - `folio-pulse-android/scripts/sync-uniffi-bindings.sh` records the exact source `folio-pulse` Git tag/SHA and SHA-256 digests of the synced `.so` libraries and `folio_pulse_uniffi.kt` in `app/src/main/jniLibs/UNIFFI_SOURCE.txt`, so every Android release is traceable to the exact Rust core commit embedded inside it.
4. **GitHub Releases Distribution (Zero Play Store / Zero Cloud)**:
   - **`folio-pulse` (Linux Desktop)**: Tag-triggered (`v*`) GitHub Release attaching `folio-pulse-vX.Y.Z-x86_64-linux.tar.gz` (plus optional `.rpm` / `.AppImage`) and `.sha256` checksums.
   - **`folio-pulse-android` (Android Companion)**: Tag-triggered (`v*`) GitHub Release attaching a signed release APK (`arm64-v8a` or universal) and `.sha256` checksum — compatible with **Obtainium** for automatic updates straight from GitHub Releases (with optional F-Droid/IzzyOnDroid publishing later).
   - **Signing Key Posture**: A single release keystore is generated locally, backed up offline in the owner's password manager, and **never** committed to Git (provided to release workflows exclusively via encrypted GitHub Actions Secrets, or signed locally).
5. **Lightweight GitHub Actions CI & Release Automation**:
   - **PR CI** runs core quality gates (`cargo test`, `cargo clippy -- -D warnings`, `cargo llvm-cov --fail-under-lines 85` in `folio-pulse`; `./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebug` in `folio-pulse-android`).
   - **Tag Release (`v*`)** builds artifacts, writes SHA-256 checksums, and publishes GitHub Releases with notes sourced from each repo's `CHANGELOG.md`.

## Consequences

### Positive
- **Independent velocity**: Platform-specific fixes ship immediately without forcing lockstep releases across repos.
- **Zero Play Store lock-in**: Obtainium-compatible signed GitHub Releases preserve the privacy-first, zero-Google-Play-Services posture.
- **Full traceability**: Every shipped Android APK maps unambiguously to an audited `folio-pulse` Rust commit and SHA-256 checksum.

### Trade-offs & Mitigations
- **Release keystore loss prevents in-place Android upgrades**: Mitigated by storing an offline backup of the release keystore and passwords outside GitHub before cutting `v0.1.0`.
- **Two repos can embed slightly different `folio-pulse-core` commits**: Mitigated by keeping SQLite migrations strictly additive and enforcing wire compatibility via `protocol_version` (ADR 0002).
