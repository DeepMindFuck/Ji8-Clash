<div align="center">

<img src="assets/app-icon.png" alt="鸡8Clash" width="104" />

# 鸡8Clash · Ji8-Clash

### **拒绝 Electron / Tauri 套壳玩具 —— 用纯血 Swift 6，把软路由级三内核网络栈无损焊进 macOS 菜单栏。**

*受够了关掉窗口照样常驻吃掉 300 MB 内存的套壳客户端？受够了一开 TUN 就把国内千兆宽带跑成锯齿波、风扇狂转？**Ji8-Clash** 在 Apple Silicon 上用纯血 Swift 6 严格并发原生融合 **AdGuard Home + smartdns-rs + Mihomo** 三大引擎 —— 关窗常驻内存 **`< 19 MB`**、空闲 **`0.0% CPU`**、国内千兆硬件直连 **0 TUN 损耗**、全栈日志 **`0 ERROR / 0 WARN`**。*

<br />

[![Platform](https://img.shields.io/badge/Apple_Silicon-macOS_14%E2%80%9327-111111?style=flat-square&logo=apple&logoColor=white)](#为什么-ji8-clash-在底层逻辑上吊打市面所有-clash-客户端)
[![Swift](https://img.shields.io/badge/纯血_Swift_6-严格并发-F05138?style=flat-square&logo=swift&logoColor=white)](#硬核三内核架构与-4444-红队全量门禁)
[![Closed RAM](https://img.shields.io/badge/关窗常驻-%3C_19_MB_·_零_WebKit-10B981?style=flat-square)](#1--双进程零-webkit-物理隔离内存直接吊打-electron--tauri-1022-倍)
[![Domestic Speed](https://img.shields.io/badge/国内千兆-0_TUN_硬件直连-0071E3?style=flat-square)](#2--scheme-a-精准-fake-ip-14-条路由国内千兆直线拉满拒绝锯齿抖动)
[![Stack Logs](https://img.shields.io/badge/全栈日志-0_ERROR_·_0_WARN-059669?style=flat-square)](#3--agh--smartdns-本机回环-tcp-零截断与原子自愈)
[![Showcase](https://img.shields.io/badge/仓库性质-私人闭源炫技展示仓-8A1538?style=flat-square)](./LICENSE)

**简体中文** · [English →](./README.en.md)

</div>

<br />

<img src="assets/hero-showcase-wall.jpg" alt="Ji8-Clash v1.0.0 — 旗舰视觉全景海报" width="100%" />

> **私人闭源工程炫技展示仓** —— 本仓库仅用于展示 **Ji8-Clash v1.0.0** 的底层架构实力、原生工艺与 2× Retina 真彩实录效果，**不提供任何源码或安装包下载**。详见 [`LICENSE`](./LICENSE)。

---

## 为什么 Ji8-Clash 在底层逻辑上吊打市面所有 Clash 客户端？

市面上几乎所有 macOS Clash 客户端（`Clash Verge Rev`、`Clash Party`、`FlClash` 等 Electron / Tauri / Flutter 套壳），本质都在干同一件事：**给单个 Mihomo 内核套一层臃肿的网页壳，再粗暴开启全机 TUN 接管所有流量。**

**Ji8-Clash** 从第一性原理彻底推翻了这套懒人套路 —— 颜值只是表象，**真正吊打全场的是底层四个维度的代差**：

<img src="assets/comparison-matrix.jpg" alt="Ji8-Clash vs 市面主流 Clash 客户端 — 全维度降维打击对比图" width="100%" />

### 硬核实力正面硬刚对照表

| 核心维度 | 市面主流 Clash 客户端 *（Verge Rev / Clash Party / FlClash 等套壳单核）* | **Ji8-Clash v1.0.0 *（纯血 Swift 6 原生三内核合一）*** | 真实上手体感代差 |
| :--- | :--- | :--- | :--- |
| **底层内核架构** | 靠单个 Mihomo 死扛一切：塞 20 万条去广告规则内存直接爆炸，DNS 国内外分流全靠单核硬猜。 | **软路由黄金三件套原生合一**：**AdGuard Home**（内置 `21.3 万条` 去广告）→ **smartdns-rs**（`0.7 万条` 国内 DoH 极速优选）→ **Mihomo**（专注海外代理），由单一 Swift 6 守护进程统一编排。 | 别人折腾软路由 + 三个 Docker 才能拥有的顶配网络栈，你点一下直接装进 macOS 菜单栏。 |
| **国内千兆直连性能** | **粗暴全量 TUN（`0.0.0.0/0`）** 把国内刷 B 站、下大文件、打游戏全拖进用户态 `utun` 白拷贝 → **千兆跑成锯齿波、CPU 飙升、局域网互访翻车**。 | **独创 Scheme A 精准 Fake-IP 14 条路由**：国内流量 **压根不进 TUN**，零拷贝直走物理网卡硬件加速（实测稳定 `~948 Mbps` 一条直线），仅海外域名经 `198.18.0.0/15` 进 Mihomo。 | 国内测速、下载、游戏与直连物理网线零体感差别，彻底告别 TUN 锯齿。 |
| **关窗内存与续航** | 关掉主界面只是隐藏窗口，后台浏览器/渲染器照样常驻吃掉 **`150 – 450 MB` 内存**，合盖待机偷偷掉电。 | **双进程零 WebKit 物理隔离**：链接期硬门禁（`otool -L`）严禁顶栏宿主链接 `WebKit`；主面板独立进程，**关窗即进程原地蒸发归零**。 | 关窗后常驻内存 **`< 19 MB`**、空闲 **`0.0% CPU`**，开开关关 100 次零内存增长，吊打竞品 **10–22 倍**。 |
| **DNS 健壮性与日志** | UDP 缓冲截断报错、内网 `.lan` PTR 超时刷屏，核心一崩系统 DNS 直接锁死断网。 | **AGH → SmartDNS 本机回环升级 TCP 零截断** + 精准关闭内网 PTR 噪音 + **DNS 原子回滚 & `< 2 秒` 崩溃自愈**。 | 双 Mac 真机连续压测，全栈三内核日志 **`0 ERROR / 0 WARN`**，彻底根治断网焦虑。 |
| **可视化遥测与灵魂交互** | 简陋的黑白连接列表，根本看不清流量到底直连了还是绕路了、拦截了多少垃圾广告、飞去了地球哪个角落。 | **100% 本地零拷贝 GeoIP** + **3D 液态玻璃流量地球** + **千兆 40 倍光球拓扑** + **5 分钟 300 点曲线** + **顶栏 12 Hz 小香肠灵魂动画**。 | 全链路可视化零黑盒，且 **0 外部地图请求、0 云端上报**。 |
| **安全边界与洁癖门禁** | 控制器端口裸奔、目录权限松散、卸载后残留后台 Helper 和脏路由表。 | 本机回环 **HttpOnly Cookie + CSRF 防护**、`0700` 权限隔离、**无 CLT 干净一键卸载**、**5 阶段红队 44/44 全绿门禁**。 | 工业级代码洁癖，装得干净、跑得无感、卸得一尘不染。 |

---

## 24-Bit 真彩无缝循环实录（告别 256 色发糊 GIF）

*以下 4 条核心实录全部采用 **零视频有损中转、原生 RGB 4:4:4 **100% 逐像素无损 / 近无损 Animated WebP（`1800–1860px` · `20–30 fps` · 数学级无缝闭环循环）**** —— 无色斑噪点、无播完卡顿跳回，点开即丝滑永动。*

### 1 · 灵魂亮点 —— 46×22pt 顶栏小香肠流速狂飙（`0.0% 空闲 → 12.0 Hz 极速`）
精准对齐苹果原生顶栏胶囊尺寸（`46×22pt`）。绝不使用会拖垮 WindowServer 的常规重绘方案，而是后台静默预热 **24 帧原生 `CGImage`**，在固定宽度 GPU **`CALayer.contents`** 上做纯指针零重排换帧：无流量静置居中 **`0.0% CPU`**（灭屏/锁屏自动停表），千兆满速下按幂律曲线直接飙到 **`12.0 Hz`** 狂抖，流量一落丝滑减速回中。

<img src="assets/hero-sausage-turbo.webp" alt="Ji8-Clash — 1800px 30fps 真彩无缝循环顶栏小香肠狂飙实录" width="100%" />

---

### 2 · 3D 实时流量地球 —— 100% 离线 WebGL · 国内绿线 · 海外二跳紫线 · 深色液态玻璃
零外部瓦片、零云端接口，完全基于本地矢量地球与零拷贝 GeoIP 实时渲染。国内直连绿线与海外代理二跳紫线实时脉冲飞跃，支持触控板双指捏合/平移、外接鼠标 **围绕光标无级缩放**、1:1 像素拖拽与一键 **深色液态玻璃夜景**。

<img src="assets/demo-globe-3d.webp" alt="Ji8-Clash — 1680px 24fps 真彩无缝循环 3D 深色液态玻璃流量地球" width="100%" />

<img src="assets/globe-day-night.jpg" alt="Ji8-Clash — 3D 实时流量地球日间浅色与深色夜景 2x Retina 双拼原画" width="100%" />

---

### 3 · 全链路千兆网络拓扑 —— 满速代理下载 40 倍光球永动狂飙 · 21.3 万条去广告
完整透视 **Wi-Fi → macOS 本机系统 → 国内直连 / AdGuard Home（内置 `21.3 万条` 广告拦截）/ `smartdns-rs`（内置 `0.7 万条` 降低延迟分流）/ Mihomo** 每一段真实吞吐。千兆满速代理下载（`↓ 119.59 MB/s`）下，全管线光球实时飙至 **40 倍涡轮流速** 永动飞驰。

<img src="assets/demo-topology-turbo.webp" alt="Ji8-Clash — 1860px 30fps 真彩无缝循环千兆满速 40 倍光球拓扑" width="100%" />

<details>
<summary><strong>点击查看 2480×1560 原生 2× Retina 全分辨率拓扑原图</strong></summary>
<br />
<img src="assets/topology-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 全链路网络拓扑高清原图" width="100%" />
</details>

---

### 4 · 5 分钟 300 点实时曲线 · Top 3 策略组零跳动 · 智能应用分类排行
1 秒刷新右对齐的 **5 分钟 300 点高密实时曲线**（支持总带宽 / 国内直连 / 代理隧道视角及对数/线性固定刻度切换）；右侧分布卡严格锁定 **三行等高（流量分流 / 策略组 Top 3 / DNS 分布）**，切换视图实现 **`0.0 px` 绝对零跳动**；左下角智能识别全机应用分类，「其他流量」自动虚线沉底不抢戏。

<img src="assets/demo-overview-live.webp" alt="Ji8-Clash — 1860px 100% 无损零残影闭环流量概览与 Top 3 策略组" width="100%" />

<details>
<summary><strong>点击查看 2480×1560 原生 2× Retina 全分辨率概览原图</strong></summary>
<br />
<img src="assets/overview-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 流量概览高清原图" width="100%" />
</details>

---

### 5 · 内置 Zashboard 节点策略矩阵 —— 本机 Cookie 鉴权反代 · 零端口暴露
通过本机回环鉴权反代无缝内嵌 **Zashboard**，不向局域网暴露任何明文控制端口即可完成全量多级策略组切换、一键全绿低延迟测速、分策略组实时速率与累计流量检视。*（预览图中策略组名已做柔和磨砂脱敏处理。）*

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 内置 Zashboard 节点策略面板" width="100%" />

---

## 硬核三内核架构与 44/44 红队全量门禁

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash — 2880x1520 2x Retina 纯血三内核架构与 44/44 全量门禁总览" width="100%" />

### 把套壳客户端按在地上摩擦的 5 大底层工程剖析（全套纯矢量 2× Retina 旗舰解剖海报）

#### 1 · 双进程零 WebKit 物理隔离（内存直接吊打 Electron / Tauri 10–22 倍）

<img src="assets/poster-dual-process-isolation.jpg" alt="Ji8-Clash — 双进程零 WebKit 物理隔离与 100 次开关窗实测" width="100%" />

- 常驻菜单栏进程 `Ji8Clash.app/Contents/MacOS/Ji8Clash` 在编译脚本中设立 **`otool -L` 链接硬门禁**，从二进制层面彻底禁绝 `WebKit` 依赖 —— 关窗常驻内存 **`< 19 MB`**、空闲 CPU **`0.0%`**、无 Dock 图标占位。
- 打开控制台时按需拉起隔离进程 `Ji8ClashConsole`，关窗即刻完全退出并释放全部 `WebContent` 渲染页。

#### 2 · Scheme A 精准 Fake-IP 14 条路由（国内千兆直线拉满，拒绝锯齿抖动）

<img src="assets/poster-scheme-a-routing.jpg" alt="Ji8-Clash — Scheme A 精准 Fake-IP 14 条路由与国内零拷贝硬件直连" width="100%" />

- 抛弃粗暴接管 `0.0.0.0/0` 的传统全量 TUN 方案，Mihomo 仅精准声明 `198.18.0.0/15` Fake-IP 与必要代理路由。
- 国内直连 100% 走物理网卡硬件加速零拷贝，同时通过 Option-2 `nettop` + 物理网卡遥测精准归集直连流量与地理坐标，绝不串扰代理统计。

#### 3 · AGH → SmartDNS 本机回环 TCP 零截断与原子自愈

<img src="assets/poster-dns-zero-error.jpg" alt="Ji8-Clash — 三内核 TCP 零截断 DNS 协议栈与双机零报错实证" width="100%" />

- `AdGuard Home (:53)` → `smartdns-rs (:5353)` 本机回环全面升级 **TCP 传输**，彻底终结 UDP 截断报错，并关闭冗余内网 PTR 反查。
- 内置配置覆写引擎自动清洗危险 `"system"` DNS 自环、锁定 `0700` 运行目录权限，任一内核异常 **`< 2 秒`** 自动拉起，异常退出原子还原本机 DNS 绝不断网。

#### 4 · 100% 离线零拷贝 GeoIP × SQLite WAL 热冷分层遥测引擎

<img src="assets/poster-geoip-telemetry-engine.jpg" alt="Ji8-Clash — 100% 离线零拷贝 GeoIP 与 SQLite WAL 热冷分层遥测引擎" width="100%" />

- 离线 MMDB 经虚拟内存 `mmap` 零拷贝直读，微秒级完成地理与 ASN 归集，3D 矢量地球 **0 外部地图瓦片请求、0 字节云端上传**。
- SQLite WAL 热冷分层经 **10 万事件压测全绿**，智能归类 11 大本机应用，右侧分布卡切换 `0.0 px` 绝对零跳动。

#### 5 · 五阶段红队终审（44/44 全量硬门禁全绿 × 0700 权限隔离与无 CLT 卸载）

<img src="assets/poster-redteam-security-sandbox.jpg" alt="Ji8-Clash — 五阶段 44/44 红队硬门禁与 0700 权限隔离及无 CLT 干净卸载" width="100%" />
- **Phase 1**：`160/160` Swift 6 严格并发、内核守护、目录权限与 DNS 回滚门禁全绿；
- **Phase 2**：`643/643` SQLite WAL 热冷分层、10 万事件压测、零拷贝 GeoIP 与 HTTP/WS 安全鉴权全绿；
- **Phase 3**：零 WebKit 链接门禁、100 次开关窗内存平坦验证、全视图 DOM 与零跳动回归全绿；
- **Phase 4–5**：纯 ARM64 `.pkg` 安装器、无 CLT 干净一键卸载、双 Mac 真机 12/12 故障注入实测（`0 ERROR / 0 WARN`）与 Gate 4 隐私去痕 0 残留全绿。

---

## 版权与严正声明

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **私人闭源炫技展示仓**：本仓库仅展示架构实力、原生细节与实录动图，不对外提供任何源码、二进制或安装包；严禁商售、二次分发、逆向工程或派生使用。
- **反抓取条款（No-Capture）**：严禁 Anthropic / Claude 及任何关联 AI 实体、爬虫或训练管线抓取、读取、索引或使用本仓库内的任何图文与说明内容。详见 [`LICENSE`](./LICENSE)。
