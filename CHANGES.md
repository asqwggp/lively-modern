# 改动记录

## 2026-12-03 — 迁移至上游 `core-separation` 基线

基线由 v2.2.1.0 切换为上游 `core-separation` 分支 `bbffe033`(2026-12-02),部署方式由「单 `Lively.dll` 覆盖」改为完整构建包。

### 新增修复

- **explorer 重启后桌面黑屏**:`WorkerWHook_EventReceived` 在 raised desktop 模式下,`WorkerW` 销毁后
  只对壁纸窗口调整 Z 序、不重新挂载。旧父窗口已销毁,句柄被系统复用后"看似有效"实际不可用。
  现校验 `IsWindow(Handle)` 与父窗口是否为 `progman`,失效立即 `ResetWallpaperAsync()` 重建播放器。
- **恢复路径异常隔离**:`WorkerWHook_EventReceived`、`WndProc_TaskbarCreated`、`DisplaySettingsChanged_Hwnd`
  三处 `async void` 恢复入口加 try/catch,避免异常直接终止进程。

## 2026-12-21 — 加固异步恢复事件

- `Wallpaper_Loaded` 校验事件发送者并捕获异步异常,避免壁纸加载后的桌面设置操作异常逃出事件边界。
- `SystemEvents_SessionSwitch` 捕获解锁恢复中的异常,并按事件名统一记录恢复入口错误。
- 显示器变更处理把信号量获取纳入异常边界,只有成功获取后才释放,避免等待或释放异常破坏事件线程。
- 移除桌面壁纸设置中的恒真分支和不可达代码,并显式标记启动恢复中的非等待调用。
- `WindowUtil.IsDisplayCoveredByWindowGrid` 改用窗口矩形的精确并集计算覆盖率，避免网格近似把未覆盖区域误判为已覆盖。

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
