# 系统清理

系统用久后，磁盘空间主要被包缓存、systemd 日志、临时文件、回收站和开发工具缓存占掉。下面按类别列出查看和清理的命令，清理前先确认目录和大小，再执行删除。

**注意：**

- 清理 pacman 缓存后，超出保留范围的旧版本无法离线降级，需要重新下载。
- 删除孤立包、大文件、重复文件前必须逐项确认，不要不看列表直接批量删除。
- 正在运行的浏览器、IDE、构建任务对应的缓存，先关闭程序再清理。
- 系统目录不要用 `rm -rf` 大面积删除，按下面的命令逐项处理。

## 📊 查看磁盘占用

```shell
# 各分区已用和剩余空间
df -h

# 主目录下各顶层目录的大小，从小到大排列（最大的在最后）
du -h --max-depth=1 ~ 2>/dev/null | sort -h

# 逐层查看主目录占用（方向键进入目录，q 退出）
sudo pacman -S ncdu
ncdu ~

# /var 下各目录的大小，pacman 缓存和日志都在这里
sudo du -h --max-depth=1 /var 2>/dev/null | sort -h
```

## 📦 Pacman 缓存

`/var/cache/pacman/pkg` 保存下载过的安装包。重装同一个版本或降级时会直接使用这里的包，不需要重新下载。`paccache` 由 `pacman-contrib` 提供，可以按版本数量保留缓存。

```shell
# 安装 paccache
sudo pacman -S pacman-contrib

# 查看缓存占用
sudo du -sh /var/cache/pacman/pkg

# 试运行：只列出会被删除的包，不实际删除
paccache -d

# 每个包保留最近 3 个版本
sudo paccache -r

# 删除已卸载软件留下的所有缓存版本
sudo paccache -ruk0
```

`pacman -Sc` 每个已安装的包只保留和当前安装版本相同的那一份缓存，旧版本和已卸载软件的缓存都会被删；`pacman -Scc` 会清空整个缓存目录，包括当前安装的版本。执行之后都无法离线降级：

```shell
# 每个包只保留当前安装版本的那一份，旧版本也会被删
sudo pacman -Sc

# 清空全部缓存（包括已安装软件的安装包）
sudo pacman -Scc
```

日常使用 `paccache -r` 就够了，`-Scc` 只在确实需要腾出大量空间时使用。

## 🧹 孤立包

孤立包是作为依赖安装、现在已没有其他软件需要的包。`pacman -Qtdq` 会列出它们，但列表里可能混着仍在使用、只是没有被声明为依赖的包，例如当前内核对应的 NVIDIA 驱动、VirtualBox 模块和内核 headers。

```shell
# 列出孤立包
pacman -Qtdq

# 删除前重点核对内核相关包
pacman -Qtdq | grep -E '^linux[0-9]+'
```

本仓库的 [Manjaro 黑屏只显示 loadkmap short read，实际是 NVIDIA 模块缺失](../blog/2026-08-11-manjaro-nvidia-black-screen.md) 记录了一次误删：`linux618-nvidia-open` 被当作孤立包删除，重启后无法进入 KDE。

列表里仍然需要的包，先改为显式安装，之后就不会再被列出来：

```shell
sudo pacman -D --asexplicit 包名
```

改完再运行一次 `pacman -Qtdq`，确认列表里已经没有要保留的包，再删除。下面这条命令会把当时列出的包全部删掉；没有孤立包时 xargs 不会执行后面的命令：

```shell
pacman -Qtdq | xargs -r sudo pacman -Rns
```

## 🗒️ systemd 日志

```shell
# 查看日志占用
journalctl --disk-usage

# 只保留最近 14 天
sudo journalctl --rotate --vacuum-time=14d

# 或者限制日志总大小不超过 1G
sudo journalctl --rotate --vacuum-size=1G
```

上面的命令只处理已归档的日志文件，`--rotate` 的作用是先把正在写入的文件归档再清理。想长期限制日志大小和保留时间，修改 `/etc/systemd/journald.conf`：

```ini
[Journal]
SystemMaxUse=1G
MaxRetentionSec=14day
```

```shell
# 重启日志服务
sudo systemctl restart systemd-journald
```

## 🗂️ 临时文件

Manjaro 默认把 `/tmp` 挂载为 tmpfs（本机配置在 `/etc/fstab` 里），里面的文件占内存而不是磁盘；`/var/tmp` 在磁盘上，重启后仍然保留。

```shell
# 查看两个目录的占用和挂载方式
du -sh /tmp /var/tmp
findmnt -T /tmp
findmnt -T /var/tmp

# 按 tmpfiles.d 的规则清理：/tmp 保留 10 天，/var/tmp 保留 30 天
sudo systemd-tmpfiles --clean

# 查看自动清理定时器是否启用
systemctl status systemd-tmpfiles-clean.timer
```

如果只想清理 `/var/tmp` 下超过 7 天的顶层条目，先列出，确认后再删除。这条命令比系统的 30 天规则删得早，列出来的东西删除后无法恢复：

