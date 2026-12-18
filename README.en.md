# One Step Less User Guide

[中文](README.md) | **English**

One Step Less is a Windows desktop launcher that keeps your local AI tools in one place, with categories, search, running status and a daily sign-in checklist.

## Requirements

- Windows 10 build 19041 or later, or Windows 11
- x64 system
- The installer is self-contained; no separate .NET runtime is required

## Download

- [OneStepLess-Setup-1.3.8.0.exe](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/OneStepLess-Setup-1.3.8.0.exe) (self-contained installer, no .NET required)
- [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt) (checksums)

## Installation

Double-click `OneStepLess-Setup-1.3.8.0.exe` and follow the wizard:

1. Choose your language (English / 中文)
2. Choose the install directory (defaults to Program Files; you can pick any location)
3. Choose whether to create a desktop shortcut
4. Click **Install**

> Note: if the built-in web features are used, the Microsoft Edge WebView2 Runtime must be
> present on the system. The installer checks automatically; Windows 11 and most recent
> Windows 10 builds include it. If missing, the installer will point you to the official
> Microsoft download page.

### Launch

After installation, start **One Step Less** from the Start menu or the desktop shortcut.

## Usage

- **Automatic discovery**: at every launch the app scans Start menu shortcuts, Microsoft Store apps and uninstall registry entries, then adds recognized AI tools. Existing custom entries are preserved and duplicates are skipped. The first scan may take a few seconds.
- **Two modules**: switch between **AI Apps** and **Web-AI** in the left sidebar. AI Apps manages locally installed tools; Web-AI manages web-based AI, each with its own toolbar and grid/list view.
- **Narrow icon rail**: the sidebar collapses to a 39 px icon-only rail so the main area gets the width back; toggle it from the title bar and the hidden state is remembered across restarts.
- **Card content**: tool cards (grid and list) always show only the tool name and the vendor; list cards now use a two-line layout so the name is never squeezed out by the vendor text at narrow widths. The "Note" field in Add/Edit App is renamed to "Vendor".
- **At least two columns in list view**: list mode stays at two columns even at the minimum window width instead of collapsing to one; the old column-count option in Personalization has been removed.
- **Smooth scrolling**: each wheel notch scrolls a small step (32 DIP) with a ~0.5 s ease-out animation, closer to the feel of Doubao / ChatGPT.
- **Web-AI**: click **Add web page** to set a name, URL and note, upload a custom icon or fetch the site icon. Right-click a card to change/clear its icon, edit or delete it. **Open** launches the default browser.
- **Web sign-in**: click **Check-in** to open the web checklist. Use **Open** once per site to sign in (the session is kept), then run a single site or **Check all** to click the check-in button in a background browser. Captchas and QR logins still need manual action; verify the result on the site.
- **Per-site sign-in settings**: not every AI site has a check-in bonus — right-click a web card → **Edit**, then untick **This site has a check-in bonus** to drop it from the checklist (and from Check all). If the site uses different button text, fill **Check-in button words** (comma separated, e.g. `Daily login,Claim`); leave it empty to use the default `签到 / 领取 / 打卡`.
- **Add apps**: click **Add app** to add an exe, shortcut or Store app, with name, path, process name and category.
- **Edit or remove**: right-click a card to edit, delete or open its folder.
- **Sign-in checklist**: click **Check-in**; launch the app with **Open app**, then tick the checkbox manually. State is saved per day. The checklist itself lives in `%APPDATA%\one-step-less\signin-sites.json` — edit it to add or remove entries and reopen the window; no rebuild or reinstall needed.
- **Search**: filter by app name and vendor from the top search box.
- **Personalization**: pick an accent color (default blue / purple / green / orange / red / pink / cyan) and an icon color style in settings.
- **Theme and tray**: switch light/dark themes; closing the main window keeps the app in the system tray.

## Data locations

Everything stays local:

- App list: `%APPDATA%\one-step-less\apps.json`
- Sign-in state: `%APPDATA%\one-step-less\signin-state.json`
- Sign-in checklist: `%APPDATA%\one-step-less\signin-sites.json`
- Web page list: `%APPDATA%\one-step-less\web-apps.json`
- Web card icons: `%APPDATA%\one-step-less\web-icons\`
- Web sign-in state: `%APPDATA%\one-step-less\web-signin-state.json`
- Scan log: `%APPDATA%\one-step-less\scan.log`

Uninstalling the app does not remove these files. Delete `%APPDATA%\one-step-less` manually if you want a clean reset.

## Uninstall

Open **Settings → Apps → Installed apps**, find **One Step Less**, and choose **Uninstall**.

## Verify the download

In PowerShell:

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.8.0.exe -Algorithm SHA256
```

Compare the result with [SHA256SUMS.txt](SHA256SUMS.txt).

## Notes

- This repository publishes the installer only; source code is not included.
- The installer is a self-contained build; no .NET runtime and no signing certificate are
  required — users just double-click and install.
- Automatic discovery uses the keyword list in `Assets/ai-keywords.json`. Apps that are not recognized can be added manually with **Add app**.
- The sign-in checklist is read from `signin-sites.json`: `appId` matches the `id` in the app list; set `enabled` to `false` to hide an entry without deleting it.


