# B站综合插件 2.0.7

## 功能补齐与性能优化

- **WebUI 订阅审批全链路补齐**：
  - 在「订阅管理 → 待审批申请」点击同意或拒绝时，复用与聊天指令一致的完整审批流水线（`decide_subscription_approval_from_webui`）：审批通过前强制校验申请人 B站登录有效性、群订阅数量上限，自动拉取最新动态游标或直播间基线，写入订阅与粉丝牌索引，实时同步直播弹幕连接，并向对应群聊发送审批结果通知卡片。
  - 待审批申请列表与 Bark 列表补齐真实创建时间/更新时间解析，不再显示「未记录」。
- **`/api/management` 按 Tab 拆接口 + 服务端分页/搜索**：
  - 新增 `section`（`bili-accounts` / `subscriptions` / `group-auth` / `private-auth` / `administrators` / `bark` / `account-options`）、`page`、`page_size`、`q`、`kind`、`status` 查询参数，每个管理页仅查询并传输当前页的 12 条数据，切页和搜索不再一次性全量拉取上千条 B站账号与订阅记录（同时保留不传 `section` 时的兼容全量返回）。
  - 「添加订阅」弹窗的凭据所属用户改用轻量可检索 `account-options` 接口，消除近千账号下原生下拉框卡顿；B站账号页的订阅计数现已涵盖动态、直播、大航海、送礼、番剧与装扮监控全类型。
