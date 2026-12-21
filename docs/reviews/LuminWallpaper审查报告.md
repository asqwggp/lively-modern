# 动态壁纸项目代码审查与选型评估

审查日期：2026-12-03
审查对象：`D:\as\code dev\Windows软件开发\lively-research\`
审查范围：LuminWallpaper Windows 桌面集成层（585 行）、lumin-verify 验证工程、与 Lively Wallpaper 实现对比

---

## 一、本地资产定位

`lively-research` 目录下存在三个相互独立的部分，此前可能被混为同一个项目：

| 目录 | 性质 | 来源 | 本地改动 | 规模 |
|---|---|---|---|---|
| `LuminWallpaper/` | 动态壁纸 SDK（C++，跨平台） | clone 自 `jensroth-git/LuminWallpaper`，HEAD = `880a680` | **无**（git status 干净，无 stash，reflog 仅一条 clone 记录） | 1353 行 |
| `lumin-verify/` | **自建**验证工程（Win32 + GDI 最小 demo） | 手工编写 | 全部为自建内容 | 193 + 75 行 |
| `lively-core-separation/` | Lively Wallpaper 源码（C#/.NET） | 解压快照，非 git 仓库 | 无 | 769 文件 / 45 MB |

另有一份 `_lively-core-separation.zip`（38 MB）为上述快照的原始压缩包。

**关于"做过一些修改"的核实结果**：`LuminWallpaper` 工作区无任何未提交改动，文件 mtime 全部等于 clone 时间（2025-09-11 22:42）。实际的手工产出是 `lumin-verify/`——一个绕过 CMake 的直连 MSVC 构建脚本（`build.bat`）加 GDI 渲染验证程序，其中包含针对本机环境的适配（vcvars64 损坏、中文路径规避、`/utf-8` 强制）。

**重要事实**：`build.bat` 指定的工作目录 `D:\as\other\lumin-build` **不存在**，运行日志 `D:\as\other\lumin_demo_runtime.log` **也不存在**。结论是 **Lumin 从未在本机成功构建或运行过**。因此当前遭遇的 explorer 崩溃/黑屏不能直接归因于这份代码的实际执行；但下述缺陷是代码层面的客观事实，且与所述症状高度吻合。

---

## 二、核心结论

**LuminWallpaper 的 Windows 实现不具备生产可用性。** 它把桌面注入简化为"找到 WorkerW → SetParent → 结束"，缺少所有必要的生命周期管理。这类实现的问题不在单点 bug，而在于**没有状态机**：注入之后系统发生的任何变化（explorer 重启、显示器变更、DPI 变化、进程异常退出）都不会被感知或修复。

**建议不继续在此项目上投入。** 上游已停更 15 个月（最后提交 2025-09-02），18 stars / 1 open issue，无社区支撑；缺陷属架构级，非补丁可解。

---

## 三、崩溃与黑屏的因果链

桌面注入的本质是**向 explorer.exe 的窗口树里塞入一个外部进程的窗口**。Progman 与 WorkerW 都是 explorer 的窗口，对其执行 `SetParent` 会让 explorer 的 shell 线程收到 `WM_PARENTNOTIFY`，并接管该子窗口的绘制、裁剪与销毁责任。任何一处失配都会由 explorer 承担后果。

Lumin 的实现缺失了这条链上的全部防护：

```
外部窗口 SetParent(Progman)
        │
        ├─ 进程异常退出，未 SetParent(NULL) ──→ Progman 残留孤儿窗口
        │                                        └─ 反复启动 → 子窗口累积 → shell 线程负担递增
        │
        ├─ explorer 重启 ──→ Progman/WorkerW 句柄全部失效
        │                    └─ engine 窗口父窗口已销毁 → 退化为顶层窗口，满屏不透明黑窗
        │
        ├─ 显示器热插拔 / 分辨率变更 ──→ 窗口尺寸未跟随
        │                              └─ 旧尺寸覆盖虚拟桌面 → 黑屏
        │
        └─ 0x052C 在 explorer 忙碌时以 SMTO_NORMAL 同步投递
                             └─ 阻塞 shell 线程，超时后状态不确定
