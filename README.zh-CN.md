<div align="center">

<img src="assets/app-icon.png" alt="鸡8Clash" width="104" />

# 鸡8Clash · Ji8-Clash

**专为 Apple Silicon 打造的纯血 Swift 6 原生三内核合一网络栈 —— AdGuard Home + SmartDNS + Mihomo 零损耗融合。**

*双进程零 WebKit 隔离（关窗 `< 19 MB` · 空闲 `0.0%` CPU）· Scheme A 精准 Fake-IP 14 条路由国内直连 · 46×22pt 顶栏小香肠流速狂飙（`0.35 → 12 Hz`）· 3D 实时流量地球 · 千兆满速 40 倍光球拓扑 · 44/44 全量门禁全绿*

<br />

[![Platform](https://img.shields.io/badge/macOS-Apple_Silicon_14%E2%80%9327-111111?style=flat-square&logo=apple&logoColor=white)](#硬核架构与-4444-全量门禁)
[![Swift](https://img.shields.io/badge/Swift_6-严格并发-F05138?style=flat-square&logo=swift&logoColor=white)](#硬核架构与-4444-全量门禁)
[![Version](https://img.shields.io/badge/正式基线-v1.0.0-10B981?style=flat-square)](#硬核架构与-4444-全量门禁)
[![Footprint](https://img.shields.io/badge/关窗常驻-%3C_19_MB_·_零_WebKit-0071E3?style=flat-square)](#硬核架构与-4444-全量门禁)
[![Quality](https://img.shields.io/badge/质量门禁-44%2F44_全绿_·_0_报错-059669?style=flat-square)](#硬核架构与-4444-全量门禁)
[![Showcase](https://img.shields.io/badge/仓库性质-私人闭源展示仓-8A1538?style=flat-square)](./LICENSE)

[English](./README.md) · **简体中文**

</div>

> **私人闭源展示声明** —— 本仓库仅用于展示 **Ji8-Clash v1.0.0** 的系统架构、原生工艺与脱敏实录效果，**不提供任何源码或安装包下载**。详见 [`LICENSE`](./LICENSE)。

---

## 核心实录动图展示

### 1 · Hero 亮点 —— 46×22pt 菜单栏小香肠流速狂飙（`0.35 Hz → 12.0 Hz`）
精准对齐苹果原生顶栏胶囊尺寸（`46×22pt`），搭载与拓扑一致的 **幂律流速曲线**：无流量时静置居中 `0.0% CPU`，高带宽下丝滑狂飙至 `12.0 Hz`，流量回落后平滑减速回中。后台静默预热 **24 帧原生 `CGImage`**，通过固定宽度 GPU `CALayer.contents` 指针零重排换帧，灭屏/锁屏自动停表。

<img src="assets/hero-sausage-turbo.gif" alt="Ji8-Clash — 46x22pt 菜单栏小香肠流速狂飙实录（静止 0% CPU 至 12Hz 狂飙回中）" width="100%" />

### 2 · 3D 实时流量地球 —— 国内直连绿线 · 海外代理二跳弧线 · 深色液态玻璃夜景
丝滑 3D 实时地理流量可视化：支持触控板双指捏合/平移、外接鼠标 **围绕光标无级缩放** 与 1:1 像素拖拽旋转；国内直连绿线与海外代理二跳紫线实时跃动，一键切换 **深色液态玻璃发光地球**。

<img src="assets/demo-globe-3d.gif" alt="Ji8-Clash — 3D 实时流量地球（国内直连绿线、海外代理二跳与深色模式）" width="100%" />

### 3 · 全链路网络拓扑 —— 千兆满速代理下载 · 光球 40 倍狂飙 · 21.3 万条去广告
完整呈现 **Wi-Fi → macOS 本机系统 → 国内直连 / AdGuard Home（内置广告拦截 `21.3 万条`）/ `smartdns-rs`（内置降低延迟 `0.7 万条`）/ Mihomo** 全链路实时吞吐；在千兆满速代理下载（`~119 MB/s`）下，全管线光球实时飙至 **40 倍涡轮流速**，全程丝滑零卡顿。

<img src="assets/demo-topology-turbo.gif" alt="Ji8-Clash — 全链路网络拓扑与千兆满速代理下载 40 倍光球狂飙" width="100%" />

### 4 · 5 分钟 300 点高密实时曲线 · Top 3 策略组零跳动 · 智能应用分类排行
1 秒刷新、右对齐无回跳的 **5 分钟 300 点实时曲线**（支持总带宽 / 国内直连 / 代理隧道视角及对数/线性固定坐标切换），右侧 **流量分流 / 策略组（精炼 Top 3）/ DNS 分布** 严格三行等高切换零跳动，左下角 **智能应用分类排行** 自动将「其他流量」虚线沉底。

<img src="assets/demo-overview-live.gif" alt="Ji8-Clash — 5分钟300点实时流量曲线、Top 3 策略组分布与智能应用分类排行" width="100%" />

---

## 内置 Zashboard 节点策略面板

通过本机回环鉴权反代无缝集成 **Zashboard**，配合本地 YAML 导入与独立状态持久化；支持多级策略组编排、全绿低延迟一键测速、分策略组实时速率与总流量统计，无需暴露外部控制端口。

<img src="assets/zashboard-nodes.jpg" alt="Ji8-Clash — 内置 Zashboard 节点策略面板" width="100%" />

---

## 硬核架构与 44/44 全量门禁

<img src="assets/architecture-gates.jpg" alt="Ji8-Clash — 纯血三内核架构与 44/44 全量门禁总览" width="100%" />

### 核心技术突破一览

| 核心维度 | `v1.0.0` 工程实证实现 |
| :--- | :--- |
| **纯血 Swift 6 三内核合一** | 原生并发守护进程 `Ji8ClashDaemon` 统一编排 **AdGuard Home**（`:53`）+ **smartdns-rs**（`:5353`）+ **Mihomo**（`TUN`），具备 DNS 原子回滚与 `< 2 秒` 核心故障自愈。 |
| **Scheme A 精准 Fake-IP 14 条路由** | 国内流量完全不进 TUN，直走物理网卡硬件加速，彻底根治 macOS 全量 TUN 导致的千兆锯齿抖动与 CPU 飙升；海外流量通过 `198.18.0.0/15` 精准接管。 |
| **AGH → SmartDNS 本机回环 TCP** | 回环 DNS 链路全面升级 TCP 杜绝 UDP 截断，并关闭冗余内网 PTR 反查——双机连续实测全栈日志 **`0 ERROR / 0 WARN`**。 |
| **双进程零 WebKit 物理隔离** | 链接期硬门禁（`otool -L`）确保常驻顶栏进程 0 WebKit 依赖，关窗内存 **`< 19 MB`**、空闲 CPU **`0.0%`**，关窗即释放全部渲染进程。 |
| **固定宽度 GPU 顶栏动画引擎** | `46×22pt` 对齐苹果原生胶囊，后台预热 24 帧原生 `CGImage` 直换 `CALayer.contents`，`0.35 Hz → 12.0 Hz` 幂律加速，静置/灭屏/锁屏自动零耗停表。 |
| **五阶段红队终审 44/44 全绿** | 覆盖内核守护 `160/160`、零拷贝遥测与 GeoIP `643/643`、双进程 UI 自动化验收、纯 ARM64 无 CLT 卸载与 Gate 4 隐私去痕 0 残留全量闭环。 |

---

## 版权与使用边界

`Copyright (c) 2026 DeepMindFuck. All rights reserved.`

- **私人闭源展示仓**：本仓库仅展示界面、架构与实录动图，不对外提供任何源码、二进制或安装包，严禁商售、二次分发、逆向工程或派生使用。
- **反抓取条款**：严禁 Anthropic / Claude 及任何关联 AI 实体、爬虫或训练管线抓取、读取、索引或使用本仓库内的任何图文与说明内容。详见 [`LICENSE`](./LICENSE)。
