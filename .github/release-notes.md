## AI 工作台 1.0 / AI Workbench 1.0

安装包版本 / Installer version: **1.0.6.0**

> 适用于公开版 1.0；安装包内部版本为 1.0.6.0。

### 安装 / Installation

1. 下载 `AIWorkbench-dev.cer`，以管理员身份执行：
   `certutil -addstore Root AIWorkbench-dev.cer`
   `certutil -addstore TrustedPeople AIWorkbench-dev.cer`
2. 下载 `AIWorkbench-1.0.6.0.msix`，双击安装，或执行：
   `Add-AppxPackage -Path .\AIWorkbench-1.0.6.0.msix`
3. 从开始菜单启动 **AI 工作台**。

The MSIX is signed with a self-signed development certificate. Install the included
`AIWorkbench-dev.cer` into the local machine's Trusted Root store before installing.

完整说明 / Full guide:
[中文](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.md) ·
[English](https://github.com/nohn3043-arch/AI-workbench/blob/main/README.en.md)
