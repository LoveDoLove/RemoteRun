# CLAUDE.md

For complete project guidelines, architecture documentation, build commands, and AI agent instructions, please refer to [AGENTS.md](./AGENTS.md).

## Quick Build Reference

- **Build (Debug):** `dotnet build RemoteRun/RemoteRun.csproj`
- **Build (Release):** `dotnet build RemoteRun/RemoteRun.csproj -c Release`
- **Publish (Self-Contained x64):** 
  ```sh
  dotnet publish RemoteRun/RemoteRun.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o ./publish/windows-latest-x64/RemoteRun
  ```
- **Installer (Inno Setup):** `ISCC.exe /DMyAppArch=x64 setup.iss`