```shell
# 只列出，不删除
sudo find /var/tmp -mindepth 1 -maxdepth 1 -mtime +7 -print

# 确认后删除
sudo find /var/tmp -mindepth 1 -maxdepth 1 -mtime +7 -exec rm -rf -- {} +
```

不要在程序运行时直接清空 `/tmp`，有些程序正在使用里面的临时文件。用 `systemd-tmpfiles --clean` 按文件年龄清理更稳妥。

## 🧑‍💻 用户缓存

`~/.cache` 存放浏览器、IDE、桌面环境和各种命令行工具的缓存。先看各目录大小，只删除确认可以重新生成的目录。

```shell
# 查看 ~/.cache 下各目录大小，从小到大排列，只显示最大的 20 个
du -sh ~/.cache/* 2>/dev/null | sort -h | tail -20

# 缩略图缓存，删除后打开图片时会重新生成
find ~/.cache/thumbnails -mindepth 1 -delete 2>/dev/null

# 列出 30 天没有增删过条目的顶层缓存目录，同时显示目录里最新文件的修改日期
# 目录的修改时间只在目录下直接增删条目时才更新，里面的文件被改写不会更新它，所以要看日期这一列；日期为空表示目录里没有文件
find ~/.cache -mindepth 1 -maxdepth 1 -type d -mtime +30 -exec sh -c 'for d; do printf "%s\t%s\n" "$(find "$d" -type f -printf "%TY-%Tm-%Td\n" 2>/dev/null | sort | tail -1)" "$d"; done' sh {} + | sort
```

日期也早于 30 天（或者为空），并且确认可以重新生成的目录，按名字逐个删除：

```shell
rm -rf -- ~/.cache/目录名
```

不要直接删除整个 `~/.cache`。部分程序把登录状态、窗口布局或索引数据也放在这里，程序运行期间删除缓存还可能让它异常退出。

## 🗑️ 回收站

```shell
# 查看回收站占用
du -sh ~/.local/share/Trash

# 清空回收站
gio trash --empty
```

## 💥 崩溃转储

```shell
# 查看崩溃记录
coredumpctl list

# 查看转储文件占用
sudo du -sh /var/lib/systemd/coredump 2>/dev/null

# 删除全部转储文件
sudo find /var/lib/systemd/coredump -mindepth 1 -delete 2>/dev/null
```

崩溃转储用于分析程序崩溃原因，确认不再需要后再删除。

## 🐳 Docker

```shell
# 查看镜像、容器、构建缓存各占多少空间
docker system df

# 删除没有被任何容器使用的镜像
docker image prune -a

# 删除已停止的容器
docker container prune

# 删除构建缓存
docker builder prune
```

`docker system prune -a` 会同时删除未使用的镜像、已停止的容器和未使用的网络；加上 `--volumes` 还会删除没有被容器使用的匿名数据卷（anonymous volumes），数据卷里可能有数据库文件，执行前要确认。

## 📦 开发工具缓存

```shell
# pnpm：删除没有被任何项目引用的包
pnpm store prune

# npm：清空下载缓存
npm cache clean --force

# conda：删除索引缓存、锁文件、包缓存里没被使用的包、下载的压缩包和日志文件
conda clean --all -y

# Gradle：先关闭 Gradle 构建和 IDE，再删除缓存
rm -rf ~/.gradle/caches
```

JetBrains IDE 的旧版本数据需要手动确认版本：

```shell
# 查看缓存和旧版本目录的占用
find ~/.cache/JetBrains ~/.local/share/JetBrains -mindepth 1 -maxdepth 1 -type d -exec du -sh {} + 2>/dev/null | sort -h
```

只删除已经卸载的 IDE 版本对应的目录。`~/.config/JetBrains` 里是当前 IDE 的设置，不要删除。

## 🔍 大文件与重复文件

```shell
# 主目录下大于 500M 的文件，按大小从大到小排列
find ~ -xdev -type f -size +500M -printf '%s\t%p\n' 2>/dev/null | sort -nr | head -20

# 带可读单位
find ~ -xdev -type f -size +500M -printf '%s\t%p\n' 2>/dev/null | sort -nr | head -20 | numfmt --field=1 --to=iec
```

查找重复文件：

```shell
# 安装 fdupes
sudo pacman -S fdupes

# 只列出重复文件，不删除
fdupes -r ~

# 逐组确认保留哪个文件后删除
fdupes -rd ~
```

内容完全相同的文件不代表可以删除。项目里的测试数据、备份和模板经常故意保留多份，删除前逐组确认。

## ✅ 建议的清理顺序

1. 用 `paccache -r` 和 `paccache -ruk0` 清理 pacman 缓存。
2. 用 `journalctl --rotate --vacuum-time=14d` 限制日志。
3. 检查 `pacman -Qtdq`，确认内核和驱动相关包不会被误删后，再删除孤立包。
4. 用 `systemd-tmpfiles --clean` 清理临时文件，按需清理 `~/.cache`。
5. 清理回收站、崩溃转储和不再使用的开发工具缓存。
6. 最后检查大文件和重复文件。
