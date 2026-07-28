# 基于 WSL 的 VcXsrv 编译指南

> **使用 Windows Subsystem for Linux 构建 VcXsrv（Windows X 服务器）** <br>
> —— **不改动**源码或构建脚本，fork 保持**干净**，便于提交 pull request

---

## 1. Docker 与 WSL 编译方案对比

推荐 WSL 方案编译，整体更加轻量。当前源码已包含针对 WSL 的编译脚本 `buildall.sh`，但需要手动搭建开发环境。

| 对比项 | Docker 方案 | WSL 方案 |
| --- | --- | --- |
| **主机需安装** | Docker Desktop | VS2022 + git + perl + nasm + python + nsis + GnuWin32 |
| **系统功能变更** | 需启用 Hyper-V + Containers（需重启） | 无需  |
| **C 盘占用** | **~50 GB**（Docker Windows 容器镜像只能存 C 盘） | ~10 GB |
| **源码占用（可在 D 盘）** | 源码及编译文件 ~5 GB | 源码及编译文件 ~5 GB |
| **编译环境** | Docker 容器内（Cygwin + 预装工具） | WSL 终端（直接调用 MSBuild） |
| **`setenv.sh` 硬编码路径** | Dockerfile 已处理，无需修改 | 需安装到指定路径，并配合 junction 符号链接 |
| **卸载后复原** | 卸载 Docker + 禁用 Hyper-V/Containers | 逐项卸载工具 + 还原环境变量设置 |
| **适用场景** | 硬盘充裕、不想装一堆软件 | 硬盘开销小、轻量快速开始 |

---

## 2. 配置 WSL

### 2.1 确认已安装 WSL

`buildall.sh` 为 bash 脚本，需在 WSL 环境中执行。

### 2.2 配置 `/etc/wsl.conf`

确保 WSL 继承 Windows 的环境变量：

```ini
[interop]
appendWindowsPath = true
```

> 编译完成后，如需还原，将此值改回 `false` 并执行 `wsl --shutdown` 即可。

---

### 2.3 安装 Visual Studio 2022 Community

安装时只选择「使用 C++ 的桌面开发」工作负载。

> 注意：必须安装在 C 盘默认目录，包括SDK也要在C盘默认目录。

### 2.4 设置 Windows 永久环境变量（关键步骤）

WSL 的 `WSLENV` 机制在 Windows 程序多层传递时不可靠（如 `mhmake.exe` → `link.exe`），会导致 `INCLUDE`/`LIB` 环境变量丢失，引发编译或链接失败。

必须通过 Windows 永久环境变量确保所有程序都能读取：

```powershell
# 先获取实际路径（VS 版本号和 Windows SDK 版本号可能不同）
cmd /c '"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" x64 && set > C:\vcenv.txt'

# 从输出中提取 INCLUDE 和 LIB 的值，然后设置为永久环境变量
# 示例（根据你的实际路径调整）：
[Environment]::SetEnvironmentVariable("INCLUDE", "...", "Machine")
[Environment]::SetEnvironmentVariable("LIB", "...", "Machine")

# 重启 WSL 使变量生效
wsl --shutdown
```

这样就不需要依赖 WSLENV 的动态传递，从根本上解决环境变量丢失的问题。

**实际路径示例**（以 VS2022 Community 默认安装路径为准）：

```powershell
# 以管理员运行 PowerShell

# 设置永久 INCLUDE
[Environment]::SetEnvironmentVariable("INCLUDE", "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.44.35207\include;C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.44.35207\ATLMFC\include;C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\VS\include;C:\Program Files (x86)\Windows Kits\10\include\10.0.26100.0\ucrt;C:\Program Files (x86)\Windows Kits\10\include\10.0.26100.0\um;C:\Program Files (x86)\Windows Kits\10\include\10.0.26100.0\shared;C:\Program Files (x86)\Windows Kits\10\include\10.0.26100.0\winrt;C:\Program Files (x86)\Windows Kits\10\include\10.0.26100.0\cppwinrt", "Machine")

# 设置永久 LIB
[Environment]::SetEnvironmentVariable("LIB", "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.44.35207\ATLMFC\lib\x64;C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.44.35207\lib\x64;C:\Program Files (x86)\Windows Kits\10\lib\10.0.26100.0\ucrt\x64;C:\Program Files (x86)\Windows Kits\10\lib\10.0.26100.0\um\x64", "Machine")

# 重启 WSL
wsl --shutdown
```

### 2.5 安装其他依赖软件

通过 winget 安装：

```powershell
# 运行环境: Windows PowerShell (管理员)
winget install --id Git.Git --source winget --accept-source-agreements --accept-package-agreements
winget install --id StrawberryPerl.StrawberryPerl --source winget --accept-source-agreements --accept-package-agreements
winget install --id NASM.NASM --source winget --accept-source-agreements --accept-package-agreements
winget install --id Python.Python.3.9 --source winget --accept-source-agreements --accept-package-agreements
winget install --id NSIS.NSIS --source winget --accept-source-agreements --accept-package-agreements
```

