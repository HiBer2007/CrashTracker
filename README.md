# CrashTracker — 通用 Windows 崩溃追踪工具

> HiBer2007 系列软件的独立崩溃转储分析工具（GUI + CLI 双模式）。
> 发布协议：**OIHS 1.1**（见 `LICENSE`）。可独立分发 `CrashTracker.exe`，
> 供 **C++ / C / Java** 等任意语言项目在崩溃后调用分析（无需引入本仓库代码）。

## 这是什么

进程崩溃后由宿主（CrashTrackerHandleLib 或任意崩溃处理器）落盘
`crash-report/<时间戳>/` 目录（`.dmp` + `.trace` + `.meta` + `crash_signal.txt`），
本工具负责把这些现场文件**解析、展示、输出报告**：

- **GUI 模式**：窗口展示异常信息 / 系统信息 / 调用栈 / 模块列表 / 排查指南；
- **CLI 模式**：`--cli <file>` 报告写 stdout（脚本/服务器/无图形环境），
  `--cli --list` 列全部报告，`--cli --latest` 输出最新报告；
- **监视模式**：`--watch=<signalFile>` / `--watch-pid=<pid> --watch-dir=<dir>`
  在宿主"非异常退出"时自动抓取现场。

本仓库只含**分析工具**（EXE）。崩溃捕获库（供 C++ 项目链接的
`HiBerCTM::InstallCrashHandler` 等）在独立仓库
[CrashTrackerHandleLibCPP](https://github.com/HiBer2007/CrashTrackerHandleLibCPP)，
两者可分别独立使用——非 C++ 项目只需本仓库的 `CrashTracker.exe`。

## 快速构建（动态 Qt）

```powershell
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat"
cmake --preset msvc            # CMAKE_PREFIX_PATH 需指向本机 Qt6 (如 H:/Qt/6.11.1/msvc2022_64)
cmake --build build --config Release
windeployqt build/CrashTracker.exe   # 部署 Qt DLL 到产物目录
```

静态链接（单文件 EXE）见 `STATIC_QT_BUILD_GUIDE.md`。

## 命令行用法

```powershell
CrashTracker.exe                              # 空白窗口 (手动打开 dump/trace)
CrashTracker.exe "<dump 或 trace 路径>"        # 直接打开并分析
CrashTracker.exe --cli "<dump|trace|txt>"      # 报告写 stdout (不弹 GUI)
CrashTracker.exe --cli --list                  # 列出 crash-report/ 全部报告
CrashTracker.exe --cli --latest                # 输出最新一份完整报告
CrashTracker.exe --watch="crash_signal.txt"    # 监视信号文件 (500ms 轮询)
CrashTracker.exe --watch-pid=<pid> --watch-dir=<dir>   # 进程死亡后抓最新 dump
```

退出码：`0` 成功输出报告；`1` 无法加载文件或 `--cli` 缺参数。

## 与其他项目的集成

| 项目语言 | 方式 |
|----------|------|
| C++ | [CrashTrackerHandleLibCPP](https://github.com/HiBer2007/CrashTrackerHandleLibCPP) 提供捕获库；崩溃后自动拉起本工具 |
| C / Java / 其他 | 崩溃处理程序自行落盘 `.dmp/.trace/.meta` 后 `CreateProcess` 启动 `CrashTracker.exe --cli <file>`，从 stdout 读报告 |

## 文档

- `docs/CrashTracker.md` — 完整指南（接入、API、CLI、GUI、部署、报告目录结构）
- `docs/usage.md` — 使用文档（快速开始 / 公共 API / 典型用法 / 注意事项）
- `STATIC_QT_BUILD_GUIDE.md` — 静态链接构建（单文件 EXE）

## 许可证

本项目采用 **OH IT'S HiBer'S SHIT 私有许可证（OIHS）版本 1.1**。OIHS 是私有、源码可用的许可证，不是开源许可证，不向公众授予使用许可。

除 OIHS 1.1 明确允许的情形外，任何使用均须取得单独的书面 OIHS-UAL；商业使用须取得明确允许商业使用的 UAL。官方发布的二进制发行文件可无需 UAL 用于非商业用途。贡献受 OIHS-CLA 管辖（参见 https://github.com/HiBer2007/OIHS）。

- 英文正式文本：[LICENSE](LICENSE)
- 中文译本：[LICENSE.CN](LICENSE.CN)

SPDX-License-Identifier: LicenseRef-OIHS-1.1
