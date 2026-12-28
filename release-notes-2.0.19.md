# Bilibili Utility Suite（B站综合插件）2.0.19 更新日志

发布日期为 2026 年 12 月 28 日。

本次更新优化**全局管理员订阅审核流程**：同一个 B站 UID 审核通过一次后，后续任意群聊或私聊申请订阅该 UID 将自动默认通过，不再重复打扰管理员反复审核，同时支持管理员一键撤回。

## 同 UID 自动免审与一键撤回

- **一次审核，后续默认通过**：全局管理员（或 WebUI 管理员）审核通过某个 B站 UID 后，系统自动将该 UID 记入已审记录（首次启动时自动从历史已同意审批记录回填，自动跳过云黑 UID）。后续其他群聊或私聊再次申请订阅该 UID 时直接默认通过并写入订阅，不再积压待审批队列。
- **群内正常通知 + 管理员精简回执**：
  - 发起订阅的群聊或私聊照常收到「订阅申请已同意」通知卡片与订阅列表入口；
  - 私聊发送给全局管理员的卡片简化为「B站订阅默认通过」通知，仅展示核心申请信息与 **`用户信息`**、**`撤回通过`** 两个快捷按钮。
- **一键「撤回通过」与安全联动**：
  - 管理员点击 **`撤回通过`**（支持无原因一键直撤，也支持手动指令 `撤回订阅通过 <申请编号> [原因]`）后，原子取消目标会话的本次订阅（不影响同一 UID 其他类型的已有订阅）、向原会话发送撤回通知，并立即移除该 UID 的后续免审资格，下次申请自动恢复人工审核；
  - 若某 UID 被加入云黑名单，系统自动同步撤销其免审资格，后续即便解禁也需重新人工审核。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.19/bilibili-suite-2.0.19-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.19/bilibili-suite-2.0.19-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.19/bilibili-suite-2.0.19-linux-arm64.tar.gz)。
