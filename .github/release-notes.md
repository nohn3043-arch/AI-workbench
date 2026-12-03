## AI 工作台 1.2.2 / AI Workbench 1.2.2

安装包版本 / Installer version: **1.2.2.0**

> 本版修复任务栏图标唤起：窗口隐藏到托盘后，点击任务栏固定图标可正常弹出主窗口（此前静默无反应）。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.2.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 任务栏：窗口隐藏到托盘后点击任务栏图标可弹出主窗口（新增跨实例显示信号：第二实例唤醒运行中的第一实例，修复隐藏窗口句柄为 0 导致的静默失败）
- 托盘：单击托盘图标弹出主窗口（沿用 1.2.1 行为）
- 版本号升级至 1.2.2.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
