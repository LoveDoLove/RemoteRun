# RemoteRun Technical Whitepaper

**Executive Summary & Architecture Specification**  
*Version 1.0.9 | December 2026*

---

## 1. Project Vision & Introduction

### 1.1 The Privilege Gap in Windows Administration
In Windows operating environments, administrative tasks frequently require executing code under the highest available privilege level: `NT AUTHORITY\SYSTEM`. While built-in tools like Task Scheduler (`schtasks`), Windows Services, and PsExec provide mechanisms to launch processes as SYSTEM, they often introduce heavy operational friction:
- **Schtasks** requires multiple round-trips, job registration, polling, and output redirection complexities.
- **Legacy Sysinternals PsExec** often triggers endpoint detection and response (EDR) false positives due to hardcoded IPC service names (`PSEXESVC`) and SMB pipe behaviors, and relies on external binaries.
- **Enterprise Automation** demands lightweight, dependency-free utilities that can be embedded directly into deployment scripts, CI/CD runners, and remote management tools.

### 1.2 The RemoteRun Solution
**RemoteRun** is engineered to bridge this gap. Built on modern **.NET 8** and native **Win32 P/Invoke APIs**, RemoteRun provides an ultra-fast, zero-dependency, dual-mode utility that runs commands as `NT AUTHORITY\SYSTEM` locally via direct token duplication or remotely via temporary Windows service orchestration.

---

## 2. Design Philosophy

1. **Zero External Dependencies**: A true standalone executable (`PublishSingleFile=true`) requiring no pre-installed .NET runtimes on target machines.
2. **Speed & Efficiency**: Local execution bypasses service installation entirely by leveraging token theft and duplication (`CreateProcessWithTokenW`).
3. **Safety & Hygiene**: Guaranteed cleanup of temporary directories, configuration files, and remote SCM services in all execution paths (success or exception).
4. **Frictionless Usability**: Dual mode operation (interactive terminal vs. non-interactive captured output/piping) with automatic UAC self-elevation.

---

## 3. Overall Architecture & Dual-Mode Dispatch

RemoteRun employs a unified binary architecture where the same executable fulfills two distinct runtime roles:
1. **Client / Installer Mode**: Parses CLI options (`Options.cs`), checks local elevation (`Program.cs`), initiates local token duplication (`TokenRunner.cs`) or remote service deployment (`ServiceRunner.cs`).
2. **Service Worker Mode (`--service`)**: Dispatched by the Windows Service Control Manager (SCM), running inside the SYSTEM session, executing commands, and capturing outputs (`ServiceWorker.cs`).

```
                              [ RemoteRun.exe ]
                                     │
           ┌─────────────────────────┴─────────────────────────┐
           ▼                                                   ▼
   [ Local Execution ]                                 [ Remote Execution ]
  (SeDebugPrivilege +                                   (\\machine\admin$ +
   Token Duplication via                                Temporary Service +
    winlogon.exe / CreateProcessWithTokenW)             ServiceWorker Mode)
```

---

## 4. Core Concepts & Technical Design

### 4.1 Local Execution Fast Path (`TokenRunner.cs`)
For local SYSTEM execution, RemoteRun avoids service installation overhead:
- **Privilege Elevation**: Acquires `SeDebugPrivilege` on the calling process token.
- **Token Source Discovery**: Enumerates or targets an existing SYSTEM process (e.g., `winlogon.exe`).
- **Token Duplication**: Opens the process token with `TOKEN_DUPLICATE` and calls `DuplicateTokenEx` to generate a primary token.
- **Process Creation**: Spawns the target program using `CreateProcessWithTokenW` with `CREATE_NO_WINDOW` or inherited console handles, ensuring the process runs directly under `NT AUTHORITY\SYSTEM`.

### 4.2 Remote Execution & Local Fallback (`ServiceRunner.cs` & `ServiceWorker.cs`)
For remote machines or local service fallback:
- **Deployment**: Copies `RemoteRun.exe` to the remote admin share (`\\machine\admin$\RemoteRun.exe`).
- **Service Registration**: Creates a temporary Windows service (`RemoteRunSvc_<guid>`) pointing to `RemoteRun.exe --service --workdir <dir>`.
- **Configuration & Stdin**: Writes `config.ini` containing the command line and working directory, and captures stdin if piped (`input.txt`).
- **Execution & Capture**: The service starts, executes the target command via redirected pipes (`stdout.txt` and `stderr.txt`), and writes the exit code (`exitcode.txt`).
- **Guaranteed Cleanup**: The caller retrieves the output files, prints them, and ensures the remote service is deleted and files are cleaned up in a `finally` block.

---

## 5. Security Model & Best Practices

- **UAC Integration**: If launched without Administrator rights, RemoteRun prompts via UAC (`runas`) to re-launch with required permissions.
- **No Hardcoded Credentials**: Relies entirely on existing Windows authentication, Kerberos/NTLM machine trust over SMB, and SCM permissions.
- **Transient Footprint**: Temporary files and SCM services are strictly ephemeral, deleted immediately upon task completion or failure.

---

## 6. Future Development Roadmap

- **v1.1**: Enhanced async streaming for real-time remote stdout/stderr output over named pipes.
- **v1.2**: Advanced credential-based remote execution (`LogonUser` / `CreateProcessWithLogonW`) for cross-domain scenarios without admin share access.
- **v2.0**: Pluggable authentication adapters and Prometheus/OpenTelemetry metrics export for enterprise fleet management.
