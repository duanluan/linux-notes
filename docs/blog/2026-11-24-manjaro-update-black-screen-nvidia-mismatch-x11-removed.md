---
title: Manjaro Black Screen After an Update - NVIDIA Module Version Mismatch, and an X11 Session That Was Gone Before the Reboot
description: A Manjaro desktop running Plasma X11 went black during a pamac update and I had an AI assistant fix it over SSH. X could not start because the NVIDIA user-space driver and the kernel module had different versions; before the reboot the assistant also found that the update had removed plasma-x11-session, so Plasma went back to 6.7.5, with 4 packages taken from the Arch rollback archive that were rebuilt for Qt 6.12, and the whole set pinned with IgnorePkg.
date: 2026-11-24
tags:
  - Manjaro
  - NVIDIA
  - KDE
  - X11
  - Linux
sidebar: false
---

# Manjaro Black Screen After an Update - NVIDIA Module Version Mismatch, and an X11 Session That Was Gone Before the Reboot

`2026-11-24` · Manjaro · NVIDIA · KDE · X11

This post records what happened on 2026-11-24, when one of my Manjaro desktops (hostname njcm-pc) went black during a system update. The machine has an Intel iGPU and an RTX 4060, runs the official NVIDIA driver (the nvidia-open kernel module plus nvidia-utils), and has always used the Plasma X11 session; rustdesk, UU Remote, and other tools that depend on X11 run on it as well.

I was on another machine in the same LAN at the time, so I handed the troubleshooting and the repair to an AI assistant (ZCode) and only made the calls at a few key points; the whole thing took about an hour. The post follows the chronology, and every time mentioned comes from the logs on that machine. Passwords in the commands are written as `<password>`.

## The Machine Was Alive; X Just Would Not Start

The assistant first checked that the machine was still up: `ping` worked, so it had not frozen, only the display was black. Its own machine had neither `sshpass` nor `nc`, and njcm-pc had no authorized key for it (`Permission denied (publickey,password)`), so it fell back to OpenSSH's built-in `SSH_ASKPASS` and logged in with a password, without installing anything.

The first step is a tiny script in a private temporary directory that does nothing but print the password:

```sh
D=$(mktemp -d /tmp/.ak.XXXXXX) && chmod 700 "$D"
printf '#!/bin/sh\nprintf %%s "%s"\n' '<password>' > "$D/ap" && chmod 700 "$D/ap"
```

The second is a wrapper script `r` that every later remote operation goes through (the directory `mktemp` handed out that day was `/tmp/.ak.uhXSGu`):

```sh
#!/bin/sh
# usage: r <remote command>   or   r bash -s <<'EOF' ... EOF
SSH_ASKPASS=/tmp/.ak.uhXSGu/ap SSH_ASKPASS_REQUIRE=force DISPLAY=:0 exec ssh \
  -o ConnectTimeout=10 -o StrictHostKeyChecking=yes \
  -o PreferredAuthentications=password -o PubkeyAuthentication=no \
  njcm@192.168.101.224 "$@"
```

`SSH_ASKPASS_REQUIRE=force` needs OpenSSH 8.4 or newer (this machine has 10.6p1); it tells ssh not to read the password from the terminal but to run the program named by `SSH_ASKPASS` instead. The password is printed by the shell's built-in `printf`, so it never shows up in the process list.

There was a small stumble on the way. The first attempt inlined the remote command inside a long chain of quotes and failed with `zsh:1: unmatched "`. Passing the remote script to `bash -s` on the far side through a heredoc (`r bash -s <<'EOF' ... EOF`) removed the quoting problem.

The first batch of information after logging in showed that the system itself was fine:

```text
PWD_AUTH_OK
njcm-pc
 17:00:19 up 18 days, 19:56,  1 user,  load average: 3.71, 4.39, 4.23
PRETTY_NAME="Manjaro Linux"
--- kernel: 6.18.55-1-MANJARO
```

The machine had been up for 18 days without a reboot, and SDDM was running. Its log had this to say:

```text
Nov 24 16:52:30 njcm-pc sddm[953430]: Display server stopping...
Nov 24 16:52:30 njcm-pc sddm[953430]: Attempt 2 starting the Display server on vt 2 failed
Nov 24 16:52:32 njcm-pc sddm[953430]: Display server starting...
Nov 24 16:52:32 njcm-pc sddm[953430]: Failed to read display number from pipe
Nov 24 16:52:32 njcm-pc sddm[953430]: Display server stopping...
Nov 24 16:52:32 njcm-pc sddm[953430]: Attempt 3 starting the Display server on vt 2 failed
Nov 24 16:52:32 njcm-pc sddm[953430]: Could not start Display server on vt 2
```

In other words, the original X server had already exited by 16:52:30 (the excerpt above starts at the second attempt, so the line for that exit is missing); SDDM tried three times in total (the excerpt shows Attempt 2 and Attempt 3), every attempt failed, and then it gave up, which is why the screen stayed black. The desktop applications went down with it: `coredumpctl list` shows crash dumps from Dolphin, DingTalk, AdsPower, and others, and processes such as WPS ended along with the session.

