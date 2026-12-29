# Bilibili Utility Suite（B站综合插件）2.0.22 更新日志

发布日期为 2026 年 12 月 29 日。

本次更新对插件 WebUI 进行全量样式重构，全面对齐 **Mengka 框架最新前端设计系统**，实现宿主控制台与插件管理端在配色体系、容器语言、交互控件与响应式过渡动效上的一体化体验，同时完整保留既有菜单结构、配置项与 Windows 桌面客户端集成。

## 框架同源 OKLCH 主题系统与宿主联动

- **8 款官方品牌主题色全量同步**：内置与框架完全一致的 OKLCH 品牌色板（`少女粉`、`绯红`、`琥珀`、`翠绿`、`青碧`、`靛蓝`、`紫罗兰`、`石墨`），默认采用标志性 `少女粉` 配色，并在顶栏新增微缩线框图明暗模式与品牌色实时预览面板。
- **宿主框架无感联动**：同源托管打开时自动共享 `mengka-color-mode` 与 `mengka-theme-color` 状态并读取框架站点配色，在宿主控制台切换明暗外观或品牌色后，插件管理页实时同步生效。
- **平滑过渡动效**：复刻框架明暗模式切换的 `ViewTransition` 圆形扩散动效与主题色切换的原地平滑色彩插值，并对开启系统“减少动态效果”的环境自动降级为瞬时切换。

## 内嵌卡片工作区壳层与统一容器控件

- **框架同款内嵌工作区与分组侧栏**：升级为框架 `admin-layout` 内嵌圆角工作区画布、紧凑分组侧边导航（高亮柔和胶囊与 `1px` 内描边）、底部管理员身份铭牌及顶栏 `控制台 / 当前页面` 面包屑与全局机器人快捷切换器。
- **页头、概览卡片与表格容器统一**：全页面统一配备 `42×42` 圆角品牌色图标页头；运行概览升级为框架同款通道授权健康度进度条与带右下角微水印的线性微渐变指标卡；全部卡片、表格表头、弹窗与分段标签切换器统一为 `18px` 面板圆角与 `10px` 控件圆角规范，全站零原生 `<select>` 下拉。
- **移动端悬浮毛玻璃胶囊底栏与居中登录页**：移动端（`<= 760px`）新增框架同款悬浮毛玻璃胶囊快捷底栏与抽屉侧栏；独立部署与 Windows 桌面端登录/初始化页重构为框架居中光晕卡片风格。

## 升级须知

- 升级前请备份并保留原有配置和数据。托管运行时从框架的插件管理页直接导入完整安装包，完成后启动插件。
- [Windows x64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.22/bilibili-suite-2.0.22-windows-amd64.zip) 用户可在支持 Windows 原生 IPC 的萌卡 NT 3.7.0 中直接导入 ZIP。桌面独立运行时请完整解压后启动 `BilibiliSuite-Desktop.exe`。
- Linux 托管导入请使用萌卡 NT 3.5.3 或更高版本。运行 `uname -m`，显示 `x86_64` 时下载 [Linux amd64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.22/bilibili-suite-2.0.22-linux-amd64.tar.gz)，显示 `aarch64` 或 `arm64` 时下载 [Linux ARM64](https://github.com/Carlor-Official/Bilibili-Utility-Suite/releases/download/2.0.22/bilibili-suite-2.0.22-linux-arm64.tar.gz)。
