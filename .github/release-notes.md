## AI 工作台 1.2.5 / AI Workbench 1.2.5

安装包版本 / Installer version: **1.2.5.0**

> 本版移除签到窗口顶部那块灰色说明区，界面更干净，其余功能不变。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.5.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 移除签到窗口顶部的灰色提示区（使用说明 + 清单文件路径），列表因此上移、可视条目更多
- 清单文件路径不再在界面常驻显示，改为写在 README 中：`%APPDATA%\ai-workbench\signin-sites.json`，改完重开窗口生效
- 签到窗口其余交互保持不变：勾选完成、打开应用、底部“从已有应用添加到清单”
- 版本号升级至 1.2.5.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
