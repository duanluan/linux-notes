# 工具类

## Geekbench 6：性能测试跑分

一款跨平台基准测试工具。

![](https://www.geekbench.com/img/rosedale/macos-result.png)

[Downloading Geekbench 6 for Linux](https://www.geekbench.com/download/linux/)

```shell
paru -S geekbench
geekbench
```

## FlClash

A multi-platform proxy client based on ClashMeta,simple and easy to use, open-source and ad-free.

![](https://raw.githubusercontent.com/chen08209/FlClash/refs/heads/main/snapshots/desktop.gif)

[Releases · chen08209/FlClash](https://github.com/chen08209/FlClash/releases)

```shell
paru -S flclash-bin
```

- 如果主要使用`TUN`模式，更推荐`FlClash`。自己使用过程中发现，`Clash Verge`即使开启了`TUN`，`IDEA`的`AI Assistant`里安装`codex`依然极慢，表现得像没有走代理；终端里登录`codex`授权页面时还会报错：`Token exchange failed: token endpoint returned status 403 Forbidden`。
- 安装配置订阅后，需要在`仪表盘`右下角点击启用，或在`工具`-`应用程序`中勾选`自动运行`。

## Clash Verge

A Clash Meta GUI based on Tauri.

![](https://raw.githubusercontent.com/clash-verge-rev/clash-verge-rev/dev/docs/preview_dark.png)

[Releases · clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev/releases)

```shell
paru -S clash-verge-rev-bin
```

- 解决界面白屏：开始菜单搜索`Clash Verge`，右键`编辑应用程序`，在 KDE 菜单编辑器对应软件的`常规`-`环境变量`中添加`WEBKIT_DISABLE_DMABUF_RENDERER=1`，保存后打开软件。

## Clash Party

一个更易用的代理客户端。

![](https://raw.githubusercontent.com/mihomo-party-org/clash-party/refs/heads/smart_core/images/preview.jpg)

[Releases · mihomo-party-org/clash-party](https://github.com/mihomo-party-org/clash-party/releases)

```shell
paru -S clash-party-bin
```

## Stelliberty

一款采用 Flutter 和 Rust 构建的现代跨平台 Clash 客户端，采用独特的 MD3M（Material Design 3 Modern）视觉风格。

![](https://raw.githubusercontent.com/Kindness-Kismet/Stelliberty/refs/heads/main/.github/screenshots/home-page-light.jpg)

[Kindness-Kismet/Stelliberty - GitHub](https://github.com/Kindness-Kismet/Stelliberty)

```shell
paru -S stelliberty-bin
```

## Clash Mi

Clash Mi 是内置 clash mihomo 内核的移动端代理工具. 开源、完全免费。

![](https://clashmi.app/assets/demo01.C4B0Jq5C.png)

[Download Clash Mi/下载Clash Mi | Clash Mi Project](https://clashmi.app/download)

```shell
paru -S clash-mi
```

## Koala Clash

一款基于 Electron 的现代图形用户界面客户端，专为在 Windows、macOS 和 Linux 系统上运行而设计，旨在提供量身定制的代理体验。

![](https://raw.githubusercontent.com/coolcoala/koala-clash/main/docs/preview.png)

[Releases · coolcoala/koala-clash](https://github.com/coolcoala/koala-clash/releases)

```shell
paru -S koala-clash-bin
```

## proxychains

通过在应用程序与网络之间插入代理链，允许用户将所有流量通过指定的代理服务器进行转发，实现隐匿性和访问受限网络的目的。

安装 proxychains-ng：
```shell
sudo pacman -S proxychains-ng
```

在配置文件`/etc/proxychains.conf`末尾 [ProxyList] 后注释默认代理并添加新代理。
```shell
sudo nano /etc/proxychains.conf
```
```conf
[ProxyList]
socks5 127.0.0.1 7897
```

## nc

`nc`（netcat）可以用于检查 TCP/UDP 服务、临时收发文本、排查本机或远程网络服务。

```shell
# 安装
sudo pacman -S openbsd-netcat

# 安装后确认
nc -h

# 检查 TCP 服务是否可连接
nc -vz -w 2 127.0.0.1 22
nc -vz -w 2 example.com 80

# 本机 TCP 收发测试：
# 终端 1：监听 9000
nc -lv 127.0.0.1 9000
# 终端 2：发送文本
echo "hello nc" | nc -N 127.0.0.1 9000

# 本机 UDP 收发测试：
# 终端 1：监听 UDP 9001
nc -luv 127.0.0.1 9001
# 终端 2：发送文本
echo "hello udp" | nc -u -w 1 127.0.0.1 9001
```

## Hysteria2

基于 QUIC 的代理工具，配合 Brutal 拥塞控制，在丢包高的国际线路上比走 TCP 的代理快且稳。

[Hysteria](https://github.com/HyNetworks/hysteria)

```shell
# 方式一：临时设置代理
$ export http_proxy=127.0.0.1:7897
$ export https_proxy=127.0.0.1:7897
# 方式二：使用 proxychains -q 开头
```

- 服务端

  ```shell
  # 官方脚本安装二进制，并配置 systemd 服务 hysteria-server.service
  $ bash <(curl -fsSL https://get.hy2.sh/)
  # 卸载
  $ bash <(curl -fsSL https://get.hy2.sh/) --remove

  # 生成自签证书：证书里必须带 SAN，只写 CN 过不了 TLS 校验
  $ openssl req -x509 -nodes -newkey rsa:2048 -days 3650 \
      -keyout /etc/hysteria/server.key -out /etc/hysteria/server.crt \
      -subj "/CN=www.bing.com" -addext "subjectAltName=DNS:www.bing.com"

  # 装完只生成示例配置，要自己写 /etc/hysteria/config.yaml
  $ nano /etc/hysteria/config.yaml
  ```

  ```yaml
  # 默认监听 UDP 443
  listen: :443

  tls:
    cert: /etc/hysteria/server.crt
    key: /etc/hysteria/server.key

  auth:
    type: password
    password: 改成强密码

  obfs:
    type: salamander
    salamander:
      password: 改成混淆密码

  quic:
    # 线路丢 UDP 大包（1300 字节以上）时，关掉路径 MTU 探测、把包固定在 1200，握手成功率明显变好
    disablePathMTUDiscovery: true

  masquerade:
    # 伪装：让 443 上的普通 HTTP 请求得到像正常网站一样的响应；不需要可整段删掉
    type: proxy
    proxy:
      url: https://news.ycombinator.com/
      rewriteHost: true
  ```

  ```shell
  $ systemctl enable --now hysteria-server.service
  $ systemctl restart hysteria-server.service    # 每次改完配置执行
  $ journalctl --no-pager -e -u hysteria-server.service
  ```

- 客户端

  平时不用单独跑客户端，把节点加进 Clash Party 即可（见下）。单独跑时的最小配置：

  ```yaml
  # config.yaml
  server: 1.2.3.4:443
  auth: 改成服务端密码

  tls:
    sni: www.bing.com        # 和证书里的 CN、SAN 一致
    insecure: true           # 自签证书必须；少了它标准校验先失败，走不到 pinSHA256
    pinSHA256: 改成证书指纹   # 证书原始字节 sha256 的十六进制，冒号可带可不带

  obfs:
    type: salamander
    salamander:
      password: 改成混淆密码

  bandwidth:
    up: 20 mbps
    down: 100 mbps           # 按线路实测填，填大了反而掉速

  quic:
    disablePathMTUDiscovery: true

  socks5:
    listen: 127.0.0.1:1082
  ```

  ```shell
  # 证书指纹取法
  $ openssl x509 -noout -fingerprint -sha256 -in /etc/hysteria/server.crt
  ```

  - 只写 `pinSHA256` 不写 `insecure: true` 时，自签证书会先报 `x509: certificate signed by unknown authority`，走不到 pin 校验。

- 添加到 Clash Party（以它为例，其他 Clash 客户端同理）

  远程订阅每次更新会覆盖手动加的节点，所以用 JavaScript 覆写把节点注入订阅：

  ```js
  function main(config) {
    const name = "🏠自建-HY2";
    config.proxies = config.proxies || [];
    config.proxies.push({
      name: name,
      type: "hysteria2",
      server: "1.2.3.4",
      port: 443,
      password: "改成服务端密码",
      sni: "www.bing.com",
      fingerprint: "改成证书指纹",   // 证书锁定，作用等同客户端的 pinSHA256，取法见上
      obfs: "salamander",
      "obfs-password": "改成混淆密码",
      up: "20 Mbps",
      down: "100 Mbps",
    });
    // 把节点加到每个代理组的最前面
    for (const group of config["proxy-groups"] || []) {
      group.proxies = [name].concat(group.proxies || []);
    }
    return config;
  }
  ```

  1. 左侧菜单`覆写`→`新建`→`新建 JavaScript`，名称随意，粘贴上面的脚本后保存；
  2. 左侧`配置`→在订阅卡片上右键→`编辑信息`→点`添加覆写`→选刚建的覆写→保存；覆写卡片上开`全局启用`可对所有订阅生效；
  3. 左侧`代理`，在代理组里选`🏠自建-HY2`，点一下测延迟；
  4. `日志`页没有红色报错、延迟有数值就通了。若日志报 TLS 或 fingerprint 相关的错，把脚本里 `fingerprint` 那行换成 `"skip-cert-verify": true` 先用。

- 踩过的坑
  - 证书只写 CN 不带 SAN，Go 的 TLS 校验不认，握手直接失败。
  - 客户端 `bandwidth.down` 不是越大越好：实测 100 mbps 最好，150 mbps 反而掉速。
  - UDP 丢包高的线路上握手偶尔超时属正常，客户端自动重连即可；晚高峰丢包会明显变高、速度下降。

## Wine

Wine 不进行模拟、转译或虚拟化，而是通过直接提供一组 Win32 API 的对应实现来运行 Windows 应用程序。

```shell
sudo pacman -Syu wine wine-mono wine-gecko winetricks
```
- wine-mono：Wine 的 Mono 组件，允许在 Wine 环境中运行基于 .NET 的应用程序。
- wine_gecko：Wine 的 Gecko 组件，提供对基于 HTML 的应用程序
- winetricks：Wine 的辅助脚本，简化了安装和配置 Windows 应用程序和组件的过程。

```shell
# 指定 Wine 前缀目录，否则默认为 ~/.wine
export WINEPREFIX=~/.wine-xxx
# 初始化 Wine 容器并设置
winecfg
# 安装中文字体支持
proxychains -q winetricks cjkfonts
```

Wine 设置，`应用程序`可以切换`Windows 版本`，`显示`-`屏幕分辨率`调大以适应本机分辨率。

![](../assets/20250309231350.png)
![](../assets/20250309231516.png)

## Proton-GE-Custom

Proton-GE 是 Proton 的“瑞士军刀”版本。如果 Steam Deck 或 Linux 上的官方 Proton 无法运行某个游戏，或者过场动画黑屏（通常是编码问题），切换到 Proton-GE 通常能解决问题。

```shell
paru -S proton-ge-custom-bin
```

## Wine 运行器

Wine运行器是一个能让Linux用户更加方便地运行Windows应用的程序。原版的 Wine 只能使用命令操作，且安装过程较为繁琐，对小白不友好。于是该运行器为了解决该痛点，内置了对Wine图形化的支持、Wine 安装器、微型应用商店、各种Wine工具、自制的Wine程序打包器、运行库安装工具等。

![](https://storage.deepin.org/thread/202210022215217037_%E6%88%AA%E5%9B%BE_%E9%80%89%E6%8B%A9%E5%8C%BA%E5%9F%9F_20221002221112.png)

星火应用商店下载并安装[Wine运行器](spk://store/tools/spark-deepin-wine-runner)。

## VMware Workstation Pro

VMware Workstation Pro 是一款功能强大的虚拟化软件，允许用户在单一物理机上创建和运行多个虚拟机，支持多种操作系统，适用于开发、测试和生产环境。

[如何在 Linux 上下载和安装 VMware Workstation Pro 免费版 - 系统极客](https://www.sysgeek.cn/install-vmware-workstation-pro-on-linux/)

[注册 Broadcom](https://profile.broadcom.com/web/registration) 账号，用邮箱作用户名登录。

[Free Downloads - Support Portal - Broadcom support portal](https://support.broadcom.com/group/ecx/free-downloads) 搜索“VMware Workstation Pro”后下载 Linux 版。

```shell
# 方法一
chmod u+x VMware-Workstation-Full-17.6.3-24583834.x86_64.bundle
sudo ./VMware-Workstation-Full-17.6.3-24583834.x86_64.bundle

# 方法二
paru -S vmware-keymaps vmware-workstation
```

安装过程中“VMware's Customer Experience Improvement Program ("CEIP")”可以选 No。

---

- 安装 [open-vm-tools](https://github.com/vmware/open-vm-tools) 增强虚拟机：
  ```shell
  sudo pacman -S open-vm-tools
  ```

- Could not connect 'Ethernet0' to virtual network '/dev/vmnet8'

  ```shell
  sudo systemctl enable --now vmware-networks
  ```

- Fail Network configuration is missing. Ensure that /etc/vmware/networking exists
  ```shell
  systemctl enable --now vmware-networks-configuration.service
  ```

## VirtualBox

VirtualBox 是一款开源的虚拟化软件，允许用户在不同操作系统上创建和运行虚拟机，支持跨平台使用，适用于开发、测试和学习。

[Linux_Downloads – Oracle VirtualBox](https://www.virtualbox.org/wiki/Linux_Downloads)
[Downloads – Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)

```shell
# 查看内核版本
$ uname -r
6.12.48-1-MANJARO

# 安装 VirtualBox，选择指定内核版本的 extra，此处为 linux612-virtualbox-host-modules
$ sudo pacman -S virtualbox
:: 有 14 个软件包可提供 VIRTUALBOX-HOST-MODULES ：
:: 软件仓库 extra
   1) linux510-virtualbox-host-modules  2) linux515-virtualbox-host-modules
   3) linux54-virtualbox-host-modules  4) linux61-rt-virtualbox-host-modules
   5) linux61-virtualbox-host-modules  6) linux612-rt-virtualbox-host-modules
   7) linux612-virtualbox-host-modules  8) linux615-rt-virtualbox-host-modules
   9) linux616-rt-virtualbox-host-modules  10) linux616-virtualbox-host-modules
   11) linux617-virtualbox-host-modules  12) linux66-rt-virtualbox-host-modules
   13) linux66-virtualbox-host-modules  14) virtualbox-host-dkms
输入某个数字 ( 默认=1 ): 7

# 加载到内核，否则会报错“Kernel driver not installed (rc=-1908)”
$ sudo modprobe vboxdrv

# 安装 VirtualBox 扩展包（可选，但建议安装以支持 USB 2.0/3.0、RDP 等功能）
paru -S virtualbox-ext-oracle
```

---

- `不能枚举 USB 设备`：

  ```shell
  sudo usermod -aG vboxusers $USER
  ```
  运行后需要重启电脑生效。


- `不显示 USB 设备`：

  ```shell
  # 添加 usbfs 用户组（virtualbox 装完成后会有 vboxusers 和　vboxsf）
  sudo groupadd usbfs
  # 将用户添加到 vboxusers、usbfs 组
  sudo usermod -aG vboxusers $USER
  sudo usermod -aG usbfs $USER
  ```
  参考：[使用VirtualBox时，怎么支持USB - 简书](https://www.jianshu.com/p/de430444a8ae)


- `VirtualBox can't enable the AMD-V extension`：

  ```shell
  # 移除 KVM 模块
  sudo rmmod kvm_amd
  sudo rmmod kvm
  # 将 kvm 和 kvm_amt 加入黑名单模块列表
  echo "blacklist kvm" | sudo tee /etc/modprobe.d/blacklist.conf
  echo "blacklist kvm_amd" | sudo tee -a /etc/modprobe.d/blacklist.conf
  sudo update-initramfs -u
  ```
  参考：[VirtualBox can't enable the AMD-V extension | 一张假钞的真实世界](https://www.zhangjc.com/2025/01/20/VirtualBox-can-t-enable-the-AMD-V-extension/)


- `Cannot register the hard disk 'xxx.vdi' {new_uuid} because a hard disk 'xxx.vid' with UUID {old_uuid} already exists`.

  ```shell
  # 释放硬盘介质
  vboxmanage closemedium disk old_uuid
  ```
  参考：[修复 VirtualBox 中 “UUID 的硬盘已存在” 问题 - Linux-Terminal.com](https://cn.linux-terminal.com/?p=4755)


- `VT-x is being used by another hypervisor (VERR_VMX_IN_VMX_ROOT_MODE)`.

  `VirtualBox can't operate in VMX root mode. Please disable the KVM kernel extension, recompile your kernel and reboot (VERR_VMX_IN_VMX_ROOT_MODE).`

  Linux 内核自带的 KVM (Kernel-based Virtual Machine) 模块抢占了 CPU 的虚拟化硬件资源（VT-x/AMD-V），导致 VirtualBox 无法进入 VMX Root Mode。

  ```shell
  # 先确认是否已经加载 KVM 模块
  lsmod | grep -E '^(kvm|kvm_intel|kvm_amd)'

  # 如果没有正在运行 QEMU / libvirt / GNOME Boxes / Android Emulator 等依赖 KVM 的程序，可以临时卸载 KVM 模块后再启动 VirtualBox
  # Intel CPU
  sudo modprobe -r kvm_intel kvm
  # AMD CPU
  sudo modprobe -r kvm_amd kvm

  # 如果系统升级后每次重启都会自动加载 KVM，且本机主要使用 VirtualBox，可以把 KVM 加入黑名单
  sudo tee /etc/modprobe.d/disable-kvm-for-virtualbox.conf > /dev/null <<'EOF'
  blacklist kvm
  blacklist kvm_intel
  blacklist kvm_amd
  EOF
  # 重新生成所有已安装内核的 initramfs 启动镜像
  sudo mkinitcpio -P
  # 重启
  sudo reboot

  # 如果之后要重新使用 QEMU / libvirt / GNOME Boxes / Android Emulator
  sudo rm /etc/modprobe.d/disable-kvm-for-virtualbox.conf
  sudo mkinitcpio -P
  sudo reboot
  ```

## Docker + Docker Buildx + Docker Compose + lazydocker + Portainer


- **Docker** + **Docker Buildx** + **Docker Compose**
  ```shell
  # 更新系统并安装 Docker + Docker Buildx + Docker Compose
  sudo pacman -Syu --noconfirm docker docker-buildx docker-compose
  # 启动 Docker 服务并设置为开机自启
  sudo systemctl enable --now docker
  # 将当前用户添加到 docker 用户组，以便无需 sudo 即可运行 docker 命令
  sudo usermod -aG docker $USER
  ```

  [Install Portainer CE | Portainer Documentation](https://docs.portainer.io/start/install-ce/server/docker/linux)

  镜像加速请看：[Docker 使用笔记问题答疑及 WSL2 相关 - duanluan 的博客](https://blog.zhjh.top/?p=io0ETi1lKgEyKR0OcDZgS)


- **lazydocker**

  一个用于 docker 和 docker-compose 的简单终端 UI，使用 Go 语言和 gocui 库编写。

  ![](https://raw.githubusercontent.com/jesseduffield/lazydocker/master/docs/resources/demo3.gif)
  [Releases · jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker/releases)

  ```shell
  paru -S lazydocker-bin
  ```


- **Portainer**

  Docker 可视化管理面板，简单、直观的 Docker 管理界面，让容器编排更轻松。

  [Releases · portainer/portainer](https://github.com/portainer/portainer/releases)

  ```shell
  # 创建 Portainer 存储数据库的卷
  sudo docker volume create portainer_data
  # 启动 Portainer
  proxychains sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:lts
  ```

  打开 [https://localhost:9443/](https://localhost:9443/) 初始化管理员账号。


## WinBoat：无缝运行 Windows 应用

在 Linux 上运行 Windows 应用程序，实现无缝集成。

![](https://www.winboat.app/_astro/feat_dash.dIVh_myb.webp)

[WinBoat - Run Windows Apps on Linux with Seamless Integration](https://www.winboat.app/)

```shell
# 安装 WinBoat
paru -S winboat-bin
```

### WinBoat Pre-Requisites

- **BIOS 开启虚拟化（SVM/VT-x）**

  开启方式各不相同，可以先参考主板说明书或网络搜索具体型号的开启方法。

  进入 BIOS：重启电脑，按下开机键后连按 F2 或 Del（或在终端执行`systemctl reboot --firmware-setup`）。

  修改设置： 找到 Advanced -> CPU Configuration。将`SVM Mode (AMD)`或`Intel Virtualization Technology`设置为`Enabled`。


- **Docker**：根据上面 Docker 部分安装并启动 Docker 服务。
- **FreeRDP**：`sudo pacman -S freerdp`。
- **配置用户权限**

  为了让 WinBoat（以及作为普通用户的你）能直接调用 Docker 和 KVM，必须配置用户组。

  ```shell
  # 创建 kvm 组（通常已存在，以防万一）
  sudo groupadd -f kvm
  
  # 将当前用户加入 docker 和 kvm 组
  sudo usermod -aG docker $USER
  sudo usermod -aG kvm $USER
  
  # 刷新设备权限规则
  sudo udevadm trigger
  
  # 重启电脑使用户组变更生效
  sudo reboot
  ```


- **手动安装 Docker Compose v2**

  Docker Compose 版本号已经是 v5 了，WinBoat 要求 v2 版本。在 [Releases · docker/compose](https://github.com/docker/compose/releases) 查看 v2 最后版本为`v2.40.3`。

  ```shell
  # 创建 Docker CLI 插件目录
  mkdir -p ~/.docker/cli-plugins
  # 下载官方编译好的二进制文件
  curl -SL https://github.com/docker/compose/releases/download/v2.40.3/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
  # 赋予可执行权限
  chmod +x ~/.docker/cli-plugins/docker-compose
  # 验证版本
  $ docker compose version
  Docker Compose version v2.40.3
  ```


- **强制加载 KVM 内核模块**

  ```shell
  # 手动加载模块（立即生效），如果你是 Intel CPU，请将 kvm_amd 换成 kvm_intel
  sudo modprobe kvm_amd
  # 设置开机自动加载（持久化），使用 tee 命令以 root 权限写入文件
  echo "kvm_amd" | sudo tee /etc/modules-load.d/winboat_kvm.conf
  # 推荐重启电脑确保生效
  sudo reboot
  ```

- **最终验证并安装系统**

  ```shell
  # 检查用户组是否包含 docker 和 kvm
  $ groups
  
  # 检查 KVM 模块
  $ lsmod | grep kvm
  kvm_amd               241664  4
  kvm                  1384448  3 kvm_amd
  irqbypass              12288  1 kvm
  ccp                   184320  1 kvm_amd
  ```
  重启 WinBoat 软件，查看启动要求是否全部通过，然后按提示安装 Windows 系统镜像。

### 自定义 ISO 镜像安装

**注意**：最终没成功，WinBoat Guest API 一会儿好一会儿 Offline，Apps 点击无效。

在 WinBoat（以及大多数基于 QEMU/KVM 的 Windows 容器）中，默认的磁盘控制器类型是 **VirtIO**，而精简版 ISO 通常不包含 VirtIO 驱动，导致安装程序“看不见”硬盘。

解决方法是，将 VirtIO 驱动打包进 ISO 中。

```shell
# -----------------------------------------------------------------------------
# 步骤一：环境准备与驱动获取
# 说明：我们需要安装解压工具、ISO 打包工具以及制作 UEFI 引导镜像所需的 DOS 工具。
# 同时，需要从 Fedora 官方获取最新的 VirtIO 驱动（解决“找不到硬盘”的核心）。
# -----------------------------------------------------------------------------

# 1. 安装必要工具
# 7zip: 解压 Windows ISO
# libisoburn: 提供 xorriso 命令用于打包
# mtools/dosfstools: 用于后续手动制作 efisys.bin 引导镜像
sudo pacman -S 7zip libisoburn mtools dosfstools

# 2. 创建工作目录结构
mkdir -p ~/win11_mod/drivers
cd ~/win11_mod

# 3. 下载 VirtIO 驱动 ISO (Fedora 官方源)
# 如果下载慢，也可以手动下载后上传到该目录
wget https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

# 4. 提取关键驱动
# 我们只需要 w11 (Windows 11) 的 amd64 版本。
# 必须提取的三个核心驱动：
# - NetKVM: 网络适配器 (解决无法上网)
# - viostor: 存储控制器 (解决找不到硬盘)
# - vioscsi: SCSI 控制器 (增强兼容性，部分环境识别硬盘需要此驱动)
7z x virtio-win.iso -o./temp_drivers
cp -r temp_drivers/NetKVM/w11/amd64/* ./drivers/
cp -r temp_drivers/viostor/w11/amd64/* ./drivers/
cp -r temp_drivers/vioscsi/w11/amd64/* ./drivers/

# 5. 清理临时下载文件，保持工作区整洁
rm -rf temp_drivers virtio-win.iso


# -----------------------------------------------------------------------------
# 步骤二：解压系统镜像并注入驱动
# 说明：将原版/精简版 Windows ISO 解压，并将上一步准备好的 drivers 文件夹放入其中。
# -----------------------------------------------------------------------------

# 1. 创建 ISO 内容目录
mkdir -p ~/win11_mod/iso_content

# 2. 解压 Windows ISO 到目录
# 【重要警告】：7z 的 -o 参数后必须紧跟路径（无空格）。
# 且在 -o 后使用 ~ (波浪号) 可能会导致 shell 扩展失败，强烈建议使用【绝对路径】。
# 请将下面的 ISO 路径替换为你实际的下载路径。
7z x "/home/duanluan/Downloads/纯净版win11.iso" -o/home/duanluan/win11_mod/iso_content

# 3. 将驱动文件夹复制到解压后的系统根目录
# 这样在安装界面点击“浏览”时，可以直接在光盘根目录看到 drivers 文件夹
cp -r ~/win11_mod/drivers ~/win11_mod/iso_content/


# -----------------------------------------------------------------------------
# 步骤三：修复 UEFI 引导（关键步骤）
# 说明：很多精简版 ISO 为了极致体积，删除了光盘引导文件（只保留了 U 盘启动结构）。
# 我们需要手动生成一个 efisys.bin 引导镜像，否则 WinBoat 无法从 ISO 启动。
# -----------------------------------------------------------------------------

# 1. 创建一个 2.88MB 的空镜像文件
dd if=/dev/zero of=efisys.bin bs=1024 count=2880
# 2. 格式化为 FAT12 文件系统
mkfs.vfat efisys.bin
# 3. 在镜像内创建 EFI 目录结构
mmd -i efisys.bin ::/EFI
mmd -i efisys.bin ::/EFI/BOOT
# 4. 将系统原本的 bootx64.efi 复制到引导镜像中
# 注意：路径大小写可能不同，建议先用 find 确认一下
# find ./iso_content -iname "bootx64.efi"
mcopy -i efisys.bin iso_content/EFI/BOOT/bootx64.efi ::/EFI/BOOT/BOOTX64.EFI
# 5. 将制作好的引导镜像放入 ISO 内容目录中（必须放进去，xorriso 才能读取）
mv efisys.bin ./iso_content/


# -----------------------------------------------------------------------------
# 步骤四：重新打包 ISO
# -----------------------------------------------------------------------------

# 使用 xorriso 生成支持 UEFI 启动的 ISO
# -V: 设置卷标
# -e: 指定 UEFI 引导镜像（相对于 iso_content 根目录的路径）
xorriso -as mkisofs \
  -iso-level 4 \
  -J -l -R \
  -D \
  -V "WIN11_VIRTIO" \
  -o ./win11_final.iso \
  -e efisys.bin \
  -no-emul-boot \
  -isohybrid-gpt-basdat \
  ./iso_content

# 此时，当前目录下生成的 win11_final.iso 即为成品。
```

WinBoat 安装时选择`~/win11_mod/win11_final.iso`，在 Installation 界面点击 **in your browser** 打开 **QWMU (windows) - noVNC**。

手动安装 Windows 系统时找不到磁盘，`加载驱动程序`，选择`D:\drivers`目录，确定后选择`Red Hat VirtIO SCSI pass-through controller`，下一步就能看到磁盘。

Windows 安装完成进入桌面后，打开**设备管理器**，找到带有黄色感叹号的**以太网控制器**，右键**更新驱动程序**，选择**浏览我的电脑以查找驱动程序**，选择`D:\drivers`目录，提示成功安装`Red Hat VirtIO Ethernet Adapter`。

在 Windows 中浏览器打开`https://github.com/TibixDev/winboat/releases` ，下载`winboat-guest-server.zip`，将其中文件解压到`C:\Program Files\WinBoat`目录下，双击打开`RDPApps.reg`，右键管理员运行`install.bat`。

关闭 WinBoat 重新打开，理论上可以正常运行。

## 安卓模拟器 麟卓卓奕

[下载 | 北京麟卓信息科技有限公司](https://www.linzhuotech.com/Product/download) 下载。

```shell
tar xvf xDroidInstall-x86_64-v13.2.380-20250306.tar.xz
./xDroidInstall-x86_64-v13.2.380-20250306.run
```

## Sublime Text

[Linux Package Manager Repositories - Sublime Text](https://www.sublimetext.com/docs/linux_repositories.html)

```shell
paru -S sublime-text-4
```

- [Sublime Text 使用记录](https://blog.zhjh.top/?p=d42feMmERGrK8UUTXUWqu)

## EmEditor（Wine）

适用于超大文件的快速文本编辑器。

[EmEditor (文本编辑器)](https://zh-cn.emeditor.com/)

```shell
# 安装
paru -S emeditor-wine
# 卸载
paru -Rns emeditor-wine
rm -rf ~/.wine-emeditor
```

[下载](https://ldqk.lanzouu.com/iZLF73qukwtg)`EmEditor.exe`。

```shell
emeditor_dir="$(find "$HOME/.wine-emeditor/drive_c/users" -mindepth 1 -maxdepth 1 -type d ! -name Public -exec test -d '{}/AppData/Local/Programs/EmEditor' ';' -print -quit)/AppData/Local/Programs/EmEditor"
cp -a "$emeditor_dir/EmEditor.exe" "$emeditor_dir/EmEditor.exe.bak"
cp ~/Downloads/EmEditor.exe "$emeditor_dir/EmEditor.exe"
```

鼓励大家[支持正版](https://zh-cn.emeditor.com/buy/)软件，购买正版授权不仅能获得更好的技术支持，还能为软件开发者提供持续的创新动力。

## Typora

![](https://typoraio.cn/img/screen/Group-screen.png)

[Linux - Typora 官方中文站](https://typoraio.cn/#linux)

```shell
paru -S typora-free-with-plugin
```

[Typora 1.9.3](https://download2.typoraio.cn/linux/typora_1.9.3_amd64.deb) 激活：
```shell
$ git clone https://github.com/hazukieq/Yporaject.git
$ sudo apt install cargo
$ cd Yporaject/
$ cargo build & cargo run
$ sudo cp target/debug/node_inject /usr/share/typora

$ cd /usr/share/typora/
$ sudo chmod +x node_inject
$ sudo ./node_inject
extracting node_modules.asar
adding hook.js
applying patch
packing node_modules.asar
done!

$ cd -
$ cd license-gen/
$ cargo build & cargo run
License for you: ……
```

打开 Typora，菜单栏`帮助`-`我的许可证`-`输入序列号`，邮箱随便，等待一段时间后提示“链接服务器失败，使用尝试访问国内域名进行激活？”，确认即可。

鼓励大家支持正版软件，购买正版授权不仅能获得更好的技术支持，还能为软件开发者提供持续的创新动力。

## Obsidian

从个人笔记到日记、知识库和项目管理，Obsidian 为你提供工具来产生想法并组织它们。

![](https://obsidian.md/images/screenshot-1.0-hero-combo.png)

[Download - Obsidian](https://obsidian.md/download)

```shell
paru -S obsidian-bin
```

## Pandoc

Pandoc 是一个开源的文档转换工具，支持多种文档格式之间的转换，如 Markdown、HTML、LaTeX、Word 等，广泛应用于学术写作和技术文档编写。

[Pandoc - Installing pandoc](https://pandoc.org/installing.html)

```shell
proxychains -q sudo paru -S pandoc-bin
```

## XnView MP：图像查看器

XnView MP/Classic 是一款免费的图像查看器，可轻松打开和编辑您的照片文件。这款图像查看器支持所有主流图像格式（JPEG、TIFF、PNG、GIF、WEBP、JPEG-XL、AVIF、HEIC、PSD、JPEG2000、OpenEXR、相机 RAW、PDF、DNG、CR2）。

作为图像查看器，它拥有颜色调整、图像大小调整、裁剪、屏幕捕获、元数据编辑（IPTC、XMP）等众多功能。凭借其易于使用的类似资源管理器的界面，XnView MP 允许您快速查看图像和照片，同时也能进行图像管理。它提供了批量重命名、批量转换、查找重复图像、图像比较等功能，您还可以创建联系表和幻灯片。

![](https://www.xnview.com/img/screenshots/xnviewmp-win-01.webp)

[XnView MP · Download | Free | XnView.com](https://www.xnview.com/en/xnview-mp/)

```shell
paru -S xnviewmp
```

## uTools：快速启动 + 工具插件

![](https://www.u-tools.cn/assets/feat/main.png)

[下载中心 - uTools 官网](https://www.u-tools.cn/download/)

```shell
paru -S utools-bin
```

注意默认安装的 KRunner 快捷键为`Alt` `Space`。

## Rubick：开源快速启动 + 工具插件

![](https://pic1.zhimg.com/80/v2-359c03a47d128e72a01a51e1d824741e_720w.png)

[Releases · rubickCenter/rubick](https://github.com/rubickCenter/rubick/releases)

```shell
paru -S rubick
```

## KeePassXC

![](https://keepassxc.org/assets/img/screenshots/database_view.png)

```shell
sudo pacman -S keepassxc
```

`KeePassXC`-菜单栏`工具`-`设置`-`浏览器集成`-`高级`选项卡-`使用自定义代理位置`浏览：`/usr/bin/keepassxc-proxy`

### FSearch

全局搜索文件工具。

![](https://flathub.org/_next/image?url=https%3A%2F%2Fdl.flathub.org%2Fmedia%2Fio%2Fgithub%2Fcboxdoerfer.FSearch%2F5dfcd05a3d0147745dccd8477b238210%2Fscreenshots%2Fimage-1_orig.webp&w=1080&q=75)

```shell
paru -S fsearch
```

打开后`选项`-`数据库`，添加路径`/`。

常见问题：

- [ModuleNotFoundError: No module named 'mesonbuild'](../questions.html#modulenotfounderror-no-module-named-mesonbuild)

### AnyTXT Searcher

免费桌面全文搜索工具

![](https://anytxt.net/wp-content/uploads/2021/05/2021-5-29-2-768x461.png)

[下载最佳免费桌面全文搜索工具 | Anytxt](https://anytxt.net/download/)

```shell
paru -S anytxt-bin
```

### SimpleScreenRecorder

SimpleScreenRecorder是一款屏幕录制软件，它具有录制整个桌面、应用窗口、指定窗口大小以及音/视频同步，视频缩放等功能。

![](https://files.maartenbaert.be/simplescreenrecorder/screenshot.png)

[Download - SimpleScreenRecorder - Maarten Baert's website](https://www.maartenbaert.be/simplescreenrecorder/#download)

```shell
$ paru -S simplescreenrecorder
```

如果安装报错，按照它提示的做。

```shell
==> 正在开始 build()...
CMake Error at CMakeLists.txt:1 (cmake_minimum_required):
Compatibility with CMake < 3.5 has been removed from CMake.

Update the VERSION argument <min> value.  Or, use the <min>...<max> syntax
to tell CMake that the project requires at least <min> but has been updated
to work with policies introduced by <max> or earlier.

Or, add -DCMAKE_POLICY_VERSION_MINIMUM=3.5 to try configuring anyway.

-- Configuring incomplete, errors occurred!
==> 错误： 在 build() 中发生一个错误。
正在放弃...
错误： 未能构建 'simplescreenrecorder-0.4.4-3':
错误： 未能构建的软件包：simplescreenrecorder-0.4.4-3


# 下载源码
$ git clone https://aur.archlinux.org/simplescreenrecorder.git
$ cd simplescreenrecorder
# 在 cmake 命令后加上 -DCMAKE_POLICY_VERSION_MINIMUM=3.5
$ nano PKGBUILD
……
  cmake -DCMAKE_INSTALL_PREFIX="/usr" -DCMAKE_BUILD_TYPE=Release \
    -DWITH_QT5=on \
    -DCMAKE_INSTALL_LIBDIR='lib' -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ../
……
# 构建安装
$ makepkg -si
```

## Free Download Manager

強大又现代的下载管理器。

![](https://www.freedownloadmanager.org/public/img/v2/screen_linux.png)

[Free Download Manager for Linux | Download](https://www.freedownloadmanager.org/zh/download-fdm-for-linux.htm)

```shell
paru -S freedownloadmanager
```

安装扩展：
- [Free Download Manager - Chrome 应用商店](https://chromewebstore.google.com/detail/free-download-manager/ahmpjcflkgiildlgicmcieglgoilbfdp?hl=zh-CN)
- [Free Download Manager official extension – Get this Extension for 🦊 Firefox](https://addons.mozilla.org/en-US/firefox/addon/free-download-manager-addon/)

## Gopeed 下载器

一款现代化的下载器。开源、轻量、原生，支持（HTTP、BitTorrent、Magnet 等）协议下载。

![](https://www.gopeed.com/_next/image?url=%2Fimages%2Fui.png&w=3840&q=75)

[Gopeed - 一款现代化的下载器](https://www.gopeed.com/zh-CN)

```shell
paru -S gopeed-bin
```

扩展：

- [Bilibili 视频下载](https://github.com/monkeyWie/gopeed-extension-bilibili)
  ![](https://github.com/monkeyWie/gopeed-extension-bilibili/raw/main/image/demo.gif)
- [Youtube 视频下载](https://github.com/monkeyWie/gopeed-extension-youtube)
  ![](https://github.com/monkeyWie/gopeed-extension-youtube/raw/main/image/create.gif)
- [百度网盘下载](https://github.com/monkeyWie/gopeed-extension-baiduwp)
  ![](https://github.com/monkeyWie/gopeed-extension-baiduwp/raw/main/image/install.gif)

## Motrix Next

一款功能齐全的下载管理器。

![](https://raw.githubusercontent.com/AnInsomniacy/motrix-next/main/docs/media/screenshot-light.png)

[AnInsomniacy/motrix-next - GitHub](https://github.com/AnInsomniacy/motrix-next)

```shell
paru -S motrix-next-bin
```

## qBittorrent Enhanced Edition

基于 qBittorrent 的增强版 BT 下载工具。

[Releases · c0re100/qBittorrent-Enhanced-Edition](https://github.com/c0re100/qBittorrent-Enhanced-Edition/releases)

```shell
paru -S qbittorrent-enhanced
```

## Transmission

一款快速、简单且免费的 BitTorrent 客户端。

![](https://transmissionbt.com/assets/images/homepage/carousel_homepage/screenshot_apple_light.png)

[Transmission | Download](https://transmissionbt.com/download)

```shell
paru -S transmission-qt
```

## 迅雷

![](https://pc.xunlei.com/_nuxt/pc-content-bg-3.d4b6b35f.jpg)

[Linux 迅雷_迅雷论坛](https://bbs.xunlei.com/circles/17)

```shell
paru -S xunlei-bin
```

## PeaZip：压缩/解压

PeaZip 免费文件压缩工具。支持打开、解压 RAR、TAR、ZIP 格式文件。

![](https://peazip.github.io/peazip.png)

[Download PeaZip archive manager for Linux x86_64](https://peazip.github.io/peazip-linux.html)

```shell
sudo pacman -S peazip
```

## Synology Drive Client

Synology Drive Client 是一款桌面实用程序，可在多台客户端计算机上提供面向集中化服务器 Synology Drive Server 的文件同步和个人计算机备份服务。

[下载中心 | 群晖科技 Synology Inc.](https://www.synology.cn/zh-cn/support/download)

```shell
paru -S synology-drive
```

### 忽略同步目录

[Synology Drive Client 同步过滤目录文件夹](https://blog.zhjh.top/?p=SSLgqawi)

可以使用监控脚本 [synology-ignore-monitor.sh](https://github.com/duanluan/shell-scripts/blob/main/synology-ignore-monitor.sh) 监听底层的 blacklist.filter 配置文件并自动注入规则。

```shell
$ mkdir -p ~/.local/bin
# 下载脚本到本地 bin 目录
$ curl -fL -o ~/.local/bin/synology-ignore-monitor.sh https://raw.githubusercontent.com/duanluan/shell-scripts/main/synology-ignore-monitor.sh
# 赋予可执行权限
$ chmod +x ~/.local/bin/synology-ignore-monitor.sh

$ mkdir -p ~/.config/systemd/user/
$ nano ~/.config/systemd/user/synology-ignore.service

[Unit]
Description=Synology Drive Blacklist Monitor
After=local-fs.target

[Service]
Type=simple
ExecStart=/bin/bash %h/.local/bin/synology-ignore-monitor.sh
Restart=always
RestartSec=3

[Install]
WantedBy=default.target


# 重新加载 systemd 用户配置
$ systemctl --user daemon-reload
# 启用服务并立即启动
$ systemctl --user enable --now synology-ignore.service

# 查看服务状态（确保显示 active (running)）
$ systemctl --user status synology-ignore.service
# 实时追踪运行日志
$ journalctl --user -u synology-ignore.service -f
```

## Syncthing + Syncthing Tray

Syncthing 是开源的、跨设备实时文件同步工具。

Syncthing Tray 是 Syncthing 的托盘图标工具。

```shell
paru -S syncthing-bin
paru -S syncthingtray
```

Syncthing Tray 设置向导中选择`通过 Syncthing Tray 启动已安装的 Syncthing 应用程序`。

![](../assets/20250710232739.png)

## GnuPG + GpgFrontend

```shell
# 安装 GnuPG
sudo pacman -S gnupg
```

GpgFrontend 是一个现代化的、跨平台的 OpenPGP 图形用户界面工具，旨在为初学者提供简单易用的体验，同时为专家提供强大的功能，且完全开源、可移植。

![](https://image.cdn.bktus.com/i/2025/06/25/126a292375472a3c559a0a0de775283e4ea05875.webp)

- [GnuPG - Frontends](https://www.gnupg.org/software/frontends.html)
- [Releases · saturneric/GpgFrontend](https://github.com/saturneric/GpgFrontend/releases)

```shell
paru -S gpgfrontend
```

## Snipaste 截图贴图

Snipaste 是一个简单但强大的截图工具，也可以让你将截图贴回到屏幕上！下载并打开 Snipaste，按下 F1 来开始截图，再按 F3，截图就在桌面置顶显示了。就这么简单！

![](https://i.v2ex.co/N3QEb3VA.png)

[Snipaste 下载](https://zh.snipaste.com/download.html)

```shell
paru -S snipaste
```

解决 Wayland 下全局快捷键会触发其他软件快捷键问题：

[Manjaro KDE Plasma Wayland 下全局快捷键不能覆盖其他软件，X11 下正常・Issue #3548・Snipaste/feedback](https://github.com/Snipaste/feedback/issues/3548)

右键托盘区 Snipaste 图标-`首选项`-`控制`-`全局快捷键`，将`截屏`的快捷键去除。

`系统设置`-`键盘`-`快捷键`-`新增`-`命令或脚本`，命令为`Snipaste snip`，添加后新增快捷键为`F1`并应用。

但截图后`Ctrl`+`T`贴图快捷键仍然会触发其他软件快捷键。

更多参考：[命令行选项 - Snipaste](https://docs.snipaste.com/zh-cn/command-line-options)

## Flameshot 火焰截图

Flameshot 是一款免费且开源的跨平台工具，用于进行截图，具有许多内置功能，可为您节省时间。

![](https://flameshot.org/img/flameshot-demo.gif)

- [Download Flameshot | Open Source Screenshot Software](https://flameshot.org/#download)
- [解决 Wayland 上的 Flameshot 问题](https://flameshot.org/docs/guide/wayland-help/)
- [Flameshot 命令行选项](https://flameshot.org/docs/advanced/commandline-options/)

```shell
# 安装 Flameshot
sudo pacman -S flameshot
```

`系统设置`-`键盘`-`快捷键`-`新增`-`命令或脚本`。

| 功能                | 命令                                  | 参考快捷键                |
|-------------------|-------------------------------------|----------------------|
| Flameshot 区域截图    | `flameshot gui`                     | Print                |
| Flameshot 延时区域截图  | `flameshot gui -d 3000`             | Ctrl + Print         |
| Flameshot 区域截图并贴图 | `flameshot gui --pin`               | Shift + Print        |
| Flameshot 全屏截图    | `flameshot full -p ~/Pictures/screenshot` | Ctrl + Shift + Print |

- 解决 Wayland 下截图黑屏：

  命令前加`QT_QPA_PLATFORM=xcb`。

- 解决 Wayland 下贴图没有置顶：

  `系统设置`-`窗口管理`-`窗口规则`-`新增`。先贴图，`检测窗口属性`，点击贴的图窗口，添加`窗口类(应用程序)`、`窗口标题`、`窗口置顶`。
  
  ![](../assets/20251212101310.png)
  
  - 描述：Flameshot Pin Top
  - 窗口类（应用程序）：`完全匹配` `flameshot flameshot`
  - 窗口标题：`完全匹配` `flameshot pin`
  - 窗口置顶：`强制` `是`

## eSearch：识屏・搜索

截屏 + OCR + 搜索 + 翻译 + 贴图 + 屏幕翻译 + 以图搜图 + 滚动截屏 + 录屏

![](https://esearch-app.netlify.app/readme/8.webp)

[Releases · xushengfeng/eSearch](https://github.com/xushengfeng/eSearch/releases)

```shell
paru -S e-search
```

## XMind

思维导图与头脑风暴工具。

![](https://assets.xmind.cn/www/assets/images/download/linux-active-cn-ff5d07552d.webp)

[免费下载 Xmind 思维导图 | Xmind 中文官方网站](https://xmind.cn/download/)

```shell
# 克隆并编译安装 v23.08
git clone https://aur.archlinux.org/xmind.git
cd xmind
git checkout f9f4f8
makepkg -si
```

[Releases · henryau53/xmind-crack-patch](https://github.com/henryau53/xmind-crack-patch/releases)

先按照开发类中安装 mise + Node.js + pnpm + nrm。

```shell
pnpm add -g asar

git clone https://github.com/henryau53/xmind-crack-patch.git
cd xmind-crack-patch

asar pack ./app.asar.non-windows app.asar

sudo cp app.asar /opt/Xmind/resources/app.asar
```

## Draw.io Desktop

免费开源的流程图绘制工具。

![](https://www.drawio.com/assets/svg/home-dia1.svg)

[Releases · jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop/releases)

```shell
sudo pacman -S drawio-desktop
```

## Sunshine + Moonlight

Sunshine + Moonlight 是一套自托管的游戏串流解决方案，其中 Sunshine 作为服务端，Moonlight 作为客户端，使用户可以将 PC 游戏串流到其他设备上，提供低延迟和高质量的游戏体验。

[Sunshine+Moonlight 低延迟远程串流和平板副屏](https://blog.zhjh.top/?p=uvdJRjuB)

```shell
paru -S sunshine-bin
paru -S moonlight-qt-bin
```

## OBS Studio

免费且开源的用于视频录制以及直播串流的软件。

![](https://obsproject.com/assets/images/features-new/hero.png)

[下载 | OBS](https://obsproject.com/zh-cn/download)

```shell
# 方法一
sudo pacman -S obs-studio

# 方法二：ffmpeg-obs 会和 ffmpeg 冲突。
paru -S obs-studio-tytan652

# 方法三
paru -S obs-studio-liberty
```

## Keyviz 汉化版

Keyviz 是一款免费开源的按键可视化软件，可以实时显示您的按键和鼠标操作！

![](https://raw.githubusercontent.com/duanluan/keyviz/main/previews/settings.png)

[mulaRahul/keyviz - GitHub](https://github.com/mulaRahul/keyviz)

```shell
paru -S keyviz-zh
```

## StartLive：B 站推流开播

- [Releases · Radekyspec/StartLive](https://github.com/Radekyspec/StartLive/releases)
- [【腾讯文档】StartLive开播器使用说明](https://docs.qq.com/doc/DTHVMdkhtUWJjRFhv)

先按照开发类中安装`uv`。

```shell
mkdir -p ~/.local/share/startlive
# 克隆源码到指定目录
git clone https://github.com/Radekyspec/StartLive.git ~/.local/share/startlive
cd ~/.local/share/startlive

# 创建虚拟环境
uv venv
# 激活虚拟环境
source .venv/bin/activate
# 安装依赖
uv pip install -r requirements.txt
# 安装备用后端库，确保在系统钥匙串服务（如 Gnome Keyring）缺失或不可用时，仍能通过本地文件存储凭据。
uv pip install keyrings.alt
# 强制指定 Python 使用上述明文文件后端存取 Cookie，彻底绕过尝试连接系统服务导致的报错。
mkdir -p ~/.config/python_keyring/
echo "[backend]
default-keyring=keyrings.alt.file.PlaintextKeyring" > ~/.config/python_keyring/keyringrc.cfg

# 创建快捷方式
cat <<EOF > ~/.local/share/applications/startlive.desktop
[Desktop Entry]
Type=Application
Name=StartLive
Exec=$HOME/.local/share/startlive/.venv/bin/python $HOME/.local/share/startlive/StartLive.py
Icon=$HOME/.local/share/startlive/resources/icon_left.ico
Path=$HOME/.local/share/startlive
Terminal=false
Categories=Network;Video;
EOF
# 更新桌面数据库
update-desktop-database ~/.local/share/applications/
```

## VLC Media Player

VLC 是一款自由、开源的跨平台多媒体播放器及框架，可播放大多数多媒体文件，以及 DVD、音频 CD、VCD 及各类流媒体协议。

![](https://images.videolan.org/vlc/screenshots/1.0.0/VLC_Gnome.png)

```shell
sudo pacman -S vlc
```

## SMPlayer

SMPlayer 是个适用于 Windows 和 Linux 的免费媒体播放器，内置解码器，可以播放几乎所有格式的视频和音频文件。

![](https://www.smplayer.info/images/carousel/smplayer_skin_modern3.jpg)

[SMPlayer - 适用于 Windows 和 Linux 的免费多媒体播放器 - 官方网站](https://www.smplayer.info/zh/info)

```shell
paru -S smplayer-git
```

## Remote Desktop Manager + FreeRDP

Remote Desktop Manager（RDM）将所有远程连接集中到一个平台上，用户之间以及整个团队都可以安全地共享该平台。RDM 支持数百种集成技术（包括多种协议和 VPN），内置企业级密码管理工具、全局和细粒度访问控制，以及强大的移动应用程序，是 Windows 和 Mac 桌面客户端的补充，是远程访问的 IT 工具箱。

![](https://cdnweb.devolutions.net/cdn-cgi/image/f=auto,w=1920,onerror=redirect/images/rdm/linux/screens/en/easily-manage-all-your-remote-connections-linux.jpg)

[Download - RDM - Devolutions](https://devolutions.net/remote-desktop-manager/download/)

```shell
# 安装 FreeRDP
sudo pacman -S freerdp
# 安装 Remote Desktop Manager
paru -S remote-desktop-manager
```

## EasyTier：去中心组网

一个简单、安全、去中心化的内网穿透 VPN 组网方案，使用 Rust 语言和 Tokio 框架实现。

![](https://raw.githubusercontent.com/EasyTier/EasyTier/main/assets/image-6.png)

[Releases · EasyTier/EasyTier](https://github.com/EasyTier/EasyTier/releases)

[群晖 Docker 项目搭建 EasyTier 组网节点 - duanluan 博客](https://blog.zhjh.top/?p=1sp9m0Jo)

```shell
# 脚本安装
$ wget -O /tmp/easytier.sh "https://raw.githubusercontent.com/EasyTier/EasyTier/main/script/install.sh" && sudo bash /tmp/easytier.sh install
 Install EasyTier successfully!

Default Port: 11010(UDP+TCP), Notice allowing in firewall!

Default Network Name: default, Please change it to your own network name!

Now EasyTier supports multiple config files. You can create config files in the /opt/easytier/config/ folder
For more information, please check the documents in official site
The management example of a single configuration file is as follows

Status: systemctl status easytier@default
Start: systemctl start easytier@default
Restart: systemctl restart easytier@default
Stop: systemctl stop easytier@default

# 停用服务
$ systemctl stop easytier@default
# 通过 https://easytier.cn/web/index.html#/config_generator 生成配置
$ sudo nano /opt/easytier/config/default.conf
# 启动服务
$ systemctl start easytier@default


# 更新 EasyTier 到最新版本
wget -O /tmp/easytier.sh "https://raw.githubusercontent.com/EasyTier/EasyTier/main/script/install.sh" && bash /tmp/easytier.sh update
```

注意事项：
- easytier-core 命令输出的 TOML 中`rpc_portal = "0.0.0.0:15888"`，本机在`/opt/easytier/config/default.conf`保持为`rpc_portal = "0.0.0.0:0`不变才正常连通网络。

## cpolar：本地 HTTP 到公网 HTTPS

将内网站点发布至公网，高效调试微信公众号、小程序、对接支付宝网关等云端服务。注册用户有一个免费 1Mbps 在线 cpolar 进程。

![](https://www.cpolar.com/static/images/image_1dbjdu6mp15sj1nlqd1k6tb7p13.png)

[linux 安装 cpolar 内网穿透 - cpolar 极点云官网](https://www.cpolar.com/blog/linux-system-installation-cpolar)

[>> 注册 <<](https://dashboard.cpolar.com/signup?channel=0&inviteCode=6NQK) 后获取 Authtoken。

```shell
# 安装
curl -L https://www.cpolar.com/static/downloads/install-release-cpolar.sh | sudo bash
# 自启服务（可选）
systemctl enable cpolar
systemctl start cpolar 

# 将 Authtoken 添加到 cpolar.yml 文件
cpolar authtoken $YOUR_AUTHTOKEN

# 在端口 80 上启动 HTTP 隧道
cpolar http 80
```

## Ngrok：内网穿透

[Install ngrok on Linux - ngrok](https://ngrok.com/docs/guides/device-gateway/linux)

[注册](https://dashboard.ngrok.com/signup)后查看[认证令牌](https://dashboard.ngrok.com/get-started/your-authtoken)。

```shell
# 安装
paru -S ngrok

# 验证 ngrok 代理，将 Authtoken 保存到默认配置文件中
ngrok config add-authtoken $YOUR_AUTHTOKEN

# 在端口 80 上启动 HTTP 隧道
ngrok http 80
```

## RustDesk：开源远程可自建

远程桌面软件，开箱即用，无需任何配置。您完全掌控数据，不用担心安全问题。您可以使用我们的注册/中继服务器，或者[自己设置](https://rustdesk.com/docs/zh-cn/self-host/rustdesk-server-oss/install/)，亦或者[开发您的版本](https://github.com/rustdesk/rustdesk-server-demo)。

![](https://rustdesk.com/main.png)

[Releases · rustdesk/rustdesk](https://github.com/rustdesk/rustdesk/releases/)

```shell
# 安装
$ paru -S rustdesk-bin

==> NOTE: The RustDesk daemon must be started for RustDesk to work.
==> NOTE: To start it automatically on boot, run 'sudo systemctl enable --now rustdesk' in a terminal.

# 启动 RustDesk 服务并设置为开机自启
$ sudo systemctl enable --now rustdesk
```

修改缩放：开始菜单搜索`RustDesk`，右键`编辑应用程序`，在`常规`-`环境变量`中添加`GDK_SCALE=2`（2 为缩放比例），保存后重启软件。

`rustdesk`命令行运行报错：

```shell
$ rustdesk
Failed to load "librustdesk.so"
libxdo.so.3: cannot open shared object file: No such file or directory
Please run "pacman -Qo libxdo.so.3" to search and install the pkg.

# 安装 xdotool 包
$ sudo pacman -Syu xdotool
# 查看 libxdo 位置
$ ldconfig -p | grep libxdo 
        libxdo.so.4 (libc6,x86-64) => /usr/lib/libxdo.so.4
        libxdo.so (libc6,x86-64) => /usr/lib/libxdo.so
# RustDesk 需要 libxdo.so.3，但 xdotool 安装的是 libxdo.so.4，创建软链接解决问题。
$ sudo ln -s /usr/lib/libxdo.so.4 /usr/lib/libxdo.so.3
```

## uu-remote-linux：非官方 UU 远程 Linux 客户端

网易 UU 远程的非官方 Linux 客户端，被控端和控制端都包含在内：扫码登录后，这台电脑会出现在官方 Mac / Windows / 手机客户端的设备列表里，可以被远程控制；在 Linux 上也能用 `uuremote-viewer` 远控其他 Windows / Mac / Linux 设备（控制端仍标注为实验性），支持桌面、文件传输、终端、端口映射和远程协助。程序用 Rust 编写，不依赖 Wine；没有显示器时还有虚拟桌面方案。

![](https://raw.githubusercontent.com/VallierDev/uu-remote-linux/main/docs/images/main-window.png)

[VallierDev/uu-remote-linux](https://github.com/VallierDev/uu-remote-linux)

```shell
# 安装（AUR 预编译包，已包含 Wayland 后端）
paru -S uu-remote-linux-bin

# 启动被控端服务并随图形会话自启
systemctl --user enable --now uuremote-native.service

# 打开被控端主窗口扫码登录，或在终端里扫码
uuremote-server show
uuremote-server login --no-gui

# 打开 Linux 控制端，远控其他设备
uuremote-viewer ui

# 排查问题，输出只有会话、后端、插件、权限和编码器状态，不含账号和令牌，可以直接贴到 issue 里
uuremote-server doctor
```

安装后开始菜单有两个入口：`UU 远程 Linux 主机`（被控端）和 `UU 远程 Linux 控制端`（控制端）。

注意事项：
- X11 下功能完整；GNOME / KDE 的 Wayland 走 xdg-desktop-portal，属于实验性支持，分辨率固定，首次连接需要在本机确认屏幕共享。
- Xfce、i3 等不启动 `graphical-session.target` 的桌面，把服务的 `WantedBy` 改成 `default.target`，并补上 `DISPLAY` 环境变量，否则开机不会自启。
- 无头服务器只要终端、文件传输和端口映射时，在服务里设 `UU_DESKTOP_BACKEND=none`，把 `WantedBy` 改成 `default.target`，并执行 `loginctl enable-linger $USER`；需要完整桌面时用 `uu-virtual-desktop.service`（Xvfb + Xfce）配合虚拟桌面 drop-in。

### 系统级服务（登录界面也能远程）

用户级服务只在登录进桌面后启动，锁屏和 SDDM 登录界面都抓不到画面。要像 RustDesk 那样开机就能连、登录界面也能控，改成 root 系统服务。Manjaro KDE（X11 + SDDM）实测锁屏和未登录的登录界面都能连。

`/usr/local/bin/uuremote-x11-wrap`，启动前自动找 `:0` 当前会话的 xauth cookie（登录界面和用户会话各有一份）：

```bash
#!/usr/bin/env bash
# uuremote-server 系统服务包装脚本：启动前找当前 :0 会话（登录界面或用户会话）的 X 鉴权文件。
# 登录界面和用户会话各有一份 /tmp/xauth_* cookie；X 连接建立后 cookie 轮换不会断连，
# 所以启动时选对文件就够了。
set -u
export DISPLAY=:0

pick=""
for env_file in /proc/[0-9]*/environ; do
  auth="$(tr '\0' '\n' < "${env_file}" 2>/dev/null | sed -n 's/^XAUTHORITY=//p')"
  disp="$(tr '\0' '\n' < "${env_file}" 2>/dev/null | sed -n 's/^DISPLAY=//p')"
  if [[ "${disp}" == ":0" && -n "${auth}" && -r "${auth}" ]]; then
    pick="${auth}"
    break
  fi
done

if [[ -z "${pick}" ]]; then
  pick="$(ls -t /tmp/xauth_* 2>/dev/null | head -1)"
fi

if [[ -n "${pick}" && -r "${pick}" ]]; then
  export XAUTHORITY="${pick}"
  echo "uuremote-x11-wrap: XAUTHORITY=${pick}" >&2
else
  echo "uuremote-x11-wrap: no readable X auth file found, capture may fail" >&2
fi

exec /usr/bin/uuremote-server
```

`/etc/systemd/system/uuremote.service`：

```ini
[Unit]
Description=UU Remote Linux host (system service, root)
After=display-manager.service
Wants=display-manager.service

[Service]
Type=simple
Environment=RUST_LOG=info
ExecStart=/usr/local/bin/uuremote-x11-wrap
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

把两段内容分别保存成文件后安装：

```bash
sudo install -Dm755 uuremote-x11-wrap /usr/local/bin/uuremote-x11-wrap
sudo install -Dm644 uuremote.service /etc/systemd/system/uuremote.service
# 以 root 身份扫码登录 UU 账号
sudo uuremote-server login --no-gui
sudo systemctl daemon-reload
sudo systemctl enable --now uuremote.service
# 停掉用户级服务，避免同一个账号跑两个被控端
systemctl --user disable --now uuremote-native.service
```

注意：
- root 服务一旦被攻破等于整机失守，和 RustDesk 一样的代价。
- 包装脚本只处理单屏 `:0`，多屏或别的 display 编号要自己改。
- 上游不支持这种用法，升级改了 X 鉴权方式时脚本要跟着改。

## TeamViewer

![](https://teamviewer.scene7.com/is/image/teamviewergmbh/product-teamviewer-remote-support-banner?fmt=png-alpha&dpr=off)

[下載 Linux | TeamViewer](https://www.teamviewer.cn/cn/download/linux/)

```shell
paru -S teamviewer
teamviewer --daemon start
```

## AnyDesk

![](https://anydesk.com.cn/_static/img/devices/anydesk-device-linux-c6f1dd.jpg)

[Remote Desktop Software for Ubuntu and Linux | AnyDesk](https://anydesk.com.cn/en/downloads/linux)

```shell
paru -S anydesk-bin

# 开机启动
systemctl enable anydesk.service
```

## 向日葵

![](https://res.orayimg.com/sunlogin/1.0/img/15a0b17.png)

[向日葵远程控制软件下载 - 贝锐向日葵官网](https://sunlogin.oray.com/download)

```shell
paru -S sunloginclient

# 开启服务
sudo systemctl start runsunloginclient.service
# 开机启动
sudo systemctl enable runsunloginclient.service
```

## ToDesk

![](https://www.todesk.com/dist/img/3325295.png)

[ToDesk下载 - ToDesk官网_Todesk下载](https://www.todesk.com/download)

```shell
# 安装 ToDesk
paru -S todesk-bin
```

安装后网络连接不上，需要启动服务。

- 方式一：开机启动
  
  ```shell
  $ sudo systemctl enable --now todeskd.service
  ```

- 方式二：随软件启动
  ```shell
  $ sudo nano /opt/todesk/bin/start-todesk.sh
  
  #!/bin/bash
  # 检查服务是否运行，如果未运行则请求提权启动
  # quiet 模式下，如果服务未运行返回非 0 状态
  if ! systemctl is-active --quiet todeskd.service; then
      # 使用 pkexec 弹出 GUI 密码输入框
      pkexec systemctl start todeskd.service
  fi
  # 设置环境变量
  export LIBVA_DRIVER_NAME=iHD
  export LIBVA_DRIVERS_PATH=/opt/todesk/bin
  # 启动主程序
  exec /opt/todesk/bin/ToDesk
  
  # 赋予运行权限
  $ sudo chmod +x /opt/todesk/bin/start-todesk.sh
  ```
  开始菜单搜索`ToDesk`，右键`编辑应用程序...`，清空`环境变量`，`程序`修改为`/opt/todesk/bin/start-todesk.sh`后保存。

## CopyQ：剪切板记录

CopyQ 监控系统剪贴板并将其内容保存在自定义选项卡中。 保存的剪贴板稍后可以直接复制并粘贴到任何应用程序中。

![](https://hluk.github.io/CopyQ/images/application.png)

[Releases · hluk/CopyQ](https://github.com/hluk/CopyQ/releases)

```shell
sudo pacman -S copyq
```

托盘剪贴板图标，右键`配置剪贴板`-`快捷键`，将`在鼠标位置显示剪贴板项目`的全局自定义为无。

打开 CopyQ，`文件`-`首选项`-`快捷键`-`全局`-`显示/隐藏主窗口`设置为`Meta/Super` `V`。

## 闪电藤/LocalSend：局域网传输

闪电藤是基于 LocalSend 的二次开发产品，在原有局域网文件传输基础上，增加了 webdav 传输和云传输的能力，是一个万能的文件传输助手。

[下载 | 闪电藤](https://lightningvine.zishu.life/download.html)

闪电藤还没上 AUR，先用 LocalSend：

```shell
paru -S localsend-bin 
```

## Calibre：电子书管理阅读编辑转换

![]()

[calibre - 下载 Linux版](https://calibre-ebook.com/zh_CN/download_linux)

```shell
# 不用 AUR 中的 calibre-bin，会无法切换中文
sudo pacman -S calibre
```

## QGIS

面向所有人的空间可视化与决策工具，用于地图制作。

![](https://hub.qgis.org/media/screenshots/2025/QGIS.png)

[Download · QGIS](https://version.qgis.org/download/)

```shell
# 安装稳定版
pacman -S qgis

# 或安装长期版本，版本更高但需长时间编译
# 退出 Conda 环境；如果本来没启用 Conda，也不要报错中断
conda deactivate 2>/dev/null || true
# 让系统程序目录排在前面，避免先找到 Miniforge 里的 python
export PATH="/usr/bin:/bin:/usr/sbin:/sbin"
# 清掉会影响 Python 查找库和环境选择的变量
unset PYTHONHOME PYTHONPATH CONDA_PREFIX CONDA_DEFAULT_ENV VIRTUAL_ENV
paru -S qgis-ltr
```
