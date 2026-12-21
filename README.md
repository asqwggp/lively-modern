# Lively Modern

Lively Wallpaper 的非官方维护分支，基于上游 `core-separation`，由 asqw 维护。当前主要处理 Explorer 重启后的壁纸恢复，以及恢复事件中的异常隔离。

上游项目：[rocksdanister/lively](https://github.com/rocksdanister/lively)。本分支与上游无隶属关系，也未获上游背书。

## 下载与部署

完整 x64 构建包见 [Releases](https://github.com/asqwggp/lively-modern/releases)。部署时需要一起更新主程序和 `Plugins` 下的播放器；上游插件契约有变化，不能只替换 `Lively.dll`。

## 文档

- [构建指南](docs/build.md)：本机工具链、主程序和播放器构建步骤
- [改动记录](CHANGES.md)：本地分支修复与上游基线变更
- [上游 README 快照](docs/upstream/README.md)：上游原始项目说明
- [Lively 代码审查报告](docs/reviews/Lively审查报告.md)
- [旧版 DLL 补丁说明](docs/archive/旧版DLL补丁说明.md)：仅供 v2.2.1.0 历史参考

## 许可

本项目按 GPL-3.0 许可发布，见 [LICENSE](LICENSE)。
