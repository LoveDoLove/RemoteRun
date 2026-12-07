# AGENTS.md — AI Coding Agent Guide for RemoteRun

Welcome to **RemoteRun**. This document serves as the primary project guide for AI coding agents (such as Claude Code, GitHub Copilot, Cursor agents, etc.) working on this repository.

## 1. Project Vision & Overview

**RemoteRun** is a lightweight, dependency-free .NET 8 Windows command-line utility designed to execute programs and scripts as `NT AUTHORITY\SYSTEM` either locally or on remote machines. It bridges the gap between administrator access and SYSTEM privileges without requiring bulky agent installations or external dependencies.

---

## 2. Quick Build & Development Commands

| Task | Command |
|---|---|
| **Build (Debug)** | `dotnet build RemoteRun/RemoteRun.csproj` |
| **Build (Release)** | `dotnet build RemoteRun/RemoteRun.csproj -c Release` |
| **Publish (Self-Contained x64)** | `dotnet publish RemoteRun/RemoteRun.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o ./publish/windows-latest-x64/RemoteRun` |
| **Installer (Inno Setup)** | `ISCC.exe /DMyAppArch=x64 setup.iss` |

*Note: Runtime execution requires Windows and Administrator privileges for SYSTEM token impersonation and Service Control Manager (SCM) access.*

---

## 3. Architecture & Source Code Map

RemoteRun follows a robust dual-mode architecture where the same compiled binary acts as both the client/installer and the background service dispatcher (`--service`).

- **`Program.cs`**: Application entry point. Handles UAC auto-elevation checks, argument dispatch, interactive vs. non-interactive mode detection, and help text printing.
- **`Options.cs`**: CLI arguments parser and configuration record (`Options` struct/record).
- **`NativeApi.cs`**: Centralized Win32 P/Invoke definitions. Contains SCM API calls, process creation tokens, security attributes, pipes, and process information structs.
- **`TokenRunner.cs`**: Local execution fast path. Enables `SeDebugPrivilege` on the calling process, locates an existing SYSTEM process (e.g., `winlogon.exe`), duplicates its primary token, and launches the target program via `CreateProcessWithTokenW`.
- **`ServiceRunner.cs`**: Local fallback & remote execution engine. Copies `RemoteRun.exe` to `\\machine\admin$\RemoteRun.exe`, installs a temporary Windows service (`RemoteRunSvc_<guid>`), writes `config.ini`, manages service lifecycle, and cleans up artifacts.
- **`ServiceWorker.cs`**: SCM service dispatcher mode (`--service`). Executes the configured command, captures `stdout` and `stderr` into separate files (`output.txt`, `stderr.txt`), records the process exit code (`exitcode.txt`), and handles piped `stdin` (`input.txt`).

---

## 4. Key Technical Mechanisms

1. **Local Fast Path (Token Duplication)**:
   - Avoids service installation overhead for local execution.
   - Requires `SeDebugPrivilege` (automatically acquired if running as Administrator).
   - Opens `winlogon.exe` (or another SYSTEM process), duplicates its token using `DuplicateTokenEx`, and spawns the target process with `CreateProcessWithTokenW`.

2. **Remote Execution & Local Fallback (Service Path)**:
   - Connects to remote Service Control Manager (`OpenSCManagerW`).
   - Copies binary to the ADMIN$ share (`%SystemRoot%\RemoteRun.exe`).
   - Creates and starts a temporary service pointing to `--service --workdir <dir>`.
   - Captures output reliably and guarantees cleanup in `finally` blocks (deleting service and temp directories).

3. **Output Separation & Piping**:
   - `stdout` and `stderr` are captured and written independently.
   - Piped `stdin` is supported via `input.txt` streams.

---

## 5. Coding Standards & Agent Rules for RemoteRun

- **Dependency-Free**: Do not introduce external NuGet packages unless explicitly requested and fully justified. RemoteRun prides itself on zero third-party runtime dependencies beyond the .NET 8 base class library and Win32 P/Invokes.
- **Robust Cleanup**: Any new temporary file or SCM resource allocation must include guaranteed cleanup in `try/finally` blocks.
- **P/Invoke Safety**: When adding Win32 API calls, verify marshaling, `SetLastError = true`, and proper handle closure (using safe handles or explicit `CloseHandle` / `CloseServiceHandle`).
- **Bilingual Documentation**: Keep documentation synchronized in both English and Simplified Chinese when adding major features or architecture updates.
