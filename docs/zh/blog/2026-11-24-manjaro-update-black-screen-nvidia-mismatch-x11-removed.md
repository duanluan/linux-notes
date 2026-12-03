---
title: Manjaro 更新后黑屏：NVIDIA 模块版本不匹配，重启前又发现 X11 会话被删
description: 一台用 Plasma X11 的 Manjaro 桌面在 pamac 更新时黑屏。让 AI 助手通过 SSH 远程处理：X 起不来是因为 NVIDIA 用户态驱动和内核里的模块版本对不上；重启前又发现更新删掉了 plasma-x11-session，于是把 Plasma 降回 6.7.5，其中 4 个包换成 Arch 回滚归档里针对 Qt 6.12 重新编译的版本，并用 IgnorePkg 固定住。
date: 2026-11-24
tags:
  - Manjaro
  - NVIDIA
  - KDE
  - X11
  - Linux
sidebar: false
---

# Manjaro 更新后黑屏：NVIDIA 模块版本不匹配，重启前又发现 X11 会话被删

`2026-11-24` · Manjaro · NVIDIA · KDE · X11

这篇博文记录 2026-11-24 我的一台 Manjaro 桌面（主机名 njcm-pc）在系统更新时黑屏的经过。这台机器装着 Intel 核显和一块 RTX 4060，用的是 NVIDIA 官方驱动（nvidia-open 内核模块加 nvidia-utils），桌面一直是 Plasma 的 X11 会话，上面还跑着 rustdesk、UU 远程这类依赖 X11 的工具。

当时我在局域网里的另一台机器上，把排查和修复交给了 AI 助手（ZCode）去做，自己只在几个关键的地方做决定，前后大约一个小时。文章按时间顺序写整个过程，时间都来自那台机器上的日志；命令里的密码一律写成 `<密码>`。

## 机器没死，只是 X 起不来

助手先确认机器还活着：`ping` 通，说明没有死机，只是显示黑了。它所在的机器上没有 `sshpass` 和 `nc`，njcm-pc 上也没有授权它的密钥（`Permission denied (publickey,password)`），于是改用 OpenSSH 自带的 `SSH_ASKPASS` 走密码登录，不用另装软件。

先在一个只有自己能读的临时目录里放一个小脚本，它只负责把密码打印出来：

```sh
D=$(mktemp -d /tmp/.ak.XXXXXX) && chmod 700 "$D"
printf '#!/bin/sh\nprintf %%s "%s"\n' '<密码>' > "$D/ap" && chmod 700 "$D/ap"
```

再放一个包装脚本 `r`，后面的远程操作都通过它执行（这次 `mktemp` 给的目录是 `/tmp/.ak.uhXSGu`）：

```sh
#!/bin/sh
# 用法：r <远程命令>   或者   r bash -s <<'EOF' ... EOF
SSH_ASKPASS=/tmp/.ak.uhXSGu/ap SSH_ASKPASS_REQUIRE=force DISPLAY=:0 exec ssh \
  -o ConnectTimeout=10 -o StrictHostKeyChecking=yes \
  -o PreferredAuthentications=password -o PubkeyAuthentication=no \
  njcm@192.168.101.224 "$@"
```

`SSH_ASKPASS_REQUIRE=force` 需要 OpenSSH 8.4 及以上（这台机器是 10.6p1），它让 ssh 不再从终端读密码，而是去执行 `SSH_ASKPASS` 指定的程序。密码由 shell 的内建命令 `printf` 打印，不会出现在进程列表里。

中间有一个小波折：第一次把远程命令内联写在一长串引号里，报了 `zsh:1: unmatched "`。改成把远程脚本用 heredoc 传给远端的 `bash -s`（`r bash -s <<'EOF' ... EOF`）之后，就没有引号问题了。

登上以后的第一组信息说明系统本身没有事：

```text
PWD_AUTH_OK
njcm-pc
 17:00:19 up 18 days, 19:56,  1 user,  load average: 3.71, 4.39, 4.23
PRETTY_NAME="Manjaro Linux"
--- kernel: 6.18.55-1-MANJARO
```

机器已经连续运行 18 天没有重启，SDDM 在运行。SDDM 的日志里是这样一段：

```text
Nov 24 16:52:30 njcm-pc sddm[953430]: Display server stopping...
Nov 24 16:52:30 njcm-pc sddm[953430]: Attempt 2 starting the Display server on vt 2 failed
Nov 24 16:52:32 njcm-pc sddm[953430]: Display server starting...
Nov 24 16:52:32 njcm-pc sddm[953430]: Failed to read display number from pipe
Nov 24 16:52:32 njcm-pc sddm[953430]: Display server stopping...
Nov 24 16:52:32 njcm-pc sddm[953430]: Attempt 3 starting the Display server on vt 2 failed
Nov 24 16:52:32 njcm-pc sddm[953430]: Could not start Display server on vt 2
```

也就是说，原来的 X 在 16:52:30 或之前就退出了（上面截取的日志从第二次尝试开始，它退出的那一行没有截到）；SDDM 前后一共尝试了三次（日志里看得到 Attempt 2 和 Attempt 3），都失败后放弃，屏幕就一直黑着。桌面里的程序当时也跟着退出了，`coredumpctl list` 里留下了 Dolphin、钉钉、AdsPower 等程序的崩溃转储，WPS 等程序也随会话一起结束了。

## 原因：内核里的 NVIDIA 模块和磁盘上的驱动版本对不上

`/var/log/pacman.log` 记下了这次更新的时间线：

```text
[2026-11-24T16:51:40+0800] [ALPM] transaction started
[2026-11-24T16:51:40+0800] [ALPM] removed plasma-x11-session (6.7.5-1)
[2026-11-24T16:51:43+0800] [ALPM] upgraded nvidia-utils (615.71.09-2 -> 620.70.06-2)
[2026-11-24T16:52:02+0800] [ALPM] upgraded kwin (6.7.5-1 -> 6.8.2-2)
[2026-11-24T16:52:09+0800] [ALPM] upgraded linux618 (6.18.55-1 -> 6.18.63-3)
[2026-11-24T16:52:09+0800] [ALPM] upgraded linux618-nvidia-open (615.71.09-7 -> 620.70.06-6)
[2026-11-24T16:52:14+0800] [ALPM] upgraded xorg-server (21.1.24-1 -> 21.1.26-1)
[2026-11-24T16:52:18+0800] [ALPM] transaction completed
[2026-11-24T16:53:00+0800] [ALPM-SCRIPTLET] Generating EFI bundles....
```