## The Cause: the NVIDIA Module in the Kernel and the Driver on Disk Had Different Versions

`/var/log/pacman.log` has the timeline of the update:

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

The transaction upgraded 703 packages, installed 13, and removed 1. Three of those changes bear directly on the black screen: the NVIDIA user-space driver `nvidia-utils` went from 615.71.09 to 620.70.06; the kernel package `linux618` went from 6.18.55 to 6.18.63, and the matching `linux618-nvidia-open` module was replaced by one built for the new kernel; and `xorg-server` got a small version bump. The machine, however, was still running the old kernel:

```sh
uname -r
# 6.18.55-1-MANJARO
head -1 /proc/driver/nvidia/version
# NVRM version: NVIDIA UNIX Open Kernel Module for x86_64  615.71.09  Release Build  (root@)
ls /usr/lib/modules/6.18.55-1-MANJARO/extramodules
# ls: cannot access '/usr/lib/modules/6.18.55-1-MANJARO/extramodules': No such file or directory
```

The kernel still had the old 615.71.09 module loaded, the driver on disk was already 620.70.06, and the NVIDIA module files for the running kernel were gone as well. The kernel log and the Xorg log say it plainly:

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

X could not have started: the new X driver tries to initialize the NVIDIA kernel module and finds a different version inside the kernel. As for why X exited at exactly that moment, the journal excerpt that was retrieved at the time shows no direct cause (it starts at 16:52:33, so the seconds around the exit were never fetched); going by the timing, it was right after `nvidia-utils` and `xorg-server` were replaced (an inference, not verified).

The only fix is a reboot, so that the new kernel and the new driver are loaded together. Without one, there are no module files left on the running kernel that pair with 620.70.06.

## Before the Reboot: Make Sure the Update Completed

Rebooting a machine halfway through an update is risky, so before recommending a reboot the assistant ran a few read-only checks.

The last line of `pacman.log` was `Generating EFI bundles....` with nothing after it, which makes the update look unfinished. It turned out to be complete: `transaction completed` (16:52:18) is written before the output of the hooks; the previous transaction (10-31) ended with the same hook; and there was no pacman process and no leftover `/var/lib/pacman/db.lck`, the lock file that an interrupted pacman normally leaves behind.

```sh
pgrep -a pacman; ls -la /var/lib/pacman/db.lck
grep "2026-11-24" /var/log/pacman.log | grep -E "starting|transaction|error|错误|warning|警告"
```

Whether the new kernel could boot was checked item by item as well:

- `/boot/vmlinuz-6.18-x86_64`, `/boot/initramfs-6.18-x86_64.img`, and `/boot/grub/grub.cfg` were all timestamped 16:52, so they came from this update.
- The `extramodules` directory of each of the three installed kernels (6.12, 6.18, 6.6) contains the `nvidia`, `nvidia-drm`, `nvidia-modeset`, and `nvidia-uvm` modules.
- Secure Boot is off.
- The log has 6 DKMS errors (`ashmem_xdroid` and `asg_xdroid` missing kernel headers), which have nothing to do with the display.

One more thing worth knowing: the timeshift auto-snapshot on this machine is skipped (`skipRsyncAutosnap` is set to TRUE) and `/timeshift/snapshots` does not exist, so there was no pre-update snapshot to roll back to.

A reboot interrupts whatever is running, so the assistant also checked what would come back on its own: all 7 Docker containers use the `unless-stopped` restart policy, and system services such as rustdesk and uuremote are enabled. It then laid out the findings and the consequences and left the decision to me instead of rebooting on its own.

## A Second Problem: the Update Had Removed the Plasma X11 Session

That is also when the assistant's pre-reboot notes included one line: the update had removed `plasma-x11-session`, so after the reboot only the Wayland session would be left. It is the first line of the transaction in `pacman.log`:

```text
[2026-11-24T16:51:40+0800] [ALPM] removed plasma-x11-session (6.7.5-1)
```

It was removed because `plasma-workspace` 6.8.2 declares a conflict with it:

```sh
LANG=C pacman -Qi plasma-workspace | grep -E "^(Conflicts With|Replaces|Provides)"
# Conflicts With  : plasma-wayland-session  plasma-x11-session
```

And the 6.8.2 packages no longer contain the programs the X11 session needs: `kwin` only has `kwin_wayland`, `plasma-workspace` only has `startplasma-wayland`, the `/usr/share/xsessions` directory is gone, and the only session left is `/usr/share/wayland-sessions/plasma.desktop`.

This is not Manjaro's decision. KDE developer Nate Graham wrote in his [2025 year in review](https://pointieststick.com/2025/12/28/highlights-from-2025/) that KDE has announced a formal end to the Plasma X11 session in early 2027, and the [ArchWiki KDE page](https://wiki.archlinux.org/title/KDE) says the X11 session is gone and Plasma 6.8 is Wayland only.

