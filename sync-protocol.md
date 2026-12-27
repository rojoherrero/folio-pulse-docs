# LAN-Only Bidirectional Sync Protocol (`v1`)

## Design Goals & Non-Negotiables

1. **Zero Wide-Internet Exposure**: Sync traffic must **never** leave the local network. No cloud servers, no relay servers, no STUN/TURN, no external DNS queries, and no cellular sync.
2. **True Bidirectional Sync**: Both Linux Desktop and Android are equal peers that can push and pull deltas over a single authenticated LAN session.
3. **Strong Mutual Security on Untrusted Wi-Fi**: Even on a shared home/guest Wi-Fi router, no other device can inspect, spoof, or inject portfolio data. Every sync session uses **mTLS 1.3** with **pinned Ed25519 device certificates** established via a one-time **QR code pairing**.
4. **Deterministic, Loss-Free Convergence**: Concurrent buys on Desktop and Android never overwrite each other; concurrent edits converge deterministically without requiring perfectly synchronized system clocks.
5. **Non-Destructive SQLite Evolution**: Existing desktop databases (`~/.local/share/folio-pulse/folio_pulse.db`) migrate additively without losing any existing assets, transactions, DCA plans, or price history.

---

## 1. LAN-Only Enforcement (`LanGuard`)

Every sync listener and dialer in `folio-pulse-core` passes through `LanGuard` as a mandatory defense-in-depth gate:

### Allowed Peer IP Ranges
- **IPv4 RFC 1918 private networks**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- **IPv4 link-local**: `169.254.0.0/16`
- **IPv6 ULA**: `fc00::/7`
- **IPv6 link-local**: `fe80::/10`
- **Loopback (`127.0.0.1`, `::1`)**: Disallowed in production; permitted only under `#[cfg(test)]` for automated integration tests.

### Hard Rules
1. **No Hostname Resolution**: The sync dialer accepts `IpAddr` + `u16` only—never a domain string—making external DNS resolution impossible inside the sync subsystem.
2. **Pre-Handshake Server Drop**: When accepting a TCP connection, the listener inspects `peer_addr.ip()` via `LanGuard::verify_lan_ip()` and immediately drops any non-LAN peer before starting the TLS handshake.
3. **Android Transport Check**: Before starting mDNS discovery, pairing, or sync, `folio-pulse-android` checks `ConnectivityManager` and requires an active network with `NetworkCapabilities.TRANSPORT_WIFI`. Cellular (`TRANSPORT_CELLULAR`) is rejected at the OS layer before reaching Rust.
4. **Minimal mDNS Exposure**: mDNS TXT records advertise only protocol version, short opaque device ID prefix, and friendly device name—never balances, tickers, ISINs, or transaction counts.

---

## 2. Device Identity & Mutual TLS 1.3

On first initialization, `folio-pulse-core` generates a persistent device identity:
- `device_id`: Random UUIDv4 string (e.g., `550e8400-e29b-41d4-a716-446655440000`).
- **Ed25519 keypair** + self-signed X.509 certificate (`rcgen`) with:
  - Subject CN: `foliopulse:<device_id>`
  - Validity: 10 years (rotatable via re-pairing if needed)
  - Fingerprint: `cert_sha256 = hex(SHA-256(cert_der))`
- **Private key storage**:
  - Linux Desktop: stored in `~/.local/share/folio-pulse/sync_identity.key` with `0600` permissions (or SQLite with strict directory permissions).
  - Android: private key sealed via `AndroidKeyStore`.

### Certificate Verification (Zero WebPKI)
Both client and server configure `rustls` for **TLS 1.3 only** with custom certificate verifiers that trust **zero** system/public CAs:
- **Normal Sync Mode**: Both client and server accept only a peer whose DER certificate SHA-256 matches an active (`revoked = 0`) record in `sync_peers`. Any unknown LAN device fails the TLS handshake immediately.
- **Pairing Mode**: Enabled on Desktop only while the **Pair Mobile Device** modal is open (auto-expires after **120 seconds**). Android pins the Desktop certificate fingerprint scanned from the QR code (preventing Wi-Fi MITM), and Desktop authenticates Android using the ephemeral 256-bit `pairing_token` inside the TLS tunnel before pinning Android's presented client certificate.

