# VcXsrv Empty Cursor Hide Fix

> **Objective**: Fix VcXsrv's handling of empty (all-zero mask) X cursors. The X protocol defines such cursors as fully transparent, and X clients rely on this to hide the pointer; VcXsrv instead leaves the previous cursor image on screen. SDL's seamless mouse mode (e.g. dosbox-staging) is one visible victim.
> 
> **Date**: 2026-08-01  
> **Upstream**: `https://github.com/marchaesen/vcxsrv`  
> **PR**: [#78](https://github.com/marchaesen/vcxsrv/pull/78) (independent fix sharing the PR)  
> **Dev Branch**: `https://github.com/vivimillin/vcxsrv/tree/feature/raw-input-mouse`

---

## 1. Root Cause Analysis

### 1.1 Symptom

VcXsrv does not implement the X protocol semantics of empty cursors: when a client hides the pointer by defining an all-zero-mask cursor, the pointer stays visible and keeps showing the previously set cursor image (the X `left_ptr` arrow -- rendered as a small black arrow, especially noticeable on high-DPI screens). Any client using this standard hiding technique is affected. A typical one is SDL's seamless mouse mode, where dosbox-staging draws its own guest cursor and expects the host pointer to disappear.

### 1.2 How X Clients Hide the Pointer

SDL hides the pointer by defining a 1x1, all-zero pixmap cursor:

```
dosbox-staging update_cursor_visibility()   // seamless: host pointer must hide
    → SDL_HideCursor()
    → X11_CreateEmptyCursor()               // 1x1 pixmap, all zeros
    → XDefineCursor(window, cursor)         // source and mask all zeros
```

Per X protocol semantics an all-zero mask means the cursor draws nothing (see `dix/cursor.c` `CheckForEmptyMask`: "We check for empty cursors so that we won't have to display them").

### 1.3 Layer 1: mipointer Converts Empty-Mask Cursors to NullCursor

In `miPointerUpdateSprite()` (`mi/mipointer.c`):

```c
if (!pCursor ||
    (pCursor->bits->emptyMask && !pScreenPriv->showTransparent))
    pCursor = NullCursor;
```

`showTransparent` is initialized to `FALSE` and only ever set to `TRUE` by the xf86 ramdac code (used by real Xorg drivers with transparent hardware cursors), never by XWin. So on VcXsrv the empty cursor is replaced by `NullCursor` and never reaches `winLoadCursor()`.

### 1.4 Layer 2: winSetCursor(NULL) Does Not Hide the Windows Cursor

In the default (hardware cursor) mode `g_fSoftwareCursor` is `FALSE`, so the hide path is skipped:

```c
if (pCursor == NULL) {
    if (pScreenPriv->cursor.visible) {
        if (!bInhibit && g_fSoftwareCursor)
            ShowCursor(FALSE);        /* not reached by default */
        pScreenPriv->cursor.visible = FALSE;
    }
}
```

Nothing changes on the Windows side; the pointer keeps showing the previously set cursor image (the X `left_ptr` arrow converted to a fixed-size 32x32 black-and-white Win32 cursor).

### 1.5 The Rendering Bug in the emptyMask Branch

`winLoadCursor()` handles empty-mask cursors in a dedicated branch that clears the AND mask. With a zero XOR mask this renders **black** pixels, not transparency -- contrary to the protocol semantics above (a 1x1 empty cursor would become an 8x1 black block).

This branch is not what produced the observed leftover arrow, though: the Layer 1 interception makes it unreachable for client empty cursors. A size-variant test confirms this -- 1x1 and 16x16 all-zero cursors leave an identically sized artifact, while output of this branch would scale with cursor size. The observed artifact is the leftover `left_ptr` image kept on screen by Layer 2.

The branch still has to be fixed together with Layer 1: once empty cursors are allowed through, this branch is exactly where they land -- without the fix, the leftover arrow would turn into a black block.

## 2. Fix

Two coordinated changes in `xorg-server/hw/xwin/wincursor.c`:

| Location | Change |
| --- | --- |
| `winInitCursor()` | Set `pPointPriv->showTransparent = TRUE` so empty-mask cursors reach `winSetCursor`/`winLoadCursor` (same approach as xf86 `HARDWARE_CURSOR_SHOW_TRANSPARENT`) |
| `winLoadCursor()` | Render the `emptyMask` case as a fully transparent Win32 cursor (keep AND all-ones, XOR all-zeros) instead of black pixels |

Resulting pipeline:

```
SDL_HideCursor()
    → XDefineCursor(1x1 all-zero cursor)
    → mipointer passes it through (showTransparent = TRUE)
    → winLoadCursor() → fully transparent Win32 cursor
    → SetCursor() → pointer actually invisible
```

Neither change touches the `ShowCursor` reference counter, so there is no interaction with the grab hook (ClipCursor/ShowCursor), `-swcursor`, or `WM_SETCURSOR` handling.

## 3. Verification

Minimal repro: an X client that maps a window and defines a 1x1 all-zero pixmap cursor on it (exactly what SDL does).

| Case | Expected |
| --- | --- |
| Before fix | Pointer stays visible inside the window (small black arrow) |
| After fix | Pointer becomes fully invisible inside the window |
| Normal cursors (root window, title bars, xterm) | Unchanged |
| Relative mouse mode (grab hook, ClipCursor) | Unaffected |