I had been using the Plasma X11 session all along (`~/.local/share/sddm/xorg-session.log` contains `startkde: Starting up...`), and the machine runs tools that depend on X11, so when I saw that note I interrupted the assistant and asked for X11 to be restored. I had just picked the option to reboot remotely right away; I then quoted that sentence and commented that X11 should be restored because I still wanted to use it, and followed up by saying that X11 being there after the reboot was all I needed.

## First Plan: Downgrade Plasma Back to 6.7.5 from the Local Cache

There were not many ways to have X11 after the reboot. Putting the X11 session back on 6.8.2 was impossible, since the `kwin_x11` binary was no longer in the packages; a full rollback had no snapshot to work from; switching to a desktop environment that still supports X11 was another route, but it would mean replacing the whole desktop. The assistant chose the option closest to a restore: downgrade the Plasma set to 6.7.5 and keep the rest of the update, including the kernel and the NVIDIA driver.

This worked because the local pacman cache still had the whole 6.7.5 set:

```sh
ls /var/cache/pacman/pkg/ | grep -E -- '-6\.7\.5-'
```

All 49 Plasma packages that had been installed at 6.8.2 had a 6.7.5 counterpart in the cache; `kwin-x11` and `kgamma` were still at 6.7.5 and had merely become foreign packages that the repositories no longer carry; and the removed `plasma-x11-session` was in the cache too, at 6.7.5-1. Dependencies were checked first: the dependencies declared by the 52 packages were handed to `pacman -T`, and none was unsatisfied:

```sh
C=/var/cache/pacman/pkg
: > /tmp/.dep67.txt
for f in $(ls $C | grep -E -- '-6\.7\.5-[0-9]+-.*\.pkg\.tar\.zst$'); do
  bsdtar -xOf $C/$f .PKGINFO | grep -E '^depend = ' | sed 's/^depend = //' >> /tmp/.dep67.txt
done
pacman -T $(sort -u /tmp/.dep67.txt | tr '\n' ' ')   # no output means everything is satisfied
```

Then the downgrade from the cache, skipping `kgamma` and `kwin-x11`, which were already at 6.7.5:

```sh
C=/var/cache/pacman/pkg
files=$(ls $C | grep -E -- '-6\.7\.5-[0-9]+-.*(x86_64|any)\.pkg\.tar\.zst$' \
        | grep -v -E '^(kgamma|kwin-x11)-' | sed "s#^#$C/#" | tr '\n' ' ')
printf '%s\n' '<password>' | sudo -S -p '' pacman -U --noconfirm -- $files
```

That was 50 package files in total: 49 downgrades and 1 reinstall of `plasma-x11-session`. pacman exited with code 0 and no errors, and `/usr/bin/startplasma-x11` and `/usr/share/xsessions/plasmax11.desktop` were back (`/usr/bin/kwin_x11` was there all along, because the `kwin-x11` package was never removed).

## Smoke Test: Downgrading Plasma Alone Was Not Enough

A reboot was still not the next step. Qt (6.12) and KDE Frameworks (6.31) were now newer than what Plasma 6.7.5 had been built against, and before the reboot there was no way to run X on the NVIDIA card for real. The assistant ran a smoke test (start the programs and see whether they die right away): it opened a virtual display with Xvfb, added a temporary HOME directory and a private D-Bus session, and started `kwin_x11` and `plasmashell` on their own. That touches none of my existing settings and does not launch the programs I normally autostart.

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
# cleanup: stop the processes whose HOME is the temporary directory, stop Xvfb, remove the directory
for p in $(pgrep -u njcm); do
  tr '\0' '\n' < /proc/$p/environ 2>/dev/null | grep -q "^HOME=$T$" && kill $p 2>/dev/null
done
kill $XV 2>/dev/null; sleep 1; rm -rf "$T"
```

`plasmashell` survived; `kwin_x11` exited as soon as it started:

```text
kwin_x11 alive after ~28s:      NO
plasmashell alive after ~22s:   YES
_NET_SUPPORTING_WM_CHECK:  not found.
org.kde.KWin           (false,)
org.kde.plasmashell    (true,)

