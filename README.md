
# Lively Modern(非官方修改版)

> **Unofficial fork.** 本仓库是 [Lively Wallpaper](https://github.com/rocksdanister/lively) 的非官方修改版,
> 原作者为 Dani John(rocksdanister)及贡献者;本仓库与上游无隶属关系、未获其背书。

- 基于上游 **v2.2.1.0**(commit `6860a40`)修改,由 **asqw** 维护。
- **下载安装**:[Releases](https://github.com/asqwrggp/lively-modern/releases) 提供修补版 `Lively.dll`(x64,要求已安装官方 v2.2.1.0):完全退出 Lively → 备份安装目录内的 `Lively.dll` → 用发布文件覆盖 → 启动。回滚:用备份覆盖回去。
- 目标:稳定性修复、性能优化与现代化改进;分享给需要的人,无商业目的,不对下游附加任何限制。
- 许可:**GPL-3.0**(与上游一致,完整许可证见 [LICENSE](LICENSE));修改版按同一许可证发布,完整对应源码即本仓库。
- 改动记录详见 [CHANGES.md](CHANGES.md)。

## 当前修改内容(基于 v2.2.1.0)
1. **修复资源管理器(explorer)挂死重启问题**
   原实现用调试器(`DebugActiveProcess`)冻结 WebView2 的 GPU 子进程;该进程的窗口寄生在 Windows 桌面窗口树中,explorer 在切虚拟桌面 / Win+D / 重建桌面等操作时会对子窗口做同步消息,遇到被冻结的窗口即挂死,最终被 WER 强制关闭重启(黑屏、桌面重载,事件 1002 + AppHangXProcB1 "Waiting on: msedgewebview2.exe")。
   现改为**隐藏窗口 + Chromium 自动停止渲染**:暂停期间不再改变任何进程的运行状态,窗口消息循环始终存活,shell 永远不会被卡住。
2. **暂停行为更稳健、更省资源**
   - 仅当屏幕被**真正全屏覆盖(≥98%)**时才隐藏窗口以节省 GPU/CPU;未覆盖桌面时的暂停为空操作,避免"静态壁纸闪现";
   - 隐藏带 **500ms 防抖**,避开最大化/全屏过渡动画期间的可见切换;
   - 隐藏期间以 **80ms 快轮询**(含覆盖窗口缓存快路径,开销≈微秒级)监控,窗口一缩回/最小化立即恢复显示;
   - 全屏游戏等场景下,壁纸窗口隐藏后 Chromium 停止渲染 → GPU 占用 ≈ 0。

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
</p>

[![GitHub release](https://img.shields.io/github/release/rocksdanister/lively/all.svg)](https://github.com/rocksdanister/lively/releases)
[![Github all releases](https://img.shields.io/github/downloads/rocksdanister/lively/total.svg)](https://github.com/rocksdanister/lively/releases)
[![GitHub stars](https://img.shields.io/github/stars/rocksdanister/lively.svg)](https://github.com/rocksdanister/lively/stargazers)
[![Documentation](https://img.shields.io/badge/Docs-WIP-red.svg)](https://github.com/rocksdanister/lively/wiki)
[![Issues](https://img.shields.io/github/issues/rocksdanister/lively.svg)](https://github.com/rocksdanister/lively/issues)
[![Crowdin](https://badges.crowdin.net/lively-wallpaper/localized.svg)](https://crowdin.com/project/lively-wallpaper)

## Contents
- [About](#about)
- [Features](#features)
- [Download](#download)
- [Support](#support)
- [License](#license)

## About
<img src="/resources/main_preview.gif" width="600" height="338"/>

Animated desktop wallpapers, bring your desktop to life!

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
##### Microsoft Store (Windows 10 1809 or above)

[<img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="142px" height="52px">](https://apps.microsoft.com/store/detail/9NTM2QC6QWS7)

##### [Installer (Windows 10 1903 or above)](https://github.com/rocksdanister/lively/releases/latest)

Installer may give Smartscreen warning, [discussion.](https://github.com/rocksdanister/lively/issues/9)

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

#### Patreon
Financially support Lively by become a patreon member and get your name listed in-app, [learn more..](https://patreon.com/rocksdanister)

#### Spread the word
Star this repository, leave a Microsoft store review or tell your friend.. any help is welcome :)

## License
Lively is licensed under [GPL-v3.](https://github.com/rocksdanister/lively/blob/core-separation/LICENSE)