```

黑屏的两种典型成因在本实现中都能找到对应：**孤儿窗口退化为顶层窗口**（无 detach）与**尺寸失配覆盖全屏**（无 `WM_DISPLAYCHANGE` 处理）。

---

## 四、缺陷清单

分级：P0 = 可直接导致 explorer 异常或系统级黑屏；P1 = 功能性错误或稳定性隐患；P2 = 质量问题。

### P0

**1. `Cleanup()` 从不解除父子关系**（`desktop_integration_windows.cpp:146-161`）

`Cleanup()` 仅重设壁纸并清零句柄，从未调用 `SetParent(g_engineWindowHandle, NULL)`。窗口在进程退出前始终是 Progman 的子窗口。进程若崩溃（而非正常退出），Progman 永久持有一个已销毁进程的窗口句柄记录。

**2. 无 explorer 重启恢复机制**

全文无 `RegisterWindowMessage("TaskbarCreated")`、无 `WinEventHook`、无句柄有效性轮询。explorer 重启后 `g_progmanWindowHandle` / `g_workerWindowHandle` 全部成为悬空句柄，`ConfigureWallpaperWindow` 的 `SetWindowPos` 会对无效句柄操作。

对照 Lively：`WinDesktopCore.cs:1075` 处理 `WM_TASKBARCREATED`，并用 **PID 比对**区分"explorer 崩溃"与"DPI 变化导致的误报"，还设有 30 秒内重复崩溃的熔断（弹窗提示并停止注入）。`WinDesktopCore.cs:230` 附近另有 `EVENT_OBJECT_DESTROY` 钩子，WorkerW 被销毁时自动重建。

**3. 显示器配置变更零处理**

无 `WM_DISPLAYCHANGE` 监听，无重新注入逻辑。`ConfigureWallpaperWindow` 只在启动时调用一次。

**4. `g_isPre24H2` 判据错误**（`:133-137`）

以"Progman 下是否存在 WorkerW 子窗口"推断系统版本。这个条件与 Windows 版本无必然关系：pre-24H2 下 Progman 本就没有 WorkerW 子窗口，但任何第三方程序在 Progman 下创建 WorkerW 也会使该判断为假，从而走错分支。分支走错的后果是窗口被 `SetParent` 到错误层级，表现为壁纸不显示或覆盖图标。

正确判据见 Lively `WinDesktopCore.cs:149`：检测 Progman 的 `WS_EX_NOREDIRECTIONBITMAP` 扩展样式，这才是"raised desktop with layered ShellView"的真实特征。

**5. `0x052C` 消息参数不正确**（`:118-126`）

本实现投递 `wParam=0, lParam=0`。社区与 Lively 的成熟实现使用 `wParam=0xD, lParam=0x1`（`WinDesktopCore.cs:155-162`）。参数不符时，部分 Windows 版本不会触发 WorkerW 创建，`Initialize()` 随后失败。同时 `SendMessageTimeout` 以 `SMTO_NORMAL` 同步投递到 explorer 的 shell 线程，超时后无任何结果校验（`result` 被赋值但从未读取）。

### P1

**6. `EnumWindowsProc` 提前终止导致漏检**（`:89-99`）

找到 `SHELLDLL_DefView` 后立即 `return FALSE`，此时若同级的 WorkerW 查找失败（`g_workerWindowHandle == NULL`），枚举已终止，无法继续寻找正确目标，`Initialize()` 直接返回 false。某些布局下 `SHELLDLL_DefView` 直接挂在 Progman 下，此路径必然失败。

Lively 的 `DesktopUtil.GetDesktopWorkerW()`（`DesktopUtil.cs:38-55`）采用 do-while 遍历所有 WorkerW 直到找到承载 `SHELLDLL_DefView` 的那个，并以 `progman` 作为兜底返回值——永不返回 NULL。

**7. `GetWallpaperTarget(-1)` 返回未初始化字段**（`:189-204`）

跨屏分支构造 `MonitorInfo info;` 后只赋值 x/y/width/height，`workX/workY/workWidth/workHeight` 保持未初始化内存。调用方若读取工作区尺寸将得到随机值。

**8. `EnumerateMonitors()` 携带全局副作用**（`:163-187`）

每次调用都改写 `g_desktopX/g_desktopY`。而 `IsMonitorOccluded` → `FullscreenWindowEnumProc` 的坐标换算依赖这两个全局量。调用顺序一旦改变（例如启动后先取目标、后枚举显示器），坐标基准不一致，遮挡检测的矩形换算全部错位。

**9. 遮挡检测每帧全量枚举窗口**（`:378-387`）

`IsMonitorOccluded` 每帧执行一次 `EnumWindows`，对每个顶层窗口调用 `DwmGetWindowAttribute` + `GetWindowRect` + `GetClassNameA`。在 60 FPS 下相当于每秒 60 次全桌面窗口遍历。这既是明显的 CPU 开销，也构成了对 explorer 窗口树的持续高频查询。正确做法是订阅 `EVENT_SYSTEM_FOREGROUND` / `EVENT_OBJECT_SHOW` 等 WinEvent，仅在窗口拓扑变化时重算。

**10. 遮挡率计算重复计数**（`:289-314`）

`ComputeOcclusionFraction` 用采样点逐矩形判断，多个重叠窗口的矩形会各自命中同一采样点，但只计一次 `occludedCount`（有 `break`）——此点实际正确。真正的问题是**采样步长固定 100 px**：1920×1080 仅得约 190 个采样点，一个 200×200 的窗口可能完全落在采样网格之间而被漏判，导致"已全屏遮挡但仍渲染"的功耗浪费；反之大面积重叠时精度也不足。

**11. 壁纸恢复对非图片壁纸无效**（`:146-155`）

`SPI_GETDESKWALLPAPER` 读回路径再 `SPI_SETDESKWALLPAPER` 同路径。若用户原本使用幻灯片放映、纯色或聚焦壁纸，读回路径为空或无效，恢复后表现为纯色/黑屏——这是"退出后壁纸变黑"的直接原因。

**12. 无 SEH 保护**

Windows 实现中 `__try/__except` 出现次数为 **0**。跨进程 `SetParent`、`SendMessageTimeout` 到 explorer 均无异常隔离。若 explorer 侧在消息处理中抛异常，调用方无兜底。

**13. `SupportsDynamicWallpaper()` 硬编码 `true`**（`:568-571`）

即使 `Initialize()` 失败也返回 true，调用方无法据此判断可用性。

### P2

**14. 线程安全缺失**：全部状态为无锁全局变量（`g_progmanWindowHandle`、`g_desktopX/Y`、`g_selectedMonitor`、鼠标状态数组）。SDK 被渲染线程与 UI 线程同时调用时存在数据竞争。头文件未声明任何线程模型约束。

**15. DPI 感知使用旧 API**：`SetProcessDpiAwareness`（Win8.1）而非 `SetProcessDpiAwarenessContext`（Win10 1703+），且失败时静默继续，坐标可能被系统缩放。

**16. 窗口样式不可逆**：`ConfigureWallpaperWindow` 清除 `WS_OVERLAPPEDWINDOW`、添加 `WS_CHILD` 与 `WS_EX_LAYERED`，`Cleanup()` 不还原。若调用方复用同一窗口，状态已污染。

**17. Linux 实现残留调试代码**：`desktop_integration_linux.cpp:48` 在生产路径调用 `XSynchronize(g_display, True)`，强制每个 X 请求同步等待回复，性能损失显著。注释写明"for debugging"，但未加条件编译。

**18. `lumin-verify/main.cpp` 的构建期问题**：`sprintf_s` 失败返回 -1 时 `off` 变为负数，后续 `info + off` 指针运算为未定义行为；`GetDC` 在循环外获取、退出时释放，期间无重绘校验；无 `WM_DISPLAYCHANGE` 处理；GDI 无双重缓冲，渐变填充会撕裂。

---

## 五、与 Lively Wallpaper 的实现对比

Lively 是 Windows 平台唯一成熟的开源动态壁纸宿主（20.3k stars，1435 forks，最后推送 2026-12-02，仍在活跃维护）。两者在同一技术点上采取的策略差异：

| 维度 | LuminWallpaper | Lively Wallpaper |
|---|---|---|
| 架构 | 静态库，调用方自行管理窗口与循环 | 宿主 + 插件，壁纸运行在独立进程 |
| WorkerW 定位 | 单次 `EnumWindows`，命中即停，无兜底 | 遍历全部候选，以 Progman 兜底，永不返回 NULL |
| 24H2 判据 | 猜测"Progman 下有 WorkerW" | 检测 Progman 的 `WS_EX_NOREDIRECTIONBITMAP` |
| 0x052C 参数 | `(0, 0)` | `(0xD, 0x1)` |
| explorer 重启 | 无处理 | `WM_TASKBARCREATED` + PID 比对 + 30s 熔断 |
| WorkerW 销毁 | 无处理 | `EVENT_OBJECT_DESTROY` 钩子自动重建 |
| Z 序维护 | 一次性 `SetWindowPos` | `EnsureWorkerWZOrder()` 持续校验并纠正 |
| 显示器变更 | 无处理 | DisplayManager 事件驱动重排 |
| 崩溃隔离 | 无（同进程） | 独立进程 + `Lively.Utility.Watchdog` |
| 遮挡检测 | 每帧全量 `EnumWindows` | 事件驱动 |
| 失败恢复 | 返回 bool，无降级 | 异常类型 `WorkerWException` + 用户提示 + 熔断 |
| 维护状态 | 停更 15 个月，18 stars | 7 年历史，日更 |

**关键差异不在代码量，而在"是否把桌面注入视为一个需要持续维护的状态"。** Lively 用约 1300 行的 `WinDesktopCore` 专门处理生命周期，其中恢复与容错逻辑占了大半；Lumin 用 585 行完成首次注入后就假定世界不再变化。

需要指出的是，Lively 自身也并非无懈可击：414 个 open issues 中相当比例与多显示器、HDR、explorer 重启相关。但它至少有检测与恢复路径，失败是可见且可恢复的，而非静默累积。

---

## 六、更换与重构评估

### 结论

**推荐路线 A：以 Lively 作为宿主，放弃 LuminWallpaper。**

### 三条路径

**路线 A — 复用 Lively 作为宿主（推荐）**

Lively 支持 "Application" 类型壁纸：任意可执行程序可作为壁纸运行，由 Lively 负责注入、生命周期、恢复与崩溃隔离。自研渲染程序（raylib / Godot / Unity / 自定义引擎）只需输出一个普通窗口，无需触碰 Progman、WorkerW、`0x052C` 或任何 explorer 内部结构。

- 优点：零维护桌面集成层；获得多显示器、HDR、锁屏、explorer 重启恢复、看门狗等全部能力；上游活跃，问题有人修。
- 缺点：引入 .NET 运行时依赖；定制自由度受 Lively 插件模型约束；分发需随附 Lively 或引导用户安装。
- 适用：目标只是"让自己的渲染内容成为桌面壁纸"。

**路线 B — 重写 Lumin 的 Windows 层**

保留 SDK 形态（供引擎直接链接），但以 Lively 的 `WinDesktopCore` 为参考，补齐状态机：句柄有效性轮询 + `TaskbarCreated` 监听 + `EVENT_OBJECT_DESTROY` 钩子 + `WM_DISPLAYCHANGE` + Z 序校验 + detach 清理 + SEH 隔离。

- 优点：无运行时依赖，可深度定制，SDK 形态对引擎集成更友好。
- 缺点：需新增约 300–400 行状态管理代码，且必须长期跟进 Windows 版本变化（24H2 的 raised desktop 只是最近一次，历史上每次大版本都改过桌面窗口结构）。这是一项**持续维护承诺**，不是一次性开发。
- 适用：有明确的引擎集成需求，且愿意承担长期跟进成本。

**路线 C — 维持现状，仅用于实验**

保留 `lumin-verify` 作为技术验证工具，明确标注"不可用于日常桌面"。

- 适用：只想理解桌面注入原理，不打算日常使用。

### 关于"更换"的现实约束

Windows 平台的开源动态壁纸宿主实际上只有 Lively 一个成熟选项。其余项目（`linux-wallpaperengine`、`mpvpaper`、`plasma-wallpaper` 等）均为 Linux 专属，`WinDynamicDesktop` 只做静态壁纸轮换，不涉及桌面注入。因此"更换"在 Windows 上等价于"换用 Lively"，没有第三个候选。

---

## 七、如果继续使用现有代码，必须优先修复的项

按投入产出排序，前四项是"不修就会重现黑屏"的底线：

1. `Cleanup()` 中补 `SetParent(g_engineWindowHandle, NULL)` 并还原窗口样式（P0-1）
2. 增加 `TaskbarCreated` 监听与句柄有效性检查（P0-2）
3. 修正 `0x052C` 参数为 `(0xD, 0x1)`，并校验返回值（P0-5）
4. 用 `WS_EX_NOREDIRECTIONBITMAP` 替换 `g_isPre24H2` 判据（P0-4）
5. 补 `WM_DISPLAYCHANGE` 处理（P0-3）
6. `GetWallpaperTarget` 补全 `MonitorInfo` 初始化（P1-7）
7. 遮挡检测改为事件驱动（P1-9）
8. 壁纸恢复改为记录原始壁纸类型（图片/幻灯片/纯色）并分类恢复（P1-11）

即使全部完成，仍需承认：这套实现的安全边界取决于 explorer 的内部窗口结构，而后者是微软未文档化且随时可能变更的接口。

---

## 附录：审查方法与证据

- 静态阅读 `LuminWallpaper/src/platform/windows/desktop_integration_windows.cpp`（585 行全文）
- 静态阅读 `include/lumin.h`、`CMakeLists.txt`、`src/platform/linux/desktop_integration_linux.cpp`（节选）
- 静态阅读 `lumin-verify/main.cpp`、`build.bat`
- 对照阅读 `lively-core-separation/src/Lively/Lively/Core/WinDesktopCore.cs`（1327 行，重点 140–240、990–1100）与 `Lively.Common/Helpers/Shell/DesktopUtil.cs`（80 行全文）
- 上游活跃度取自 GitHub REST API（`/repos/{owner}/{repo}` 与 `/releases`），查询时间 2026-12-03
- 本地改动核实：`git status`、`git stash list`、`git reflog`、文件 mtime、构建产物与运行日志存在性检查
- 未执行动态测试：本机无构建产物，且桌面注入类代码的验证会直接影响当前 explorer 会话，不具备安全测试条件
