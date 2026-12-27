# System Architecture

## Overview

Folio Pulse is evolving from a single-crate Linux desktop app into a **multi-platform, local-first portfolio ecosystem** spanning:

1. **Linux Desktop (`folio-pulse-desktop`)** — Full portfolio management, analytics, DCA schedule configuration, CSV import/export, and LAN sync host/peer.
2. **Android Companion (`folio-pulse-android`)** — Native Kotlin + Jetpack Compose mobile app for viewing portfolio performance, logging new purchases, 1-click DCA logging, live price refresh, and LAN sync peer.
3. **Shared Rust Core (`folio-pulse-core` + `folio-pulse-uniffi`)** — One authoritative implementation of domain math, SQLite storage, market data adapters, and the strictly LAN-only bidirectional sync engine.

```mermaid
flowchart TB
    subgraph Workspace["folio-pulse (Cargo Workspace)"]
        Core["folio-pulse-core\ndomain · ports · sqlite · providers · services · sync"]
        UniFFI["folio-pulse-uniffi\nUniFFI FFI facade + Kotlin bindings"]
        Desktop["folio-pulse-desktop\neframe / egui UI + desktop mDNS + QR display"]
        Desktop --> Core
        UniFFI --> Core
    end

    subgraph AndroidRepo["folio-pulse-android (Kotlin / Compose)"]
        ComposeUI["Jetpack Compose UI\nDashboard · Holdings · Quick Buy · Sync"]
        PlatformAdapters["Android Platform Adapters\nNsdManager · WifiGuard · CameraX/ZXing · KeyStore"]
        ComposeUI --> PlatformAdapters
        ComposeUI --> UniFFI
    end

    Desktop <== "mTLS 1.3 over Home Wi-Fi LAN ONLY\n(no WAN / no cloud / no relay)" ==> AndroidRepo
```

---

## Cargo Workspace Decomposition (`folio-pulse`)

To support both Desktop and Android without duplicating business logic or drifting SQLite schemas, `folio-pulse` transitions from a single crate into a Cargo workspace:

```text
folio-pulse/
├── Cargo.toml                         # Workspace manifest
├── crates/
│   ├── folio-pulse-core/              # Pure Rust library (zero GUI / zero Android / zero xdg-portal)
│   │   └── src/
│   │       ├── domain/                # Asset, Transaction, Portfolio math, DCA, CSV import/export
│   │       ├── ports/                 # Repository, MarketData, SyncTransport, Clock, PeerStore traits
│   │       ├── infra/
│   │       │   ├── sqlite/            # Bundled SQLite repos + additive sync metadata migrations
│   │       │   └── providers/         # Eulerpool, CoinGecko, OpenFIGI (ureq + rustls)
│   │       ├── sync/                  # Strictly LAN-only sync engine
│   │       │   ├── lan_guard.rs       # Private subnet / non-WAN IP enforcement
│   │       │   ├── identity.rs        # Ed25519 device identity & self-signed cert generation
│   │       │   ├── hlc.rs             # Hybrid Logical Clock & UUIDv7 IDs
│   │       │   ├── protocol.rs        # Wire frames (Hello, Pair, Delta, Ack)
│   │       │   ├── merge.rs           # Deterministic LWW + tombstone + price-cache merge
│   │       │   ├── transport.rs       # mTLS 1.3 TCP server/client (rustls + tokio)
│   │       │   └── pairing.rs         # Ephemeral QR payload + pairing handshake
│   │       └── services/              # PortfolioService, SyncService
│   ├── folio-pulse-uniffi/            # Thin FFI facade exposing coarse-grained UniFFI APIs
│   │   └── src/
│   │       ├── lib.rs                 # UniFFI scaffolding & AppCore handle
│   │       ├── dto.rs                 # Flat FFI-friendly records/enums
│   │       └── sync_ffi.rs            # Pairing, LAN sync server/client hooks, status callbacks
│   └── folio-pulse-desktop/           # Linux desktop binary (eframe / egui)
│       └── src/
│           ├── main.rs
│           ├── worker.rs              # Background command/event worker + egui repaint wakeups
│           ├── discovery.rs           # Desktop mDNS advertisement & browsing (mdns-sd)
│           └── ui/                    # Existing egui views/components + Pair/Sync modal
├── CHANGELOG.md
└── plan/                              # Gitignored active implementation plans
```

### Dependency Inversion & Platform Boundaries

