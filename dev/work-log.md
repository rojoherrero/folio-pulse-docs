# Folio Pulse Ecosystem — Project Work Log

High-level cross-repo milestone log. Detailed code-level logs live in each implementation repository's own `dev/work-log.md`.

## 2026-12-26 — Milestone 0: Multi-Platform & LAN-Only Sync Architecture (`folio-pulse-docs`)

### Summary
- Bootstrapped [`folio-pulse-docs`](../README.md) as the central documentation repository for the Folio Pulse ecosystem (`folio-pulse-docs`, `folio-pulse`, `folio-pulse-android`).
- Locked in core architectural decisions:
  - **3-repo topology**: `folio-pulse-docs`, `folio-pulse` (Cargo workspace: `folio-pulse-core`, `folio-pulse-uniffi`, `folio-pulse-desktop`), and `folio-pulse-android` (Kotlin + Jetpack Compose).
  - **Shared Rust core via UniFFI** ([ADR 0001](../docs/adr/0001-shared-rust-core-uniffi.md)) for zero drift in EUR math, DCA scheduling, SQLite storage, market providers, and sync logic.
  - **Strictly LAN-only bidirectional sync** ([ADR 0002](../docs/adr/0002-lan-only-mtls-sync.md) & [Sync Protocol v1](../docs/sync-protocol.md)): `LanGuard` enforcing RFC 1918/ULA/link-local IPs + Android `TRANSPORT_WIFI` guard, mDNS discovery (`_foliopulse._tcp.local.`), one-time QR pairing with pinned mTLS 1.3 Ed25519 certs, UUIDv7 + HLC + tombstone delta sync, price cache merging, and opt-in API key transfer during pairing.
  - **Android Companion MVP scope** ([Android App Spec](../docs/android-app.md)): Full portfolio visibility, live EUR price refresh when online, quick purchase entry, 1-click DCA logging, and automatic foreground LAN sync on home Wi-Fi.
- Published cross-repo phased roadmap (`dev/roadmap.md`) and cross-repo agent guidelines (`AGENTS.md`).

## 2026-12-26 — Milestone 1: Cargo Workspace & Shared Core Extraction (`folio-pulse`) + MIT License (`folio-pulse-docs`)

### Summary
- Added MIT `LICENSE` to `folio-pulse-docs`.
- Split `folio-pulse` into a Cargo workspace (`crates/folio-pulse-core` + `crates/folio-pulse-desktop`) with compiler-enforced isolation of `egui`/`eframe`/`rfd`/`dirs` out of the shared core, a shared `bootstrap.rs` SQLite service factory, and zero changes to the SQLite schema or `~/.local/share/folio-pulse/folio_pulse.db` path.
- Verified with `cargo test --workspace` (28 passing), `cargo clippy --workspace --all-targets -- -D warnings` (0 warnings), and `cargo build --workspace`.

## 2026-12-26 — Milestone 2: Sync-Ready SQLite Schema & LAN-Only mTLS 1.3 Sync Engine (`folio-pulse`)

### Summary
- Completed Milestone 2 inside `folio-pulse-core`: additive non-destructive SQLite sync schema + legacy backfill, `LanGuard` strict private-subnet enforcement, persistent Ed25519 self-signed X.509 device identity, TLS 1.3-only pinned mTLS transport (`rustls` + `ring`), ephemeral single-use QR pairing with opt-in API key transfer, deterministic HLC LWW + purchase-preserving asset resurrection merge engine, and chunked bidirectional delta sync with peer revocation.
- Established quality gates in `folio-pulse`: **45 tests passing**, **85.82% line coverage** (`cargo llvm-cov`), and **88.24% mutation score** (`cargo-mutants` configured in `.cargo/mutants.toml`, Rust equivalent of PITest).
