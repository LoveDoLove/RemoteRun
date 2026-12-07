# Security Model & Threat Considerations

This document details the security architecture, privilege boundaries, and risk mitigations implemented in **RemoteRun**.

---

## 1. Privilege Model

RemoteRun operates across three distinct privilege tiers on Windows:
1. **Standard User**: Cannot execute RemoteRun without elevation.
2. **Administrator (`BUILTIN\Administrators`)**: Required starting point. RemoteRun automatically requests UAC elevation if launched without admin rights.
3. **SYSTEM (`NT AUTHORITY\SYSTEM`)**: The maximum operating system privilege level. RemoteRun elevates execution to this tier via token duplication or SCM service execution.

---

## 2. Elevation Mechanisms & Trust Boundaries

### 2.1 Local Execution (`TokenRunner`)
- **Mechanism**: Duplicates an existing SYSTEM process token (e.g., `winlogon.exe`) using `SeDebugPrivilege`.
- **Trust Boundary**: Inherently relies on the fact that an administrator already possesses the ability to debug processes or install services. It does not introduce new privilege escalation vectors beyond what an administrator can already achieve via Task Scheduler or kernel drivers.

### 2.2 Remote Execution (`ServiceRunner`)
- **Mechanism**: SMB ADMIN$ share access and Service Control Manager (SCM) remote RPC (`ncacn_np`).
- **Trust Boundary**: Requires valid Administrator credentials on the target machine with SMB access to `\\machine\admin$` and RPC access to the SCM.

---

## 3. Data Protection & Hygiene

- **Transient Storage**: Temporary files (`config.ini`, `output.txt`, `stderr.txt`, `exitcode.txt`) are created in isolated temporary folders (`%TEMP%\RemoteRun_<guid>` or remote admin share) and deleted immediately after execution in `finally` blocks.
- **No Credential Persistence**: RemoteRun stores no passwords, keys, or credentials. Authentication relies entirely on Windows SSPI, Kerberos, and NTLM session security.
- **EDR & Antivirus Considerations**: Because RemoteRun installs a temporary service and accesses ADMIN$, security monitoring tools (EDR/SIEM) may log service creation events. Administrators should whitelist or monitor `RemoteRunSvc_*` service names as authorized administrative tooling.
