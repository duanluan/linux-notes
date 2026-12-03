# System and Essentials

## base-devel + cmake + unzip (Required)

```shell
sudo pacman -S base-devel cmake unzip
```

- `base-devel`: the base development tool group that includes common tools required for building packages.
- `cmake`: a cross-platform build system generator, commonly used when compiling software from source.
- `unzip`: extracts ZIP archives.

## Restore the X11 Login Option

Plasma 6.8 ships Wayland sessions only; 6.7.5 is the last release with an X11 session, and `plasma-x11-session` and `kwin-x11` have been dropped from the repositories. To keep using X11 on Plasma, Plasma has to stay at 6.7.5 and updates must not be allowed to move it. On a machine that already has the X11 session and is still on Plasma 6.7.5, step 1 can be skipped: do step 3 before updating, do step 2 after an update moves Qt to 6.12, and do not log out or reboot in between. Run the check below after every update, to make sure no package was missed.

```shell
# 1. downgrade the Plasma set back to 6.7.5 from the local cache
#    (this needs the 6.7.5 packages to still be in the cache; keep the grep -v only
#     on a machine where kgamma and kwin-x11 are already at 6.7.5)
C=/var/cache/pacman/pkg
files=$(ls $C | grep -E -- '-6\.7\.5-[0-9]+-.*(x86_64|any)\.pkg\.tar\.zst$' \
        | grep -v -E '^(kgamma|kwin-x11)-' | sed "s#^#$C/#" | tr '\n' ' ')
sudo pacman -U --noconfirm -- $files

# 2. the cached kwin was built against Qt 6.11 and exits as soon as it starts on Qt 6.12.
#    Take the 4 packages that were rebuilt against Qt 6.12 from the Arch rollback archive,
#    verify the signatures, and install them over the cached versions
#    (the archive is very slow without a proxy; add -x http://127.0.0.1:<port> to curl if you have one)
D=/tmp/ala-dl; mkdir -p $D
A=https://archive.archlinux.org/packages
for f in k/kwin/kwin-6.7.5-3-x86_64.pkg.tar.zst \
         k/kwin-x11/kwin-x11-6.7.5-3-x86_64.pkg.tar.zst \
         p/plasma-workspace/plasma-workspace-6.7.5-3-x86_64.pkg.tar.zst \
         p/plasma-x11-session/plasma-x11-session-6.7.5-3-x86_64.pkg.tar.zst; do
  curl -C - -o "$D/${f##*/}" "$A/$f"
  curl -s -o "$D/${f##*/}.sig" "$A/$f.sig"
done
for s in $D/*.sig; do sudo pacman-key --verify "$s" "${s%.sig}"; done
sudo pacman -U --noconfirm -- $D/*.pkg.tar.zst
```

```shell
# 3. pin the Plasma set so that updates cannot move it.
#    Generate the IgnorePkg lines first, then paste them below #IgnorePkg   = in /etc/pacman.conf.
#    Strip the epoch prefix from the version first (the 1: in 1:6.7.5-1),
#    otherwise packages with such a prefix are missed (bluedevil, print-manager, and spectacle, for one).
#    Packages that use Plasma libraries but have a completely different version (fcitx5-configtool, for one)
#    are not picked up either; add a line for them by hand
pacman -Q | awk '{v=$2; sub(/^[0-9]+:/, "", v)} v ~ /^6\.7\.5/ {print $1}' | sort | xargs -n 13 | sed 's/^/IgnorePkg = /'
sudo nano /etc/pacman.conf

# Packages that depend on the ones above, are not pinned themselves, and have an update waiting:
# their new versions may be built against the new Plasma and may then lack libraries or fail to start.
# The conservative move is to add every one of them to the ignore list; if you would rather not pin
# them all, leave them alone and use the check below after the update to pin only the ones that break.
# No output means nothing to add
checkupdates | awk '{print $1}' | grep -x -F -f <(pacman-conf IgnorePkg | xargs -r -n1 pactree -r -u | sort -u)

# verify: the first command prints the number of pinned packages, and the other two no longer
# list the Plasma packages (pamac lists the pinned packages that have updates as ignored updates)
pacman-conf IgnorePkg | wc -l
checkupdates
pamac checkupdates
```

Log out to the login screen, choose the `Plasma (X11)` session in the lower-left corner, and log in again.

- Do not tick the ignored updates in pamac; the moment they go in, X11 is gone.
- `kwin_x11` only matches Qt 6.12, so a later Qt version may break it again.
- KDE plans to end the Plasma X11 session in early 2027, so a move to Wayland is still the long-term answer.

