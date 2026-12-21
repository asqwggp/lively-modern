# Lively Wallpaper 代码审查与同类开源项目横向对比

审查日期：2026-12-03
审查对象：本机**正在运行**的 Lively Wallpaper v2.2.1.1
源码基线：`D:\as\code dev\Windows软件开发\lively-research\lively-core-separation`（AssemblyVersion 2.2.1.5，略新于安装版）
实证来源：本机运行日志、Windows 进程状态、GitHub issue 记录

---

## 一、结论先行

1. **本机确实在使用 Lively**，且**确实发生过 explorer 崩溃**，日志有明确记录（2026-12-02 21:57:12，explorer PID 32084 → 12592）。崩溃不是猜测，是事实。

2. **失败链条已定位到代码**：`WorkerW` 被销毁后，Lively 在 "raised desktop" 模式下的恢复路径只调整 Z 序、不重新挂载窗口，导致 WebView2 壁纸窗口句柄失效，随后连续抛异常，约 3 分钟后 explorer 崩溃。

3. **但"换个开源项目"在 Windows 上解决不了这个问题**。Windows 没有公开的"桌面背景层"API，所有动态壁纸（开源与商业）都只能往 explorer 的窗口树里注入窗口。这是路线固有代价，不是 Lively 独有缺陷。唯一不碰 explorer 的开源方案是"定时换静态壁纸"（WinDynamicDesktop），那就不是动态壁纸了。

4. **Lively 的代码质量在同类中属上游**：有恢复机制、有看门狗、有窗口类排除清单、有崩溃熔断。但它把这些机制写在了 30 处 `async void` 上，恢复路径本身会成为崩溃点——这是可修的实现缺陷，而非架构死路。

---

## 二、实证：本机日志还原的失败过程

### 2.1 12-02 的完整失败序列

```
21:54:15.4701  ERROR  WorkerW destroyed.                    ← 桌面层被销毁
21:54:15.4701  INFO   Initializing WorkerW                  ← Lively 开始重建
21:54:21.5653  INFO   WorkerW initialized 131790            ← 重建完成，6 秒
21:54:41.8818  ERROR  Wv20: InvalidOperationException
                      "在创建窗口句柄之前，不能在控件上调用 Invoke 或 BeginInvoke"
                      此后每 3~6 秒一次，持续至 21:57:09，共 17 次
21:57:12.2610  INFO   WM_TASKBARCREATED: New taskbar created.
21:57:12.2610  INFO   Explorer crashed, pid mismatch: 32084 != 12592
```

时间序列高度吻合，构成一条完整因果链：

**WorkerW 被销毁 → Lively 重建了 WorkerW → 但壁纸子窗口没有跟着重新挂载 → 壁纸进程持续操作已失效的窗口句柄 → 异常累积约 3 分钟 → explorer 崩溃重启。**

严格来说不能 100% 排除第三方因素（HDR 切换、驱动、DWM 重置都可能触发 WorkerW 销毁），但"WorkerW 销毁"与"explorer 崩溃"之间隔着 3 分钟、且中间夹着 17 次句柄异常，这个间隔与顺序指向 Lively 的恢复逻辑，而非 explorer 自身先崩。

### 2.2 12-03 的壁纸失效

```
11:21:55  ERROR  Wv20: Failed to show wallpaper window, handle is invalid.
11:22:59  ERROR  同上
11:29:39  ERROR  同上
13:11:16  ERROR  同上
13:13:28  ERROR  同上
13:13:37  ERROR  同上
13:13:50  ERROR  同上
```

同一根因的另一种表现：句柄失效后壁纸窗口无法显示，用户侧看到的就是**壁纸消失或黑屏**。这次没有触发 explorer 崩溃，但功能已失效且不会自愈。

### 2.3 其他日志的旁证

