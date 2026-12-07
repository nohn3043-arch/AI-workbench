## AI 工作台 1.2.8 / AI Workbench 1.2.8

安装包版本 / Installer version: **1.2.8.0**

> 把签到窗口底部“从已有应用添加到清单”那一块从灰底改成白底描边卡片，与上方条目卡一致。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.8.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 添加区背景由 `SoftBrush`（#0D000000 灰）改为 `CardBgBrush`，并加上 1px `BorderBrush` 描边，视觉上与上方的签到条目卡同为白底卡
- 圆角仍为 12，内边距 14,12；下拉、蓝色“添加”按钮维持 1.2.7 的样式
- 深色主题下自动跟随 `CardBgBrush`/`BorderBrush`，不会出现浅色块
- 版本号升级至 1.2.8.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