After every update, and before logging out or rebooting, run the check below once. It selects the packages that depend on a pinned package without being pinned themselves and runs `ldd -r` over their programs and libraries, looking for missing libraries and unresolved symbols. No output is what you want. If there is output, use `pacman -Qo <path>` to see which package the file belongs to first. For a Plasma or KDE package (one that reports a missing `libPlasma.so.8`, for example), the package was upgraded to a build made against the new Plasma: downgrade it from the cache (`sudo pacman -U /var/cache/pacman/pkg/<name>-<old version>-x86_64.pkg.tar.zst`) and add its name to `IgnorePkg`. A missing optional dependency can be ignored. `pactree` is in `pacman-contrib`, like `checkupdates`.

```shell
pacman-conf IgnorePkg | xargs -r -n1 pactree -r -u | sort -u | grep -v -x -F -f <(pacman-conf IgnorePkg) > /var/tmp/pinned-others.txt
xargs -a /var/tmp/pinned-others.txt -r pacman -Qlq -- | grep -v '/$' | tr '\n' '\0' | xargs -0 -P8 -n1 bash -c '[ -f "$1" ] && head -c4 "$1" | grep -q -a -F "$(printf "\177ELF")" && ldd -r "$1" 2>&1 | grep -E "not found|undefined symbol" | sed "s|^|$1 :: |"; true' _
```

Two things to know about this check:

- It only knows about dependencies declared in the package metadata. A package that uses Plasma libraries without declaring a dependency on them (`fcitx5-configtool`, for one) is not found; only the manual additions of step 3 cover those.
- A missing optional dependency (a thumbnail plugin lacking `libappimage`, for example) can be ignored; it has nothing to do with X11.

The pinned packages themselves are outside this check. After a Qt upgrade, look separately at whether `kwin_x11` still loads; the result should be 0:

```shell
ldd -r /usr/lib/libkwin-x11.so.6 | grep -c "undefined symbol"
```

The full troubleshooting record, including signature verification and the issues seen after the reboot, is in [Manjaro Black Screen After an Update - NVIDIA Module Version Mismatch, and an X11 Session That Was Gone Before the Reboot](../../blog/2026-11-24-manjaro-update-black-screen-nvidia-mismatch-x11-removed.md).

## GPU Drivers

If the GPU driver is not installed correctly, you may run into problems such as the system failing to wake from suspend.

For the full RTX lineup (40, 30, and 20 series), GTX 16/10 series (1660, 1080, 1060, and similar), and GTX 900 series (Maxwell architecture):

```shell
# refresh package databases and update the system
sudo pacman -Syyu
# install the proprietary driver stack and automatically blacklist nouveau
# 0300 is the PCI class code for a display controller.
sudo mhwd -a pci nonfree 0300
# after rebooting, this should show video-nvidia
mhwd -li
```

For other GPUs, see:

- [Configure Graphics Cards - Manjaro](https://wiki.manjaro.org/index.php?title=Configure_Graphics_Cards) (recommended)
- [Graphics Drivers | Arch Linux Simple Guide](https://arch.icekylin.online/guide/rookie/graphic-driver) (recommended)
- [Intel graphics - Arch Linux Chinese Wiki](https://wiki.archlinuxcn.org/wiki/Intel_%E5%9B%BE%E5%BD%A2%E5%A4%84%E7%90%86%E5%99%A8)
- [ATI - Arch Linux Chinese Wiki](https://wiki.archlinuxcn.org/wiki/ATI)
- [NVIDIA - Arch Linux Chinese Wiki](https://wiki.archlinuxcn.org/wiki/NVIDIA)
- [PRIME - Arch Linux Chinese Wiki](https://wiki.archlinuxcn.org/wiki/PRIME)

## AUR Helpers: Yay and Paru (Required)

AUR helpers simplify installation of community packages from the Arch User Repository.

```shell
# install yay
sudo pacman -S yay
# enable devel package update checks and save the setting permanently
yay -Y --devel --save
```

You can also use [paru](https://github.com/Morganamilo/paru), which is more capable but usually a bit slower to build:

```shell
# clone the paru source repository
git clone https://aur.archlinux.org/paru.git
cd paru
# build and install paru
makepkg -si

# after installation, return to the parent directory and remove the source tree
cd ..
rm -rf paru
```

Core difference: Yay normally compares against the static version number on the AUR page, while Paru can actively run package scripts and calculate the live upstream version.

You can search packages on [AUR - Packages](https://aur.archlinux.org/packages), or from the command line:

```shell
yay -Ss package-name
```

You can also search for `Add/Remove Software` in the application menu and install packages there.

![](../assets/20250704220323.png)

Common issues:

- When reviewing build files in the pager prompt (`:` waiting for input), press `q` to exit the review and continue installation.
- [Fix “One or More Files Did Not Pass the Validity Check”](../questions.html#fix-one-or-more-files-did-not-pass-the-validity-check)
- `paru: error while loading shared libraries: libalpm.so.15: cannot open shared object file: No such file or directory`: if this appears after a system update, clone and rebuild the latest version of `paru`.

## Zram Compression and Swappiness Tuning

Zram creates a compressed block device in memory and uses it as swap. Because RAM is much faster than disk and Zstd compression is efficient, it can noticeably improve responsiveness and prevent the machine from freezing under heavy memory pressure.

[zram: Compressed RAM-based block devices — The Linux Kernel documentation](https://docs.kernel.org/admin-guide/blockdev/zram.html)

General guidelines:

- **Zram size**: set it to **50%** of physical memory (`zram-fraction = 0.5`).
  - **Low-memory devices (<16 GB)**: you can be more aggressive and set it to 100% (`1.0`) to reduce the risk of running out of memory.
  - **High-memory devices (≥32 GB)**: 50% (`0.5`) is already more than enough, providing a large compressed swap area while still keeping plenty of RAM available.
- **Swappiness**: when using Zram, keep the default **60** or even increase it to **100**. This encourages the system to move cold pages into Zram and free RAM for file cache. Do **not** set it to 10 when Zram is enabled.

### 1. Install and Configure Zram

```shell
# install zram-generator
sudo pacman -S zram-generator

# create the config file
sudo nano /etc/systemd/zram-generator.conf
```

Add the following configuration. Note that this removes the default 4 GB limit:

```ini
[zram0]
# zstd offers the best balance between performance and compression ratio
compression-algorithm = zstd
# percentage of physical memory to allocate to zram
zram-fraction = 0.5
# remove the default 4096 MB limit, otherwise large-memory machines only get 4 GB
max-zram-size = none
# make sure zram has higher priority than disk swap
swap-priority = 100
```

Start the service:

```shell
# reload systemd and start zram
sudo systemctl daemon-reload
sudo systemctl start dev-zram0.swap

# verify the status
zramctl
# expected example output (DISKSIZE should be close to your physical memory size, e.g. 64G):
# NAME       ALGORITHM DISKSIZE DATA COMPR TOTAL STREAMS MOUNTPOINT
# /dev/zram0 zstd           32G   4K   64B   20K      16 [SWAP]
```

If you change the config file and want the changes to take effect immediately without rebooting, use this full reset flow:

```shell
# 1. stop the related services
sudo systemctl stop dev-zram0.swap
sudo systemctl stop systemd-zram-setup@zram0.service

# 2. unload the kernel module to clear the old device state
# if the module is busy, run sudo swapoff /dev/zram0 first
sudo modprobe -r zram

# 3. reload the configuration
sudo systemctl daemon-reload

# 4. start the service again
sudo systemctl start dev-zram0.swap
```

### 2. Adjust Swappiness

```shell
# check the current value (Manjaro defaults to 60 in most cases)
cat /proc/sys/vm/swappiness

# make sure it is not 10; if needed, force it to 60 or higher, such as 100
sudo nano /etc/sysctl.d/99-swappiness.conf
```

Add:

```ini
# tuning for zram: keep an active swapping policy
vm.swappiness = 60
# optional: set to 100 if you want the system to lean on zram even more
# vm.swappiness = 100
```

```shell
# apply the configuration
sudo sysctl --system
```

## EarlyOOM to Prevent Full System Freezes

The `earlyoom` daemon can intervene before the system becomes completely unresponsive. With the right configuration, it can **preferentially kill browser processes** first, which is often the safest choice because browsers usually support session restore and tend to consume the most memory.

[rfjakob/earlyoom: earlyoom - Early OOM Daemon for Linux](https://github.com/rfjakob/earlyoom)

```shell
# install earlyoom
sudo pacman -S earlyoom

# enable it and start it immediately
sudo systemctl enable --now earlyoom

# configure the preferred kill policy
sudo nano /etc/default/earlyoom
```

Add:

```bash
# 1. trigger when both free RAM and swap drop below 8%
# 2. always protect (--avoid):
#    - init and system bus: systemd, dbus
#    - display managers: sddm, gdm, lightdm
#    - display stack: Xorg, Xwayland
#    - desktop core processes: plasmashell, gnome-shell, kwin, niri, hyprland, sway
#    - package managers: pacman, pamac, yay, paru
#    - remote access: sshd
# 3. prefer killing (--prefer): major browsers
EARLYOOM_ARGS="-m 8 -s 8 -r 60 --avoid '^(init|systemd.*|dbus.*|sddm.*|gdm.*|lightdm.*|Xorg|Xwayland|kwin_.*|plasmashell|gnome-shell|gnome-session.*|niri|sway|hyprland|pacman|pamac.*|yay|paru|sshd)$' --prefer '^(firefox|chromium|chrome|brave|microsoft-edge-.*|vivaldi-bin|opera)$'"
```

Apply the changes:

```shell
# restart the earlyoom service
sudo systemctl restart earlyoom

# inspect the logs and confirm the regular expressions were loaded correctly
journalctl -u earlyoom -n 20
```

## Rime Input Method: oh-my-rime / Rime Ice / Wanxiang and Models

```shell
# search for and install the Rime input method
paru -S fcitx5-rime
# create the Rime config directory
mkdir -p ~/.local/share/fcitx5/rime
# if you installed another setup before, clear it first
rm -rf ~/.local/share/fcitx5/rime/*
```

Right-click the input method icon in the system tray, choose `Restart`, then right-click again and choose `Configure`.

Click `Add Input Method`, add `Rime`, and remove `Keyboard - Chinese`.

![](../assets/20250702021910.png)

After changing the configuration, right-click the tray keyboard icon and choose `Restart`, or right-click the active input method name and choose `Redeploy`.

### Option 1: [oh-my-rime | Mint Input Method](https://www.mintimate.cc/zh/)

```shell
# clone and install oh-my-rime
git clone --depth 1 https://github.com/Mintimate/oh-my-rime.git /tmp/oh-my-rime
# copy the scheme files into the Rime config directory
cp -r /tmp/oh-my-rime/* ~/.local/share/fcitx5/rime/
```

[Input Method Scheme Configuration - Override and Customization | oh-my-rime](https://www.mintimate.cc/zh/guide/configurationOverride.html#%E8%BE%93%E5%85%A5%E6%B3%95%E6%96%B9%E6%A1%88%E9%85%8D%E7%BD%AE)

```shell
# configure the available schemes
$ nano ~/.local/share/fcitx5/rime/default.custom.yaml

patch:
  # the T9 layout depends on rime_mint; override this list if you need another scheme
  schema_list:
    # - schema: rime_mint             # Mint Pinyin
    - schema: double_pinyin_flypy     # Xiaohe double pinyin
    # - schema: rime_mint_flypy       # Mint Pinyin + Xiaohe mixed input
    # - schema: terra_pinyin          # Terra Pinyin customized by Mint
    # - schema: wubi98_mint           # Wubi 98
    # - schema: wubi86_jidian         # Wubi 86
    # - schema: t9                    # T9 full pinyin
    # the following schemes are supported by Mint but not enabled by default
    # - schema: double_pinyin_abc
    # - schema: double_pinyin_mspy
    # - schema: double_pinyin_sogou
    # - schema: double_pinyin_ziguang
    # - schema: double_pinyin
  # disable digit separator passthrough for comma, period, and colon
  punctuator/digit_separators: ""


# full pinyin uses rime_mint.custom.yaml; Xiaohe double pinyin uses double_pinyin_flypy.custom.yaml
$ nano ~/.local/share/fcitx5/rime/rime_mint.custom.yaml

patch:
  # number of candidates
  menu/page_size: 10
  # maximum pinyin string length (default: 25)
  codeLengthLimit_processor: 100
  # output punctuation directly in Chinese mode instead of showing it as a candidate
  "punctuator/half_shape/[": "【"
  "punctuator/half_shape/]": "】"
```

### Option 2: [Rime Ice](https://dvel.me/posts/rime-ice/) + [Wanxiang Grammar Model](https://github.com/amzxyz/RIME-LMDG)

```shell
# install a Rime Ice scheme
$ paru rime-ice

1 aur/rime-ice-double-pinyin-abc-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - Smart ABC double pinyin
2 aur/rime-ice-double-pinyin-flypy-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - Xiaohe double pinyin
3 aur/rime-ice-double-pinyin-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - Ziranma double pinyin
4 aur/rime-ice-double-pinyin-jiajia-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - JiaJia double pinyin
5 aur/rime-ice-double-pinyin-mspy-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - Microsoft double pinyin
6 aur/rime-ice-double-pinyin-sogou-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - Sogou double pinyin
7 aur/rime-ice-double-pinyin-ziguang-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - Ziguang double pinyin
8 aur/rime-ice-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary
9 aur/rime-ice-pinyin-git r845.0d85dd5-1 [+10 ~0.11]
    Rime Ice - long-maintained Simplified Chinese dictionary - full pinyin
:: Packages to install (example: 1 2 3, 1-3):
```

[Apply patches via `patch` - Rime Ice](https://dvel.me/posts/rime-ice/#%E4%BB%A5-patch-%E7%9A%84%E6%96%B9%E5%BC%8F%E6%89%93%E8%A1%A5%E4%B8%81)

Optionally download a Wanxiang grammar model:
[wanxiang-lts-zh-hans.gram](https://github.com/amzxyz/RIME-LMDG/releases/download/LTS/wanxiang-lts-zh-hans.gram).

```shell
# optionally place the Wanxiang model into the Rime config directory
$ mv ~/Downloads/wanxiang-lts-zh-hans.gram ~/.local/share/fcitx5/rime/
# create a global patch
$ nano ~/.local/share/fcitx5/rime/default.custom.yaml

patch:
  # import the rime_ice_suggestion.yaml config
  __include: rime_ice_suggestion:/
  # number of candidates
  menu/page_size: 10
  # key bindings
  key_binder:
    bindings:
      # use comma for the previous page of candidates
      - { when: composing, accept: comma, send: Page_Up }
      # use period for the next page of candidates
      - { when: composing, accept: period, send: Page_Down }
  # optional grammar model settings for Wanxiang
  grammar:
    language: wanxiang-lts-zh-hans
    collocation_max_length: 8
    collocation_min_length: 2
    collocation_penalty: -10
    non_collocation_penalty: -5
    weak_collocation_penalty: -100
    rear_penalty: -5
  translator/contextual_suggestions: false
  translator/max_homophones: 8
  translator/max_homographs: 8
  # disable digit separator passthrough for comma, period, and colon
  punctuator/digit_separators: ""
```

#### Patching punctuation: `__patch` merges, a plain path replaces

Do not write `punctuator/full_shape:` followed by a couple of entries. That
replaces the whole table and drops the dozens of existing mappings, so in
Chinese mode the comma and period turn into the English `,` and `.`. To change
only a few entries (for example, corner quotes `「」『』` instead of curly ones),
merge with `__patch`:

```yaml
  punctuator:
    __patch:
      full_shape:
        '"': {pair: ["「", "」"]}
        "'": {pair: ["『", "』"]}
      half_shape:
        '"': {pair: ["「", "」"]}
        "'": {pair: ["『", "』"]}
```

After editing, delete `~/.local/share/fcitx5/rime/build/` to redeploy, then
check that `build/double_pinyin_flypy.schema.yaml` still lists `,` and `?`
under `full_shape`.

#### Do not add grammar to translators by hand

Just fill in the `grammar:` parameters. Do not create
`double_pinyin_flypy.custom.yaml` that pushes `grammar` into
`engine/translators`. Doing so logs `error creating translator: 'grammar'` and
the model stops working. librime loads
`/usr/lib/rime-plugins/librime-octagram.so` by itself (the Arch librime package
already builds `plugins` into the default module set), and the `grammar`
component attaches on its own.

To tell whether the model is loaded, check memory:
`ps -o pid,rss,comm -p $(pgrep fcitx5)`. With the 372 MB `.gram` loaded fcitx5
stays above 800 MB; a hundred-odd MB means the model was not read.

### Option 3: [Wanxiang Pinyin](https://github.com/amzxyz/rime_wanxiang)

Method 1:

Visit [Releases · amzxyz/rime_wanxiang](https://github.com/amzxyz/rime_wanxiang/releases) and download either the standard scheme or the enhanced double-pinyin auxiliary-code scheme.

```shell
# extract it into the Rime config directory
unzip rime-wanxiang-flypy-fuzhu.zip -d ~/.local/share/fcitx5/rime
```

Method 2:

Temporarily enable the ArchLinuxCN repository as described in the system configuration document.

```shell
# basic edition package naming: rime-wanxiang-[scheme-name]
$ paru rime-wanxiang-flypy
# enhanced edition package naming: rime-wanxiang-pro-[scheme-name]
$ paru rime-wanxiang-pro-flypy
```

Then visit [Releases · amzxyz/rime_wanxiang](https://github.com/amzxyz/rime_wanxiang/releases) and download the grammar model.

```shell
# move it into the Rime config directory
mv ~/Downloads/wanxiang-lts-zh-hans.gram ~/.local/share/fcitx5/rime/
```

[rime_wanxiang/README.md at wanxiang · amzxyz/rime_wanxiang](https://github.com/amzxyz/rime_wanxiang/blob/wanxiang/README.md)

[Rime Wanxiang beginner installation guide](https://docs.qq.com/doc/DQ0FqSXBmYVpWVFpy)

```shell
# use wanxiang.custom.yaml for the basic edition and wanxiang_pro.custom.yaml for the enhanced edition
$ cp ~/.local/share/fcitx5/rime/custom/wanxiang_pro.custom.yaml ~/.local/share/fcitx5/rime
# switch from direct auxiliary codes to indirect auxiliary codes, otherwise pinyin may be consumed as an auxiliary code when picking single characters
$ nano ~/.local/share/fcitx5/rime/wanxiang_pro.custom.yaml

patch:
  # whether to enable the user dictionary
  translator/enable_user_dict: true
  # allow complete sentences to enter the user dictionary
  translator/enable_sentence: true
  # whether to enable automatic word generation based on typing habits
  # this has no effect in Wanxiang Pro because it uses fixed word frequency
  translator/enable_encoder: true

  # hotkey for "apply auxiliary code automatically / lock current candidate"
  force_upper_aux/hotkey: "Tab"
  # use comma and period for paging
  key_binder/bindings/+:
    - { accept: comma, send: Page_Up, when: has_menu }
    - { accept: period, send: Page_Down, when: has_menu }

  speller/algebra:
    __patch:
      #- fuzzy initials/finals
      - wanxiang_algebra:/pro/小鹤双拼
      - wanxiang_algebra:/pro/间接辅助
  
  # ... your other settings omitted ...
  
  # number of candidates; 7/8/9/0 map to tones 1/2/3/4, so keep the page size at 6 or lower if that matters to you
  menu/page_size: 10
  # disable digit separator passthrough for comma, period, and colon
  punctuator/digit_separators: ""
```

## WowType Input Method (fcitx5)

[WowType](https://github.com/Gloridust/WowType) is a WeType-style pinyin input method that runs as an fcitx5 addon, with a bundled dictionary and language model. Its `install.sh` refuses to run on Manjaro (Manjaro keeps its own repositories) and asks for a local build, so install the AUR package instead:

```shell
paru -S wowtype-bin
```

This package installs the prebuilt Ubuntu 24.04 build. If the build stops with a hash mismatch for `Unicode-3.0.txt`, paru's download was cut short (about 1 KB instead of 1995 bytes). Download the file by hand, then build again:

```shell
rm ~/.cache/paru/clone/wowtype-bin/Unicode-3.0.txt
curl -fsSL -o ~/.cache/paru/clone/wowtype-bin/Unicode-3.0.txt https://www.unicode.org/license.txt
paru -S wowtype-bin
```

The package installs the addon but does not add it to the fcitx5 input method list; do that once after installation (a running fcitx5 is restarted automatically):

```shell
wowtype-config --add-to-group --restart
```

The settings window is **WowType Settings** in the application menu, or run `wowtype-config`. It needs `python-gobject`, `gtk4`, and `libadwaita`, which the package only lists as optional dependencies. If the prebuilt addon stops loading after a system update, use the source package, which compiles against the local fcitx5:

```shell
paru -S wowtype
```

## Fonts

- [LXGW WenKai](https://github.com/lxgw/LxgwWenKai)
  ```shell
  $ paru -S ttf-lxgw-wenkai
  
  1 aur/ttf-lxgw-wenkai 1.521-1 [+9 ~0.16]
      An open-source Chinese font derived from Fontworks' Klee One.
  2 aur/ttf-lxgw-wenkai-screen 1.520-1 [+3 ~0.00]
      Screen-optimized variant of LXGW WenKai.
  3 aur/ttf-lxgw-wenkai-mono-nerd 1.521-1 [+1 ~0.16]
      LXGW WenKai Mono patched with Nerd Font glyphs
  4 aur/ttf-lxgw-wenkai-nerd 1.521-1 [+1 ~0.16]
      LXGW WenKai patched with Nerd Font glyphs
  5 aur/ttf-lxgw-wenkai-tc 1.520-1 [+1 ~0.00]
      Traditional Chinese version of LXGW WenKai
  6 aur/ttf-lxgw-wenkai-tc-mono 1.520-1 [+1 ~0.00]
      Traditional Chinese mono version of LXGW WenKai
  7 aur/ttf-lxgw-wenkai-gb 1.520-1 [+0 ~0.00]
      LXGW WenKai adjusted to the GB2312 standard
  8 aur/ttf-lxgw-wenkai-lite 1.521-1 [+0 ~0.00]
      LXGW WenKai Lite
  9 aur/ttf-lxgw-wenkai-mono-lite 1.521-1 [+0 ~0.00]
      LXGW WenKai Mono Lite
  :: Packages to install (example: 1 2 3, 1-3):
  :: 2
  ```

- [LXGW Neo XiHei](https://github.com/lxgw/LxgwNeoXiHei)
  ```shell
  $ paru -S ttf-lxgw-neo-xihei
  
  1 aur/ttf-lxgw-neo-xihei 1.225-1 [+3 ~0.00]
      LXGW Neo XiHei, a Simplified Chinese sans-serif font derived from IPAex Gothic
  2 aur/ttf-lxgw-neo-xihei-screen 25.10.22-1 [+3 ~0.00]
      Screen-optimized edition of LXGW Neo XiHei
  3 aur/ttf-lxgw-neo-xihei-plus 1.225-1 [+2 ~0.03]
      Extended edition with full CJK Extension A support
  4 aur/ttf-lxgw-neo-xihei-screen-full 25.12.07-1 [+2 ~0.00]
      Screen edition with wider glyph coverage
  :: Packages to install (example: 1 2 3, 1-3):
  :: 4
  ```

- [LXGW Neo ZhiSong](https://github.com/lxgw/LxgwNeoZhiSong)
  ```shell
  $ paru -S ttf-lxgw-neo-zhisong
  
  1 aur/ttf-lxgw-neo-zhisong 1.050-1 [+0 ~0.00]
      A Chinese serif font derived from IPAmj Mincho
  2 aur/ttf-lxgw-neo-zhisong-screen 25.12.07-1 [+0 ~0.00]
      Screen edition of LXGW Neo ZhiSong
  3 aur/ttf-lxgw-neo-zhisong-screen-full 25.12.07-1 [+0 ~0.00]
      Full screen edition of LXGW Neo ZhiSong
  :: Packages to install (example: 1 2 3, 1-3):
  :: 3
  ```

- [Sarasa Gothic](https://github.com/be5invis/Sarasa-Gothic)

  Note: this package is huge because it includes full Simplified Chinese, Traditional Chinese, Japanese, and Korean coverage, multiple weights and styles, plus a complete Nerd Font icon set.

  ```shell
  paru -S ttf-sarasa-gothic-nerd-fonts
  ```

- [WenQuanYi Micro Hei](http://wenq.org/wqy2/index.cgi?%E9%A6%96%E9%A1%B5)

  ```shell
  sudo pacman -S wqy-microhei
  ```

- [Maple Mono](https://github.com/subframe7536/Maple-font)
  ```shell
  # install through ArchLinuxCN
  sudo pacman -S ttf-maplemono-nf-cn-unhinted
  ```

- [Myna](https://github.com/sayyadirfanali/Myna/)
  ```shell
  paru -S otf-myna
  ```

## tmux

tmux is a terminal multiplexer. It lets you switch between multiple programs in a single terminal, detach them so they keep running in the background, and reattach them later from another terminal.

![](https://github.com/tmux/tmux/wiki/images/tmux_with_panes.png)

[Home · tmux/tmux Wiki](https://github.com/tmux/tmux/wiki)

```shell
sudo pacman -S tmux
```

## Nushell

[Nushell](https://www.nushell.sh/zh-CN/) is a new kind of shell.

- Control any system with pipelines: Nu works on Linux, macOS, BSD, and Windows.
- Everything is data: Nu pipelines use structured data, making selection, filtering, and sorting safer and easier.
- Strong plugin system: Nu is easy to extend.

![](https://www.nushell.sh/frontpage/ls-example.png)
![](https://www.nushell.sh/frontpage/fetch-example.png)
![](https://www.nushell.sh/frontpage/miette-example.png)

```shell
sudo pacman -S nushell
```

## fzf Command-Line Fuzzy Finder

```shell
# install fzf
$ sudo pacman -S fzf

# append the following to the end of the file
$ kate ~/.zshrc

# enable the Zsh plugin and key bindings for fzf
[ -f /usr/share/fzf/key-bindings.zsh ] && source /usr/share/fzf/key-bindings.zsh
[ -f /usr/share/fzf/completion.zsh ] && source /usr/share/fzf/completion.zsh

$ source ~/.zshrc
```

## zoxide Smart `cd`

zoxide is a smarter `cd` command inspired by `z` and `autojump`. It remembers the directories you use most often so you can jump back to them with only a few keystrokes.

Fuzzy jumping with zoxide requires `fzf`.

![](https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/contrib/tutorial.gif)

[Installation - ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide?tab=readme-ov-file#installation)

```shell
# install zoxide
sudo pacman -S zoxide
```

- Zsh initialization
  ```shell
  # append the following to the end of the file
  $ kate ~/.zshrc
  
  # zoxide
  eval "$(zoxide init zsh)"
  
  $ source ~/.zshrc
  ```
- Nushell initialization
  ```shell
  zoxide init nushell | save -f ~/.zoxide.nu
  source ~/.zoxide.nu
  ```

Examples:

```shell
# exact jump the first time
z ~/workspaces/my

# fuzzy jump afterwards
z work
z my
z wo my
```

## debtap

A script for converting `.deb` packages into Arch Linux packages with a strong focus on correctness.

[helixarch/debtap: A script for converting .deb packages into Arch Linux packages, focused on accuracy](https://github.com/helixarch/debtap)

```shell
# install debtap
$ paru -S debtap

# initialize the debtap database
$ sudo debtap -u

cat: /var/cache/debtap/base-packages: No such file or directory
sort: cannot read: /var/cache/debtap/extended-base-packages-list-temp: No such file or directory

# on Manjaro, create the required cache directory and temp files first
$ sudo install -d -m755 /var/cache/debtap
$ sudo touch /var/cache/debtap/base-packages /var/cache/debtap/extended-base-packages-list-temp

# initialize again
$ sudo debtap -u
```

## deepin-wine8/10-stable + spark-dwine-helper

spark-dwine-helper patches and enhances deepin-wine to improve the overall experience, and some AUR packages depend on it.

```shell
cd ~/.cache
paru -G deepin-wine8-stable
cd deepin-wine8-stable
nano PKGBUILD
```

Edit `_pkgver`, `source`, and `sha256sums` in `deepin-wine8-stable/PKGBUILD`:

```shell
_pkgver=8.16deepin41_spark1

source=(
    "https://mirrors.sdu.edu.cn/spark-store/amd64-store/depends/deepin-wine8/deepin-wine8-stable_${_pkgver}_amd64.deb"
)

sha256sums=('SKIP')
```

```shell
# build and install deepin-wine8-stable
makepkg -si

# install deepin-wine10-stable
paru -S deepin-wine10-stable

# install spark-dwine-helper
paru -S spark-dwine-helper
```

## Spark Store

```shell
$ paru -S amber-ce-bookworm

==> Retrieving sources...
  -> Found amber-ce-bookworm-12.7.5.tar.gz
==> Validating source files with sha256sums...
    amber-ce-bookworm-12.7.5.tar.gz ... FAILED
==> ERROR: One or more files did not pass the validity check!
error: failed to download sources for 'amber-ce-bookworm-12.7.5-1'
error: packages failed to build: amber-ce-bookworm-12.7.5-1
```

Gitee now enforces additional bot verification, so you need to download the archive manually from [Amber CE/amber-ce-bookworm - Gitee.com](https://gitee.com/amber-ce/amber-ce-bookworm/repository/archive/12.7.5.tar.gz).

```shell
# move the downloaded file into the AUR build directory
cd ~/.cache/paru/clone/amber-ce-bookworm
mv -f ~/Downloads/.hmcl/amber-ce-bookworm-12.7.5.tar.gz ./

# rebuild and install
makepkg -si
```

You can ignore the error `Can not determine NVIDIA Driver version` if your machine does not use an NVIDIA GPU. Reboot after installation.

Download the DEB from [Download Spark Store](https://www.spark-app.store/download/).

Search for `ACE Bookworm Compatibility Environment` in the application menu and open it:

```shell
sudo apt update
sudo apt install ./spark-store_4.8.2_amd64.deb
```

## Microsoft Edge

Microsoft's Chromium-based browser.

![](https://edgestatic.azureedge.net/shared/cms/lrs1c69a1j/section-images/b0ec664721b948bdb4de34621ba1ce25-png-w1920.avif)

[Official Microsoft Edge Download](https://www.microsoft.com/zh-cn/edge/download)

```shell
paru -S microsoft-edge-stable-bin
```

Search for `Default Applications` in the launcher if you want to change the default web browser.

## Google Chrome

[Google Chrome web browser](https://www.google.com/chrome/)

```shell
paru -S google-chrome
```

## Thorium

Thorium is a Chromium-based browser with a large set of performance patches applied to the codebase, focused on rendering speed and efficiency.

[Releases · Alex313031/Thorium](https://github.com/Alex313031/Thorium)

```shell
paru -S thorium-browser-bin
```

## Tor Browser

Tor Browser is an open-source browser focused on privacy. It uses layered encryption and a relay network to let you browse anonymously while hiding your identity and location.

```shell
# if paru -S tor-browser-bin fails to import the key, import it manually first
curl -s https://keys.openpgp.org/vks/v1/by-fingerprint/EF6E286DDA85EA2A4BA7DE684E2C6E8793298290 | gpg --import
paru -S tor-browser-bin
```
