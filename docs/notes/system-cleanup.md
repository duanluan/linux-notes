# System Cleanup

Over time, disk space is mostly taken up by package caches, the systemd journal, temporary files, the trash, and developer tool caches. The commands below are grouped by category. Check each directory and its size before deleting anything.

**Notes:**

- After cleaning the pacman cache, old versions outside the retained range cannot be used for an offline downgrade and must be downloaded again.
- Review orphan packages, large files, and duplicate files one by one before deleting them. Do not pipe the whole list into a removal command without looking at it.
- Close browsers, IDEs, and build tasks before cleaning their caches.
- Do not delete system directories with a broad `rm -rf`; follow the per-category commands below.

## 📊 Check Disk Usage

```shell
# used and free space on each partition
df -h

# size of each top-level directory in the home directory, largest last
du -h --max-depth=1 ~ 2>/dev/null | sort -h

# browse the home directory layer by layer (arrow keys to enter, q to quit)
sudo pacman -S ncdu
ncdu ~

# size of each directory under /var, where the pacman cache and journal live
sudo du -h --max-depth=1 /var 2>/dev/null | sort -h
```

## 📦 Pacman Cache

`/var/cache/pacman/pkg` stores downloaded packages. Reinstalling the same version or downgrading uses these files directly, without downloading again. `paccache` comes from `pacman-contrib` and keeps a chosen number of versions per package.

```shell
# install paccache
sudo pacman -S pacman-contrib

# check the cache size
sudo du -sh /var/cache/pacman/pkg

# dry run: list the packages that would be removed, delete nothing
paccache -d

# keep the 3 most recent versions of each package
sudo paccache -r

# remove every cached version of packages that are no longer installed
sudo paccache -ruk0
```

`pacman -Sc` keeps only the cached copy whose version matches the installed one, so old versions and the cache of uninstalled packages are both removed; `pacman -Scc` empties the whole cache directory, including versions of installed packages. After either command, offline downgrades are no longer possible:

```shell
# keep only the cached copy matching the installed version (old versions are removed too)
sudo pacman -Sc

# empty the entire cache, including packages that are still installed
sudo pacman -Scc
```

For regular use, `paccache -r` is enough. Only reach for `-Scc` when you really need to free a large amount of space.

## 🧹 Orphan Packages

An orphan package was installed as a dependency and is no longer required by anything. `pacman -Qtdq` lists them, but the list can include packages that are still in use but are not declared as dependencies, such as the NVIDIA driver for the current kernel, VirtualBox modules, and kernel headers.

```shell
# list orphan packages
pacman -Qtdq

# check kernel-related packages before deleting anything
pacman -Qtdq | grep -E '^linux[0-9]+'
```

The repository article [Manjaro boots to a black screen showing loadkmap short read, actually a missing NVIDIA module](../blog/2026-08-11-manjaro-nvidia-black-screen.md) records one such mistake: `linux618-nvidia-open` was removed as an orphan, and KDE could not start after the next reboot.

For a package in the list that is still needed, mark it as explicitly installed first so it does not show up again:

```shell
sudo pacman -D --asexplicit <package>
```

Then run `pacman -Qtdq` again and confirm that nothing you want to keep is left before removing anything. The command below removes every package it lists at that moment; xargs does not run when the list is empty:

```shell
pacman -Qtdq | xargs -r sudo pacman -Rns
```

## 🗒️ systemd Journal

```shell
# check journal disk usage
journalctl --disk-usage

# keep only the last 14 days
sudo journalctl --rotate --vacuum-time=14d

# or cap the journal at 1G
sudo journalctl --rotate --vacuum-size=1G
```

The commands above only process archived journal files; `--rotate` archives the files being written first so they are cleaned as well. To enforce a limit permanently, edit `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=1G
MaxRetentionSec=14day
```

```shell
# restart the journal service
sudo systemctl restart systemd-journald
```

## 🗂️ Temporary Files

Manjaro mounts `/tmp` as tmpfs by default (on this machine the entry is in `/etc/fstab`), so files there consume memory rather than disk. `/var/tmp` lives on disk and survives a reboot.

```shell
# check usage and mount type
du -sh /tmp /var/tmp
findmnt -T /tmp
findmnt -T /var/tmp

# clean by the tmpfiles.d rules: /tmp keeps 10 days, /var/tmp keeps 30 days
sudo systemd-tmpfiles --clean

# check whether the automatic cleanup timer is enabled
systemctl status systemd-tmpfiles-clean.timer
```

To remove only top-level entries under `/var/tmp` older than 7 days, list them first and delete after confirming. This deletes earlier than the 30-day system rule, and what it removes cannot be recovered:

