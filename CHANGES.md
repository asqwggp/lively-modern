# 改动记录

## 2026-12-03 — 迁移至上游 `core-separation` 基线

基线由 v2.2.1.0 切换为上游 `core-separation` 分支 `bbffe033`(2026-12-02),部署方式由「单 `Lively.dll` 覆盖」改为完整构建包。

### 新增修复

- **explorer 重启后桌面黑屏**:`WorkerWHook_EventReceived` 在 raised desktop 模式下,`WorkerW` 销毁后
  只对壁纸窗口调整 Z 序、不重新挂载。旧父窗口已销毁,句柄被系统复用后"看似有效"实际不可用。
  现校验 `IsWindow(Handle)` 与父窗口是否为 `progman`,失效立即 `ResetWallpaperAsync()` 重建播放器。
- **恢复路径异常隔离**:`WorkerWHook_EventReceived`、`WndProc_TaskbarCreated`、`DisplaySettingsChanged_Hwnd`
  三处 `async void` 恢复入口加 try/catch,避免异常直接终止进程。

### 移除(上游已自行实现,不再需要)

| 原补丁 | 原内容 | 移除原因 |
|---|---|---|
| 0001 | 暂停时用 `SW_HIDE` 代替 `DebugActiveProcess` 冻结子进程 | 上游 `Pause()` 只发 `LivelySuspendCmd`,已无冻结逻辑 |
| 0002 | WebView2 pause/play 幂等 | 上游方法已极简化 |
| 0003 | 仅在完全遮挡时隐藏窗口 | 上游不再隐藏窗口 |
| 0004 | 暂停过渡防抖 | `ScheduleHide` 已不存在 |
| 0005 | 遮挡检测快路径 | 遮挡检测迁至 `Core/Suspend/Playback.cs`,由 `ProcessMonitorAlgorithm` 驱动 |
| 0006 | 中文 README | 已并入 README.md |
| 0007 | 系统级暂停隐藏窗口 | `PauseForSystemState` 已不存在 |

### 保留并适配

- **0008**:explorer 重启后的恢复校验,适配上游新增的 `isWorkerWParent` 分支条件。

---

## 历史记录 — v2.2.1.0 基线(DLL 补丁模式,2025-09 至 2026-12)

以 v2.2.1.0(commit `6860a40`)为基线,通过覆盖单个 `Lively.dll` 部署。

- **2025-09-17**:暂停由 `DebugActiveProcess` 冻结改为 `ShowWindow(SW_HIDE)`,解决 explorer 对冻结子窗口
  发同步消息导致的挂死(事件 1002 + AppHangXProcB1)。
- **2025-09-17**:仅在完全遮挡(≥95%)时隐藏,避免拖动窗口时静态壁纸闪现。
- **2025-09-17**:隐藏加 500ms 防抖,隐藏期间 80ms 快轮询。
- **2026-10-15**:系统级暂停(电池/省电/锁屏)无条件隐藏。
- **2026-12-02**:`ShowWallpaperWindow` 校验 `IsWindow(Handle)` 与返回值;`WorkerWHook_EventReceived`
  检测窗口失效立即 `ResetWallpaperAsync()`。
- **2026-12-03**:暂停改为只发 suspend 命令暂停 rAF/媒体,不再 `SW_HIDE`——隐藏会使 WebView2 的
  DirectComposition 表面失效并留下黑色层。

---

## 构建说明(2026-12-03)

完整解决方案需要两套工具链,原因是上游混用了 SDK 风格项目与 .NET Framework 旧式 csproj:

| 项目类型 | 项目 | 构建方式 |
|---|---|---|
| SDK 风格(net9.0 / netstandard2.0) | 主程序、Common、Models、Grpc、UI、ML 等 11 个 | `dotnet build` |
| 旧式 csproj(net472) | WebView2、CefSharp、Vlc、Wmf、Watchdog、Screensaver | VS 的 `MSBuild.exe` |

### 环境要求

- .NET SDK 10(目标框架 `net9.0-windows10.0.18362.0`)
- .NET Framework 4.7.2 目标包(`Reference Assemblies\...\.NETFramework\v4.7.2`)
- VS BuildTools 的 MSBuild

### 两处构建适配

1. **Vlc / CefSharp 的资源编译**:两者的 `Form1.resx` 含非字符串资源,ResGen 会报
   `MSB3822`/`MSB3823`。已在 csproj 中启用 `GenerateResourceUsePreserializedResources`
   并引用 `System.Resources.Extensions`。
2. **VS MSBuild 缺少 dotnet SDK 解析器**:`Microsoft.NET.Sdk.ImportWorkloads.props` 无条件导入
   `Microsoft.NET.SDK.WorkloadAutoImportPropsLocator`,该定位器仅由 dotnet CLI 在运行时提供。
   构建时用 `MSBuildSDKsPath` 指向一份移除了该导入的 SDK 副本即可。

### 产物

`dist/` 目录为可部署形态,与安装目录结构一致:

```
Lively.exe + 主程序 dll + Assets/ + 语言目录
Plugins/
  UI/  WebView2/  CefSharp/  Vlc/  Wmf/  Watchdog/  Screensaver/
```

打包后约 359 MB(已剔除 `runtimes/` 下 android / ios / linux / osx 等无关平台二进制,原始 1495 MB)。