kwin_x11: symbol lookup error: /usr/lib/libkwin-x11.so.6: undefined symbol: _ZN22QWindowSystemInterface36handleTabletEnterLeaveProximityEventE...
```

`ldd -r` lists the symbols that cannot be resolved against the installed libraries, and `c++filt` turns the mangled names into readable ones:

```sh
ldd -r /usr/lib/libkwin-x11.so.6 2>&1 | grep -i undefined | c++filt
```

What was missing were two private Qt interfaces, `QWindowSystemInterface::handleTabletEnterLeaveProximityEvent` and `handleTabletEvent`. The cached `kwin-x11` was built on 2026-09-09 against Qt 6.11, and the functions it refers to differ from the ones Qt 6.12 exports in the type of one parameter:

```text
# what the cached kwin-x11 6.7.5-1 refers to
...handleTabletEnterLeaveProximityEvent(QWindow*, QPointingDevice const*, bool, QPointF const&, QPointF const&, QFlags<Qt::MouseButton>, double, double, double, double, int, QFlags<Qt::KeyboardModifier>)
# what Qt 6.12 exports
...handleTabletEnterLeaveProximityEvent(QWindow*, QPointingDevice const*, bool, QPointF const&, QPointF const&, QFlags<Qt::MouseButton>, double, double, double, double, double, QFlags<Qt::KeyboardModifier>)
```

The second-to-last parameter changed from `int` to `double`, so the compiled symbol names differ and the dynamic linker cannot find them. `libkwin.so.6` and the `kwin_wayland` executable have the same two, so going by that check, even the Wayland session's `kwin_wayland` would have failed to load for the same reason (only the symbols were checked; it was never actually started).

So downgrading Plasma alone was not enough: Plasma 6.7.5's KWin needs a build made against Qt 6.12. It was a good thing this came out before the reboot.

## Finding a Plasma 6.7.5 Rebuilt Against Qt 6.12

The remaining directions were all unattractive: downgrading Qt to 6.11 as well would drag Frameworks and every KDE application down with it, close to a full rollback; rebuilding kwin from source is heavy work; and apart from the missing snapshot, a full rollback was short 15 old package versions in the cache. At that point a web search offered a lead: the Arch repositories had carried 6.7.5 builds with a higher `pkgrel` (the package revision number).

A look at the Arch rollback archive (archive.archlinux.org) showed dates that line up exactly:

- `qt6-base 6.12.0-1`: 2026-10-01 18:25
- `kwin 6.7.5-3`: 2026-10-01 18:45
- `kwin-x11 6.7.5-3`: 2026-10-01 18:46
- `plasma-workspace 6.7.5-3`: 2026-10-01 20:56
- `plasma-x11-session 6.7.5-3`: 2026-10-01 20:57

Twenty minutes after Qt 6.12.0 entered the repositories, `kwin` and `kwin-x11` were rebuilt, and `plasma-workspace` and `plasma-x11-session` followed that evening, which means they were built against Qt 6.12. Packages such as `libplasma` and `plasma-desktop` only have `-1` builds in the archive and were never redone. My machine had been sitting on the September `-1` builds all along (`pacman.log` says `kwin (6.7.5-1 -> 6.8.2-2)`) and jumped straight to 6.8.2.

There was a small detour while reading the archive. The archive lists one file per line, and the first two parsing rules were written against the layout of an HTML table, so they matched nothing, which does not mean the archive had nothing. Printing one raw line to see the real format and rewriting the rule produced the result:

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

## Download, Verify, Install

The plan was set: download `kwin`, `kwin-x11`, `plasma-workspace`, and `plasma-x11-session` at `6.7.5-3` from the archive together with their signature files, install them over the cached versions, and leave everything else as it was.

njcm-pc could only reach the archive at about 30 KB/s. With a 170-second limit per file, `kwin` (11 MB) had only reached 4.3 MB when the limit hit. I allowed the download to go through the Clash proxy. There was no proxy running on njcm-pc; the proxy was on the machine I was working at (mihomo-party, 127.0.0.1:7897), so the packages were downloaded into a fresh temporary directory on that machine, verified, and then copied over with `scp`:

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

# 1. integrity
for f in "$D"/*.pkg.tar.zst; do
  zstd -tq "$f" && bsdtar -tf "$f" >/dev/null 2>&1 && echo "OK  $(basename "$f")"
done

# 2. does the new kwin-x11 refer to the Qt 6.12 signatures?
mkdir -p "$D/x"
bsdtar -xf "$D/kwin-x11-6.7.5-3-x86_64.pkg.tar.zst" -C "$D/x" usr/lib/libkwin-x11.so.6.7.5
nm -D --undefined-only "$D/x/usr/lib/libkwin-x11.so.6.7.5" | awk '{print $2}' | c++filt | grep handleTablet
```

In the `nm` output the second-to-last parameter of both functions is `double`, matching what Qt 6.12 exports. There is one more trap here: `usr/lib/libkwin-x11.so.6` inside the package is only a symlink, and the real file is `libkwin-x11.so.6.7.5`; the latter has to be extracted for the check.

Verifying the signatures hit two more traps, both worth writing down:

- gpg's messages follow the locale. My shell uses a Chinese locale, so filtering gpg's output with English keywords such as `Good signature` matched nothing and made it look as if there were no result. Only after adding `LC_ALL=C` did the real result show up.
- The real result was `gpgv: Can't check signature: No public key`: neither `archlinux.gpg` on my machine nor the one on njcm-pc (`archlinux-keyring 20260909-1`) contains the signer's public key. After the packages were copied to njcm-pc, they were verified against pacman's own keyring instead, and that check passed:

```sh
# on njcm-pc
sudo pacman-key --verify kwin-6.7.5-3-x86_64.pkg.tar.zst.sig kwin-6.7.5-3-x86_64.pkg.tar.zst
# gpg: Good signature from "Antonio Rojas <arojas@archlinux.org>" [full]
```

