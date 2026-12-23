# Widget Plugin Development Guide (锁屏小组件插件开发指南)

[English](Widget-Plugin-Development-Guide) | [简体中文](Widget-Plugin-Development-Guide-ZH)

## 简体中文指南

### 1. 架构概述与安全隔离
**TouchpadPatternLogin** 支持在 Windows `LogonUI` 锁屏界面加载原生 C/C++ 扩展微件（`*.dll`）。所有插件均通过 **`PatternWidgetSDK.h`** 定义的纯 C 风格 ABI 接口与宿主通信，确保跨编译器二进制兼容，并与系统 DPAPI 加密凭据存储完全物理隔离。

* **插件加载目录**：`%ProgramData%\TouchpadPatternLogin\plugins\*.dll`
* **专属数据目录**：`%ProgramData%\TouchpadPatternLogin\widgets\`（通过 `PatternHostAPI::dataDir` 获取）
* **官方完整示例**：参见仓库中的 [`extension_CalWidget/`](https://github.com)（`CalendarWidget.dll`），完整展示了月历视图与原生多行 TODO 备忘录编辑器。

### 2. 核心 SDK 接口说明（`PatternWidgetSDK.h`）

每个插件 DLL 只需导出唯一一个 C 函数入口：

```cpp
extern "C" __declspec(dllexport) const PatternWidgetPlugin* __cdecl GetPatternWidgetPlugin(void);
```

#### 宿主提供能力（`PatternHostAPI`）
在 `OnInit(void* hostCtx, const PatternHostAPI* hostApi)` 中传入：

* `structSize` / `sdkVersion`：结构体大小与 SDK 版本校验（`PATTERN_WIDGET_SDK_VERSION = 2`）。
* `dataDir`：插件专属持久化存储目录（`%ProgramData%\TouchpadPatternLogin\widgets`）。
* `isEnglish`：界面语言标志，同步注册表 `HKLM\SOFTWARE\TouchpadPatternLogin\lang`（`true` 为英文，`false` 为简体中文）。
* `InvalidateSlot(hostCtx)`：请求重绘插件的边缘紧凑信息槽。
* `AcquireCenterCanvas(hostCtx)` / `ReleaseCenterCanvas(hostCtx)`：申请或释放中央画板独占控制权。
* `InvalidateCenterCanvas(hostCtx)`：在画板激活期间请求重绘中央画板。
* `SuspendHostHotkeys(hostCtx)` / `ResumeHostHotkeys(hostCtx)`：临时挂起或恢复宿主全局快捷键（`ESC`、`Space`、`Enter`），确保原生 `EDIT` 控件与微软输入法正常工作。

#### 插件生命周期与绘制回调（`PatternWidgetPlugin`）

* `OnInit` / `OnShutdown`：初始化状态、读取持久化数据，并在卸载时清理资源。
* `GetPreferredSlot`：声明期望挂载的槽位方向（`WIDGET_SLOT_TOP` / `BOTTOM` / `LEFT` / `RIGHT`）及建议宽高。
* `OnSlotPaint` / `OnSlotWindowMessage`：绘制锁屏摘要栏并响应悬停/点击事件。
* `OnCanvasEnter` / `OnCanvasLeave`：进入或退出中央画板独占模式时触发。
* `OnCanvasPaint` / `OnCanvasWindowMessage`：绘制展开后的交互界面并处理鼠标、键盘消息。

### 3. 开发规范与一键部署

1. **零外部依赖**：建议静态链接运行库，仅依赖系统自带 DLL（`user32`、`gdi32`、`comctl32`、`imm32`）。
2. **输入法与防丢保存**：创建/销毁原生 `EDIT` 控件时成对调用 `SuspendHostHotkeys` / `ResumeHostHotkeys`，并在子类化 `WM_DESTROY` 中自动保存未落盘文本，防止锁屏超时或 Spotlight 弹出导致丢失。
3. **安全原则**：插件必须部署在受管理员保护的 `%ProgramData%\TouchpadPatternLogin\plugins\` 目录中，严禁执行联网请求或启动外部子进程。
4. **编译与安装**：编译生成 64 位（`x64`）动态库 `MyLockWidget.dll`，放入 `TouchpadPatternConfig.exe` 同级的 `plugins\` 目录，以管理员身份运行配置程序并点击 **安装锁屏插件** 即可自动同步部署。