- `2026-12-02 21:54:21` 重建 WorkerW 得到句柄 `131790`，与 12:12 启动时的句柄**完全相同**——说明这是 Windows 复用了同一个句柄值，而壁纸进程缓存的旧句柄信息与新窗口不匹配。句柄值复用是这类 bug 的经典陷阱。
- 12-01、12-02 22:14、12-03 13:25 三次正常启动，`Initializing WorkerW` 均一次成功，说明注入本身是可靠的。问题集中在**运行期恢复**，不在首次注入。

---

## 三、代码层缺陷定位

### 3.1 核心缺陷：raised desktop 恢复路径不完整

`WinDesktopCore.cs:224-256`，`WorkerWHook_EventReceived`：

```csharp
if (isRaisedDesktopWithLayeredShellView)
{
    SetupDesktopLayer();                        // 重建 Progman / WorkerW / shellDLL_DefView
    var windowFlags = SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE;
    foreach (var item in wallpapers)
    {
        NativeMethods.SetWindowPos(item.Handle,  // ← 只调整 Z 序
            (int)shellDLL_DefView, 0, 0, 0, 0, windowFlags);
    }
    EnsureWorkerWZOrder();
}
else
{
    await ResetWallpaperAsync();                // ← 完整重建，路径正确
}
```

**问题**：raised desktop 分支只对已有壁纸窗口调用 `SetWindowPos` 调整 Z 序，**没有重新 `SetParent`**。当旧 WorkerW 被销毁、新 WorkerW 创建后，壁纸窗口的父窗口已经不存在，此时仅调整 Z 序无法把窗口重新挂到新父窗口下。窗口成为孤儿——句柄值可能仍然"有效"（被系统复用），但窗口不可见、不可操作，正是日志中 `handle is invalid` 与 `Invoke 前窗口句柄未创建` 的来源。

`else` 分支走 `ResetWallpaperAsync()` 完整重建，是正确的。**问题只出现在 raised desktop 模式**，而 24H2 + HDR 显示器（本机 2560×1600 Lenovo DisplayHDR）恰好落在这一分支。

### 3.2 恢复路径建在 `async void` 上

全项目 `async void` 共 **30 处**，其中 5 处正是系统事件的唯一恢复入口：

| 位置 | 处理器 | 触发场景 |
|---|---|---|
| `WinDesktopCore.cs:224` | `WorkerWHook_EventReceived` | WorkerW 被销毁 |
| `WinDesktopCore.cs:405` | `Wallpaper_Loaded` | 壁纸加载完成 |
| `WinDesktopCore.cs:651` | `DisplaySettingsChanged_Hwnd` | 分辨率/显示器变更 |
| `WinDesktopCore.cs:1075` | `WndProc_TaskbarCreated` | explorer 重启 |
| `WinDesktopCore.cs:1102` | `SystemEvents_SessionSwitch` | 锁屏/切换用户 |

`async void` 的异常没有承接者，会直接抛到 `SynchronizationContext`，成为未处理异常并终止进程。**也就是说：当系统出现异常、最需要恢复的时候，恢复代码自身最先崩掉。**

这与 issue #2949 "Explorer.exe reloads and Lively crashes after waking from sleep" 的描述完全一致——不是恢复失败，是恢复过程中崩了。

### 3.3 作者已知但未修的死锁风险

`WinDesktopCore.cs:651-656` 的注释原文：

> `// Only possible case of deadlock is if both methods gets executed simulataneously which is unlikely.`
> `// If required add a timeout to WaitAsync() for all the semaphore calls.`

`semaphoreSlimWallpaperLoadingLock` 的 `WaitAsync()` 无超时。`DisplaySettingsChanged_Hwnd` 与 `SetWallpaperAsync` 并发时（插拔显示器同时切换壁纸，是常见组合）会互相等待。作者识别了风险，选择了不处理。

### 3.4 依赖不断增长的窗口黑名单

`Lively.Common/WindowClassExclusions.cs` 维护了一份"需要忽略的窗口类"清单：

