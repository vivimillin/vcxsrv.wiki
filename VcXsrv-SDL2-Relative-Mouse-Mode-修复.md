# VcXsrv SDL2 Relative Mouse Mode 修复

> **目标**: 修复 VcXsrv 对 SDL2 relative mouse mode 的缺失支持，包括数据层（`XI_RawMotion` 事件）和窗口管理层（光标锁定与消隐），使 SDL2 程序无需 `SDL_MOUSE_RELATIVE_MODE_WARP=1` 即可获得完整的 capture/release 体验。
> 
> **日期**: 2026-07-02  
> **上游仓库**: `https://github.com/marchaesen/vcxsrv`  
> **Issue**: [#77](https://github.com/marchaesen/vcxsrv/issues/77) | **PR**: [#78](https://github.com/marchaesen/vcxsrv/pull/78)  
> **开发分支**: `https://github.com/vivimillin/vcxsrv/tree/feature/raw-input-mouse`

---

## 1. 问题根因分析

### 1.1 现象

在 vcxsrv + WSL 环境下运行 SDL2 程序（dosbox-staging、AssaultCube 等），启用 relative mouse mode 后：

| 配置  | 鼠标表现 | 音频表现 |
| --- | --- | --- |
| `SDL_MOUSE_RELATIVE_MODE_WARP=0`（默认） | 鼠标指向天地/锁定四角，无法控制 | 正常  |
| `SDL_MOUSE_RELATIVE_MODE_WARP=1`（手动 workaround） | 鼠标正常锁定，可自由转动视角 | **高频移动时严重卡顿** |

### 1.2 第一层：XI_RawMotion 事件完全缺失

SDL2 X11 后端启用 relative mouse mode 时，优先使用 **XInput2 扩展** 的 `XI_RawMotion` 事件获取相对位移：

```
SDL_SetRelativeMouseMode(SDL_TRUE)
    → XIGrabDevice()               // 抓取输入设备
    → XISelectEvents(XI_RawMotion) // 注册相对位移事件监听

// 鼠标移动时
X server → XI_RawMotion(dx, dy)   // 硬件级相对位移
    → SDL2 提取 event.motion.xrel / yrel
```

VcXsrv 的 XInput2 扩展在协议层完整存在（`XIGrabDevice`、`XISelectEvents` 均成功），`X11_SetRelativeMouseMode` 返回成功；

但 Windows 输入层（`hw/xwin`）从未将鼠标的相对位移传递给 X server。`XI_RawMotion` 事件在数据层完全缺失。

| 层面  | vcxsrv 状态 | 说明  |
| --- | --- | --- |
| XInput2 协议扩展 | 完整支持 | `libXi` 完整编译，`XIGrabDevice`、`XISelectEvents` 正常工作 |
| XI_RawMotion 事件生成 | **完全缺失** | `hw/xwin` 层只处理 `WM_MOUSEMOVE`（绝对坐标），从未将鼠标相对位移传递给 X server |

SDL2 的自动回退机制仅在 `SetRelativeMouseMode` 返回失败时触发，而此处只检查 XInput2 是否初始化，函数的返回是成功，因此**自动回退机制未被触发**。SDL2 误以为 relative mode 可用，实际上收不到任何相对位移数据。

### 1.3 第二层：绝对坐标污染相对事件流

`GetPointerEvents()` 对 **所有** `MotionNotify` 事件都生成 `RawDeviceEvent`（即 `XI_RawMotion`），除非设置了 `POINTER_NORAW` 标志。

`winEnqueueMotion()` 使用 `POINTER_ABSOLUTE | POINTER_SCREEN`，**未设置 `POINTER_NORAW`**。这导致 `WM_MOUSEMOVE` 的绝对坐标（如 x=500, y=300）也生成 `XI_RawMotion(500, 300)`，与真正的相对增量混合在一起，SDL2 收到后产生"枪口指向天地"的混乱现象。

### 1.4 第三层：Master Valuator Mode 错误

SDL2 查询的是 **master device**（Virtual core pointer, device 2）的 valuator mode，不是 slave device（Windows pointer, device 6）。

`InitPointerDeviceStruct` 将 slave 设为 `Relative`，但 master 保持默认的 `Absolute`。SDL2 在 `Absolute` 模式下用 `prev - current` 计算差值，但 `current` 是相对增量而非绝对位置，产生完全错误的值。

### 1.5 WARP=1 的代价

手动设置 `SDL_MOUSE_RELATIVE_MODE_WARP=1` 时，SDL2 跳过 XI2 路径，使用旧式 `XWarpPointer` 模拟相对模式：

```
鼠标移动 → 绝对坐标到达 SDL2
    → SDL2 计算 delta
    → XWarpPointer(center) 重置光标
    → 触发新 MotionNotify
    → 每次移动产生一次 X11 往返
```

WSL2 的 VM NAT 网络下，每次往返 2-5ms。高频鼠标操作产生数百次 warp 调用/秒，阻塞主线程导致音频 underrun。

### 1.6 第四层：DDX 层未实现光标锁定与消隐

在 Raw Input 数据层修复后，SDL2 relative mouse mode 已能收到正确的 `XI_RawMotion` 数据。但 VcXsrv 的 DDX 层（`hw/xwin`）没有响应 X11 pointer grab 事件的 Windows 层逻辑：`XGrabPointer` 在 DIX 层被处理，但没有调用 Windows 的 `ClipCursor` 或 `ShowCursor`。导致以下问题：

| 现象  | 说明  |
| --- | --- |
| **光标未锁定** | Capture 期间鼠标仍可移出窗口 |
| **光标未消隐** | Capture 期间系统光标仍然可见 |
| **误触发 resize** | 光标到达窗口边缘时会拖动 sizing border 改变窗口大小 |
| **Cursor skipping 逃逸** | 极速移动鼠标时光标短暂逃离限制区域（Windows 静默取消 `ClipCursor`） |

---

## 2. 修复原理

使用 Windows **Raw Input API** 获取硬件级相对位移，送入 X server 的相对事件管道；同时 Hook grab 回调实现光标锁定与消隐。

### 2.1 Raw Input 数据管道

```
鼠标移动
    → Windows 生成 WM_INPUT 消息
    → GetRawInputData() 提取 lLastX, lLastY（相对位移）
    → winEnqueueRawMotion(dx, dy)
    → QueuePointerEvents(..., POINTER_RELATIVE)
    → X server 生成 XI_RawMotion
    → SDL2 正常接收 (dx, dy)
    → 无需 XWarpPointer，无消息风暴
```

需要修改的文件：

| 文件  | 修改内容 |
| --- | --- |
| `xorg-server/hw/xwin/win.h` | 添加 `winEnqueueRawMotion()` 声明 |
| `xorg-server/hw/xwin/winmouse.c` | 添加 `winEnqueueRawMotion()` 实现；定义 `POINTER_NORAW`；修正 master valuator mode |
| `xorg-server/hw/xwin/winwndproc.c` | 注册 Raw Input 设备 + 处理 WM_INPUT 消息 |

四项协调修改：

1. **接收**：注册 Windows `WM_INPUT`（Raw Input），捕获硬件级相对位移 `lLastX`/`lLastY`
2. **注入**：新增 `winEnqueueRawMotion()`，将相对增量送入 `QueuePointerEvents(..., POINTER_RELATIVE)`
3. **防污染**：给 `winEnqueueMotion()` 添加 `POINTER_NORAW`，阻止绝对事件生成 `XI_RawMotion`
4. **语义修正**：将 master pointer 的 valuator mode 设为 `Relative`，使 SDL2 正确解析 raw 值

### 2.2 Grab Hook 与光标管理

VcXsrv 从未实现 grab 时的光标锁定与消隐。修复方案：

1. **Hook master/slave device 的 grab 回调**：替换 `ActivateGrab`/`DeactivateGrab`，在 confining grab 时触发 `ClipCursor` 和 `ShowCursor`
2. **尊重 `confineTo`**：只在 `grab->confineTo` 非 NULL 时才 `ClipCursor` 和 `HideCursor`
3. **X11 窗口映射到 Windows hwnd**：通过 grab 的 `confineTo` window 使用 `winGetWindowPriv()` 获取精确 `HWND`，避免 `GetForegroundWindow()` 的启动竞态
4. **1px padding**：缩小 clipping rectangle 1px，防止光标落在 sizing border 上
5. **10ms 定时器**：重新应用 `ClipCursor`，防御 Windows 静默取消（cursor skipping、Win 键等）
6. **处理 `WM_ACTIVATEAPP`**：应用失活时（Alt+Tab）临时释放 `ClipCursor`，激活时恢复

需要修改的文件：

| 文件  | 修改内容 |
| --- | --- |
| `xorg-server/hw/xwin/win.h` | 添加 `WIN_CLIPCURSOR_TIMER_ID` 常量；声明 `g_hwndGrabWindow` extern |
| `xorg-server/hw/xwin/winmouse.c` | Hook master/slave `ActivateGrab`/`DeactivateGrab`；实现 `ClipCursor` + `ShowCursor` 逻辑；管理定时器 |
| `xorg-server/hw/xwin/winwndproc.c` | `WM_TIMER` 中处理 `WIN_CLIPCURSOR_TIMER_ID`；更新 `WM_ACTIVATEAPP` 支持 grab 感知的光标管理；移除 `WM_KILLFOCUS` 中错误的光标释放代码 |

---

## 3. 修改文件清单

| 文件  | Raw Input 相关 | 光标锁定相关 |
| --- | --- | --- |
| `xorg-server/hw/xwin/win.h` | `winEnqueueRawMotion()` 声明 | `WIN_CLIPCURSOR_TIMER_ID` 常量；`g_hwndGrabWindow` extern |
| `xorg-server/hw/xwin/winmouse.c` | `POINTER_NORAW` 定义；master valuator mode 修正；`winEnqueueRawMotion()` 实现 | Hook master/slave `ActivateGrab`/`DeactivateGrab`；`ClipCursor`/`ShowCursor` 逻辑；定时器管理 |
| `xorg-server/hw/xwin/winwndproc.c` | `WM_CREATE` 注册 Raw Input 设备；`WM_INPUT` 处理 | `WM_TIMER` 重 apply `ClipCursor`；`WM_ACTIVATEAPP` grab 感知重写；移除 `WM_KILLFOCUS` 错误代码 |

---

## 4. 步骤一：Raw Input 与 Relative Mouse Mode 实现

以下所有代码均基于 `https://github.com/marchaesen/vcxsrv` 主干分支，与 issue #77 附件 diff 一致。

### 4.1 `win.h`

#### 4.1.1 添加 `winEnqueueRawMotion()` 声明

**位置**：`winEnqueueMotion` 声明之后（约第 793 行）

```c
void
 winEnqueueMotion(int x, int y);

void                                    /* NEW */
 winEnqueueRawMotion(int dx, int dy);  /* NEW */

/*
 * winscrinit.c
 */
```

---

### 4.2 `winmouse.c`

#### 4.2.1 定义 `POINTER_NORAW`

**位置**：`#include` 之后（约第 28 行）

```c
/* Prevent POINTER_ABSOLUTE events from generating XI_RawMotion.
 * Only POINTER_RELATIVE events should produce XI_RawMotion for
 * XInput2 relative-mode clients (SDL2, etc.). */
#ifndef POINTER_NORAW
#define POINTER_NORAW 0x20
#endif
```

> `POINTER_NORAW` 在 Xorg 的 `dix/getevents.c` 中被检查，但 VcXsrv 的头文件未导出此常量。值为 `0x20` 是 Xorg 内部约定。

#### 4.2.2 修正 Master Pointer Valuator Mode

**位置**：`DEVICE_INIT` case 中，`InitPointerDeviceStruct()` 调用之后、`free(map)` 之前（约第 260 行）

```c
        /* XInput2 clients query the master pointer's valuator mode
         * (Virtual core pointer, device 2) to determine how to
         * interpret XI_RawMotion values. Mode must be Relative for
         * SDL2 relative mouse mode to work correctly.
         * The slave (Windows pointer, device 6) mode is set
         * automatically by InitPointerDeviceStruct, but the master
         * mode must be updated explicitly.
         */
        if (inputInfo.pointer && inputInfo.pointer->valuator &&
            inputInfo.pointer->valuator->numAxes >= 2) {
            inputInfo.pointer->valuator->axes[0].mode = Relative;
            inputInfo.pointer->valuator->axes[1].mode = Relative;
        }
```

> `inputInfo` 是 X Server 全局变量，在 `inputstr.h` 中声明，`winmouse.c` 已通过 `inputstr.h` 间接包含。`Relative` 值为 `1`，定义在 `XI.h` 中。

#### 4.2.3 修改 `winEnqueueMotion()`

原函数添加 `valuator_mask_zero()` 和 `POINTER_NORAW`：

```c
void
winEnqueueMotion(int x, int y)
{
    int valuators[2];
    ValuatorMask mask;

    valuator_mask_zero(&mask);          /* NEW */

    valuators[0] = x;
    valuators[1] = y;

    valuator_mask_set_range(&mask, 0, 2, valuators);
    QueuePointerEvents(g_pwinPointer, MotionNotify, 0,
                       POINTER_ABSOLUTE | POINTER_SCREEN | POINTER_NORAW,  /* ADD POINTER_NORAW */
                       &mask);
}
```

> `valuator_mask_zero()` 确保栈上的 `ValuatorMask` 没有垃圾位。`POINTER_NORAW` 阻止 `GetPointerEvents()` 为此绝对坐标事件生成 `RawDeviceEvent`（`XI_RawMotion`）。

#### 4.2.4 新增 `winEnqueueRawMotion()`

在 `winEnqueueMotion()` 之后添加：

```c
/*
 * Enqueue a raw motion event with relative coordinates.
 *
 * WM_INPUT delivers hardware-level relative displacement (lLastX/Y)
 * via GetRawInputData. We inject it into the X server's
 * POINTER_RELATIVE pipeline so XInput2 generates XI_RawMotion
 * events for clients in relative mouse mode.
 */
void
winEnqueueRawMotion(int dx, int dy)
{
    int valuators[2];
    ValuatorMask mask;

    valuator_mask_zero(&mask);

    valuators[0] = dx;
    valuators[1] = dy;

    valuator_mask_set_range(&mask, 0, 2, valuators);
    QueuePointerEvents(g_pwinPointer, MotionNotify, 0,
                       POINTER_RELATIVE, &mask);
}
```

> `POINTER_RELATIVE`（不含 `POINTER_NORAW`）允许 `GetPointerEvents()` 生成 `RawDeviceEvent`，最终成为 `XI_RawMotion` 事件到达 SDL2。

---

### 4.3 `winwndproc.c`

#### 4.3.1 `WM_CREATE` — 注册 Raw Input 设备

在 tray icon 初始化之后、`return 0` 之前插入：

```c
        /* Register for WM_INPUT (Raw Input) mouse events.
         * These provide hardware-level relative displacement
         * (lLastX/Y), independent of cursor position or screen
         * boundaries, needed for XInput2 XI_RawMotion.
         * dwFlags=0: receive only when focused; do NOT use
         * RIDEV_NOLEGACY (breaks WM_MOUSEMOVE for absolute mode).
         */
        {
            RAWINPUTDEVICE rid;
            rid.usUsagePage = 0x01;       /* Generic Desktop Controls */
            rid.usUsage = 0x02;           /* Mouse */
            rid.dwFlags = 0;              /* Focused window only */
            rid.hwndTarget = hwnd;
            if (!RegisterRawInputDevices(&rid, 1, sizeof(rid))) {
                ErrorF("winWindowProc - WM_CREATE: "
                       "RegisterRawInputDevices failed (error %lu)\n",
                       GetLastError());
            }
        }
```

> `rid.dwFlags = 0` 是刻意选择：
> 
> - 不用 `RIDEV_INPUTSINK`：避免窗口无焦点时仍接收输入导致事件重复
> - 不用 `RIDEV_NOLEGACY`：保留 `WM_MOUSEMOVE` 供绝对坐标模式使用

#### 4.3.2 `WM_INPUT` — 处理 Raw Input 消息

在 `case WM_MOUSEMOVE:` **之前**插入：

```c
    case WM_INPUT:
    {
        RAWINPUT raw;
        UINT rawSize = sizeof(raw);

        /* We can't do anything without privates or pointer */
        if (s_pScreenPriv == NULL || s_pScreenInfo->fIgnoreInput)
            break;
        if (g_pwinPointer == NULL)
            break;

        if (GetRawInputData((HRAWINPUT)lParam, RID_INPUT, &raw,
                            &rawSize, sizeof(RAWINPUTHEADER)) == (UINT)-1) {
            ErrorF("winWindowProc - WM_INPUT: GetRawInputData failed\n");
            break;
        }

        if (raw.header.dwType == RIM_TYPEMOUSE) {
            LONG dx = raw.data.mouse.lLastX;
            LONG dy = raw.data.mouse.lLastY;

            if (dx != 0 || dy != 0) {
                /* Filter absolute-position devices (touchscreens,
                 * tablets). They use the same Raw Input API but
                 * deliver absolute coordinates, not relative deltas. */
                if (!(raw.data.mouse.usFlags & MOUSE_MOVE_ABSOLUTE)) {
                    winEnqueueRawMotion((int)dx, (int)dy);
                }
            }
        }

        /* Must break (not return 0) so DefWindowProc cleans up
         * Raw Input resources. Return 0 causes resource leak and
         * eventual Raw Input failure. */
        break;
    }
```

> **必须用 `break` 不能用 `return 0`**：`DefWindowProc()` 负责清理 `WM_INPUT` 的内部资源。`return 0` 跳过清理，Raw Input 队列逐渐填满，最终 `GetRawInputData` 停止工作。

---

## 5. 步骤二：鼠标光标锁定与消隐

### 5.1 `win.h`

#### 5.1.1 添加 `WIN_CLIPCURSOR_TIMER_ID` 常量

**位置**：`#define WIN_POLLING_MOUSE_TIMER_ID 2` 之后（约第 88 行）

```c
#define WIN_CLIPCURSOR_TIMER_ID        3
```

#### 5.1.2 声明 `g_hwndGrabWindow` extern

**位置**：`extern DeviceIntPtr g_pwinKeyboard;` 之后（约第 531 行）

```c
extern HWND g_hwndGrabWindow;
```

---

### 5.2 `winmouse.c`

#### 5.2.1 添加 `#include "winwindow.h"`

**位置**：`#include "inpututils.h"` 之后（约第 28 行）

```c
#include "winwindow.h"   /* for winGetWindowPriv, winPrivWinRec */
```

> `winwindow.h` 提供 `winPrivWinRec` 结构和 `winGetWindowPriv()` 宏，用于从 X11 `WindowPtr` 获取对应的 Windows `HWND`。

#### 5.2.2 添加静态变量和辅助函数

**位置**：`static CARD8 const *g_winMouseButtonMap = NULL;` 之后（约第 35 行），`winMouseProc` 函数之前

```c
/* Master device grab callback hooks (for Core XGrabPointer) */
static void (*winOrigMasterActivateGrab)(DeviceIntPtr, GrabPtr, TimeStamp, Bool) = NULL;
static void (*winOrigMasterDeactivateGrab)(DeviceIntPtr) = NULL;

/* Slave device grab callback hooks (for XI2 XGrabDevice) */
static void (*winOrigSlaveActivateGrab)(DeviceIntPtr, GrabPtr, TimeStamp, Bool) = NULL;
static void (*winOrigSlaveDeactivateGrab)(DeviceIntPtr) = NULL;

/* HWND of the vcxsrv window that currently has the mouse. */
HWND g_hwndGrabWindow = NULL;

/* Timer ID for periodic ClipCursor re-apply */
static UINT_PTR g_grabTimerId = 0;
```

**然后紧接着添加以下辅助函数**（在 `winMouseProc` 之前）：

```c
/*
 * Apply cursor constraint to foreground window
 */
static void
winApplyCursorConstraint(void)
{
    HWND hwnd = g_hwndGrabWindow;
    RECT rect;
    if (!hwnd)
        hwnd = GetForegroundWindow();
    if (!hwnd)
        return;

    GetClientRect(hwnd, &rect);
    ClientToScreen(hwnd, (LPPOINT)&rect.left);
    ClientToScreen(hwnd, (LPPOINT)&rect.right);
    /* 1px padding: keep cursor away from sizing border */
    rect.left   += 1;
    rect.top    += 1;
    rect.right  -= 1;
    rect.bottom -= 1;
    ClipCursor(&rect);
}

/*
 * Release cursor constraint
 */
static void
winReleaseCursorConstraint(void)
{
    ClipCursor(NULL);
}

/*
 * Force-hide cursor during grab
 */
static void
winGrabHideCursor(void)
{
    while (ShowCursor(FALSE) >= 0)
        ;
}

/*
 * Force-show cursor after grab release
 */
static void
winGrabShowCursor(void)
{
    while (ShowCursor(TRUE) < 0)
        ;
}
```

#### 5.2.3 添加 Master Device Hook 函数

**位置**：在辅助函数之后，`winMouseProc` 之前

```c
/*
 * Master device ActivateGrab hook.
 * SDL2 X11 backend uses XGrabPointer (Core protocol), which operates
 * on the MASTER pointer device. This hook handles that path.
 */
static void
winMasterActivateGrab(DeviceIntPtr dev, GrabPtr grab, TimeStamp time, Bool autoGrab)
{
    if (winOrigMasterActivateGrab)
        winOrigMasterActivateGrab(dev, grab, time, autoGrab);

    /* Only confine cursor position if grab specifies a confine window. */
    if (grab && grab->confineTo) {
        /* Map X11 grab window to Windows hwnd for precise constraint. */
        WindowPtr pGrabWin = grab->confineTo ? grab->confineTo : grab->window;
        winPrivWinPtr pWinPriv = winGetWindowPriv(pGrabWin);
        if (pWinPriv && pWinPriv->hWnd) {
            g_hwndGrabWindow = pWinPriv->hWnd;
        }
        winApplyCursorConstraint();
        /* Windows may silently cancel ClipCursor (cursor skipping,
         * Win key, system notifications, etc.). This timer defends against it. */
        if (!g_grabTimerId && g_hwndGrabWindow) {
            g_grabTimerId = SetTimer(g_hwndGrabWindow, WIN_CLIPCURSOR_TIMER_ID, 10, NULL);
        }
        winGrabHideCursor();
    }
    /* confineTo = NULL: no Windows-side effect */
}

/*
 * Master device DeactivateGrab hook.
 */
static void
winMasterDeactivateGrab(DeviceIntPtr dev)
{
    /* dev->deviceGrab.grab points to the grab being released. */
    GrabPtr grab = dev->deviceGrab.grab;
    /* Confining grab: release Windows cursor state */
    if (grab && grab->confineTo) {
        winReleaseCursorConstraint();
        winGrabShowCursor();
        /* Stop periodic timer */
        if (g_grabTimerId) {
            KillTimer(g_hwndGrabWindow, g_grabTimerId);
            g_grabTimerId = 0;
        }
    }

    if (winOrigMasterDeactivateGrab)
        winOrigMasterDeactivateGrab(dev);
}
```

#### 5.2.4 添加 Slave Device Hook 函数

**位置**：`winMasterDeactivateGrab` 之后，`winMouseProc` 之前

```c
/*
 * Slave device ActivateGrab hook.
 * XI2 XGrabDevice may operate on slave devices directly.
 */
static void
winSlaveActivateGrab(DeviceIntPtr dev, GrabPtr grab, TimeStamp time, Bool autoGrab)
{
    if (winOrigSlaveActivateGrab)
        winOrigSlaveActivateGrab(dev, grab, time, autoGrab);

    /* Only confine cursor position if grab specifies a confine window. */
    if (grab && grab->confineTo) {
        /* Map X11 grab window to Windows hwnd for precise constraint. */
        WindowPtr pGrabWin = grab->confineTo ? grab->confineTo : grab->window;
        winPrivWinPtr pWinPriv = winGetWindowPriv(pGrabWin);
        if (pWinPriv && pWinPriv->hWnd) {
            g_hwndGrabWindow = pWinPriv->hWnd;
        }
        winApplyCursorConstraint();
        /* Windows may silently cancel ClipCursor (cursor skipping,
         * Win key, system notifications, etc.). This timer defends against it. */
        if (!g_grabTimerId && g_hwndGrabWindow) {
            g_grabTimerId = SetTimer(g_hwndGrabWindow, WIN_CLIPCURSOR_TIMER_ID, 10, NULL);
        }
        winGrabHideCursor();
    }
    /* confineTo = NULL: no Windows-side effect */
}

/*
 * Slave device DeactivateGrab hook.
 */
static void
winSlaveDeactivateGrab(DeviceIntPtr dev)
{
    /* dev->deviceGrab.grab points to the grab being released. */
    GrabPtr grab = dev->deviceGrab.grab;
    /* Confining grab: release Windows cursor state */
    if (grab && grab->confineTo) {
        winReleaseCursorConstraint();
        winGrabShowCursor();
        /* Stop periodic timer */
        if (g_grabTimerId) {
            KillTimer(g_hwndGrabWindow, g_grabTimerId);
            g_grabTimerId = 0;
        }
    }

    if (winOrigSlaveDeactivateGrab)
        winOrigSlaveDeactivateGrab(dev);
}
```

#### 5.2.5 `DEVICE_INIT` 中安装 Hook

**位置**：`InitPointerDeviceStruct()` 调用之后、`free(map)` 之前（约第 225 行）

```c
        /* Hook master device (for Core XGrabPointer used by SDL2) */
        {
            DeviceIntPtr master = inputInfo.pointer;
            if (master && master != pDeviceInt) {
                winOrigMasterActivateGrab = master->deviceGrab.ActivateGrab;
                winOrigMasterDeactivateGrab = master->deviceGrab.DeactivateGrab;
                master->deviceGrab.ActivateGrab = winMasterActivateGrab;
                master->deviceGrab.DeactivateGrab = winMasterDeactivateGrab;
            }
        }

        /* Hook slave device too (for XI2 XGrabDevice) */
        winOrigSlaveActivateGrab = pDeviceInt->deviceGrab.ActivateGrab;
        winOrigSlaveDeactivateGrab = pDeviceInt->deviceGrab.DeactivateGrab;
        pDeviceInt->deviceGrab.ActivateGrab = winSlaveActivateGrab;
        pDeviceInt->deviceGrab.DeactivateGrab = winSlaveDeactivateGrab;
```

#### 5.2.6 `DEVICE_OFF` 安全释放

**位置**：`case DEVICE_OFF:` 中，`pDevice->on = FALSE;` 之后（约第 247 行）

```c
    case DEVICE_OFF:
        pDevice->on = FALSE;

        /* Force release cursor constraint on device shutdown */
        winReleaseCursorConstraint();
        winGrabShowCursor();
        if (g_grabTimerId) {
            KillTimer(g_hwndGrabWindow, g_grabTimerId);
            g_grabTimerId = 0;
        }
        break;
```

---

### 5.3 `winwndproc.c`

#### 5.3.1 `WM_TIMER` — 重新应用 `ClipCursor`

在已有的 `case WM_TIMER:` 内部的 `switch (wParam)` 中，在 `case WIN_POLLING_MOUSE_TIMER_ID:` 之后（约第 1050 行）

```c
        case WIN_CLIPCURSOR_TIMER_ID:
        {
            if (inputInfo.pointer &&
                inputInfo.pointer->deviceGrab.grab &&
                g_hwndGrabWindow) {
                /* Windows may silently cancel it (cursor skipping,
                 * Win key, system notifications, etc.). */
                RECT rect;
                GetClientRect(g_hwndGrabWindow, &rect);
                ClientToScreen(g_hwndGrabWindow, (LPPOINT)&rect.left);
                ClientToScreen(g_hwndGrabWindow, (LPPOINT)&rect.right);
                /* 1px padding: keep cursor away from sizing border */
                rect.left   += 1;
                rect.top    += 1;
                rect.right  -= 1;
                rect.bottom -= 1;
                ClipCursor(&rect);
            }
        }
```

#### 5.3.2 移除 `WM_KILLFOCUS` 中错误的光标释放

**位置**：`case WM_KILLFOCUS:` 中，移除以下代码（约第 1174-1180 行）：

```c
        /* 移除这段代码 —— 键盘焦点丢失不代表 grab 释放 */
        /* Safety: release cursor constraint if focus leaves while grabbed */
        if (inputInfo.pointer && inputInfo.pointer->deviceGrab.grab) {
            ClipCursor(NULL);
            while (ShowCursor(TRUE) < 0)
                ;
        }
```

移除后 `WM_KILLFOCUS` 只处理键盘相关逻辑：

```c
    case WM_KILLFOCUS:
        if (s_pScreenPriv == NULL || s_pScreenInfo->fIgnoreInput)
            break;

        /* Release any pressed keys */
        winKeybdReleaseKeys();

        /* Remove our keyboard hook if it is installed */
        winRemoveKeyboardHookLL();

        return 0;
```

#### 5.3.3 重写 `WM_ACTIVATEAPP`

**位置**：`case WM_ACTIVATEAPP:` 整个 case 块（约第 1228 行）

**替换前**（原始代码）：

```c
    case WM_ACTIVATEAPP:
        /* ... guard checks ... */
        s_pScreenPriv->fActive = wParam;

        /* Reshow the Windows mouse cursor if we are being deactivated */
        if (g_fSoftwareCursor && !s_pScreenPriv->fActive && !g_fCursor) {
            g_fCursor = TRUE;
            ShowCursor(TRUE);
        }
        /* ... pwinActivateApp call ... */
        return 0;
```

**替换后**：

```c
    case WM_ACTIVATEAPP:
        if (s_pScreenPriv == NULL || s_pScreenInfo->fIgnoreInput)
            break;

        winDebug("winWindowProc - WM_ACTIVATEAPP\n");

        /* Activate or deactivate */
        s_pScreenPriv->fActive = wParam;

        if (!s_pScreenPriv->fActive) {
            /* DEACTIVATING */
            if (inputInfo.pointer && inputInfo.pointer->deviceGrab.grab) {
                ClipCursor(NULL);
                while (ShowCursor(TRUE) < 0)
                    ;
            }
            else {
                /* Original logic: restore hover-hidden cursor */
                if (g_fSoftwareCursor && !g_fCursor) {
                    g_fCursor = TRUE;
                    ShowCursor(TRUE);
                }
            }
        }
        else {
            /* ACTIVATING */
            if (inputInfo.pointer && inputInfo.pointer->deviceGrab.grab) {
                if (g_hwndGrabWindow) {
                    RECT rect;
                    GetClientRect(g_hwndGrabWindow, &rect);
                    ClientToScreen(g_hwndGrabWindow, (LPPOINT)&rect.left);
                    ClientToScreen(g_hwndGrabWindow, (LPPOINT)&rect.right);
                    /* 1px padding: keep cursor away from sizing border */
                    rect.left   += 1;
                    rect.top    += 1;
                    rect.right  -= 1;
                    rect.bottom -= 1;
                    ClipCursor(&rect);
                }
                while (ShowCursor(FALSE) >= 0)
                    ;
            }
        }

        /* Call engine specific screen activation/deactivation function */
        (*s_pScreenPriv->pwinActivateApp) (s_pScreen);

        return 0;
```

---

## 6. 技术要点

### 6.1 为什么需要 `POINTER_NORAW`

`dix/getevents.c` 的 `GetPointerEvents()` 对所有 `MotionNotify` 都生成 `RawDeviceEvent`（即 `XI_RawMotion`），除非设置了 `POINTER_NORAW`：

```c
if ((flags & POINTER_NORAW) == 0) {
    raw = &events->raw_event;        // 创建 XI_RawMotion
    set_raw_valuators(raw, &mask, TRUE, raw->valuators.data_raw);
}
```

不设置 `POINTER_NORAW` 时，`WM_MOUSEMOVE`（绝对坐标 x=500, y=300）生成 `XI_RawMotion(500, 300)`，与 `WM_INPUT` 产生的真实相对增量 `XI_RawMotion(2, -1)` 混合，SDL2 收到后产生 erratic 行为。

### 6.2 为什么需要修改 Master Valuator Mode

SDL2 查询的是 **master device**（device 2）的 valuator mode：

```c
// SDL_x11xinput2.c
devinfo = xinput2_get_device_info(videodata, rawev->deviceid);
// deviceid = 2 (Virtual core pointer, master)
devinfo->relative[axis] = (v->mode == XIModeRelative);
```

mode 为 `Absolute` 时，SDL2 走 `prev - current` 分支：

```c
processed = devinfo->prev_coords[i] - coords[i];
// prev = 上一次增量(2), current = 新增量(3)
// processed = 2 - 3 = -1  // 完全错误！
```

mode 为 `Relative` 时，SDL2 直接使用传入值：

```c
processed = coords[i];  // 直接用 dx=3，正确
```

### 6.3 为什么需要 `valuator_mask_zero()`

`ValuatorMask` 是栈上结构体。`valuator_mask_set_range()` 设置位但不清除已有位。如果不 `zero()`，栈上残留位被 `set_raw_valuators()` 读取为额外轴数据，污染 `XI_RawMotion` 的 valuator 数组。

### 6.4 为什么 `WM_INPUT` 必须 `break` 而非 `return 0`

Windows 文档明确指出：`WM_INPUT` 的处理必须由 `DefWindowProc()` 完成内部资源释放。`return 0` 绕过 `DefWindowProc()` 导致资源泄漏，Raw Input 最终停止工作。

### 6.5 为什么 `rid.dwFlags = 0`

- `RIDEV_NOLEGACY` 会阻断 `WM_MOUSEMOVE`，破坏依赖绝对坐标的现有功能
- `RIDEV_INPUTSINK` 会让无焦点窗口也接收输入，产生重复事件
- `dwFlags = 0` 保持 `WM_INPUT` 和 `WM_MOUSEMOVE` 共存，分别服务相对模式和绝对模式

### 6.6 为什么 Hook Master Device，不是 Slave

SDL2 X11 后端使用 `XGrabPointer`（Core protocol），操作的是 **master pointer device**（`inputInfo.pointer`，device 2 "Virtual core pointer"），不是 slave device（device 6 "Windows pointer"）。在 slave device 的 `ActivateGrab`/`DeactivateGrab` 上安装 hook 对 Core grab 永远不会触发。

### 6.7 为什么只在 `confineTo` 设置时操作

X11 在鼠标按钮按下时会自动创建 **implicit grab**（`confineTo = NULL`）。explicit grab（如 SDL2 relative mode）设置 `confineTo = window`。Hook 函数收到的 Activate/Deactivate 事件中，implicit grab 和 explicit grab 二者交替产生，都会被收到。

**正确做法**：只在 `grab->confineTo != NULL` 时设置 `ClipCursor` + `HideCursor`；`confineTo = NULL` 的 implicit grab 不做任何 Windows 侧光标操作。如果无条件 `HideCursor`，光标应该在显示的场景（如普通鼠标操作）下会被错误隐藏。

### 6.8 为什么用 `while(ShowCursor(FALSE) >= 0)` 循环

`ShowCursor` 是引用计数 API。单次调用在初始计数大于 0 时可能无法隐藏光标。while 循环将计数推到负数以下，确保无论初始状态如何光标都被隐藏。这与 `winwndproc.c` 中的 `g_fCursor` 机制独立。

### 6.9 Windows 静默取消 `ClipCursor` 的防御

10ms 定时器是 VcXsrv 在不能使用 `SetCursorPos(center)`（会破坏 X11 光标语义）的前提下的务实 workaround。游戏引擎通常每帧 `SetCursorPos` 重置光标到中心，根本不存在 cursor skip 问题。

### 6.10 为什么移除 `WM_KILLFOCUS` 的 `ClipCursor`

原代码在 `WM_KILLFOCUS` 中释放 `ClipCursor`。这是错误的：键盘焦点丢失不代表 grab 释放。Grab 在 DIX 层仍活跃，光标应保持锁定。`WM_ACTIVATEAPP(deactivate)` 处理的是整个应用失活的正当场景。

---

## 7. 验证方法

### 7.1 XInput2 事件验证

```bash
xinput test-xi2 --root
```

移动鼠标，应输出：

```
EVENT type 17 (RawMotion)
    device: 2 (6)
    detail: 0
    flags:
    valuators:
          0: 2.00 (2.00)
          1: -1.00 (-1.00)
```

值应与实际鼠标移动方向和速度匹配。

### 7.2 功能测试（AssaultCube）

不设置 WARP 变量：

1. 启动 AssaultCube
2. 点击进入 capture 模式
3. **光标应隐藏且被限制在窗口内**
4. 自由移动鼠标控制视角，不应逃逸
5. 按 Escape 或点击释放 — 光标应恢复显示并可自由移动

### 7.3 边界测试

| 测试项 | 预期结果 |
| --- | --- |
| Alt+Tab 切换 | Capture 时光标临时释放；回到窗口后重新锁定 |
| 极速移动鼠标 | 偶尔瞬间逃逸，10ms 内被定时器拉回 |
| 窗口边缘 | 不会误触发 resize（1px padding 防止到达 sizing border） |
| 非 Capture 程序（xterm） | 鼠标行为完全正常，不受影响 |

### 7.4 回归测试

```bash
xterm &
```

普通（非 capture）鼠标行为应完全正常。