## AI 工作台 1.2.17 / AI Workbench 1.2.17

安装包版本 / Installer version: **1.2.17.0**

> 新增「个性化设置」：主题强调色与图标样式可选。本版合并了 1.2.11 – 1.2.16 的连续迭代。

### 安装 / Installation

1. 下载 `AIWorkbench-Setup-1.2.17.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **AI 工作台**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard; you can choose the
install directory yourself.

### 本版更新 / What's new

- 新增「个性化设置」窗口：主题强调色 7 种预设（默认蓝 / 紫 / 绿 / 橙 / 红 / 粉 / 青），图标颜色样式可选
- 应用添加 / 编辑拆为独立编辑窗口，流程重整
- 主窗口布局优化，窗口变窄时自动切换紧凑布局
- 版本号升级至 1.2.17.0（涵盖 1.2.11 – 1.2.16 的连续迭代；服务层与数据格式无变化，配置直接沿用）

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\AIWorkbench-Setup-1.2.17.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/SHA256SUMS.txt)。
