# CrashTracker 静态链接构建指南 (Static Qt)

> 本发布包默认提供**动态 Qt** 构建（CrashTracker.exe + Qt6 DLL，windeployqt 部署）。
> 如需**静态链接**（单文件 EXE，无 Qt DLL），请按本指南自行构建。
> 发布包**不包含**静态版 EXE 与预编译 .lib，只提供预设与说明。

## 前置条件

1. **静态 Qt 工具链必须已安装**：
   - 本仓库预设指向 `C:/Qt-static/6.11.1/msvc2022_64`
   - 若未安装，请从 Qt 官网安装含 MSVC x64 的静态 Qt 包到该路径，
     或修改 `CMakePresets.json` 中 `msvc-static` 预设的 `CMAKE_PREFIX_PATH`。
2. vcpkg 工具链（`C:/vcpkg/scripts/buildsystems/vcpkg.cmake`，用于静态 Windows API）。

## 构建步骤

在发布包根目录（含 `CMakePresets.json`）执行：

```powershell
# 1. 打开 MSVC 环境
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat"

# 2. 配置静态预设
cmake --preset msvc-static

# 3. 构建 Release
cmake --build build_static --config Release
```

产物：`build_static/CrashTracker/CrashTracker.exe`（单文件，无需任何 Qt DLL）。

## 验证

```powershell
# GUI 启动
.\CrashTracker.exe

# CLI 分析（dump/trace/report 文本，含 --cli 前缀）
.\CrashTracker.exe --cli <dump_or_trace>

# 直接拖入 dump 文件亦可打开 GUI 分析
.\CrashTracker.exe crash_20260728_133521.dmp
```

## 常见问题

- **`C:/Qt-static/6.11.1/msvc2022_64` 不存在**：静态 Qt 未安装。安装或改 `CMAKE_PREFIX_PATH`。
- **链接错误找不到 Qt 静态库**：确认 vcpkg triplet 为 `x64-windows-static`（预设已设置）。
- **exe 体积明显偏大（~40-100MB）**：正常，静态 Qt 已把 GUI/网络/压缩等全部链接进 EXE。

## 集成静态 Lib

`CrashTrackerHandleLib`（crash_reporter）本身不依赖 Qt，静态链接时直接：

```cmake
target_link_libraries(MyApp PRIVATE CrashTrackerHandleLib)
```

库自动随 `msvc-static` 预设以静态方式编译（无额外 Qt 依赖，仅 dbghelp.lib）。
