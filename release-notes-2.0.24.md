# Bilibili Utility Suite（B站综合插件）2.0.24 更新日志

发布日期为 2026 年 12 月 30 日。

本次更新修复托管模式下 WebUI「在线更新」弹窗报错 `(200)` 的问题并打通萌卡 `3.5.3`–`3.8.x+` 框架原地校验升级链路；同时修复 Android / PC Linux 协议开播通知在配置第三方图床时的长图回退及文字分支误落入官机 Markdown 模板泄漏空头像语法问题，并在「消息模板」页新增实际推送模式联动切换提示。

## 托管与独立双端在线更新重构

- **修复托管模式在线更新 `(200)` 报错**：移除对已废弃旧版宿主机 `/__mengka/update/*` 路径的请求（该路径在萌卡 `3.5.3`–`3.8.x` 会命中框架前端 SPA 兜底路由返回 HTML `200`），统一通过插件自身安全网关 `/api/update` 与 `/api/update/check` 检查 GitHub 最新发行版，并内置多节点加速回退与当前系统架构安装包自动匹配。
- **打通萌卡框架一键保留数据在线升级**：在托管模式下点击「立即更新」时，优先联动萌卡 `3.8+` 插件市场宿主加速直装接口（`/api/v1/plugins/managed/install-market`）；当市场尚未同步刚发布的版本或运行于 `3.5.3`–`3.7.x` 框架时，自动由插件后端下载对应架构安装包并严格校验 `SHA256SUMS.txt` 摘要后，同源提交至框架 `/api/v1/plugins/managed/import` 原地保留数据升级并自动拉起实例。

## NTQQ 图片模式稳定性与文字模板彻底隔离

- **NTQQ 渲染长图直走本地 IPC 传输**：Android / PC Linux 协议（`require_public=False`）生成开播、下播与动态渲染长图时始终直走本地 `assets/` IPC 文件传输，不再绕道用户为官机配置的第三方外部图床，杜绝第三方图床超时回退或外链域名不匹配导致的丢图。
- **彻底隔离官机 Markdown 与空图片标签剥离**：非官方机器人走文字分支且未手动保存自定义模板时，统一回退 `NT_TEXT_DEFAULT_MAP` 纯净 NT 模板，不再落入含 `![头像 #30px #30px](【头像】)` 的官机 Markdown 模板；同时增强 NT Markdown 转换器对空括号图片标签 `![...]()` 的剥离，彻底杜绝原始 Markdown 语法外泄。
- **WebUI「消息模板」推送模式联动提示**：在「消息模板」页切换至 `图片模式` 或 `文字模式` 时，若检测到当前机器人或指定群聊的实际推送模式尚未同步切换，将直接展示状态提醒与「一键切换推送模式」按钮。
- **存量多账号关注限流短退避**：针对单实例绑定超过 10 个未关注 B站账号时首轮巡检可能触发的 B站单 IP 短时写频次限制（`code=22015`），新增 12 秒写间隔节流与 15 分钟自动短退避重试。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包（升级至 `2.0.24` 后即可在插件 WebUI 顶栏直接使用一键在线更新），完成后启动插件。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.24/bilibili-suite-2.0.24-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.24/bilibili-suite-2.0.24-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.24/bilibili-suite-2.0.24-linux-arm64.tar.gz)。