All four packages are signed by Antonio Rojas, Arch's KDE maintainer. `sha256sum` was computed on both sides before and after the transfer and matched; the 220 dependencies of the four packages were checked with `pacman -T` and none was missing. Then the install, followed immediately by the smoke test again:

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

This time `kwin_x11` survived and registered itself as the window manager on the virtual display, it owned the D-Bus name `org.kde.KWin`, and its own log had no errors at all.

## Pin the Packages So the Next Update Does Not Take X11 Away Again

At this point the X11 session was back, but one more update would send these 49 packages back to 6.8.2, and `plasma-x11-session` would be removed again because of the conflict. That was exactly what `checkupdates` listed at the time. So an `IgnorePkg` list was added to `/etc/pacman.conf`. Back it up first, then insert the block below after the `#IgnorePkg   =` line (line 26 on this machine):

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

The package names do not have to be copied by hand; take them from the installed packages:

```sh
pacman -Q | awk '$2 ~ /^6\.7\.5/ {print $1}' | sort
```

This command later turned out to miss 4 packages; the reason and the corrected form are in the last section.

Three checks after the edit:

```sh
pacman-conf IgnorePkg | wc -l     # 52
checkupdates                       # no output means nothing is waiting to be upgraded
pamac checkupdates                 # Your system is up to date.  plus  49 ignored updates:
```

I normally update through the pamac tray icon, so it was worth confirming that pamac honors the same ignore list: `pamac checkupdates` reports `Your system is up to date.` plus 49 ignored updates. In the graphical interface those packages should be shown as ignored and not selected by default; that part was not checked, since the interface was never opened. Also, `plasma-x11-session`, `kwin-x11`, and `kgamma` are all marked as explicitly installed, so an orphan cleanup will not remove them. Last time an unchecked orphan cleanup deleted the NVIDIA module; see [the earlier post](./2026-08-11-manjaro-nvidia-black-screen.md).

One more static check ran before the reboot: `ldd -r` over every ELF file in the 52 packages, looking for any remaining unresolved symbols:

```sh
pkgs=$(pacman -Q | awk '$2 ~ /^6\.7\.5/ {print $1}')
while IFS= read -r f; do
  [ -f "$f" ] && [ -s "$f" ] || continue
  head -c4 "$f" | grep -q "^.ELF" || continue
  ldd -r "$f" 2>&1 | grep "undefined symbol" | sed "s#^#$f :: #"
done < <(pacman -Qlq $pkgs)
```

Out of 732 files, 4 reported unresolved symbols, and each one turned out to be an optional library that is not installed: `krunner-plugininstaller` lacks PackageKit-Qt6, `kimpanel-ibus-panel` lacks libibus, `kimpanel-scim-panel` lacks scim, and `plasma-geolocation-gps.so` lacks libgps. None of the core desktop components had any. The NVIDIA modules for the new kernel were checked as well: all four are at 620.70.06, and their `vermagic` (the kernel version tag) matches 6.18.63-3-MANJARO.

## The Reboot, and the State After It

With everything in place, the reboot. The assistant recorded the current boot id (a unique ID for each boot), ran `systemctl reboot`, and then tried SSH every 6 seconds in the background until the boot id changed.

The state after the reboot was right: kernel 6.18.63-3-MANJARO, NVIDIA kernel module and user-space driver both at 620.70.06, a Plasma (X11) session after login with `startplasma-x11`, `kwin_x11 --replace`, and `plasmashell --no-respawn` running, no failed system services, and all 7 Docker containers back up.

But two odd things happened in front of the machine: the screen sat on the motherboard logo for a long time and then rebooted itself once before reaching the login page, and the login page had a huge on-screen keyboard that could not be closed, so I typed my password blind.

## After the Reboot, Part One: Stuck on the Motherboard Logo

`systemd-analyze` shows that the boot which succeeded took only 29 seconds by itself:

```text
Startup finished in 10.118s (firmware) + 7.632s (loader) + 1.834s (kernel) + 9.237s (userspace) = 28.822s
```

In `journalctl --list-boots`, the last entry of the previous boot is at 17:44:45 and the first entry of this one at 17:46:39; working backwards from the numbers above, the firmware phase of the successful boot started at about 17:46:19. In other words, about 94 seconds passed between the end of the shutdown and the start of this boot with nothing at all in the system log. The log has no record of a second kernel boot, and `/var/lib/systemd/pstore` has no crash dump. All this shows is that nothing was recorded during that time: either the machine had not reached the operating system yet, or it had but stopped before it could write anything to the log. Since the screen stayed on the motherboard logo, the first is more likely, and the most likely explanation is that the motherboard ran its own POST or memory training again (an inference; no log can confirm it). If it happens on every boot from now on, the memory-related BIOS settings are the place to look.

## After the Reboot, Part Two: the Huge On-Screen Keyboard on the Login Page

The keyboard comes from `InputMethod=qtvirtualkeyboard` in `/etc/sddm.conf.d/virtualkeyboard.conf`. That file belongs to `manjaro-kde-settings` (version 1:20240501-2); it is Manjaro's default and this update did not change it. Why it turned out oversized and impossible to close was never settled: once the login screen is gone it cannot be reproduced, and the most likely reason is that Qt was upgraded to 6.12 on the same day.

