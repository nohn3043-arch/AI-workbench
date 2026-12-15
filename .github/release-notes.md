## One Step Less 1.3.4 / 网页签到可按站点自定义

安装包版本 / Installer version: **1.3.4.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.4.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **网页签到可按站点开关**：编辑网页时新增「该站有签到福利」勾选（默认开）。很多 AI 站没有签到——取消勾选后该站不再进网页签到清单、不参与一键签到、卡片也不显示「今日已签」角标
- **签到按钮文字可自定义**：每个网页新增「签到按钮文字」输入框，逗号 / 空格分隔（如 `每日登录,领积分`）；留空沿用默认的 `签到 / 领取 / 打卡`
- 网页签到窗口提示随清单变化：没有可签到的站点时提示去「编辑网页」里勾选
- 沿用 1.3.3 的 39 px 窄图标条与侧边栏隐藏 / 显示；1.3.2 的 Web-AI 模块

### 说明 / Notes

- 新字段存在 `web-apps.json` 里（`signinEnabled`、`signinKeywords`），旧数据缺省按「有签到、默认关键词」处理，无需迁移
- 需要更复杂的按钮逻辑时，仍可在「编辑网页」的「签到脚本」里写完整脚本（留空即用通用脚本）
- 安装包自带 .NET 运行时；内置网页功能需要系统已安装 Microsoft Edge WebView2 运行时

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.4.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。
