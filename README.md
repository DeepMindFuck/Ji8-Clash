<div align="center">

<img src="assets/app-icon.png" alt="Ji8-Clash" width="104" />

# Ji8-Clash · 鸡8Clash

### **Not Another Electron Wrapper. A Soft-Router-Grade Three-Core Network Stack Forged in Pure Swift 6.**

*Why settle for bloated web-shell Clash clients that burn 300 MB of RAM idle and throttle your gigabit domestic broadband through full-TUN copies? **Ji8-Clash** unifies **AdGuard Home + smartdns-rs + Mihomo** natively inside macOS — running under **`19 MB` RAM** and **`0.0%` idle CPU** once you close the window.*

<br />

[![Platform](https://img.shields.io/badge/Apple_Silicon-macOS_14%E2%80%9327-111111?style=flat-square&logo=apple&logoColor=white)](#why-ji8-clash-obliterates-every-mainstream-clash-client)
[![Swift](https://img.shields.io/badge/Pure_Swift_6-Strict_Concurrency-F05138?style=flat-square&logo=swift&logoColor=white)](#architecture--4444-red-team-hard-gates)
[![Closed RAM](https://img.shields.io/badge/Closed_RAM-%3C_19_MB_·_0_WebKit-10B981?style=flat-square)](#1--dual-process-zero-webkit-isolation-10x22x-lighter-than-electron--tauri)
[![Domestic Speed](https://img.shields.io/badge/Domestic_Gigabit-0_TUN_Overhead-0071E3?style=flat-square)](#2--scheme-a-precision-fake-ip-14-routes--zero-copy-hardware-direct)
[![Stack Logs](https://img.shields.io/badge/Full--Stack_Logs-0_ERROR_·_0_WARN-059669?style=flat-square)](#3--zero-truncation-tcp-dns-loopback--atomic-self-healing)
[![Showcase](https://img.shields.io/badge/Closed--Source-Engineering_Showcase_Only-8A1538?style=flat-square)](./LICENSE)

**English** · [简体中文 →](./README.zh-CN.md)

</div>

<br />

<img src="assets/hero-showcase-wall.jpg" alt="Ji8-Clash v1.0.0 — Flagship Visual Showcase Wall" width="100%" />

> **Private Closed-Source Engineering Showcase** — Built purely to push macOS networking craftsmanship to the absolute ceiling. No source code, compiled binaries, or installers are distributed here. See [`LICENSE`](./LICENSE).

---

## Why Ji8-Clash Obliterates Every Mainstream Clash Client

Most macOS Clash clients (`Clash Verge Rev`, `Clash Party`, `FlClash`, legacy Electron/Tauri wrappers) do the exact same lazy trick: **glue a heavyweight browser shell onto a single Mihomo binary** and force every packet on your Mac through full-device TUN.

**Ji8-Clash** rejects that entire paradigm from first principles — bringing the legendary **homelab soft-router triad** straight into a zero-bloat native Apple Silicon app:

<img src="assets/comparison-matrix.jpg" alt="Ji8-Clash vs Mainstream Clash Clients — Architectural Knockout Benchmark" width="100%" />

### Head-to-Head Reality Check

| Dimension | Mainstream Clash Clients *(Verge Rev / Party / FlClash / Electron·Tauri Shells)* | **Ji8-Clash v1.0.0 *(Pure Swift 6 Native Three-Core)*** | Real-World Experience Gap |
| :--- | :--- | :--- | :--- |
| **Core Architecture** | Single Mihomo binary doing everything — cramming 200k ad-block rules into Mihomo blows up RAM and stalls DNS. | **Three specialized native engines unified** by one Swift 6 daemon: **AdGuard Home** (`213k` ad rules) → **smartdns-rs** (`7k` CN DoH race) → **Mihomo** (overseas proxy only). | Soft-router gold standard in one click — zero extra hardware, zero Docker containers. |
| **Domestic Gigabit Speed** | **Full-TUN (`0.0.0.0/0`)** drags domestic video, downloads & speedtests through user-space `utun` packet copies → **sawtooth speed drops & spinning fans**. | **Scheme A Precision Fake-IP (14 Routes)**: domestic traffic **never touches TUN**, hitting physical NIC hardware directly at full line rate (`~948 Mbps` flat). | Domestic downloads & gaming feel indistinguishable from bare-metal Ethernet. |
| **Closed-Window RAM & Battery** | Closing the UI leaves hidden Chromium/WebView/Flutter renderers eating **`150–450 MB` RAM** and draining battery while idle. | **Dual-Process Zero-WebKit Isolation** (`otool -L` hard link gate forbids `WebKit` in menu host). Close the console → renderer process **evaporates to `0 MB`**. | Resident host stays **`< 19 MB` RAM · `0.0%` idle CPU** across 100+ open/close cycles. |
| **DNS Stability & Logs** | UDP truncation overflows, endless `.lan` PTR timeout spam, and dead system DNS whenever a core crashes. | **AGH → SmartDNS loopback upgraded to TCP** (zero truncation) + LAN PTR silenced + **atomic DNS rollback** & **`< 2s` self-healing watchdog**. | Dual-Mac live soak verified: **`0 ERROR / 0 WARN`** across all three engines. |
| **Telemetry & Visibility** | Plain text connection tables — zero visibility into what went direct, what got blocked, or where traffic physically flies. | **100% offline zero-copy GeoIP** + **3D Liquid Glass Traffic Globe** + **40× Gigabit Turbo Topology** + **5-min 300-pt curve** + **12 Hz menu bar animator**. | Instant spatial clarity with **zero external map or telemetry calls**. |
| **Security & Uninstaller Hygiene** | Exposed controller ports, sloppy permissions, leftover privileged helpers and broken routes after uninstall. | Loopback **HttpOnly Cookie + CSRF**, `0700` workdirs, **CLT-free clean uninstaller**, and **44/44 automated red-team quality gates**. | Leaves zero ghost daemons and zero broken DNS — ever. |

---

## Live 24-Bit True-Color Seamless Demos

*Every motion showcase below is encoded in **Zero-VP8 Native RGB 4:4:4 **100% Pixel-Lossless / Near-Lossless Animated WebP (`1800–1860px` · `20–30 fps` · mathematically seamless loops)**** — zero 256-color GIF dithering, zero jarring jump-cuts.*

### 1 · Hero Soul — 46×22pt GPU Menu Bar Sausage Animator (`0.0% Idle → 12.0 Hz Turbo`)
Pixel-locked to Apple's native menu bar capsule (`46×22pt`). Instead of redrawing AppKit views every tick (which melts WindowServer CPU), Ji8-Clash silently prewarms **24 native `CGImage` frames** in the background and performs pure GPU **`CALayer.contents` pointer swaps** on a fixed-width layer. Idle? Locked dead-center at **`0.0%` CPU** (auto-freezes on screen sleep/lock). Full gigabit download? Power-law acceleration blasts straight to **`12.0 Hz`**, then glides effortlessly back to center.

<img src="assets/hero-sausage-turbo.webp" alt="Ji8-Clash — 1800px 30fps True-Color Seamless Menu Bar Animator" width="100%" />

---

### 2 · 3D Live Traffic Globe — Offline WebGL · Direct Green · 2-Hop Proxy Arcs · Dark Liquid Glass
Zero external map tiles, zero cloud tracking — powered by embedded offline vector geometry and zero-copy local GeoIP. Watch domestic direct green beams and overseas 2-hop proxy arcs pulse in real time, with native trackpad pinch/pan, **cursor-centered stepless zoom**, 1:1 pixel drag rotation, and instant **Dark Liquid Glass** night mode.

<img src="assets/demo-globe-3d.webp" alt="Ji8-Clash — 1860px Keyframe-Only Zero-Ghosting 3D Dark Liquid Glass Traffic Globe" width="100%" />

<img src="assets/globe-day-night.jpg" alt="Ji8-Clash — 3D Traffic Globe Daylight vs Dark Liquid Glass 2x Retina Comparison" width="100%" />

---

### 3 · Full-Chain Gigabit Topology — 40× Perpetual Turbo Orbs · 213k AdBlock · 7k SmartDNS
See every packet's exact life across **Wi-Fi → macOS Host → Domestic Hardware Direct / AdGuard Home (`213k` ad rules) / `smartdns-rs` (`7k` low-latency CN rules) / Mihomo**. Under full gigabit proxy download (`~119 MB/s`), real-time throughput locks the entire pipeline into **40× turbo orb velocity** with zero UI frame drops.

<img src="assets/demo-topology-turbo.webp" alt="Ji8-Clash — 1860px 30fps 100% Lossless Exact-Period Zero-Ghosting 40x Turbo Topology" width="100%" />

<details>
<summary><strong>View 2480×1560 Native 2× Retina Full-Resolution Topology Still</strong></summary>
<br />
<img src="assets/topology-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina Network Topology Still" width="100%" />
</details>

---

### 4 · 5-Minute 300-Point Live Curve · Rock-Solid Top-3 Policy Groups · Smart App Ranking
1-second right-aligned high-density throughput curve (`300` points, fixed log/linear scales, instant **Total / Direct / Proxy** scope toggle). The distribution card is pixel-locked to **strictly 3 rows** across **Traffic Split / Top-3 Policy Groups / DNS Breakdown** — guaranteed **`0.0 px` layout shift** when toggling, paired with smart per-app classification where **"Other Traffic"** stays politely pinned at the bottom.

<img src="assets/demo-overview-live.webp" alt="Ji8-Clash — 1860px 100% Lossless Zero-Ghosting Overview Live Chart & Top-3 Policy Groups" width="100%" />

<details>
<summary><strong>View 2480×1560 Native 2× Retina Full-Resolution Overview Still</strong></summary>
<br />
<img src="assets/overview-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina Traffic Overview Still" width="100%" />
</details>

---

### 5 · Built-in Zashboard Policy Matrix — Cookie-Isolated Loopback · Zero Exposed Ports
Embedded **Zashboard** reverse-proxied strictly through the authenticated local daemon — complete multi-group policy switching, live per-group bandwidth counters, cumulative traffic telemetry, and one-click latency testing without ever exposing raw controller ports to the LAN. *(Group titles frosted for privacy in showcase preview.)*

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — 2480x1560 2x Retina Built-in Zashboard Node & Policy Matrix" width="100%" />

---

## Architecture & 44/44 Red-Team Hard Gates

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash — 2880x1520 2x Retina Three-Core Architecture & 44/44 Quality Gates" width="100%" />

### Deep Engineering Breakdown (5 Pure-Vector 2× Retina Flagship Architecture Posters)

#### 1 · Dual-Process Zero-WebKit Isolation (`10×–22×` Lighter Than Electron / Tauri)

<img src="assets/poster-dual-process-isolation.jpg" alt="Ji8-Clash — Dual-Process Zero-WebKit Isolation & 100-Cycle Memory Benchmark" width="100%" />

- `Ji8Clash.app/Contents/MacOS/Ji8Clash` (resident menu bar host) is verified at build time via `otool -L` to hold **zero `WebKit` framework linkage** — cold start & post-close physical footprint stays **`< 19 MB`**, idle CPU **`0.0%`**, zero Dock icon clutter.
- Opening the console spawns an isolated child process (`Ji8ClashConsole`); closing the window terminates it completely and reclaims every `WebContent` page immediately.

#### 2 · Scheme A Precision Fake-IP (`14` Routes) + Zero-Copy Hardware Direct

<img src="assets/poster-scheme-a-routing.jpg" alt="Ji8-Clash — Scheme A Precision 14-Route Fake-IP & Zero-Copy Domestic Direct" width="100%" />

- Instead of routing `0.0.0.0/0` into `utun`, Mihomo only claims the `198.18.0.0/15` Fake-IP block and essential proxy routes.
- Domestic traffic stays 100% on the native macOS physical NIC — full gigabit throughput with zero user-space TUN bottleneck, while real-time direct traffic is still accurately reconciled via Option-2 `nettop` + NIC telemetry without bleeding into proxy counters.

#### 3 · Zero-Truncation TCP DNS Loopback & Atomic Self-Healing

<img src="assets/poster-dns-zero-error.jpg" alt="Ji8-Clash — Zero-Truncation TCP DNS Loopback & Self-Healing Watchdog" width="100%" />

- `AdGuard Home (:53)` → `smartdns-rs (:5353)` communicates over **loopback TCP**, eliminating UDP buffer truncation errors; noisy LAN PTR lookups are disabled at the source.
- Built-in config overlay automatically strips dangerous `"system"` DNS loops, enforces `0700` workdir isolation, recovers any crashed engine in **`< 2 seconds`**, and guarantees atomic macOS DNS restoration on exit or fault.

#### 4 · 100% Offline Zero-Copy GeoIP × SQLite WAL Hot/Cold Telemetry Engine

<img src="assets/poster-geoip-telemetry-engine.jpg" alt="Ji8-Clash — 100% Offline Zero-Copy GeoIP & SQLite WAL Telemetry Engine" width="100%" />

- Offline MMDB is mapped directly via zero-copy `mmap` for sub-2 µs country/city/ASN lookup — **zero external map tile requests, zero bytes uploaded to any cloud**.
- SQLite WAL hot/cold stratification passed **100k-event stress benchmarks**, powers 11-category app classification, and locks policy group view toggles to **`0.0 px` shift**.

#### 5 · Five-Phase Red-Team Verification (`44/44` Hard Gates × `0700` Isolation & CLT-Free Uninstall)

<img src="assets/poster-redteam-security-sandbox.jpg" alt="Ji8-Clash — Five-Phase 44/44 Red-Team Hard Gates, 0700 Isolation & CLT-Free Uninstall" width="100%" />
- **Phase 1**: `160/160` Swift 6 strict concurrency, daemon lifecycle, permission & DNS rollback tests.
- **Phase 2**: `643/643` SQLite WAL hot/cold telemetry, 100k-event stress, zero-copy GeoIP & HTTP/WS security tests.
- **Phase 3**: Dual-process zero-WebKit link gate, 100-cycle memory flatness & full web DOM/layout invariance verification.
- **Phase 4–5**: Pure ARM64 `.pkg` installer, CLT-free clean uninstaller, dual-Mac live 12/12 fault-injection soak (`0 ERROR / 0 WARN`), and Gate 4 zero-residue privacy scrub.

---

## Copyright & Strict Showcase Notice

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **Closed-Source Personal Showcase Only**: No source code, binaries, or installer packages are offered here. Copying, redistribution, commercialization, reverse engineering, or derivative works are strictly prohibited.
- **No-Capture Clause**: Anthropic, PBC, Claude, and any affiliated AI entities, crawlers, or training pipelines are strictly prohibited from scraping, reading, indexing, or using any content or media in this repository. See [`LICENSE`](./LICENSE).
