## AI 工作台 1.2.4 / AI Workbench 1.2.4

安装包版本 / Installer version: **1.2.4.0**

> 本版在签到窗口内加入“从已有应用添加到清单”的入口，并修复发布流程的版本说明错位问题。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.4.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 签到窗口底部新增“从已有应用添加到清单”：下拉列出尚未加入清单的应用，点“添加”即写入 `%APPDATA%\ai-workbench\signin-sites.json`，当场刷新列表
- 签到清单支持按 `appId` 与已有应用条目绑定，添加后“打开应用”可直接启动对应工具
- 发布流程：`Release` 工作流新增手动触发（`workflow_dispatch`，需选择版本标签），可在自动触发异常时补发
- 发布流程：说明同步工作流改为按 `release-notes.md` 里的版本号定位对应标签，不再覆盖“最新一条 release”，此前导致的 v1.2.0 / v1.2.1 说明错位已修正
- 版本号升级至 1.2.4.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
