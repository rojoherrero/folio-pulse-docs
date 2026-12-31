# Folio Pulse — Cross-Repo Roadmap

> **Live Roadmap & Execution Board:** Upcoming milestones, sub-issues, and post-MVP ideas are tracked in the **[Folio Pulse GitHub Project](https://github.com/users/rojoherrero/projects/5)**, backed by centralized issues in [`rojoherrero/folio-pulse-docs`](https://github.com/rojoherrero/folio-pulse-docs/issues) (tagged by **Target Repo**). Cross-repo PRs close tickets via `Closes rojoherrero/folio-pulse-docs#<N>`.

High-level delivery history and active milestone index across [`folio-pulse-docs`](README.md), `folio-pulse`, and `folio-pulse-android`. Detailed release history lives in [`CHANGELOG.md`](CHANGELOG.md); active repo-specific coding checklists live in each target repo's gitignored `plan/` directory while that milestone is in progress.

---

## Active & Upcoming Milestones (Tracked in GitHub Project)

| Phase | Epic | Target Repo | Sub-issues |
|---|---|---|---|
| **Milestone 5** | [Android Companion App MVP (`folio-pulse-android`)](https://github.com/rojoherrero/folio-pulse-docs/issues/5) | `folio-pulse-android` / Multi-Repo | [`#6`](https://github.com/rojoherrero/folio-pulse-docs/issues/6) · [`#7`](https://github.com/rojoherrero/folio-pulse-docs/issues/7) · [`#8`](https://github.com/rojoherrero/folio-pulse-docs/issues/8) · [`#9`](https://github.com/rojoherrero/folio-pulse-docs/issues/9) · [`#10`](https://github.com/rojoherrero/folio-pulse-docs/issues/10) · [`#17`](https://github.com/rojoherrero/folio-pulse-docs/issues/17) |
| **Icebox** | Post-MVP Ideas (Android full parity, multi-device mesh, encrypted local backups) | Multi-Repo | [`#11`](https://github.com/rojoherrero/folio-pulse-docs/issues/11) · [`#12`](https://github.com/rojoherrero/folio-pulse-docs/issues/12) · [`#13`](https://github.com/rojoherrero/folio-pulse-docs/issues/13) |

---

## Completed Milestones (Archive)

### Milestone 0 — Architecture & Protocol Specification (`folio-pulse-docs`) — **Done**
- [x] Define 3-repo topology (`folio-pulse-docs`, `folio-pulse` workspace, `folio-pulse-android`).
- [x] Specify shared Rust core + UniFFI boundary (`architecture.md`, ADR 0001).
- [x] Specify LAN-only bidirectional sync protocol v1 (`sync-protocol.md`, ADR 0002).
- [x] Specify Android companion UX scope & privacy posture (`android-app.md`).

### Milestone 1 — Cargo Workspace & Shared Core Extraction (`folio-pulse`) — **Done**
- [x] Convert `folio-pulse` into a Cargo workspace:
  - `crates/folio-pulse-core` (domain, ports, sqlite, market providers, portfolio service, `bootstrap.rs`)
  - `crates/folio-pulse-desktop` (eframe/egui UI, worker, native file dialogs)
- [x] Zero behavior regressions on Desktop (`cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo build --workspace`).
- [x] Keep existing `~/.local/share/folio-pulse/folio_pulse.db` path and UX unchanged.

### Milestone 2 — Sync-Ready SQLite Schema & Sync Engine (`folio-pulse-core`) — **Done**
- [x] Additive SQLite migration: `sync_id` (UUIDv7 on transactions), `updated_hlc`, `deleted_hlc` tombstones, `origin_device_id`, `sync_identity`, and `sync_peers`.
- [x] Backfill existing desktop DB rows non-destructively.
- [x] Implement core sync modules with separated test suites (85.8% core line coverage, 88.2% sync mutation score via `cargo-mutants`):
  - `LanGuard` (strict RFC 1918 / ULA / link-local enforcement, zero DNS)
  - Ed25519 device identity & pinned mTLS 1.3 transport (`rustls` + `ring`)
  - Hybrid Logical Clock (`hlc`) & deterministic merge engine (including purchase-preserving asset resurrection)
  - Ephemeral QR pairing token + opt-in API key transfer frame
  - Chunked bidirectional `DeltaBatch` / `DeltaAck` protocol

### Milestone 3 — Desktop LAN Sync & QR Pairing UI (`folio-pulse-desktop`) — **Done**
- [x] Add Desktop mDNS advertisement & browsing (`_foliopulse._tcp.local.` via `mdns-sd`) and background mTLS LAN listener with Linux multi-NIC `StrictLanOnly` interface detection (`if-addrs` + `/proc/net/route`).
- [x] Add **LAN Sync & Devices** modal on Desktop (top-bar status pill):
  - **Pair Device** tab with explicit **Generate Pairing QR** (120s TTL, crisp `qrcode` texture), opt-in *"Include API keys during pairing"* checkbox, **Copy Pairing URI**, and **Connect to another Desktop (Paste URI)** foldout.
  - **Devices & Status** tab with Enable/Disable toggle, editable device name, interface/port selector, paired devices list with mDNS online status, manual **Sync Now** (+ **IP…** override), two-step **Revoke**, and collapsible **Revoked Devices** with **Forget**.
- [x] Live SQLite UI refresh via `SyncServerEvent` observer when incoming LAN sync adds new purchases or updates quotes.

### Milestone 4 — UniFFI Bridge & Android Cross-Compilation (`folio-pulse-uniffi`) — **Done**
- [x] Create `crates/folio-pulse-uniffi` crate and coarse-grained `FolioPulseCore` facade (`#2`, hard-enforcing `LanPolicy::StrictLanOnly` in production).
- [x] Add reproducible `cargo-ndk` + workspace `uniffi-bindgen` Android build and ELF/16 KB verifier pipeline producing `arm64-v8a` & `x86_64` `.so` libraries and Kotlin bindings (`#3`).
- [x] Verify end-to-end Rust-to-Kotlin FFI invocation on JVM (`OpenJDK 25`, `Kotlin 2.5.0`, `JNA 5.18.1`, zero-diff parity vs Android bindings, `-Werror` clean, 4/4 tests passing), fix `FolioPulseError` `message` → `detail` Kotlin collision, and pass all workspace quality gates (`#4`).
