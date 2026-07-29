# VcXsrv WSL2 vsock 修复

> **目标**：让早已编译进 VcXsrv 但实际不可用的 Hyper-V vsock 传输对 WSL2 开箱可用：免管理员自动检测 VM id、WSL 重启后自愈重绑、端口随 display 递增——WSL2 用户除一条 socat 转发命令外零配置。
>
> **日期**：2026-07-23  
> **上游**：`https://github.com/marchaesen/vcxsrv`  
> **Issue**：[#80](https://github.com/marchaesen/vcxsrv/issues/80) | **PR**：待定  
> **开发分支**：`https://github.com/vivimillin/vcxsrv/tree/feature/vsock-wsl2`
>
> **提交**：
> - `0d17e2d5e` xtrans: fix hyperv listener ignoring the display number
> - `edc667d1e` hw/xwin: add -vsock option for zero-config WSL2 Hyper-V socket support
> - `7620fac16` hw/xwin: watch the WSL2 VM instance instead of polling the VM id
> - `84ffd6e7b` hw/xwin: rename -vsock option to -wslvsock
> - `75b00f2b2` hw/xwin: gate the WSL2 VM id query on a running distro
> - `7df0e61c1` hw/xwin: watch the WSL2 VM by presence, not process times

---

## 1. 问题分析

### 1.1 症状

WSL2 里的 X 客户端经默认 TCP 路径（NAT + localhost 转发）连接 VcXsrv：

| 痛点 | 表现 |
| ---- | ---- |
| 经 WSL2 localhost 转发器的延迟 | 鼠标密集事件流下明显卡顿（SDL2 游戏、拖拽操作） |
| VPN 切换、睡眠/唤醒 | 连接可能断开或宿主机 IP 变化 |
| Windows 防火墙 | 某些环境弹窗要求放行 |
| 配置 | 用户需查宿主机 IP 或开启 localhostForwarding，DISPLAY 设置不直观 |

Hyper-V vsock 完全绕过网络栈，是此场景的理想传输——而且 VcXsrv 多年来
一直自带这个传输层，只是对 WSL2 不工作。

### 1.2 已存在的部分

`hyperv` xtrans 传输经例行上游同步进入本仓库（libxtrans ~2020，面向 WSL
场景），并已被编译进服务端（`include/dix-config.h` → `HYPERV 1`）：

| 部件 | 位置 | 状态 |
| ---- | ---- | ---- |
| `SocketHyperV{CreateListener,Accept,GetAddr,GetPeerAddr}` | `X11/xtrans/Xtranssock.c` | 可用 |
| 传输注册 + `IsLocal(AF_HYPERV)` | `X11/xtrans/Xtrans.c` | 可用 |
| `ConvertAddr: AF_HYPERV → FamilyLocal`（免 cookie） | `xorg-server/os/access.c` | 可用 |
| `-vmid {GUID}` / `-vsockport` 选项 | `xorg-server/os/utils.c` | 可用 |
| `-listen/-nolisten hyperv` | xtrans 通用机制 | 可用 |

对**已安装的** vcxsrv 的实测确认传输层完好：
`vcxsrv.exe :11 -vmid {wsl2-vm-guid}` + WSL2 侧 `socket(AF_VSOCK)` 连接
cid 2 端口 106000 → 完整 X11 setup 握手 `SUCCESS`，免 cookie。

### 1.3 问题一：WSL2 永远匹配不上 wildcard 监听

监听地址中的 `VmId` 字段决定接受哪个 VM 的连接。默认值
`HV_GUID_WILDCARD` 对普通 Hyper-V VM 有效，但 WSL2 的 utility VM 只会
连接绑定了其**确切 VM id** 的监听（[microsoft/WSL#5751](https://github.com/microsoft/WSL/issues/5751)；
X410 用户在 [microsoft/WSL#4723](https://github.com/microsoft/WSL/discussions/4723)
踩了同一个坑）。

因此必须 `-vmid {guid}`——而这个 id **每次 WSL VM 启动都会变**
（`wsl --shutdown`、Windows 重启）。文档化的发现途径都需要提权：
`hcsdiag list`（管理员），或 X410 使用的 HCS API（"Hyper-V
Administrators" 组）。

净效果：这个功能对其主要受众实际不可用。

### 1.4 问题二：绑定时忽略 display 号

`SocketHyperVCreateListener()` 无论 display 是多少都绑定
`ServiceId.Data1 = vsockPort`（固定 106000），导致 `vcxsrv :0` 和
`vcxsrv :1` 撞在同一个 vsock 端口上。同一文件里的客户端侧代码本来就
用 `106000 + display`——服务端这半只是没写完。

### 1.5 问题三：默认即监听

hyperv 监听此前在每台机器上默认创建：

- 无 Hyper-V 的主机启动时打印令人困惑的错误（见上游 issue #53 的日志）；
- `AF_HYPERV` 对端被视为 `FamilyLocal`，任何能到达监听的本地 VM 都可
  免 MIT-MAGIC-COOKIE 接入。

---

## 2. 修复原则

通用传输层保持通用；在其上加一个 WSL2 便利层，全部经单一 `-wslvsock`
开关启用：

```
WSL2（用户跑一条 socat）                  Windows 宿主
+------------------------+                +-------------------------------+
| X 程序  DISPLAY=:0     |                | vcxsrv.exe -wslvsock             |
|  | unix /tmp/.X11-unix/X0               |  OsVendorPreInit:             |
|  v                     |   AF_VSOCK     |   wslinfo --vm-id → 绑定      |
| socat … VSOCK-CONNECT:2:106000 <------> |  xtrans hyperv listener       |
+------------------------+  cid 2 = 宿主  |  VmId={VM GUID}               |
  （guest 侧无需任何 GUID） 端口 106000+n  |  ServiceId={106000+display}-  |
                                          |   facb-11e6-bd58-…            |
                                          |  worker 线程：监视 VM         |
                                          |  存在性 → OsTimer：重绑       |
                                          +-------------------------------+
```

三个提交，三个可分离的层次（外加两处 watcher 后续修复，见 §6）：

1. **xtrans bug 修复**（display 偏移）：`:0` 保持 106000，`:1` 得 106001
2. **`-wslvsock` 自动配置**：preinit 免管理员绑定当前 WSL2 VM id；默认
   （无 `-wslvsock`/`-vmid`/`-listen hyperv`）改为**不监听**
3. **自愈 watcher**：worker 线程监视 VM *是否存在*（零成本），主线程
   计时器仅在 VM 重启后重绑

## 3. 修改文件清单

| 文件 | 改动 |
| ---- | ---- |
| `X11/xtrans/Xtranssock.c` | `SocketHyperVCreateListener`：绑定 `vsockPort + display` |
| `xorg-server/hw/xwin/winvsock.c` | **新增。** `winVsockPreInit` + watcher（worker + OsTimer） |
| `xorg-server/os/connection.c` | `HyperVRebindListener()`（仅 WIN32+HYPERV）：运行期拆除并重建 hyperv 监听 |
| `xorg-server/hw/xwin/InitOutput.c` | 调用点（OsVendorPreInit、InitOutput 末尾）+ `-help` 文本 |
| `xorg-server/hw/xwin/winprocarg.c` | `-wslvsock` / `-nowslvsock` 解析 |
| `xorg-server/hw/xwin/winglobals.{c,h}` | `Bool g_fVsock = FALSE;` |
| `xorg-server/hw/xwin/win.h` | 两个原型 |
| `xorg-server/hw/xwin/makefile`、`meson.build` | 构建接线 |
| `xorg-server/hw/xwin/man/XWin.man` | 选项 + "WSL2 AND HYPER-V VSOCK" 小节 |

---

## 4. 第一步：xtrans display 偏移

`SocketHyperVCreateListener()`，`X11/xtrans/Xtranssock.c`：

```c
	/*
	 * The port argument is really the display number string. Add it to the
	 * base port so that concurrent server instances (e.g. :0 and :1) bind
	 * distinct service ids (106000, 106001, ...), matching the client-side
	 * convention in SocketHyperVConnect(). Previously the display number was
	 * ignored here and every instance collided on the same port.
	 */
	sockname.ServiceId.Data1 = vsockPort +
	    (port ? (unsigned int) strtoul (port, (char **)NULL, 10) : 0);
```

> `:0` 继续使用 106000，现有配方（维护者的 SourceForge 帖、社区 gist）
> 不受影响。基础端口刻意保持 106000；`-vsockport` 可覆盖。

---

## 5. 第二步：`-wslvsock` 特性

### 5.1 启动路径（`OsVendorPreInit`，在监听创建之前）

`winvsock.c` 的 `winVsockPreInit(argc, argv)`：

1. **无 `-wslvsock`**：除非用户传了 `-vmid` 或 `-listen hyperv`，调用
   `_XSERVTransNoListen("hyperv")`（关掉默认 wildcard 监听）并返回。
2. **`-wslvsock` 且有 `-vmid`**：手动模式优先；记日志并返回。
3. **`-wslvsock`**：若存在 `vmmemWSL` 进程，先经 `wsl.exe -l -v`（纯
   服务侧查询）找到第一个 Running 的 WSL2 发行版，经它查询 VM id：
   `wsl.exe -d <distro> -- wslinfo --vm-id`（管道捕获、`CREATE_NO_WINDOW`、
   5 秒超时），严格校验 36 字符 GUID，然后
   `_XSERVTransSetHyperVVmId("{guid}")`。
4. 任一失败 → `_XSERVTransNoListen("hyperv")` + 一行 `ErrorF`；TCP 不受
   任何影响。watcher 仍会启动——WSL2 VM 之后出现时监听自动补绑。

时序要点：`dix/main.c` 在第 ~195 行运行 `OsVendorPreInit`，**早于**第
~211 行的 `CreateWellKnownSockets`，因此此处设置的 VM id 会被首次绑定
采用。

标准启动命令：`vcxsrv.exe :0 -multiwindow -clipboard -wgl -wslvsock`。
XLaunch 用户可等价地在 config.xlaunch 里设置 `ExtraParams="-wslvsock"`
（即向导的 "Additional parameters for VcXsrv" 输入框），快捷方式保持
`xlaunch.exe -run config.xlaunch` 不变。

### 5.2 运行期重绑（`os/connection.c`）

xtrans 的 socket 族没有可用的 `ResetListener`，故
`HyperVRebindListener()`（`#if defined(WIN32) && defined(HYPERV)` 守卫）
在主线程手工拆除 + 重建：

```c
    /* Tear down an existing hyperv listener, if any */
    for (i = 0; i < ListenTransCount; i++) {
        if (... TransName != "hyperv") continue;
        fd = _XSERVTransGetConnectionNumber(ListenTransConns[i]);
        RemoveNotifyFd(fd);
        _XSERVTransClose(ListenTransConns[i]);
        /* compact the arrays */
    }

    _XSERVTransListen("hyperv");          /* clear our own startup nolisten */
    snprintf(name, sizeof(name), "hyperv/:%s", display);
    conn = _XSERVTransOpenCOTSServer(name);
    _XSERVTransCreateListener(conn, display, 0);
    /* append to ListenTransConns/Fds, SetNotifyFd(EstablishNewConnections_local) */
```

> 它同时兼任**迟绑定**路径：当启动时没有任何 hyperv 监听（WSL2 当时
> 未运行），同一函数从零创建。

### 5.3 Watcher（worker 线程 + OsTimer）

worker 线程（clipboard 式 pthread，detached）从不调用 X server 任何
接口，只把新 VM id 投递到一个 `CRITICAL_SECTION` 保护的小状态块；主线程
`OsTimer` 回调（每 tick 自重臂）负责应用：

```c
    if (doRebind) {
        snprintf(braced, sizeof(braced), "{%s}", guid);
        _XSERVTransSetHyperVVmId(braced);
        if (HyperVRebindListener() == 0) { /* record bound guid, ErrorF */ }
        /* on failure the dirty flag stays set: retried next tick */
    }
```

watcher 在 `InitOutput` 末尾启动（`serverGeneration == 1` 门控），因为
调用 `TimerInit()` 的 `OsInit()` 运行在 `OsVendorPreInit` **之后**。

---

## 6. 第三步：watcher

watcher 应只在 VM id 可能变化时——即 VM 重启后——才去查询，因为每次
查询都要 spawn 一个 `wsl.exe` 进程。最终设计只跟踪 `vmmemWSL` 进程
**是否存在**（每 0.5 秒一次零成本 Toolhelp 扫描）：

- **VM 消失** → 下次出现即是新一次启动 → 重新查询一次
- **VM 在，监听已绑定** → 什么都不做：**零进程 spawn**，服务端绝不
  干扰 WSL 实例/VM 的 idle 退休计时
- **VM 在，未绑定** → 每秒一次 `wsl.exe -l -v`，直到有发行版
  Running，再查询一次

两点使"存在性"充分：VM id 只在启动时变化；且 WSL 启动耗时远大于一个
轮询间隔，"消失→出现"边沿不可能漏检。WSL 重启后，监听在第一个发行版
起来后 ~1–2 秒跟随到位。

若投递的 id 尚未被应用（绑定持续失败，如端口被其他程序占用），worker
停止查询静候：主线程会零成本自行重试绑定，重复查询只会白白往发行版里
spawn wslinfo。

### 6.1 后续修复

- **查询门控在 Running 发行版**（`75b00f2b2`）：wslinfo 在发行版*内部*
  执行，盲目查询可能引导启动已停止的发行版、或卡在正在启动的发行版上。
  现在所有查询都经过 `wsl.exe -l -v` 报告为 Running 的第一个发行版
  （跳过没有 VM 的 WSL1）。
- **存在性取代进程时间**（`7df0e61c1`）：初版优化用 vmmemWSL 的
  pid + 创建时间识别实例、仅在实例变化时查询。实际环境中
  `OpenProcess()` 对 vmmemWSL 恒失败（ACCESS_DENIED，免权限用户），
  导致"实例已变化"判定恒真，worker 每秒 spawn 两次 `wsl.exe`；每次
  wslinfo 都会重置发行版的 idle 计时（~15 秒），于是服务端运行期间
  WSL2 实例与 VM 永不退休。存在性边沿检测没有这种失效模式。

---

## 7. 技术注解

### 7.1 为什么用 `wsl.exe -- wslinfo --vm-id` 而不是 HCS API

X410 用 Host Compute Service API 解决同一问题，代价是要求
"Hyper-V Administrators" 组成员（其 3.2.1 还专门修过可靠性）。
`wslinfo --vm-id`（Store WSL 2.0+）**完全免管理员**且自验证：它在 VM
内部执行，返回成功即证明 VM 活着。各种回退（旧版 WSL、WSL1、无 WSL）
都过不了严格 GUID 校验，静默降级 TCP。

### 7.2 为什么 `vmmemWSL` 进程门控必不可少

`wsl.exe -- <cmd>` **会把已停止的 WSL VM 引导启动**。裸的 wslinfo 轮询
会在用户 `wsl --shutdown` 之后每几秒把 VM 重新拉起来。`vmmemWSL`
（旧版 Windows 上为 `vmmem`）进程检查自身不产生任何进程、绝不引导
VM；只有在 VM 已在跑时才 spawn `wsl.exe`。

### 7.3 为什么用 worker 线程 + OsTimer 而不是同步轮询

每次 VM id 查询耗时 ~0.1–0.5 秒（进程创建）。若在 OsTimer 回调里同步
执行，**X server 主循环会被冻结**——所有客户端（包括鼠标输入）每拍
卡顿一次。拆分后主线程只做标志位检查（纳秒级）；spawn 与等待全在
worker。重绑动作本身（close + socket + bind + listen）为微秒级。

### 7.4 为什么用存在性而不是 pid + 创建时间

pid 会被复用，原设计用创建时间（`GetProcessTimes`）消歧重启后的
`vmmemWSL`。但这需要对 vmmemWSL 执行
`OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)`——免权限用户恒
ACCESS_DENIED；原本"无害"的退化（创建时间为 0 → 每拍都查询）实际会
把整个 WSL2 VM 钉活（见 §6.1）。存在性边沿检测不需要任何权限，也不
可能静默退化：进程要么在，要么不在。

### 7.5 端口约定：为什么保留 106000

维护者在 SourceForge 文档了 `vcxsrv :0 -vmid {GUID} -vsockport 106000`
（刻意选择：vsock 端口为 32 位，不受 65535 限制），社区配方也在用。
保持 106000 + display 意味着**零破坏**；想要 X410 风格可用
`-vsockport 6000`。

### 7.6 为什么默认关闭

默认开启的 wildcard 监听是一个安全暴露面（任何本地 VM 均按
`FamilyLocal` 免 cookie 放行），且在无 Hyper-V 主机上制造日志噪音。
现在默认静默；`-wslvsock` / `-vmid` / `-listen hyperv` 是三种显式入口。

### 7.7 vsock 客户端的信任模型

vsock 连接映射为 `FamilyLocal`（与 127.0.0.1 同级信任），默认免 cookie。
只有被绑定的那一个 VM 能到达监听——无 wildcard 暴露。

### 7.8 socat `retry` 语义（那个其实不是问题的竞态）

socat 的 `VSOCK-CONNECT` 在 **fork 出的子进程里按客户端逐个发起**——
启动时根本不连接。配 `forever,retry=10,interval=2` 后，在 ~1–2 秒
重绑缝隙内连入的客户端只是等待子进程重试（~20 秒窗口）；监听器本身
不死。因此文档中的转发命令让 WSL 重启竞态对用户实际不可见。

### 7.9 多 display、多 VM 矩阵

| 场景 | 结果 |
| ---- | ---- |
| 多 X 客户端、单服务端、单端口 | listen/accept 天然扇出，从来没问题 |
| 双服务端（`:0`、`:1`） | 偏移修复后 106000/106001；第二实例建议 `-noclipboard` |
| WSL2 + 普通 VM 同时 | 单监听单 `VmId` 不支持；绕行：两个实例（`-wslvsock` + `-listen hyperv`） |
| WSL1 | 无 VM 层；`-wslvsock` 静默回退 TCP |

---

## 8. 验证

本构建无测试套件；验证为 Windows 11 + Store WSL2（Ubuntu）端到端实测：

| # | 测试 | 结果 |
| - | ---- | ---- |
| 1 | `vcxsrv :11 -wslvsock`（WSL2 运行中） | 日志出现 `winVsock: WSL2 VM <guid> detected, vsock listener enabled` |
| 2 | socat `UNIX-LISTEN:X11 → VSOCK-CONNECT:2:106011` + X11 握手 | `SUCCESS`（status 1） |
| 3 | `DISPLAY=:11 xeyes` | 正常渲染；运行期间 `ss --vsock` 显示 `ESTAB … 2:106011` |
| 4 | 双实例 `:11`/`:12` 均 `-wslvsock` | 106011/106012 均可连通（偏移修复） |
| 5 | 默认（无参数） | vsock 连接超时；TCP 6012 LISTENING（无回归） |
| 6 | 服务端运行期间 WSL VM 真实重启 | 两实例均记录 `vsock listener rebound to WSL2 VM <new-guid>`；客户端重连成功 |
| 7 | 优化后冒烟测试 | 构建零警告；绑定 + xeyes + `ESTAB` 全部通过 |
| 8 | 服务端运行期间关闭全部 WSL 会话 | 实例 ~15 秒 Stopped、`vmmemWSL` ~75 秒退出（idle 退休不受扰）；服务端无周期性 `wsl.exe` spawn |

实用的验证命令：

```bash
ss --vsock | grep '2:106000'      # 查看存活 vsock 连接（须在程序运行期间）
vcxsrv.exe :0 -wslvsock -nolisten tcp -nolisten inet -nolisten inet6
                                  # 排除法：X 能工作则必走 vsock
```
