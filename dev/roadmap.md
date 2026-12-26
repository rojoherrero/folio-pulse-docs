# Folio Pulse — Cross-Repo Roadmap

High-level delivery plan across [`folio-pulse-docs`](../README.md), `folio-pulse`, and `folio-pulse-android`. Concrete, repo-specific coding checklists belong in each target repo's own `dev/` directory when that milestone begins.

---

## Milestone 0 — Architecture & Protocol Specification (`folio-pulse-docs`) — **Done**
- [x] Define 3-repo topology (`folio-pulse-docs`, `folio-pulse` workspace, `folio-pulse-android`).
- [x] Specify shared Rust core + UniFFI boundary (`docs/architecture.md`, ADR 0001).
- [x] Specify LAN-only bidirectional sync protocol v1 (`docs/sync-protocol.md`, ADR 0002).
- [x] Specify Android companion UX scope & privacy posture (`docs/android-app.md`).

## Milestone 1 — Cargo Workspace & Shared Core Extraction (`folio-pulse`) — **Done**
- [x] Convert `folio-pulse` into a Cargo workspace:
  - `crates/folio-pulse-core` (domain, ports, sqlite, market providers, portfolio service, `bootstrap.rs`)
  - `crates/folio-pulse-desktop` (eframe/egui UI, worker, native file dialogs)
- [x] Zero behavior regressions on Desktop (`cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo build --workspace`).
- [x] Keep existing `~/.local/share/folio-pulse/folio_pulse.db` path and UX unchanged.

## Milestone 2 — Sync-Ready SQLite Schema & Sync Engine (`folio-pulse-core`) — **Done**
- [x] Additive SQLite migration: `sync_id` (UUIDv7 on transactions), `updated_hlc`, `deleted_hlc` tombstones, `origin_device_id`, `sync_identity`, and `sync_peers`.
- [x] Backfill existing desktop DB rows non-destructively.
- [x] Implement core sync modules with separated test suites (85.8% core line coverage, 88.2% sync mutation score via `cargo-mutants`):
  - `LanGuard` (strict RFC 1918 / ULA / link-local enforcement, zero DNS)
  - Ed25519 device identity & pinned mTLS 1.3 transport (`rustls` + `ring`)
  - Hybrid Logical Clock (`hlc`) & deterministic merge engine (including purchase-preserving asset resurrection)
  - Ephemeral QR pairing token + opt-in API key transfer frame
  - Chunked bidirectional `DeltaBatch` / `DeltaAck` protocol

## Milestone 3 — Desktop LAN Sync & QR Pairing UI (`folio-pulse-desktop`)
- Add Desktop mDNS advertisement (`_foliopulse._tcp.local.` via `mdns-sd`) and background mTLS LAN listener.
- Add **Sync & Devices** modal / panel on Desktop:
  - **Pair Android Device** view rendering live QR code (120s TTL) + opt-in *"Include API keys during pairing"* checkbox.
  - Paired devices list with last-sync timestamp, manual **Sync Status**, and **Revoke Device** control.
- Live UI refresh when incoming LAN sync from Android adds new purchases or updates quotes.

## Milestone 4 — UniFFI Bridge & Android Cross-Compilation (`folio-pulse-uniffi`)
- Create `crates/folio-pulse-uniffi` with coarse-grained `FolioPulseCore` facade (Dashboard snapshot, Transactions, Quick Purchase, 1-click DCA log, Market Refresh, QR Pair, LAN Sync).
- Add reproducible `cargo-ndk` + `uniffi-bindgen` build script targeting `arm64-v8a` and `x86_64`.
- Verify end-to-end Rust-to-Kotlin FFI invocation in an Android instrumented/unit test.

## Milestone 5 — Android Companion App MVP (`folio-pulse-android`)
- Initialize native Kotlin + Jetpack Compose + Material 3 dark-theme Android project.
- Integrate `folio-pulse-uniffi` `.so` libraries and generated Kotlin bindings.
- Implement Android platform adapters:
  - `ConnectivityManager` (`TRANSPORT_WIFI` guard)
  - `NsdManager` + `MulticastLock` mDNS discovery
  - CameraX + offline ZXing QR scanner
  - `AndroidKeyStore`-backed secret storage
- Implement MVP screens:
  - **Dashboard** (KPIs, Due/Upcoming DCA 1-click log, Value vs. Cost Basis chart, Allocation donut, pull-to-refresh, Sync status pill)
  - **Holdings** (list + quick **`+ Buy`**)
  - **Transactions** (chronological ledger + **`+ Buy`** FAB)
  - **Quick Purchase Sheet** (existing assets, EUR amount or units, historical/live EUR price lookup)
  - **Sync & Settings** (QR pairing, manual LAN IP fallback, auto-sync on home Wi-Fi, Sync Now, API key status)
- End-to-end home Wi-Fi testing: pair Desktop ↔ Android, log buy offline on Android, reconnect to home Wi-Fi, verify bidirectional convergence on both devices.

## Future / Post-MVP Ideas
- Optional full management parity on Android (create/edit assets, configure DCA plans, edit/delete transactions).
- Multi-device mesh (e.g., Desktop + Laptop + Android phone + Tablet all syncing over home Wi-Fi).
- Automated encrypted local backup export/restore between devices.
