# RemoteRun 技术白皮书

**执行摘要与架构规范**  
*版本 1.0.9 | 2026年12月*

---

## 1. 项目愿景与背景

### 1.1 Windows 管理中的权限鸿沟
在 Windows 运维与系统开发环境中，许多高权限操作和系统管理任务必须在最高权限级别 `NT AUTHORITY\SYSTEM` 下运行。尽管操作系统内置了任务计划程序（`schtasks`）、Windows 服务以及 PsExec 等工具，但在实际工程落地中往往伴随着沉重的操作摩擦：
- **Schtasks** 需要繁琐的作业注册、轮询和输出重定向处理。
- 传统的 **Sysinternals PsExec** 常因硬编码的 IPC 服务名（`PSEXESVC`）触发企业 EDR（终端检测与响应）误报，且高度依赖外部二进制文件。
- **企业自动化运维** 急需轻量、无外部依赖的工具，能够直接嵌入部署脚本、CI/CD 运行器及远程管理平台中。

### 1.2 RemoteRun 解决方案
**RemoteRun** 应运而生。它基于现代 **.NET 8** 和底层 **Win32 P/Invoke API** 构建，是一个超高速、零外部依赖的双模工具，支持在本地通过直接令牌复制（Token Duplication）或在远程通过临时 Windows 服务调度，以 `NT AUTHORITY\SYSTEM` 权限执行任意命令。

---

## 2. 设计理念

1. **零外部依赖（Zero Dependencies）**：编译为真正的自包含单文件（`PublishSingleFile=true`），目标机器无需预安装 .NET 运行时。
2. **极速与高效**：本地执行通过 `SeDebugPrivilege` 与令牌窃取/复制技术（`CreateProcessWithTokenW`）绕过服务安装开销。
3. **安全与洁癖**：在所有执行路径（成功或异常）中，通过严格的 `try/finally` 块确保临时目录、配置文件和远程 SCM 服务被 100% 彻底清理。
4. **无缝易用**：支持双模式运行（真实终端下的交互式 Shell vs. 非交互式捕获输出/管道输入），并具备 UAC 自动提权能力。

---

## 3. 整体架构与双模调度

RemoteRun 采用统一的二进制架构，同一个可执行文件在运行时根据参数扮演两种角色：
1. **客户端 / 安装程序模式**：解析命令行参数（`Options.cs`），检查本地提权状态（`Program.cs`），并发起本地令牌复制（`TokenRunner.cs`）或远程服务部署（`ServiceRunner.cs`）。
2. **服务工作线程模式 (`--service`)**：由 Windows 服务控制管理器（SCM）触发，在 SYSTEM 会话中运行，执行命令并捕获输出（`ServiceWorker.cs`）。

```
                              [ RemoteRun.exe ]
                                     │
           ┌─────────────────────────┴─────────────────────────┐
           ▼                                                   ▼
   [ 本地执行路径 ]                                    [ 远程执行路径 ]
  (SeDebugPrivilege +                                   (\\machine\admin$ +
   通过 winlogon.exe 进行                                临时 Windows 服务 +
   令牌复制与 CreateProcessWithTokenW)                   服务工作线程模式)
```

---

## 4. 核心概念与技术设计

### 4.1 本地执行极速路径 (`TokenRunner.cs`)
对于本地 SYSTEM 执行，RemoteRun 避免了服务安装的开销：
- **权限获取**：在调用进程令牌上启用 `SeDebugPrivilege`。
- **令牌源发现**：定位现有的 SYSTEM 进程（例如 `winlogon.exe`）。
- **令牌复制**：以 `TOKEN_DUPLICATE` 权限打开该进程令牌，并调用 `DuplicateTokenEx` 生成主令牌。
- **进程派生**：使用 `CreateProcessWithTokenW` 并在无窗口或继承控制台句柄下启动目标程序，确保进程直接运行于 `NT AUTHORITY\SYSTEM`。

### 4.2 远程执行与本地回退机制 (`ServiceRunner.cs` & `ServiceWorker.cs`)
对于远程机器或本地服务回退场景：
- **二进制分发**：将 `RemoteRun.exe` 复制到远程机器的 ADMIN$ 共享（`\\machine\admin$\RemoteRun.exe`）。
- **服务注册**：通过远程 SCM 创建临时 Windows 服务（`RemoteRunSvc_<guid>`），指向 `RemoteRun.exe --service --workdir <dir>`。
- **配置与标准输入**：写入包含命令行与工作目录的 `config.ini`，并在管道输入时捕获 `input.txt`。
- **执行与捕获**：服务启动后，通过重定向管道执行目标命令，并将标准输出与错误分别写入 `output.txt` 和 `stderr.txt`，同时记录退出码 `exitcode.txt`。
- **确保清理**：调用端读取输出文件并打印，随后在 `finally` 块中停止并删除远程服务及所有临时文件。

---

## 5. 安全模型与最佳实践

- **UAC 深度集成**：如以普通用户启动，RemoteRun 将自动触发标准的 Windows UAC 提权提示（`runas`），确保具备必要权限。
- **无硬编码凭据**：完全依赖现有的 Windows 认证机制、SMB 上的 Kerberos/NTLM 机器信任以及 SCM 访问控制。
- **瞬态痕迹**：所有临时文件与 SCM 服务均为短暂瞬态（Ephemeral），在任务完成或失败后立即销毁。

---

## 6. 未来发展规划

- **v1.1**：通过命名管道实现实时远程 stdout/stderr 异步流式传输。
- **v1.2**：引入基于凭据的远程执行支持（`LogonUser` / `CreateProcessWithLogonW`），适配无 admin 共享访问的跨域场景。
- **v2.0**：集成插件化认证适配器及用于企业舰队管理的 Prometheus/OpenTelemetry 指标导出。