- **`folio-pulse-core` has zero UI or OS-portal dependencies**: `eframe`, `egui`, `egui_plot`, `egui_extras`, and `rfd` live exclusively in `folio-pulse-desktop`.
- **Both platforms share the exact same sync engine**: mTLS 1.3 certificate pinning, `LanGuard` IP checks, wire framing, HLC generation, SQLite delta extraction, and conflict resolution run inside `folio-pulse-core` on both Linux and Android.
- **Thin platform adapters handle OS-specific capabilities**:
  - **mDNS discovery**: `mdns-sd` crate on Linux Desktop; Android `NsdManager` (+ `WifiManager.MulticastLock` while scanning) on Android.
  - **QR code**: Rendered in `egui` (e.g., `qrcode` crate → texture) on Desktop; scanned via CameraX + offline ZXing decoder on Android.
  - **Secret storage**: Local SQLite / file permissions (`0600`) on Linux Desktop; Android `AndroidKeyStore`-encrypted storage on Android for device private keys and optional API keys.
  - **Network guard**: Rust `LanGuard` on both platforms, reinforced on Android by `ConnectivityManager` verifying `NetworkCapabilities.TRANSPORT_WIFI` before starting any sync session.

---

## Network Separation Model

Folio Pulse maintains a **hard architectural wall** between optional market-data queries and strictly local portfolio sync:

```mermaid
flowchart LR
    subgraph Device["Desktop or Android Device"]
        PortfolioDB[("Local SQLite DB\nHoldings · Transactions · DCA")]
        MarketAdapter["Market Data Adapters\n(Eulerpool · CoinGecko · OpenFIGI)"]
        SyncEngine["LAN Sync Engine\n(mTLS 1.3 + LanGuard)"]
    end

    Internet(("Public Internet\nMarket Price APIs Only"))
    HomeLAN(("Home Wi-Fi LAN\nRFC 1918 / ULA / Link-Local"))

    MarketAdapter -- "Public ticker / ISIN / Bitcoin (`bitcoin`) only\n(NO holdings, NO quantities, NO user data)" --> Internet
    PortfolioDB <--> SyncEngine
    SyncEngine <-- "Encrypted mTLS 1.3\nBlocked on WAN / Cellular" --> HomeLAN
```

| Path | Allowed Destinations | Data Transmitted | Blocked By |
|---|---|---|---|
| **Market Data** | Eulerpool, CoinGecko, OpenFIGI HTTPS APIs | Public ISINs, tickers, `bitcoin`, date ranges, API key header | Never sends quantities, transactions, EUR invested, DCA plans, or peer IDs |
| **Portfolio Sync** | Paired peer on same private LAN subnet (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`, `fe80::/10`) | Encrypted portfolio deltas, tombstones, price cache, opt-in pairing API keys | `LanGuard` (rejects public IPs & DNS lookups), Android `TRANSPORT_WIFI` check, mTLS 1.3 pinned peer cert verification |

---

## UniFFI Integration Strategy

Rather than exposing fine-grained repository methods across FFI (which causes chatty JNI crossings and leaks internal invariants), `folio-pulse-uniffi` exposes a **coarse-grained, stateless/handle-based application facade** (`FolioPulseCore`):

- **Initialization**: `FolioPulseCore::open(db_path, key_storage_dir)` opens SQLite, runs additive migrations, and initializes device identity.
- **Query APIs** (returning pre-computed view models ready for Compose):
  - `get_dashboard_snapshot(timeframe, allocation_mode)` → KPIs, holdings rows, performance curve points, buy markers, allocation slices, due/upcoming DCA items.
  - `list_transactions(asset_id_filter)` → Ordered ledger entries.
  - `get_sync_status()` → Local device info, paired peers, last sync timestamps.
- **Mutation APIs** (mobile quick-action scope):
  - `record_purchase(input)` → Validates, inserts transaction with UUIDv7 + HLC, updates local cache.
  - `log_dca_occurrence(asset_id, effective_date, amount_eur)` → Fetches historical EUR price if needed, records buy.
  - `refresh_market_data(force)` → Refreshes live prices & history via shared HTTP providers.
- **LAN Sync APIs**:
  - `pair_with_qr_payload(qr_uri, local_device_name)` → Enforces `LanGuard`, runs mTLS pairing handshake, stores peer & optional API keys.
  - `sync_with_peer(peer_id, lan_host, port)` → Runs bidirectional delta exchange over mTLS 1.3 and returns a structured `SyncReport` (pushed count, pulled count, updated quotes, conflicts resolved).
  - `start_lan_listener(bind_lan_ip)` / `stop_lan_listener()` → Optional listener when Android is foregrounded on home Wi-Fi so Desktop can also initiate sync.

### Cross-Compilation Pipeline (Android)

- `cargo-ndk` builds `libfolio_pulse_uniffi.so` for `arm64-v8a` (primary) and `x86_64` (Android emulator).
- `uniffi-bindgen` generates Kotlin bindings (`folio_pulse_uniffi.kt`) checked into or copied into `folio-pulse-android` via a reproducible build script.
- Bundled `rusqlite` and `rustls` avoid external OpenSSL or system SQLite C-library headaches on Android.