```shell
# list only, delete nothing
sudo find /var/tmp -mindepth 1 -maxdepth 1 -mtime +7 -print

# delete after confirming
sudo find /var/tmp -mindepth 1 -maxdepth 1 -mtime +7 -exec rm -rf -- {} +
```

Do not empty `/tmp` while programs are running; some of them are using files there. Cleaning by file age with `systemd-tmpfiles --clean` is safer.

## 🧑‍💻 User Cache

`~/.cache` holds caches for browsers, IDEs, the desktop environment, and command-line tools. Check the size of each directory and remove only the ones you are sure can be regenerated.

```shell
# size of each directory under ~/.cache: the 20 largest, largest last
du -sh ~/.cache/* 2>/dev/null | sort -h | tail -20

# thumbnail cache; images will be thumbnailed again when opened
find ~/.cache/thumbnails -mindepth 1 -delete 2>/dev/null

# list top-level cache directories with no entries added or removed for 30 days, together with the date of the newest file inside
# A directory's modification time only changes when entries are added or removed directly in it; rewriting files inside does not
# update it, so go by the date column. An empty date means the directory holds no files.
find ~/.cache -mindepth 1 -maxdepth 1 -type d -mtime +30 -exec sh -c 'for d; do printf "%s\t%s\n" "$(find "$d" -type f -printf "%TY-%Tm-%Td\n" 2>/dev/null | sort | tail -1)" "$d"; done' sh {} + | sort
```

Delete directories by name, one at a time, only when the date is also older than 30 days (or empty) and you are sure the directory can be regenerated:

```shell
rm -rf -- ~/.cache/<directory>
```

Do not delete the whole `~/.cache` directory. Some programs keep login state, window layout, or index data there, and deleting the cache of a running program can make it exit with an error.

## 🗑️ Trash

```shell
# check trash usage
du -sh ~/.local/share/Trash

# empty the trash
gio trash --empty
```

## 💥 Crash Dumps

```shell
# list crash records
coredumpctl list

# check the size of the dump files
sudo du -sh /var/lib/systemd/coredump 2>/dev/null

# remove all dump files
sudo find /var/lib/systemd/coredump -mindepth 1 -delete 2>/dev/null
```

Crash dumps are used to analyze why a program crashed. Remove them only after confirming they are no longer needed.

## 🐳 Docker

```shell
# show how much space images, containers, and build cache use
docker system df

# remove images not used by any container
docker image prune -a

# remove stopped containers
docker container prune

# remove build cache
docker builder prune
```

`docker system prune -a` also removes unused images, stopped containers, and unused networks. Adding `--volumes` also removes anonymous volumes not used by any container; a volume may contain database files, so confirm before running it.

## 📦 Developer Tool Caches

```shell
# pnpm: remove packages not referenced by any project
pnpm store prune

# npm: clear the download cache
npm cache clean --force

# conda: remove index caches, lock files, unused packages in the package caches, downloaded tarballs, and log files
conda clean --all -y

# Gradle: close Gradle builds and the IDE before removing the cache
rm -rf ~/.gradle/caches
```

JetBrains IDE data from old versions must be checked by version:

```shell
# check the size of cache and old-version directories
find ~/.cache/JetBrains ~/.local/share/JetBrains -mindepth 1 -maxdepth 1 -type d -exec du -sh {} + 2>/dev/null | sort -h
```

Remove only the directories that belong to IDE versions you have uninstalled. `~/.config/JetBrains` contains the settings for the current IDE; do not delete it.

## 🔍 Large and Duplicate Files

```shell
# files over 500M in the home directory, largest first
find ~ -xdev -type f -size +500M -printf '%s\t%p\n' 2>/dev/null | sort -nr | head -20

# with human-readable sizes
find ~ -xdev -type f -size +500M -printf '%s\t%p\n' 2>/dev/null | sort -nr | head -20 | numfmt --field=1 --to=iec
```

Find duplicate files:

```shell
# install fdupes
sudo pacman -S fdupes

# list duplicates only, delete nothing
fdupes -r ~

# confirm which file to keep in each group, then delete the rest
fdupes -rd ~
```

Identical files are not automatically safe to delete. Test data, backups, and templates in projects are often intentionally kept in multiple copies. Confirm group by group before deleting.

## ✅ Suggested Order

1. Clean the pacman cache with `paccache -r` and `paccache -ruk0`.
2. Limit the journal with `journalctl --rotate --vacuum-time=14d`.
3. Check `pacman -Qtdq`, make sure kernel and driver packages will not be removed by mistake, then remove the orphan packages.
4. Clean temporary files with `systemd-tmpfiles --clean`, and clean `~/.cache` as needed.
5. Empty the trash, remove crash dumps, and clean developer tool caches you no longer use.
6. Finally, check large files and duplicate files.
