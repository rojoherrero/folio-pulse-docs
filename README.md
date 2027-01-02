# Folio Pulse — Project Documentation

Architecture, specifications, Architectural Decision Records (ADRs), and cross-repo roadmaps for the **Folio Pulse** ecosystem — a privacy-first, local-first, EUR-denominated investment portfolio tracker for European UCITS ETFs/ETCs and Bitcoin across **Linux Desktop** and **Android**, with **strictly LAN-only bidirectional sync**.

## Core Principles

1. **Privacy-First & Local-First**: Portfolio data lives strictly on your own devices in local SQLite databases. There is no cloud account, no backend server, no telemetry, and no third-party sync relay.
2. **Strictly LAN-Only Bidirectional Sync**: Desktop and Android sync directly peer-to-peer **only** when both devices are on the same local network (e.g. home Wi-Fi). Sync traffic is architecturally barred from ever crossing the public internet.
3. **Single Source of Truth in Rust**: Portfolio math (weighted-average cost basis, P&L, allocations, historical valuation), DCA calendars, CSV import/export, market-data adapters, SQLite persistence, and the LAN sync engine live in one shared Rust core (`folio-pulse-core`), embedded natively in Desktop (`egui`) and Android (Kotlin + Jetpack Compose via UniFFI).
4. **EUR-First**: All valuations, cost basis, cash flows, and charts are denominated in **EUR (€)**.
5. **Clean Modular Architecture**: Strict hexagonal boundaries (`domain` / `ports` / `infra` / `services` / `sync`) and SOLID design across every repository.

## Repository Topology

All repositories sit side by side under `folio-pulse-project/`:

| Repository | Role | Tech Stack |
|---|---|---|
| [`folio-pulse-docs`](.) | Project-wide architecture, sync protocol spec, mobile UX spec, ADRs, roadmap, cross-repo changelog | Markdown + Mermaid |
| `folio-pulse` | Cargo workspace: `folio-pulse-core` (shared core + sync), `folio-pulse-uniffi` (Android FFI bindings), `folio-pulse-desktop` (Linux desktop app) | Rust, `eframe`/`egui`, `rusqlite`, `rustls`, `uniffi` |
| `folio-pulse-android` | Native Android companion app (portfolio viewing + quick buy / 1-click DCA + LAN sync) | Kotlin, Jetpack Compose, Material 3, UniFFI (`.so`) |

## Documentation Map

- [System Architecture](architecture.md) — Multi-repo layout, Cargo workspace split, hexagonal boundaries, network separation, and UniFFI bridge.
- [LAN-Only Bidirectional Sync Protocol (v1)](sync-protocol.md) — Discovery (mDNS), QR pairing, mTLS 1.3 security, `LanGuard` enforcement, HLC + tombstone schema evolution, wire frames, conflict resolution, and opt-in API key transfer.
- [Android Companion App Spec](android-app.md) — Mobile UX scope (read + quick buy + 1-click DCA), screens, Android platform adapters, offline-friendly dependencies, and local Android emulator workflow.
- [Market Data REST APIs Guide](market-data-apis.md) — Evaluation of European UCITS ETF/ETC and Bitcoin REST APIs (Eulerpool, CoinGecko, OpenFIGI, Twelve Data, EODHD).
- **ADRs**:
  - [ADR 0001 — Shared Rust Core via UniFFI + Native Kotlin/Compose](adr/0001-shared-rust-core-uniffi.md)
  - [ADR 0002 — Strictly LAN-Only Bidirectional Sync (mDNS + QR + mTLS 1.3 + HLC)](adr/0002-lan-only-mtls-sync.md)
  - [ADR 0003 — Independent SemVer Versioning, UniFFI Provenance & GitHub Releases](adr/0003-versioning-and-releases.md)
- **Planning & History**:
  - [Cross-Repo Roadmap](roadmap.md)
  - [Cross-Repo Changelog](CHANGELOG.md)
