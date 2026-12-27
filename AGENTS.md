# `folio-pulse-docs` Agent Guidelines

This repository holds **cross-repo documentation** for the Folio Pulse ecosystem (`folio-pulse-docs`, `folio-pulse`, `folio-pulse-android`).

## Repository Boundaries

- **`folio-pulse-docs/`** (this repo — flat documentation root + `adr/`):
  - Root Markdown files — Durable system architecture (`architecture.md`), protocol specifications (`sync-protocol.md`), mobile UX specs (`android-app.md`), market data API reference (`market-data-apis.md`), cross-repo roadmap (`roadmap.md`), and high-level milestone log (`work-log.md`).
  - `adr/` — Numbered Architectural Decision Records.
- **`folio-pulse/`**:
  - Rust workspace (`folio-pulse-core`, `folio-pulse-uniffi`, `folio-pulse-desktop`).
  - Active repo-specific implementation plans belong in gitignored `folio-pulse/plan/`; completed work is logged in `folio-pulse/CHANGELOG.md`.
- **`folio-pulse-android/`**:
  - Native Android Kotlin + Jetpack Compose app.
  - Active repo-specific implementation plans belong in gitignored `folio-pulse-android/plan/`; completed work is logged in `folio-pulse-android/CHANGELOG.md`.

## Non-Negotiable Architecture Invariants

1. **Sync Never Touches the Internet**:
   - The sync subsystem must never connect to external domains, public IPs, cloud relays, STUN/TURN servers, or third-party push/sync services.
   - All sync listeners and dialers must pass through a strict `LanGuard` enforcing private LAN subnets (RFC 1918 IPv4, IPv6 ULA/link-local) and, on Android, Wi-Fi-only transport (`TRANSPORT_WIFI`).
2. **Market Data vs. Sync Isolation**:
   - Market price APIs (Eulerpool, CoinGecko, OpenFIGI) are allowed over the internet on both Desktop and Android, but live in an isolated adapter layer that never transmits portfolio holdings, transactions, DCA plans, or peer identities.
3. **No Personal Data or Secrets in Docs or Git**:
   - Never commit real API keys, personal ISINs, personal balances, device private keys, LAN IP addresses of personal networks, or pairing secrets in documentation, examples, or tests. Use synthetic examples only (e.g., `IE00B4L5Y983` / `BTC` / `192.0.2.10` or `192.168.1.42`).
4. **Protocol & Schema Backwards Compatibility**:
   - All SQLite schema additions in `folio-pulse-core` must be non-destructive and additive so existing desktop databases upgrade cleanly without data loss.
   - Any breaking change to the LAN sync wire protocol must bump `protocol_version` and update `sync-protocol.md` + a new ADR in `adr/` first.
5. **SOLID & Single Responsibility**:
   - Keep specs, ADRs, and code modules focused on a single cohesive responsibility. Keep non-test source files compact (≤ 350 LOC target in Rust; cohesive single-responsibility screens/ViewModels in Kotlin).