```
WorkerW, Progman, Windows.UI.Core.CoreWindow, MultitaskingViewFrame,
XamlExplorerHostIslandWindow, WindowsDashboard, Shell_TrayWnd,
Shell_SecondaryTrayWnd, NotifyIconOverflowWindow, RainmeterMeterWindow, _cls_desk_
```

每一行背后都是一个真实 issue（注释中直接引用 `#760` 对应 Coodesker）。这份清单的存在本身就是证据：**桌面注入方案必须靠穷举规避来维持，而不是靠接口契约**。Windows 每新增一个 Shell 窗口类，这份清单就要多一行，漏掉一行就多一种"壁纸挡住某某"或"某某导致判定错误"的 bug。

### 3.5 做得对的部分

客观地说，Lively 在同类中属于工程完整度较高的一档：

- **24H2 判据正确**：用 Progman 的 `WS_EX_NOREDIRECTIONBITMAP` 识别 raised desktop，而不是猜窗口结构
- **WorkerW 定位健壮**：`DesktopUtil.GetDesktopWorkerW()` 遍历全部候选并以 Progman 兜底，永不返回 NULL
- **explorer 崩溃识别**：用 PID 比对区分"真崩溃"与"DPI 变化导致的假警报"，并设 30 秒熔断（本机 `TaskbarCrashTimeOutDelay: 30`）
- **Z 序持续校验**：`EnsureWorkerWZOrder()` 每次变更后核对并纠正
- **独立进程模型**：每个壁纸是独立进程，播放器崩溃不拖垮主进程
- **看门狗**：`Lively.Watchdog` 独立进程监控主进程
- **窗口类排除清单**：主动规避已知冲突
- **遮挡检测按网格采样**：`ProcessMonitorGridTileSize: 50`，比逐窗口全量枚举轻得多

对比 LuminWallpaper（本地另一个 SDK 项目）在这些点上全部缺失，Lively 至少承认并处理了这些风险。

---

## 四、本机配置中的高危项

读取 `%LOCALAPPDATA%\Lively Wallpaper\Settings.json`，以下设置直接放大了崩溃概率：

| 设置项 | 当前值 | 含义 | 风险 |
|---|---|---|---|
| `AppFullscreenPause` | **0** | 全屏应用时不暂停壁纸 | 游戏/全屏视频时壁纸仍在渲染，与 DWM 争抢合成资源，HDR 下尤其容易触发合成器异常 |
| `DisplayPauseSettings` | **0** | 显示器关闭时不暂停 | 息屏/待机唤醒时壁纸与桌面层同时重建，是 WorkerW 销毁的高发时机 |
| `MouseInputMovAlways` | **true** | 鼠标移动时始终转发输入 | RawInput 钩子常驻输入链路，是已知卡顿源 |
| `BatteryPause` | 0 | 电池模式不暂停 | 仅影响功耗 |
| `PowerSaveModePause` | 0 | 节能模式不暂停 | 仅影响功耗 |

当前壁纸为 `.hv3`（Web 类型），播放器 `WebView2`，`VideoPlayerHwAccel: true`。**HDR 显示器 + WebView2 多进程 + 硬件加速 + 全屏不暂停**，是资源占用与合成复杂度的最重组合。

---

## 五、同类开源项目横向对比：问题在路线，不在项目

### 5.1 对比矩阵

| 项目 | 平台 | Star | 最后提交 | 技术路线 | 是否向 Shell 窗口树注入 | explorer 卡死/黑屏风险 |
|---|---|---|---|---|---|---|
| **Lively Wallpaper** | Windows | 20.3k | 2026-12-02 | SetParent 到 Progman/WorkerW | **是** | **结构性存在**（本机已实证） |
| **WinDynamicDesktop** | Windows | 5.1k | 2026-12-02 | 定时切换静态壁纸 | 否 | **无** |
| **linux-wallpaperengine** | Linux | 4.8k | 2026-10-30 | X11 root / Wayland layer | 否 | 不适用（无 explorer） |
| **mpvpaper** | Linux | 1.7k | 2026-08-29 | Wayland layer-shell | 否 | 不适用 |
| **wallpaper-engine-kde-plugin** | Linux | 2.7k | 2026-05-03 | KDE Plasma 插件 | 否 | 不适用（**已归档停更**） |
| Wallpaper Engine（商业，非开源） | Windows | — | — | 同 Lively（注入） | **是** | **结构性存在** |