> 注意：winget 的默认安装路径可能与 `setenv.sh` 的硬编码路径不一致，需要创建 junction 符号链接：

```powershell
mklink /J C:\Python39 "C:\Users\%USERNAME%\AppData\Local\Programs\Python\Python39"
mklink /J C:\perl C:\Strawberry
mklink /J C:\nasm "C:\Users\%USERNAME%\AppData\Local\bin\NASM"
```

### 2.6 下载 jom

```bash
wget https://download.qt.io/official_releases/jom/jom.zip
```

解压到 `C:\jom`，并将 `C:\jom` 加入 Windows 系统 PATH 环境变量。

### 2.7 下载 winflexbison

```bash
wget https://github.com/lexxmark/winflexbison/releases/download/v2.5.25/win_flex_bison-2.5.25.zip
```

解压到 `C:\winflexbison`，并将 `C:\winflexbison` 加入 Windows 系统 PATH 环境变量。

### 2.8 安装 Python 依赖包

在 Windows Python 中安装：

```powershell
C:\Python39\python.exe -m pip install lxml mako pyyaml
```

### 2.9 安装 WSL 工具链

```bash
sudo apt install gawk        # 通常系统已预装
sudo apt install gperf
sudo apt install meson

# xkeyboard-config 在 Ubuntu 22.04 上构建所需的 Python 模块：
# 其自带的 Python 3.10 没有 enum.StrEnum，否则配置阶段报
# "python3 is missing modules: strenum"。
#（pip3 本身来自：sudo apt install python3-pip）
python3 -m pip install strenum
```

### 2.10 安装 GnuWin32 系列工具

`setenv.sh` 的 PATH 中预留了 `/mnt/c/gnuwin32/bin`，原作者期望 **GnuWin32** 提供 `rm.exe`、`cp.exe` 等 Windows 版 Unix 工具。

从 SourceForge 下载并安装到 `C:\gnuwin32`：

