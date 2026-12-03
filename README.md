# Lively Modern(非官方修改版)

> **Unofficial fork.** 本仓库是 [Lively Wallpaper](https://github.com/rocksdanister/lively) 的非官方修改版,
> 原作者为 Dani John(rocksdanister)及贡献者;本仓库与上游无隶属关系、未获其背书。

- 基于上游 **`core-separation` 分支** `bbffe033`(2026-12-02)构建,由 **asqw** 维护。
- **下载安装**:[Releases](https://github.com/asqwggp/lively-modern/releases) 提供**完整构建包**(x64)。
  解压后覆盖到 Lively 安装目录即可,或作为独立目录运行。
  > 注意:上游自 v2.2.1.0 起改动了插件契约(`settings.proto`、`LivelyMediaPlayer` 枚举、CefSharp/Vlc 播放器),
  > **不能只替换 `Lively.dll`**,主程序与 `Plugins/` 下的播放器进程必须同版本。
- 目标:稳定性修复;分享给需要的人,无商业目的,不对下游附加任何限制。
- 许可:**GPL-3.0**(与上游一致,完整许可证见 [LICENSE](LICENSE));修改版按同一许可证发布,完整对应源码即本仓库。
- 改动记录详见 [CHANGES.md](CHANGES.md)。

## 当前修改内容(基于上游 `core-separation` `bbffe033`)

上游在 v2.2.1.0 之后的 44 个提交中自行重写了暂停逻辑——`DebugActiveProcess` 冻结、
`ShowWallpaperWindow`、`ScheduleHide`、`PauseForSystemState` 全部移除,`Pause()` 只发送
`LivelySuspendCmd` 暂停 rAF 与媒体。**本仓库早期版本中的暂停类补丁(0001–0007)已不再需要,故全部丢弃。**

当前仅保留三项修复,全部位于 `src/Lively/Lively/Core/WinDesktopCore.cs`:

### 1. 修复 explorer 重启后桌面黑屏(核心)

`WorkerWHook_EventReceived` 在 "raised desktop" 模式(24H2 + HDR 显示器)下,`WorkerW` 被销毁后
只对壁纸窗口调用 `SetWindowPos` 调整 Z 序,不重新挂载。旧 `WorkerW` 已销毁,壁纸窗口的父窗口不存在,
窗口成为孤儿;句柄值被系统复用后"看起来有效",实际不可用,桌面一直黑到下一次任务栏重建。

现改为:先校验 `IsWindow(Handle)` 与父窗口是否为 `progman`,失效立即 `ResetWallpaperAsync()` 重建播放器。

### 2. `WorkerWHook_EventReceived` 异常隔离

该方法为 `async void`,异常没有承接者会直接终止进程,而它恰恰在桌面 shell 已不健康时才运行。

### 3. 任务栏重建 / 显示器变更异常隔离

`WndProc_TaskbarCreated` 与 `DisplaySettingsChanged_Hwnd` 同为 `async void` 恢复入口,失败不应带走整个应用。

## 与早期版本(v2.2.1.0 + DLL 补丁)的关系

早期版本以 v2.2.1.0 为基线,通过覆盖单个 `Lively.dll` 部署,补丁编号 0001–0008:

| 补丁 | 内容 | 当前状态 |
|---|---|---|
| 0001–0005 | 暂停改为隐藏窗口、遮挡检测、防抖、快路径 | 上游已重写吸收,丢弃 |
| 0006 | 中文 README | 已并入本文件 |
| 0007 | 系统级暂停隐藏窗口 | 上游 `PauseForSystemState` 已移除,丢弃 |
| 0008 | explorer 重启后恢复校验 | 保留并适配至新基线(即上文第 1 项) |

## 构建

需要 .NET SDK 9 或更高,目标框架 `net9.0-windows10.0.18362.0`。

```powershell
dotnet build src\Lively\Lively.sln -c Release -p:Platform=x64
```

## Changes / 改动记录
见 [CHANGES.md](CHANGES.md)。提交信息使用英文;原始提交与版权署名均保留。

## Disclaimer(免责声明)
This is an unofficial build, provided "AS IS", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. Use at your own risk. This project is not affiliated with or endorsed by the original Lively Wallpaper project or its author. See GPL-3.0 §§15–16.

## Upstream(上游)
- 原项目:https://github.com/rocksdanister/lively
- Lively is licensed under [GPL-v3](https://github.com/rocksdanister/lively/blob/core-separation/LICENSE).

---

> 以下为上游 README 原文(English, kept as-is):


<p align="center">
  <img alt="Files Logo" src="resources/figma_promo_16x9.jpg" width="450" />
  <h2 align="center">Lively Wallpaper</h2>
  <p align="center">
    <a href="https://livelywallpaper.net"><img alt="Website: livelywallpaper.net" src="https://img.shields.io/badge/Website-livelywallpaper.net-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white" height="40"></a>
  </p>
</p>

[![GitHub release](https://img.shields.io/github/release/rocksdanister/lively/all.svg)](https://github.com/rocksdanister/lively/releases)
[![Github all releases](https://img.shields.io/github/downloads/rocksdanister/lively/total.svg)](https://github.com/rocksdanister/lively/releases)
[![GitHub stars](https://img.shields.io/github/stars/rocksdanister/lively.svg)](https://github.com/rocksdanister/lively/stargazers)
[![Documentation](https://img.shields.io/badge/Docs-WIP-red.svg)](https://github.com/rocksdanister/lively/wiki)
[![Issues](https://img.shields.io/github/issues/rocksdanister/lively.svg)](https://github.com/rocksdanister/lively/issues)

## Contents
- [About](#about)
- [Features](#features)
- [Download](#download)
- [Support](#support)
- [License](#license)

## About
<img src="/resources/main_preview.gif" width="600" height="338"/>

Animated desktop wallpapers, bring your desktop to life!

**Official website: [livelywallpaper.net](https://livelywallpaper.net)**

#### Join Discussions:
* <a href="https://www.reddit.com/r/LivelyWallpaper/">Reddit</a>
* <a href="https://github.com/rocksdanister/lively/discussions/">Github</a>

## Features
*Wait a sec, preview gif clips take some time to load.*
#### Types Of Wallpapers
| Wallpaper | Example |  Interactive | Resolution | Performance |
|--|--|--|--|--|
| Video/GIF | <img src="/resources/wallpaper_video.gif" width="256" height="144"/><br><a href="https://www.pexels.com/video/blue-texture-abstract-leaves-7710243/">Video</a> by Rostislav Uzunov | No| Fixed | Fixed |
| Webpage | <img src="/resources/wallpaper_html.gif" width="256" height="144"/><br><a href="http://louie.co.nz/25th_hour/"> 25th Hour</a> by Loius Coyle  | Yes| Variable | Variable |
| Application/Games | <img src="/resources/wallpaper_emulator.gif" width="256" height="144"/><br>Run Unity or Godot games as wallpaper | Yes | Variable | Variable |
#### Screensavers
<img src="/resources/screen_saver.gif" width="600" height="338"/>

* Lively supports Windows screensaver.
* Any wallpaper can be used as screensaver.
* Multiple monitor supported.
* [Learn more..](https://github.com/rocksdanister/lively/wiki/Screen-Saver)
#### Automation
<img src="/resources/rotary_demo.gif" width="600" height="338"/>

* Lively can be controlled with command line arguments from terminal.
* Integrate with other languages like Python or scripting software AutoHotKey.
* [Learn more..](https://github.com/rocksdanister/lively/wiki/Command-Line-Controls)
#### Lively API
<img src="/resources/music_api.gif" width="600" height="338"/>

* Powerful set of API for developers to create interactive wallpapers.
* Get hardware readings, audio graph, music information..
* [Learn more..](https://github.com/rocksdanister/lively/wiki/API)
#### Machine Learning
<img src="/resources/wallpaper_depth.gif" width="600" height="338"/>

* Leverage Machine Learning inference to create dynamic wallpapers.
* [Learn more..](https://github.com/rocksdanister/lively/wiki/Machine-Learning)
#### More Features
- Minimal webpage renderer powered by chromium.
- Hardware accelerated video playback using mpv/vlc player with customizable video filters.
- Easy to use; Just drag'n'drop media or webpages into lively to set as wallpaper.
- Latest Windows 11 design using WinUI 3 + WindowsAppSDK framework.
- Efficient, Lively is native application designed for Windows.
- Fully opensource & free; no blackmagic, no features behind paywall.
- Shadertoy.com urls are supported as wallpaper.
#### Performance
 * Wallpaper playback pauses when fullscreen application/games run on the machine (~0% cpu, gpu usage). 
 * Set wallpaper playback rules based on running foreground application.
 * Can be set to pause wallpaper when running on battery power (laptops.)
 * Wallpaper automatically pauses when running remote desktop session.

**_Lively is not officially affiliated with Unity technologies, godot, shadertoy;_**
## Download
##### Website: [livelywallpaper.net](https://livelywallpaper.net)

##### Microsoft Store (Windows 10 1809 or above)

[<img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="142px" height="52px">](https://apps.microsoft.com/store/detail/9NTM2QC6QWS7)

##### [Installer (Windows 10 1903 or above)](https://github.com/rocksdanister/lively/releases/latest)

[Which version do I download?](https://github.com/rocksdanister/lively/wiki/Differences-Between-Distributions)

## Support
Are you a Lively fan and want to help out? here are some options..

#### Programmer
Code contributions are welcome, [learn more..](https://github.com/rocksdanister/lively/wiki/Contributing-Guidelines)

#### Designer
Help improve UI/UX of Lively, [learn more..](https://github.com/rocksdanister/lively/wiki/Contributing-Guidelines)

#### Localization
Help translate Lively to more languages, [learn more..](https://github.com/rocksdanister/lively-translations)

#### Suggestions & Bug report
Suggest new features or file bug reports to improve Lively, [learn more..](https://github.com/rocksdanister/lively/issues)

#### Spread the word
Star this repository, leave a Microsoft store review or tell your friend.. any help is welcome :)

## License
Lively is licensed under [GPL-v3.](https://github.com/rocksdanister/lively/blob/core-separation/LICENSE)
