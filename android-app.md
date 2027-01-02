# Android Companion App Specification (`folio-pulse-android`)

## Product Scope

The Android app is a native, fast, privacy-first **companion** to the Linux desktop app. It gives you full visibility into your EUR portfolio anywhere, live price updates when online, quick purchase / 1-click DCA logging on the go, and seamless **home Wi-Fi-only bidirectional sync** back to desktop.

### In Scope (v1)

- **Portfolio Dashboard (Read)**:
  - Summary KPI cards: Net Worth (€), Total Invested (€), Unrealized P&L (€ & %), Daily Change (€ & %).
  - **Due / Upcoming DCA Banner** with **1-click `Log €X`** (or pre-filled Quick Buy sheet if no default amount is set).
  - Portfolio Value vs. Cost Basis line chart (`1M`, `3M`, `6M`, `YTD`, `1Y`, `ALL`) with toggleable DCA/buy markers.
  - Interactive Allocation Donut (`Asset`, `Type`, `Category`).
- **Holdings & Asset Detail (Read + Quick Buy)**:
  - Holdings list sorted by value / P&L / allocation, showing current price, avg cost, unrealized P&L, and DCA pill.
  - Quick **`+ Buy`** action directly from any holding row or asset detail view.
- **Transactions Ledger (Read + Add Buy)**:
  - Chronological list of all synced & locally logged transactions with asset filter.
  - Floating Action Button (**`+ Buy`**) to log a new purchase for an existing tracked asset.
- **Quick Purchase Flow (Write — Synced to Desktop)**:
  - Select from existing tracked assets.
  - Pick date (with quick `-1m` / `Today` shortcuts).
  - Toggle input mode: **By EUR Amount** or **By Quantity**.
  - Automatic historical/live EUR price lookup via shared Rust core (with manual override when offline).
  - Optional fee & notes.
- **Live Market Data Refresh**:
  - Pull-to-refresh on Dashboard/Holdings fetches fresh EUR quotes via Eulerpool / CoinGecko using the shared Rust core (respecting cache TTL).
  - Works seamlessly offline using the last cached or LAN-synced prices.
- **Home Wi-Fi LAN Sync**:
  - One-time **QR Code Pairing** with Desktop (CameraX + offline ZXing scanner, plus manual LAN IP fallback).
  - Automatic discovery via Android `NsdManager` when the app is open on home Wi-Fi.
  - Status indicator showing paired desktop reachability (`On Home Wi-Fi · Ready`, `Syncing…`, `Synced 2m ago`, `Away from Home Wi-Fi`).
  - Automatic opportunistic sync on app foreground when paired desktop is discovered on Wi-Fi, plus a manual **Sync Now** button.
  - Sync history summary (`+2 buys pushed, +1 asset pulled`).

### Deliberately Desktop-Only in v1 (Future-Compatible)

Full portfolio administration stays on Linux Desktop to keep the mobile UX focused and low-friction:
- Adding new assets (ISIN / Bitcoin) & editing/deleting existing assets
- Creating, editing, or deleting DCA schedules
- Editing or deleting historical transactions
- CSV import / export and column mapping

> **Note:** The underlying LAN sync protocol is fully general and bidirectional for all entities, so unlocking any of these actions on Android in a future milestone requires **zero protocol changes**.

---

## Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Language | **Kotlin** | First-class Android support, clean UniFFI binding ergonomics, coroutines/Flow |
| UI | **Jetpack Compose + Material 3** | Declarative dark-first UI matching Desktop's clean financial aesthetic |
| Core Engine | **`folio-pulse-core` via UniFFI (`.so`)** | Identical EUR math, DCA calendar, SQLite storage, market providers, and mTLS sync engine |
| Async | **Kotlin Coroutines + `Dispatchers.IO`** | All UniFFI SQLite/HTTP/sync calls execute off the main UI thread |
| LAN Discovery | **Android `NsdManager` + `WifiManager.MulticastLock`** | Native zero-dependency mDNS discovery (`_foliopulse._tcp.`) |
| Wi-Fi Guard | **Android `ConnectivityManager` (`TRANSPORT_WIFI`)** | Hard OS-level guarantee that sync never attempts to run over cellular data |
| QR Scanning | **CameraX + ZXing (`core`)** | 100% offline barcode decoding — no Google Play Services or cloud ML dependency |
| Secret Storage | **`AndroidKeyStore` / Encrypted storage** | Protects device Ed25519 private key and optional paired API keys |
| Charts | **Compose Canvas / Vico** | Smooth dark-theme performance line chart & custom allocation donut matching Desktop |

---

## Android Permissions & Privacy Posture

| Permission | Purpose | Notes |
|---|---|---|
| `INTERNET` | Live market prices (Eulerpool / CoinGecko) + local LAN socket | Sync engine strictly refuses non-LAN IPs even though `INTERNET` is granted |
| `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` | Verify active `TRANSPORT_WIFI` before discovery or sync | Never triggers sync on cellular |
| `CHANGE_WIFI_MULTICAST_STATE` | Acquire `MulticastLock` briefly during mDNS discovery | Released immediately when discovery stops or app backgrounds |
| `CAMERA` | One-time QR code scanning during Desktop pairing | Requested at runtime only when user taps "Pair with Desktop" |

