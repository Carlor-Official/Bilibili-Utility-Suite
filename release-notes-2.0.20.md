# Bilibili Utility Suite（B站综合插件）2.0.20 更新日志

发布日期为 2026 年 12 月 28 日。

本次更新全面升级**官方机器人群聊主动消息预检与权限引导体验**：接入 QQ OpenAPI 官方群机器人状态与群信息接口，实现已开启群聊零探测刷屏、未开启群聊实时诊断并精准 `@ 本群群主` 的 3 步指引，同时彻底消除后台恢复轮询在开关未开启期间重复发送探测消息触发 `40034105` 的问题。

## 官方机器人主动消息无感预检与精准引导

- **订阅前无感校验（零测试消息刷屏）**：新增 `ob_get_group_bot_state`（`GET /v2/groups/{target}/bot_state`）接口能力，在官方机器人群聊订阅动态/直播或点击恢复检测前，优先静默查询本群 `allow_proactive_msg` 状态；已开启时直接放行并清除过期暂停记录，不再向群里额外发送“主动消息权限检测通过”测试卡片。旧版框架或接口不可用时自动无缝回退至原有探测逻辑。
- **实时权限诊断 + 精准 `@ 本群群主`**：当检测到 `allow_proactive_msg = false` 时，不发送会报错的主动探测消息，而是即时展示当前本群两项核心设置状态（**「机器人主动在群聊内发言」** 与 **「机器人可获取的群聊消息范围」**），并通过 `ob_get_group_info`（`GET /v2/groups/{target}/info`）动态获取并 `@ 本群群主`（若触发者本人即为群主，自动切换为直接引导文案）。
- **贴合手机 QQ 9.5 真实界面的 3 步开启指引 + 一键无感重试**：提示卡片明确引导群主/群管理点击**本条消息左上角的机器人头像**进入本群机器人主页（带「加入该群」标识）→ 点击右上角 **⚙️ 齿轮图标** → 打开 **「机器人主动在群聊内发言」** 开关（并建议将 **「机器人可获取的群聊消息范围」** 设为 **「获取群内全部消息」**）；完成后点击卡片底部 **`重新检测并继续`** 即可无感校验并自动继续当前订阅操作。
- **后台恢复轮询零 `40034105` 噪声 & 状态自愈**：
  - 后台定时恢复轮询优先调用 `ob_get_group_bot_state` 静默检查：开关仍未开启时直接保留退避，**不再发送主动探测消息触发 `40034105`**；群主开启开关后自动静默恢复推送；若接口返回 `40011028` / `11293` / `40034101`（机器人已退群），立即切换为「群关系失效」暂停并停止后续轮询。
  - 若群主已在后台开启开关，群内触发普通菜单指令前会自动通过无感核验并立即恢复推送，不再弹出过期的暂停提示卡片。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件（插件清单已声明 `ob_get_group_bot_state` 与 `ob_get_group_info` 动作，萌卡 NT 3.8.6+ 重启后自动生效）。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.20/bilibili-suite-2.0.20-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.20/bilibili-suite-2.0.20-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.20/bilibili-suite-2.0.20-linux-arm64.tar.gz)。
