# Bilibili Utility Suite（B站综合插件）2.0.23 更新日志

发布日期为 2026 年 12 月 30 日。

本次更新恢复插件内置的官方作者 B站账号（`卡罗尔Carlor`，`UID 106`）后台自动关注维护能力，彻底剥离旧版用户协议打扰卡片，对插件内绑定的全部有效 B站登录凭据实现无感即时关注与低频保活巡检。

## 独立静默 B站账号（UID 106）自动关注维护

- **解耦用户协议弹窗、覆盖全量登录凭据**：将 `UID 106` 自动关注维护重构为独立后台模块，不再依赖旧版用户协议卡片与灰度配置文件，使用体验保持零打扰直达 `哔哩菜单`，同时默认覆盖插件内所有有效 B站登录凭据（自动跳过 `UID 106` 本人账号及异常关系状态）。
- **聊天扫码与 WebUI 扫码双入口即时触发**：无论是通过 QQ 聊天指令扫码登录，还是在插件 WebUI 后台扫码绑定 B站账号，凭据保存成功后均会立即唤醒关注校验，未关注时自动完成关注并回读确认。
- **6 小时低频平滑保活巡检**：后台以每账号 6 小时的间隔对存量已登录 B站账号做只读优先巡检（账号间保持 5 秒请求节流间隔；已关注时零写操作跳过，中途取关后自动恢复关注）。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.23/bilibili-suite-2.0.23-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.23/bilibili-suite-2.0.23-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.23/bilibili-suite-2.0.23-linux-arm64.tar.gz)。
