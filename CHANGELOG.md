# Folio Pulse Ecosystem — Changelog

High-level cross-repo milestone changelog. Detailed code-level release notes live in each implementation repository's root `CHANGELOG.md`.

## 2026-12-26 — Milestone 0: Multi-Platform & LAN-Only Sync Architecture (`folio-pulse-docs`)

### Summary
- Bootstrapped [`folio-pulse-docs`](README.md) as the central documentation repository for the Folio Pulse ecosystem (`folio-pulse-docs`, `folio-pulse`, `folio-pulse-android`).
- Locked in core architectural decisions:
  - **3-repo topology**: `folio-pulse-docs`, `folio-pulse` (Cargo workspace: `folio-pulse-core`, `folio-pulse-uniffi`, `folio-pulse-desktop`), and `folio-pulse-android` (Kotlin + Jetpack Compose).
  - **Shared Rust core via UniFFI** ([ADR 0001](adr/0001-shared-rust-core-uniffi.md)) for zero drift in EUR math, DCA scheduling, SQLite storage, market providers, and sync logic.
  - **Strictly LAN-only bidirectional sync** ([ADR 0002](adr/0002-lan-only-mtls-sync.md) & [Sync Protocol v1](sync-protocol.md)): `LanGuard` enforcing RFC 1918/ULA/link-local IPs + Android `TRANSPORT_WIFI` guard, mDNS discovery (`_foliopulse._tcp.local.`), one-time QR pairing with pinned mTLS 1.3 Ed25519 certs, UUIDv7 + HLC + tombstone delta sync, price cache merging, and opt-in API key transfer during pairing.
  - **Android Companion MVP scope** ([Android App Spec](android-app.md)): Full portfolio visibility, live EUR price refresh when online, quick purchase entry, 1-click DCA logging, and automatic foreground LAN sync on home Wi-Fi.
- Published cross-repo phased roadmap (`roadmap.md`) and cross-repo agent guidelines (`AGENTS.md`).

## 2026-12-26 — Milestone 1: Cargo Workspace & Shared Core Extraction (`folio-pulse`) + MIT License (`folio-pulse-docs`)

### Summary
- Added MIT `LICENSE` to `folio-pulse-docs`.
- Split `folio-pulse` into a Cargo workspace (`crates/folio-pulse-core` + `crates/folio-pulse-desktop`) with compiler-enforced isolation of `egui`/`eframe`/`rfd`/`dirs` out of the shared core, a shared `bootstrap.rs` SQLite service factory, and zero changes to the SQLite schema or `~/.local/share/folio-pulse/folio_pulse.db` path.
- Verified with `cargo test --workspace` (28 passing), `cargo clippy --workspace --all-targets -- -D warnings` (0 warnings), and `cargo build --workspace`.

## 2026-12-26 — Milestone 2: Sync-Ready SQLite Schema & LAN-Only mTLS 1.3 Sync Engine (`folio-pulse`)

### Summary
- Completed Milestone 2 inside `folio-pulse-core`: additive non-destructive SQLite sync schema + legacy backfill, `LanGuard` strict private-subnet enforcement, persistent Ed25519 self-signed X.509 device identity, TLS 1.3-only pinned mTLS transport (`rustls` + `ring`), ephemeral single-use QR pairing with opt-in API key transfer, deterministic HLC LWW + purchase-preserving asset resurrection merge engine, and chunked bidirectional delta sync with peer revocation.
- Established quality gates in `folio-pulse`: **45 tests passing**, **85.82% line coverage** (`cargo llvm-cov`), and **88.24% mutation score** (`cargo-mutants` configured in `.cargo/mutants.toml`, Rust equivalent of PITest).

## 2026-12-27 — Milestone 3: Desktop LAN Sync & QR Pairing UI (`folio-pulse`)

