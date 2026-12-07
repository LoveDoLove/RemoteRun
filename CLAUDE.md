# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- **Build (Debug):** `dotnet build RemoteRun/RemoteRun.csproj`
- **Build (Release):** `dotnet build RemoteRun/RemoteRun.csproj -c Release`
- **Publish (Self-Contained x64):** 
  ```sh
  dotnet publish RemoteRun/RemoteRun.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o ./publish/windows-latest-x64/RemoteRun
  ```
- **Installer (Inno Setup):** `ISCC.exe /DMyAppArch=x64 setup.iss`

*Note: Requires Windows and Administrator privileges at runtime for SYSTEM token impersonation / service management.*

## Architecture & Structure

RemoteRun is a dependency-free .NET 8 Windows utility that runs programs as `NT AUTHORITY\SYSTEM` locally or remotely.

- **`Program.cs`**: Entry point, UAC auto-elevation check, argument dispatch, and help text.
- **`Options.cs`**: CLI options parser and configuration record.
- **`NativeApi.cs`**: Centralized Win32 P/Invoke definitions (SCM, processes, tokens, security attributes, pipes).
- **`TokenRunner.cs`**: Local execution fast path using `SeDebugPrivilege` and token duplication (`CreateProcessWithTokenW`) from an existing SYSTEM process (e.g. `winlogon.exe`).
- **`ServiceRunner.cs`**: Local fallback & remote execution via temporary Windows service installation (`\\machine\admin$\RemoteRun.exe`).
- **`ServiceWorker.cs`**: SCM service dispatcher mode (`--service`) executing commands and capturing stdout/stderr into temporary files (`output.txt`, `exitcode.txt`).
