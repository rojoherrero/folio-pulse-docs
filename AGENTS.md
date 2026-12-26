# `folio-pulse-docs` Agent Guidelines

This repository holds **cross-repo documentation** for the Folio Pulse ecosystem (`folio-pulse-docs`, `folio-pulse`, `folio-pulse-android`).

## Repository Boundaries

- **`folio-pulse-docs/`** (this repo):
  - `docs/` — Durable system architecture, protocol specifications, mobile UX specs, and ADRs (`docs/adr/`).
  - `dev/` — Cross-cutting working documents: overall multi-repo roadmap (`dev/roadmap.md`), high-level architecture proposals, cross-repo reviews, and high-level milestone log (`dev/work-log.md`).
- **`folio-pulse/`**:
  - Rust workspace (`folio-pulse-core`, `folio-pulse-uniffi`, `folio-pulse-desktop`).
  - Concrete Rust/desktop implementation plans belong in `folio-pulse/dev/` (never here).
- **`folio-pulse-android/`**:
  - Native Android Kotlin + Jetpack Compose app.
  - Concrete Android implementation plans belong in `folio-pulse-android/dev/` (never here).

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
   - Any breaking change to the LAN sync wire protocol must bump `protocol_version` and update `docs/sync-protocol.md` + a new ADR first.
5. **SOLID & Single Responsibility**:
   - Keep specs, ADRs, and code modules focused on a single cohesive responsibility. Keep non-test source files compact (≤ 350 LOC target in Rust; cohesive single-responsibility screens/ViewModels in Kotlin).
