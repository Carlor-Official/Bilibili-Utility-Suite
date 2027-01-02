# Bilibili Utility Suite（B站综合插件）2.0.27 更新日志

发布日期为 2027 年 1 月 2 日。

本次更新针对极速红点发现链路下**纯文字新版 Opus 动态（`DYNAMIC_TYPE_DRAW` 无图动态）与句末带省略号动态被误判隔离漏推**的问题进行了根因修复与全链路防丢包加固。

## 纯文字 Opus 动态与省略号短动态漏推根因修复

- **修复纯文字 Opus 动态在极速发现窗口内触发图片等待异常并被隔离跳过的问题**：新版 B站编辑器将纯文字动态统一归类为 `DYNAMIC_TYPE_DRAW` + `MAJOR_TYPE_OPUS`。此前无图动态在发布后前 `30` 秒内会被判定为「图文动态图片仍在同步中」，而在 5 秒红点极速发现与多订阅者并发扇出下，单条新动态会在 1 秒内耗尽全局 5 次详情重试上限并直接推进游标导致漏推。现将无显式空图片段落的结算确认窗口收敛至 `5` 秒并在首次拉取时内联平滑等待复核，同时在 JSON 接口已明确返回同步状态时不再多余抓取 Opus HTML 网页（消除由此引发的 `HTTP 302` / `HTTP 412` 风控挑战）。
- **修复句末含省略号（`...` / `…`）的短动态被误判为「仍只返回了摘要」的问题**：当原动态并非截断长文（`content_is_partial=False`）或完整专栏接口已返回结构化段落（`content_blocks`）时，不再因作者正文自然以 `...` 或 `…` 结尾而拒绝投递。

## 多订阅并发详情去重、时间窗重试与零丢包回退投递

- **多订阅者并发详情瞬态错误合并**：`DynamicSharedCollector` 对同一公开动态的瞬态详情异常实施 3 秒短时合并缓存，避免热门 UP 主多订阅者并发唤醒时在 1 秒内向 B站重复发起多次相同详情请求。
- **8 秒时间窗重试计数与详情耗尽回退投递保护**：动态详情失败计数改为按 `8` 秒时间窗口推进（窗口内多订阅者并发与新动态图片同步期内绝不提前耗尽重试次数）；即使极端网络或接口限流导致 5 个时间窗口后仍无法拉取完整详情，只要列表动态载荷本身具备有效正文/标题/图片内容，将自动回退使用列表载荷完成推送，绝不静默吞掉动态。

## 升级须知

- 已安装 `2.0.24`～`2.0.26` 的用户可直接在插件 WebUI 顶栏点击「在线更新」一键保留数据原地升级；较低版本可从框架插件管理页直接导入完整安装包升级。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.27/bilibili-suite-2.0.27-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0+ 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.27/bilibili-suite-2.0.27-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.27/bilibili-suite-2.0.27-linux-arm64.tar.gz)。
