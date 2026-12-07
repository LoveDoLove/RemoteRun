# Architecture & Module Design

This document outlines the internal software architecture, class responsibilities, and control flow of **RemoteRun**.

---

## 1. High-Level Architecture

RemoteRun is structured as a modular, single-binary utility targeting **.NET 8 (`net8.0-windows`)**. It relies heavily on Win32 P/Invoke declarations to interact directly with the Windows Service Control Manager (SCM), security tokens, and process creation APIs.

```
RemoteRun/
├── Program.cs         # Entry point, argument dispatch, interactive check
├── Options.cs         # CLI argument parsing and configuration model
├── NativeApi.cs       # Win32 P/Invoke definitions & constants
├── TokenRunner.cs     # Local token duplication execution (fast path)
├── ServiceRunner.cs   # Local fallback & remote service orchestration
└── ServiceWorker.cs   # SCM service dispatcher mode (--service)
```

---

## 2. Component Breakdown

### 2.1 `Program.cs`
- **UAC Check**: Verifies if the current process has Administrator privileges. If not, re-launches with `runas` verb.
- **Argument Dispatch**: Inspects arguments to determine whether to run locally via `TokenRunner`, locally/remotely via `ServiceRunner`, or as a service worker via `ServiceWorker`.
- **Interactive Shell**: When invoked with no arguments, launches an interactive `cmd.exe` as SYSTEM.

### 2.2 `Options.cs`
- Encapsulates CLI options record:
  - `RemoteMachine`: Target machine (null for local).
  - `Program`: Executable to run (defaults to `cmd.exe`).
  - `Arguments`: Command arguments string.
  - `WorkingDirectory`: Working directory override (`-w`).
  - `NoWait`: Fire-and-forget flag (`-d`).
  - `TimeoutSeconds`: Timeout duration (`-t`, default 60s).

### 2.3 `NativeApi.cs`
- Central repository for all Win32 interop:
  - Service Control Manager: `OpenSCManagerW`, `CreateServiceW`, `StartServiceW`, `ControlService`, `DeleteService`, `CloseServiceHandle`.
  - Process Tokens: `OpenProcessToken`, `DuplicateTokenEx`, `CreateProcessWithTokenW`.
  - Security & Handles: `SECURITY_ATTRIBUTES`, `STARTUPINFO`, `PROCESS_INFORMATION`, pipes, file handles.

### 2.4 `TokenRunner.cs`
- Implements the local fast path:
  1. Adjusts process token privileges to enable `SeDebugPrivilege`.
  2. Finds an existing SYSTEM process (e.g., `winlogon.exe`).
  3. Duplicates its primary token.
  4. Spawns the target process with `CreateProcessWithTokenW`.

### 2.5 `ServiceRunner.cs`
- Manages the lifecycle of remote and fallback local temporary services:
  1. Generates a unique GUID and temp directory (`%TEMP%\RemoteRun_<guid>`).
  2. Copies `RemoteRun.exe` to `\\machine\admin$\RemoteRun.exe`.
  3. Installs temporary service `RemoteRunSvc_<guid>` pointing to `--service --workdir <dir>`.
  4. Waits for completion, reads output files (`output.txt`, `stderr.txt`, `exitcode.txt`), and performs guaranteed cleanup in `finally`.

### 2.6 `ServiceWorker.cs`
- The background service entry point (`--service`):
  - Dispatches as a Windows Service via `ServiceBase`.
  - Reads `config.ini` for command line and working directory.
  - Executes the command, captures stdout/stderr into files, handles stdin piping, and reports exit code.
