# AdbLink

Windows 上的 Android 真机 / 模拟器调试工作台（便携版）：无线调试配对、低延迟投屏、即时重放取证、投屏与录像画质独立控制、连接稳定性压测、弱网与断网模拟。

**当前版本：v1.3.1**

## 下载

运行包与源码包通过 Release 分发，仓库内只保留文档。

| 文件 | 说明 |
|---|---|
| `AdbLink-v1.3.1.zip` | 运行包。整包解压后运行 `AdbLink.exe`，勿单独移动 EXE |
| `AdbLink-v1.3.1-source.zip` | 源码包：AdbLink 源码、构建脚本与构建用二进制依赖 |
| `adblink-v1.3.1-quality-testdata.zip` | 画质切换与缓存验证的脱敏数据 |
| `adblink-v1.3.1-quality-guide.md` | 画质控制说明（与 `docs/` 同步） |
| `adblink-v1.3.1-verification-report.md` | v1.3.1 画质切换验证报告 |
| `adblink-v1.3.1-quality-ui.png` | 画质控制界面截图 |

下载页：<https://github.com/Sueroyal/AdbLink/releases/latest>

> Release 附件名使用 ASCII：GitHub 会清除附件名中的非 ASCII 字符（中文会被删掉，空名会变成 `default`），因此附件与仓库内文档文件名不同，内容一致。

## 功能

- **无线调试**：Android 11 及以上系统自带无线调试的配对码配对；USB 转无线；断线自动重连。
- **投屏**：基于 scrcpy 的低延迟投屏，通道策略可选自动 / 仅 USB / 仅无线，可查看实际投屏通道。
- **即时重放**：后台滚动缓存 15 秒至 10 分钟，`Ctrl + Alt + R` 一键保存最近画面并附一张手机截图。
- **画质控制**：投屏与录像可选择独立两路编码或共享一路，码率 1–60 Mbps，分辨率、帧率、声音分开设置。
- **稳定性测试**：2 分钟至 24 小时的连接采样，输出 `stability-*.csv` 与摘要 TXT。
- **弱网与断网**：通过 WinDivert 在电脑侧注入延迟、丢包与限速，无需手机 root。

![画质控制界面](docs/images/画质界面.png)

## 运行环境

- Windows 10 / 11 x64
- .NET Framework 4.x（系统自带）
- Microsoft Edge WebView2 运行时（系统通常已安装）
- 整包解压运行，保持 `adb`、`scrcpy`、`ffmpeg`、`web`、`runtimes`、`windivert` 与 EXE 同级

## 文档

| 文档 | 内容 |
|---|---|
| [使用说明 v1.3.1](docs/使用说明-v1.3.1.txt) | 启动、无线配对、通道选择、延迟排查、稳定性测试、常见问题 |
| [画质使用说明](docs/画质使用说明.md) | 独立 / 共享画质，录制中调整码率，缓存与容量估算，快捷键 |
| [即时重放使用说明](docs/即时重放使用说明.md) | 缓存、保存回放、时间计算、文件命名与存放位置 |
| [验证报告 v1.3.1](docs/验证报告-v1.3.1.md) | 画质切换 50 次稳定性、长测、解码校验与兼容性结论 |
| [即时重放压力测试报告](docs/reports/即时重放压力测试报告.html) | 连续保存与缓存淘汰压力结果 |
| [稳定性测试报告](docs/reports/稳定性测试报告.html) | 连接采样与中断统计 |
| [产品开发路线图](docs/产品开发路线图.md) | v1.2 → v2.0 的范围与发布前验证项 |
| [游戏真机测试平台需求文档](docs/游戏真机测试平台需求文档.md) | 平台化需求背景 |
| [第三方组件与许可](docs/第三方组件与许可.txt) | adb / scrcpy / WinDivert / WebView2 / FFmpeg / Lucide 许可 |

## v1.3.1 要点

- 独立画质下，调整投屏只重开投屏窗口，调整录像只重建录像流，另一路进程保持不变。
- 跨编码器重建时按段导出，保留原始画质；已封存画面与正在导出的任务不被切换打断。
- 画质应用失败会重试，仍失败则回退原参数；v1.3 的参数可迁移。
- 以发布 ZIP 解压后的程序完成界面回归，920 / 1024 / 1440 像素宽度均无水平溢出。

详见 [验证报告 v1.3.1](docs/验证报告-v1.3.1.md)。

## 许可

AdbLink 自身代码版权归本项目所有。随包分发的第三方组件（Android platform-tools、scrcpy、WinDivert、Microsoft Edge WebView2、FFmpeg、Lucide Icons）分别遵循各自许可，详见 [第三方组件与许可](docs/第三方组件与许可.txt)。

> 回放捕获手机屏幕，可能包含通知及其他应用内容。仅在已授权的设备与测试场景中使用；分享录像、CSV 与日志前请先脱敏。
