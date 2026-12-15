## One Step Less 1.3.2 / Web-AI 模块

安装包版本 / Installer version: **1.3.2.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.2.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **新增 Web-AI 模块**：左侧侧边栏在「AI 应用」与「Web-AI」之间切换，两个模块各自保留工具栏、列表 / 网格状态，重启后回到上次所在模块
- **Web-AI 独立工具栏**：添加网页、签到、列表 / 网格；网页清单与桌面应用清单分开存放，互不影响
- **网页卡片图标自定义**：上传图片、抓取站点图标、清除；卡片右键可随时更换或清除图标
- **网页签到自动化**：在后台 WebView2 中查找并点击「签到 / 领取 / 打卡」，支持单站签到与一键签到；登录一次后保留会话。验证码、扫码、短信二次验证等仍需人工完成
- **AI 应用图标重做**：正方形切成四块、中间留细缝，鼠标悬停或模块选中时四块轻微错位再回位，不会散开
- **预置 12 个网页 AI**：ChatGPT、Claude、Gemini、豆包、通义千问、腾讯元宝、智谱清言、文心一言、Kimi、商汤小浣熊、DeepSeek、即梦
- 修复工具栏右侧按钮贴到窗口边缘的问题；搜索框占位文字随模块切换

### 说明 / Notes

- 网页签到依赖登录态：先在「签到」窗口点「打开」登录一次，之后可一键签到
- Web-AI 数据位置：`%APPDATA%\one-step-less\web-apps.json`（网页清单）、`web-icons\`（自定义图标）、`web-signin-state.json`（签到状态）
- 安装包自带 .NET 运行时，无需单独安装；内置网页功能需要系统已安装 Microsoft Edge WebView2 运行时（Windows 11 与大多数新版 Windows 10 已自带）

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.2.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。
