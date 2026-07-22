# VcXsrv WSL2 vsock 使用指南

---

## 中文

本文介绍如何用 Hyper-V vsock 把 WSL2 里的 X 客户端直接连到 VcXsrv，
替代默认的 NAT / localhost 转发 TCP 路径。

### 为什么用 vsock

|              | TCP 路径（现状）                        | vsock 路径        |
| ------------ | --------------------------------- | --------------- |
| 延迟           | 经 WSL2 localhost 转发器，鼠标密集事件下有明显卡顿 | 直通，显著更低         |
| 睡眠/唤醒、VPN 切换 | 连接可能断                             | 不受影响            |
| 防火墙          | 可能弹窗要求放行                          | 不经过网络栈，无弹窗      |
| 配置           | 需要查宿主机 IP / 开 localhostForwarding | `DISPLAY=:0` 即可 |

### 快速上手（3 步）

前提：WSL2（Store 版 WSL 2.0+）、socat ≥ 1.7.4（`sudo apt install socat`）。

1. Windows 侧启动 VcXsrv，加 `-vsock`：
   
   ```
   vcxsrv.exe :0 -multiwindow -clipboard -wgl -vsock
   ```
   
   **方式 B（XLaunch 配置）**：不用命令行的话，编辑 config.xlaunch，
   在 `<XLaunch ...>` 里加 `ExtraParams="-vsock"`，快捷方式保持
   `xlaunch.exe -run config.xlaunch` 不变即可（向导里对应 "Additional
   parameters for VcXsrv" 输入框）。
   
   启动日志（`%TEMP%\VCXSrv.0.log`）应出现：
   
   ```
   winVsock: WSL2 VM xxxxxxxx-xxxx-... detected, vsock listener enabled
   ```

2. WSL2 里起转发（一条命令）：
   
   ```bash
   socat UNIX-LISTEN:/tmp/.X11-unix/X0,fork,mode=777 VSOCK-CONNECT:2:106000 &
   ```
   
   - `2` = `VMADDR_CID_HOST`，表示"宿主机"（guest 侧不需要知道任何 GUID）
   - `106000` = vsock 端口，约定为 106000 + display 号（`:0` → 106000，`:1` → 106001）

3. 运行 X 程序：
   
   ```bash
   export DISPLAY=:0
   xeyes
   ```

验证走的是 vsock：程序运行期间执行 `ss --vsock | grep '2:106000'`，
应看到一条 `ESTAB` 连接。

### 持久化

socat 需要随 WSL 启动。两种方式任选：

**简单方式（~/.bashrc 或 /etc/profile.d/x11vsock.sh）：**

```bash
if ! pgrep -f "VSOCK-CONNECT:2:106000" >/dev/null; then
    rm -f /tmp/.X11-unix/X0
    socat UNIX-LISTEN:/tmp/.X11-unix/X0,fork,mode=777,forever,retry=10,interval=2 \
          VSOCK-CONNECT:2:106000 &
fi
export DISPLAY=:0
```

`forever,retry` 让 socat 在 VcXsrv 重启 / WSL 重启后的几秒内自动重连
（配合服务端的自动重绑，全链路自愈）。socat 退出不清理 X0 文件，
重启前 `rm -f` 防止 "Address already in use"。

**systemd 方式（发行版启用 systemd 时）：**

```ini
# /etc/systemd/system/x11vsock.service
[Unit]
Description=VcXsrv vsock relay
After=multi-user.target

[Service]
ExecStartPre=/bin/rm -f /tmp/.X11-unix/X0
ExecStart=/usr/bin/socat UNIX-LISTEN:/tmp/.X11-unix/X0,fork,mode=777,forever,retry=10000,interval=2 VSOCK-CONNECT:2:106000
Restart=always

[Install]
WantedBy=multi-user.target
```

`sudo systemctl enable --now x11vsock`，并在 /etc/profile.d 里 `export DISPLAY=:0`。

旧版 socat（< 1.7.4，无 VSOCK-CONNECT）可用原始写法：

