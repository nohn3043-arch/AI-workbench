## AI 工作台 1.2.6 / AI Workbench 1.2.6

安装包版本 / Installer version: **1.2.6.0**

> 本版把签到清单底部“从已有应用添加到清单”那一块做圆润：自绘圆角下拉、圆角按钮，并顺手修掉了下拉收起时显示类名的问题。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.6.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 新增全局圆角 `ComboBox` 模板：9px 圆角、悬停/展开时描边变浅蓝、下拉面板带圆角与投影、选项高亮为圆角块
- 签到窗口的“从已有应用添加到清单”整块对齐：内边距 14,12、圆角 12，下拉与“添加”按钮统一 34px 高
- 修复下拉收起时显示 `AIWorkbench.Models.AppEntry` 类名的问题：`AppEntry` 增加 `ToString()` 返回应用名，下拉收起态与列表项都显示中文名称
- 去掉下拉项的虚线焦点框，展开/收起的视觉更干净
- “添加应用”编辑窗口里的“类型”下拉同步变为圆角样式，与应用整体风格一致
- 版本号升级至 1.2.6.0

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
