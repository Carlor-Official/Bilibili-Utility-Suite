# Bilibili Utility Suite（B站综合插件）2.0.21 更新日志

发布日期为 2026 年 12 月 29 日。

本次更新对使用最密集的**动态推送**与**直播推送**双核心链路实施下一代低延迟负载均衡架构升级：彻底根治云机房直播批量接口 `HTTP 412` 熔断问题，大幅瘦身常驻弹幕 WebSocket 连接数，并通过红点前置探针、集合覆盖选号、发现即直推（Fast-Path）、UID 级冷热分层与稳态渲染缓存，在显著降低 API 风控压力与系统开销的同时将推送延迟压缩至秒级。

## 直播推送链路升级（零 412 全局批量 + 按需共享 WSS）

- **`xlive/web-room/v1/index/getRoomBaseInfo` 全局房间池批量引擎**：将直播状态扫描主通道切换至云机房零 `HTTP 412` 的 `getRoomBaseInfo` 接口（单次并发聚合 60 个唯一 `room_id`，复用长连接池），500+ 订阅直播间全量扫描仅需数次批量请求、百毫秒级完成，结合 8 秒基础周期与 WSS/`portal` 信号秒级唤醒，终结旧接口 412 熔断导致的退化排队；开/下播渲染长图时自动按需补齐并 6 小时缓存主播高清头像。
- **方案 B 按需单房单连弹幕 WebSocket + 异常房指数退避**：
  - 默认启用订阅池单房间全局单条 WSS 多路复用，消除同房间多订阅者重复建连与旧版 `canary` 影子双连；
  - 仅对**当前在播房间、下播 30 分钟内热房间、开启舰长/礼物监控房间以及近 7 天开播过的活跃主播**维持常驻 WSS，长期未开播冷房间零空闲 WSS 开销（开播后自动挂载）；
  - 对封禁或失效直播间（连续 `getDanmuInfo` 失败）引入最高 30 分钟指数退避，消除高频无效重连日志。

## 动态推送链路升级（红点探针 + Fast-Path 直推 + 冷热分层）

- **`feed/all/update` 100B 红点前置探针 + `portal` 动直双联动 + 贪心集合覆盖**：通过贪心集合覆盖算法自动挑选高覆盖度订阅账号（最高 24 路，12 秒周期），优先调用 ~100 Bytes 的 `feed/all/update` 检查 `update_num` 红点（无新动态时直接跳过百 KB 级 `feed/all` 拉取），并周期结合 `web-dynamic/v1/portal` 零额外成本同步捕捉关注主播开播信号。
- **Fast-Path 发现即直推 & 跨会话公开动态安全共享**：
  - 关注流或主采集账号一旦捕获新动态，直接投递 `DeliveryQueue`（8 并发）并向同订该 UP 的其他健康订阅会话扇出，彻底消除二次排队拉取 `feed/space` 的等待耗时；
  - **严格权限隔离边界**：普通公开动态一次拉取 `detail` 全群共享复用；**充电专属 / 粉丝专属动态**严格隔离，始终由各订阅者自身 Cookie 独立鉴权获取。
- **UID 级主采集去重 + Hot / Warm / Cold 冷热自适应调频**：对未被关注流覆盖的 UP 按唯一 `uid` 选举单主采集账号轮询 `feed/space`，并按最近活跃度动态分档（Hot 活跃/在播 `18s`、Warm 近 14 天活跃 `40s`、Cold 静默/已覆盖 `90s`、从属备份核验 `240s`），正常态下图文 `opus/feed/space` 对账周期收敛至 30 分钟（`space` 降级时立即接管）。
- **稳态渲染缓存指纹修复**：修复动态长图缓存因 B站返回相对时间文案（如 `"1分钟前"` → `"3分钟前"`）变化而跨分钟击穿重绘的问题，改为稳定分钟级时间戳桶并将缓存容量扩容至 64 张 / 96MB，实现热门动态 **1 次下载 + 1 次 OCR + 1 次渲染传图 → 全群毫秒级复用直发**。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件（旧版实验遗留的 `v1 canary` `subscriber_pool.json` 会在启动时自动无缝升级至 `v2` 全量优化配置）。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.21/bilibili-suite-2.0.21-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.21/bilibili-suite-2.0.21-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.21/bilibili-suite-2.0.21-linux-arm64.tar.gz)。