```bash
socat UNIX-LISTEN:/tmp/.X11-unix/X0,fork,mode=777 \
      SOCKET-CONNECT:40:0:x0000x109e0100x02000000x00000000 &
```

（`0x00019E10` = 106000，小端字节序；display :1 即 106001 → `x119e0100`。）

### WSLg 冲突

启用了 WSLg 的机器上 `/tmp/.X11-unix/X0` 被 WSLg 占用。任选其一：

- VcXsrv 换 display 启动（如 `:1`），socat 用 `UNIX-LISTEN:.../X1` + `VSOCK-CONNECT:2:106001`，`export DISPLAY=:1`
- 或关闭 WSLg（`.wslconfig` 里 `guiApplications=false`）

### 手动模式（不需要 -vsock 的场景）

| 目的               | 参数                                                            |
| ---------------- | ------------------------------------------------------------- |
| 绑定指定 VM（手动 GUID） | `-vmid {GUID}`（GUID 取 `wsl.exe -- wslinfo --vm-id`，**花括号必须**） |
| 改 vsock 基础端口     | `-vsockport 6000`（则 :0 → 6000，:1 → 6001）                      |
| 服务普通 Hyper-V VM  | `-listen hyperv`（wildcard 绑定；普通 VM 可匹配，WSL2 不行）               |
| 完全关闭 vsock       | `-novsock`（默认即关闭，无需显式）                                        |

普通 Hyper-V VM 的补充说明：guest 连 host 的服务 GUID，按微软惯例需在 host
注册表 `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Virtualization\GuestCommunicationServices\<GUID>`
注册（需管理员）；guest 内同样用 socat 转发。未注册时是否放行取决于宿主
配置，建议实测。

### 限制与注意事项

- **单 listener 单 VM**：一个 VcXsrv 实例的 vsock 只绑定一个 VM id，
  不能同时服务 WSL2 + 其他 VM（可用两个实例绕行，见下）。
- **WSL 重启自愈**：`wsl --shutdown` 后重新启动发行版，服务端约 2–4 秒
  自动重绑到新 VM id（无需重启 VcXsrv）；socat 配 `forever,retry` 后自动重连。
  旧版行为（无 -vsock 时手动 -vmid）则需重启 VcXsrv。
- **免 cookie**：vsock 连接按本地客户端处理（与 127.0.0.1 同级），
  默认不要求 MIT-MAGIC-COOKIE。只有绑定的那一个 VM 能到达该监听。
- **WSL1**：无 VM 层，不支持 vsock；加 `-vsock` 也只是静默回退 TCP，不会报错。
- **多实例**：`vcxsrv :0 -vsock` 与 `vcxsrv :1 -vsock` 分别绑 106000/106001；
  WSL 侧用 X0/X1 两个 socat 对应。第二个实例建议加 `-noclipboard` 避免
  剪贴板争抢。两个实例也可分别服务 WSL2 与普通 VM（一个 -vsock，
  一个 -listen hyperv）。
- **vcxsrv 以其他用户身份运行**时，查到的是该用户的 WSL 实例，而非你的。

### 故障排查

| 现象                                                  | 检查                                                                                                          |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Can't open display: :0`                            | socat 是否在跑（`pgrep -a socat`）；DISPLAY 是否对应 socat 建的 socket（X0 ↔ `:0`）；删残留 `rm -f /tmp/.X11-unix/X0` 重启 socat |
| socat `connect ... cid:2 port:106000 ... timed out` | VcXsrv 是否带 `-vsock` 启动；日志里 VM id 一行是否存在；WSL 重启后旧 GUID 失效（-vsock 会自动重绑，等 2–4 秒）                              |
| 不确定走的哪条路                                            | 程序运行中 `ss --vsock \| grep '2:106000'` 应有 ESTAB；或用 `-nolisten tcp` 启动 VcXsrv 做排除法                            |
| 完全没日志行                                              | 日志在 `%TEMP%\VCXSrv.<display>.log`；确认 WSL 在跑（任务管理器应有 "Vmmem WSL" 进程）                                         |
