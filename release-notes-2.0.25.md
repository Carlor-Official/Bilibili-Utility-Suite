# Bilibili Utility Suite（B站综合插件）2.0.25 更新日志

发布日期为 2026 年 12 月 31 日。

本次更新围绕大规模多订阅实例的**动态推送与直播推送全链路延迟**进行深度重构，通过跨账号真实 B站关注图谱 Set-Cover 覆盖、独立 5 秒红点快车道、事件驱动即时调度、WSS / 红点单房间即时直播快检、多群并发投递与 OCR 扫描提速，在不增加风控压力且严格保持私密/充电专属凭据隔离的前提下大幅降低端到端推送延迟。

## 动态发现与投递链路极速化

- **跨账号真实关注图谱 Set-Cover 与全量公开直通**：Set-Cover 采集规划在原有个人订阅列表基础上融合各已登录 B站凭据的真实关注图谱（`portal` `followed_uids`）并按同源凭据去重，采集席位扩容至 `64` 路并配备启动期快速图谱探测；任意采集席位捕获到插件内任一被订阅 UP 主的公开新动态时立即直通投递队列（充电/粉丝专属内容仍严格执行凭据隔离，仅触发本账号调度唤醒，绝不跨会话共享载荷）。
- **独立 5 秒红点快车道与空间轮询双轨隔离**：将 `@following` 100B 轻量红点探测拆分至独立 `following_queue`（5 秒周期、零排队积压），与 WBI `space` 空间轮询队列彻底解耦；空间轮询移除冗余内嵌关注流分页拉取，并发度提升至 `24`，未覆盖活跃 UP 空间兜底周期缩短至 `8`–`16` 秒，静默 UP 封顶缩短至 `28` 秒。
- **事件驱动毫秒级队列调度与任务即时回收**：`FairPollQueue` 与 `DeliveryQueue` 升级为 `asyncio.Event` 事件驱动唤醒（消除原 250ms 轮询空窗）并在投递判重时即时回收已完成协程句柄。

## 直播开播/下播秒级快检与提示净化

- **WSS / Portal / 动态红点单房间即时快检推送**：当直播间 WSS 收到 `LIVE` / `PREPARING` 帧，或关注门户 `portal` / 动态流 `DYNAMIC_TYPE_LIVE_RCMD` 捕获开播信号时，立即触发单房间 `getRoomBaseInfo` 定向快检并并发投递群通知，无需等待 500+ 房间全量批次扫描完成；常规直播批次兜底周期同步缩短至 `5` 秒。
- **精准过滤未订阅主播的无效直播唤醒**：`portal` 在播主播协同唤醒严格收敛至插件内实际开启直播订阅且尚未处于在播状态的 UID，并内置 `45` 秒同源门户提示去重，消除非订阅关注主播引发的无效轮询唤醒。

## 多群并发投递与渲染 OCR 加速

- **多群并发推送与详情/卡片单次合并**：同一监控账号或同一主播跨多群推送时，自动合并单次动态详情拉取与长图渲染缓存，并以有界并发（`Semaphore(4)`）并行下发各群 QQ 消息（单群内仍严格保持由旧到新游标顺序）。
- **本地违规词 OCR 单次解码与扫描降采样加速**：消除 `inspect_image_bytes` 重复整图解码开销，扫描临时副本优化至 `1280px` / `921,600` 像素双线性快速降采样并将结果缓存扩容至 `256` 项，在完整保留违规词拦截能力与原图画质的同时显著缩短长图渲染耗时。

## 升级须知

- 已安装 `2.0.24` 的用户可直接在插件 WebUI 顶栏点击「在线更新」一键保留数据原地升级；较低版本可从框架插件管理页直接导入完整安装包升级。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.25/bilibili-suite-2.0.25-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0+ 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.25/bilibili-suite-2.0.25-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.25/bilibili-suite-2.0.25-linux-arm64.tar.gz)。