这次事务一共升级了 703 个包，新装 13 个，删除 1 个。和黑屏直接相关的是三件事：NVIDIA 的用户态驱动 `nvidia-utils` 从 615.71.09 升到 620.70.06；内核包 `linux618` 从 6.18.55 升到 6.18.63，配套的 `linux618-nvidia-open` 模块也换成了给新内核编译的版本；`xorg-server` 升了一个小版本。而机器还跑在更新前的内核上：

```sh
uname -r
# 6.18.55-1-MANJARO
head -1 /proc/driver/nvidia/version
# NVRM version: NVIDIA UNIX Open Kernel Module for x86_64  615.71.09  Release Build  (root@)
ls /usr/lib/modules/6.18.55-1-MANJARO/extramodules
# ls: cannot access '/usr/lib/modules/6.18.55-1-MANJARO/extramodules': No such file or directory
```

内核里还加载着旧模块 615.71.09，磁盘上的用户态驱动已经是 620.70.06，正在运行的这个内核的 NVIDIA 模块文件也不在了。内核日志和 Xorg 日志把这件事写得很明白：

```text
# journalctl
NVRM: API mismatch: the client 'rustdesk' (pid 569647)
NVRM: has the version 620.70.06, but this kernel module has
NVRM: the version 615.71.09.  Please make sure that this
NVRM: kernel module and all NVIDIA driver components
NVRM: have the same version.

# /var/log/Xorg.0.log
(EE) NVIDIA: Failed to initialize the NVIDIA kernel module. Please see the
(EE) NVIDIA:     system's kernel log for additional error messages and
(EE) NVIDIA:     consult the NVIDIA README for details.
(EE) No devices detected.
(EE) no screens found(EE)
(EE) Server terminated with error (1). Closing log file.
```

X 起不来是必然的：新版的 X 驱动要初始化 NVIDIA 内核模块，内核里加载的却是另一个版本。至于 X 为什么恰好在那个时候退出，当时取回的日志片段里没有看到直接原因（片段从 16:52:33 开始，X 退出前后的那几秒没有取到）；从时间上看，它正好在 `nvidia-utils` 和 `xorg-server` 被替换之后（推测，未验证）。

解决办法只有重启，让新内核和新驱动一起加载。不重启的话，当前内核上已经没有能和 620.70.06 配套的模块文件了。

## 重启之前，先确认更新是完整的

更新进行到一半的机器直接重启是有风险的，所以助手在建议重启前先做了几项只读检查。

`pacman.log` 的最后一行停在 `Generating EFI bundles....`，后面没有别的输出，看起来像是更新没有做完。核对之后确认做完了：`transaction completed`（16:52:18）写在各种 hook（钩子脚本）的输出之前；上一次（10-31）的事务也是以同一个 hook 结尾的；机器上没有 pacman 进程，也没有残留的 `/var/lib/pacman/db.lck`，而 pacman 异常中断时通常会留下这个锁文件。

```sh
pgrep -a pacman; ls -la /var/lib/pacman/db.lck
grep "2026-11-24" /var/log/pacman.log | grep -E "starting|transaction|error|错误|warning|警告"
```

新内核能不能引导，也逐项看过了：

- `/boot/vmlinuz-6.18-x86_64`、`/boot/initramfs-6.18-x86_64.img`、`/boot/grub/grub.cfg` 的时间都是 16:52，是这次更新生成的。
- 三个已安装内核（6.12、6.18、6.6）的 `extramodules` 目录里都有 `nvidia`、`nvidia-drm`、`nvidia-modeset`、`nvidia-uvm` 这几个模块。
- Secure Boot 是关闭的。
- 日志里有 6 条 DKMS 报错（`ashmem_xdroid`、`asg_xdroid` 缺内核头文件），和显示无关。

还有一点要说明：这台机器的 timeshift 自动快照被跳过了（`skipRsyncAutosnap` 设成了 TRUE），`/timeshift/snapshots` 不存在，也就是说没有更新前的快照可以回退。

重启会中断机器上正在运行的东西，所以助手还查了哪些会自己回来：7 个 Docker 容器的重启策略都是 `unless-stopped`；rustdesk、uuremote 这些系统服务是启用的。查完之后它把结论和影响列出来，让我决定要不要现在重启，没有自己动手。

## 另一个问题：这次更新删掉了 Plasma 的 X11 会话

也就是在这时，助手在重启前的提醒里写了一条：这次更新删掉了 `plasma-x11-session`，重启之后只有 Wayland 会话。`pacman.log` 里事务开始后的第一行就是它：

```text
[2026-11-24T16:51:40+0800] [ALPM] removed plasma-x11-session (6.7.5-1)
```

被删的原因是 `plasma-workspace` 6.8.2 声明了和它冲突：

```sh
LANG=C pacman -Qi plasma-workspace | grep -E "^(Conflicts With|Replaces|Provides)"
# Conflicts With  : plasma-wayland-session  plasma-x11-session
```

而且 6.8.2 的包里已经没有 X11 会话需要的程序：`kwin` 里只有 `kwin_wayland`，`plasma-workspace` 里只有 `startplasma-wayland`，`/usr/share/xsessions` 目录不存在，能选的只有 `/usr/share/wayland-sessions/plasma.desktop`。

