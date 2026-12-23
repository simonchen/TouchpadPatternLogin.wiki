# Widget Plugin Development Guide

[English](Widget-Plugin-Development-Guide) | [简体中文](Widget-Plugin-Development-Guide-ZH)

---

## English Guide

### 1. Overview & Architecture
**TouchpadPatternLogin** supports native C/C++ lock-screen widget plugins (`*.dll`) inside the Windows `LogonUI` overlay. Plugins communicate strictly via the pure-C ABI contract in **`PatternWidgetSDK.h`**, ensuring binary compatibility and isolation from DPAPI credential storage.

* **Plugin Directory**: `%ProgramData%\TouchpadPatternLogin\plugins\*.dll`
* **Data Directory**: `%ProgramData%\TouchpadPatternLogin\widgets\` (via `PatternHostAPI::dataDir`)
* **Reference Sample**: See [`extension_CalWidget/`](https://github.com/simonchen/TouchpadPatternLogin/blob/main/extension_CalWidget/) (`CalendarWidget.dll`) for a complete monthly calendar and native multiline TODO editor.

### 2. Core SDK Contract (`PatternWidgetSDK.h`)

Export a single C entry point from your DLL:

```cpp
extern "C" __declspec(dllexport) const PatternWidgetPlugin* __cdecl GetPatternWidgetPlugin(void);
```

#### Host Services (`PatternHostAPI`)
Passed into `OnInit(void* hostCtx, const PatternHostAPI* hostApi)`:

* `structSize` / `sdkVersion`: ABI validation (`PATTERN_WIDGET_SDK_VERSION = 2`).
* `dataDir`: Read-only path to `%ProgramData%\TouchpadPatternLogin\widgets`.
* `isEnglish`: Language flag synced with `HKLM\SOFTWARE\TouchpadPatternLogin\lang` (`true` = English, `false` = Chinese).
* `InvalidateSlot(hostCtx)`: Requests a repaint of the compact slot bar.
* `AcquireCenterCanvas(hostCtx)` / `ReleaseCenterCanvas(hostCtx)`: Acquires or releases exclusive central canvas control.
* `InvalidateCenterCanvas(hostCtx)`: Repaints the active central canvas.
* `SuspendHostHotkeys(hostCtx)` / `ResumeHostHotkeys(hostCtx)`: Temporarily unregisters/restores host global hotkeys (`ESC`, `Space`, `Enter`) so child `EDIT` controls and Windows IME work normally.

#### Plugin Lifecycle (`PatternWidgetPlugin`)

* `OnInit` / `OnShutdown`: Initialize resources, load data, and release handles on unload.
* `GetPreferredSlot`: Declares preferred slot position (`WIDGET_SLOT_TOP`, `BOTTOM`, `LEFT`, `RIGHT`) and dimensions.
* `OnSlotPaint` / `OnSlotWindowMessage`: Renders the compact summary bar and handles hover/click events.
* `OnCanvasEnter` / `OnCanvasLeave`: Triggered when entering or leaving central canvas mode.
* `OnCanvasPaint` / `OnCanvasWindowMessage`: Renders the expanded UI and processes mouse/keyboard input.

### 3. Best Practices & Deployment

1. **Zero External Dependencies**: Statically link runtimes and use standard Windows DLLs (`user32`, `gdi32`, `comctl32`, `imm32`).
2. **IME & Auto-Save**: Pair `SuspendHostHotkeys` / `ResumeHostHotkeys` around native `EDIT` creation/destruction, and save unsaved text inside `WM_DESTROY` in case Spotlight or screen-off closes `LogonUI`.
3. **Security**: Keep plugin DLLs inside `%ProgramData%\TouchpadPatternLogin\plugins\` (admin-writable only) and avoid network calls or child processes.
4. **Build & Install**: Build as an x64 shared DLL (`MyLockWidget.dll`), place it in the `plugins\` folder beside `TouchpadPatternConfig.exe`, and click **Install Plugin** as Administrator.
