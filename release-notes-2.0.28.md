# Bilibili Utility Suite（B站综合插件）2.0.28 更新日志

发布日期为 2027 年 1 月 2 日。

本次更新将**链接自动解析（本群解析总开关）**调整为**默认关闭**，并消除群友分享 B站链接时触发未登录提示的打扰。

## 链接自动解析默认关闭与防打扰优化

- **「本群解析总开关」调整为默认关闭**：新接入与未单独配置过的群聊及会话默认均关闭 B站链接自动解析，仅在管理员通过插件 WebUI「群聊配置 → 链接自动解析」或群内指令 `开启解析功能` 显式打开后才生效。
- **WebUI 解析子开关联动展示**：当「本群解析总开关」处于关闭状态时，用户主页、直播间、动态、视频与工房 5 项子开关同步展示为关闭置灰态，视觉状态直观统一。
- **未登录群友分享链接保持静默**：即便管理员在某个群聊显式开启了链接自动解析，未在机器人内扫码登录 B站账号的群成员在群内发送带 B站链接的普通聊天消息时，机器人也将直接保持静默，不再 `@该群友` 弹出「请先登录自己的 B站账号」提示（主动发送查询/订阅指令时仍正常提示扫码登录）。

## 升级须知

- 已安装 `2.0.24`～`2.0.27` 的用户可直接在插件 WebUI 顶栏点击「在线更新」一键保留数据原地升级；较低版本可从框架插件管理页直接导入完整安装包升级。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.28/bilibili-suite-2.0.28-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0+ 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.28/bilibili-suite-2.0.28-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.28/bilibili-suite-2.0.28-linux-arm64.tar.gz)。