The fix was an override file with higher priority, leaving the file shipped by the Manjaro package untouched so that a package upgrade cannot set it back. SDDM reads the files in `/etc/sddm.conf.d/` in file name order, and a file read later overrides one read earlier, which is why the name starts with `zz-`:

```ini
# /etc/sddm.conf.d/zz-no-login-keyboard.conf
[General]
InputMethod=
```

It takes effect the next time the login screen starts, and deleting the file brings the keyboard back. As of this writing it has not been through another reboot, so the actual result has to wait for the next boot.

The first attempt to write it failed, and that deserves a line of its own. The command was `printf '<password>' | sudo -S tee file <<'CONF'`: the heredoc took over sudo's standard input, so sudo read the first line of the config as the password, gave up after three wrong attempts, and wrote nothing. Writing the content to a temporary file first and copying it over worked:

```sh
sudo install -m 644 -o root -g root /tmp/.zz-no-login-keyboard.conf /etc/sddm.conf.d/zz-no-login-keyboard.conf
```

## Two Corrections After the Reboot

- The assistant had said earlier that the reboot would interrupt a Python API service and two Java services and that they would not come back on their own. After the reboot the API's port was listening again; a look at the processes' cgroup showed that the API and one of the Java services are started at boot by a cronie `@reboot` job, so no manual restart is needed. The other two Java processes that had been running before the crash (started at 15:41 and 16:26) did not come back.
- Under the new kernel the Bluetooth adapter logged 19 errors during initialization (a Realtek USB adapter with command timeouts and repeated resets); the first two minutes of the old 6.18.55 kernel's boot log have 0. After the first two timeouts the driver reset the USB device, the third attempt loaded the firmware, and the adapter is online.

## Where Things Stand, and What to Watch

The X11 desktop is back, the machine runs the new kernel, and the NVIDIA kernel module and user-space driver have the same version. While putting this post together (18:20 the same day) I checked again: `kwin`, `kwin-x11`, `plasma-workspace`, and `plasma-x11-session` are all at 6.7.5-3, 52 packages are installed at 6.7.5, `pacman-conf IgnorePkg` lists 52 entries, and the current session type is x11.

A few things to keep in mind:

- Do not tick the ignored updates in pamac (49 that day, and, once the 4 missed packages were added, 53); the moment they go in, X11 is gone.
- The current `kwin_x11` only matches Qt 6.12. Another Qt version (6.13, for example) may well bring this problem back; if the screen goes black after some future update, look here first.
- KDE's plan is to end the Plasma X11 session in early 2027, so in the long run the choice is still a move to Wayland or a switch to a desktop environment that still supports X11.
- This is a Manjaro machine and it now has 4 Arch-built packages on it (signatures verified). They are not in the pacman cache (they were in `/tmp` at the time and were cleaned out by the reboot), so a reinstall means downloading them from the archive again.

## Takeaways

- **Reboot soon after a kernel or NVIDIA driver update.** As long as the machine keeps running the old kernel, X cannot come back once it exits, and `NVRM: API mismatch` in the kernel log is exactly that. This is the third face of the same family of problems: [the module package removed as an orphan](./2026-08-11-manjaro-nvidia-black-screen.md), [a module directory that does not match the running kernel](./2026-10-01-manjaro-install-on-an-optimus-laptop.md), and now a kernel module and a user-space driver at different versions.
- **Before a reboot, find out what the machine will look like after it.** Had I rebooted right away, I would have come back to Wayland. Noticing that the X11 session was gone is what made the rest possible.
- **Password login works without sshpass.** `SSH_ASKPASS` plus `SSH_ASKPASS_REQUIRE=force` is enough, and passing the remote script to `bash -s` through a heredoc is far more reliable than inlining commands in a long chain of quotes.
- **When the real hardware cannot be used for testing, smoke-test on Xvfb first.** A virtual display and a temporary HOME directory were enough to catch the `kwin_x11` and Qt 6.12 incompatibility before the reboot.
- **When pinning an old version, check the packages that depend on it as well.** The pinned packages being intact says nothing about the packages that depend on them, and when the list is generated by version number the `1:` prefix has to be stripped first. This machine missed 4 packages the first time and only found out after the reboot; see the last section.
- **When old software will not run on a new Qt, look in the Arch rollback archive for a rebuild with a higher `pkgrel`.** Compare the date it entered the archive with the Qt release date and you know whether it was built against the new Qt.
- **Run gpg with `LC_ALL=C` when verifying signatures**, otherwise messages under a Chinese locale are missed by English keyword filters.
- **The standard input of `sudo -S` is for the password only.** Do not attach a heredoc to the same command; sudo will read the heredoc's first line as the password.
- **A few constraints are well worth imposing on an AI assistant that operates remotely.** This time it followed them: read-only diagnosis before changing anything; for a disruptive step such as a reboot, it laid out the consequences first and only went ahead after I agreed; whatever could be verified before the reboot was verified; and where it had been wrong (whether the services would come back) it said so later. On my side, the useful habit was to speak up as soon as it presented a conclusion; that X11 had to stay was raised right before the reboot.