- [coreutils-5.3.0.exe](https://sourceforge.net/projects/gnuwin32/files/coreutils/5.3.0/coreutils-5.3.0.exe/download)
- [sed-4.2.1-setup.exe](https://sourceforge.net/projects/gnuwin32/files/sed/4.2.1/sed-4.2.1-setup.exe/download)
- [gawk-3.1.6-1-setup.exe](https://sourceforge.net/projects/gnuwin32/files/gawk/3.1.6-1/gawk-3.1.6-1-setup.exe/download)
- [gperf-3.0.1.exe](https://sourceforge.net/projects/gnuwin32/files/gperf/3.0.1/gperf-3.0.1.exe/download)
- [gzip-1.3.12-1-setup.exe](https://sourceforge.net/projects/gnuwin32/files/gzip/1.3.12-1/gzip-1.3.12-1-setup.exe/download)

---

## 3. 编译前验证清单

在运行 `buildall.sh` 之前，在 WSL 终端中逐个验证：

```bash
# === WSL 终端执行 ===

# 1. WSL python
which python && python --version

# 2. Windows Python + lxml + mako
/mnt/c/Python39/python.exe -c "import lxml; import mako; print('lxml+mako OK')"

# 3. winflexbison 位置
ls /mnt/c/winflexbison/win_bison.exe /mnt/c/winflexbison/win_flex.exe

# 4. perl
/mnt/c/perl/perl/bin/perl.exe --version | head -2

# 5. nasm
/mnt/c/nasm/nasm.exe -v

# 6. jom（setenv 重建 PATH 后还能找到）
source ./setenv.sh 1
which jom.exe

# 7. WSL 工具
which gawk
which gperf
which meson
python3 -c "import strenum" && echo "strenum OK"

# 8. 测试 GnuWin32 工具
/mnt/c/gnuwin32/bin/rm.exe --version
# 应输出版本信息
```

---

## 4. 克隆源码

```bash
# 运行环境: WSL 终端
cd /mnt/d/vcxsrv
git clone https://github.com/marchaesen/vcxsrv.git

# 创建功能分支
git checkout -b feature/my-fix
```

---

## 5. 编译

### 5.1 `buildall.sh` 参数说明

`buildall.sh` 为 bash 脚本，必须在 WSL 的 bash 环境中执行。

| 参数  | 含义  |
| --- | --- |
| `1` | 64 位编译（`0` = 32 位） |
| `9` | 9 个并行构建任务（建议 CPU 核心数 + 1） |
| `R` | Release 模式（`D` = Debug, `A` = All） |
| `N`（可选第 4 参数） | 只编译服务器，跳过依赖库 |

### 5.2 执行编译

```bash
# 运行环境: WSL 终端
cd /mnt/d/vcxsrv
export SHELLOPTS
# set -o igncr    # 若 bash 报 \r 语法错误则取消注释
./buildall.sh 1 9 R
```

> `set -o igncr` 用于忽略 CRLF 换行符的 `\r`。如果源码已被转换为 LF 换行，则无需此设置。

如果中间 `jom` 报错 **Error 2**（概率性），可尝试减少并行核数，或先用 `nmake.exe` 单独编译 OpenSSL，再跳过依赖继续：

```bash
# 手动用 nmake 编译 OpenSSL
cd openssl/release64
nmake.exe
cd ../..

# 跳过依赖重新编译服务器
./buildall.sh 1 9 R N   # N = 只编译服务器，跳过依赖
```

### 5.2.1 注意：`xkbdata` 只会生成一次

`xorg-server/xkbdata` 由 xkeyboard-config 的 meson 步骤
（`xorg-server/xkeyboard-config/build.sh`）生成。其 mhmake 规则以
*目录本身*为目标，因此只要目录存在就永远不会重新生成：
若目录不完整（例如只剩 `*.dir` 目录），之后打包出的安装包都会
携带残缺的 xkbdata，安装后启动即报：

```
(EE) XKB: Couldn't open rules file ...\xkbdata\rules\xorg
```

手动补全（或重建）后再打包：

```bash
cd xorg-server/xkeyboard-config
./build.sh
ls ../xkbdata/rules/xorg   # 验证
```

### 5.3 编译结果

```powershell
# 运行环境: Windows PowerShell

# 安装包产物
cd "D:\vcxsrv\xorg-server\installer"
# vcxsrv-64.21.1.16.1.installer.exe

# 可执行文件产物
cd "D:\vcxsrv\xorg-server\obj64\servrelease"
# vcxsrv.exe
```

### 5.4 快速验证

将编译出的 `vcxsrv.exe` 复制到安装目录，覆盖原文件，启动测试：

```powershell
copy "D:\vcxsrv\xorg-server\obj64\servrelease\vcxsrv.exe" "C:\Program Files\VcXsrv\vcxsrv.exe"

"C:\Program Files\VcXsrv\vcxsrv.exe" :10 -multiwindow -clipboard
```

---

## 6. 系统还原与清理

### 6.1 卸载 GnuWin32 系列工具

通过 Windows 控制面板的「程序和功能」卸载，或删除 `C:\gnuwin32` 目录。

### 6.2 移除 WSL 工具

```bash
sudo apt remove gperf
sudo apt remove meson
python3 -m pip uninstall strenum
```

### 6.3 卸载 Python 依赖包

```powershell
C:\Python39\python.exe -m pip uninstall lxml mako pyyaml
```

### 6.4 删除 winflexbison 和 jom

```powershell
rmdir "C:\winflexbison"
rmdir "C:\jom"
```

> 同时将 `C:\winflexbison` 和 `C:\jom` 从 Windows 系统 PATH 环境变量中移除。

### 6.5 卸载 winget 安装的软件

```powershell
# winget uninstall --id Git.Git  # 若原本就有，保留
winget uninstall --id StrawberryPerl.StrawberryPerl
winget uninstall --id NASM.NASM
winget uninstall --id Python.Python.3.9
winget uninstall --id NSIS.NSIS

# 删除 junction 符号链接
rmdir "C:\Python39"
rmdir "C:\perl"
rmdir "C:\nasm"
```

### 6.6 删除 Windows 永久环境变量

```powershell
# 以管理员运行 PowerShell

[Environment]::SetEnvironmentVariable("INCLUDE", $null, "Machine")
[Environment]::SetEnvironmentVariable("LIB", $null, "Machine")

# 验证已删除（应输出为空）
[Environment]::GetEnvironmentVariable("INCLUDE", "Machine")
[Environment]::GetEnvironmentVariable("LIB", "Machine")
```

### 6.7 卸载 Visual Studio 2022

通过 Visual Studio Installer 卸载。

### 6.8 还原 WSL 配置

```ini
# /etc/wsl.conf
[interop]
appendWindowsPath = false
```

执行 `wsl --shutdown` 使配置生效。

### 6.9 删除源码目录（可选）

```powershell
Remove-Item -Recurse -Force "D:\vcxsrv" -ErrorAction SilentlyContinue
```

### 6.10 验证 WSL 仍正常工作

```powershell
# 确认 WSL2 依赖的功能模块正常
Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
# 预期: State = Enabled

wsl --list --verbose
# 应看到你的 WSL 分发

wsl --status
```

### 6.11 空间释放估算

| 清理项 | 释放空间 |
| --- | --- |
| VcXsrv 源码 + 编译输出 | ~5-6 GB |
| VS2022 + Windows SDK | ~5-10 GB |
| Python + Perl + NASM + NSIS | ~1-2 GB |
| GnuWin32 + jom + winflexbison | ~100 MB |
| **总计** | **~15-20 GB** |

---