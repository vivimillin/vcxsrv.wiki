# VcXsrv Empty Cursor Hide 修复

> **目标**: 修复 VcXsrv 对 X 协议空光标（empty cursor，mask 全零）语义的实现缺陷。协议规定此类光标完全透明，X 客户端借此隐藏光标；VcXsrv 却把旧光标图像留在屏幕上。SDL 的 seamless 鼠标模式（如 dosbox-staging）是受影响的典型场景。
> 
> **日期**: 2026-08-01  
> **上游仓库**: `https://github.com/marchaesen/vcxsrv`  
> **PR**: [#78](https://github.com/marchaesen/vcxsrv/pull/78)（共享该 PR 的独立修复）  
> **开发分支**: `https://github.com/vivimillin/vcxsrv/tree/feature/raw-input-mouse`

---

## 1. 问题根因分析

### 1.1 现象

VcXsrv 未实现 X 协议的空光标语义：当客户端通过定义 mask 全零的光标来隐藏光标时，光标依然可见，继续显示此前设置的光标图像（X `left_ptr` 箭头——在高 DPI 屏幕上呈现为一个显眼的黑色小箭头）。所有使用这一标准隐藏手法的客户端都受影响。典型场景是 SDL 的 seamless 鼠标模式：dosbox-staging 由客户机画面自绘光标，要求宿主机指针消失。

### 1.2 X 客户端如何隐藏光标

SDL 通过定义一个 1×1、全零的 pixmap 光标来隐藏光标：

```
dosbox-staging update_cursor_visibility()   // seamless：宿主指针必须隐藏
    → SDL_HideCursor()
    → X11_CreateEmptyCursor()               // 1×1 pixmap，内容全零
    → XDefineCursor(window, cursor)         // source 与 mask 全零
```

按 X 协议语义，mask 全零 = 光标什么都不画（见 `dix/cursor.c` `CheckForEmptyMask` 注释："We check for empty cursors so that we won't have to display them"）。

### 1.3 第一层：mipointer 将空掩码光标替换为 NullCursor

`miPointerUpdateSprite()`（`mi/mipointer.c`）：

```c
if (!pCursor ||
    (pCursor->bits->emptyMask && !pScreenPriv->showTransparent))
    pCursor = NullCursor;
```

`showTransparent` 初始化为 `FALSE`，只有 xf86 ramdac 代码（真实 Xorg 驱动在拥有透明硬件光标时使用）会设为 `TRUE`，XWin 从未设置。因此 VcXsrv 上空光标被替换为 `NullCursor`，永远到不了 `winLoadCursor()`。

### 1.4 第二层：winSetCursor(NULL) 并不隐藏 Windows 光标

默认（硬件光标）模式下 `g_fSoftwareCursor` 为 `FALSE`，隐藏路径被跳过：

```c
if (pCursor == NULL) {
    if (pScreenPriv->cursor.visible) {
        if (!bInhibit && g_fSoftwareCursor)
            ShowCursor(FALSE);        /* 默认不会执行 */
        pScreenPriv->cursor.visible = FALSE;
    }
}
```

Windows 侧毫无变化，指针继续显示此前设置的光标图像（X `left_ptr` 箭头转换成的固定尺寸 32×32 黑白 Win32 光标）。

### 1.5 `winLoadCursor()` emptyMask 分支的渲染错误

`winLoadCursor()` 用专门的分支处理空掩码光标，但该分支把 AND 掩码清零。配合全零的 XOR 掩码，渲染结果是**黑色像素**而非透明——与上述协议语义相悖（1×1 的空光标会变成 8×1 的黑色小块）。

不过，观察到的残留箭头并非出自这个分支：第一层的拦截使它对客户端空光标不可达。尺寸变体实验证实了这一点——1×1 与 16×16 的全零光标留下**同样大小**的残留形状，而该分支的输出会随光标尺寸缩放。残留的真身是第二层留在屏幕上的 `left_ptr` 旧图像。

但该分支必须与第一层一并修复：一旦放行空光标，它们恰好落到这个分支——不修它，残留箭头就会变成黑色小块。

## 2. 修复

`xorg-server/hw/xwin/wincursor.c` 中两处协调修改：

| 位置 | 修改内容 |
| --- | --- |
| `winInitCursor()` | 设置 `pPointPriv->showTransparent = TRUE`，使空掩码光标直达 `winSetCursor`/`winLoadCursor`（与 xf86 `HARDWARE_CURSOR_SHOW_TRANSPARENT` 同一做法） |
| `winLoadCursor()` | `emptyMask` 分支渲染为全透明 Win32 光标（AND 保持全 1、XOR 保持全 0），不再产生黑色像素 |

修复后的管道：

```
SDL_HideCursor()
    → XDefineCursor(1×1 全零光标)
    → mipointer 放行（showTransparent = TRUE）
    → winLoadCursor() → 全透明 Win32 光标
    → SetCursor() → 光标真正不可见
```

两处修改都不触碰 `ShowCursor` 引用计数，与 grab hook（ClipCursor/ShowCursor）、`-swcursor`、`WM_SETCURSOR` 处理均无交互。

## 3. 验证方法

最小复现：映射一个窗口并在其上定义 1×1 全零 pixmap 光标的 X 客户端（与 SDL 的做法完全相同）。

| 场景 | 预期结果 |
| --- | --- |
| 修复前 | 窗口内光标保持可见（黑色小箭头） |
| 修复后 | 窗口内光标完全不可见 |
| 正常光标（root 窗口、标题栏、xterm） | 不受影响 |
| Relative mouse mode（grab hook、ClipCursor） | 不受影响 |
