<div align="center">

# MediaDock（媒体坞） · Telegram 媒体高速批量下载器

**跨平台 Telegram 群组 / 频道视频、图片、相册高速批量下载与归档桌面客户端（Windows & macOS）**

*Fast Cross-Platform Telegram Media, Video, Photo & Restricted Channel Batch Downloader*

[![Latest Release](https://img.shields.io/github/v/release/Leemuss/tg-media-downloader?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=0071e3&style=for-the-badge)](https://github.com/Leemuss/tg-media-downloader/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Leemuss/tg-media-downloader/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=248a3d&style=for-the-badge)](https://github.com/Leemuss/tg-media-downloader/releases)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(Apple%20Silicon%20%26%20Intel)-1d1d1f?style=for-the-badge)](https://leemuss.github.io/tg-media-downloader/)
[![Official Website](https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%BD%91%E7%AB%99-MediaDock-2ca5e0?style=for-the-badge)](https://leemuss.github.io/tg-media-downloader/)

[立即下载 v2.1.2](#-下载与安装) · [官方网站](https://leemuss.github.io/tg-media-downloader/) · [核心功能](#-核心亮点) · [3 步快速上手](#-3-步极速上手) · [常见问题](#-常见问题-faq) · [English Overview](#-english-overview)

</div>

---

## 为什么选择 MediaDock（媒体坞）？

原生 Telegram 客户端下载大视频限速严重、无法按类型批量筛选群组历史媒体，且遇到开启「禁止保存内容 (`noforwards`)」的私密群组或频道时难以本地离线归档。**MediaDock（媒体坞）** 专为个人资料整理与高速媒体备份打造：

- **MTProto 官方协议直连 · 1~12 线程分片加速**：多线程并发拉取大视频与原图，自动断点重试、并发队列去重、防重名冲突，彻底告别单线程龟速。
- **群组工作台可视化浏览 & 整组相册打包**：自动加载已加入的公开/私密群组与频道，支持按 **视频 / 图片 / 文件 / 音频** 快速筛选、多选批量入队、自动补全整组多图相册（Media Group）并按群组目录自动归档。
- **支持群组聊天与大文件上传**：内置群聊时间线，支持在工作台直接发送消息与多工作线程上传本地视频/大文件。
- **支持 `t.me` 链接批量解析 & 受限群组解锁**：支持直接粘贴公开/私密消息链接（`t.me/c/...`、`t.me/username/...`）批量下载；普通公开/私密群组**永久免费不限次**，开启「禁止保存」保护的受限内容支持按次或包月透明解锁。
- **一键自动识别系统代理**：内置 Clash / Clash Verge / v2rayN / Surge / 系统代理自动检测，开箱即用，支持二维码扫码与手机号登录。
- **原生级桌面体验 & 本地加密安全**：深色/浅色自动跟随系统，macOS 原生毛玻璃侧边栏与红绿灯标题栏；Telegram 会话凭证仅通过 **Windows DPAPI / macOS Keychain** 加密保存在本机，绝不上传聊天记录。
- **统一账号中心 & 邀请双方各得 10 次**：支持 MediaDock 云端账号跨设备同步邀请奖励与多平台账号关联（后续持续扩展 X / 抖音 / 快手等平台）。

---

## 📥 下载与安装

所有正式安装包均托管于 [GitHub Releases](https://github.com/Leemuss/tg-media-downloader/releases/latest)，绿色无捆绑，内置自动检查更新：

| 操作系统 | 版本架构 | 安装包下载（最新 `v2.1.2`） | 说明 |
|---|---|---|---|
| **Windows 10 / 11** | x64 安装版（推荐） | [MediaDock-Setup-2.1.2.exe](https://github.com/Leemuss/tg-media-downloader/releases/download/v2.1.2/MediaDock-Setup-2.1.2.exe) | 标准安装向导，自动创建桌面快捷方式 |
| **Windows 10 / 11** | x64 便携版 | [MediaDock-Portable-2.1.2.exe](https://github.com/Leemuss/tg-media-downloader/releases/download/v2.1.2/MediaDock-Portable-2.1.2.exe) | 绿色免安装单文件，双击即用 |
| **macOS 12+** | Apple Silicon (M1/M2/M3/M4) | [MediaDock-2.1.2-mac-arm64.dmg](https://github.com/Leemuss/tg-media-downloader/releases/download/v2.1.2/MediaDock-2.1.2-mac-arm64.dmg) | 原生 ARM64 架构，支持毛玻璃外观 |
| **macOS 12+** | Intel (x64) | [MediaDock-2.1.2-mac-x64.dmg](https://github.com/Leemuss/tg-media-downloader/releases/download/v2.1.2/MediaDock-2.1.2-mac-x64.dmg) | 适用于 Intel 芯片 Mac 机型 |

> 💡 也可访问 [官方网站](https://leemuss.github.io/tg-media-downloader/) 或 [全部历史版本 Releases](https://github.com/Leemuss/tg-media-downloader/releases) 获取最新下载链接。

---

## 🚀 3 步极速上手

1. **下载并启动**：下载对应系统的 MediaDock 安装包，首次启动会自动检测本机 Clash / v2rayN / 系统代理配置。
2. **连接 Telegram 账号**：进入左侧「账号中心」，点击连接 Telegram，支持 **Telegram App 扫码登录**（推荐）或 **手机号验证码登录**（支持两步验证密码）。
3. **浏览并高速下载**：
   - 在 **群组工作台** 选择任意群组/频道，按视频、图片、文件筛选后一键批量下载；
   - 或在 **下载管理** 直接粘贴单条/多条 `https://t.me/...` 消息链接批量入队。

---

## ✨ 免费版与 Pro 权益对比

| 功能特性 | 免费版 | Pro 授权（按需选择） |
|---|:---:|:---:|
| 普通公开频道 / 普通私密群组媒体下载 | ✅ 永久免费不限次 | ✅ 无限制 |
| 1~12 线程分片高速下载 & 整组相册打包 | ✅ 免费开放 | ✅ 无限制 |
| 群组可视化浏览、群内聊天与大文件上传 | ✅ 免费开放 | ✅ 无限制 |
| **「禁止保存内容 (`noforwards`)」受限群组/频道下载** | 🎁 可用邀请赠次免费体验 | ✅ 解锁下载（¥1 单次 / ¥9.9 50次永不过期 / ¥19.9 30天包月） |

> 🎁 **邀请好友双向各得 10 次**：在软件右上角点击「邀请各得10次」复制专属邀请码，好友绑定并首次激活 50 次畅享包（¥9.9）或 30 天包月卡（¥19.9），**双方各自动获赠 10 次永不过期的受限下载额度**，多邀多得上不封顶！

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>1. 我的 Telegram 账号和聊天记录安全吗？</b></summary>

安全。MediaDock 直接从你的本机通过官方 MTProto 加密协议连接 Telegram 数据中心，登录凭证经操作系统原生密钥库（Windows DPAPI / macOS Keychain）加密保护存放在本地，**绝不上传任何聊天内容、媒体文件或 Telegram 会话密钥**。
</details>

<details>
<summary><b>2. 如何下载 Telegram 开启了「禁止保存内容」的私密群组视频？</b></summary>

确保你已加入该群组/频道并在 MediaDock 中登录 Telegram，然后在「群组工作台」选中对应消息或在「下载管理」粘贴消息链接即可。受限内容下载可通过邀请好友获赠的免费额度或 Pro 卡密解锁。
</details>

<details>
<summary><b>3. 国内网络无法直连 Telegram 怎么办？</b></summary>

请先开启本机代理工具（如 Clash / Clash Verge / v2rayN / Surge 等），在 MediaDock「账号中心 → Telegram 代理设置」点击「自动检测系统代理」即可一键填入 HTTP / SOCKS5 代理端口并直连。
</details>

<details>
<summary><b>4. macOS 提示“无法验证开发者”或“已损坏”怎么办？</b></summary>

由于个人独立工具未购置苹果年度公证证书，首次打开如遇 macOS Gatekeeper 提示，可在「系统设置 → 隐私与安全性」点击「仍要打开」，或在终端执行 `xattr -cr /Applications/MediaDock.app` 后正常打开。
</details>

---

## 🌍 English Overview

**MediaDock (`tg-media-downloader`)** is a native-feeling cross-platform desktop client for **Windows** and **macOS (Apple Silicon & Intel)** designed for high-speed Telegram media downloading, batch archiving, and group workspace management.

### Key Features
- **High-Speed Multi-Threaded MTProto Downloader**: 1–12 concurrent chunk workers per file with automatic retry, deduplication, and album (media group) bundling.
- **Visual Group & Channel Browser**: Browse all joined groups and channels, filter by Video / Photo / Document / Audio, batch-select media, chat, and upload large files.
- **Restricted (`noforwards`) Content Support**: Unlimited free downloads for standard public/private chats; flexible unlock options + referral bonus credits for save-restricted channels/groups.
- **Built-in Proxy Auto-Detection**: Automatically discovers local HTTP / SOCKS5 proxies (Clash, v2rayN, Surge, system proxy).
- **Local-First Security**: Credentials are encrypted locally using Windows DPAPI / macOS Keychain — your Telegram session never leaves your device.

👉 **Download latest release**: [GitHub Releases](https://github.com/Leemuss/tg-media-downloader/releases/latest) | [Official Website](https://leemuss.github.io/tg-media-downloader/)

---

> ⭐ 如果 MediaDock 帮到了你，欢迎点击右上角 **Star** 支持项目持续更新，并分享给有需要的朋友！
>
> **合规声明**：本软件定位为个人已加入群组的本地资料整理与高速备份工具。请仅对你有权访问的内容进行个人离线备份，尊重创作者版权与当地法律法规，切勿用于二次传播或侵权用途。本仓库仅用于官方宣传主页（GitHub Pages）与正式版安装包（GitHub Releases）分发。
