## One Step Less 1.3.5 / 列表视图始终至少两列

安装包版本 / Installer version: **1.3.5.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.5.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **列表视图始终至少两列**：列表卡片布局的列数下限锁死为 2，窗口拉到最窄（700 px）也保持两列，不再退回单列；AI 应用与 Web-AI 两个列表同步生效
- 修复此前“列表模式列数 = 两列”的设置在窄窗口下不生效的问题（面板最小列宽一直停留在旧默认值 430，宽度不足约 920 就只剩一列）
- 个性化设置里移除已无意义的「列表模式列数」单列 / 两列选项
- **滚轮滚动变慢变顺**：每个滚轮刻度只滚动 52 DIP，再用约 0.2 秒的缓出动画补完（类似豆包 / ChatGPT 的手感）；AI 应用与 Web-AI 的网格、列表视图都生效
- 修复从 One Step Less 启动 Electron 类应用时，继承的 `ELECTRON_RUN_AS_NODE` 环境变量导致目标应用被降级为 Node 模式而静默秒退的问题
- 沿用 1.3.4 的网页签到按站点自定义、1.3.3 的 39 px 侧边栏与 1.3.2 的 Web-AI 模块

### 说明 / Notes

- 仍需要留出至少 700 px 的窗口宽度（应用最小宽度）；两列时每张列表卡片约 305–316 DIP 宽，备注文字会按剩余空间自动省略
- 配置文件里的旧字段 `listColumns` 会被忽略，无需手动清理

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.5.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。