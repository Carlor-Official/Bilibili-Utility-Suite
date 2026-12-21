# B站综合插件 2.0.13

## 修复

- 修复 Android 手机、平板和 Linux QQ 在框架重启后，部分群的「订阅功能」「动态列表」「哔哩菜单」等指令没有回复的问题。插件现在按 QQ 原始消息标识去重，框架复用旧编号时也能识别新指令。
- 修复普通 QQ 开启全体提醒后，开播和动态通知因 @全体成员 格式错误而反复发送失败的问题。
- 修复推送中直接附带远程封面导致整条消息被拒的问题。图片会先上传到目标会话，上传失败或超时时仍可发送正文。

## 优化

- 普通 QQ 的全体提醒遵循群内配额。额度用完时发送普通通知，发送结果不确定时不立即重发，避免重复提醒。

## 升级说明

- 升级前请备份配置和数据。保留原有数据即可继续使用已有订阅，无需清空历史记录或重新订阅。升级后可以发送「查看订阅列表」和「运行状态」确认。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.13/bilibili-suite-2.0.13-windows-amd64.zip) 请完整解压。Linux 用户可运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.13/bilibili-suite-2.0.13-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.13/bilibili-suite-2.0.13-linux-arm64.tar.gz)。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。可通过 [SHA256SUMS.txt](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.13/SHA256SUMS.txt) 核对安装包。