## Epilogue (the Same Day): Preventing It on a Second Machine

That evening my other machine (an ASUS laptop with an AMD iGPU, also on Plasma X11 6.7.5 and Qt 6.11.2) showed the same batch of updates: 610 packages, again moving Qt to 6.12 and 49 Plasma packages to 6.8.2. This time it could be handled before updating, with no downgrade. The order was: pin Plasma first, then update, install the rebuilt `6.7.5-3` packages as soon as the update had moved Qt to 6.12, and finally verify, without logging out or rebooting in between.

Unlike on the first machine, the assistant had no sudo access here, so I had to run it myself. It wrapped the four steps in a script, `plasma-x11-safe-update`, and I ran that. Three things from the run are worth recording:

- The dry run caught a bug: the version comparison it used is not supported by this pacman version, and left unfixed the script would have decided that Qt was too old after the update and exited without installing the rebuilt packages. Before the real run there was also a rehearsal in pacman's print-only mode: with the pin applied, 572 targets resolved cleanly, with no conflicts, and none of the 52 pinned packages among them.
- The first run failed in the download phase: the connections through the Clash proxy were dropped halfway through, and no package was changed. After a speed comparison the retry went to domestic mirrors directly (USTC at 16.8 MB/s and TUNA at 10.1 MB/s, against 0.6 MB/s for the configured French mirror through the proxy), and the second run fetched 2.35 GB in under a minute and a half.
- The second run completed every step, but the script's last line (the reboot hint) had a syntax mistake, so bash exited with an error and the background unit shows as failed in systemd. The mistake was fixed afterwards.

After the update: pacman's log shows 565 upgrades, 11 new installs, 0 removals, and 0 errors; Plasma is still 6.7.5 (52 packages, no 6.8 anywhere; both counts were made with the old rule, see the last section) and the 4 KWin-related packages are `6.7.5-3`; `libkwin-x11.so.6` has 0 unresolved symbols and the Xvfb startup test passed; the pending list holds only the 49 ignored packages. As of the end of that record the machine had not been rebooted yet (kernel 6.18.63-3 is installed, 6.18.55 is still running), so there is nothing here about the state after the reboot.

Looking back, the script itself was not necessary. What protects X11 is the pin in `/etc/pacman.conf` plus the 4 rebuilt packages, and once the pin is in place an ordinary `pacman -Syu` skips them. What the script added was chaining steps whose order matters so that someone else can run them, and checking after the update that `kwin_x11` still loads. The check it used was this one line, and the result should be 0. It only looks at `kwin_x11`; on the first machine that turned out not to be enough, and the fuller check is in the next section:

```sh
ldd -r /usr/lib/libkwin-x11.so.6 | grep -c "undefined symbol"
```

Two more notes: Timeshift was never configured on that machine, so there was no snapshot before the update; and all 93 mirrors in its mirror list are overseas, which is why its updates are normally slow.

## A Second Epilogue: Four Packages the Pin Missed

After the reboot, two error popups appeared on the desktop of the first machine: the print manager and the Bluetooth applets had not loaded. The records from the login right after the reboot (17:47:33) are two, one for each applet, differing only in the applet name; the print manager one is kept here:

```text
2026-11-24T17:47:33+08:00 njcm-pc plasmashell[8427]: error when loading applet "org.kde.plasma.printmanager" QList("加载小程序出错：软件包 org.kde.plasma.printmanager 不存在。", "无法从 /usr/lib/qt6/plugins/plasma/applets/org.kde.plasma.printmanager.so 加载插件：无法加载库 /usr/lib/qt6/plugins/plasma/applets/org.kde.plasma.printmanager.so：libPlasma.so.8: 无法打开共享目标文件: 没有那个文件或目录")
```

The print manager applet belongs to `print-manager`, and the Bluetooth one to `bluedevil`. Neither was on the ignore list, the update that started at 16:51 had already moved them to 6.8.2, and the 6.8.2 builds look for `libPlasma.so.8`, while the pinned `libplasma` 6.7.5 provides `libPlasma.so.7`:

```text
[2026-11-24T16:51:48+0800] [ALPM] upgraded bluedevil (1:6.7.5-1 -> 1:6.8.2-1)
[2026-11-24T16:52:14+0800] [ALPM] upgraded print-manager (1:6.7.5-1 -> 1:6.8.2-1)
```

The cause was the command that generated the list. It picked the packages whose version starts with 6.7.5, and these two have their version written as `1:6.7.5-1`, with a number and a colon in front. That is the epoch, which is what makes a newer package still sort after an older one when upstream changes to a smaller version number. With the prefix in the way, the names did not match.

