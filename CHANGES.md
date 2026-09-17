# 改动记录(CHANGES)

本仓库是 [Lively Wallpaper](https://github.com/rocksdanister/lively) 的非官方修改版,基于上游 **v2.2.1.0**(commit `6860a40`)。修补版 `Lively.dll`(x64)见 [Releases](https://github.com/asqwrggp/lively-modern/releases);安装:完全退出 Lively 后,用发布文件覆盖安装目录内的 `Lively.dll`(建议先备份原文件,回滚同理)。

## v2.2.1.1(2026-09-17)— 暂停机制重构

### 稳定性修复:暂停不再冻结进程
- **Fix explorer hang on pause: hide wallpaper window instead of freezing the GPU subprocess**
  移除对 WebView2 GPU 子进程的 `DebugActiveProcess` 冻结,改为隐藏壁纸窗口(Chromium 对不可见窗口会自动停止渲染),窗口消息循环保持存活,explorer 不再因等待被冻结的窗口而挂死重启。
- **Make WebView2 pause/play idempotent**
  暂停/恢复只在状态切换时执行(播放规则以 500ms 定时器反复调用,避免重复操作与日志刷屏)。
- **Only hide wallpaper window when the display is fully covered**
  仅当屏幕被窗口真实覆盖时隐藏;未覆盖的暂停为空操作,避免拖窗口时 grid 覆盖率抖动导致"静态壁纸闪现"。
- **Smooth pause transitions: debounce hiding and react to coverage changes immediately**
  隐藏加 500ms 防抖(避开最大化/全屏过渡动画);隐藏期间以 80ms 快轮询,窗口缩回/最小化后立即恢复显示;覆盖阈值提高为 98%(普通最大化不再隐藏)。
- **Fast-path coverage check to keep the hidden-state poll cheap**
  缓存"上次覆盖屏幕的窗口"并优先复查它,全量窗口枚举只在覆盖窗口消失时发生(轮询开销≈微秒级)。

### 行为说明
| 场景 | 行为 |
|---|---|
| 独占/无边框全屏(游戏、视频全屏) | 隐藏壁纸窗口 + 暂停媒体,GPU 占用≈0;退出全屏 ~80ms 内恢复 |
| 最大化窗口(任务栏可见) | 不隐藏,壁纸持续运行(无任何视觉切换) |
| 拖窗口 / 部分覆盖 | 暂停为空操作,无视觉变化 |
| 电池/省电等未覆盖场景的暂停规则 | 空操作(不隐藏、不停媒体) |

## 构建
```powershell
# 需要 .NET SDK 9+ 与 Windows(项目为 WPF 核心)
dotnet build src\Lively\Lively\Lively.csproj -c Release -p:Platform=x64
# 产物: src\Lively\Lively\bin\x64\Release\net9.0-windows10.0.18362.0\Lively.dll
```
替换已安装 Lively 的 `Lively.dll`(替换前先备份原文件)即可生效;上游发布新版本后,可将本仓库的提交依次重放到对应新 tag 上。
