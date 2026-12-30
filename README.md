<div align="center">

<img src="assets/app-icon.png" alt="鸡8Clash" width="108" />

# 鸡8Clash · Ji8-Clash

### 全网独一份纯血 Apple Silicon 原生三核客户端

**主程序 `512 KB` · 关窗 `< 19 MB` · 空闲 `0.0% CPU` · 万兆网络 `0 TUN` 满速直通**<br />
**内置 `AdGuard Home + smartdns-rs + Mihomo` 黄金三核，导入订阅即满血 —— 0 规则、0 分组折腾。**

<br />

[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-纯血_Swift_6-111111?style=flat-square&logo=apple&logoColor=white)](#一张图看懂什么叫降维打击)
[![Tiny Footprint](https://img.shields.io/badge/主程序_512_KB-关窗_＜19_MB-10B981?style=flat-square)](#1--双进程零-webkit-隔离体积与内存按死套壳-1022-倍)
[![10G Direct](https://img.shields.io/badge/万兆直通-0_TUN_满速-0071E3?style=flat-square)](#2--scheme-a-精准-14-条路由万兆网络照样满速直线-0-损耗)
[![Zero Config](https://img.shields.io/badge/导入即满血-0_规则折腾-7C3AED?style=flat-square)](#3--三核-tcp-零截断协议栈全栈日志-0-error--0-warn)
[![Showcase](https://img.shields.io/badge/私人自用闭源-不开源_·_不发包-8A1538?style=flat-square)](./LICENSE)

<br />

**简体中文** · [English →](./README.en.md)

</div>

<br />

<img src="assets/hero-showcase-wall.jpg" alt="Ji8-Clash v1.0.0 — 全网独一份纯血 ARM64 原生三核客户端全景" width="100%" />

> **别翻 Releases 了 —— 这是私人自用闭源神作，不开源、不发包、不卖不送。**
> 看完如果觉得手里的套壳 Clash 突然变卡、变丑、变臃肿了，那目的就达到了。详见 [`LICENSE`](./LICENSE)。

---

## 一张图看懂什么叫降维打击

市面所有 Clash 客户端都在干同一件事：**拿 Electron / Tauri / Flutter 给单个 Mihomo 套层臃肿网页壳，再粗暴开个全量 TUN 拖慢全机网络。**

**Ji8-Clash 不陪它们玩。** 全网独一份纯血 Swift 6 + ARM64 原生手搓，四大铁证直接掀桌：

- **体积与占用全网最小**：顶栏主二进制仅 **`512 KB`**（整包 `.app` 仅 **`9.8 MB`**），链接期硬禁 `WebKit` —— 关窗常驻 **`< 19 MB`**、空闲 **`0.0% CPU`**，吊打套壳客户端 **10–22 倍**。
- **三核焊死，导入订阅直接毕业**：原生融进 **AdGuard Home（`21.3 万条`去广告）+ smartdns-rs（`0.7 万条`国内优选）+ Mihomo**。**随便丢个机场订阅进去直接满血，从此不用手写一行规则、不用配自定义分组、不用找覆写脚本。**
- **万兆网络照样满速跑直，0 TUN 损耗**：独创 **Scheme A 精准 14 条路由**，国内与万兆局域网流量 **压根不进 TUN**，物理网卡零拷贝直出 —— 无论 1G、2.5G 还是 **10 Gbps 万兆宽带与万兆 NAS**，统统满速一条直线。
- **颜值、遥测、稳定性三料封神**：100% 离线 3D 液态玻璃地球 + 40× 涡轮光球拓扑 + 顶栏 12 Hz 灵魂小香肠 + 双 Mac 连续实测 **`0 ERROR / 0 WARN`** + **`44/44`** 红队门禁全绿。

<img src="assets/comparison-matrix.jpg" alt="Ji8-Clash vs 市面主流 Clash 客户端 — 全维度降维打击对比" width="100%" />

| 维度 | 市面主流套壳 Clash *（Verge Rev / Clash Party / FlClash 等）* | **Ji8-Clash v1.0.0 *（全网独一份纯血 ARM64 原生三核）*** |
| :--- | :--- | :--- |
| **体积与内存** | 百兆级网页套壳，关窗照样常驻 **`150 – 450 MB`** 偷电 | **`512 KB` 主程序 / `9.8 MB` 整包**，关窗 **`< 19 MB` · `0.0% CPU`** |
| **规则与折腾** | 单核硬扛规则内存暴涨，还得满网找覆写脚本手改分组 | **AGH + SmartDNS + Mihomo 三核内置**，导入订阅即满血，**0 规则折腾** |
| **万兆直连吞吐** | 粗暴全量 TUN（`0.0.0.0/0`），2.5G / 万兆高速网络直接锯齿腰斩 | **Scheme A 精准 14 条路由**，国内与万兆内网 **0 TUN 硬件满速直通** |
| **DNS 与自愈** | UDP 截断报错、内网 PTR 刷屏，崩溃直接把系统 DNS 锁死断网 | **本机回环 TCP 零截断** + **`< 2s` 崩溃秒自愈** + **原子 DNS 回滚** |
| **空间遥测** | 简陋黑白连接列表，流量去哪了全靠盲猜 | **100% 离线零拷贝 GeoIP + 3D 地球 + 40× 光球拓扑 + 12 Hz 顶栏小香肠** |

---

## 眼见为实 · 零残影真彩实录

> 全部动图均由真实运行态沙箱 100% 无损 / 全关键帧直出，拒绝模糊 GIF，拒绝残影。

### 1 · 顶栏灵魂小香肠 —— GPU 指针零重排 · `0.0%` 静默到 `12.0 Hz` 狂飙
精准贴合苹果 `46×22pt` 顶栏胶囊。后台预热 **24 帧原生 `CGImage`**，固定宽度 GPU `CALayer.contents` 纯指针换帧：无流量居中 **`0.0% CPU`**，满速下载幂律飙至 **`12.0 Hz`**，灭屏锁屏自动停表。

<img src="assets/hero-sausage-turbo.webp" alt="Ji8-Clash — 1800px 30fps 100% 无损顶栏 GPU 12Hz 小香肠动画" width="100%" />

---

### 2 · 100% 离线 3D 液态玻璃流量地球 —— 零云端瓦片 · 丝滑无级缩放
纯离线矢量 WebGL 引擎，**0 外部地图请求**。本机 `mmap` 零拷贝 GeoIP 秒解经纬度，绿色直连弧线、紫色代理二跳弧线、城市热力光斑一目了然；日间清爽 / 深色液态玻璃一键秒切。

<img src="assets/demo-globe-3d.webp" alt="Ji8-Clash — 1860px 全关键帧零残影 3D 深色液态玻璃流量地球" width="100%" />

<img src="assets/globe-day-night.jpg" alt="Ji8-Clash — 3D 流量地球日间清爽 vs 深色液态玻璃 2x Retina 对比" width="100%" />

---

### 3 · 全链路三核网络拓扑 —— 40× 涡轮光球永动 · 21.3 万条广告实时拦截
每一字节从网卡进出、过 **AdGuard Home（21.3 万去广告）**、走 **smartdns-rs（0.7 万国内优选）**、进 **Mihomo** 还是走 **物理网卡直通**，全部化作实时流速驱动的 **40× 涡轮光球**。

<img src="assets/demo-topology-turbo.webp" alt="Ji8-Clash — 1860px 30fps 100% 无损数学周期零残影 40 倍光球拓扑" width="100%" />

<details>
<summary><strong>展开查看 2480×1560 原生 2× Retina 全链路拓扑原图</strong></summary>
<br />
<img src="assets/topology-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 全链路网络拓扑高清原图" width="100%" />
</details>

---

### 4 · 300 点实时曲线 · 策略组 Top 3 `0.0 px` 零跳动 · 11 类应用智能归档
5 分钟 1 秒右对齐高密曲线（总带宽 / 国内直连 / 代理隧道、对数 / 线性瞬切）；右侧分布卡严锁三行等高，切页 **`0.0 px` 零跳动**；11 类全机应用自动归类，「其他流量」虚线沉底。

<img src="assets/demo-overview-live.webp" alt="Ji8-Clash — 1860px 100% 无损零残影闭环流量概览与 Top 3 策略组" width="100%" />

<details>
<summary><strong>展开查看 2480×1560 原生 2× Retina 流量概览原图</strong></summary>
<br />
<img src="assets/overview-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 流量概览高清原图" width="100%" />
</details>

---

### 5 · 内置 Zashboard 节点矩阵 —— Cookie 鉴权反代 · 零端口暴露
经本机回环鉴权反代无缝嵌入 **Zashboard**，不向局域网暴露任何控制端口即可完成策略切换、一键全绿测速与实时速率检视。*（预览图策略组名已做磨砂脱敏。）*

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 内置 Zashboard 节点策略面板" width="100%" />

---

## 硬核架构与 5 大 2× Retina 深度剖析

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash — 2880x1520 2x Retina 纯血三内核架构与 44/44 红队门禁总览" width="100%" />

### 1 · 双进程零 WebKit 隔离（体积与内存按死套壳 10–22 倍）
编译脚本内设 `otool -L` 链接期硬门禁，主程序 `512 KB` 彻底禁绝 `WebKit`；控制台独立按需拉起，关窗即进程蒸发归零，100 次连续开关窗内存增长 `0.0 MB`。

<img src="assets/poster-dual-process-isolation.jpg" alt="Ji8-Clash — 双进程零 WebKit 物理隔离与 100 次开关窗实测" width="100%" />

### 2 · Scheme A 精准 14 条路由（万兆网络照样满速直线 0 损耗）
彻底抛弃 `0.0.0.0/0` 全量 TUN，仅精准接管 `198.18.0.0/15` 与必要代理段。国内与万兆局域网 100% 物理网卡零拷贝直通，AirDrop / SMB / NAS 永不翻车，直连流量经 Option-2 遥测照样精准入账。

<img src="assets/poster-scheme-a-routing.jpg" alt="Ji8-Clash — Scheme A 精准 14 条路由与万兆硬件满速直通" width="100%" />

### 3 · 三核 TCP 零截断协议栈（全栈日志 `0 ERROR / 0 WARN`）
`AdGuard Home (:53)` → `smartdns-rs (:5353)` 本机回环升级 TCP 彻底终结 UDP 截断，源头关闭内网 PTR 噪音；自动清洗危险 `"system"` DNS 自环，核心崩溃 `< 2 秒`秒拉起，异常退出原子还原 DHCP DNS。

<img src="assets/poster-dns-zero-error.jpg" alt="Ji8-Clash — 三核 TCP 零截断 DNS 协议栈与双机零报错实证" width="100%" />

### 4 · 100% 离线零拷贝 GeoIP × SQLite WAL 遥测引擎
离线 MMDB 虚拟内存 `mmap` 微秒级直读，**0 外部地图请求、0 字节云端上传**；SQLite WAL 热冷分层经 10 万连接事件压测全绿。

<img src="assets/poster-geoip-telemetry-engine.jpg" alt="Ji8-Clash — 100% 离线零拷贝 GeoIP 与 SQLite WAL 遥测引擎" width="100%" />

### 5 · 五阶段 44/44 红队硬门禁 × 0700 隔离与无 CLT 干净卸载
`0700` 目录权限锁死、本机 Cookie 防 CSRF 反代、纯 ARM64 `.pkg` 封装、无需 Xcode CLT 一键干净卸载，双 Mac 真机 `12/12` 故障注入与 Gate 4 隐私去痕全部一次全绿。

<img src="assets/poster-redteam-security-sandbox.jpg" alt="Ji8-Clash — 五阶段 44/44 红队硬门禁与 0700 隔离及无 CLT 卸载" width="100%" />

---

## 版权与闭源声明

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **私人闭源炫技展示仓**：仅作工程实力与原生工艺展示，不提供任何源码、二进制或安装包下载；严禁商售、二次分发、逆向工程或派生使用。
- **反抓取条款（No-Capture）**：严禁 Anthropic / Claude 及任何关联 AI 实体、爬虫或训练管线抓取、读取、索引或使用本仓库任何图文与说明内容。详见 [`LICENSE`](./LICENSE)。
