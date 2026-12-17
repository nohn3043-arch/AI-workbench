## One Step Less 1.3.6 / 滚轮手感再调慢

安装包版本 / Installer version: **1.3.6.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.6.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **滚轮手感再放慢**：每个滚轮刻度由 52 DIP 降到 **32 DIP**，缓出系数由 0.18 降到 **0.09**（每 15 ms 一帧向目标逼近 9%），单格滚动约 0.5 秒滑停，更接近豆包 / ChatGPT 那种“每次只动一点点”的手感；AI 应用与 Web-AI 的网格、列表视图都生效
- 包含 1.3.5 的全部改动：列表视图始终至少两列（`CardGridPanel.MinColumns=2`）、移除个性化里的「列表模式列数」选项、启动 Electron 类应用时清除 `ELECTRON_RUN_AS_NODE`
- 沿用 1.3.4 的网页签到按站点自定义、1.3.3 的 39 px 侧边栏与 1.3.2 的 Web-AI 模块

### 说明 / Notes

- 滚动速度常量在 `SmoothScroll.cs`：`WheelStep`（每格距离）、`EaseFactor`（越小越慢），可按喜好继续微调
- 配置文件里的旧字段 `listColumns` 会被忽略，无需手动清理

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.6.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。