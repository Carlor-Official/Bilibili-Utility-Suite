# B站综合插件 2.0.9

## 全套 WebUI 组件一体化重塑 & Windows Desktop 原生客户端

- **全套 UI 组件与视觉语言一体化审计修复**：
  - **彻底移除所有浏览器原生 `<select>` 与 `<datalist>`**：基于 `reka-ui` 全新构建 Atelier Studio 风格 `UiSelect`（支持分组、禁用项、键盘导航、搜索过滤 `filterable` 与动画弹层）与 Teleport 悬浮 `UiAutoComplete` 组合框，全量替换「框架账号」「B站账号」「订阅管理」「使用授权」「群聊功能」「消息模板」及全部弹窗中的原生下拉控件，彻底消除下拉箭头换行错位与风格割裂的原生黑框弹窗。
  - **修复 CSS Token 分裂**：统一 `.workspace` / `.dialog-content` / `.popover-content` / `.toast-stack` 与 `:root` 的 Atelier Studio 浅色/深色设计变量，消除按钮粗黑边框、提示条与弹窗样式不统一问题。
  - **补齐交互细节**：完善 `UiInput` 清空按钮、密码显隐切换与字数计数角标，升级主题配色弹层为全光谱色相滑块 + 一键预设色板，美化 `<details>` 折叠面板与 `UiTooltip` 悬浮提示。
- **新增 Windows Desktop 桌面端（`bilibili-suite-2.0.9-windows-amd64.zip`）**：
  - 参考 Mengka Desktop 架构基于 **Rust + Tauri v2** 构建原生无边框桌面外壳（`BilibiliSuite-Desktop.exe`），集成自定义 32px 标题栏、16:10 比例窗口适配、单实例唤醒、系统托盘（显示主窗口 / 浏览器打开 / 日志目录 / 当前用户开机自启）、关闭确认弹窗（最小化托盘或安全退出）与自动检测端口/首启自动填初始化令牌。
  - 内置官方便携式 Python 3.12 运行时与全量依赖库，无需手动安装 Python 环境，支持通过 Windows 命名事件 `Local\BilibiliSuiteGracefulShutdown-<pid>` 优雅刷盘退出 SQLite。
