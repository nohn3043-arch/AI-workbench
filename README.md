# AI 工作台 / AI Workbench

**中文** | [English guide](README.en.md)

A Windows desktop launcher that puts your local AI tools in one place.
一个把本机 AI 工具集中到一处的 Windows 桌面工作台。

[中文使用说明](README.zh-CN.md) · [English guide](README.en.md)

## Download / 下载

- [Latest release](https://github.com/nohn3043-arch/AI-workbench/releases/latest)
- [AI Workbench 1.0.6.0 (MSIX)](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/AIWorkbench-1.0.6.0.msix) — 87,076,420 bytes
- [Public signing certificate](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/AIWorkbench-dev.cer)
- [SHA-256 checksums](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/SHA256SUMS.txt)

> This build is signed with a self-signed development certificate. Install the included
> `AIWorkbench-dev.cer` into the local machine's Trusted Root store before installing the MSIX.
> 此安装包使用自签名开发证书，安装前需要先把附带的证书导入“本地计算机 → 受信任的根证书颁发机构”。

## Install / 安装

1. Install the certificate as administrator:
   `certutil -addstore Root AIWorkbench-dev.cer`
   `certutil -addstore TrustedPeople AIWorkbench-dev.cer`
2. Double-click `AIWorkbench-1.0.6.0.msix`, or run:
   `Add-AppxPackage -Path .\AIWorkbench-1.0.6.0.msix`
3. Launch **AI 工作台** from the Start menu.

See [中文使用说明](README.zh-CN.md) or [English guide](README.en.md) for details.

## What it does

- Scans the Start menu, Microsoft Store apps and uninstall registry entries at launch.
- Recognizes AI tools, removes duplicates, and keeps your existing custom list.
- Category filters, search, grid/list view, launch status and a daily sign-in checklist.
- All data stays local in `%APPDATA%\ai-workbench`.

This repository hosts the public installer only; source code is not included.
