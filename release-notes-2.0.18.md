# Bilibili Utility Suite（B站综合插件）2.0.18 更新日志

发布日期为 2026 年 12 月 28 日。

本次更新全面治理**群聊与私聊关系失效、群禁言、主动消息开关与日额度限流**全链路，覆盖官方机器人（OB）与 Android / Linux（NT）双协议，并在 WebUI 新增可视化分类筛选、僵尸订阅一键清理与超期自动清理策略。

## 关系失效与推送异常精准治理（OB + NT 全协议）

- **修复私聊关系失效死循环重试**：修复私聊推送返回「关系已失效，待重新添加后再发送」或 `40054004`（无好友关系）时误判为群聊失败导致每 10 秒死循环重试的问题。现在首次命中即刻暂停并保留订阅（不再直接删空），重启持久化；当用户重新添加好友或发送新的真人私聊消息时自动无损恢复，不补发暂停期间积压内容。
- **修复错误码 `11293`（机器人非群成员）误探测**：将 `11293` 从主动消息权限码移入群关系失效分类，彻底停止对已退群/被踢群聊的每小时无效探测。
- **完整接入官方机器人与 NT 生命周期事件**：
  - 官方机器人新增监听 `FRIEND_ADD` / `FRIEND_DEL`、`GROUP_MSG_REJECT` / `GROUP_MSG_RECEIVE`、`GROUP_BOT_PROACTIVE_MSG_CHANGE`、`C2C_MSG_REJECT` / `C2C_MSG_RECEIVE` 事件，群/私聊主动消息开关关闭立即暂停、重开即刻恢复。
  - 修复 NT 事件层 `group_event` 与 `friend_event` 的 `DECREASE` 名称碰撞，拆分为独立事件 `NT_GROUP_DECREASE` / `NT_GROUP_INCREASE` / `NT_GROUP_MUTE` 与 `NT_FRIEND_DECREASE` / `NT_FRIEND_INCREASE`；NT 退群/被踢/解散与删除好友均能精准识别自身账号并即时暂停、重加自动恢复。
- **日额度 / 频率受限智能内存冷却**：识别 QQ 主动消息日额度用尽（`40034146` / `40034145` / 额度受限）与短时限流（`40034100` / `40011003` / `40034133`），自动在内存中冷却至次日零点或 60 秒后恢复，不污染数据库异常记录，避免无效刷错。

## 群禁言自动冷却与解禁即恢复

- 监听 NT 群禁言与全员禁言事件（自动忽略其他群成员的禁言通知），仅在机器人自身被禁言或开启全员禁言时自动暂停该群推送：
  - 按禁言时长持久化 `resume_after` 冷却截止时间，到期自动恢复推送；
  - 管理员提前解除禁言（`duration=0` 或全员禁言 `status=false`）时立即恢复；
  - 发送报错命中禁言关键字时同样自动进入冷却，解禁恢复后不补发禁言期间错过的旧动态与旧开播通知，全程零报错刷屏。

## WebUI「推送异常与关系管理」升级

- 「权限与风控 → 推送异常与关系」支持按 **全部 / 退群或被踢 / 非好友或被删 / 主动消息关闭 / 群禁言中** 分类筛选与关键词搜索，每条记录直观展示会话类型（群聊/私聊）、当前关联活跃订阅数、禁言剩余自动解禁倒计时与失败详情。
- 支持**单条清理订阅**、**按当前分类一键批量清理僵尸订阅**（带确认弹窗与精确数量统计，同步清理关联订阅与直播事件连接），同时保留单条**恢复推送**入口。
- 新增**关系失效超期自动清理策略**（默认 `不自动清理`，可选 `7 / 14 / 30 / 90 天`），仅清理超期的退群/非好友关系，不影响主动消息关闭与群禁言会话。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.18/bilibili-suite-2.0.18-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.18/bilibili-suite-2.0.18-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.18/bilibili-suite-2.0.18-linux-arm64.tar.gz)。
