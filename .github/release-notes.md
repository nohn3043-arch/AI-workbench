## One Step Less 1.3.8 / 快捷方式按目标匹配、更新与保存修复

安装包版本 / Installer version: **1.3.8.0**

### 安装 / Installation

1. 下载 `OneStepLess-Setup-1.3.8.0.exe`。
2. 双击运行，跟随向导选择语言与安装目录（默认用户目录，可自选）。
3. 完成安装后从开始菜单或桌面快捷方式启动 **One Step Less**。

Installer is a self-contained EXE (Inno Setup). No certificate import and no separate
.NET runtime are required. Just double-click and follow the wizard.

### 本版更新 / What's new

- **快捷方式解析改为按目标路径匹配**：不再按应用名查找同名快捷方式；只有快捷方式的目标与配置的 exe 路径完全一致、且未填写启动参数时，才借用该快捷方式的参数。Antigravity / Gemini 等脚本入口不会再被其他快捷方式替换，AStudio、LobsterAI 等按 exe 直接启动，Tabbit 等不同名快捷方式也能按目标命中
- **更新流程修复**：检查更新失败与「已是最新版本」分开提示；下载安装包时按 Release 的 `SHA256SUMS.txt` 校验；改为先退出程序、再由退出钩子延迟启动静默安装器
- **保存与扫描修复**：配置 / 网页清单写入失败时提示错误而不再导致程序崩溃；启动扫描结果与最新清单合并后再保存，不再覆盖扫描期间的用户编辑
- 包含 1.3.7 的全部改动：工具卡片只显示名称 + 厂商、列表卡片两行排版、备注改厂商栏

### 说明 / Notes

- 快捷方式匹配只比较目标可执行文件，快捷方式叫什么都不影响匹配结果
- 配置里的 `args` 非空时始终以配置为准，不会被快捷方式参数覆盖

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/One-step-less/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/One-step-less/blob/main/README.en.md)

### 校验 / Checksum

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.8.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)。
