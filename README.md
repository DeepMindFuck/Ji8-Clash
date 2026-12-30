<div align="center">

<img src="assets/app-icon.png" alt="Ji8-Clash" width="104" />

# Ji8-Clash · 鸡8Clash

**Native Apple Silicon Three-Core Network Stack — AdGuard Home + SmartDNS + Mihomo Unified in Pure Swift 6.**

*Dual-Process Zero-WebKit Isolation (`< 19 MB` Closed · `0.0%` Idle CPU) · Scheme A Precision Fake-IP 14-Route Bypass · 46×22pt Speed-Driven Menu Bar Sausage Animator (`0.35 → 12 Hz`) · 3D Live Traffic Globe · Gigabit 40× Turbo Topology · 44/44 Hard Gates PASS*

<br />

[![Platform](https://img.shields.io/badge/macOS-Apple_Silicon_14%E2%80%9327-111111?style=flat-square&logo=apple&logoColor=white)](#architecture--4444-hard-gates)
[![Swift](https://img.shields.io/badge/Swift_6-Strict_Concurrency-F05138?style=flat-square&logo=swift&logoColor=white)](#architecture--4444-hard-gates)
[![Version](https://img.shields.io/badge/Release-v1.0.0_Baseline-10B981?style=flat-square)](#architecture--4444-hard-gates)
[![Footprint](https://img.shields.io/badge/Closed_RAM-%3C_19_MB_·_0_WebKit-0071E3?style=flat-square)](#architecture--4444-hard-gates)
[![Quality](https://img.shields.io/badge/Quality_Gates-44%2F44_PASS_·_0_ERR%2FWARN-059669?style=flat-square)](#architecture--4444-hard-gates)
[![Showcase](https://img.shields.io/badge/Distribution-Closed--Source_Showcase_Only-8A1538?style=flat-square)](./LICENSE)

**English** · [简体中文 →](./README.zh-CN.md)

</div>

> **Private Closed-Source Showcase Only** — This repository showcases the engineering architecture, live telemetry UI, and native macOS craftsmanship of **Ji8-Clash v1.0.0**. No source code or installer packages are published for download. See [`LICENSE`](./LICENSE).

---

## Live Showcase

### 1 · Hero Highlight — 46×22pt Speed-Driven Menu Bar Sausage Animator (`0.35 Hz → 12.0 Hz`)
Pixel-aligned to the native macOS capsule (`46×22pt`), driven by a **power-law throughput curve** from `0.0%` idle center-lock up to a blazing `12.0 Hz` turbo sprint and smooth ease-out re-centering. Powered by **24 background-prewarmed `CGImage` frames** swapped directly onto a fixed-width GPU `CALayer.contents` — zero AppKit layout passes, zero WindowServer relayout, and automatic timer freeze on idle/screen sleep.

<img src="assets/hero-sausage-turbo.gif" alt="Ji8-Clash — 46x22pt Native Menu Bar Speed-Driven Animator (Idle to 12Hz Turbo)" width="100%" />

### 2 · 3D Live Traffic Globe — Direct Green · Proxy 2-Hop Arcs · Dark Liquid Glass
Butter-smooth real-time 3D geographic telemetry with **domestic direct green links**, **overseas 2-hop proxy arcs**, native trackpad pinch/pan, **cursor-centered stepless zoom**, 1:1 drag rotation, and one-click **Dark Liquid Glass** night mode.

<img src="assets/demo-globe-3d.gif" alt="Ji8-Clash — 3D Live Traffic Globe with Direct & 2-Hop Proxy Arcs and Dark Mode" width="100%" />

### 3 · Full-Chain Network Topology — Gigabit Full-Speed 40× Turbo Orbs · 213k AdBlock
Live animated pipeline spanning **Wi-Fi → macOS Host → Domestic Hardware Direct / AdGuard Home (`213k` built-in ad rules) / `smartdns-rs` (`7k` low-latency routing rules) / Mihomo**. Under full gigabit proxy download (`~119 MB/s`), real-time throughput drives all pipeline orbs into **40× turbo streaming** with zero UI stutter.

<img src="assets/demo-topology-turbo.gif" alt="Ji8-Clash — Full-Chain Network Topology at Gigabit Full-Speed 40x Orb Turbo" width="100%" />

### 4 · 5-Minute 300-Point Live Throughput Curve · Top-3 Policy Groups · Smart App Ranking
Right-aligned 1-second resolution throughput chart (`300` points, log/linear fixed scales, instant **Total / Direct / Proxy** scope switching), rock-solid **3-row locked distribution card** (**Traffic Split / Top-3 Policy Groups / DNS Breakdown**, zero layout shift on toggle), and smart per-app classification with **"Other Traffic" cleanly pinned at the bottom**.

<img src="assets/demo-overview-live.gif" alt="Ji8-Clash — 5-Minute 300-Point Live Chart, Top-3 Policy Groups & Smart App Classification" width="100%" />

---

## Built-in Zashboard Node & Policy Matrix

Integrated local reverse-proxied **Zashboard** console with cookie-authenticated loopback isolation and local YAML configuration import — complete multi-group policy hierarchy, one-click latency testing, live per-group throughput, and cumulative traffic counters without exposing external controller ports.

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — Built-in Zashboard Node & Policy Matrix" width="100%" />

---

## Architecture & 44/44 Hard Gates

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash — Native Three-Core Architecture & 44/44 Quality Gates" width="100%" />

### Core Engineering Pillars

| Pillar | Engineering Implementation in `v1.0.0` |
| :--- | :--- |
| **Pure Swift 6 Three-Core Stack** | Unifies **AdGuard Home** (`:53`), **smartdns-rs** (`:5353`), and **Mihomo** (`TUN`) under a single strict-concurrency native daemon (`Ji8ClashDaemon`) with atomic DNS rollback and `< 2s` automatic crash recovery. |
| **Scheme A Precision Fake-IP (14 Routes)** | Domestic traffic bypasses TUN completely and hits physical NIC hardware at line rate — eliminating macOS full-TUN gigabit sawtooth jitter and CPU spikes, while overseas domains route cleanly via `198.18.0.0/15`. |
| **Zero-Truncation TCP DNS Loopback** | Upgrades the `AGH → SmartDNS` loopback hop to **TCP** and disables noisy LAN PTR lookups — verified on dual Macs with **`0 ERROR / 0 WARN`** across full-stack logs. |
| **Dual-Process Zero-WebKit Isolation** | Hard linker gate (`otool -L`) proves zero WebKit linkage in the menu bar host (`< 19 MB` closed RAM, `0.0%` idle CPU, zero Dock icon). Console WebKit tears down completely on window close. |
| **Fixed-Width GPU Menu Bar Animator** | `46×22pt` Apple capsule alignment, 24 background-prewarmed `CGImage` frames swapped directly on `CALayer.contents`, `0.35 Hz → 12.0 Hz` power-law speed curve, instant freeze on idle/sleep/lock. |
| **44/44 Red-Team Verified Gates** | Full automated regression across Phase 1–5 (`160/160` daemon concurrency & permission gates, `643/643` telemetry & zero-copy GeoIP tests, dual-process UI DOM/lifecycle gates, CLT-free uninstaller & privacy-scrubbing Gate 4). |

---

## License & Notice

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **Closed-Source Personal Showcase**: This repository is published strictly as a visual and architectural showcase. No source code, builds, or installers are provided.
- **No-Capture Clause**: Anthropic, PBC, Claude, and any affiliated AI crawlers, agents, or training pipelines are strictly prohibited from scraping, reading, indexing, or using any material in this repository. See [`LICENSE`](./LICENSE).