---

## 3. Discovery (mDNS / DNS-SD) & QR Pairing

### mDNS Service Advertisement
- **Service type**: `_foliopulse._tcp.local.`
- **Port**: Ephemeral or user-configurable local TCP port (default preferred port `47832`, falling back to OS-assigned free port if busy).
- **TXT records**:
  - `v=1`
  - `id=<first 12 hex chars of device_id>`
  - `name=<URL-safe device name, max 32 chars>`
- **Manual Fallback**: If a home router isolates multicast/mDNS packets, Android allows entering Desktop's LAN IP + port directly (still gated by `LanGuard`).

### One-Time QR Pairing Flow

```mermaid
sequenceDiagram
    participant D as Linux Desktop (Pair Modal Open)
    participant A as Android App (Wi-Fi Only)

    Note over D: Generates ephemeral 256-bit pairing_token (120s TTL)<br/>Encodes QR: foliopulse://pair?v=1&fp=...&tok=...&ips=...&port=...
    A->>A: Scans QR (CameraX + offline ZXing)
    A->>A: LanGuard validates LAN IP(s) & Wi-Fi transport
    A->>D: TCP + mTLS 1.3 Handshake (pins Desktop fp from QR)
    A->>D: PairRequest { token, device_id, device_name, cert_sha256 }
    D->>D: Constant-time token verify + match TLS client cert SHA-256
    D->>D: Persist Android peer in sync_peers
    D->>A: PairResponse { device_id, device_name, opt_in_api_keys? }
    A->>A: Persist Desktop peer in sync_peers (+ optional API keys in KeyStore)
    Note over D,A: Pairing modal closes · Token destroyed · First full sync begins immediately
```

### QR Payload URI Format
```text
foliopulse://pair?v=1&id=<desktop_device_id>&fp=<desktop_cert_sha256_hex>&tok=<base64url_32bytes>&port=<u16>&ips=<lan_ip1,lan_ip2>&name=<urlencoded_name>
```
- `tok` is single-use and cleared from memory immediately on success, cancellation, or 120s timeout.
- **Opt-In API Key Sharing**: Desktop's Pair modal includes an **unchecked-by-default** checkbox: *"Also copy my Eulerpool / CoinGecko API keys to this device during pairing"*. Only if explicitly enabled does `PairResponse` include `optional_api_keys` inside the already-authenticated mTLS 1.3 tunnel. API keys are **never** included in routine delta sync frames.

---

## 4. Data Model & Non-Destructive SQLite Evolution

### Hybrid Logical Clock (HLC)
To establish deterministic causal ordering across devices without trusting wall-clock accuracy, every synced mutation stamps an **HLC** encoded as a fixed-width, lexicographically sortable ASCII string:

```text
<physical_ms: 13 digits>-<logical_counter: 4 hex digits>-<device_id_prefix: 8 hex chars>
Example: 1766770800123-0000-a1b2c3d4
```

- Lexicographical `TEXT` comparison in SQLite (`updated_hlc > ?`, `ORDER BY updated_hlc ASC`) equals the exact total order.
- On receiving a remote HLC, the local HLC advances via standard Kulkarni et al. HLC update rules (`max(local_physical, remote_physical, now_ms)`), rejecting extreme future clock drift (`> 5 minutes` skew triggers a user-visible warning).

### Additive SQLite Schema Migrations

All changes to `~/.local/share/folio-pulse/folio_pulse.db` are strictly additive (`ALTER TABLE ... ADD COLUMN` guarded by `PRAGMA table_info`, plus `CREATE TABLE IF NOT EXISTS`):

