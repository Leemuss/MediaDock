<div align="center">

# MediaDock（媒体坞） · Telegram & X & YouTube 跨平台高速媒体工作台

**跨平台 Telegram、X (Twitter) 与 YouTube 多清晰度批量下载、Markdown 图文导出与双语字幕归档桌面客户端（Windows & macOS）**

*Cross-Platform Telegram, X (Twitter) & YouTube Desktop Media Archiving Workspace*

[![Latest Release](https://img.shields.io/github/v/release/Leemuss/MediaDock?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=2563eb&style=for-the-badge)](https://github.com/Leemuss/MediaDock/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Leemuss/MediaDock/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=248a3d&style=for-the-badge)](https://github.com/Leemuss/MediaDock/releases)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(Apple%20Silicon%20%26%20Intel)-1d1d1f?style=for-the-badge)](https://mediadock.leemus.top/)
[![Official Website](https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%BD%91%E7%AB%99-mediadock.leemus.top-06b6d4?style=for-the-badge)](https://mediadock.leemus.top/)

[立即下载 v2.8.2](#-下载与安装) · [官方网站](https://mediadock.leemus.top/) · [界面实景预览](#-桌面端界面实景预览) · [实用教程](#-使用指南与教程) · [免费与 Pro 套餐](#-免费版与-pro-权益对比) · [官方社区与反馈](#-官方社区与反馈通道) · [免责声明](#-免责声明与风险规避说明) · [English Overview](#-english-overview)

</div>

---

## 📸 桌面端界面实景预览

### 1. X (Twitter) 推文解析 · 高清原图下载 & Obsidian / Typora 离线 Markdown 图文归档
支持单条、批量与博主主页（媒体 / 原创帖子 / 转推 / 我的喜欢 / 书签）分页浏览与类型筛选，一键导出带 YAML Frontmatter 的 `.md` 文档并自动下载全部高清原图至本地相对目录，离线阅读永不图裂。

![MediaDock X 推文导出 Markdown 与本地原图界面预览](./assets/showcase-x-markdown.png)

### 2. YouTube 4K / 1080p 原画无损封装 & 零 AI 成本官方中英双语 SRT 字幕提取
内置纯 JavaScript fMP4 无损音视频封装引擎（无需外置 FFmpeg），免登录直连解析与频道分页浏览；支持零额外 AI 费用直接提取官方多语言字幕与时间轴精准对齐的中英双语对照 `.srt`。

![MediaDock YouTube 原画封装与官方双语字幕提取界面预览](./assets/showcase-youtube-subtitles.png)

### 3. 跨平台「订阅追踪」定时自动归档 & Telegram 1~12 线程统一高速队列
自动记录关注博主的历史基线，后续轮询仅精准捕获新发布作品并按自定义模板 `{date}_{author}_{title}_{quality}` 自动归档；Telegram 群组与频道支持 1~12 线程 512KB 分片加速与整组相册打包。

![MediaDock 跨平台博主订阅自动追踪与高速下载队列界面预览](./assets/showcase-subscriptions.png)

---

## 🚀 为什么选择 MediaDock（媒体坞）？

**MediaDock（媒体坞）** 打造原生级跨平台桌面媒体工作台，一套软件轻松管理 **Telegram**、**X (Twitter)** 与 **YouTube** 个人有权访问的媒体资料：

- **X (Twitter) 纯文字 / 图文推文一键导出 Markdown (`.md` + 本地高清原图包)**：支持单条、批量与博主主页（媒体 / 原创帖子 / 转推 / 喜欢 / 书签）解析纯文字与多图图文，导出标准 `.md` 并自动本地化全部原图（单条导出永久免费，批量合并导出图文合集享 Pro 权益）。
- **订阅追踪（X / YouTube 博主定时自动归档）& 自定义归档命名模板**：新增独立「订阅追踪」页，自动建立历史基线仅拉取新作品（免费可追踪 2 个并手动检查，Pro 无限数量 + 后台定时静默归档）；支持跨平台自定义文件名模板 `{date}_{author}_{title}_{quality}`。
- **YouTube 官方中英双语 SRT 字幕提取 & 4K/1080p 内置无损封装**：支持单条、批量（最多 30 条）与博主频道主页（视频 / 短视频 Shorts / 直播回放）分页浏览；0 AI 成本提取官方多语言字幕（`.txt` 永久免费，时间轴 `.srt` 与中英双语 `.srt` 享 Pro）；**所有解析浏览与单条 720p / 360p / 纯音频 M4A 永久免费下载**，1080p / 2K / 4K 与批量下载享 Pro。
- **免扩展安全导入本机登录态**：支持免登录 `visitorData` 自动刷新与多通道调度；如需登录态，无需安装任何第三方浏览器扩展，支持从剪贴板一键识别 `Copy as cURL` / `fetch` / `cookies.txt` 并经 **Windows DPAPI / macOS Keychain** 本地加密保存。
- **Telegram MTProto 官方协议直连 · 1~12 线程分片加速**：群组可视化浏览、整组相册打包、群聊收发消息与大文件拖拽上传；普通公开/私密群组**永久免费不限次**，已加入的内容保护频道支持 Pro 个人离线原画归档。
- **邀请返利与 20% 复购积分兑换**：好友首单激活正式付费卡双方各得 **3 天 Pro**；好友后续每次续费你持续获得 **20% 积分返利**，满 **90 积分**随时兑换 1 次永不过期 Pro 权益。

---

## 📖 使用指南与教程

- 📝 [X (Twitter) 推文与图文一键导出 Markdown (.md) 离线原图教程（Obsidian / Typora）](https://mediadock.leemus.top/guides/x-to-markdown.html)
- 🎬 [YouTube 官方多语言与中英双语 SRT 字幕提取教程（0 AI 成本、免外置 FFmpeg）](https://mediadock.leemus.top/guides/youtube-bilingual-subtitles.html)
- ⚡ [Telegram 群组与频道相册 1~12 线程高速下载与跨平台自动归档教程](https://mediadock.leemus.top/guides/telegram-group-archive.html)

---

## 📥 下载与安装

所有正式安装包均托管于 [GitHub Releases](https://github.com/Leemuss/MediaDock/releases/latest)，绿色无捆绑，内置自动检查更新：

| 操作系统 | 版本架构 | 安装包下载（最新 `v2.8.2`） | 说明 |
|---|---|---|---|
| **Windows 10 / 11** | x64 安装版（推荐） | [MediaDock-Setup-2.8.2.exe](https://github.com/Leemuss/MediaDock/releases/download/v2.8.2/MediaDock-Setup-2.8.2.exe) | 标准安装向导，自动创建桌面快捷方式 |
| **Windows 10 / 11** | x64 便携版 | [MediaDock-Portable-2.8.2.exe](https://github.com/Leemuss/MediaDock/releases/download/v2.8.2/MediaDock-Portable-2.8.2.exe) | 绿色免安装单文件，双击即用 |
| **macOS 12+** | Apple Silicon (M1/M2/M3/M4) | [MediaDock-2.8.2-mac-arm64.dmg](https://github.com/Leemuss/MediaDock/releases/download/v2.8.2/MediaDock-2.8.2-mac-arm64.dmg) | 原生 ARM64 架构，支持毛玻璃外观 |
| **macOS 12+** | Intel (x64) | [MediaDock-2.8.2-mac-x64.dmg](https://github.com/Leemuss/MediaDock/releases/download/v2.8.2/MediaDock-2.8.2-mac-x64.dmg) | 适用于 Intel 芯片 Mac 机型 |

> 💡 也可访问官方网站 [mediadock.leemus.top](https://mediadock.leemus.top/)（备用镜像：[leemuss.github.io/MediaDock](https://leemuss.github.io/MediaDock/)）或 [全部历史版本 Releases](https://github.com/Leemuss/MediaDock/releases) 获取最新安装包。

---

## ✨ 免费版与 Pro 权益对比

| 功能特性 | 免费版 | Pro 授权（5 档透明方案） |
|---|:---:|:---:|
| Telegram 普通公开/私密群组 1~12 线程下载、相册打包、群聊与大文件上传 | ✅ 永久免费不限次 | ✅ 无限制 |
| X (Twitter) 推文解析、常规清晰度视频、高清原图 & **单条导出 Markdown 图文包** | ✅ 永久免费不限次 | ✅ 无限制 |
| YouTube 单条/批量解析、频道分页浏览、**720p / 360p / 纯音频 M4A & 原文 .txt 字幕** | ✅ 永久免费不限次 | ✅ 无限制 |
| 跨平台「订阅追踪」（X / YouTube 博主新作品检测） | ✅ 最多 2 个 · 手动检查 | ✅ 无限数量 · 定时静默自动归档 |
| **YouTube 1080p / 2K / 4K 超清封装、中英双语 .srt 字幕 & 多选批量下载** | 🎁 首单邀请 3 天 / 90 积分兑 1 次 | ✅ 全档位支持 |
| **X 批量解析（30 条/次）、批量合并导出 MD 合集 & 最高清批量下载** | 🎁 首单邀请 3 天 / 90 积分兑 1 次 | ✅ 全档位支持 |
| **Telegram 内容保护频道 / 私有群组个人离线原画归档** | 🎁 首单邀请 3 天 / 90 积分兑 1 次 | ✅ 全量支持 |

### 💳 透明亲民 Pro 套餐（无自动续费）

| 套餐名称 | 价格 | 权益说明 |
|---|---:|---|
| **单次体验卡** | **¥0.9** | 1 次 Pro 权益，永不过期，限 1 台设备 |
| **50次畅享包**（推荐） | **¥4.9** | 50 次 Pro 权益（折合 ¥0.098/次），永不过期，限 2 台设备 |
| **7天体验卡** | **¥9.9** | 激活起 7 天不限次全平台 Pro，限 2 台设备 |
| **15天畅享卡** | **¥14.9** | 激活起 15 天不限次全平台 Pro，限 2 台设备 |
| **30天包月卡** | **¥29.9** | 激活起 30 天不限次全平台 Pro，限 2 台设备 |

> 🎁 **邀请返利 & 20% 复购积分返利**：好友绑定邀请码并**首单**激活任意正式付费卡（不含 ¥0.9 单次卡），**双方各得 3 天 Pro**；好友**后续每次续费**，你持续获得 **20% 积分返利**，在客户端「积分兑换」按 **90 积分 = 1 次 Pro** 自由兑换，永不过期！

---

## 💬 官方社区与反馈通道

- 🌐 **官方网站与图文教程**：[https://mediadock.leemus.top/](https://mediadock.leemus.top/)
- 📦 **最新版本与更新日志**：[GitHub Releases](https://github.com/Leemuss/MediaDock/releases)
- 🐛 **问题反馈与功能建议**：[GitHub Issues](https://github.com/Leemuss/MediaDock/issues)（欢迎提交新功能需求或平台适配反馈）
- ⭐ 如果 MediaDock 提升了你的个人资料归档效率，欢迎点击右上角 **Star** 支持项目持续迭代！

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>1. 使用 X (Twitter) 或 YouTube 下载需要登录账号吗？</b></summary>

大多数公开内容免登录即可直接解析：X 公开推文与原图完全免登录可用；YouTube 默认内置 `visitorData` 访客会话刷新与多通道自动调度。仅在浏览 X 博主原创帖子/书签或部分代理 IP 触发 YouTube 校验时，才需要配置经本机密钥链加密的可选登录态。
</details>

<details>
<summary><b>2. 我的 Telegram 会话、X Cookie 和 YouTube 凭证安全吗？</b></summary>

安全。所有第三方账号会话与可选 Cookie 均经操作系统原生加密密钥库（Windows DPAPI / macOS Keychain）保护存放在本地，**绝不上传任何聊天内容、媒体文件或账号凭据**，且随时可一键清除。
</details>

<details>
<summary><b>3. macOS 提示“无法验证开发者”或“已损坏”怎么办？</b></summary>

由于个人独立工具未购置苹果年度公证证书，首次打开如遇 macOS Gatekeeper 提示，可在「系统设置 → 隐私与安全性」点击「仍要打开」，或在终端执行 `xattr -cr /Applications/MediaDock.app` 后正常打开。
</details>

---

## ⚠️ 免责声明与风险规避说明

> 在下载或使用 MediaDock（媒体坞）前，请仔细阅读以下条款；完整中英文声明详见 [DISCLAIMER.md](./DISCLAIMER.md)。

1. **合法用途限定**：本软件为本地桌面资料整理与离线归档工具，**仅限用于个人已拥有合法访问权限的公开或授权内容的学习研究与个人备份**。严禁用于未经授权的版权二次传播、商业搬运或任何违反当地法律法规及第三方平台条款的行为。
2. **绝不绕过 DRM 与付费墙**：本软件**不提供、亦不支持**任何绕过付费会员墙、破解商业数字版权保护（DRM）或突破平台访问控制的功能。
3. **第三方账号数据绝不上传**：本软件**不收集、不留存、不向任何服务器上传**您的 Telegram、X (Twitter)、YouTube 账号密码、Session 或 Cookie；所有本机可选凭证均经 **Windows DPAPI / macOS Keychain** 系统密钥链加密保存于您的个人设备，随时可一键清除。
4. **账号风控与风险规避**：
   - 请合理控制下载并发数与请求频次，避免短时间高频批量访问触发第三方平台限流或风控校验；
   - 优先使用稳定、可信的网络节点，切勿将本机导出的 `cookies.txt` 分享给他人或上传至公开平台；
   - 因违反第三方平台规则、滥用抓取或使用异常网络节点导致的账号限制与相关风险，由使用者自行承担。
5. **独立第三方与责任限制**：MediaDock 为独立第三方桌面工具，与 **Telegram Messenger Inc.**、**X Corp.**、**Google LLC / YouTube** 无任何官方隶属或合作关系。软件按「现状（AS IS）」提供，开发者不对使用本软件产生的任何直接或间接损失承担法律责任；如有版权或合规反馈，请通过 GitHub Issues 联系我们及时处理。

---

## 🌍 English Overview

**MediaDock** is a native-feeling cross-platform desktop workspace for **Windows** and **macOS (Apple Silicon & Intel)** supporting high-speed **Telegram**, **X (Twitter)**, and **YouTube** personal media archiving, Markdown clipping, bilingual subtitle extraction, and creator subscription tracking.

- **X (Twitter) to Markdown + HD Images**: Export text and multi-photo posts into offline-ready `.md` bundles with YAML frontmatter and locally saved original images for Obsidian / Typora / Notion.
- **YouTube Multi-Quality & Bilingual SRT Subtitles**: Built-in lossless fMP4 muxing (no external FFmpeg required), zero-AI-cost official multi-language `.txt` / `.srt` and bilingual subtitle extraction, and paginated channel browsing (`Videos / Shorts / Streams`).
- **Creator Subscription Auto-Tracker & Telegram MTProto Acceleration**: Track X / YouTube creators with baseline diffing and custom filename templates, plus 1–12 concurrent chunk workers for Telegram groups and albums.
- **Disclaimer & Compliance**: MediaDock is strictly intended for lawful personal archiving of content you already have legitimate access to. It does **not** bypass paywalls or DRM, never uploads third-party credentials, and is not affiliated with Telegram, X, or YouTube. See [DISCLAIMER.md](./DISCLAIMER.md) for full details.

👉 **Download latest release**: [GitHub Releases](https://github.com/Leemuss/MediaDock/releases/latest) | [Official Website](https://mediadock.leemus.top/) | [Issues & Feedback](https://github.com/Leemuss/MediaDock/issues) | [Full Disclaimer](./DISCLAIMER.md)