- **No Location permission required**: Discovery uses mDNS (`NsdManager`), not Wi-Fi SSID scanning (`ACCESS_FINE_LOCATION`).
- **No background cloud services, no Firebase, no analytics SDKs, no Google Play Services dependency.**

---

## Navigation & Screen Map

Bottom navigation bar (4 destinations, dark theme aligned with Desktop palette):

1. **Dashboard** — KPI cards, Due/Upcoming DCA strip (1-click Log), Performance Chart, Allocation Donut, pull-to-refresh, top bar Sync status pill.
2. **Holdings** — Searchable/sortable asset cards with value, P&L, allocation %, DCA pill, and quick **`+ Buy`** button.
3. **Transactions** — Chronological transaction list with asset chip filter and **`+ Buy`** FAB.
4. **Sync & Settings** — Paired desktop card, live LAN discovery & **Sync Now**, **Pair New Desktop (Scan QR)**, auto-sync on home Wi-Fi toggle, market data cache TTL, API key status (synced or manually entered).

---

## Lifecycle & Sync UX Rules

1. **Foreground-First Sync**: On Android, LAN discovery and opportunistic auto-sync run while the app is open in the foreground on Wi-Fi. This avoids aggressive Android Doze/battery-killer issues and guarantees no hidden network activity when you're not using the app.
2. **Instant Local Writes**: Logging a buy or 1-click DCA writes immediately to Android's local SQLite database (with a fresh UUIDv7 + HLC). If the paired Desktop is reachable on home Wi-Fi, an opportunistic sync runs right after; if you're away from home, the buy waits safely in SQLite and syncs automatically the next time both apps are open on home Wi-Fi.
3. **Clear Sync Feedback**: Unsynced local changes display a subtle badge (e.g., `1 local change pending LAN sync`) so you always know whether Desktop has your latest mobile buys.

---

## Local Development & Android Emulator

You can build and run `folio-pulse-android` locally on a hardware-accelerated Android Virtual Device (AVD) using the official `android` CLI—without installing Android Studio.

### Prerequisites (Linux `x86_64`)

- **KVM hardware acceleration**: Verify `/dev/kvm` exists and is readable/writable by your user (`ls -l /dev/kvm`).
- **JDK 17+** (tested with OpenJDK 25).
- **Android SDK** (e.g. `$HOME/Android/Sdk` with `platform-tools`, `build-tools`, and `platforms/android-36`).
- **`android` CLI**: Verify with `android info`. If not installed yet:
  ```bash
  curl -fsSL https://dl.google.com/android/cli/latest/linux_x86_64/install.sh | bash
  ```
- **Native Rust libraries**: `folio-pulse-android` already bundles stripped, 16 KB-aligned `x86_64` and `arm64-v8a` `libfolio_pulse_uniffi.so` artifacts, so no Rust toolchain is required unless you modify `folio-pulse` (in which case run `./scripts/sync-uniffi-bindings.sh --build`).

### 1. Point Gradle to the Android SDK

Create the gitignored `local.properties` inside `folio-pulse-android/` (or export `ANDROID_HOME`):

```bash
echo "sdk.dir=$HOME/Android/Sdk" > folio-pulse-android/local.properties
```

### 2. Create an AVD (One-Time Setup)

List available device profiles and create a `medium_phone` emulator (the CLI automatically downloads the Android Emulator binary and matching API 36 `x86_64` system image):

```bash
android emulator create --list-profiles
android emulator create medium_phone
android emulator list
```

### 3. Boot the Emulator

```bash
android emulator start medium_phone
```

The command returns once the AVD finishes booting (typically as `emulator-5554`). Confirm it is online:

```bash
"$HOME/Android/Sdk/platform-tools/adb" devices
```

> **Wayland note:** If the emulator window has rendering quirks on a Wayland desktop, launch the binary directly with `QT_QPA_PLATFORM=xcb "$HOME/Android/Sdk/emulator/emulator" -avd medium_phone`.

### 4. Build, Install & Launch the Debug App

```bash
cd folio-pulse-android
./gradlew :app:assembleDebug
android run --apks=app/build/outputs/apk/debug/app-debug.apk --device=emulator-5554
```

### 5. Useful Day-to-Day Commands

- **Watch runtime logs (UniFFI / KeyStore / crashes):**
  ```bash
  "$HOME/Android/Sdk/platform-tools/adb" -s emulator-5554 logcat -s AndroidRuntime:E FolioPulse:V
  ```
- **Inspect the live UI hierarchy or take a screenshot:**
  ```bash
  android layout --device=emulator-5554 --pretty
  android screen capture --device=emulator-5554 -o /tmp/folio-pulse-screen.png
  ```
- **Stop the emulator:**
  ```bash
  android emulator stop medium_phone
  ```
