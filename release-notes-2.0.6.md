# B站综合插件 2.0.6

## 核心修复：彻底消除 `#/accounts` 账号列表闪烁与全插件深度审计修复

### 1. `#/accounts` 账号列表固定与无闪烁刷新
- **止住未接入 / 暂停账号引发的 `get_bot_list` IPC 风暴**：修复 `_handle_incoming_event` 对未加入 `allowedAppIds` 或处于「待选协议 / 离线暂停」的账号每次收到群消息都触发 `refresh_bots()` 的问题，并串行化 `refresh_bots()` 消除并发竞态。
- **确定性固定排序与稳定昵称**：在后端 `refresh_bots()` 与 `_bot_status_entries()` 对所有账号与协议按固定键排序（官机优先，再按数字账号升序），消除 Go `map` 随机序导致的卡片跳动与昵称翻跳；已停用账号不再泄漏为「待框架接入」幽灵卡片。
- **WebUI 差异化轮询与防覆盖**：`ConsoleApp.vue` 改为串行 `setTimeout` 轮询（页面隐藏自动暂停、接口禁止缓存），仅在 `bots` / `accountRouting` 实际变化时才更新响应式数组；`AccountRouting.vue` 增加单行 `dirty` 保护避免下拉框未保存选项被轮询覆盖，并在保存后等待刷新完成再解锁按钮；「刷新账号」支持 `?refresh=1` 主动同步框架在线列表。

### 2. 全插件代码审计发现的严重与高危问题修复
- **WebUI 静态文件安全加固**：修复 `serve_spa_file` 前缀校验未带路径分隔符与反斜杠穿越风险，改用 `Path.is_relative_to()` 并拒绝符号链接；托管模式空令牌改为 fail-closed，登录 PBKDF2 校验移至后台线程并仅对本地反代信任 `X-Forwarded-For`。
- **修复 B站账号解绑静默失效**：`account_delete` 改为删除真实存储键 `bilibili_user_credentials_v1` 并清理对应扫码会话。
- **修复 Bark 绑定崩溃**：修复 `bark_bind` 访问不存在属性 `ep.host` / `ep.device_key` 导致 `AttributeError` 的问题。
- **修复 `channel:<id>` / `__c2c__:<id>` 订阅更新与删除失配**：传递显式 `group`/`uid`/`target_number` 并改用右侧切分，同时在 `bridge.py` 支持 `channel:` 频道推送与 NTQQ 键盘链接可读降级。
- **修复群功能 WebUI 与运行时键名失配**：对齐 `dynamic_block_words`（动态屏蔽词）、`gift_minimum_gold`（送礼门槛元转金瓜子）与四项装扮/收藏集通知 `*_owner_openid`，并修复清空数字框传 `null` 触发 HTTP 500。
- **修复框架断连永久吞推送与大航海/送礼 `@全体` 丢失**：断连预发送拒绝不再被误标为终态 `uncertain` 永久隔离；为 `_LiveStreamTarget` 补齐 `mention_all` 槽位并在池化投递链路透传。
- **修复多协议热切换与官机授权 UIN 清空**：切换同一 QQ 的协议时改为干净重启 worker 排空旧队列；`update_config` 支持 `replace_keys` 确保清空 `botUinMap` 生效，设置新 UIN 后立即拉起授权校验。
- **修复 NTQQ 协议 v2 锁死与多项前端闪烁/竞态**：NTQQ 开启协议 v2 时在提示文本展示完整同意口令；`BotManagement.vue` 改为非破坏性刷新（保表、保展开、保当前页码、不因瞬时轮询关闭弹窗或清空 `localStorage`）；`ObSuitePanel.vue` 修复切换账号竞态串扰；`ConsoleApp.vue` 兼容默认 `imageHostProvider: "local"`、直链打开不再闪现概览页并修复 `.account-card-accent` 样式。

### 3. 性能与稳定性优化
- `mengka_runtime/state.py` 启用 WAL 模式、单次建表缓存、解密配置内存缓存与 7 天回执定期清理。
- `NTExtensionStore` 补齐 `busy_timeout=30000` 与初始化锁，WebUI 复用插件存储实例消除重复建表 DDL；`collect_runtime_metrics` 增加 5 秒缓存。
- `content_filter.py` 缓存编译正则，`live_events.py` 单帧仅解压/解析一次，`image_content_guard.py` 缓存 SSLContext 并固定 OCR 目录路径，`subscriber_pool_runtime.py` 异常分支增加退避防空转。