### 5.2 关键判断

**Windows 平台上，"动态壁纸"与"不碰 explorer"在技术上互斥。**

- macOS 有 `NSWindow` 的 desktop window level，可以直接把窗口放到桌面层，不需要碰 Finder
- Wayland 有 `layer-shell` 协议，`mpvpaper` 一个几百行的 C 程序就能做视频壁纸
- X11 有 root window pixmap，直接画在根窗口上
- **Windows 没有任何等价的公开 API。** `IDesktopWallpaper` 只支持静态图片。想做动态壁纸，唯一路径是把窗口 `SetParent` 到 `Progman` 或 `WorkerW`——而这两个都是 explorer.exe 的窗口。

因此：

1. **换开源项目无法规避风险**。Windows 上走注入路线的开源项目只有 Lively 一个成熟选项，其余同类要么是 Linux 专属，要么是静态轮换。换成 Wallpaper Engine（商业）同样走注入路线，同样有大量 explorer 冲突报告。
2. **风险等级取决于是否注入，不取决于代码质量**。WinDynamicDesktop 有 5.1k star、代码质量未必优于 Lively，但它根本不注入，所以永远不会导致 explorer 卡死。
3. **Lively 的 issue 中相当比例被标为 `unrelated`**（DWM 崩溃、RetroBar 冲突、音频按钮崩溃），说明并非所有崩溃都该归因于它。但 `Explorer crashing after desktop switching`（#3245）、`Desktop icons become unresponsive until I stop Lively`（#2996）、`Explorer.exe reloads and Lively crashes after waking from sleep`（#2949）这类是明确指向 Lively 的，且与本机日志的失败模式一致。

### 5.3 已知的 Lively explorer 相关 issue（真实记录）

| 编号 | 标题 | 状态 |
|---|---|---|
| #3245 | Explorer crashing after desktop switching | 开放 |
| #3027 | Windows File Explorer crashes | 开放（unable to reproduce） |
| #2996 | Desktop icons become unresponsive until I stop Lively | 开放 |
| #2949 | Explorer.exe reloads and Lively crashes after waking from sleep | 开放 |
| #2950 | Pressing Ctrl+T in Windows File Explorer causes a crash | 开放（unable to reproduce） |
| #2024 | Lively crashes explorer.exe when swapping tablet mode | 开放 |
| #1817 | Lively crashes after resolution change | 已修复 |
| #802 | Wallpaper disappearing after sleep when slideshow enabled | 已修复 |

`unable to reproduce` 占比不低，说明这类问题高度依赖具体硬件/驱动/系统版本组合，维护者难以稳定复现——这本身也是桌面注入路线的特征：**它的正确性依赖于未文档化的系统内部状态**。

---

## 六、处置建议

### 6.1 立即可做（不改代码，降低触发概率）

按收益排序：

1. **把 `AppFullscreenPause` 改为 1**（全屏时暂停）。这是单项收益最大的改动：游戏与全屏视频期间完全退出合成竞争，HDR 下的合成器异常会显著减少。
2. **把 `DisplayPauseSettings` 改为 1**（显示器关闭时暂停）。息屏唤醒是 WorkerW 重建的高发时机，暂停可避开这一窗口期。
3. **关闭 `MouseInputMovAlways`**（改为 false）。壁纸若非交互式（`.hv3` 静态 Web 壁纸通常不需要鼠标），常驻 RawInput 转发是纯负担。
4. **考虑把壁纸从 Web 类型换为 Video 类型**。WebView2 是多进程 + Chromium 合成器，与 DWM 的交互面比 mpv 大得多；本机日志中所有异常都来自 `WebWebView2`，没有一条来自视频播放器。若壁纸内容允许，换 Video 类型可规避整类问题。

