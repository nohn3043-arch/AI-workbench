# One Step Less 使用说明

[English](README.en.md) | **中文**

One Step Less是一个 Windows 桌面启动器，把本机安装的 AI 工具集中到一个窗口里，支持分类、搜索、启动状态和每日签到清单。

## 系统要求

- Windows 10 版本 19041 或更高，或 Windows 11
- x64 系统
- 安装包已自带 .NET 运行时，不需要另外安装 .NET

## 下载

- [OneStepLess-Setup-1.3.7.0.exe](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/OneStepLess-Setup-1.3.7.0.exe)（安装包，自包含，无需 .NET）
- [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt)（文件校验值）

## 安装

双击 `OneStepLess-Setup-1.3.7.0.exe`，跟随安装向导操作：

1. 选择语言（中文 / English）
2. 选择安装目录（默认为 Program Files，可自选）
3. 选择是否创建桌面快捷方式
4. 点击“安装”完成

> 提示：如果程序中用到内置网页功能，需要系统已安装 Microsoft Edge WebView2 运行时。
> 安装向导会自动检测；Windows 11 和大多数新版 Windows 10 已自带。
> 若缺失，安装过程中会提示前往 Microsoft 官方页面下载。

### 启动

安装完成后，从开始菜单或桌面快捷方式启动 **One Step Less**。

## 使用

- **自动扫描**：每次启动时会扫描开始菜单、Microsoft Store 应用和卸载注册表，自动补充识别到的 AI 工具；已有的自定义应用不会被覆盖，也不会重复添加。首次启动扫描可能需要几秒钟。
- **两个模块**：左侧边栏切换「AI 应用」和「Web-AI」。AI 应用管理本机已安装的 AI 工具；Web-AI 管理网页版 AI，两个模块各自拥有独立工具栏和网格 / 列表视图。
- **窄图标条**：侧边栏收窄为 39 px 的纯图标条，横向空间还给主界面；点标题栏按钮可隐藏 / 显示侧边栏，隐藏状态会记住，重启后保持。
- **卡片内容**：工具卡片（网格与列表）始终只显示工具名称和厂商；列表卡片改为两行排版，窄窗口下名称也不会被厂商文字挤掉。添加 / 编辑应用里的「备注」已改为「厂商」。
- **列表视图至少两列**：列表模式下窗口再窄也保持至少两列，不再缩成单列；个性化里原来的“列表模式列数”选项已移除。
- **顺滑滚动**：滚轮每个刻度只滚一小段（32 DIP），并带约 0.5 秒缓出动画，滚动手感更接近豆包 / ChatGPT。
- **Web-AI**：点「添加网页」填写名称、网址和备注，可上传自定义图标或一键抓取站点图标；卡片右键还能更换 / 清除图标、编辑或删除。点「打开」用默认浏览器打开。
- **网页签到**：点「签到」打开网页清单，先点「打开」在窗口内登录一次（登录态会保留），之后可单站或一键在后台自动点签到。验证码、扫码登录等仍需人工完成，结果建议回原站核验。
- **签到可按站点自定义**：不是每个站都有签到福利——点网页卡片右键「编辑」，没有签到的站取消勾选「该站有签到福利」即可不列入清单（也不参与一键签到）；签到按钮文案特殊的站，可在「签到按钮文字」里填自己的词（逗号分隔，如 `每日登录,领积分`），留空用默认的 签到 / 领取 / 打卡。
- **添加应用**：点击“添加应用”，可选择 exe、快捷方式或 Store 应用，填写名称、路径、进程名和分类。
- **编辑 / 删除**：在应用卡片上右键，可以编辑、删除或打开所在目录。
- **签到**：点击“签到”打开清单；点“打开应用”启动对应工具，完成后手动勾选，状态按天保存。清单本身存放在 `%APPDATA%\one-step-less\signin-sites.json`，可直接编辑增删条目，改完重开窗口生效，不需要重装或升级。
- **搜索**：顶部搜索框按应用名称和厂商过滤。
- **个性化**：在设置里选主题强调色（默认蓝 / 紫 / 绿 / 橙 / 红 / 粉 / 青）与图标颜色样式。
- **主题 / 托盘**：可以切换深色或浅色；关闭主窗口后应用会留在系统托盘。

## 数据位置

所有配置都保存在本机：

- 应用清单：`%APPDATA%\one-step-less\apps.json`
- 签到状态：`%APPDATA%\one-step-less\signin-state.json`
- 签到清单：`%APPDATA%\one-step-less\signin-sites.json`
- 网页清单：`%APPDATA%\one-step-less\web-apps.json`
- 网页图标：`%APPDATA%\one-step-less\web-icons\`
- 网页签到状态：`%APPDATA%\one-step-less\web-signin-state.json`
- 扫描日志：`%APPDATA%\one-step-less\scan.log`

卸载应用不会自动删除这些配置；需要彻底清理时，手动删除 `%APPDATA%\one-step-less` 即可。

## 卸载

打开“设置 → 应用 → 已安装的应用”，找到 **One Step Less**，选择“卸载”。

## 校验文件

在 PowerShell 中执行：

```powershell
Get-FileHash .\OneStepLess-Setup-1.3.7.0.exe -Algorithm SHA256
```

对照 [SHA256SUMS.txt](https://github.com/nohn3043-arch/One-step-less/releases/latest/download/SHA256SUMS.txt) 中的值。

## 说明

- 这个仓库只公开发布安装包，不包含源代码。
- 安装包为自包含构建，无需安装 .NET 运行时；不需要签名证书，用户直接双击安装即可。
- 自动扫描按 `Assets/ai-keywords.json` 的关键词识别 AI 工具；没有识别到的应用可以在“添加应用”里手动加入。
- 签到清单按 `signin-sites.json` 读取：`appId` 对应应用清单里的 `id`；把某条的 `enabled` 设为 `false` 可临时隐藏而不用删除。


