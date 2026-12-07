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
    A lightning-fast, dependency-free .NET 8 Windows utility to execute programs and scripts as <b>NT AUTHORITY\SYSTEM</b> locally or remotely.
    <br />
    <a href="docs/WHITEPAPER.md"><strong>Explore the Whitepaper »</strong></a>
    <br />
    <br />
    <a href="README.md">English</a>
    &middot;
    <a href="README_ZH.md">简体中文</a>
    &middot;
    <a href="https://github.com/LoveDoLove/RemoteRun/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/RemoteRun/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

---

## 📖 Table of Contents

- [About The Project](#about-the-project)
- [Core Features & Advantages](#core-features--advantages)
- [How It Works](#how-it-works)
- [Getting Started](#getting-started)
- [Usage & Examples](#usage--examples)
- [Documentation & Whitepaper](#documentation--whitepaper)
- [Security & Architecture](#security--architecture)
- [Contributing](#contributing)
- [License](#license)

---

## 🚀 About The Project

**RemoteRun** is a high-performance Windows command-line utility written in modern **C# (.NET 8)**. It bridges the gap between administrator privileges and SYSTEM-level execution (`NT AUTHORITY\SYSTEM`), allowing developers, system administrators, and security professionals to run programs locally or across remote network shares with maximum speed and zero external dependencies.

Similar in spirit to classic administrative tools like PsExec and AdvancedRun, RemoteRun is rebuilt from the ground up for the modern Windows ecosystem, offering a clean, dependency-free self-contained executable, automatic UAC elevation, and robust output capturing.

---

## ✨ Core Features & Advantages

- ⚡ **Lightning-Fast Local Execution**: Uses token duplication (`CreateProcessWithTokenW` + `SeDebugPrivilege`) from an existing SYSTEM process (like `winlogon.exe`) as a fast path. **No service installation is required for local execution.**
- 🌐 **Seamless Remote Execution**: Copies itself to `\\machine\admin$`, installs a temporary Windows service via SCM, executes the command, captures outputs, and guarantees complete cleanup in `finally` blocks.
- 🐚 **Dual Interactive & Captured Modes**: 
  - Running without arguments or from a terminal opens an interactive SYSTEM shell (`cmd.exe`).
  - Piping/redirection automatically switches to captured mode (`stdout`, `stderr`, and `stdin` piping).
- 🛡️ **Zero External Dependencies**: Pure .NET 8 base class library and Win32 P/Invoke APIs. No external DLLs or runtimes required when published as a self-contained executable.
- 🔒 **Secure & Clean**: Automatic UAC auto-elevation if not running as Administrator. Automatic cleanup of temporary files and remote services on completion.

---

## ⚙️ How It Works

### 1. Local Execution (Fast Path)
1. Enables `SeDebugPrivilege` on the calling process.
2. Locates an existing process running as `NT AUTHORITY\SYSTEM` (e.g., `winlogon.exe`).
3. Opens and duplicates its primary token (`DuplicateTokenEx`).
4. Spawns the target program under that token (`CreateProcessWithTokenW`), bypassing service overhead entirely.

### 2. Remote Execution (Service Path)
1. Copies `RemoteRun.exe` to the remote machine's ADMIN$ share (`\\computer\admin$`).
2. Installs a temporary Windows service (`RemoteRunSvc_<guid>`) via the remote Service Control Manager.
3. The service worker reads execution config (`config.ini`), runs the command, and writes output files (`output.txt`, `stderr.txt`, `exitcode.txt`).
4. The caller reads the output, prints it, and triggers complete cleanup (stopping/deleting the remote service and temporary files).

---

## 🛠️ Getting Started

### Prerequisites
- Windows Vista / Server 2008 or later.
- .NET 8.0 SDK (for building from source) or pre-compiled binary.
- Administrator privileges (UAC prompt is triggered automatically if needed).

### Installation & Building

```bat
:: 1. Clone repository
git clone https://github.com/LoveDoLove/RemoteRun.git
cd RemoteRun

:: 2. Build Release configuration
dotnet build RemoteRun/RemoteRun.csproj -c Release

:: 3. Publish as a self-contained single-file executable
dotnet publish RemoteRun/RemoteRun.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o ./publish/windows-latest-x64/RemoteRun
```

---

## 💡 Usage & Examples

```text
RemoteRun.exe [options] [program [arguments]]
RemoteRun.exe [options] \\computer program [arguments]
```

### Command Options
- `-w <directory>`: Working directory for the launched process.
- `-d`: Don't wait for the process to finish (fire-and-forget).
- `-t <seconds>`: Timeout in seconds (default: `60`; `0` = unlimited).
- `-h`, `--help`, `/?`: Show help information.

### Examples

```bat
:: Open an interactive SYSTEM command prompt (default, no args required)
RemoteRun.exe

:: Run a command as SYSTEM and capture output
RemoteRun.exe cmd.exe "/c whoami /all"

:: Run with a custom working directory
RemoteRun.exe -w "C:\Windows\System32" cmd.exe "/c dir"

:: Execute ipconfig on a remote machine as SYSTEM
RemoteRun.exe \\192.168.1.100 cmd.exe "/c ipconfig /all"

:: Execute PowerShell script on a remote server with a 120-second timeout
RemoteRun.exe \\MYSERVER -t 120 powershell.exe "-Command Get-Process"
```

---

## 📚 Documentation & Whitepaper

Explore our detailed documentation and bilingual whitepaper in the `docs/` directory:
- [English Whitepaper](./docs/WHITEPAPER.md)
- [简体中文白皮书](./docs/WHITEPAPER_ZH.md)
- [Architecture Design](./docs/architecture.md)
- [Security Model](./docs/security.md)
- [Optimization Decision Log](./docs/decisions-optimization.md)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/LoveDoLove/RemoteRun/issues).

1. Fork the Project (`https://github.com/LoveDoLove/RemoteRun/fork`)
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License

Distributed under the Apache License 2.0. See `LICENSE` for more information.

---

## 📬 Contact

- **Author**: LoveDoLove
- **GitHub**: [LoveDoLove](https://github.com/LoveDoLove)
- **Discord**: [Join Discord](https://discord.com/invite/FyYEmtRCRE)
- **Telegram Channel**: [Join Telegram](https://t.me/lovedoloveofficialchannel)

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
