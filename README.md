# dotSharK

轻量级 Windows **yt-dlp 图形界面**，使用 C# / WinForms / .NET Framework 4.8 开发。提供暗黑界面、视频格式选择、播放列表、下载队列、浏览器右键静默下载与便携运行。视频解析和下载由外部 yt-dlp 完成。

- [下载正式版本](https://github.com/rampageX/dotSharK/releases)
- [更新记录](ChangeLog.md)
- [Chromium 浏览器扩展说明](BrowserExtension/README.md) · [Firefox / Floorp 扩展说明](BrowserExtensionFirefox/README.md)

## 功能

- **格式选择**：显示分辨率、编码（AV1 / VP9 / HEVC / H.264）、HDR 类型、帧率、容器及估算大小；默认展示最高三个分辨率档，可取消限制。
- **播放列表和队列**：单视频或勾选批量下载；支持统一格式、音轨、封装、字幕，实时进度、并发、暂停、继续及重试。暂停保留 yt-dlp 的 `.part` 文件；能否续传取决于网站与协议。
- **浏览器静默下载**：支持 Chromium 与 Firefox 系浏览器的右键发送及 Native Messaging；浏览器任务进入主队列，使用独立保存目录与编码优先级。
- **高级网络选项**：主代理、地域验证代理、按站点直连、Cookies、分片并发、aria2c 站点规则和自定义 yt-dlp 参数。
- **便携暗黑 UI**：单个主程序 EXE（UI DLL 内嵌）、托盘运行、记忆窗口位置和大小、剪贴板链接提示。
- **工具管理**：按需指定 yt-dlp、FFmpeg / FFprobe、Deno、aria2c，并可在界面检查和更新支持的工具。

## 下载与运行

1. 从 [Releases](https://github.com/rampageX/dotSharK/releases) 下载 Windows 正式发布 ZIP，解压后运行 `dotSharK.exe`。
2. 系统要求 Windows 10/11 和 .NET Framework 4.8。无需安装 Visual Studio 或外置 UI DLL。
3. 在「配置 → 外部工具」指定 `yt-dlp.exe`；混流、元数据和字幕处理通常还需要 `ffmpeg.exe` 与 `ffprobe.exe`。按需要配置 Deno 和 aria2c。工具路径留空时会检查主程序目录及 `tools` 子目录。
4. 选择下载目录、视频格式并开始下载。浏览器右键发送需先按对应扩展说明安装和注册 Native Host。

**发布包不捆绑外部下载工具**。请从各工具官方来源获取，或使用程序的外部工具更新功能。

## 配置与便携数据

- 主配置：程序目录中的 `dotSharK.ini`；默认下载目录：`Downloads/`；静默下载默认目录：`Downloads/Silent/`。
- 浏览器任务记录：`SilentQueue/Pending/`、`SilentQueue/Active/`；托盘日志：`Logs/tray-ui.log`。
- 浏览器 Native Host 清单保存在 `BrowserExtension/NativeMessaging/`；移动主程序后需重新运行浏览器插件注册。
- 代理配置会以可携带的 URL 转义明文保存在 INI 中，**包含代理账号密码时请保护配置文件**。浏览器 Cookies 仍由浏览器管理；也可指定 Netscape Cookies 文件。
- 绝对路径可能需要在移动程序后调整；不同程序目录使用各自的运行数据。程序不读取外部 yt-dlp 配置文件。

## 源码与构建

主程序在 `src/`，暗黑 UI 基础库及相关工程在 `ui-v2/`；`BrowserExtension/` 与 `BrowserExtensionFirefox/` 是浏览器扩展源码，`ci-tests/` 和 `.github/workflows/` 是自动化测试与构建工作流。

在 Windows 上安装 .NET Framework 4.8 Developer Pack 和支持 MSBuild 的 .NET SDK 后运行：

```powershell
dotnet build src/dotSharK.csproj -c Release
```

主程序输出到 `src/bin/Release/dotSharK.exe`。仓库根目录不保存编译产物，发布文件请使用 [Releases](https://github.com/rampageX/dotSharK/releases)。

## 项目与依赖

- [yt-dlp](https://github.com/yt-dlp/yt-dlp)：解析与下载引擎
- [FFmpeg](https://ffmpeg.org/)：音视频混流与后处理
- [aria2](https://github.com/aria2/aria2)：可选下载器
- [Deno](https://deno.com/)：可选 JavaScript 运行时

许可证参见 [LICENSE](LICENSE)。历史版本功能及修复参见 [ChangeLog.md](ChangeLog.md)。
