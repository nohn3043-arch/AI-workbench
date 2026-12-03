## AI 工作台 1.2.1 / AI Workbench 1.2.1

安装包版本 / Installer version: **1.2.1.0**

> 本版修复任务栏交互：最小化后点击任务栏图标可正常还原并前置窗口；托盘图标单击即弹出主窗口。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.1.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 任务栏：最小化后点击任务栏图标可正常还原并前置窗口（修复无边框窗口 GlassFrameThickness=0 导致的还原失效，并增加 SC_RESTORE 兜底钩子）
- 托盘：单击托盘图标即弹出主窗口（沿用 1.2.0 行为）
- 版本号升级至 1.2.1.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