这不是 Manjaro 自己的决定。KDE 开发者 Nate Graham 在 [2025 年的年终总结](https://pointieststick.com/2025/12/28/highlights-from-2025/)里写的是，KDE 已经宣布 Plasma 的 X11 会话在 2027 年初正式结束；[ArchWiki 的 KDE 页面](https://wiki.archlinux.org/title/KDE)也写着 X11 会话已经不存在，Plasma 6.8 只有 Wayland。

我之前用的正是 Plasma X11 会话（`~/.local/share/sddm/xorg-session.log` 里有 `startkde: Starting up...`），机器上又有依赖 X11 的工具，所以看到这条提醒时我打断它，要求把 X11 恢复回来。我当时选的是“现在远程重启”，紧接着引用那句话批注了“恢复，我还是要用 x11”，随后又补了一句“重启后能有 x11 就行了”。

## 第一版方案：从本地缓存降回 Plasma 6.7.5

要在重启后还有 X11，可选的路不多。在 6.8.2 上把 X11 会话补回来是做不到的，`kwin_x11` 这个程序已经不在包里了；整机回退没有快照可用；换一个仍然支持 X11 的桌面环境是另一条路，但等于换掉整个桌面。助手选了最接近“恢复”的办法：把 Plasma 这一组降回 6.7.5，内核、NVIDIA 驱动等其余更新保留。

能这么做，是因为本机的 pacman 缓存里还留着整套 6.7.5 的包：

```sh
ls /var/cache/pacman/pkg/ | grep -E -- '-6\.7\.5-'
```

当时装着 6.8.2 的 49 个 Plasma 包，缓存里都有对应的 6.7.5 版本；`kwin-x11` 和 `kgamma` 这两个包本来就是 6.7.5，只是变成了仓库里已经没有的“外来包”；被删掉的 `plasma-x11-session` 在缓存里也有 6.7.5-1。依赖先查过，52 个包声明的依赖交给 `pacman -T`，没有一个不满足：

```sh
C=/var/cache/pacman/pkg
: > /tmp/.dep67.txt
for f in $(ls $C | grep -E -- '-6\.7\.5-[0-9]+-.*\.pkg\.tar\.zst$'); do
  bsdtar -xOf $C/$f .PKGINFO | grep -E '^depend = ' | sed 's/^depend = //' >> /tmp/.dep67.txt
done
pacman -T $(sort -u /tmp/.dep67.txt | tr '\n' ' ')   # 没有输出就是全部满足
```

然后从缓存降级，`kgamma` 和 `kwin-x11` 已经是 6.7.5，跳过：

```sh
C=/var/cache/pacman/pkg
files=$(ls $C | grep -E -- '-6\.7\.5-[0-9]+-.*(x86_64|any)\.pkg\.tar\.zst$' \
        | grep -v -E '^(kgamma|kwin-x11)-' | sed "s#^#$C/#" | tr '\n' ' ')
printf '%s\n' '<密码>' | sudo -S -p '' pacman -U --noconfirm -- $files
```

一共 50 个包文件：49 个降级，1 个是把 `plasma-x11-session` 装回来。pacman 退出码是 0，没有报错，`/usr/bin/startplasma-x11` 和 `/usr/share/xsessions/plasmax11.desktop` 都回来了（`/usr/bin/kwin_x11` 随 `kwin-x11` 包一直在，没有被删过）。

## 冒烟测试：只降级 Plasma 还不够

降级之后还不能直接重启。现在的 Qt（6.12）和 KDE Frameworks（6.31）都比 Plasma 6.7.5 编译时的新，而重启前没法在 NVIDIA 上真的把 X 跑起来。助手做了一次冒烟测试（smoke test，先把程序启动起来，看它会不会马上退出）：用 Xvfb 开一个虚拟显示，配上一个临时的 HOME 目录和独立的 D-Bus 会话，单独启动 `kwin_x11` 和 `plasmashell`。这样既不碰我现有的配置，也不会把平时自启动的程序拉起来。

```sh
T=$(mktemp -d /tmp/.plasma-smoke.XXXXXX); chmod 700 "$T"
Xvfb :99 -screen 0 1920x1080x24 -nolisten tcp >/dev/null 2>&1 & XV=$!
sleep 2; cd "$T"
env -i HOME="$T" SMOKE_HOME="$T" PATH=/usr/bin:/usr/sbin DISPLAY=:99 \
    XDG_RUNTIME_DIR=/run/user/1000 XDG_SESSION_TYPE=x11 XDG_CURRENT_DESKTOP=KDE \
    LIBGL_ALWAYS_SOFTWARE=1 \
    dbus-run-session -- bash -c '
kwin_x11 > "$SMOKE_HOME/kwin.log" 2>&1 & KW=$!
sleep 6
plasmashell --no-respawn > "$SMOKE_HOME/shell.log" 2>&1 & PS=$!
sleep 22
echo "kwin_x11 alive after ~28s:      $(kill -0 $KW 2>/dev/null && echo YES || echo NO)"
echo "plasmashell alive after ~22s:   $(kill -0 $PS 2>/dev/null && echo YES || echo NO)"
xprop -root _NET_SUPPORTING_WM_CHECK
for n in org.kde.KWin org.kde.plasmashell; do
  printf "%-22s %s\n" "$n" "$(gdbus call --session --dest org.freedesktop.DBus --object-path /org/freedesktop/DBus --method org.freedesktop.DBus.NameHasOwner $n 2>&1)"
done
kill $PS $KW'
# 收尾：结束 HOME 指向这个临时目录的进程和 Xvfb，再删掉临时目录
for p in $(pgrep -u njcm); do
  tr '\0' '\n' < /proc/$p/environ 2>/dev/null | grep -q "^HOME=$T$" && kill $p 2>/dev/null
done
kill $XV 2>/dev/null; sleep 1; rm -rf "$T"
```

结果 `plasmashell` 活着，`kwin_x11` 一启动就退出：

```text
kwin_x11 alive after ~28s:      NO
plasmashell alive after ~22s:   YES
_NET_SUPPORTING_WM_CHECK:  not found.
org.kde.KWin           (false,)
org.kde.plasmashell    (true,)

kwin_x11: symbol lookup error: /usr/lib/libkwin-x11.so.6: undefined symbol: _ZN22QWindowSystemInterface36handleTabletEnterLeaveProximityEventE...
```

`ldd -r` 会把动态库解析不到的符号列出来，再经过 `c++filt` 还原成可读的形式：

```sh
ldd -r /usr/lib/libkwin-x11.so.6 2>&1 | grep -i undefined | c++filt
```

缺的是 `QWindowSystemInterface::handleTabletEnterLeaveProximityEvent` 和 `handleTabletEvent` 这两个 Qt 的私有接口。缓存里的 `kwin-x11` 是 2026-09-09 针对 Qt 6.11 编译的，它引用的函数和 Qt 6.12 导出的函数差了一个参数的类型：

```text
# 缓存里的 kwin-x11 6.7.5-1 引用的写法
...handleTabletEnterLeaveProximityEvent(QWindow*, QPointingDevice const*, bool, QPointF const&, QPointF const&, QFlags<Qt::MouseButton>, double, double, double, double, int, QFlags<Qt::KeyboardModifier>)
# Qt 6.12 导出的写法
...handleTabletEnterLeaveProximityEvent(QWindow*, QPointingDevice const*, bool, QPointF const&, QPointF const&, QFlags<Qt::MouseButton>, double, double, double, double, double, QFlags<Qt::KeyboardModifier>)
```

倒数第二个参数从 `int` 变成了 `double`，编译出来的符号名就不一样，动态链接器找不到它。`libkwin.so.6` 和 `kwin_wayland` 可执行文件里也有同样的两条，照这个检查结果，当时即使选 Wayland 会话，`kwin_wayland` 也会因为同样的原因加载失败（只做了符号检查，没有实际启动过）。

所以只降级 Plasma 不够：Plasma 6.7.5 的 KWin 必须有针对 Qt 6.12 编译的版本。幸好这是在重启前测出来的。

## 找针对 Qt 6.12 重新编译的 Plasma 6.7.5

接下来的几个方向都不理想：把 Qt 也降回 6.11，会连带 Frameworks 和所有 KDE 程序一起降，等于接近整机回滚；从源码重新编译 kwin 太重；整机回退除了没有快照，缓存里还缺 15 个包的旧版本。这时网页搜索给了一条线索：Arch 仓库里出现过 `pkgrel`（打包修订号）更高的 6.7.5 包。

到 Arch 回滚归档（archive.archlinux.org）里一查，日期对得很准：

- `qt6-base 6.12.0-1`：2026-10-01 18:25
- `kwin 6.7.5-3`：2026-10-01 18:45
- `kwin-x11 6.7.5-3`：2026-10-01 18:46
- `plasma-workspace 6.7.5-3`：2026-10-01 20:56
- `plasma-x11-session 6.7.5-3`：2026-10-01 20:57

Qt 6.12.0 进仓库二十分钟后，`kwin` 和 `kwin-x11` 就重新打包了一遍，当天晚上 `plasma-workspace` 和 `plasma-x11-session` 也重新打包了，这说明它们正是针对 Qt 6.12 编译的。`libplasma`、`plasma-desktop` 这些包在归档里只有 `-1`，没有重新打过。我的机器之前一直停在 9 月的 `-1` 版本上（`pacman.log` 里是 `kwin (6.7.5-1 -> 6.8.2-2)`），这次直接跳到了 6.8.2。

查归档目录时有个小插曲。归档页面每个文件占一行，前两次写的解析规则都按网页表格的格式去匹配，什么也没查到，这不代表归档里没有。先打印一行原始内容看清格式，再重写规则才有结果：

```text
<a href="kwin-6.7.0-1-x86_64.pkg.tar.zst">kwin-6.7.0-1-x86_64.pkg.tar.zst</a>                    16-Jun-2026 17:10     11M
```

```sh
curl -s --max-time 120 "https://archive.archlinux.org/packages/k/kwin/" \
  | grep -oE '^<a href="kwin-6\.7[^"]+">[^<]+</a> +[0-9]{2}-[A-Za-z]{3}-[0-9]{4} [0-9:]+ +[0-9.]+[KMG]' \
  | sed -E 's#<a href="kwin-([^"<]+)">[^<]+</a> +#\1   #; s/-x86_64\.pkg\.tar\.zst//' | sort -uV | grep -E '^6\.7\.5'

# 6.7.5-1   09-Sep-2026 09:39     11M
# 6.7.5-2   09-Sep-2026 11:30     11M
# 6.7.5-3   01-Oct-2026 18:45     11M
```

## 下载、验证、安装

方案就定了：从归档下载 `kwin`、`kwin-x11`、`plasma-workspace`、`plasma-x11-session` 四个 `6.7.5-3` 的包和它们的签名文件，覆盖安装，其余保持现状。

njcm-pc 直连归档站只有 30KB/s 左右，单个文件给了 170 秒的上限，到点的时候 `kwin`（11MB）只下到 4.3MB。我允许它走 Clash 代理下载。njcm-pc 上没有在运行的代理，代理在我操作的这台机器上（mihomo-party，127.0.0.1:7897），所以改成在本地下到一个新建的临时目录里，验证之后再用 `scp` 传过去：

```sh
D=$(mktemp -d /tmp/.ala-dl.XXXXXX) && chmod 700 "$D"
P=http://127.0.0.1:7897
A=https://archive.archlinux.org/packages
for f in k/kwin/kwin-6.7.5-3-x86_64.pkg.tar.zst \
         k/kwin-x11/kwin-x11-6.7.5-3-x86_64.pkg.tar.zst \
         p/plasma-workspace/plasma-workspace-6.7.5-3-x86_64.pkg.tar.zst \
         p/plasma-x11-session/plasma-x11-session-6.7.5-3-x86_64.pkg.tar.zst; do
  b=$(basename $f)
  curl -x $P -s -C - --max-time 150 -o "$D/$b" "$A/$f"
  curl -x $P -s --max-time 30 -o "$D/$b.sig" "$A/$f.sig"
done

# 1. 完整性
for f in "$D"/*.pkg.tar.zst; do
  zstd -tq "$f" && bsdtar -tf "$f" >/dev/null 2>&1 && echo "OK  $(basename "$f")"
done

# 2. 新的 kwin-x11 引用的是不是 Qt 6.12 的函数签名
mkdir -p "$D/x"
bsdtar -xf "$D/kwin-x11-6.7.5-3-x86_64.pkg.tar.zst" -C "$D/x" usr/lib/libkwin-x11.so.6.7.5
nm -D --undefined-only "$D/x/usr/lib/libkwin-x11.so.6.7.5" | awk '{print $2}' | c++filt | grep handleTablet
```

`nm` 的输出里，两个函数倒数第二个参数都是 `double`，和 Qt 6.12 导出的一致。这里也有一个小坑：包里的 `usr/lib/libkwin-x11.so.6` 只是一个符号链接，真实的文件是 `libkwin-x11.so.6.7.5`，要解出后者才能查。

验证签名时又踩了两个坑，都值得记一下：

- gpg 的提示会跟着 locale（语言环境）走。我的 shell 是中文环境，用 `Good signature` 这类英文关键字去过滤 gpg 的输出，什么都匹配不到，看起来像没有结果。加上 `LC_ALL=C` 之后才看到真实的结果。
- 真实的结果是 `gpgv: Can't check signature: No public key`：本机和 njcm-pc 的 `archlinux.gpg` 里都没有签名者的公钥（njcm-pc 上的 `archlinux-keyring` 是 20260909-1 版）。包传到 njcm-pc 之后，改用 pacman 自己的密钥库验证，这一步通过了：

```sh
# 在 njcm-pc 上执行
sudo pacman-key --verify kwin-6.7.5-3-x86_64.pkg.tar.zst.sig kwin-6.7.5-3-x86_64.pkg.tar.zst
# gpg: Good signature from "Antonio Rojas <arojas@archlinux.org>" [full]
```

四个包都是 Arch 的 KDE 维护者 Antonio Rojas 签的。传输前后在两边各算了一次 `sha256sum`，结果一致；四个包的 220 项依赖交给 `pacman -T` 检查，没有缺失。然后安装，并马上重跑冒烟测试：

```sh
sudo pacman -U --noconfirm -- \
  /tmp/.ala-dl/kwin-6.7.5-3-x86_64.pkg.tar.zst \
  /tmp/.ala-dl/kwin-x11-6.7.5-3-x86_64.pkg.tar.zst \
  /tmp/.ala-dl/plasma-workspace-6.7.5-3-x86_64.pkg.tar.zst \
  /tmp/.ala-dl/plasma-x11-session-6.7.5-3-x86_64.pkg.tar.zst
ldd -r /usr/lib/libkwin-x11.so.6 2>&1 | grep -c -i "undefined"
# 0
```

```text
kwin_x11 alive after ~28s:      YES
plasmashell alive after ~22s:   YES
_NET_SUPPORTING_WM_CHECK(WINDOW): window id # 0x200008
org.kde.KWin           (true,)
org.kde.plasmashell    (true,)
```

这次 `kwin_x11` 活着，在虚拟显示上注册成了窗口管理器，`org.kde.KWin` 这个 D-Bus 名字由它持有，它自己的日志里一行报错都没有。

## 固定版本，防止下次更新再把 X11 升掉

到这里 X11 会话是回来了，但只要再更新一次，这 49 个包就会被升回 6.8.2，`plasma-x11-session` 又会因为冲突被删。`checkupdates` 当时列出来的正是这些包。所以在 `/etc/pacman.conf` 里加了 `IgnorePkg`（忽略包列表）。先备份，再把下面这段插到 `#IgnorePkg   =` 那一行（这台机器上是第 26 行）后面：

```sh
sudo cp -a /etc/pacman.conf /etc/pacman.conf.bak-20261124-before-x11pin
sudo sed -i '26r /tmp/.pinlines.txt' /etc/pacman.conf
```

```ini
# --- 2026-11-24: Plasma 6.7.5 is pinned here. Plasma 6.8+ ships Wayland only and removes
# --- the X11 session (kwin-x11 / plasma-x11-session), so these packages must not be upgraded.
IgnorePkg = aurorae breeze breeze-cursors breeze-gtk breeze5 kactivitymanagerd kde-cli-tools kde-gtk-config kde-decoration kdeplasma-addons kgamma kglobalacceld kinfocenter
IgnorePkg = kmenuedit knighttime kpipewire kscreen kscreenlocker ksshaskpass ksystemstats kwallet-pam kwayland kwayland-integration kwin kwin-x11 kwrited
IgnorePkg = layer-shell-qt libkscreen libksysguard libplasma milou ocean-sound-theme plasma-activities plasma-activities-stats plasma-browser-integration plasma-desktop plasma-integration plasma-nm plasma-pa
IgnorePkg = plasma-systemmonitor plasma-thunderbolt plasma-workspace plasma-workspace-wallpapers plasma-x11-session plasma5support plymouth-kcm polkit-kde-agent powerdevil qqc2-breeze-style sddm-kcm systemsettings xdg-desktop-portal-kde
# --- end of Plasma X11 pin ---
```

包名不用手抄，直接从已安装的包里取：

```sh
pacman -Q | awk '$2 ~ /^6\.7\.5/ {print $1}' | sort
```

这条命令后来被发现漏了 4 个包，原因和改过的写法见最后一节。

改完之后分三步验证：

```sh
pacman-conf IgnorePkg | wc -l     # 52
checkupdates                       # 没有输出，说明没有待升级的包
pamac checkupdates                 # Your system is up to date.  以及  49 ignored updates:
```

平时更新我用的是 pamac 的托盘图标，所以特意确认了 pamac 也认这份忽略列表：`pamac checkupdates` 的结果是 `Your system is up to date.` 加上 49 个已忽略的更新。图形界面里这些包应该显示为已忽略、默认不勾选，这一点当时没有打开界面核对。另外，`plasma-x11-session`、`kwin-x11`、`kgamma` 这三个包的安装原因都是“显式安装”，不会被当成孤立包清掉。上次就是因为批量删孤立包把 NVIDIA 模块删了，见[早前那篇博文](./2026-08-11-manjaro-nvidia-black-screen.md)。

重启前还做了一轮静态检查，把 52 个包里的每个 ELF 文件都用 `ldd -r` 跑一遍，看还有没有未解析的符号：

```sh
pkgs=$(pacman -Q | awk '$2 ~ /^6\.7\.5/ {print $1}')
while IFS= read -r f; do
  [ -f "$f" ] && [ -s "$f" ] || continue
  head -c4 "$f" | grep -q "^.ELF" || continue
  ldd -r "$f" 2>&1 | grep "undefined symbol" | sed "s#^#$f :: #"
done < <(pacman -Qlq $pkgs)
```

732 个文件里有 4 个报未解析符号，逐个看都是可选的依赖库没有安装：`krunner-plugininstaller` 缺 PackageKit-Qt6，`kimpanel-ibus-panel` 缺 libibus，`kimpanel-scim-panel` 缺 scim，`plasma-geolocation-gps.so` 缺 libgps。桌面核心部分一个都没有。新内核的 NVIDIA 模块也核对过：四个模块都是 620.70.06，`vermagic`（内核版本标记）对应 6.18.63-3-MANJARO。

## 重启，以及重启后的状态

一切就绪之后重启。助手先记下当前的 boot id（每次启动唯一的标识），执行 `systemctl reboot`，再在后台每 6 秒试一次 SSH，直到 boot id 变了为止。

重启后的状态是对的：内核 6.18.63-3-MANJARO，NVIDIA 内核模块和用户态驱动都是 620.70.06，登录进去的是 Plasma (X11) 会话，`startplasma-x11`、`kwin_x11 --replace`、`plasmashell --no-respawn` 都在运行，没有失败的系统服务，7 个 Docker 容器也都起来了。

但我在机器前看到了两件怪事：屏幕在主板 logo 上停了很久，然后自己重启了一次才进到登录页面；登录页面上有一个超大的屏幕键盘，关不掉，我是盲输密码进去的。

## 重启后的现象一：卡在主板 logo

`systemd-analyze` 显示，成功的那次启动本身只用了 29 秒：

```text
Startup finished in 10.118s (firmware) + 7.632s (loader) + 1.834s (kernel) + 9.237s (userspace) = 28.822s
```

`journalctl --list-boots` 里，上一次启动的最后一条日志是 17:44:45，这一次的第一条是 17:46:39；按上面的耗时倒推，成功这次启动的固件阶段大约在 17:46:19 开始。也就是说，从关机完成到这次开机之间，有大约 94 秒系统日志里什么都没有。日志里没有第二次内核启动的记录，`/var/lib/systemd/pstore` 里也没有崩溃转储。这只能说明那段时间没有留下记录：可能是还没进操作系统，也可能是进了但没来得及写日志。画面一直停在主板 logo，前一种可能性更大，最可能的解释是主板自己重新做了一次自检或内存训练（推测，没有日志能证实）。如果以后每次开机都这样，可以去 BIOS 里看看内存相关的设置。

## 重启后的现象二：登录页面的超大屏幕键盘

屏幕键盘来自 `/etc/sddm.conf.d/virtualkeyboard.conf` 里的 `InputMethod=qtvirtualkeyboard`。这个文件属于 `manjaro-kde-settings`（版本 1:20240501-2），是 Manjaro 的默认配置，这次更新没有改它。为什么这次变得超大、关不掉，最后也没有确定：登录界面关掉之后就无法复现了，同一天 Qt 升到了 6.12，是最可能的原因。

处理办法是加一个优先级更高的覆盖文件，不动 Manjaro 那个包自带的文件，这样以后包升级也不会把它改回去。SDDM 按文件名顺序读取 `/etc/sddm.conf.d/` 里的配置，后读到的覆盖先读到的，所以文件名用 `zz-` 开头：

```ini
# /etc/sddm.conf.d/zz-no-login-keyboard.conf
[General]
InputMethod=
```

它在下次启动登录界面时生效，删掉这个文件就能恢复。写这篇文章时它还没有经历过下一次重启，实际效果要等下次开机才能确认。

这一步第一次没有写进去，值得单独说一句。当时用的是 `printf '<密码>' | sudo -S tee 文件 <<'CONF'`：heredoc 接管了 sudo 的标准输入，sudo 把配置内容的第一行当成了密码，三次错误之后放弃，什么都没有写入。改成先把内容写到临时文件，再复制过去：

```sh
sudo install -m 644 -o root -g root /tmp/.zz-no-login-keyboard.conf /etc/sddm.conf.d/zz-no-login-keyboard.conf
```

## 重启后的两处更正

- 助手之前说，重启会中断一个 Python 写的 API 服务和两个 Java 服务，它们不会自己恢复。重启之后发现 API 的端口已经在监听，查进程所属的 cgroup（控制组）才知道，这个 API 和其中一个 Java 服务是由 cronie 的 `@reboot` 任务在开机时拉起来的，不需要手动重启。崩溃前在跑的另外两个 Java 进程（15:41 和 16:26 启动的）重启后没有再出现。
- 新内核下蓝牙适配器初始化时报了 19 条错误（Realtek USB 适配器命令超时、反复复位），旧内核 6.18.55 那次启动的前两分钟里是 0 条。前两次超时之后驱动复位了 USB 设备，第三次加载固件成功，适配器目前在线。

## 现在的状态和之后要注意的

X11 桌面已经恢复，机器跑在新内核上，NVIDIA 内核模块和用户态驱动版本一致。整理这篇文章时（当天 18:20）我又核对了一遍：`kwin`、`kwin-x11`、`plasma-workspace`、`plasma-x11-session` 都是 6.7.5-3，装着 6.7.5 的包有 52 个，`pacman-conf IgnorePkg` 也是 52 项，当前会话类型是 x11。

之后要注意的几件事：

- 不要在 pamac 里勾选那些“已忽略的更新”（当天是 49 个，补上漏掉的 4 个包之后是 53 个），升上去 X11 就没了。
- 现在的 `kwin_x11` 只和 Qt 6.12 匹配。Qt 再升一个版本（比如 6.13），很可能重演这次的问题；哪次更新后又黑屏，先往这里查。
- KDE 的计划是 2027 年初结束 Plasma 的 X11 会话，长期来看还是要迁到 Wayland，或者换一个仍然支持 X11 的桌面环境。
- 这台是 Manjaro，现在装着 4 个 Arch 构建的包（签名验证过）。它们不在 pacman 缓存里（当时放在 `/tmp`，重启后清掉了），以后要重装得重新从归档下载。

## 经验总结

- **更新了内核和 NVIDIA 驱动之后要尽快重启。** 只要机器还跑在旧内核上，X 一旦退出就起不来，内核日志里的 `NVRM: API mismatch` 就是这个意思。这也算是同一类问题的第三种样子：[模块包被当成孤立包删掉](./2026-08-11-manjaro-nvidia-black-screen.md)、[模块目录和运行中的内核对不上](./2026-10-01-manjaro-install-on-an-optimus-laptop.md)，以及这次的内核模块和用户态驱动版本不一致。
- **重启之前把重启后会变成什么样查清楚。** 这次如果直接重启，进来的就是 Wayland。提前发现 X11 会话被删，才有后面这一段。
- **没有 sshpass 也能带密码登录。** `SSH_ASKPASS` 加 `SSH_ASKPASS_REQUIRE=force` 就够了；远程脚本用 heredoc 传给 `bash -s`，比把命令内联在一长串引号里可靠得多。
- **没法在真机上验证时，先用 Xvfb 做冒烟测试。** 一个虚拟显示加一个临时 HOME 目录，就能在重启前发现 `kwin_x11` 和 Qt 6.12 不兼容。
- **固定旧版本时，检查的范围要包括依赖它的包。** 被固定的包自己完好，不代表依赖它们的包没事；按版本号生成名单时，还要先去掉 `1:` 这种前缀。这台机器第一次就漏了 4 个包，重启之后才发现，见最后一节。
- **旧版本软件不兼容新 Qt 时，去 Arch 回滚归档找 `pkgrel` 更高的重新打包版本。** 把它进归档的日期和 Qt 的发布日期放在一起看，就知道是不是针对新 Qt 编译的。
- **验证签名时给 gpg 加 `LC_ALL=C`**，否则中文 locale 下的提示会被英文关键字漏掉。
- **`sudo -S` 的标准输入只能给密码。** 同一条命令里不要再接 heredoc，sudo 会把 heredoc 的第一行当成密码。
- **让 AI 助手远程操作时，有几条约束很值。** 这次它做到了：改系统之前只做只读诊断；重启会中断哪些服务，它先列出来让我决定，得到同意之后才执行；能在重启前验证的先验证；说错了的地方（服务会不会自己恢复）后面明确更正。我这边有效的做法是在它给出结论时及时插话，X11 要保留这件事，就是在重启前提出来的。

## 后续（同一天）：在另一台机器上提前预防

当天晚上，我的另一台机器（一台华硕笔记本，AMD 核显，同样是 Plasma X11 6.7.5、Qt 6.11.2）也弹出了同一批更新：610 个包，同样会把 Qt 升到 6.12、把 49 个 Plasma 包升到 6.8.2。这次可以在更新之前处理，不用降级，顺序是：先固定 Plasma，再更新，更新把 Qt 升到 6.12 之后马上装上重新编译的 `6.7.5-3`，最后校验，中间不注销也不重启。

和第一台不同的是，助手在这台机器上没有 sudo 权限，得由我来执行。它把这四步写成了一个脚本 `plasma-x11-safe-update`，由我运行。过程里有三处值得记下：

- 试运行查出一个 bug：版本比较的写法在这个 pacman 版本里不受支持，不修的话，更新做完后脚本会误判“Qt 太旧”，不装重新编译的包就退出。运行前还用 pacman 的只打印模式预演了一遍：带上固定配置后，572 个目标能完整解析，没有冲突，52 个固定包一个都不在其中。
- 第一次运行在下载阶段失败：经 Clash 代理的连接传到一半被断开，没有改动任何包。对比测速之后改走国内镜像直连（中科大 16.8 MB/s、清华 10.1 MB/s，而配置里的法国镜像经代理只有 0.6 MB/s），第二次不到一分半就下完了 2.35 GB。
- 第二次运行所有步骤都成功，但脚本最后一行（提示重启的那句）有一处写法错误，bash 报错退出，所以系统里这个后台任务显示为失败。错误在事后改掉了。

更新后的结果：pacman 日志里 565 个升级、11 个新装、0 个移除、0 条错误；Plasma 仍是 6.7.5（52 个包，没有任何 6.8；这两个数按旧规则统计，见最后一节），4 个 KWin 相关的包是 `6.7.5-3`；`libkwin-x11.so.6` 的未解析符号为 0，Xvfb 上的启动测试通过；待更新列表里只剩 49 个被忽略的包。截至那份记录结束，这台机器还没有重启（新内核 6.18.63-3 已装好，运行的仍是 6.18.55），重启后的情况没有记录。

回头看，脚本本身不是必须的：保护 X11 的是 `/etc/pacman.conf` 里的固定和那 4 个重新编译的包，固定生效之后，普通的 `pacman -Syu` 就会跳过它们。脚本的价值在于把顺序不能错的几步串起来交给别人执行，以及更新之后自动检查 `kwin_x11` 还能不能加载。当时写的检查是这一行，结果应为 0。它只看 `kwin_x11`，后来在第一台机器上发现光有它不够，更完整的检查见下一节：

```sh
ldd -r /usr/lib/libkwin-x11.so.6 | grep -c "undefined symbol"
```

另外两点：这台机器没有配置 Timeshift，更新前没有快照；镜像列表里的 93 个镜像全在境外，这是它平时更新慢的原因。

## 后续二：固定漏掉了 4 个包

重启之后，第一台机器的桌面上弹出两个报错：打印管理器和蓝牙的小程序没有加载出来。重启后登录时（17:47:33）的日志里有两条记录，一条是打印管理器的，一条是蓝牙的，两者只有小程序的名字不同，这里留打印管理器这条：

```text
2026-11-24T17:47:33+08:00 njcm-pc plasmashell[8427]: error when loading applet "org.kde.plasma.printmanager" QList("加载小程序出错：软件包 org.kde.plasma.printmanager 不存在。", "无法从 /usr/lib/qt6/plugins/plasma/applets/org.kde.plasma.printmanager.so 加载插件：无法加载库 /usr/lib/qt6/plugins/plasma/applets/org.kde.plasma.printmanager.so：libPlasma.so.8: 无法打开共享目标文件: 没有那个文件或目录")
```

打印管理器的小程序属于 `print-manager`，蓝牙的属于 `bluedevil`。它们不在忽略列表里，16:51 开始的那次更新已经把它们升到了 6.8.2，而 6.8.2 的程序要找的是 `libPlasma.so.8`，被固定的 `libplasma` 6.7.5 提供的是 `libPlasma.so.7`：

```text
[2026-11-24T16:51:48+0800] [ALPM] upgraded bluedevil (1:6.7.5-1 -> 1:6.8.2-1)
[2026-11-24T16:52:14+0800] [ALPM] upgraded print-manager (1:6.7.5-1 -> 1:6.8.2-1)
```

问题出在生成名单的那条命令上。它按“版本号以 6.7.5 开头”取包名，而这两个包的版本写的是 `1:6.7.5-1`，前面多了一个数字加冒号。这叫 epoch（纪元），上游把版本号改小的时候，靠它让新包仍然排在旧包之后。带着这个前缀，包名就没有被匹配上。

同样漏掉的还有 `spectacle` 和 `fcitx5-configtool`。前者也是 `1:6.7.5-1`，一启动就报未解析的符号，随即退出；后者的版本号是 5.1.16，本来就不在这条规则的范围内，它的 Plasma 主题生成工具要的也是 `libPlasma.so.8`。`kwin_x11` 自身没有受影响，所以桌面能正常登录，坏的只是这几个功能。

重启前的两轮静态检查都查不到它们：那轮 `ldd -r` 只跑了 52 个固定包自己的文件，这些包彼此是配套的；`checkupdates` 也不再列出这 4 个包，它们已经被当成普通的包升级了。其实提示是有的：两次冒烟测试里的 `plasmashell` 都把蓝牙小程序的加载失败写进了日志（17:19:15 和 17:40:02 各 18 条，英文报错），但我当时只核对了进程是否存活和 `kwin_x11` 的日志，没有翻 `plasmashell` 的输出，就这样错过了。

处理分两步。先从缓存把 4 个包降回去：

```text
[2026-11-24T20:36:47+0800] [PACMAN] Running 'pacman -U --noconfirm -- /var/cache/pacman/pkg/bluedevil-1:6.7.5-1-x86_64.pkg.tar.zst /var/cache/pacman/pkg/print-manager-1:6.7.5-1-x86_64.pkg.tar.zst /var/cache/pacman/pkg/spectacle-1:6.7.5-1-x86_64.pkg.tar.zst /var/cache/pacman/pkg/fcitx5-configtool-5.1.16-2-x86_64.pkg.tar.zst'
[2026-11-24T20:36:47+0800] [ALPM] downgraded bluedevil (1:6.8.2-1 -> 1:6.7.5-1)
[2026-11-24T20:36:47+0800] [ALPM] downgraded print-manager (1:6.8.2-1 -> 1:6.7.5-1)
[2026-11-24T20:36:47+0800] [ALPM] downgraded spectacle (1:6.8.2-1 -> 1:6.7.5-1)
[2026-11-24T20:36:47+0800] [ALPM] downgraded fcitx5-configtool (5.1.16-3 -> 5.1.16-2)
```

再把 4 个包名加进忽略列表。这一步拖到了第二天（2026-11-25 18:13），在 `# --- end of Plasma X11 pin ---` 的前面加了一行：

```ini
IgnorePkg = bluedevil print-manager spectacle fcitx5-configtool
```

现在忽略列表是 56 项，`pamac checkupdates` 显示 53 个被忽略的更新，多出来的 4 个就是它们。之后桌面外壳重新启动过，日志里不再有加载失败的记录。

这件事有三条教训。

一是**按版本号取包名时，要先去掉 `1:` 这种前缀**。改过的命令是下面这条，在这台机器上取到 55 个包，原来那条只取到 52 个。像 `fcitx5-configtool` 这样版本号完全不同的包，不在任何版本规则的范围里，第二条教训里的检查对它也无效，这次是出了问题之后才查到的。

```sh
pacman -Q | awk '{v=$2; sub(/^[0-9]+:/, "", v)} v ~ /^6\.7\.5/ {print $1}' | sort
```

二是**检查的范围要包括依赖被固定包的那些包**。被固定的包自己完好，不代表依赖它们的包没事。更新之后用下面两行，把依赖被固定包、自己没被固定的包找出来，用 `ldd -r` 查一遍缺库和未解析的符号：

```sh
pacman-conf IgnorePkg | xargs -r -n1 pactree -r -u | sort -u | grep -v -x -F -f <(pacman-conf IgnorePkg) > /var/tmp/pinned-others.txt
xargs -a /var/tmp/pinned-others.txt -r pacman -Qlq -- | grep -v '/$' | tr '\n' '\0' | xargs -0 -P8 -n1 bash -c '[ -f "$1" ] && head -c4 "$1" | grep -q -a -F "$(printf "\177ELF")" && ldd -r "$1" 2>&1 | grep -E "not found|undefined symbol" | sed "s|^|$1 :: |"; true' _
```

在这台机器上它 3 秒跑完，查了 9 个包里的 74 个文件，输出两行，都是 `kio-extras` 的缩略图插件缺 `libappimage`。那是一个没有安装的可选依赖，和 X11 无关。它也有查不到的时候：只认包信息里声明了的依赖，`fcitx5-configtool` 这种不声明依赖、却用了 Plasma 库的包不在范围内。把范围放大到 11-24 那次更新动过的全部 716 个包也不行：用同样的查法跑一遍是 40348 行输出（缺库 235 行、未解析的符号 40062 行），里面和 Plasma 有关的只有 4 行，全是别的软件的噪音，没法看。

三是**冒烟测试的输出要看全**。蓝牙小程序的加载失败重启前就写进了日志，只看进程存活和 `kwin_x11` 的日志看不出来，`plasmashell` 的输出也要过一眼。

笔记本那台生成名单用的也是同一种规则（版本号以 6.7.5 开头）。那份记录里没有出现 `1:6.8` 这样的版本号，那个“52 个包，没有任何 6.8”的统计也是按同一种规则数的，`1:6.8.2` 这样的版本照样看不出来。照这个规则推断，那台机器上这四个包很可能也升上去了（推测，未验证）；它还没有重启，问题也就还没有暴露，重启之前要先跑上面两行检查。
