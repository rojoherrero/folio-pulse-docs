# ADR 0001: Shared Rust Core via UniFFI + Native Kotlin/Compose Android UI

- **Status**: Accepted
- **Date**: 2026-12-26

## Context

Folio Pulse started as a pure-Rust Linux desktop application (`eframe`/`egui` + bundled `rusqlite` + `ureq`/`rustls`). We are expanding Folio Pulse to include an Android companion app with local SQLite storage, live market-price refreshes, quick purchase / 1-click DCA logging, and LAN-only bidirectional sync.

We evaluated four options for Android architecture:
1. **Native Kotlin + Jetpack Compose UI backed by a shared Rust core via UniFFI** (Cargo workspace inside `folio-pulse` + separate `folio-pulse-android` repo).
2. **Pure Kotlin + Jetpack Compose** (re-implementing domain math, DCA calendar, market providers, SQLite schema, and LAN sync in Kotlin).
3. **Flutter UI + Rust bridge**.
4. **Cross-platform Rust UI** (`egui` / Tauri Mobile on Android).

## Decision

We adopt **Option 1**: convert `folio-pulse` into a Cargo workspace (`folio-pulse-core`, `folio-pulse-uniffi`, `folio-pulse-desktop`) and build `folio-pulse-android` in **native Kotlin + Jetpack Compose** calling `folio-pulse-core` through **UniFFI**.

## Consequences

### Positive
- **Zero business-logic or sync-protocol drift**: Weighted-average cost basis, P&L, European holiday DCA rolling, market provider parsing, SQLite migrations, `LanGuard`, mTLS 1.3, and HLC merge logic exist in **one** Rust codebase and are tested once.
- **Native mobile UX & OS integration**: Jetpack Compose delivers responsive Android ergonomics, Material 3 dark theme, clean CameraX QR scanning, `NsdManager` mDNS discovery, `ConnectivityManager` Wi-Fi guards, and `AndroidKeyStore`.
- **Clean cross-compilation**: Current dependencies (`rusqlite` bundled, `ureq` + `rustls`, `chrono`, `serde`, `tokio`) are pure Rust or bundled C with strong `cargo-ndk` support on `arm64-v8a` and `x86_64`.

### Trade-offs & Mitigations
- **FFI boundary maintenance**: Requires maintaining a coarse-grained UniFFI facade (`folio-pulse-uniffi`) and a reproducible `cargo-ndk` + `uniffi-bindgen` build script. We mitigate churn by exposing coarse view-model and command APIs rather than mirroring internal repository traits across FFI.
- **Build toolchain**: Android contributors need Rust Android targets + Android NDK + `cargo-ndk`. We will document exact pinned versions and provide a single script in `folio-pulse` to generate `.so` artifacts and Kotlin bindings.
