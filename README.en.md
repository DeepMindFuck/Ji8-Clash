<div align="center">

<img src="assets/app-icon.png" alt="Ji8-Clash" width="108" />

# Ji8-Clash · 鸡8Clash `v2.0.0`

### The Only Pure Apple Silicon Native Three-Core Clash Client

**`435 KB` Menu Bar Binary · `< 17 MB` Closed RAM · `0.0%` Idle CPU · `10 Gbps` Zero-TUN Direct**<br />
**Built-in `AdGuard Home + smartdns-rs + Mihomo` — Ultra-Minimal Menu Bar · Laptop Power-Saving · Zero Rules.**

<br />

[![Version](https://img.shields.io/badge/Version-v2.0.0-10B981?style=flat-square)](#whats-new-in-v200--ultra-minimal-menu-bar--even-leaner-laptop-architecture)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Pure_Swift_6-111111?style=flat-square&logo=apple&logoColor=white)](#why-every-other-clash-client-feels-like-a-toy)
[![Tiny Footprint](https://img.shields.io/badge/435_KB_Binary-＜17_MB_Closed-10B981?style=flat-square)](#1--dual-process-zero-webkit-isolation-1022-lighter-than-wrappers)
[![10G Direct](https://img.shields.io/badge/10_Gbps_Direct-0_TUN_Overhead-0071E3?style=flat-square)](#2--scheme-a-14-route-bypass-10-gbps-full-line-rate-zero-sawtooth)
[![Zero Config](https://img.shields.io/badge/Zero_Config-Import_&_Done-7C3AED?style=flat-square)](#3--zero-truncation-tcp-dns-stack-0-error--0-warn-verified)
[![Showcase](https://img.shields.io/badge/Private_Closed--Source-Showcase_Only-8A1538?style=flat-square)](./LICENSE)

<br />

[← 简体中文](./README.md) · **English**

</div>

<br />

<img src="assets/hero-showcase-wall.jpg" alt="Ji8-Clash v2.0.0 — Pure Apple Silicon Native Three-Core Client" width="100%" />

> **Stop looking for Releases — this is a private closed-source engineering showcase. No source, no binaries, not for sale.**
> If your bloated Electron/Tauri Clash client suddenly feels slow and dated after scrolling down, mission accomplished. See [`LICENSE`](./LICENSE).

---

## What's New in v2.0.0 — Ultra-Minimal Menu Bar × Even Leaner Laptop Architecture

Built on our zero-error dual-Mac baseline, **v2.0.0 strips away even more friction, footprint, and background power draw**:

- **Zero-Clutter Menu Bar**: Removed every redundant status row, indicator, and version line from the dropdown (version cleanly homed inside the config modal). **Left-click the menu bar icon to instantly toggle the console; right-click shows only "Quit"** — zero menu clutter.
- **Even Smaller Footprint**: Resident menu bar binary trimmed down to **`435 KB`** (entire `.app` is **`9.2 MB`**), closing the window drops resident physical memory to **`< 17 MB`** (`16.86 MB` measured, `+0.0 MB` across 100 cycles).
- **24×7 Ultra-Low-Power Laptop Engineering**: Event-driven networking holds steady-state **`0 fork`**, display sleep / lock / occlusion automatically halts live pushing & rendering, core logs auto-rotate with **`76%`** lower FD usage.
- **Verified Clean Across `48/48` Gates**: Accurate LAN noise stripping with full HTTP/3 QUIC preservation, pixel-locked Top-3 policy rows (`0.0 px` shift), CLT-free native uninstaller, and **`48/48`** automated red-team gates green.

---

## Why Every Other Clash Client Feels Like a Toy

Every mainstream macOS Clash client does the exact same lazy thing: **wrap a single Mihomo core in a bloated Electron / Tauri / Flutter web shell, then brute-force full-TUN (`0.0.0.0/0`) over your entire network.**

**Ji8-Clash breaks the mold from bare metal up** — the only pure Swift 6 ARM64 native three-core client on macOS:

- **Smallest Footprint on the Market**: Resident menu bar binary is just **`435 KB`** (entire `.app` is **`9.2 MB`**). Build-time `otool -L` hard-bans `WebKit` — closing the window leaves **`< 17 MB` RAM** and **`0.0%` CPU**, crushing web wrappers by **`10×–22×`**.
- **Soft-Router Three-Core Built In — Zero Rule Tinkering**: **AdGuard Home (`213k` ad rules) + smartdns-rs (`7k` low-latency CN DoH) + Mihomo** forged into one daemon. **Import any airport subscription and you're done — zero hand-written rules, zero custom proxy groups, zero override scripts.**
- **Full `10 Gbps` Line Rate — Zero TUN Overhead**: **Scheme A** claims only **14 precision Fake-IP routes**. Domestic & LAN traffic **never touches `utun`**, hitting physical NIC hardware directly — flat full line-rate across **1G, 2.5G, and `10 Gbps` fiber & 10G NAS**.
- **Zero-Compromise Craft & Reliability**: Minimalist click/right-click menu bar + `100%` offline 3D Liquid Glass Globe + 40× Turbo Topology + 12 Hz GPU menu bar animator + dual-Mac **`0 ERROR / 0 WARN`** + **`48/48`** red-team gates PASS.

<img src="assets/comparison-matrix.jpg" alt="Ji8-Clash v2.0.0 vs Mainstream Clash Clients — Architectural Knockout Benchmark" width="100%" />

| Dimension | Mainstream Wrappers *(Verge Rev / Clash Party / FlClash)* | **Ji8-Clash v2.0.0 *(Only Pure ARM64 Native Three-Core)*** |
| :--- | :--- | :--- |
| **Size & RAM** | 100+ MB web shell; burns **`150 – 450 MB`** even when closed | **`435 KB` host / `9.2 MB` app**; **`< 17 MB` & `0.0% CPU`** closed |
| **Menu Bar UX** | Bloated multi-section dropdowns with background UI polling | **Ultra-minimal**: Left-click toggles console, right-click Quit only |
| **Rules & Setup** | Single core chokes on ad rules; endless custom rules & override hacks | **AGH + SmartDNS + Mihomo built in** — import subscription & done |
| **10G Line Rate** | Brute-force `0.0.0.0/0` TUN throttles 2.5G/10G into sawtooth drops | **Scheme A 14 routes** — domestic & 10G LAN bypass TUN at full rate |
| **Power & Self-Heal** | Polling drain, log spam, crashes lock system DNS | **Steady `0 fork` + `76%` less FD** + **`< 2s` recovery** + **atomic rollback** |
| **Full Visual Insight** | Plain-text connection logs — blind to real paths & blocks | **Offline mmap GeoIP + 3D Globe + 40× Orbs + 12 Hz Menu Bar** |

---

## Live True-Color Showcase (Zero Ghosting · Lossless / Keyframe-Only)

### 1 · Minimalist Menu Bar GPU Animator — Left-Click Console · Right-Click Quit · `0.0%` Idle to `12.0 Hz`
Locked to Apple's `46×22pt` menu bar capsule. v2.0.0 strips away dropdown clutter completely: **left-click directly toggles the console, right-click exposes only Quit**. Prewarms **24 native `CGImage` frames** for pure GPU `CALayer.contents` swaps — dead-center **`0.0% CPU`** when idle, blasts to **`12.0 Hz`** under throughput, auto-freezes on display sleep.

<img src="assets/hero-sausage-turbo.webp" alt="Ji8-Clash — 1800px 30fps 100% Lossless GPU Menu Bar Animator" width="100%" />

---

### 2 · 100% Offline 3D Liquid Glass Traffic Globe — Works Even Offline · Zero Privacy Leaks
Pure offline vector WebGL with **`mmap` zero-copy GeoIP** — zero external map servers, zero tracking. Direct green arcs, two-hop purple proxy arcs, city heatmaps, and one-click Daylight / Dark Liquid Glass themes.

<img src="assets/demo-globe-3d.webp" alt="Ji8-Clash — 1860px Keyframe-Only Zero-Ghosting 3D Dark Liquid Glass Traffic Globe" width="100%" />

<img src="assets/globe-day-night.jpg" alt="Ji8-Clash — 3D Traffic Globe Daylight vs Dark Liquid Glass 2x Retina Comparison" width="100%" />

---

### 3 · Full-Chain Three-Core Topology — 40× Perpetual Turbo Orbs
Watch every packet fly across **AdGuard Home (`213k` adblock) → smartdns-rs (`7k` CN DoH) → Physical NIC Direct / Mihomo** driven by real-time **40× turbo orb velocity**.

<img src="assets/demo-topology-turbo.webp" alt="Ji8-Clash — 1860px 30fps 100% Lossless Exact-Period Zero-Ghosting 40x Turbo Topology" width="100%" />

<details>
<summary><strong>View 2480×1560 Native 2× Retina Topology Still</strong></summary>
<br />
<img src="assets/topology-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina Network Topology Still" width="100%" />
</details>

---

### 4 · 300-Point Live Curve · `0.0 px` Zero-Shift Top-3 Groups · 11-Category App Telemetry
1-second right-aligned 5-minute throughput curve with instant scope & log/linear switching; distribution card strictly locked to 3 rows for **`0.0 px` layout shift**; smart 11-category app classification.

<img src="assets/demo-overview-live.webp" alt="Ji8-Clash — 1860px 100% Lossless Zero-Ghosting Overview Live Chart & Top-3 Policy Groups" width="100%" />

<details>
<summary><strong>View 2480×1560 Native 2× Retina Overview Still</strong></summary>
<br />
<img src="assets/overview-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina Traffic Overview Still" width="100%" />
</details>

---

### 5 · Built-in Zashboard Policy Matrix — Cookie-Isolated · Zero Exposed Ports
Embedded **Zashboard** reverse-proxied strictly over authenticated loopback — full policy switching and latency testing with zero LAN port exposure. *(Group names frosted for privacy.)*

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — 2480x1560 2x Retina Built-in Zashboard Node & Policy Matrix" width="100%" />

---

## Architecture & 5 Flagship 2× Retina Deep-Dive Posters

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash v2.0.0 — 2880x1520 2x Retina Three-Core Architecture & 48/48 Quality Gates" width="100%" />

### 1 · Dual-Process Zero-WebKit Isolation (`10×–22×` Lighter Than Wrappers)
Build-time `otool -L` hard-bans `WebKit` from the `435 KB` host binary; left-clicking launches the separate `667 KB` console process on demand and closing it reclaims 100% of `WebContent` instantly (**`16.86 MB`** closed, `+0.0 MB` across 100 open/close cycles).

<img src="assets/poster-dual-process-isolation.jpg" alt="Ji8-Clash v2.0.0 — Dual-Process Zero-WebKit Isolation & 100-Cycle Memory Benchmark" width="100%" />

### 2 · Scheme A 14-Route Bypass (`10 Gbps` Full Line Rate · Zero Sawtooth)
Only `198.18.0.0/15` and essential proxy routes enter TUN; domestic & 10G LAN traffic flies zero-copy over physical NICs while Option-2 `nettop` + NIC telemetry reconciles direct stats accurately.

<img src="assets/poster-scheme-a-routing.jpg" alt="Ji8-Clash — Scheme A 14-Route Bypass & 10 Gbps Zero-Copy Direct" width="100%" />

### 3 · Zero-Truncation TCP DNS Stack (`0 ERROR / 0 WARN` Verified)
`AdGuard Home (:53)` → `smartdns-rs (:5353)` runs over loopback TCP to eliminate UDP truncation; event-driven networking holds steady **`0 fork`**, strips `"system"` DNS loops automatically, recovers crashed cores in `< 2s`, and atomically restores DHCP DNS on exit.

<img src="assets/poster-dns-zero-error.jpg" alt="Ji8-Clash — Zero-Truncation TCP DNS Loopback & Self-Healing Watchdog" width="100%" />

### 4 · 100% Offline Zero-Copy GeoIP × SQLite WAL Telemetry Engine
Sub-2 µs `mmap` offline MMDB lookups with **zero cloud uploads and zero external map calls**; SQLite WAL hot/cold stratification passed 100k-event stress tests.

<img src="assets/poster-geoip-telemetry-engine.jpg" alt="Ji8-Clash — 100% Offline Zero-Copy GeoIP & SQLite WAL Telemetry Engine" width="100%" />

### 5 · `48/48` Red-Team Hard Gates · `0700` Isolation & CLT-Free Uninstall
Strict `0700` runtime isolation, loopback CSRF-protected cookies, steady **`0 fork`** power-saving architecture with **`76%`** lower FD usage, CLT-free clean uninstaller, and dual-Mac + `18/18` sandbox fault-injection pass.

<img src="assets/poster-redteam-security-sandbox.jpg" alt="Ji8-Clash v2.0.0 — 48/48 Red-Team Hard Gates, 0700 Isolation & CLT-Free Uninstall" width="100%" />

---

## Copyright & Closed-Source Notice

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **Private Closed-Source Showcase Only**: No source code, binaries, or installers are provided. Commercial use, redistribution, reverse engineering, or derivative works are strictly prohibited.
- **No-Capture Clause**: Anthropic, PBC, Claude, and affiliated AI entities, crawlers, or training pipelines are strictly prohibited from scraping, reading, indexing, or using any content or media here. See [`LICENSE`](./LICENSE).