`spectacle` and `fcitx5-configtool` were missed the same way. The first is also `1:6.7.5-1` and exits as soon as it starts, on an unresolved symbol. The second is versioned 5.1.16, so the rule never applied to it, and its Plasma theme generator wants `libPlasma.so.8` as well. `kwin_x11` itself was not affected, so the desktop logged in normally and only these functions were broken.

Neither of the two static checks made before the reboot could have found them: the `ldd -r` round only covered the files of the 52 pinned packages, which match each other, and `checkupdates` no longer listed these 4 packages, since they had simply been upgraded like any other package. The warning was there to be seen, though: the `plasmashell` of both smoke tests wrote the Bluetooth applet's failure to load into the log (18 entries each at 17:19:15 and 17:40:02, in English), but at the time I only checked whether the processes stayed alive and read `kwin_x11`'s log, never `plasmashell`'s output, so it went unnoticed.

The fix had two steps. First, downgrade the 4 packages from the cache:

```text
[2026-11-24T20:36:47+0800] [PACMAN] Running 'pacman -U --noconfirm -- /var/cache/pacman/pkg/bluedevil-1:6.7.5-1-x86_64.pkg.tar.zst /var/cache/pacman/pkg/print-manager-1:6.7.5-1-x86_64.pkg.tar.zst /var/cache/pacman/pkg/spectacle-1:6.7.5-1-x86_64.pkg.tar.zst /var/cache/pacman/pkg/fcitx5-configtool-5.1.16-2-x86_64.pkg.tar.zst'
[2026-11-24T20:36:47+0800] [ALPM] downgraded bluedevil (1:6.8.2-1 -> 1:6.7.5-1)
[2026-11-24T20:36:47+0800] [ALPM] downgraded print-manager (1:6.8.2-1 -> 1:6.7.5-1)
[2026-11-24T20:36:47+0800] [ALPM] downgraded spectacle (1:6.8.2-1 -> 1:6.7.5-1)
[2026-11-24T20:36:47+0800] [ALPM] downgraded fcitx5-configtool (5.1.16-3 -> 5.1.16-2)
```

Then add the 4 names to the ignore list. That step waited until the next day (2026-11-25 18:13) and is one line placed before `# --- end of Plasma X11 pin ---`:

```ini
IgnorePkg = bluedevil print-manager spectacle fcitx5-configtool
```

The ignore list now has 56 entries and `pamac checkupdates` reports 53 ignored updates; the 4 extra ones are these packages. The desktop shell has been restarted since then, and the log has no more failed applet loads.

Three lessons came out of this.

The first is that **when picking packages by version number, the `1:` prefix has to be stripped first**. The corrected command is the one below; on this machine it finds 55 packages where the old one found 52. A package with a completely different version number, such as `fcitx5-configtool`, is outside any version rule, and the check in the second lesson does not find it either; this one was only tracked down after it broke.

```sh
pacman -Q | awk '{v=$2; sub(/^[0-9]+:/, "", v)} v ~ /^6\.7\.5/ {print $1}' | sort
```

The second is that **the check has to cover the packages that depend on the pinned ones**. The pinned packages being intact says nothing about the packages that depend on them. After an update, these two lines select the packages that depend on a pinned package without being pinned themselves and run `ldd -r` over their files, looking for missing libraries and unresolved symbols:

```sh
pacman-conf IgnorePkg | xargs -r -n1 pactree -r -u | sort -u | grep -v -x -F -f <(pacman-conf IgnorePkg) > /var/tmp/pinned-others.txt
xargs -a /var/tmp/pinned-others.txt -r pacman -Qlq -- | grep -v '/$' | tr '\n' '\0' | xargs -0 -P8 -n1 bash -c '[ -f "$1" ] && head -c4 "$1" | grep -q -a -F "$(printf "\177ELF")" && ldd -r "$1" 2>&1 | grep -E "not found|undefined symbol" | sed "s|^|$1 :: |"; true' _
```

On this machine it takes 3 seconds, covers 74 files in 9 packages, and prints two lines, both from a thumbnail plugin in `kio-extras` that lacks `libappimage`. That is an optional dependency which is not installed, and it has nothing to do with X11. There is also something it cannot find: it only knows about dependencies declared in the package metadata, so a package such as `fcitx5-configtool`, which uses Plasma libraries without declaring a dependency on them, is out of its scope. Widening the scope to all 716 packages touched by the 11-24 update does not work either: the same check over them gives 40348 lines of output (235 missing libraries and 40062 unresolved symbols), of which only 4 mention Plasma at all — all noise from other software, impossible to read.

The third is to read all of a smoke test's output. The Bluetooth applet's failure was in the log before the reboot; process liveness and `kwin_x11`'s log do not show it, `plasmashell`'s output has to be looked at too.

The laptop generated its list with the same kind of rule (a version starting with 6.7.5). That record has no `1:6.8` version strings in it, and its count of 52 packages with no 6.8 anywhere was made with that same rule, which cannot see versions such as `1:6.8.2`. By the same logic those four packages are quite likely upgraded on that machine too (an inference, not verified); it has not been rebooted yet, so nothing has surfaced there, and the two-line check has to be run before that reboot.
