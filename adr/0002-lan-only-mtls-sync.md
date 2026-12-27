# ADR 0002: Strictly LAN-Only Bidirectional Sync (mDNS + QR + mTLS 1.3 + HLC)

- **Status**: Accepted
- **Date**: 2026-12-26

## Context

The user requires bidirectional sync between Linux Desktop and Android **strictly on the local network (home Wi-Fi)** — portfolio data must **never** traverse the public internet, cloud relays, or third-party servers. At the same time, both Desktop and Android remain allowed to fetch public market prices (Eulerpool, CoinGecko, OpenFIGI) when online.

## Decision

We design a peer-to-peer LAN sync protocol (`v1`) inside `folio-pulse-core` with four pillars:
1. **Strict `LanGuard` + Wi-Fi Enforcement**: Sync sockets reject any non-private IP (enforcing RFC 1918 / IPv4 link-local / IPv6 ULA & link-local), accept `IpAddr` only (no DNS lookups), and on Android require `NetworkCapabilities.TRANSPORT_WIFI`.
2. **Automatic Discovery + One-Time QR Pairing**: Peers advertise `_foliopulse._tcp.local.` over mDNS (`mdns-sd` on Linux, `NsdManager` on Android) with manual LAN IP fallback. Initial trust is established via a one-time QR code carrying Desktop's certificate SHA-256 fingerprint and an ephemeral 120s 256-bit pairing token.
3. **Mutual TLS 1.3 (`rustls`) with Pinned Ed25519 Certificates**: Both sides pin peer certificates directly (zero WebPKI/CA trust). Because `rustls` is already in our Rust stack, both Desktop and Android run the identical TLS transport inside `folio-pulse-core`.
4. **UUIDv7 + HLC + Tombstone Delta Sync**: Transactions receive a globally unique `sync_id` (UUIDv7) via an additive SQLite migration; assets, transactions, and DCA plans carry sortable HLC timestamps and soft-delete tombstones; price caches merge by newest `fetched_at`. API keys are never auto-synced and can only be copied via an explicit opt-in toggle during the encrypted QR pairing handshake.

## Consequences

### Positive
- **Hard privacy guarantee**: Even a configuration mistake cannot route sync packets to a public IP or external server.
- **Zero-conflict concurrent buys**: Logging purchases on Android while away from home and on Desktop at home merges cleanly via UUIDv7 IDs.
- **No external infrastructure**: Zero hosting cost, zero accounts, zero uptime dependencies.

### Trade-offs & Mitigations
- **Requires both apps online on the same Wi-Fi to sync**: Accepted by design; Android clearly displays pending local changes and auto-syncs opportunistically whenever the app opens on home Wi-Fi with Desktop running.
- **Router AP isolation / mDNS blocking**: Mitigated by providing a manual LAN IP + port entry fallback (still protected by `LanGuard` and pinned mTLS 1.3).
- **Clock skew**: Mitigated by HLC logical counters and a drift sanity guard.
