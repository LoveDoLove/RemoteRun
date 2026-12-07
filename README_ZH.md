<a id="readme-top"></a>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![Apache-2.0 License][license-shield]][license-url]
[![.NET 8][dotnet-shield]][dotnet-url]

<br />
<div align="center">
  <a href="https://github.com/LoveDoLove/RemoteRun">
    <img src="images/logo.png" alt="RemoteRun Logo" width="80" height="80">
  </a>

  <h3 align="center">RemoteRun</h3>

  <p align="center">
    一个轻量级、无外部依赖的 .NET 8 Windows 工具，可在本地或远程以 <b>NT AUTHORITY\SYSTEM</b> 权限执行程序与脚本。
    <br />
    <a href="docs/WHITEPAPER_ZH.md"><strong>探索白皮书 »</strong></a>
    <br />
    <br />
    <a href="README.md">English</a>
    &middot;
    <a href="README_ZH.md">简体中文</a>
    &middot;
    <a href="https://github.com/LoveDoLove/RemoteRun/issues/new?labels=bug">报告 Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/RemoteRun/issues/new?labels=enhancement">请求新功能</a>
  </p>
</div>

---

## 📖 目录

- [关于项目](#关于项目)
- [核心功能与优势](#核心功能与优势)
- [工作原理](#工作原理)
- [快速上手](#快速上手)
- [使用方法与示例](#使用方法与示例)
- [文档与白皮书](#文档与白皮书)
- [安全性与架构](#安全性与架构)
- [参与贡献](#参与贡献)
- [开源协议](#开源协议)

---

## 🚀 关于项目

**RemoteRun** 是一个用现代 **C# (.NET 8)** 编写的高性能 Windows 命令行工具。它打破了管理员权限与 SYSTEM 权限（`NT AUTHORITY\SYSTEM`）之间的壁垒，允许开发者、系统管理员和安全运维人员以极高的速度和零外部依赖，在本地或跨网络共享远程以最高系统权限执行任意程序。

其设计理念与经典系统管理工具（如 PsExec 和 AdvancedRun）一脉相承，但针对现代 Windows 生态进行了全面重构，提供了精简的单文件自包含可执行程序、UAC 自动提权以及完善的输出捕获机制。

---

## ✨ 核心功能与优势

- ⚡ **极速本地执行**：利用现有 SYSTEM 进程（如 `winlogon.exe`）的令牌复制机制（`CreateProcessWithTokenW` + `SeDebugPrivilege`），**本地执行无需安装任何 Windows 服务**。
- 🌐 **无缝远程调度**：自动将自身复制到远程机器的 `\\machine\admin$` 共享中，通过 SCM 安装临时服务并执行命令、捕获输出，并在 `finally` 块中确保完美清理。
- 🐚 **双模交互与捕获**：
  - 无参数运行或从真实终端启动时，自动进入交互式 SYSTEM 命令提示符（`cmd.exe`）。
  - 当标准输入被重定向（管道）时，自动切换为捕获模式（支持 `stdout`、`stderr` 和 `stdin` 管道输入）。
- 🛡️ **零外部依赖**：纯 .NET 8 基础类库与 Win32 P/Invoke API 实现，发布为自包含单文件后无需目标机器安装任何运行时。
- 🔒 **安全可靠**：非管理员运行时代为触发标准 Windows UAC 提权提示。所有临时文件与远程服务均在运行结束后自动销毁。

---

## ⚙️ 工作原理

### 1. 本地执行（极速路径）
1. 在调用进程上启用 `SeDebugPrivilege`。
2. 查找已在运行的 `NT AUTHORITY\SYSTEM` 进程（例如 `winlogon.exe`）。
3. 打开并复制其主令牌（`DuplicateTokenEx`）。
4. 在该令牌下派生目标子进程（`CreateProcessWithTokenW`），完全绕过服务安装开销。

### 2. 远程执行（服务路径）
1. 将 `RemoteRun.exe` 复制到远程机器的 ADMIN$ 共享（`\\computer\admin$`）。
2. 通过远程服务控制管理器（SCM）安装临时 Windows 服务（`RemoteRunSvc_<guid>`）。
3. 服务工作线程读取配置（`config.ini`），执行命令，并将输出写入临时文件（`output.txt`、`stderr.txt`、`exitcode.txt`）。
4. 调用端读取输出、打印结果，并执行全面清理（停止/删除远程服务及临时目录）。

---

## 🛠️ 快速上手

### 前置要求
- Windows Vista / Server 2008 及以上版本。
- .NET 8.0 SDK（如需从源码编译）或直接使用编译好的二进制文件。
- 管理员权限（如未提权，工具会自动触发 UAC 提示）。

### 编译与发布

```bat
:: 1. 克隆仓库
git clone https://github.com/LoveDoLove/RemoteRun.git
cd RemoteRun

:: 2. 编译 Release 版本
dotnet build RemoteRun/RemoteRun.csproj -c Release

:: 3. 发布为自包含单文件可执行程序
dotnet publish RemoteRun/RemoteRun.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o ./publish/windows-latest-x64/RemoteRun
```

---

## 💡 使用方法与示例

```text
RemoteRun.exe [options] [program [arguments]]
RemoteRun.exe [options] \\computer program [arguments]
```

### 命令行选项
- `-w <directory>`：指定启动进程的工作目录。
- `-d`：不等待进程结束（异步后台运行）。
- `-t <seconds>`：超时时间（秒，默认 `60`；`0` 表示不限制）。
- `-h`, `--help`, `/?`：显示帮助信息。

### 使用示例

```bat
:: 打开交互式 SYSTEM 命令提示符（默认，无需任何参数）
RemoteRun.exe

:: 作为 SYSTEM 执行命令并捕获输出
RemoteRun.exe cmd.exe "/c whoami /all"

:: 指定工作目录执行命令
RemoteRun.exe -w "C:\Windows\System32" cmd.exe "/c dir"

:: 在远程机器上以 SYSTEM 权限执行 ipconfig
RemoteRun.exe \\192.168.1.100 cmd.exe "/c ipconfig /all"

:: 在远程服务器上执行 PowerShell 命令并设置 120 秒超时
RemoteRun.exe \\MYSERVER -t 120 powershell.exe "-Command Get-Process"
```

---

## 📚 文档与白皮书

欢迎查阅 `docs/` 目录中的完整技术文档与双语白皮书：
- [英文白皮书 (Whitepaper)](./docs/WHITEPAPER.md)
- [简体中文白皮书](./docs/WHITEPAPER_ZH.md)
- [架构设计详解](./docs/architecture.md)
- [安全模型与权限说明](./docs/security.md)
- [优化决策日志](./docs/decisions-optimization.md)

---

## 🤝 参与贡献

欢迎提交 Issue 与 Pull Request！

1. Fork 本仓库 (`https://github.com/LoveDoLove/RemoteRun/fork`)
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📜 开源协议

本项目基于 Apache License 2.0 协议开源。详情请参阅 `LICENSE` 文件。

---

## 📬 联系方式

- **作者**：LoveDoLove
- **GitHub**：[LoveDoLove](https://github.com/LoveDoLove)
- **Discord**：[加入 Discord 社区](https://discord.com/invite/FyYEmtRCRE)
- **Telegram 频道**：[加入 Telegram 频道](https://t.me/lovedoloveofficialchannel)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/LoveDoLove/RemoteRun.svg?style=for-the-badge
[contributors-url]: https://github.com/LoveDoLove/RemoteRun/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/LoveDoLove/RemoteRun.svg?style=for-the-badge
[forks-url]: https://github.com/LoveDoLove/RemoteRun/network/members
[stars-shield]: https://img.shields.io/github/stars/LoveDoLove/RemoteRun.svg?style=for-the-badge
[stars-url]: https://github.com/LoveDoLove/RemoteRun/stargazers
[issues-shield]: https://img.shields.io/github/issues/LoveDoLove/RemoteRun.svg?style=for-the-badge
[issues-url]: https://github.com/LoveDoLove/RemoteRun/issues
[license-shield]: https://img.shields.io/github/license/LoveDoLove/RemoteRun.svg?style=for-the-badge
[license-url]: https://github.com/LoveDoLove/RemoteRun/blob/main/LICENSE
[dotnet-shield]: https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=.net&logoColor=white
[dotnet-url]: https://dotnet.microsoft.com/
[csharp-shield]: https://img.shields.io/badge/C%23-12.0-239120?style=for-the-badge&logo=csharp&logoColor=white
[csharp-url]: https://docs.microsoft.com/dotnet/csharp/
[windows-shield]: https://img.shields.io/badge/Windows-10%2F11%2FServer-0078D6?style=for-the-badge&logo=windows&logoColor=white
[windows-url]: https://www.microsoft.com/windows
[inno-shield]: https://img.shields.io/badge/Inno%20Setup-Installer-2A6CB2?style=for-the-badge
[inno-url]: https://jrsoftware.org/isinfo.php