### 6.2 若愿意打补丁（针对 3.1 的核心缺陷）

最小修复：在 `WorkerWHook_EventReceived` 的 raised desktop 分支中，`SetupDesktopLayer()` 之后对每个壁纸窗口补一次重新挂载，而不是仅 `SetWindowPos`：

```
重建后：SetWindowStyle(WS_CHILD) → SetWindowTransparency(255)
        → SetParent(item.Handle, progman)
        → SetWindowPos(item.Handle, shellDLL_DefView, ...)
        → EnsureWorkerWZOrder()
```

即把 `TryAttachToDesktop()` 的逻辑复用一遍，而非只做 Z 序调整。

同时建议把 5 处关键 `async void` 改为 `async Task` 并由调用方 `try/catch` 包裹（或至少内部整体 `try/catch` + 日志），避免恢复路径自身成为崩溃点。

代价：需要自行编译 Lively（.NET + WinUI 3 工具链），且上游更新后需重新合并。若不打算长期跟进，不建议走这条路。

### 6.3 若不想再承担这类风险

只有一条路：**放弃动态壁纸，改用 WinDynamicDesktop 类方案**（按时段切换静态壁纸，5.1k star，仍在维护，架构上不接触 explorer）。代价是失去动态效果。

### 6.4 不建议的选项

- **换用其他 Windows 动态壁纸软件**：走同一路线，风险同类，不解决问题
- **继续用 LuminWallpaper**：该 SDK 从未在本机构建成功过，且防护机制全面缺失（详见附录），比 Lively 差一个数量级

---

## 七、关于本地另一个项目（LuminWallpaper）

位于同一目录的 `LuminWallpaper/` 是另一个动态壁纸 SDK，**与本机正在运行的 Lively 无关**，且核实结果为：

- git 工作区干净，无任何本地改动（`git status` / `stash` / `reflog` 均无记录）
- `build.bat` 指定的 `D:\as\other\lumin-build` 与运行日志均不存在 → **从未成功构建或运行**
- 上游 18 stars、1 open issue、最后提交 2025-09-02（停更 15 个月）

其 Windows 实现（585 行）相对 Lively 缺失全部防护：无 explorer 重启处理、无 WorkerW 销毁处理、无显示器变更处理、无 Z 序校验、无进程隔离、`__try` 出现 0 次。**它不是本机崩溃的原因，也不应作为替代方案。**

---

## 附录：审查方法

- 读取本机运行状态：`Get-Process` 确认 Lively.exe / Lively.Player.WebView2 / Lively.Watchdog 三个进程
- 读取安装版本：`Lively.exe` 2.2.1.0、`Lively.dll` 2.2.1.1（2025-09-18）
- 读取用户配置：`Settings.json`（108 项）、`WallpaperLayout.json`
- 读取运行日志：`logs/` 下 5 份日志全文，提取 ERROR 级别与 WorkerW/Taskbar 事件
- 静态审查源码：`WinDesktopCore.cs`（1327 行）、`DesktopUtil.cs`、`WindowUtil.cs`、`WindowClassExclusions.cs`、`WebWebView2.cs`、`WatchdogProcess.cs`
- 上游数据：GitHub REST API（仓库已迁移至 `lively-community/lively`），查询时间 2026-12-03
- issue 记录：GitHub issue 搜索页，关键词 `explorer crash`
- 同类项目数据：GitHub REST API 逐个查询 star / 最后提交 / 归档状态
- **未执行动态测试**：当前 Lively 正在运行，主动触发 WorkerW 销毁会直接影响当前会话，不具备安全测试条件