| Table | Added Columns / Changes | Sync Key | Deletion Strategy |
|---|---|---|---|
| `assets` | `updated_hlc TEXT`, `deleted_hlc TEXT`, `origin_device_id TEXT` | `id` (ISIN or crypto symbol) | Soft-delete tombstone (`deleted_hlc`) |
| `transactions` | `sync_id TEXT UNIQUE` (UUIDv7), `updated_hlc TEXT`, `deleted_hlc TEXT`, `origin_device_id TEXT` | `sync_id` (UUIDv7) | Soft-delete tombstone (`deleted_hlc`) |
| `dca_plans` | `updated_hlc TEXT`, `deleted_hlc TEXT`, `origin_device_id TEXT` | `asset_id` | Soft-delete tombstone (`deleted_hlc`) |
| `price_history` | *(none — uses existing `fetched_at`)* | `(asset_id, date)` | No tombstones; newest `fetched_at` wins |
| `quote_cache` | *(none — uses existing `fetched_at`)* | `asset_id` | No tombstones; newest `fetched_at` wins |
| `settings` | *(local only — NOT delta-synced)* | `key` | Local only |

#### New Sync Metadata Tables
```sql
CREATE TABLE IF NOT EXISTS sync_identity (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    device_id TEXT NOT NULL,
    device_name TEXT NOT NULL,
    cert_der BLOB NOT NULL,
    cert_sha256 TEXT NOT NULL,
    last_hlc TEXT NOT NULL DEFAULT ''
);

CREATE TABLE IF NOT EXISTS sync_peers (
    peer_device_id TEXT PRIMARY KEY,
    peer_name TEXT NOT NULL,
    cert_sha256 TEXT NOT NULL UNIQUE,
    paired_at TEXT NOT NULL,
    last_sync_at TEXT,
    last_pulled_hlc TEXT NOT NULL DEFAULT '',
    last_pushed_hlc TEXT NOT NULL DEFAULT '',
    last_known_ip TEXT,
    last_known_port INTEGER,
    revoked INTEGER NOT NULL DEFAULT 0
);
```

#### Migration Backfill for Existing Desktop Rows
On first upgrade of an existing desktop DB:
1. Initialize `sync_identity` with a fresh `device_id` and Ed25519 identity.
2. Backfill `sync_id` (fresh UUIDv7 per existing transaction), `updated_hlc` (monotonic HLC values), and `origin_device_id = local_device_id` on all existing rows in `assets`, `transactions`, and `dca_plans`.
3. Update repository read queries to filter `WHERE deleted_hlc IS NULL` so tombstoned records remain hidden in the UI while syncing deletions cleanly.

---

## 5. Wire Protocol & Bidirectional Delta Exchange

### Framing
Over the authenticated mTLS 1.3 TCP stream, messages use length-prefixed UTF-8 JSON frames:
```text
[ 4-byte big-endian u32 payload length (max 4 MiB) ][ UTF-8 JSON envelope ]
```

