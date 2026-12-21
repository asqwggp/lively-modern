# 构建指南

完整构建需要两套工具链：上游混用了 SDK 风格项目与 .NET Framework 旧式 csproj。直接对 `Lively.sln` 运行 `dotnet build` 无法正确构建部分旧式播放器项目。

| 项目类型 | 项目 | 构建方式 |
|---|---|---|
| SDK 风格(net9.0 / netstandard2.0) | 主程序、Common、Models、Grpc、UI、ML 等 11 个 | `dotnet build` |
| 旧式 csproj(net472) | WebView2、CefSharp、Vlc、Wmf、Watchdog、Screensaver | VS 的 `MSBuild.exe` |

### 环境要求

- .NET SDK 10(目标框架 `net9.0-windows10.0.18362.0`)
- .NET Framework 4.7.2 目标包(`Reference Assemblies\...\.NETFramework\v4.7.2`)
- VS BuildTools 的 MSBuild

### 构建命令

主程序及其依赖项目:

```powershell
dotnet build src\Lively\Lively\Lively.csproj -c Release -p:Platform=x64
```

独立重建 WinUI 设置界面插件:

```powershell
dotnet build src\Lively\Lively.UI.WinUI\Lively.UI.WinUI.csproj -c Release -p:Platform=x64
```

在 Visual Studio Developer PowerShell 中构建旧式播放器和工具项目:

```powershell
$projects = @(
    'Lively.Player.WebView2',
    'Lively.Player.CefSharp',
    'Lively.Player.Vlc',
    'Lively.Player.Wmf',
    'Lively.Utility.Watchdog',
    'Lively.Utility.Screensaver'
)

foreach ($name in $projects) {
    $project = "src\Lively\$name\$name.csproj"
    $platform = if ($name -eq 'Lively.Player.Vlc') { 'AnyCPU' } else { 'x64' }
    msbuild $project /restore /m /p:Configuration=Release "/p:Platform=$platform" /verbosity:minimal
    if ($LASTEXITCODE -ne 0) { throw "Build failed: $project" }
}
```

### 两处构建适配

1. **Vlc / CefSharp 的资源编译**:两者的 `Form1.resx` 含非字符串资源,ResGen 会报
   `MSB3822`/`MSB3823`。已在 csproj 中启用 `GenerateResourceUsePreserializedResources`
   并引用 `System.Resources.Extensions`。


### 产物

`dist/` 目录为可部署形态,与安装目录结构一致:

```
Lively.exe + 主程序 dll + Assets/ + 语言目录
Plugins/
  UI/  WebView2/  CefSharp/  Vlc/  Wmf/  Watchdog/  Screensaver/
```

该目录保留当前分发包结构；源码构建输出位于各项目的 `bin/Release` 目录。更新本机安装时，应将主程序输出复制到根目录，并把 UI 与播放器项目输出分别复制到对应的 `Plugins/` 子目录。
