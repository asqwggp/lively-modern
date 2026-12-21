> 历史说明：本文仅对应 v2.2.1.0 单 DLL 补丁阶段，当前分支已改用完整构建包。请按 [当前构建指南](../build.md) 操作。

# Lively 崩溃修复版（lively-modern）

上游 [lively-community/lively](https://github.com/lively-community/lively) `core-separation` 分支的跟踪克隆，附带针对 **explorer 重启后桌面黑屏** 的修复。

基线：`bbffe033`（2026-12-02，上游最新提交）

---

## 为什么需要这个分支

上游 v2.2.1.0（2025-09-18 发布）在 explorer 重启后会出现桌面黑屏，持续到下一次任务栏重建：

1. explorer 重启销毁 `WorkerW`，Lively 收到 `EVENT_OBJECT_DESTROY` 并重建桌面层
2. 但在 "raised desktop" 模式（24H2 + HDR 显示器）下，恢复分支只对壁纸窗口调用 `SetWindowPos` 调整 Z 序
3. 旧 `WorkerW` 已销毁，壁纸窗口的父窗口不存在，窗口成为孤儿——句柄值被系统复用后"看起来有效"，实际不可用
4. WebView2 播放器持续抛 `InvalidOperationException`，最终拖垮 explorer，或壁纸永久不恢复

本机 2026-12-02 日志的实证：

```
21:54:15  WorkerW destroyed.
21:54:21  WorkerW initialized 131790
21:54:41  Wv20: InvalidOperationException（每 3~6 秒，共 17 次）
21:57:12  Explorer crashed, pid mismatch: 32084 != 12592
```

---

## 补丁内容（`patches/0001-explorer-restart-recovery.patch`）

全部集中在 `src/Lively/Lively/Core/WinDesktopCore.cs`，共三处：

### 1. WorkerW 恢复时校验壁纸窗口（核心）

`WorkerWHook_EventReceived` 的 raised desktop 分支，在调整 Z 序前先确认窗口仍然有效：

```csharp
if (!NativeMethods.IsWindow(item.Handle) ||
    NativeMethods.GetAncestor(item.Handle, NativeMethods.GetAncestorFlags.GetParent) != progman)
{
    Logger.Warn("Wallpaper window lost with the old desktop shell, rebuilding.");
    await ResetWallpaperAsync();
    return;
}
```

失效时直接重建播放器，而不是对僵尸句柄调 `SetWindowPos`。

### 2. `WorkerWHook_EventReceived` 加异常隔离

该方法是 `async void`，异常没有承接者，会直接终止进程。而它恰恰在桌面 shell 已经不健康时才运行。

### 3. `WndProc_TaskbarCreated` / `DisplaySettingsChanged_Hwnd` 加异常隔离

同样理由：`async void` 的恢复入口，失败不应带走整个应用。

---

## 与上游的关系

上游 2026-09-27 的 `Optional WorkerW parenting flag`（设置项 `IsWorkerWParent`）是另一条规避路径：开启后不再走 raised desktop，改用传统 `SetParent(hwnd, workerW)` 挂载，恢复时走完整的 `ResetWallpaperAsync()`。

两条路的目标一致，区别：

| | 本补丁 | `IsWorkerWParent=true` |
|---|---|---|
| 是否改变挂载方式 | 否 | 是（退回传统 WorkerW） |
| 默认生效 | 是 | 否（默认 false，UI 未暴露） |
| 24H2 raised desktop 下可用 | 是 | 需验证 |
| 已发版 | — | 否（仅在 `core-separation` 分支） |

保留本补丁的理由：不改变挂载方式，风险面最小，且不依赖未发布的功能开关。

---

## 构建

需要 .NET SDK 9 或更高（本机为 10.0.101），目标框架 `net9.0-windows10.0.18362.0`。

```powershell
# 仅主程序
dotnet build src\Lively\Lively\Lively.csproj -c Release -p:Platform=x64

# 完整解决方案（含播放器插件，分发用）
dotnet build src\Lively\Lively.sln -c Release -p:Platform=x64
```

主程序产物：`src/Lively/Lively/bin/x64/Release/net9.0-windows10.0.18362.0/`

---

## 分发注意（重要）

**不能只替换 `Lively.dll`。** 上游自 v2.2.1.0 以来改动了插件契约：

- `Lively.Grpc.Common/Proto/settings.proto` —— gRPC 协议变更
- `Lively.Models/Enums/LivelyMediaPlayer.cs` —— 播放器枚举变更
- `Lively.Player.CefSharp` / `Lively.Player.Vlc` —— 插件实现变更

主程序与 `Plugins/` 下的播放器进程版本不匹配会导致壁纸无法加载或 IPC 失败。分发时必须整套替换，或明确标注仅适用于同基线版本。

---

## 状态

- 上游跟踪：`core-separation` @ `bbffe033`
- 本节记录旧版 DLL 补丁文档编写时的状态；当前本机已切换到完整构建版本，安装目录为 `D:\应用程序\Lively Wallpaper`。
- 当前构建与部署流程见[构建指南](../build.md)。

---

## 相关文档

- `../reviews/Lively审查报告.md` —— 代码质量与同类项目横向对比
- `../reviews/LuminWallpaper审查报告.md` —— 另一个动态壁纸 SDK 的审查（独立项目，与本仓库无关）
