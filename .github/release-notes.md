## One Step Less 1.3.7 / 工具卡片统一为「名称 + 厂商」

安装包版本 / Installer version: **1.3.7.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.7.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **工具卡片统一为「工具名称 + 厂商」**：AI 应用的网格卡片与列表卡片始终只显示工具名称和厂商两行信息，任何窗口宽度下都不会再隐藏厂商
- **列表卡片改为两行排版**：名称在上、厂商在下，两列窄卡片下名称不再被厂商文字挤没或截断成「T..」
- **「备注」改为「厂商」**：添加 / 编辑应用对话框里的备注栏改名为厂商栏（继续保存在 `apps.json` 原有字段中，老数据不受影响），搜索框提示同步改为「搜索名称或厂商…」
- 包含 1.3.6 的全部改动：更慢的滚轮手感（32 DIP + EaseFactor 0.09）、1.3.5 的列表始终至少两列与 `ELECTRON_RUN_AS_NODE` 修复、1.3.4 的网页签到按站点自定义

### 说明 / Notes

- 已有应用的旧备注文字会原样显示在卡片第二行，可右键「编辑」在「厂商」栏改成正式厂商名称
- 配置文件里的旧字段 `listColumns` 会被忽略，无需手动清理

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.7.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。