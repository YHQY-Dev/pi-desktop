<img align="right" src="assets/pitauri.png" width="88" alt="PiTauri 应用图标">

# PiTauri

**[Pi Web](https://github.com/agegr/pi-web) 的 Windows 桌面客户端。** 一键启动，关窗后任务继续运行，点击通知即可返回对应会话。

[![最新版本](https://img.shields.io/github/v/release/YHQY-Dev/PiTauri?label=PiTauri)](https://github.com/YHQY-Dev/PiTauri/releases/latest) ![支持平台](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4) ![运行环境](https://img.shields.io/badge/Node.js-%E2%89%A5%2022.19.0-43853D)

**[下载安装版（推荐）](https://github.com/YHQY-Dev/PiTauri/releases/latest/download/PiTauri-Setup.exe)**　·　**[下载便携版](https://github.com/YHQY-Dev/PiTauri/releases/latest/download/PiTauri.exe)**　·　[更新记录与历史版本](https://github.com/YHQY-Dev/PiTauri/releases)

| 服务概览 · 浅色 | 偏好设置 · 深色 |
| :---: | :---: |
| ![控制中心显示 Pi Web 连接状态、版本和服务运行时长](assets/overview.png) | ![偏好设置中的启动、托盘和更新选项](assets/settings.png) |

## 为什么用 PiTauri？

如果你平时在终端启动 Pi Web，再切到浏览器查看任务进度，PiTauri 可以帮你省去这两步。它在独立窗口中打开本机的 Pi Web，并把任务提醒放到 Windows 桌面上。

- **打开就能用**：自动启动本地服务。如果指定端口已有可验证的 Pi Web 服务，就直接复用，不再启动第二个进程。
- **关掉窗口，任务照常运行**：默认关闭窗口只会隐藏到系统托盘。还可以设置登录 Windows 时自动启动并隐藏窗口。
- **从提醒回到会话**：已订阅的任务完成、中断或出错时，Windows 会发出通知。错过横幅也可以悬停在托盘图标上查看未读列表，点击对应任务返回会话。
- **分享屏幕时保护隐私**：开启通知隐私模式，新通知和托盘列表就会隐藏项目名与会话标题。
- **分别更新桌面端和 Pi Web**：后台检查并准备更新，等你确认后再安装。可单独设置更新代理，不影响模型请求。

<p align="center">
  <img src="assets/inbox.png" width="320" alt="托盘任务消息列表，按项目和会话显示任务结果"><br>
  <sub>悬停在托盘图标上查看未读任务。以上界面截图使用示例数据。</sub>
</p>

## 快速开始

1. **准备环境**：在 Windows 10 / 11 x64 上安装 [Node.js](https://nodejs.org/) 22.19.0 或更高版本，保留随附的 npm。
2. **选择一个版本**：首次使用推荐安装版。两个版本都需要 Microsoft Edge WebView2 Runtime，安装版会在缺少时引导安装。

   | 版本 | 适合谁 | 更新方式 |
   | --- | --- | --- |
   | [安装版](https://github.com/YHQY-Dev/PiTauri/releases/latest/download/PiTauri-Setup.exe) | 日常使用，安装到当前用户并创建快捷方式 | 后台下载，点击「重启并更新」安装 |
   | [便携版](https://github.com/YHQY-Dev/PiTauri/releases/latest/download/PiTauri.exe) | 不想安装，直接运行 `.exe` | 手动下载并替换程序 |

3. **启动 PiTauri**：首次启动会检查全局安装的 `@agegr/pi-web`。如果尚未安装，确认提示后，PiTauri 会通过 npm 安装。随后按 Pi Web 的提示配置模型和账号。
4. **试试任务通知**：右键单击托盘图标，打开「设置与状态」→「偏好设置」→「发送测试通知」，无需发起 AI 任务。

> 当前测试版尚未进行代码签名。请从本仓库的 [GitHub Releases](https://github.com/YHQY-Dev/PiTauri/releases) 下载。

## 常见问题

### 已经在用 Pi Web，需要重新安装吗？

不需要重复安装全局的 `@agegr/pi-web`。PiTauri 默认连接 `http://127.0.0.1:30141`，如果你的服务使用其他端口，可以在托盘的「设置与状态」里修改。桌面窗口使用 WebView2，不共享 Chrome 的登录状态。

### 如何彻底退出？

右键单击托盘图标，选择「退出」。这会停止由 PiTauri 启动的服务，请先等任务结束。你在终端自行启动的服务不会被停止。

### 更新 Pi Web 会中断正在执行的任务吗？

后台准备更新时可以继续工作。点击「更新 Pi Web」并确认后，PiTauri 才会停止服务、安装新版并重启。请先等任务结束，保存未发送的内容，并关闭其他实例。

### 从旧版 Pi Desktop 怎么切换？

Pi Desktop 0.1.9 及更早版本不会自动升级到 PiTauri。请先保存未发送的内容，关闭旧版自启动，从托盘退出旧版，再安装 PiTauri。新版使用独立的配置目录，不会迁移旧版设置，原有的全局 Pi Web 仍可继续使用。

## 项目与反馈

PiTauri 是独立开发的第三方客户端，并非 Pi Web 官方发行版。桌面端基于 Tauri、Rust 和系统 WebView2 构建，不捆绑 Node.js 或 Chrome。会话、模型配置和 AI 任务由 [Pi Web](https://github.com/agegr/pi-web) 提供。

本仓库用于分发程序、发布更新记录和收集反馈，不包含客户端源码。遇到启动、托盘、通知或更新问题，请[提交 Issue](https://github.com/YHQY-Dev/PiTauri/issues)，附上 Windows 版本、PiTauri 版本和复现步骤。可从「设置与状态」的「运行记录」页复制脱敏诊断信息。

<details>
<summary>第三方许可 · Tabler Icons（MIT）</summary>

```text
MIT License

Copyright (c) 2020-2026 Paweł Kuna

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
