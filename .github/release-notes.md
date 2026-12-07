## AI 工作台 1.2.3 / AI Workbench 1.2.3

安装包版本 / Installer version: **1.2.3.0**

> 本版把签到清单从程序内置常量改为外置 JSON，可在不重新编译、不重新安装的前提下直接增删条目。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.3.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 签到清单外置：改为读取 `%APPDATA%\ai-workbench\signin-sites.json`（缺省时用程序目录 `Assets\signin-sites.json`，再缺省时回退内置清单）；改完 JSON 重开签到窗口即生效，无需重新编译或打包
- 签到清单支持 `enabled: false`，可临时隐藏条目而不删除
- 签到窗口内直接显示当前清单文件路径
- 清单调整：移除 Qoder CN，新增「商汤小浣熊」（`appId=raccoon`）
- 版本号升级至 1.2.3.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
