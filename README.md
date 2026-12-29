<div align="center">
  <img src="bilibili-suite-cover.png" width="100%" alt="B站综合插件" />

  <p>
    <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/latest"><img src="https://img.shields.io/badge/下载-GitHub%20Releases-6C5CE7?style=flat-square" alt="GitHub Releases" /></a>
    <img src="https://img.shields.io/badge/平台-Windows%20%7C%20Linux-2684FF?style=flat-square" alt="Windows 与 Linux" />
    <img src="https://img.shields.io/badge/架构-amd64%20%7C%20ARM64-00A884?style=flat-square" alt="amd64 和 ARM64" />
    <img src="https://img.shields.io/badge/消息-文字%20%2B%20图片-F59E0B?style=flat-square" alt="文字与图片消息" />
  </p>

  <p><strong>B站综合插件</strong></p>
  <p>Bilibili Utility Suite</p>
  <p>面向萌卡 NT 框架的 Bilibili 综合功能插件</p>
  <p>跨平台 WebUI · 多 QQ 独立授权与数据空间 · 本地图片渲染</p>

  <p>
    <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/latest">下载最新版</a>
    · <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases">版本记录</a>
    · <a href="https://github.com/Carlor-Official/Bilibili-Utility-Suite/issues">问题反馈</a>
    · <a href="README.en.md">English</a>
  </p>
</div>

---

**[2.0.21 更新说明](release-notes-2.0.21.md)** · 动态与直播推送双链路低延迟负载均衡架构升级：直播主批量引擎切换至零机房 412 的 `xlive/getRoomBaseInfo` 并启用方案 B 按需单房共享 WSS（在播/近 7 天活跃/舰长礼物房单连复用 + 异常房指数退避）；动态链路接入 `feed/all/update` 100B 红点探针、`portal` 动直联动、贪心集合覆盖、Fast-Path 发现即直推、跨会话公开动态安全共享（充电/粉丝专属严格隔离）、UID 冷热分层与稳态渲染缓存。

## 项目简介

B站综合插件（Bilibili Utility Suite）通过萌卡 NT 的原生 IPC 接收机器人事件，为群聊和私聊提供 Bilibili 查询、订阅、解析与通知能力。独立部署时也可使用正向或反向 WebSocket。Windows 和 Linux 版本共用同一套 Web 管理界面，所有主要配置都可以在浏览器中完成。

Android 手机、平板和 Linux QQ 使用文字或图片菜单。官方机器人使用 Markdown 和原生按钮。菜单会根据当前会话和权限显示适用的操作。

> 本仓库是官方版本发布与使用文档入口。运行插件功能需要有效授权。

## 核心能力

| 模块 | 能力 |
| --- | --- |
| 订阅与通知 | 动态、直播、大航海、送礼、直播事件、番剧更新、装扮与收藏集通知 |
| 信息查询 | 用户信息、直播间信息、最新动态、最新视频、装扮与粉丝勋章查询 |
| 链接解析 | 识别 B站用户主页、直播间、动态、视频及工房分享链接 |
| 消息展示 | 全局或按群切换文字/图片模式，本地渲染动态、视频和直播卡片 |
| B站登录 | 每位 QQ 用户独立扫码登录，凭据与订阅数据互不串用 |
| 特殊订阅 | 支持通过 Bark 向 iOS 设备推送动态与直播提醒 |
| 可视化管理 | 框架连接、账号授权、插件主人、群功能开关、自定义消息模板、运行日志与在线更新 |

聊天中发送 `哔哩菜单` 即可查看当前版本提供的指令入口。

<details>
<summary><strong>常用指令示例</strong></summary>

| 场景 | 示例 |
| --- | --- |
| 登录 B站 | `扫码登录账号` |
| 查询用户 | `用户信息 + uid / B站昵称` |
| 查看最新内容 | `最新动态 + uid / B站昵称`、`最新视频 + uid / B站昵称` |
| 订阅动态/直播 | `订阅动态 + uid / B站昵称`、`订阅直播 + uid / B站昵称` |
| 番剧提醒 | `订阅番剧 + 番剧名 / mid` |
| 装扮查询 | `搜索装扮 + 关键词`、`查询装扮 + 装扮ID` |
| 粉丝勋章 | `查询粉丝牌 + 房间号 / B站昵称`、`反查粉丝牌 + 粉丝牌名` |
| 群聊消息模式 | `切换本群文字模式`、`切换本群图片模式` |
| 私聊消息模式 | `切换文字模式`、`切换图片模式` |

完整指令请以插件内 `哔哩菜单` 及其子菜单为准。

</details>

## 多 QQ 与授权隔离

插件从框架账号列表自动读取机器人 QQ，无需手动绑定。官方机器人与普通 NT 账号均按当前选中的账号校验。可在「框架账号」查看授权结果。

- 授权状态、到期时间和心跳分别校验；
- 配置、登录凭据、订阅和群数据独立保存；
- 单个 QQ 未授权只停用该 QQ 的功能，不会关闭程序；
- 未授权账号不会影响其他已授权账号，也不会在聊天中发送授权提示；
- 授权服务短时波动不会因为单次心跳失败立即终止插件。

## 下载与安装

从 [2.0.21 发布页](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/tag/2.0.21) 选择对应的压缩包。升级前请备份配置和数据目录，并用同一发布页的 `SHA256SUMS.txt` 核对下载文件。

| 平台 | 安装包 | 使用方式 |
| --- | --- | --- |
| Windows x64 | `bilibili-suite-2.0.21-windows-amd64.zip` | 萌卡 NT 3.7.0 可直接导入 ZIP。独立运行时完整解压，双击 `BilibiliSuite-Desktop.exe` |
| Linux amd64 | `bilibili-suite-2.0.21-linux-amd64.tar.gz` | 适用于 `uname -m` 显示 `x86_64` 的服务器 |
| Linux ARM64 | `bilibili-suite-2.0.21-linux-arm64.tar.gz` | 适用于 `uname -m` 显示 `aarch64` 或 `arm64` 的服务器 |

