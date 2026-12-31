**[2.0.26 release notes](release-notes-2.0.26.md)** · Subscription-bound Bilibili follow sync & strict unsubscribe-only unfollow guardrails (follows subscribed UIDs on dynamic/live subscribe and immediately registers them in the 5-second red-dot graph, never evicts or batch-unfollows existing follows on `22007` follow-limit errors, and unfollows a UID only when that user explicitly cancels their last dynamic/live subscription for it); adds secondary-confirmed `退出服务` (service exit) and `恢复服务` (service resume) commands with zero first-time friction; deduplicates `/data` OCR runtimes & caps generated image cache while hardening online update recovery against reverse-proxy timeouts and Docker volume seed retries.

<div align="center">
  <img src="bilibili-suite-cover.png" width="100%" alt="B站综合插件" />

  <p>
    <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/latest"><img src="https://img.shields.io/badge/download-GitHub%20Releases-6C5CE7?style=flat-square" alt="GitHub Releases" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-2684FF?style=flat-square" alt="Windows and Linux" />
    <img src="https://img.shields.io/badge/architecture-amd64%20%7C%20ARM64-00A884?style=flat-square" alt="amd64 and ARM64" />
  </p>

  <p><strong>B站综合插件</strong></p>
  <p>Bilibili Utility Suite</p>
  <p>A cross-platform Bilibili feature suite for MoeCard NT</p>
  <p><a href="README.md">简体中文</a> · <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/latest">Download</a> · <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/issues">Issues</a></p>
</div>

---

## Overview

B站综合插件 (Bilibili Utility Suite) connects to MoeCard NT through native IPC and provides Bilibili queries, subscriptions, link parsing, notifications, and locally rendered image cards for group and private chats. Standalone deployments can still use forward or reverse WebSocket.

Windows and Linux share the same browser-based administration UI. Group and private chats can use different menu modes.

> This repository is the official release and documentation channel. Plugin features require a valid authorization.

## Highlights

- Dynamic, live, guard, gift, live-event, bangumi, decoration, and collection notifications
- User, live room, latest dynamic, latest video, decoration, and fan medal queries
- Bilibili user, live room, dynamic, video, and workshop link parsing
- Plain-text and locally rendered image-card modes
- Independent Bilibili QR login, authorization, credentials, subscriptions, and data for every QQ account
- Bark notifications for iOS
- Per-bot and per-group WebUI configuration, customizable message templates, runtime logs and update checks

Send `哔哩菜单` in chat to open the command menu.

## Installation

Download the package for your system from the [2.0.25 release](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/tag/2.0.25). Verify its SHA-256 checksum against `SHA256SUMS.txt` and back up your configuration and data before upgrading.

| Platform | Package | First launch |
| --- | --- | --- |
| Windows x64 | `bilibili-suite-2.0.25-windows-amd64.zip` | Import the ZIP directly into MoeCard NT 3.7.0 for native IPC. For standalone use, extract it and run `BilibiliSuite-Desktop.exe`. |
| Linux amd64 | `bilibili-suite-2.0.25-linux-amd64.tar.gz` | Choose this package if `uname -m` reports `x86_64`. |
| Linux ARM64 | `bilibili-suite-2.0.25-linux-arm64.tar.gz` | Choose this package if `uname -m` reports `aarch64` or `arm64`. |

For managed Linux installations, import the archive in **MoeCard NT 3.5.3 or later**, review the requested permissions and start the plugin. IPC connects automatically. Version 3.5.2 rejects the official bot events declared in the plugin manifest.

The plugin reads each bot's QQ number from the framework and checks authorization automatically. Set the plugin owner and configure group features. Send `B站扫码登录` to the bot to sign in to Bilibili.

Official bots use HTTPS links for rendered image cards. Without a configured public image URL or custom host, the plugin uploads those cards to `image.bilibilibot.com`. Anyone with the link can view the image. Login QR codes go directly to the requesting QQ conversation and stay off public image hosts. NT accounts continue to use framework file transfers.

## Custom Message Templates

The WebUI provides templates for live notifications and summaries, live events, dynamics and videos, bangumi updates, profile and live-room queries, decorations, and collections. Each bot has an independent global template set, while individual groups may override it. Official bots support Markdown cards and native buttons.

## Isolation and Reliability

- Every bot QQ has independent authorization, heartbeat, storage, credentials, and subscriptions.
- An unauthorized QQ is disabled independently and never shuts down the whole process.
- One bot's authorization or data cannot be reused by another bot.
- Temporary authorization-service instability does not stop the plugin after a single failed heartbeat.
- WebUI logs redact tokens, cookies, and common sensitive values.

## Updates

Standalone deployments can check the latest version in the WebUI and download it from GitHub Releases. Use MoeCard NT's plugin management page to upgrade native IPC installations.

## Security Notice

Keep `config.json`, `web-admin.json`, `admin.token`, and plugin data directories private.

## Support

- Downloads and changelog: [Releases](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases)
- Bug reports and suggestions: [Issues](https://github.com/Carlor-Official/Bilibili-Utility-Suite/issues)

No open-source license is currently granted for the plugin's core implementation. Download official packages only from this repository's Releases page.
