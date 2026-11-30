# AI Workbench User Guide

[中文](README.zh-CN.md) | **English** | [Home](README.md)

AI Workbench is a Windows desktop launcher that keeps your local AI tools in one place, with categories, search, running status and a daily sign-in checklist.

## Requirements

- Windows 10 build 19041 or later, or Windows 11
- x64 system
- The MSIX is self-contained; no separate .NET runtime is required

## Download

- [AIWorkbench-1.0.6.0.msix](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/AIWorkbench-1.0.6.0.msix) (87,076,420 bytes)
- [AIWorkbench-dev.cer](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/AIWorkbench-dev.cer) (public signing certificate)
- [SHA256SUMS.txt](https://github.com/nohn3043-arch/AI-workbench/releases/latest/download/SHA256SUMS.txt) (checksums)

## Installation

### 1. Trust the signing certificate

This build is signed with a self-signed development certificate. Windows will reject the package until the certificate is trusted.

Open PowerShell or Command Prompt **as administrator**, go to the folder containing the downloaded files, and run:

```powershell
certutil -addstore Root .\AIWorkbench-dev.cer
certutil -addstore TrustedPeople .\AIWorkbench-dev.cer
```

Alternatively, double-click `AIWorkbench-dev.cer`, choose **Install Certificate** → **Local Machine** → **Place all certificates in the following store** → **Trusted Root Certification Authorities**, then finish the wizard.

### 2. Install the MSIX

Double-click `AIWorkbench-1.0.6.0.msix` and click **Install** in the App Installer window.

If nothing happens, run:

```powershell
Add-AppxPackage -Path .\AIWorkbench-1.0.6.0.msix
```

### 3. Launch

Search for **AI 工作台** in the Start menu and open it.

## Usage

- **Automatic discovery**: at every launch the app scans Start menu shortcuts, Microsoft Store apps and uninstall registry entries, then adds recognized AI tools. Existing custom entries are preserved and duplicates are skipped. The first scan may take a few seconds.
- **Categories**: use the top chips (All / Coding / AI Chat / Productivity); switch between grid and list view on the right.
- **Add apps**: click **添加应用** (Add app) to add an exe, shortcut or Store app, with name, path, process name and category.
- **Edit or remove**: right-click a card to edit, delete or open its folder.
- **Sign-in checklist**: click **签到** (Check-in); launch the app with **打开应用**, then tick the checkbox manually. State is saved per day.
- **Search**: filter by app name and note from the top search box.
- **Theme and tray**: switch light/dark themes; closing the main window keeps the app in the system tray.

## Data locations

Everything stays local:

- App list: `%APPDATA%\ai-workbench\apps.json`
- Sign-in state: `%APPDATA%\ai-workbench\signin-state.json`
- Scan log: `%APPDATA%\ai-workbench\scan.log`

Uninstalling the app does not remove these files. Delete `%APPDATA%\ai-workbench` manually if you want a clean reset.

## Uninstall

Open **Settings → Apps → Installed apps**, find **AI 工作台**, and choose **Uninstall**.

## Verify the download

In PowerShell:

```powershell
Get-FileHash .\AIWorkbench-1.0.6.0.msix -Algorithm SHA256
Get-FileHash .\AIWorkbench-dev.cer -Algorithm SHA256
```

Compare the results with [SHA256SUMS.txt](SHA256SUMS.txt).

## Notes

- This repository publishes the installer only; source code is not included.
- The package uses a self-signed certificate and is suitable for personal distribution and testing. For broader public distribution, use a trusted code-signing certificate so users do not need to install a root certificate manually.
- Automatic discovery uses the keyword list in `Assets/ai-keywords.json`. Apps that are not recognized can be added manually with **Add app**.
