# B站综合插件 2.0.15

## 修复

- 修复机器人退群或 QQ 确认群关系失效后，仍反复尝试向该群发送开播、下播和动态提醒的问题。插件会暂停该群的主动推送，停止定时重试。重启插件后仍保持暂停。
- 修复重新加群后需要手动恢复推送的问题。收到机器人重新入群事件后，插件会自动恢复该群推送。若框架未转发入群事件，插件也可通过该群新的成员消息确认关系已恢复。

## 优化

- 暂停期间保留原有订阅和订阅归属。恢复后继续发送新的提醒，无需重新订阅。
- 各机器人和群分别处理。单个群关系失效不影响其他群或私聊。网络超时、框架临时断开、发送额度用尽等情况不会被当作退群。

## 升级说明

- 升级前请备份并保留原有配置和数据。监控需要有效的 B 站登录账号。发送「监控模式设置」可查看登录状态，未登录或登录失效的用户请发送「B站登录」扫码登录。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.15/bilibili-suite-2.0.15-windows-amd64.zip) 请完整解压。Linux 用户可运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.15/bilibili-suite-2.0.15-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.15/bilibili-suite-2.0.15-linux-arm64.tar.gz)。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。可通过 [SHA256SUMS.txt](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.15/SHA256SUMS.txt) 核对安装包。
