## AI 工作台 1.2.9 / AI Workbench 1.2.9

安装包版本 / Installer version: **1.2.9.0**

> 签到清单新增管理模式：点左上角齿轮，即可添加或移除条目，下架应用不再残留。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.9.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 签到窗口左上角新增齿轮按钮，点击进入/退出管理模式，齿轮底色高亮 + 副标题提示当前状态
- 管理模式下每行右侧显示红色「移除」按钮，点击即从签到清单删除该条目；「打开应用」与勾选框同时隐藏，正常模式界面无任何变化
- 底部「从已有应用添加」在管理模式下照常可用，移除的条目随时可再加回
- 修复盲点：应用下架/移除后其签到条目永久残留，此前只能手动编辑 `signin-sites.json` 清理
- 删除写入用户目录 `%APPDATA%\ai-workbench\signin-sites.json`，程序目录与内置清单不受影响
- 版本号升级至 1.2.9.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