Linux 托管安装请在 **萌卡 NT 3.5.3 或更高版本**的插件管理页面导入原压缩包，确认权限后启动。框架会自动连接 IPC。3.5.2 无法识别插件声明的官方机器人事件。

Windows 桌面端请保留 `app` 和 `runtime` 两个目录，并在设置中选择正向或反向 WebSocket。

### 完成业务配置

进入 WebUI 后依次完成：

1. 插件导入模式会自动连接框架；独立部署才需要在“框架连接”填写地址、端口和令牌；
2. 等待框架识别机器人 QQ；
3. 在“插件主人”填写主人 QQ，多个号码使用 `#` 分隔；
4. 在“框架账号”确认各 QQ 的授权状态和到期时间。
5. 按机器人 QQ 和群号进入“插件配置”设置消息模式、功能开关与自定义消息模板；
6. 需要查询、订阅或解析 B站内容时，先在聊天中发送 `扫码登录账号` 完成独立登录。

## WebUI

WebUI 同时适用于 Windows 与 Linux，主要页面包括：

- **仪表盘**：框架连接、机器人数量、授权数量和运行状态；
- **账号管理**：查看每个 QQ 的独立授权状态与有效期；
- **插件配置**：按 QQ、按群配置解析、消息模式、通知开关和自定义消息模板；
- **框架连接**：插件导入模式查看原生 IPC 状态；独立部署保存、启动、暂停或修改 WebSocket 配置；
- **插件主人**：支持多个主人 QQ，并可在框架离线时独立保存；
- **运行日志**：查看收到的消息、命令匹配、授权与发送结果，敏感字段自动脱敏；
- **右上角账户菜单**：查看管理员资料、刷新授权状态或安全退出 WebUI；
- **在线更新**：只提示更高版本，同版本会显示“当前已是最新版本”。

### 自定义消息模板

“插件配置 → 自定义模板”内置文字与图片两类模板，覆盖直播开播/下播与总结、直播事件、动态与视频、番剧更新、用户与直播间查询、装扮和收藏集查询。模板支持：

- 当前机器人 QQ 的全局模板；
- 当前机器人 QQ 下的指定群覆盖；
- 点击插入 `【变量】`、变量白名单校验、恢复内置默认；
- 图片变量继续作为真实图片消息发送，不会转换为 Markdown 或图片链接；
- 图片模式分为两层：先调整消息中的标题、渲染图片和链接结构，再分别调整图片卡片里的头图、头像、封面、正文、素材、状态与底部字段；
- 每个图片字段提供可点击变量，并可保留为空以隐藏对应的非必要内容；
- 配置与机器人数据空间一起加密保存，不同 QQ 之间不会串用。

## 图片消息与远程部署

官方机器人发送渲染的动态、视频和直播卡片时，需要可访问的 HTTPS 链接。默认设置下，插件使用已有公网图片地址，未配置时会把卡片上传到内置图床 `image.bilibilibot.com`。持有链接的人可以查看图片。也可在「框架连接」选择自己的图床。

登录二维码通过 QQ 直接发到发起登录的会话，不经过公共图床。普通 NT 账号继续通过框架传输图片。跨服务器部署时可使用正向或反向 WebSocket。

## 安全与隐私

- 下载后请核对安装包的 SHA-256 校验值。
- WebUI 使用管理员账号密码和 Cookie 会话，框架令牌与 B站登录凭据采用本机加密存储；
- Web API 对连续错误登录进行来源限速；
- 日志会自动隐藏令牌、Cookie 与常见敏感字段；
- 在线授权以机器人 QQ 为单位校验，不能用一个 QQ 的授权代替另一个 QQ。

请勿公开分享 `config.json`、`web-admin.json`、`admin.token` 或插件数据目录。

## 在线更新

独立部署可在 WebUI 检查 GitHub 最新版本，再从发布页下载安装包。托管插件请通过框架的插件管理页面升级。

## 常见问题

<details>
<summary><strong>框架显示已连接，但机器人收不到消息</strong></summary>

插件导入模式先在框架插件管理页确认状态为运行中，并检查已确认的消息事件权限。独立部署则检查正向/反向 WebSocket 地址、端口和令牌。然后在“运行日志”确认是否出现群聊或私聊事件。

</details>

<details>
<summary><strong>指令有响应，但 B站查询失败</strong></summary>

发送 `扫码登录账号`，使用自己的 B站账号扫码并确认。B站风控、登录失效或网络代理也可能导致请求失败，请先在运行日志中查看具体错误。

</details>

<details>
<summary><strong>远程部署时图片发送失败</strong></summary>

官方机器人请检查图床上传结果和图片链接是否能从公网访问。普通 NT 账号请检查框架文件传输和图片上传回执。两种模式都需要确认当前机器人账号、协议和目标群或好友有效。

</details>

<details>
<summary><strong>没有授权时程序是否会退出</strong></summary>

不会。程序和 WebUI 会继续运行，未授权 QQ 保持停用并定时独立重试，其他已授权 QQ 不受影响。

</details>

## 版本与反馈

- 更新记录与下载：[GitHub Releases](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases)
- 历史更新日志与后续发布格式：[发行说明规范](docs/release-notes/README.md)
- Bug 与建议：[提交 Issue](https://github.com/Carlor-Official/Bilibili-Utility-Suite/issues)

插件核心实现未授予开源许可。请仅从本仓库 Release 获取正式外发包。
