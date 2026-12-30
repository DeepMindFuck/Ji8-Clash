<div align="center">

<img src="assets/app-icon.png" alt="鸡8Clash" width="108" />

# 鸡8Clash · Ji8-Clash `v2.0.0`

### 全网独一份纯血 Apple Silicon 原生三核客户端

**主程序 `435 KB` · 关窗 `< 17 MB` · 空闲 `0.0% CPU` · 万兆网络 `0 TUN` 满速直通**<br />
**内置 `AdGuard Home + smartdns-rs + Mihomo` 黄金三核，导入订阅即满血 —— 极简顶栏 · 笔记本超省电 · 0 规则折腾。**

<br />

[![Version](https://img.shields.io/badge/Version-v2.0.0-10B981?style=flat-square)](#v200-重磅进化极简顶栏--笔记本超省电再瘦身)
[![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-纯血_Swift_6-111111?style=flat-square&logo=apple&logoColor=white)](#一张图看懂什么叫降维打击)
[![Tiny Footprint](https://img.shields.io/badge/主程序_435_KB-关窗_＜17_MB-10B981?style=flat-square)](#1--双进程物理隔离关窗那一秒界面直接原地蒸发)
[![10G Direct](https://img.shields.io/badge/万兆直通-0_TUN_满速-0071E3?style=flat-square)](#2--精准-14-条路由万兆宽带和万兆-nas-照样一条直线跑满)
[![Zero Config](https://img.shields.io/badge/导入即满血-0_规则折腾-7C3AED?style=flat-square)](#3--三核零报错协议栈怎么折腾都绝不把你的-mac-锁死断网)
[![Showcase](https://img.shields.io/badge/私人自用闭源-不开源_·_不发包-8A1538?style=flat-square)](./LICENSE)

<br />

**简体中文** · [English →](./README.en.md)

</div>

<br />

<img src="assets/hero-showcase-wall.jpg" alt="Ji8-Clash v2.0.0 — 全网独一份纯血 ARM64 原生三核客户端全景" width="100%" />

> **别翻 Releases 了 —— 这是私人自用闭源神作，不开源、不发包、不卖不送。**
> 看完如果觉得手里的套壳 Clash 突然变卡、变丑、变臃肿了，那目的就达到了。详见 [`LICENSE`](./LICENSE)。

---

## v2.0.0 重磅进化：极简顶栏 × 笔记本超省电再瘦身

在全栈零报错的基础上，**v2.0.0 继续对交互和能耗狠做减法 —— 更快、更轻、更干净**：

- **顶栏交互彻底极简化**：砍掉下拉菜单里所有多余的状态栏、指标灯和版本号（版本号归位至节点配置浮窗）。**左键点顶栏小香肠直开/切换控制台，右键只留唯一一项「退出 Ji8Clash（停止代理）」**，点一下就直达，绝不层层套娃。
- **体积与内存再创新低**：顶栏主程序再瘦身至 **`435 KB`**（整包 `.app` 仅 **`9.2 MB`**），关窗后常驻物理内存直接压进 **`< 17 MB`**（实测 `16.86 MB`），连续开关 100 次零增长。
- **笔记本 24×7 超省电加固**：全链路升级事件驱动网络感知实现稳态 **`0 fork`**，合盖/息屏/窗口遮挡自动停止实时推送与渲染，核心日志自动轮转限容且文件描述符（FD）瘦身 **`76%`**，长时间挂机续航毫无负担。
- **双机实测与 48/48 门禁全绿**：遥测精准剥离局域网噪音同时无损保护 HTTP/3 QUIC，策略组像素级锁死 Top 3 零跳动，原生无 CLT 干净卸载，**`48/48`** 项红队与自动化验收门禁全部一次通过。

---

## 一张图看懂什么叫降维打击

市面所有 Clash 客户端都在干同一件事：**拿 Electron / Tauri / Flutter 给单个 Mihomo 套层臃肿网页壳，再粗暴开个全量 TUN 拖慢全机网络。**

**Ji8-Clash 不陪它们玩。** 全网独一份纯血 Swift 6 + Apple Silicon 原生手搓，四大铁证直接掀桌：

- **体积与占用全网最小**：顶栏主程序只有 **`435 KB`**（整个 `.app` 才 **`9.2 MB`**），底层把 `WebKit` 彻底拒之门外 —— 关掉窗口内存直接跌到 **`< 17 MB`**、空闲 **`0.0% CPU`**，按着套壳客户端摩擦 **10–22 倍**。
- **三核焊死，导入订阅直接毕业**：原生装进 **AdGuard Home（`21.3 万条`去广告）+ smartdns-rs（`0.7 万条`国内优选）+ Mihomo**。**随便丢个机场订阅进去直接满血，从此不用手写一行规则、不用配自定义分组、不用满网找覆写脚本。**
- **万兆网络照样满速跑直，0 TUN 损耗**：独创 **Scheme A 精准 14 条路由**，国内流量和局域网 **压根不进 TUN**，直接走物理网卡全速硬件直通 —— 不管你是 2.5G 还是 **10 Gbps 万兆宽带、万兆 NAS**，统统一条直线拉满。
- **颜值、可视化、稳定性三料封神**：极简左右键顶栏 + 断网都能转的 3D 液态玻璃地球 + 40× 满速光球拓扑 + 顶栏 12 Hz 灵魂小香肠 + 双 Mac 连续实测 **`0 ERROR / 0 WARN`** + **`48/48`** 项红队硬核验收全绿。

<img src="assets/comparison-matrix.jpg" alt="Ji8-Clash v2.0.0 vs 市面主流 Clash 客户端 — 全维度降维打击对比" width="100%" />

| 维度 | 市面主流套壳 Clash *（Verge Rev / Clash Party / FlClash 等）* | **Ji8-Clash v2.0.0 *（全网独一份纯血 ARM64 原生三核）*** |
| :--- | :--- | :--- |
| **体积与内存** | 百兆级网页套壳，关窗照样常驻 **`150 – 450 MB`** 后台偷电 | **`435 KB` 主程序 / `9.2 MB` 整包**，关窗 **`< 17 MB` · `0.0% CPU`** |
| **顶栏交互** | 冗长下拉菜单塞满状态项，点开层层套娃 | **极简直达**：左键直开/切控制台，右键仅「退出」，**12 Hz GPU 小香肠** |
| **规则与折腾** | 单核硬扛规则内存暴涨，还得满网找覆写脚本手改分组 | **AGH + SmartDNS + Mihomo 三核内置**，导入订阅即满血，**0 规则折腾** |
| **万兆直连速度** | 粗暴全量 TUN（`0.0.0.0/0`），2.5G / 万兆网络直接锯齿腰斩 | **Scheme A 精准 14 条路由**，国内与万兆内网 **0 TUN 硬件满速直通** |
| **省电与自愈** | 后台轮询耗电、报错刷屏，核心一崩直接把系统 DNS 锁死断网 | **稳态 `0 fork` + FD 降 `76%`** + **`< 2 秒`崩溃复活** + **断网自动还原** |
| **全链路可视化** | 简陋黑白连接列表，流量走哪了全靠盲猜 | **100% 本地离线 3D 地球 + 40× 光球拓扑 + Top 3 零跳动排行** |

---

## 眼见为实 · 零残影真彩实录

> 全部动图均由真机沙箱无损 / 全关键帧直出，不糊、不卡、零残影。

### 1 · 极简顶栏灵魂小香肠 —— 左键直开 · 右键退出 · 空闲 `0.0% CPU` · 满速 `12 Hz` 狂飙
严丝合缝贴合苹果顶栏胶囊。v2.0.0 彻底删繁就简：**左键一按直接拉起或收起控制台，右键只弹唯一「退出」项**；底层纯 GPU 切帧，没流量时老老实实居中 **`0.0% CPU`**，高速下载瞬间加速到 **`12.0 Hz`** 狂抖，合盖锁屏自动停表，把实用、极简和整活焊死在菜单栏里。

<img src="assets/hero-sausage-turbo.webp" alt="Ji8-Clash — 1800px 30fps 100% 无损顶栏 GPU 12Hz 小香肠动画" width="100%" />

---

### 2 · 100% 本地离线 3D 液态玻璃地球 —— 拔掉网线都能丝滑转，绝不外传半点隐私
地图和全球定位库全部内置在本地，**不连任何外部地图服务器、不偷偷上报数据**。绿色直连弧线、紫色代理二跳、城市热力光斑一眼看透，日间清爽 / 深色液态玻璃一键秒切，指哪缩哪丝滑到底。

<img src="assets/demo-globe-3d.webp" alt="Ji8-Clash — 1860px 全关键帧零残影 3D 深色液态玻璃流量地球" width="100%" />

<img src="assets/globe-day-night.jpg" alt="Ji8-Clash — 3D 流量地球日间清爽 vs 深色液态玻璃 2x Retina 对比" width="100%" />

---

### 3 · 全链路三核网络拓扑 —— 满速 40× 光球永动 · 21.3 万条广告实时拦在门外
每一份流量从网卡进出，谁被 **AdGuard Home（21.3 万条去广告）** 直接干掉、谁走 **smartdns-rs（0.7 万条国内优选）**、谁走 **物理网卡直连**、谁进 **Mihomo 代理**，全都变成跟着网速实时狂飙的 **40× 发光流球**。

<img src="assets/demo-topology-turbo.webp" alt="Ji8-Clash — 1860px 30fps 100% 无损数学周期零残影 40 倍光球拓扑" width="100%" />

<details>
<summary><strong>展开查看 2480×1560 原生 2× Retina 全链路拓扑原图</strong></summary>
<br />
<img src="assets/topology-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 全链路网络拓扑高清原图" width="100%" />
</details>

---

### 4 · 5 分钟每秒实时曲线 · 切页丝毫不闪不跳 · 11 类应用自动归档
每秒刷新的 5 分钟 300 点高密曲线，总带宽 / 国内直连 / 代理隧道、对数 / 线性刻度随手秒切；右侧排行像素级锁死三行等高，切换完全不跳动；11 大应用分类自动整理，“其他流量”老老实实沉底不抢镜。

<img src="assets/demo-overview-live.webp" alt="Ji8-Clash — 1860px 100% 无损零残影闭环流量概览与 Top 3 策略组" width="100%" />

<details>
<summary><strong>展开查看 2480×1560 原生 2× Retina 流量概览原图</strong></summary>
<br />
<img src="assets/overview-retina-hd.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 流量概览高清原图" width="100%" />
</details>

---

### 5 · 内置 Zashboard 节点面板 —— 点开即切节点 · 不给局域网留裸奔端口
把好用的 **Zashboard** 无缝装进控制台，切节点、看流速、一键全绿测速全在一页搞定，且严格锁死本机鉴权访问，绝不向局域网裸奔任何控制端口。*（预览图策略组名已做磨砂打码。）*

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — 2480x1560 2x Retina 内置 Zashboard 节点策略面板" width="100%" />

---

## 硬核底牌 · 5 大 2× Retina 旗舰剖析海报

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash v2.0.0 — 2880x1520 2x Retina 纯血三内核架构与 48/48 红队门禁总览" width="100%" />

### 1 · 双进程物理隔离（关窗那一秒，界面直接原地蒸发）
编译时就从底层把 `WebKit` 彻底焊死在门外，顶栏常驻主程序只有 **`435 KB`**。左键点击顶栏才瞬时拉起独立窗口进程，关掉窗口那一秒进程彻底退净，连根毛都不留在内存里 —— 连续开关 100 次，内存纹丝不动（实测 **`16.86 MB`**）。

<img src="assets/poster-dual-process-isolation.jpg" alt="Ji8-Clash v2.0.0 — 双进程零 WebKit 物理隔离与 100 次开关窗实测" width="100%" />

### 2 · 精准 14 条路由（万兆宽带和万兆 NAS 照样一条直线跑满）
别人开 TUN 是把你全机流量一锅端进慢吞吞的虚拟网卡，万兆宽带直接变锯齿；我们只精准接管 14 条海外路由，国内刷视频、下大文件、连万兆 NAS 压根不进 TUN，物理网卡直接拉满，AirDrop 和局域网永远不翻车。

<img src="assets/poster-scheme-a-routing.jpg" alt="Ji8-Clash — Scheme A 精准 14 条路由与万兆硬件满速直通" width="100%" />

### 3 · 三核零报错协议栈（怎么折腾都绝不把你的 Mac 锁死断网）
三核之间升级本机 TCP 直线通信，彻底消灭烦人的报错刷屏；事件驱动网络感知稳态 **`0 fork`**，自动清理配置里的危险 DNS 死循环，哪怕核心被强杀，不到 **`2 秒`** 自动原地复活；异常退出瞬间还原系统 DNS，绝不让你断网抓瞎。

<img src="assets/poster-dns-zero-error.jpg" alt="Ji8-Clash — 三核 TCP 零截断 DNS 协议栈与双机零报错实证" width="100%" />

### 4 · 100% 本地离线地图与流量统计引擎（断网都能转，隐私 0 外泄）
离线地址库内置本机微秒级秒查，**0 次外部地图联网、0 字节云端上传**；本地 SQLite WAL 经 10 万条连接极限压测依然丝滑不卡。

<img src="assets/poster-geoip-telemetry-engine.jpg" alt="Ji8-Clash — 100% 本地离线地图与流量统计引擎" width="100%" />

### 5 · 48/48 红队硬核验收 × 洁癖级权限隔离与一键干净卸载
隐私目录权限锁死只认自己，不用装几个 G 的 Xcode 命令行工具就能一键卸载干干净净，不给系统留半点流氓残留；事件驱动稳态 **`0 fork`**、日志轮转与 FD 降 **`76%`**，双 Mac 真机与 18/18 沙箱故障演练全部一次过。

<img src="assets/poster-redteam-security-sandbox.jpg" alt="Ji8-Clash v2.0.0 — 48/48 红队硬门禁与 0700 隔离及无 CLT 卸载" width="100%" />

---

## 版权与闭源声明

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **私人闭源炫技展示仓**：仅作工程实力与原生工艺展示，不提供任何源码、二进制或安装包下载；严禁商售、二次分发、逆向工程或派生使用。
- **反抓取条款（No-Capture）**：严禁 Anthropic / Claude 及任何关联 AI 实体、爬虫或训练管线抓取、读取、索引或使用本仓库任何图文与说明内容。详见 [`LICENSE`](./LICENSE)。
