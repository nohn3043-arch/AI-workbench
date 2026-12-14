## One Step Less 1.3.0 / 更名版本

安装包版本 / Installer version: **1.3.0.0**

> **正式更名：AI 工作台 → One Step Less**（原名 ai-workbench / AI Workbench）。
> 老用户升级后配置自动迁移，无需重新设置。

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.0.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **正式更名 One Step Less**：应用名、安装目录、程序名（OneStepLess.exe）、数据目录（`%APPDATA%\one-step-less`）全部更新
- **配置自动迁移**：首次以新名启动时，发现旧目录（`%APPDATA%\ai-workbench`）会整体搬移——应用清单、签到状态、设置原样保留
- 删除「固定到任务栏」功能（含启动后的固定提示），精简工具栏
- 新增「个性化设置」窗口：主题强调色 7 种预设、图标颜色样式可选（承接 1.2.17）
- 应用编辑拆为独立窗口；主窗口布局优化，窗口变窄时自动切换紧凑布局
- 更换安装器 AppId：全新应用身份，升级后与旧版「AI 工作台」在卸载列表中并存，旧版可自行卸载
- 构建目标从 .NET 10 回到 .NET 8（自包含发布，对使用者无差别）

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.0.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。
