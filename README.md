# AI 工作台 使用说明

[English](README.en.md) | **中文**

AI 工作台是一个 Windows 桌面启动器，把本机安装的 AI 工具集中到一个窗口里，支持分类、搜索、启动状态和每日签到清单。

## 系统要求

- Windows 10 版本 19041 或更高，或 Windows 11
- x64 系统
- 安装包已自带 .NET 运行时，不需要另外安装 .NET

## 下载

- [AIWorkbench-1.0.6.0.msix](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/AIWorkbench-1.0.6.0.msix)（87,076,420 字节）
- [AIWorkbench-dev.cer](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/AIWorkbench-dev.cer)（公开签名证书）
- [SHA256SUMS.txt](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/SHA256SUMS.txt)（文件校验值）

## 安装

### 1. 先信任签名证书

这个安装包使用自签名开发证书。没有导入证书时，Windows 会拒绝安装，并提示证书不受信任。

以管理员身份打开 PowerShell 或命令提示符，在安装包所在目录执行：

```powershell
certutil -addstore Root .\AIWorkbench-dev.cer
certutil -addstore TrustedPeople .\AIWorkbench-dev.cer
```

也可以双击 `AIWorkbench-dev.cer`，选择“安装证书” → “本地计算机” → “将所有的证书都放入下列存储” → “受信任的根证书颁发机构”，完成导入。

### 2. 安装 MSIX

双击 `AIWorkbench-1.0.6.0.msix`，在应用安装程序中点击“安装”。

如果双击没有反应，可以在 PowerShell 中执行：

```powershell
Add-AppxPackage -Path .\AIWorkbench-1.0.6.0.msix
```

### 3. 启动

安装完成后，从开始菜单搜索 **AI 工作台** 启动。

## 使用

- **自动扫描**：每次启动时会扫描开始菜单、Microsoft Store 应用和卸载注册表，自动补充识别到的 AI 工具；已有的自定义应用不会被覆盖，也不会重复添加。首次启动扫描可能需要几秒钟。
- **分类**：顶部“全部 / 编程助手 / AI 对话 / 效率工具”可以筛选；右侧可切换网格或列表。
- **添加应用**：点击“添加应用”，可选择 exe、快捷方式或 Store 应用，填写名称、路径、进程名和分类。
- **编辑 / 删除**：在应用卡片上右键，可以编辑、删除或打开所在目录。
- **签到**：点击“签到”打开清单；点“打开应用”启动对应工具，完成后手动勾选，状态按天保存。
- **搜索**：顶部搜索框按应用名称和备注过滤。
- **主题 / 托盘**：可以切换深色或浅色；关闭主窗口后应用会留在系统托盘。

## 数据位置

所有配置都保存在本机：

- 应用清单：`%APPDATA%\ai-workbench\apps.json`
- 签到状态：`%APPDATA%\ai-workbench\signin-state.json`
- 扫描日志：`%APPDATA%\ai-workbench\scan.log`

卸载应用不会自动删除这些配置；需要彻底清理时，手动删除 `%APPDATA%\ai-workbench` 即可。

## 卸载

打开“设置 → 应用 → 已安装的应用”，找到 **AI 工作台**，选择“卸载”。

## 校验文件

在 PowerShell 中执行：

```powershell
Get-FileHash .\AIWorkbench-1.0.6.0.msix -Algorithm SHA256
Get-FileHash .\AIWorkbench-dev.cer -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/SHA256SUMS.txt) 中的值。

## 说明

- 这个仓库只公开安装包，不包含源代码。
- 安装包使用自签名证书，仅适合个人分发和测试；如果要做正式的公开分发，建议换成受信任的代码签名证书，用户就不需要手动导入根证书。
- 自动扫描按 `Assets/ai-keywords.json` 的关键词识别 AI 工具；没有识别到的应用可以在“添加应用”里手动加入。