### Summary
- Completed Milestone 3 across `folio-pulse-desktop` (plus minimal core observer/runtime hooks in `folio-pulse-core`):
  - Added desktop-only `mdns-sd`, `qrcode`, and `if-addrs` dependencies (keeping `folio-pulse-core` strictly Android/UniFFI-clean).
  - Implemented `StrictLanOnly` Linux interface discovery (`/proc/net/route` + virtual bridge filtering), `_foliopulse._tcp.local.` mDNS advertising & browsing, background mTLS 1.3 LAN listener (`47832` with ephemeral fallback), and dedicated sync coordinator decoupled from the market-data worker.
  - Added top-bar **LAN Sync** status pill and **LAN Sync & Devices** modal (**Devices & Status** with enable toggle, interface/port settings, paired devices, mDNS online indicator, manual **Sync Now** / **IP…** override, two-step **Revoke**, collapsible **Revoked Devices** with **Forget**; **Pair Device** with explicit **Generate Pairing QR**, opt-in API-key checkbox, live 120s countdown, immediate disarm on close/tab switch, **Copy Pairing URI**, and **Connect to another Desktop** URI foldout).
  - Wired `SyncServerEvent` live SQLite dashboard reloads on incoming LAN sync without unexpected internet API calls.
- Verified with **52 tests passing**, **0 clippy warnings**, **85.87% core line coverage**, and max non-test file **327 LOC** (≤ 350 LOC).

## 2026-12-27 — Scope Refinement: Bitcoin-Only Support (`folio-pulse`, `folio-pulse-docs`)

### Summary
- Refined the Folio Pulse ecosystem scope to **Bitcoin (`BTC`) only** alongside European UCITS ETFs and ETCs across `folio-pulse`, `folio-pulse-docs`, and repository metadata.
- Removed altcoin support and CoinGecko multi-coin search while retaining **CoinGecko** (`bitcoin` → `EUR`) for live and historical `BTC/EUR` pricing.
- Preserved full backwards compatibility in SQLite storage and LAN sync protocol `v1` (without bumping `protocol_version`): existing schema columns (such as `coingecko_id`), opt-in CoinGecko API key transfer during QR pairing, and legacy `CRYPTO` rows continue to read cleanly.

## 2026-12-28 — Milestone 4: UniFFI Bridge, Android Cross-Compilation & Kotlin FFI Verification (`folio-pulse`)

### Summary
- Completed Milestone 4 in `folio-pulse` (issues `#2`, `#3`, `#4`):
  - Added `crates/folio-pulse-uniffi` exposing the coarse-grained `FolioPulseCore` facade (portfolio snapshots, quick purchase, 1-click DCA, market refresh, strict `LanPolicy::StrictLanOnly` LAN sync, `FfiSyncEventListener` callback interface) with separated Rust test suites.
  - Added reproducible Android cross-compilation and ELF verification pipeline (`scripts/build-android-uniffi.sh`, `scripts/verify-android-uniffi.sh`, `scripts/lib/android-toolchain.sh`) producing 16 KB-aligned `arm64-v8a` (`4.7M`) and `x86_64` (`5.2M`) `libfolio_pulse_uniffi.so` libraries (`DT_NEEDED=[libdl.so libm.so libc.so]`) and `148K` Kotlin bindings.
  - Verified end-to-end Rust-to-Kotlin FFI execution on the host JVM (`scripts/test-kotlin-uniffi.sh`, `scripts/lib/kotlin-toolchain.sh`, `tests/kotlin/FolioPulseCoreFfiTest.kt`, `examples/seed_ffi_fixture.rs`), auto-discovering SDKMAN `kotlinc 2.5.0` with `OpenJDK 25` and `JNA 5.18.1`, checking byte-for-byte bindings parity vs Android, and compiling with `-Werror`.
  - Caught and fixed a real UniFFI 0.33 Kotlin codegen collision (`FolioPulseError` `message` field → `detail` so generated `FolioPulseException` subclasses no longer collide with `kotlin.Throwable.message`).
- Verified quality gates: **68 Rust tests passing**, **4/4 JVM Kotlin FFI tests passing** (zero diff vs Android bindings), **0 clippy warnings**, **86.82%** `folio-pulse-core` line coverage, **91.93%** `folio-pulse-uniffi` line coverage, **94.87%** `folio-pulse-uniffi` mutation score (`37/39` viable killed), full-crate `folio-pulse-core` mutation sweep (`867` caught, `13` timeouts, `301` missed, `166` unviable), and max non-test file **327 LOC** (≤ 350 LOC).
