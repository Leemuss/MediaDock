<div align="center">

# MediaDock（媒体坞） · Telegram & X (Twitter) 多平台高速媒体工作台

**跨平台 Telegram 群组/频道 & X (Twitter) 视频、图片、相册高速下载与归档桌面客户端（Windows & macOS）**

*Fast Cross-Platform Telegram & X (Twitter) Video, Photo, Multi-Quality & Restricted Media Downloader*

[![Latest Release](https://img.shields.io/github/v/release/Leemuss/MediaDock?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=0071e3&style=for-the-badge)](https://github.com/Leemuss/MediaDock/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Leemuss/MediaDock/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=248a3d&style=for-the-badge)](https://github.com/Leemuss/MediaDock/releases)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(Apple%20Silicon%20%26%20Intel)-1d1d1f?style=for-the-badge)](https://leemuss.github.io/MediaDock/)
[![Official Website](https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%BD%91%E7%AB%99-MediaDock-2ca5e0?style=for-the-badge)](https://leemuss.github.io/MediaDock/)

[立即下载 v2.2.0](#-下载与安装) · [官方网站](https://leemuss.github.io/MediaDock/) · [核心亮点](#-为什么选择-mediadock媒体坞) · [免费与 Pro 套餐](#-免费版与-pro-权益对比) · [常见问题](#-常见问题-faq) · [English Overview](#-english-overview)

</div>

---

## 为什么选择 MediaDock（媒体坞）？

原生客户端下载大视频限速、缺少跨平台统一归档与画质选择。**MediaDock（媒体坞）** 打造原生级多平台桌面媒体工作台，一套软件轻松管理 **Telegram** 与 **X (Twitter)** 媒体资料：

- **NEW · X (Twitter) 多清晰度视频与高清原图下载**：直接粘贴 `x.com` / `twitter.com` / `t.co` 分享链接或文案，**公开推文免登录解析**全部可用 MP4 清晰度档位（1080p / 720p / 480p / 360p），**常规画质永久免费**、**最高清晰度尊享 Pro**；同时支持本地加密配置可选 X Cookie，解锁年龄受限 / NSFW / 需登录查看的推文。
- **Telegram MTProto 官方协议直连 · 1~12 线程分片加速**：多线程并发拉取大视频与原图，自动断点重试、并发队列去重、防重名冲突，彻底告别单线程龟速。
- **统一「媒体工作台」与跨平台「下载管理」**：工作台顶部一键切换 `Telegram` 与 `X (Twitter)`，下载管理支持跨平台聚合调度、平台筛选与按群组/作者目录自动归档，下载 X 视频无需登录 Telegram。
- **Telegram 群组可视化浏览、群聊与大文件上传**：支持按 **视频 / 图片 / 文件 / 音频** 筛选已加入群组与频道、整组相册打包、群聊收发消息与多工上传本地大文件；普通公开/私密群组**永久免费不限次**，「禁止保存 (`noforwards`)」受限内容支持 Pro 灵活解锁。
- **一键自动识别系统代理 & 本地密钥链加密**：内置 Clash / Clash Verge / v2rayN / Surge / 系统代理自动检测；Telegram 会话与可选 X Cookie 均通过 **Windows DPAPI / macOS Keychain** 加密保存在本机，绝不上传至任何服务器。
- **邀请好友双方各得 3 天 Pro 时长（可叠加）**：好友绑定你的邀请码并首单激活任意正式付费卡（¥5.9 起），双方自动各叠加获赠 **3 天 Pro 会员时长**，多邀多得上不封顶！

---

## 📥 下载与安装

所有正式安装包均托管于 [GitHub Releases](https://github.com/Leemuss/MediaDock/releases/latest)，绿色无捆绑，内置自动检查更新：

| 操作系统 | 版本架构 | 安装包下载（最新 `v2.2.0`） | 说明 |
|---|---|---|---|
| **Windows 10 / 11** | x64 安装版（推荐） | [MediaDock-Setup-2.2.0.exe](https://github.com/Leemuss/MediaDock/releases/download/v2.2.0/MediaDock-Setup-2.2.0.exe) | 标准安装向导，自动创建桌面快捷方式 |
| **Windows 10 / 11** | x64 便携版 | [MediaDock-Portable-2.2.0.exe](https://github.com/Leemuss/MediaDock/releases/download/v2.2.0/MediaDock-Portable-2.2.0.exe) | 绿色免安装单文件，双击即用 |
| **macOS 12+** | Apple Silicon (M1/M2/M3/M4) | [MediaDock-2.2.0-mac-arm64.dmg](https://github.com/Leemuss/MediaDock/releases/download/v2.2.0/MediaDock-2.2.0-mac-arm64.dmg) | 原生 ARM64 架构，支持毛玻璃外观 |
| **macOS 12+** | Intel (x64) | [MediaDock-2.2.0-mac-x64.dmg](https://github.com/Leemuss/MediaDock/releases/download/v2.2.0/MediaDock-2.2.0-mac-x64.dmg) | 适用于 Intel 芯片 Mac 机型 |

> 💡 也可访问 [官方网站](https://leemuss.github.io/MediaDock/) 或 [全部历史版本 Releases](https://github.com/Leemuss/MediaDock/releases) 获取最新下载链接。

---

## 🚀 3 步极速上手

1. **下载并启动**：下载对应系统的 MediaDock 安装包，首次启动会自动检测本机 Clash / v2rayN / 系统代理配置。
2. **选择你的平台工作台**：
   - **X (Twitter)**：进入「媒体工作台 → X (Twitter)」，免登录粘贴推文链接即可解析选择视频清晰度高速下载（受限推文可按需配置本地加密 Cookie）；
   - **Telegram**：在「账号中心」扫码或手机号连接 Telegram 后，即可在「媒体工作台 → Telegram」浏览群组媒体、聊天与上传大文件。
3. **统一队列管理**：所有平台的下载任务统一汇入「下载管理」，支持按平台筛选、实时速度监控、断点重试与一键定位文件。

---

## ✨ 免费版与 Pro 权益对比

| 功能特性 | 免费版 | Pro 授权（5 档透明方案） |
|---|:---:|:---:|
| Telegram 普通公开频道 / 普通私密群组下载 & 1~12 线程加速 | ✅ 永久免费不限次 | ✅ 无限制 |
| Telegram 群组可视化浏览、整组相册打包、群聊与大文件上传 | ✅ 免费开放 | ✅ 无限制 |
| **X (Twitter) 推文解析、常规清晰度视频与高清原图下载** | ✅ 永久免费不限次 | ✅ 无限制 |
| **X (Twitter) 多清晰度视频「最高清画质」下载** | 🎁 可用邀请赠送 3 天 Pro 体验 | ✅ 全档位解锁 |
| **Telegram「禁止保存 (`noforwards`)」受限群组/频道下载** | 🎁 可用邀请赠送 3 天 Pro 体验 | ✅ 全量解锁 |

### 💳 透明亲民 Pro 套餐（无自动续费）

| 套餐名称 | 价格 | 权益说明 |
|---|---:|---|
| **单次体验卡** | **¥0.99** | 1 次 Pro 权益，永不过期，限 1 台设备 |
| **50次畅享包**（推荐） | **¥5.9** | 50 次 Pro 权益（折合 ¥0.12/次），永不过期，限 2 台设备 |
| **7天体验卡** | **¥9.9** | 激活起 7 天不限次全平台 Pro，限 2 台设备 |
| **15天畅享卡** | **¥14.9** | 激活起 15 天不限次全平台 Pro，限 2 台设备 |
| **30天包月卡** | **¥29.9** | 激活起 30 天不限次全平台 Pro，限 2 台设备 |

> 🎁 **邀请好友双向各得 3 天 Pro 时长**：在软件右上角点击「邀请各得3天」复制专属邀请码，好友绑定并首次激活任意正式付费卡（¥5.9 50次 / ¥9.9 7天 / ¥14.9 15天 / ¥29.9 30天，不含 ¥0.99 单次卡），**双方各自动叠加获赠 3 天 Pro 会员时长**，邀请多人可无限叠加！

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>1. 下载 X (Twitter) 视频必须登录 X 或 Telegram 账号吗？</b></summary>

不需要。公开推文通过本机代理即可免登录直接解析并下载多清晰度 MP4 与原图，且完全独立于 Telegram 登录态。仅当目标推文属于年龄受限（NSFW）或仅登录可见时，可选择在 X 工作台或设置页配置本地加密的 X Cookie 解锁。
</details>

<details>
<summary><b>2. 我的 Telegram 会话和 X Cookie 安全吗？</b></summary>

安全。MediaDock 直接从你的电脑连接对应平台，Telegram 会话凭证与可选 X Cookie 均经操作系统原生密钥库（Windows DPAPI / macOS Keychain）加密保护存放在本地，**绝不上传任何聊天内容、媒体文件或账号凭据**。
</details>

<details>
<summary><b>3. 国内网络无法直连 Telegram 或 X 怎么办？</b></summary>

请先开启本机代理工具（如 Clash / Clash Verge / v2rayN / Surge 等），在 MediaDock「应用设置 → 网络代理」点击「自动检测本机代理」即可一键填入 HTTP / SOCKS5 代理端口，Telegram 与 X 均会自动复用该代理通道。
</details>

<details>
<summary><b>4. macOS 提示“无法验证开发者”或“已损坏”怎么办？</b></summary>

由于个人独立工具未购置苹果年度公证证书，首次打开如遇 macOS Gatekeeper 提示，可在「系统设置 → 隐私与安全性」点击「仍要打开」，或在终端执行 `xattr -cr /Applications/MediaDock.app` 后正常打开。
</details>

---

## 🌍 English Overview

**MediaDock** is a native-feeling cross-platform desktop workspace for **Windows** and **macOS (Apple Silicon & Intel)** supporting high-speed **Telegram** and **X (Twitter)** media downloading, batch archiving, and unified queue management.

### Key Features
- **X (Twitter) Multi-Quality Downloader**: Paste share links or `t.co` URLs to parse public tweets without login, pick from multiple MP4 resolutions (standard qualities free, highest quality Pro), and optionally configure a locally encrypted X Cookie for age-restricted tweets.
- **High-Speed Multi-Threaded Telegram MTProto Downloader**: 1–12 concurrent chunk workers per file with automatic retry, deduplication, album (media group) bundling, group chat & large-file uploads.
- **Unified Multi-Platform Workspace & Download Center**: Switch cleanly between Telegram and X inside a single workspace with unified platform-filtered queue controls.
- **Built-in Proxy Auto-Detection & Local-First Security**: Automatically discovers HTTP / SOCKS5 proxies (Clash, v2rayN, Surge, system proxy). Credentials and cookies are encrypted locally using Windows DPAPI / macOS Keychain.

👉 **Download latest release**: [GitHub Releases](https://github.com/Leemuss/MediaDock/releases/latest) | [Official Website](https://leemuss.github.io/MediaDock/)

---

> ⭐ 如果 MediaDock 帮到了你，欢迎点击右上角 **Star** 支持项目持续更新，并分享给有需要的朋友！
>
> **合规声明**：本软件定位为个人有权访问内容的本地资料整理与高速备份工具。请仅对你有权访问的内容进行个人离线备份，尊重创作者版权与当地法律法规，切勿用于二次传播或侵权用途。本仓库仅用于官方宣传主页（GitHub Pages）与正式版安装包（GitHub Releases）分发。
