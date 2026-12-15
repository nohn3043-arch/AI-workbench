## One Step Less 1.3.3 / 窄图标侧边栏

安装包版本 / Installer version: **1.3.3.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.3.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **侧边栏收窄为 39 px 纯图标条**：不再占掉一整列文字宽度，横向空间还给主界面
- **侧边栏可隐藏 / 显示**：点标题栏按钮收起或唤出，隐藏状态持久化，重启后保持上次的选择
- 修复静默安装（`/VERYSILENT`）不创建开始菜单快捷方式的问题
- 沿用 1.3.2 的 Web-AI 模块：侧边栏切换「AI 应用 / Web-AI」、网页清单与图标自定义、网页签到

### 说明 / Notes

- 侧边栏图标条为 1.3.3 新布局；若习惯旧样式，隐藏状态下不影响功能
- Web-AI 数据位置：`%APPDATA%\one-step-less\web-apps.json`（网页清单）、`web-icons\`（自定义图标）、`web-signin-state.json`（签到状态）
- 安装包自带 .NET 运行时，无需单独安装；内置网页功能需要系统已安装 Microsoft Edge WebView2 运行时

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.3.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。
