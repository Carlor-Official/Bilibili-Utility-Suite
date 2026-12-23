# Bilibili Utility Suite（B站综合插件）2.0.16 更新日志

发布日期为 2026 年 12 月 24 日。

本次更新修复了官方机器人无法读取授权 QQ、图片显示为本机路径，以及 Windows 插件包无法导入的问题。

## 官方机器人授权

- 插件启动时自动从框架账号列表读取机器人 QQ，无需手动绑定。框架返回的账号号码与 AppID 相同时，也会正常发起授权校验。
- 多个账号分别校验。框架刷新后，如某个机器人的号码发生变化，插件会重新校验该账号。账号列表暂时缺少号码时，页面会提示刷新框架账号。

## 图片与扫码登录

- 官方机器人发送动态、视频、直播和链接解析卡片时，默认使用内置图床生成 HTTPS 图片链接，无需自行搭建图床。已有的有效公网图片地址或自定义图床配置继续生效。
- 官方机器人通过 QQ 直接向当前群聊或私聊发送 B 站登录二维码，二维码不经过公共图床。普通 NT 账号继续使用框架文件传输。
- 修复图床不可用时，官方机器人可能把电脑上的图片路径发到聊天中的问题。

## Windows 安装与连接

- 同一份 Windows x64 压缩包支持框架原生 IPC 导入和桌面独立运行。修复导入时提示找不到 `mengka-plugin.json` 的问题。
- 在框架托管模式下保存连接设置时，插件会保持现有 IPC 连接。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.16/bilibili-suite-2.0.16-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.16/bilibili-suite-2.0.16-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.16/bilibili-suite-2.0.16-linux-arm64.tar.gz)。
