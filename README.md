# Pi Desktop

**把 [Pi Web](https://github.com/agegr/pi-web) 放进独立的 Windows 窗口。** 打开应用就能继续本地会话，不用每天开终端、记端口或在浏览器里找标签页。关闭窗口后可以让任务留在后台，完成时从 Windows 通知里看到项目和会话名。

[**下载安装版（Windows x64）**](https://github.com/YHQY-Dev/pi-desktop/releases/latest/download/Pi-Desktop-Setup.exe) · [下载便携版](https://github.com/YHQY-Dev/pi-desktop/releases/latest/download/Pi-Desktop.exe) · [查看更新记录](https://github.com/YHQY-Dev/pi-desktop/releases)

## 第一次使用

1. 准备 Windows 10 / 11 x64 和 [Node.js](https://nodejs.org/)（22.19.0 或更高版本，包含 npm）。建议使用当前 LTS 版本。
2. 推荐下载 **`Pi-Desktop-Setup.exe`**。安装程序会按需引导安装 Microsoft Edge WebView2 Runtime。便携版无需安装桌面端，但仍需 WebView2、Node.js 和 npm。
3. 启动 Pi Desktop。若本机还没有 `@agegr/pi-web`，确认后应用会通过 npm 为当前用户全局安装。首次下载需要联网。
4. 在 Pi Web 中按提示配置模型和账号。已有的本地 Pi Web 配置可继续使用；桌面窗口和浏览器的登录状态相互独立。

Pi Desktop 是独立的桌面客户端，不是 Pi Web 官方发行版，不提供模型、API 密钥或额度。此仓库只提供使用说明和发布文件，不包含应用源码。

## 日常使用

| 我想… | 操作 |
| --- | --- |
| 让任务在后台继续 | 在偏好设置中打开「关闭窗口时隐藏到托盘」，然后点窗口右上角的关闭按钮。不要选择「退出」。 |
| 找到正在运行的窗口 | 点击系统托盘中的蓝色 π 图标。再次启动应用也会唤起现有窗口。 |
| 确认通知能否显示 | 托盘 → 设置与状态 → 偏好设置 → 发送测试通知。通知可能在锁屏显示项目名和会话名。 |
| 使用已有的 Pi Web | 将端口设为已有本地服务的端口，默认 `30141`。验证通过后应用会连接它，退出时不会关闭外部服务。 |
| 完全关闭 | 从托盘选择「退出」。应用会停止自己启动的 Pi Web，请先确认任务已完成。 |

## 两种更新，有什么区别？

- **Pi Desktop**：从 0.1.2 起，默认在启动时检查本仓库的最新正式版，也可从托盘手动检查。安装版经你确认后下载、验证更新签名和文件摘要，再自动覆盖安装并重新打开窗口。升级期间会临时保留后台 Pi Web 进程。请先保存窗口里未发送的内容。
- **Pi Web**：单独检查和更新 npm 安装的服务。此操作需要重启服务，请先等正在执行的任务结束。

**从 0.1.1 升级？** 保持应用运行，下载最新安装版，选择**不卸载旧版本**，安装到原目录。若安装中断，请在 10 分钟内修复安装并从原目录重新启动。先卸载、手动退出或从更早版本升级不能保活。

**便携版**会提示新版本，请在任务结束后退出应用并手动替换文件。要使用一键安装更新，请改用安装版。

## 常见问题

- **打不开页面？** 在托盘的「设置与状态」中查看运行记录。确认 Node.js、npm 可用，且端口没有被其他程序占用。
- **没看到通知？** 检查 Windows 通知权限和勿扰模式。任务通知依赖桌面窗口已订阅的会话，未订阅的会话可能不会提醒。
- **如何校验下载？** 在下载目录打开 PowerShell，运行 `Get-FileHash .\Pi-Desktop-Setup.exe -Algorithm SHA256`，与同一版本 `SHA256SUMS.txt` 对照。`latest.json` 是应用读取的签名更新清单，无需手动下载。

[反馈问题](https://github.com/YHQY-Dev/pi-desktop/issues) 时请附上 Windows、Pi Desktop 和 Pi Web 版本，以及能复现问题的步骤。请勿公开密钥、登录链接、会话内容或包含个人信息的日志。