### Message Types
| Frame | Direction | Purpose |
|---|---|---|
| `Hello` | Initiator → Responder | `protocol_version: 1`, `device_id`, `device_name`, `known_remote_hlc` (initiator's `last_pulled_hlc` for responder), `local_max_hlc` |
| `HelloAck` | Responder → Initiator | `protocol_version: 1`, `device_id`, `device_name`, `known_remote_hlc` (responder's `last_pulled_hlc` for initiator), `local_max_hlc` |
| `DeltaBatch` | Either → Peer | `batch_seq`, `is_final`, `max_hlc_in_batch`, arrays of `assets`, `transactions`, `dca_plans`, `price_history`, `quote_cache` (chunked ≤ 200 records/frame) |
| `DeltaAck` | Receiver → Sender | `batch_seq`, `applied_hlc`, `counts` (`inserted`, `updated`, `tombstoned`, `ignored`) |
| `SyncComplete` | Both | Confirms bidirectional exchange finished cleanly |
| `Error` | Either | Structured code (`VersionMismatch`, `AuthFailed`, `InvalidPairingToken`, `ClockSkewTooLarge`, `StorageError`) |

### Session Execution (Symmetrical Two-Phase Push/Pull)
1. **Handshake**: Initiator (typically Android on home Wi-Fi) connects to Responder (Desktop) over mTLS 1.3 and exchanges `Hello` ↔ `HelloAck`.
2. **Phase A (Initiator → Responder)**: Initiator streams all local rows with `max(updated_hlc, deleted_hlc) > responder.known_remote_hlc` (plus quotes/history fetched since `last_sync_at`) in ordered `DeltaBatch` frames (`assets` before `transactions` and `dca_plans` to satisfy foreign keys). Responder applies each batch inside a single SQLite `BEGIN IMMEDIATE ... COMMIT` transaction and replies `DeltaAck`.
3. **Phase B (Responder → Initiator)**: Responder streams its deltas with `max(updated_hlc, deleted_hlc) > initiator.known_remote_hlc` in `DeltaBatch` frames. Initiator applies transactionally and replies `DeltaAck`.
4. **Commit Cursors**: Both peers advance `last_pulled_hlc`, `last_pushed_hlc`, and `last_sync_at` only after receiving `DeltaAck` for `is_final = true`. If Wi-Fi drops mid-sync, already-acknowledged batches are idempotently applied and the next sync resumes cleanly from the last committed HLC cursor.

---

## 6. Deterministic Conflict Resolution Matrix

| Entity | Scenario | Resolution Rule |
|---|---|---|
| **Transactions** | User logs a buy on Android AND another buy on Desktop while offline | **Zero conflict** — distinct UUIDv7 `sync_id`s; both transactions are preserved. |
| **Transactions** | Same `sync_id` edited on one peer and edited/deleted on another | **HLC LWW** — record with higher `effective_hlc = max(updated_hlc, deleted_hlc)` wins. |
| **Assets** | Same ISIN/symbol metadata updated on both peers | **HLC LWW** — higher `updated_hlc` wins. |
| **Assets vs. Transactions** | Desktop deletes an asset, while Android (offline) logged a new purchase for that asset with a newer HLC | **Purchase-Preserving Resurrection** — if an incoming live (`deleted_hlc IS NULL`) transaction references a locally tombstoned asset whose `deleted_hlc < tx.updated_hlc`, the asset is resurrected (`deleted_hlc = NULL`, `updated_hlc = tx.updated_hlc`) so no real purchase is silently lost. |
| **DCA Plans** | Plan updated or deleted on Desktop | **HLC LWW** — higher `effective_hlc` wins; if parent asset is tombstoned, DCA plan is ignored until/unless asset is resurrected. |
| **Price History & Quote Cache** | Both devices fetched prices while separated | **Freshest Timestamp Wins** — row with newer RFC3339 `fetched_at` wins; older cached prices never overwrite fresher ones. |
| **Settings / API Keys** | Changed locally on either device | **Not synced** in routine delta sync (API keys only transferred on opt-in QR pairing). |

---

## 7. Security Threat Model Summary

| Threat | Mitigation |
|---|---|
| Data leaking to cloud / WAN | Zero external sync codepaths; `LanGuard` blocks non-RFC1918/ULA/link-local IPs; Android enforces `TRANSPORT_WIFI`. |
| Passive eavesdropping on home Wi-Fi | TLS 1.3 encryption for all pairing and sync frames. |
| Active MITM during initial pairing | Desktop certificate SHA-256 fingerprint is embedded in the out-of-band QR code and pinned by Android before sending `PairRequest`. |
| Unauthorized device on same Wi-Fi attempting to sync | Mutual TLS 1.3 rejects any client certificate not already pinned in `sync_peers` (`revoked = 0`). |
| Stolen/lost Android phone | User clicks **Revoke Peer** on Desktop, setting `revoked = 1` in `sync_peers` so the phone can never sync again. |
| Replayed pairing QR screenshot | `pairing_token` is single-use, 256-bit random, and auto-expires after 120 seconds (or immediately when the Pair modal closes). |
