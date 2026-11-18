# Development

## Git

Create an SSH key:

See [Generating a new SSH key and adding it to the ssh-agent - GitHub Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

```shell
ssh-keygen -t ed25519 -C "your_email@example.com"
cat ~/.ssh/id_ed25519.pub
```

Set your Git identity, otherwise cloning can sometimes fail with `GnuTLS recv error (-110)`:

```shell
git config --global user.name "your_name"
git config --global user.email "your_email@example.com"
```

Useful defaults:

```shell
# ignore line ending differences
git config --global core.autocrlf input
# ignore file mode changes
git config --global core.fileMode false
```

## GitHub CLI

`gh` is GitHub's official command line tool: handle repositories, pull requests, issues, releases, and Actions without leaving the terminal.

```shell
sudo pacman -S github-cli
```

Log in once before the first use:

```shell
gh auth login
```

## act

Run GitHub Actions locally.

Download the archive from [Releases · nektos/act](https://github.com/nektos/act/releases).

```shell
$ tar zxvf act_Linux_x86_64.tar.gz
$ sudo mkdir /opt/act
$ sudo mv act /opt/act/

# symlink the binary into the system PATH
$ sudo ln -s /opt/act/act /usr/local/bin/act

# test with the current project
# list jobs
$ act --list
INFO[0000] Using docker host 'unix:///var/run/docker.sock', and daemon socket 'unix:///var/run/docker.sock' 
Stage  Job ID           Job name         Workflow name  Workflow file    Events
0      deploy-gh-pages  deploy-gh-pages  docs           deploy-docs.yml  pus

# run a job
$ sudo act -j deploy-gh-pages
```

## mise

- [mise – dev tools version manager](https://mise.jdx.dev/)

```shell
# install (to ~/.local/bin, no sudo needed; the script downloads from GitHub, prefix proxychains if slow)
curl -fsSL https://mise.run | sh
# append the activation line to the end of ~/.zshrc (printed after install; keep it as the last line)
echo 'eval "$($HOME/.local/bin/mise activate zsh)"' >> ~/.zshrc
# reload
source ~/.zshrc
```

Common commands:

```shell
mise use -g <tool>@<version>       # install and set as the global default
mise install <tool>@<version>      # install only, does not change the default
mise use <tool>@<version>          # write ./mise.toml in the current directory (auto-switch on cd)
mise ls                            # list installed tools and global defaults
mise ls-remote <tool>              # list installable versions
mise x <tool>@<version> -- <cmd>   # run one command with a specific version
mise uninstall <tool>@<version>    # uninstall one version
mise self-update                   # update mise itself
```

## mise + Node.js + pnpm + nrm

- [Node.js Downloads](https://nodejs.org/zh-cn/download)

```shell
# install Node.js (a major version resolves to its latest minor; pin exactly with node@24.x.y)
mise install node@24
# set the global default version so new shells use it automatically
mise use -g node@24

# recognize .nvmrc / .node-version in project directories and switch automatically on cd
mise settings add idiomatic_version_file_enable_tools node

# method 1: enable pnpm through corepack
corepack enable pnpm
# method 2: install pnpm directly
npm install -g pnpm
# generate pnpm shell config automatically
pnpm setup
source ~/.zshrc
# install nrm
pnpm add -g nrm
# list all npm mirrors
nrm ls
  npm ---------- https://registry.npmjs.org/
  yarn --------- https://registry.yarnpkg.com/
  tencent ------ https://mirrors.tencent.com/npm/
  cnpm --------- https://r.cnpmjs.org/
  taobao ------- https://registry.npmmirror.com/
  npmMirror ---- https://skimdb.npmjs.org/registry/
  huawei ------- https://repo.huaweicloud.com/repository/npm/
# switch to a mirror
nrm use xxx
```

### Migrating from nvm to mise

```shell
# 1. Record the current nvm state: installed versions and the default alias
nvm ls
cat ~/.nvm/alias/default 2>/dev/null
# 2. Record the global npm packages of each version; they must be reinstalled later
ls ~/.nvm/versions/node/
~/.nvm/versions/node/v<version>/bin/npm ls -g --depth=0
# 3. Install mise (see the top of this section), install the same Node versions and set the global default
mise install node@24
mise use -g node@24
# Alternatively, `mise sync node --nvm` links the versions nvm installed without re-downloading;
# but those links point into ~/.nvm, so deleting ~/.nvm later turns them into dead links —
# to fully remove nvm you must mise uninstall them and mise install again as real installs
# 4. Reinstall the global npm packages (pnpm, nrm, etc. as recorded in step 2)
mise x node@24 -- npm install -g pnpm nrm
# Installing several packages in one command rolls back everything if one fails, so split them when in doubt;
# if a package's install script fails (e.g. onnxruntime-node treats a download 302 as an error), skip scripts for that one:
# mise x node@24 -- npm install -g <package> --ignore-scripts
# 5. Generate shims for the newly installed global packages
mise reshim
# 6. Remove the three nvm lines from ~/.zshrc:
#    export NVM_DIR="$HOME/.nvm"
#    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
#    [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
# 7. Open a new terminal and confirm node comes from mise and the global tools work
which node && node -v
mise ls
# 8. Once everything works, uninstall: nvm itself and every Node version it installed live in ~/.nvm
rm -rf ~/.nvm
```

Handy nvm to mise command mapping:

| nvm | mise | Notes |
| --- | --- | --- |
| `nvm install 24` | `mise install node@24` | Pin an exact version with `node@24.x.y` |
| `nvm alias default 24` | `mise use -g node@24` | Global default version |
| `nvm use 24` | `mise x node@24 -- <command>` | `mise use node@24` without `-g` writes the current directory's `mise.toml` |
| `nvm ls` / `nvm ls-remote` | `mise ls` / `mise ls-remote node` | |
| `nvm uninstall 24` | `mise uninstall node@24` | |

If a desktop entry or other config hardcodes a `~/.nvm/versions/node/...` path, update it too; point it at the mise shims path (e.g. `~/.local/share/mise/shims/zcode-pro`), which stays stable across Node upgrades.

## JDK

Option 1: managed with mise. The java backend supports distributions such as Azul Zulu and Eclipse Temurin — no manual extraction or environment variables needed.

```shell
# install zulu 8 and 24 as spares (not the default)
mise install java@zulu-8 java@zulu-24
# install zulu 17 and set it as the global default
mise use -g java@zulu-17
# verify (mise activate also sets JAVA_HOME)
$ java -version
openjdk version "17.0.20.1" 2026-08-18 LTS
OpenJDK Runtime Environment Zulu17.68+203-CA (build 17.0.20.1+1-LTS)
OpenJDK 64-Bit Server VM Zulu17.68+203-CA (build 17.0.20.1+1-LTS, mixed, sharing)

# list installed JDKs
mise ls java
# per-project switch: run inside the project root
# (writes ./mise.toml and auto-switches when you cd into the directory)
mise use java@zulu-8
```

Note: IDEs (IntelliJ IDEA, Android Studio) do not read the shell `PATH`; the Project SDK still has to be selected in the IDE settings and can point to `~/.local/share/mise/installs/java/<version>`.

Option 2: script installation. Interactively choose a distribution (Azul Zulu, Eclipse Temurin, Amazon Corretto, Alibaba Dragonwell, BellSoft Liberica, Tencent Kona, Bisheng JDK) and version; creates a stable `jdk<major>` symlink by default, optionally configures `JAVA_HOME`, and supports checking and updating installed versions.

```shell
# install or update
curl -fsSL https://raw.githubusercontent.com/duanluan/shell-scripts/main/install-jdk.sh | bash
```

## Gradle

Option 1: managed with mise. `services.gradle.org` is mostly unreachable from mainland China without a proxy, so configure the proxy for mise first.

```shell
# set the proxy (adjust the port to your local proxy)
export https_proxy=http://127.0.0.1:7897
# install Gradle 9 as a spare (not the default)
mise install gradle@9
# install Gradle 8 and set it as the global default
mise use -g gradle@8
$ gradle -v

Welcome to Gradle 8.14.6!
……
```

Option 2: manual installation.

Download the `binary-only` package from [Gradle Releases](https://gradle.org/releases/).

```shell
# download the archive through the proxy (optional)
proxychains axel -n 10 -o gradle-8.14.3-bin.zip 'https://services.gradle.org/distributions/gradle-8.14.3-bin.zip'

unzip gradle-8.14.3-bin.zip
sudo mkdir /opt/gradle
sudo mv gradle-8.14.3 /opt/gradle/
# append environment variables to ~/.zshrc
$ nano ~/.zshrc
# Gradle
export GRADLE_HOME="/opt/gradle/gradle-8.14.3"
export PATH=$GRADLE_HOME/bin:$PATH

$ source ~/.zshrc
$ gradle -v

Welcome to Gradle 8.14.3!
……
```

Mirror configuration (shared by both install options):

```shell
# create a global init script
$ nano ~/.gradle/init.gradle

# mirror configuration
settingsEvaluated { settings ->
    settings.pluginManagement {
        repositories {
            maven { url 'https://maven.aliyun.com/repository/public' }
            maven { url 'https://maven.aliyun.com/repository/google' }
            maven { url 'https://maven.aliyun.com/repository/gradle-plugin' }
        }
    }
}

allprojects {
    buildscript {
        repositories {
            maven { url 'https://maven.aliyun.com/repository/public' }
            maven { url 'https://maven.aliyun.com/repository/google' }
            maven { url 'https://maven.aliyun.com/repository/gradle-plugin' }
        }
    }
    repositories {
        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://maven.aliyun.com/repository/google' }
    }
}
```

## JetBrains Toolbox App

[JetBrains Toolbox App](https://www.jetbrains.com/zh-cn/toolbox-app/)

```shell
# install Toolbox
paru -S jetbrains-toolbox

# create a directory for generated shell scripts
sudo mkdir -p /opt/jetbrains/scripts

# make the installation directory writable by the current user
sudo chown -R $USER:$USER /opt/jetbrains

# append the scripts directory to PATH
$ nano ~/.zshrc
# jetbrains toolbox scripts
export PATH="/opt/jetbrains/scripts:$PATH"

# apply the change
$ source ~/.zshrc
```

In the Toolbox app, click the gear icon in the upper-right corner, open `Settings` -> `Tools`, set `Toolbox App location` to `/opt/jetbrains`, set `Shell scripts location` to `/opt/jetbrains/scripts`, and apply the changes.

## JetBrains IntelliJ IDEA

An IDE for professional Java and Kotlin development.

![](https://www.jetbrains.com/idea/download/screenshots/download.png)

[Download IntelliJ IDEA](https://www.jetbrains.com/zh-cn/idea/download/?section=linux)

[MIME Type Reference](https://mime.wcode.net/zh-hans/)

Option 1: install with JetBrains Toolbox.

Option 2: install manually.

```shell
# extract and move to /opt
tar zxvf ideaIU-2024.3.4.1.tar.gz
sudo mkdir /opt/jetbrains
sudo mv idea-IU-243.25659.59/ /opt/jetbrains/intellij-idea-ultimate
# create a desktop file
$ sudo nano /usr/share/applications/idea.desktop

[Desktop Entry]
Name=IntelliJ IDEA Ultimate
Comment=The IDE for Professional Development in Java and Kotlin
GenericName=IDE
Exec=/opt/jetbrains/intellij-idea-ultimate/bin/idea %F
Icon=/opt/jetbrains/intellij-idea-ultimate/bin/idea.svg
Type=Application
# disable startup progress notifications
StartupNotify=false
# WM_CLASS for window association
StartupWMClass=jetbrains-idea
Categories=TextEditor;Development;IDE;
MimeType=application/java;application/java-archive;application/java-byte-code;application/java-vm;
Keywords=idea;
```

Shortcut adjustment:

In `Settings` -> `Keymap` -> `Main menu` -> `Navigate` -> `Declaration or Usages` -> `Choose Target...`, the shortcut under the KDE keymap is `Alt+Shift+1` instead of `Alt+F1`, because `Alt+F1` is reserved by `plasmashell`. Since the conflicting Plasma shortcut was removed earlier, you can change it back manually or switch the whole keymap to `Windows`.

If IDEA keeps consuming more memory without releasing it:

With IDEA 2025.3.1.1, memory usage kept climbing (>20G) and was not released even after closing IDEA; `ps aux | grep idea` showed many lingering `ExternalJavacProcess` processes.

Fix:

- `pkill -f "ExternalJavacProcess"` to kill all lingering `ExternalJavacProcess` processes.
- Open `Settings` / `Settings (Ctrl+Alt+S)`.
- Go to `Build, Execution, Deployment` -> `Compiler`.
- Set `Compile independent modules in parallel` to `Disabled`.
- Do this both in `New Projects Settings` and in the current project.
- Restart IDEA.

## Maven and Maven Daemon

- Maven

  Option 1: managed with mise.

  ```shell
  # install Maven and set it as the global default
  mise use -g maven
  $ mvn -v
  Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
  Maven home: /home/njcm/.local/share/mise/installs/maven/3.10.0/apache-maven-3.10.0
  Java version: 17.0.20.1, vendor: Azul Systems, Inc., runtime: /home/njcm/.local/share/mise/installs/java/zulu-17.68.203.0
  Default locale: zh_CN, platform encoding: UTF-8
  OS name: "linux", version: "6.18.49-1-MANJARO", arch: "amd64", family: "unix"
  ```

  Option 2: manual installation. Here I use the copy bundled with IDEA. You can also download Maven yourself: [Download Apache Maven](https://maven.apache.org/download.cgi)

  ```shell
  # append environment variables to ~/.zshrc
  $ nano ~/.zshrc
  # Maven
  export MAVEN_HOME="/opt/jetbrains/intellij-idea-ultimate/plugins/maven/lib/maven3/"
  export PATH=$MAVEN_HOME/bin:$PATH
  
  $ source ~/.zshrc
  $ mvn -v
  Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
  Maven home: /opt/jetbrains/intellij-idea-ultimate/plugins/maven/lib/maven3
  Java version: 17.0.18, vendor: Azul Systems, Inc., runtime: /opt/java/zulu17.64.17-ca-jdk17.0.18-linux_x64
  Default locale: zh_CN, platform encoding: UTF-8
  OS name: "linux", version: "6.12.9-amd64-desktop-rolling", arch: "amd64", family: "unix"
  ```

- Maven Daemon

  [Maven Daemon](https://maven.apache.org/tools/mvnd.html) (`mvnd`) keeps a JVM running in the background, manages a pool of Maven processes, and reuses them across builds.

  Features: **significantly faster builds**, **compatibility with existing Maven plugins and extensions**, **daemon management**, **smart memory management**, and **native executables**.
  
  Option 1: managed with mise.

  ```shell
  # install mvnd and set it as the global default
  # (it embeds its own Maven, independent of the maven above)
  mise use -g mvnd
  $ mvnd -v
  Apache Maven Daemon (mvnd) 1.0.6 linux-amd64 native client (e0df65807439de579e16632881cf4be14b5a3cca)
  Terminal: org.jline.terminal.impl.PosixSysTerminal with pty org.jline.terminal.impl.jni.linux.LinuxNativePty
  ……
  ```

  Option 2: manual installation.

  [Download Apache Maven Daemon](https://maven.apache.org/download.cgi#Maven_Daemon)
  
  ```shell
  $ tar zxvf maven-mvnd-1.0.3-linux-amd64.tar.gz
  $ sudo mv maven-mvnd-1.0.3-linux-amd64 /opt/maven-mvnd
  
  # append environment variables to ~/.zshrc
  $ nano ~/.zshrc
  # Maven Daemon
  export MVND_HOME="/opt/maven-mvnd"
  export MAVEN_HOME=$MVND_HOME/mvn
  export PATH=$MVND_HOME/bin:$MAVEN_HOME/bin:$PATH
  
  $ source ~/.zshrc
  $ mvnd -v
  Apache Maven Daemon (mvnd) 1.0.3 linux-amd64 native client (824a1fd42088e27dec6cc7cc392b9122379e7bf0)
  Terminal: org.jline.terminal.impl.PosixSysTerminal with pty org.jline.terminal.impl.jni.linux.LinuxNativePty
  Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
  Maven home: /opt/maven-mvnd/mvn
  Java version: 17.0.18, vendor: Azul Systems, Inc., runtime: /opt/java/zulu17.64.17-ca-jdk17.0.18-linux_x64
  Default locale: zh_CN, platform encoding: UTF-8
  OS name: "linux", version: "6.12.48-1-manjaro", arch: "amd64", family: "unix"
  
  $ mvn -v
  ```

## Apache JMeter

Apache JMeter is a Java application for testing the performance and functionality of applications, servers, protocols, and services.

![](https://jmeter.apache.org/images/screenshots/example-simple-plan.png)

[Download Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi)

```shell
# install
$ paru -S jmeter

# create the environment helper script
$ sudo nano /opt/jmeter/setenv.sh

# set the JVM UI scale
JVM_ARGS="-Dsun.java2d.uiScale=2.0"
```

## JetBrains WebStorm

An IDE for JavaScript and TypeScript.

![](https://www.jetbrains.com/webstorm/inc/overview/junie-section/img/junie.png)

[Download WebStorm](https://www.jetbrains.com/zh-cn/webstorm/download/#section=linux)

Option 1: install with JetBrains Toolbox.

Option 2: install manually.

```shell
# extract and move to /opt
tar zxvf WebStorm-2024.3.4.tar.gz
sudo mkdir /opt/jetbrains
sudo mv WebStorm-243.25659.40/ /opt/jetbrains/webstorm
# create a desktop file
$ sudo nano /usr/share/applications/webstorm.desktop

[Desktop Entry]
Name=WebStorm
Comment=The JavaScript and TypeScript IDE by JetBrains
GenericName=IDE
Exec=/opt/jetbrains/webstorm/bin/webstorm %F
Icon=/opt/jetbrains/webstorm/bin/webstorm.svg
Type=Application
# disable startup progress notifications
StartupNotify=false
# WM_CLASS for window association
StartupWMClass=jetbrains-webstorm
Categories=TextEditor;Development;IDE;
MimeType=application/xhtml+xml;text/javascript;text/css;
Keywords=webstorm;
```

## JetBrains PyCharm

A Python IDE for data science and web development.

![](https://www.jetbrains.com/pycharm/download/img/download.png)

[Download PyCharm](https://www.jetbrains.com/zh-cn/pycharm/download/?section=linux)

Option 1: install with JetBrains Toolbox.

Option 2: install manually.

```shell
# extract and move to /opt
tar zxvf pycharm-2025.1.2.tar.gz
sudo mkdir /opt/jetbrains
sudo mv pycharm-2025.1.2 /opt/jetbrains/pycharm
# create a desktop file
$ sudo nano /usr/share/applications/pycharm.desktop

[Desktop Entry]
Name=PyCharm
Comment=PyCharm is a Python IDE for professional developers by JetBrains.
GenericName=IDE
Exec=/opt/jetbrains/pycharm/bin/pycharm %F
Icon=/opt/jetbrains/pycharm/bin/pycharm.svg
Type=Application
# disable startup progress notifications
StartupNotify=false
# WM_CLASS for window association
StartupWMClass=jetbrains-pycharm
Categories=TextEditor;Development;IDE;
MimeType=text/x-python;application/x-python;
Keywords=pycharm;
```

## Python + pipx + cnpip + Miniforge + uv

The system Python is available by default, but global `pip install` runs into the externally-managed-environment restriction:

```shell
$ pip install cnpip

error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try 'pacman -S
    python-xyz', where xyz is the package you are trying to
    install.

    If you wish to install a non-Arch-packaged Python package,
    create a virtual environment using 'python -m venv path/to/venv'.
    Then use path/to/venv/bin/python and path/to/venv/bin/pip.

    If you wish to install a non-Arch packaged Python application,
    it may be easiest to use 'pipx install xyz', which will manage a
    virtual environment for you. Make sure you have python-pipx
    installed via pacman.

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.
```

Use the officially suggested solution, `pipx`:

```shell
# install pipx with pacman
sudo pacman -S python-pipx
# install cnpip with pipx
pipx install cnpip
# switch to the fastest pip mirror
cnpip set
# install uv with pipx
pipx install uv
```

If you also want a Python environment fully independent from the system Python, install Miniforge:

```shell
# download the Miniforge installer through the proxy
$ proxychains -q curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
# or
$ proxychains -q wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
# or
$ proxychains -q axel -n 10 "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"

# install Miniforge
$ bash Miniforge3-$(uname)-$(uname -m).sh

# initialize it during installation
Proceed with initialization? [yes|no]
[no] >>> yes

# open a new terminal and verify
$ conda --version
conda 26.1.1
```

Conda mirror configuration:

```shell
# create the global conda config
$ nano ~/.condarc

channels:
  - conda-forge
mirrored_channels:
  conda-forge:
    - https://conda.anaconda.org/conda-forge
    - https://prefix.dev/conda-forge
show_channel_urls: true
custom_channels:
  conda-forge: https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud

# show the active config sources
$ conda config --show-sources

# create a test environment with Python 3.11
conda create -n test-conda-env python=3.11
# activate it
conda activate test-conda-env
# deactivate it
conda deactivate
# remove it
conda remove -n test-conda-env --all
# list all conda environments
conda env list
```

Global uv mirror configuration:

```shell
# create the uv config directory and file
$ mkdir ~/.config/uv
$ nano ~/.config/uv/uv.toml

[[index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true

# create a test environment
$ cd /tmp
$ uv venv test-env
# activate it
$ source test-env/bin/activate
# dry-run a torch install
(test-env) $ uv pip install torch --dry-run
# leave the environment
(test-env) $ deactivate
# remove it
$ rm -rf test-env
```

## Android Studio

Android Studio is the official IDE for Android development.

![](https://developer.android.google.cn/static/images/studio/studio-hero-image_1440.png)

[Download Android Studio](https://developer.android.google.cn/studio?hl=zh-cn)

Option 1: install with JetBrains Toolbox.

Option 2: install manually.

```shell
# extract and move to /opt
tar zxvf android-studio-2025.2.1.7-linux.tar.gz
sudo mv android-studio /opt/jetbrains/android-studio
# create a desktop file
$ sudo nano /usr/share/applications/android-studio.desktop

[Desktop Entry]
Name=Android Studio
Comment=Android Studio is the official IDE for Android development, and includes everything you need to build Android apps.
GenericName=IDE
Exec=/opt/jetbrains/android-studio/bin/studio %F
Icon=/opt/jetbrains/android-studio/bin/studio.png
Type=Application
# disable startup progress notifications
StartupNotify=false
# WM_CLASS for window association
StartupWMClass=jetbrains-studio
Categories=TextEditor;Development;IDE;
MimeType=text/x-java;text/x-kotlin;text/x-groovy;application/xml;text/xml;application/vnd.android.package-archive;inode/directory;
Keywords=android;studio;
```

### Install Android SDK / NDK / Command-line Tools

After the first launch, open `Tools` -> `SDK Manager`, or go to `Settings` -> `Language & Frameworks` -> `Android SDK`:

1. In `SDK Platforms`, install the Android API levels you need, ideally including at least one stable version such as API 35 or 36.
2. In `SDK Tools`, install:
   - `Android SDK Build-Tools`
   - `NDK (Side by side)`
   - `Android SDK Command-line Tools (latest)`
   - `Android SDK Platform-Tools`

Verify the install location afterwards:

```shell
$ ls -lah ~/Android/Sdk
$ ls -1 ~/Android/Sdk/ndk
29.0.14206865
```

Append the environment variables to `~/.zshrc`:

```shell
# Android SDK / NDK
export ANDROID_HOME="$HOME/Android/Sdk"
export NDK_HOME="$ANDROID_HOME/ndk/29.0.14206865"
# Android command-line tools + Android Studio
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/emulator:/opt/jetbrains/android-studio/bin:$PATH"
```

If you installed Android Studio through JetBrains Toolbox, replace `/opt/jetbrains/android-studio/bin` with the actual install path.

Apply the changes and verify:

```shell
source ~/.zshrc
adb version
sdkmanager --version
echo $ANDROID_HOME
echo $NDK_HOME
which studio
```

### Install the Chinese Language Plugin

The example below edits `plugins/localization-zh/lib/localization-zh.jar` from the installed IDEA directory. Using the package from [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/13710/versions), such as [v242.152](https://plugins.jetbrains.com/plugin/download?rel=true&updateId=557305), works similarly.

You can also use the helper script directly:

```shell
# with curl; auto-detects JetBrains IDE and Android Studio
curl -fsSL https://raw.githubusercontent.com/duanluan/shell-scripts/main/prepare-jetbrains-zh-plugin.sh | bash

# with wget; or specify locations explicitly with --jb and --as
wget -qO- https://raw.githubusercontent.com/duanluan/shell-scripts/main/prepare-jetbrains-zh-plugin.sh | bash -s -- --jb /opt/jetbrains/intellij-idea-ultimate --as /opt/jetbrains/android-studio
```

Manual steps:

```shell
# check the Android Studio build
$ cat /opt/jetbrains/android-studio/build.txt 
AI-252.27397.103.2522.14617522% 

# copy the Chinese plugin JAR from IDEA into Downloads
sudo cp /opt/jetbrains/intellij-idea-ultimate/plugins/localization-zh/lib/localization-zh.jar ~/Downloads/
cd ~/Downloads/
# extract META-INF/plugin.xml
unzip localization-zh.jar META-INF/plugin.xml
```

Edit `META-INF/plugin.xml`:

- change `<version>253.29346.138</version>` to `<version>AI-252.25557.131</version>`
- change `<idea-version since-build="253.29346.138" until-build="253.29346.138"/>` to `<idea-version since-build="AI-252.27397.103" until-build="252.*"/>`
- clear the content inside `<description>` and keep only `<description></description>`

```shell
# update plugin.xml back into the JAR
sudo zip localization-zh.jar META-INF/plugin.xml
```

In Android Studio, go to `Settings` -> `Plugins` -> gear icon in the upper-right -> `Install Plugin from Disk...`, choose the modified `localization-zh.jar`, and restart the app.

Then go to `Settings` -> `Appearance & Behavior` -> `System Settings` -> `Language and Region` and choose `Chinese (Simplified)` under `Language`.

## Visual Studio Code

An open-source, lightweight code editor.

![](https://code.visualstudio.com/assets/docs/getstarted/userinterface/hero.png)

[Download Visual Studio Code](https://code.visualstudio.com/download)

```shell
paru -S visual-studio-code-bin
```

## Rebased

A Git client built on the IntelliJ Platform.

![](https://raw.githubusercontent.com/DetachHead/rebased/refs/heads/master/screenshot.png)

[DetachHead/rebased - GitHub](https://github.com/DetachHead/rebased)

```shell
paru -S rebased-bin
```

### Install the Chinese Language Plugin

```shell
# with curl; auto-detect the rebased location and prefer the bundled plugin from an installed JetBrains IDE
curl -fsSL https://raw.githubusercontent.com/duanluan/shell-scripts/main/prepare-jetbrains-zh-plugin.sh | bash -s -- --ide rebased

# with wget; explicitly use IntelliJ IDEA as the source and specify the rebased location
wget -qO- https://raw.githubusercontent.com/duanluan/shell-scripts/main/prepare-jetbrains-zh-plugin.sh | bash -s -- --jb /opt/jetbrains/intellij-idea-ultimate --ide /opt/rebased
```

After the script finishes, restart Rebased.

Then go to `Settings` -> `Appearance & Behavior` -> `System Settings` -> `Language and Region` and choose `Chinese (Simplified) 简体中文` under `Language`.

## FVM + Flutter Mirrors + Dart

```shell
# download the FVM installer
wget https://fvm.app/install.sh
# install FVM through the proxy
proxychains -q bash install.sh

# append PATH
echo 'export PATH="$HOME/fvm/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# install the stable Flutter SDK through the proxy
proxychains -q fvm install stable

# make stable the global default
$ fvm global stable 
Flutter SDK: Channel: Stable is now global

# inspect the FVM cache
$ fvm list
Cache directory:  /home/duanluan/fvm/versions
Directory Size: 739.33 MB

# check the Flutter version through FVM
$ fvm flutter --version
Flutter 3.38.5 • channel stable • https://github.com/flutter/flutter.git
Framework • revision f6ff1529fd (4 weeks ago) • 2025-12-11 11:50:07 -0500
Engine • hash c108a94d7a8273e112339e6c6833daa06e723a54 (revision 1527ae0ec5) (27 days ago) • 2025-12-11 15:04:31.000Z
Tools • Dart 3.10.4 • DevTools 2.51.1

# check the Dart SDK version through FVM
$ fvm dart --version
Dart SDK version: 3.10.4 (stable) (Tue Dec 9 00:01:55 2025 -0800) on "linux_x64"
```

- Flutter SDK path: `/home/duanluan/fvm/versions/stable`
- Dart SDK path: `/home/duanluan/fvm/versions/stable/bin/cache/dart-sdk`

Check the environment and fix common issues:

```shell
# inspect the current environment
$ proxychains -q fvm flutter doctor -v

[!] Flutter (Channel stable, 3.35.7, on Manjaro Linux 6.12.48-1-MANJARO, locale zh_CN.UTF-8) [29ms]
    • Flutter version 3.35.7 on channel stable at /home/duanluan/fvm/versions/stable
    ! Upstream repository https://gh-proxy.com/https://github.com/flutter/flutter.git is not a standard remote.
      Set environment variable "FLUTTER_GIT_URL" to https://gh-proxy.com/https://github.com/flutter/flutter.git to dismiss this
      error.
    • Framework revision adc9010625 (3 weeks ago), 2025-10-21 14:16:03 -0400
    • Engine revision 035316565a
    • Dart version 3.9.2
    • DevTools version 2.48.0
    • Feature flags: enable-web, enable-linux-desktop, enable-macos-desktop, enable-windows-desktop, enable-android,
      enable-ios, cli-animations, enable-lldb-debugging
    • If those were intentional, you can disregard the above warnings; however it is recommended to use "git" directly to
      perform update checks and upgrades.

[!] Android toolchain - develop for Android devices (Android SDK version 36.1.0) [193ms]
    • Android SDK at /home/duanluan/Android/Sdk
    • Emulator version 36.2.12.0 (build_id 14214601) (CL:N/A)
    ✗ cmdline-tools component is missing.
      Try installing or updating Android Studio.
      Alternatively, download the tools from https://developer.android.com/studio#command-line-tools-only and make sure to set
      the ANDROID_HOME environment variable.
      See https://developer.android.com/studio/command-line for more details.
    ✗ Android license status unknown.
      Run `flutter doctor --android-licenses` to accept the SDK licenses.
      See https://flutter.dev/to/linux-android-setup for more details.

[✗] Chrome - develop for the web (Cannot find Chrome executable at google-chrome) [9ms]
    ! Cannot find Chrome. Try setting CHROME_EXECUTABLE to a Chrome executable.

[✓] Linux toolchain - develop for Linux desktop [257ms]
    • clang version 20.1.8
    • cmake version 4.1.1
    • ninja version 1.12.1
    • pkg-config version 2.5.1
    • OpenGL core renderer: AMD Radeon 780M Graphics (radeonsi, phoenix, LLVM 20.1.8, DRM 3.61, 6.12.48-1-MANJARO) (X11)
    • OpenGL core version: 4.6 (Core Profile) Mesa 25.2.3-arch1.2 (X11)
    • OpenGL core shading language version: 4.60 (X11)
    • OpenGL ES renderer: AMD Radeon 780M Graphics (radeonsi, phoenix, LLVM 20.1.8, DRM 3.61, 6.12.48-1-MANJARO) (X11)
    • OpenGL ES version: OpenGL ES 3.2 Mesa 25.2.3-arch1.2 (X11)
    • OpenGL ES shading language version: OpenGL ES GLSL ES 3.20 (X11)
    • GL_EXT_framebuffer_blit: yes (X11)
    • GL_EXT_texture_format_BGRA8888: yes (X11)

[✓] Android Studio (version 2025.2.1) [8ms]
    • Android Studio at /opt/jetbrains/android-studio
    • Flutter plugin can be installed from:
      🔨 https://plugins.jetbrains.com/plugin/9212-flutter
    • Dart plugin can be installed from:
      🔨 https://plugins.jetbrains.com/plugin/6351-dart
    • Java version OpenJDK Runtime Environment (build 21.0.8+-14196175-b1038.72)

[✓] IntelliJ IDEA Ultimate Edition (version 2025.2) [7ms]
    • IntelliJ at /opt/jetbrains/intellij-idea-ultimate
    • Flutter plugin can be installed from:
      🔨 https://plugins.jetbrains.com/plugin/9212-flutter
    • Dart plugin can be installed from:
      🔨 https://plugins.jetbrains.com/plugin/6351-dart

[✓] Connected device (1 available) [56ms]
    • Linux (desktop) • linux • linux-x64 • Manjaro Linux 6.12.48-1-MANJARO

[✓] Network resources [1,696ms]
    • All expected network resources are available.

! Doctor found issues in 3 categories.
```

- Change the Flutter SDK mirror:

  ```shell
  cd /home/duanluan/fvm/versions/stable
  git remote set-url origin https://mirrors.tuna.tsinghua.edu.cn/git/flutter-sdk.git
  
  # append environment variables
  $ nano ~/.zshrc
  
  # flutter
  export PUB_HOSTED_URL="https://mirrors.tuna.tsinghua.edu.cn/dart-pub"
  export FLUTTER_STORAGE_BASE_URL="https://mirrors.tuna.tsinghua.edu.cn/flutter"
  export FLUTTER_GIT_URL="https://mirrors.tuna.tsinghua.edu.cn/git/flutter-sdk.git"
  
  # reload the config
  $ source ~/.zshrc
  ```

- Fix `Unable to locate Android SDK`:

  Install Android Studio as described above and let it install the Android SDK and related tools.

- Fix `cmdline-tools component is missing`:
  
  In Android Studio, go to `Settings` -> `Language & Frameworks` -> `Android SDK` -> `SDK Tools`, check `Android SDK Command-line Tools (latest)`, and install it.

  ![](../assets/20251109203812.png)

  Then run `fvm flutter doctor --android-licenses` and answer `y` to all prompts.

- Fix `Cannot find Chrome executable at google-chrome`:

  Install Google Chrome as described in the system tools section, then set:

  ```shell
  # append environment variables
  $ nano ~/.zshrc
  
  # chrome
  export CHROME_EXECUTABLE="/usr/bin/google-chrome-stable"
  
  # reload the config
  $ source ~/.zshrc
  ```

- Fix `Due to an error, the doctor check did not complete.` and `Error: Unable to run "adb"`:

  Run `fvm flutter doctor -v` **without** the proxy.

## WeChat Dev Tools

[msojocs/wechat-web-devtools-linux](https://github.com/msojocs/wechat-web-devtools-linux)

```shell
$ cd /opt
$ sudo git clone --recurse-submodules https://github.com/msojocs/wechat-web-devtools-linux.git
$ cd wechat-web-devtools-linux
$ sudo tools/build-with-docker.sh

Unable to find image 'msojocs/wechat-devtools-build:v1.0.6' locally
docker: Error response from daemon: Get "https://registry-1.docker.io/v2/": context deadline exceeded

# replace the image source
$ sudo sed -i 's|msojocs/wechat-devtools-build:v1.0.6|swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/msojocs/wechat-devtools-build:v1.0.6|g' tools/build-with-docker.sh

# build the dev tools
$ sudo tools/build-with-docker.sh
# create a desktop file
$ sudo nano /usr/share/applications/wechat-web-devtools.desktop

[Desktop Entry]
Name=WeChat Dev Tools
Name[zh_CN]=微信开发者工具
Comment=The development tools for wechat projects
Comment[zh_CN]=提供微信开发相关项目的开发IDE支持
Categories=Development;WebDevelopment;IDE;
Exec=/opt/wechat-web-devtools-linux/bin/wechat-devtools
Icon=/opt/wechat-web-devtools-linux/res/icons/wechat-devtools.svg
Type=Application
Terminal=false
StartupWMClass=wechat-devtools
Actions=
MimeType=x-scheme-handler/wechatide
```

## Rust + Cargo Mirrors

```shell
# install the base development packages and rustup
$ sudo pacman -S base-devel rustup

:: rustup-1.28.2-3 conflicts with rust-1:1.89.0-1. Remove rust? [y/N] y

# permanently enable the rustup mirror
$ echo 'export RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup' >> ~/.zshrc
$ echo 'export RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup' >> ~/.zshrc
$ source ~/.zshrc

# install the stable toolchain
$ rustup default stable

  stable-x86_64-unknown-linux-gnu installed - rustc 1.91.1 (ed61e7d7e 2025-11-07)
```

Configure a Cargo mirror:

```shell
mkdir -vp ${CARGO_HOME:-$HOME/.cargo}

cat << EOF | tee -a ${CARGO_HOME:-$HOME/.cargo}/config.toml
[source.crates-io]
replace-with = 'mirror'

[source.mirror]
registry = "https://mirrors.tuna.tsinghua.edu.cn/git/crates.io-index.git"
EOF
```

Verify the installation:

```shell
$ rustc --version
rustc 1.91.1 (ed61e7d7e 2025-11-07)
```

Revert Rustup and Cargo back to the official sources:

```shell
# 1) remove the Rustup mirror environment variables from your shell config
sed -i '/RUSTUP_UPDATE_ROOT=.*mirrors.tuna.tsinghua.edu.cn/d' ~/.zshrc
sed -i '/RUSTUP_DIST_SERVER=.*mirrors.tuna.tsinghua.edu.cn/d' ~/.zshrc
source ~/.zshrc

# 2) run one update against the official server so rustup truly switches back
RUSTUP_DIST_SERVER="https://static.rust-lang.org" rustup update
```

Remove the Cargo mirror by deleting this block from `${CARGO_HOME:-$HOME/.cargo}/config.toml`:

```toml
[source.crates-io]
replace-with = 'mirror'

[source.mirror]
registry = "https://mirrors.tuna.tsinghua.edu.cn/git/crates.io-index.git"
```

- [rustup | Tsinghua Open Source Mirror Help](https://mirrors.tuna.tsinghua.edu.cn/help/rustup/)
- [crates.io-index.git | Tsinghua Open Source Mirror Help](https://mirrors.tuna.tsinghua.edu.cn/help/crates.io-index.git/)

## Apifox

An all-in-one collaboration platform for API design, development, and testing.

![](https://cdn.apifox.com/www/assets/image/index/main-interface.webp)

[Download Apifox](https://docs.apifox.com/download)

```shell
paru -S apifox
```

## Apipost

An API development and management tool.

![](https://img.cdn.apipost.cn/company_logo/banner_content.svg)

[Download Center - Apipost](https://www.apipost.cn/download.html)

```shell
paru -S apipost-bin
```

## Postman

Postman is a leading API platform that turns API development from a fragmented multi-tool workflow into a unified collaborative process spanning design, testing, documentation, and monitoring.

![](https://voyager.postman.com/illustration/response-screenshot.svg)

[Download Postman](https://www.postman.com/downloads/)

```shell
paru -S postman-bin
```

## Navicat Premium

Navicat Premium is a powerful all-in-one database development solution that can seamlessly connect to multiple databases from a single application, including MySQL, PostgreSQL, MongoDB, MariaDB, SQL Server, Oracle, SQLite, Redis, and Snowflake. It is also compatible with GaussDB, OceanBase, TiDB, PolarDB, and major cloud databases from Alibaba Cloud, Tencent Cloud, and Huawei Cloud.

![](https://www.navicat.com.cn/images/product_screenshot/Screenshot_Navicat_17_Premium_Linux_Main_screen_CN.png)

```shell
# Install
paru -S navicat17-premium-en
# Install the Lite version
paru -S navicat-premium-lite-en

# Please support genuine software. Purchasing a legitimate license provides better technical support and helps developers keep improving the product.
# Reset the trial
curl -fsSLO https://raw.githubusercontent.com/duanluan/shell-scripts/main/navicat-manager.sh
chmod +x navicat-manager.sh
./navicat-manager.sh reset
```

- For `ORA-12737:Instant Client Light:unsupported server character set ZHS16GBK`:

  Download the `Basic Package (ZIP)` under `Instant Client for Linux` from [Oracle Instant Client Downloads](https://www.oracle.com/database/technologies/instant-client/downloads.html).
  
  ```shell
  unzip instantclient-basic-linux.x64-23.26.1.0.0.zip
  sudo mv instantclient_23_26 /opt/navicat17-premium-en/
  ```
  
  In Navicat, go to `Tools` -> `Options` -> `Environment` -> `OCI Environment`, uncheck `Use bundled OCI libraries`, and change `OCI library (libclntsh.so)` to `/opt/navicat17-premium-en/instantclient_23_26/libclntsh.so`.


- **Dameng ODBC Note**: Do not run `install_odbc.sh` from the Dameng driver directory. It writes `/etc/ld.so.conf.d/dameng_odbc.conf` and `/etc/ld.so.conf.d/dameng_odbc_flatpak.conf`, then runs `ldconfig`, which can make core system programs load third-party libraries and prevent the system from booting normally. For the recovery steps, see [System Will Not Boot After Navicat + Dameng ODBC](../questions.md#system-will-not-boot-after-navicat-dameng-odbc).

## DBX

20 MB lightweight cross-platform database client for 70+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker.

![](https://dl.dbxio.com/assets/screenshot-grid.png)

[DBX - 20 MB to manage 70+ databases! | DBX](https://dbxio.com/en)

```shell
paru -S dbx-bin
```

## JetBrains DataGrip

A powerful cross-platform IDE for relational and NoSQL databases.

![](https://www.jetbrains.com/datagrip/inc/overview-content/parts/features-section/img/code-of-console.png)

[Download DataGrip](https://www.jetbrains.com/datagrip/download/?section=linux)

Install it through JetBrains Toolbox.

## DBeaver Enterprise Edition

A full-featured database management tool.

![](https://dbeaver.com/wp-content/uploads/2023/06/Screen-Shot-2022-08-11-at-11.18.51-AM-1024x659-1.png)

[Download DBeaver Ultimate](https://dbeaver.com/download/ultimate/)

```shell
# option 1: install directly if dbeaver-agent supports the same version
paru -S dbeaver-ee

# option 2: install a specific version depending on dbeaver-agent compatibility
git clone https://aur.archlinux.org/dbeaver-ee.git
cd dbeaver-ee
# switch to the required version, 25.0 here as an example
git checkout 18d7fe23f27e70c2db8ec413d3fdafa3ca355a34
makepkg -si
```

DBeaver Agent:

1. Install DBeaver Agent:

   Download the archive from [Releases · wgzhao/dbeaver-agent](https://github.com/wgzhao/dbeaver-agent/releases).

   ```shell
   sudo mv dbeaver-agent.jar /opt/dbeaver-ee/dbeaver-agent.jar

   # v25.0 example
   # unzip dbeaver-agent-25.0-SNAPSHOT-jar-with-dependencies.jar.zip
   # sudo mv dbeaver-agent-25.0-SNAPSHOT-jar-with-dependencies.jar /opt/dbeaver-ee/dbeaver-agent.jar
   ```

2. Configure DBeaver:

   ```shell
   # append the following after -vmargs
   $ sudo nano /opt/dbeaver-ee/dbeaver.ini
   -javaagent:/opt/dbeaver-ee/dbeaver-agent.jar
   -Xbootclasspath/a:/opt/dbeaver-ee/dbeaver-agent.jar
   ```

3. Handle the JRE dependency:
  
   If JDK/JRE 21+ is already installed, you can skip this.
    
   Download JRE 21 from [Azul Zulu](https://www.azul.com/downloads/#downloads-table-zulu).

   ```shell
   tar zxvf zulu21.42.19-ca-jre21.0.7-linux_x64.tar.gz
   # this directory may not exist
   sudo mv /opt/dbeaver-ee/jre /opt/dbeaver-ee/jre.bak
   sudo mv zulu21.42.19-ca-jre21.0.7-linux_x64 /opt/dbeaver-ee/jre
   ```

4. Block `stats.dbeaver.com`:

   ```shell
   # append to /etc/hosts
   $ sudo nano /etc/hosts
   127.0.0.1 stats.dbeaver.com
   ```

5. Generate a license key:

   ```shell
   $ /opt/dbeaver-ee/jre/bin/java -cp /opt/dbeaver-ee/plugins/\*:/opt/dbeaver-ee/dbeaver-agent.jar com.dbeaver.agent.License -t ee
   --- dbeaver-ee(v25) LICENSE ---
   ……
   --- copy the line above ---
   ```

6. Start DBeaver from the command line and import the license:

   ```shell
   # start from the terminal to inspect logs
   /opt/dbeaver-ee/dbeaver
   ```

   Click `Import License`, paste the generated license string, and confirm.

Please support genuine software. Purchasing a legitimate license provides better technical support and helps developers keep improving the product.

## Another Redis Desktop Manager

A fast and stable Redis desktop GUI client for Windows, macOS, and Linux.

![](https://cdn.jsdelivr.net/gh/qishibo/img/ardm/202411081318491.png)

[Download - Another Redis Desktop Manager](https://goanother.com/cn/#download)

```shell
paru -S another-redis-desktop-manager-bin
```

If startup fails with `FATAL:gpu_data_manager_impl_private.cc(415)] GPU process isn't usable. Goodbye.`:

Search for `Another Redis Desktop Manager` in the launcher, right-click `Edit Applications...`, and append ` --no-sandbox` under `General` -> `Command-line Arguments`. Save and relaunch it.

## Offset Explorer

Offset Explorer, formerly Kafka Tool, is a GUI application for managing and working with Apache Kafka clusters.

[Download - Offset Explorer](https://www.kafkatool.com/download.html)

```shell
# install
$ proxychains -q paru -S offsetexplorer
# fix scaling by appending a VM option
$ sudo nano /opt/offsetexplorer/offsetexplorer.vmoptions

-Dsun.java2d.uiScale=2.0
```

## MobaXterm Pro (Chinese-localized Build)

MobaXterm is an all-in-one remote computing toolbox that includes SSH, X11, RDP, VNC, FTP, MOSH, and more.

![](https://mobaxterm.mobatek.net/img/slider/MobaXterm.png)

- [MobaXterm Download](https://mobaxterm.mobatek.net/download.html)
- [mobaxterm 25.4 Chinese localization - Bing Search](https://cn.bing.com/search?q=mobaxterm%2025.4%20%E6%B1%89%E5%8C%96)
- [wzsx150/MobaXterm_CN](https://github.com/wzsx150/MobaXterm_CN)
- [Mobaxterm Icon](https://dashboardicons.com/icons/mobaxterm)

```shell
export WINEPREFIX=~/.wine-mobaxterm
# initialize the prefix
winecfg
# install Chinese fonts
proxychains -q winetricks cjkfonts
# download MobaXterm yourself and move it into place
mv MobaXterm /home/duanluan/.wine-mobaxterm/drive_c/Program\ Files
# test it
wine /home/duanluan/.wine-mobaxterm/drive_c/Program\ Files/MobaXterm/MobaXterm.exe

# download the icon
wget -O "/home/duanluan/.wine-mobaxterm/drive_c/Program Files/MobaXterm/mobaxterm.png" "https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/mobaxterm.png"
# create a desktop file
$ nano /home/duanluan/.local/share/applications/mobaxterm.desktop

[Desktop Entry]
Categories=Network;TerminalEmulator;
Comment=
Exec=env WINEPREFIX=/home/duanluan/.wine-mobaxterm wine '/home/duanluan/.wine-mobaxterm/drive_c/Program Files/MobaXterm/MobaXterm.exe'
Icon=/home/duanluan/.wine-mobaxterm/drive_c/Program Files/MobaXterm/mobaxterm.png
Name=MobaXterm
NoDisplay=false
Path=
PrefersNonDefaultGPU=false
StartupNotify=true
StartupWMClass=MobaXterm.exe
Terminal=false
TerminalOptions=
Type=Application
X-KDE-SubstituteUID=false
X-KDE-Username=
```

When adding a Mosh session, Wine may report that Mosh is not supported.

## WindTerm

A fast DevOps client supporting SSH, Telnet, Serial, Shell, and SFTP.

![](https://raw.githubusercontent.com/kingToolbox/WindTerm/master/images/screenshots/WindTerm.png)

[Releases · kingToolbox/WindTerm](https://github.com/kingToolbox/WindTerm/releases)

```shell
paru -S windterm-bin
```

If the file manager reports that it cannot create a temporary file:

```shell
sudo mkdir -p /usr/lib/windterm/temp
sudo chmod 1777 /usr/lib/windterm/temp
```

## WoTerm

WoTerm integrates the major remote communication protocols in a single client, including SSH1/SSH2, FTP/FTPS, SFTP, TELNET, RLOGIN, RDP, VNC, shell, serial, TCP, and UDP.

![](https://en.woterm.com/static/images/carousel_1.png)

[Download – WoTerm](https://en.woterm.com/download/)

```shell
paru -S woterm-bin
```

## Motty

A desktop SSH client that puts the terminal, SFTP file panel, port forwarding, VNC/RDP remote desktops and an AI assistant in one native window. Written in Go on Viva, with no Electron, embedded browser or JavaScript layer.

![](https://raw.githubusercontent.com/t8y2/motty/main/assets/readme-hero.png)

[t8y2/motty - GitHub](https://github.com/t8y2/motty)

```shell
paru -S motty-bin
```

- Logs are in `~/.config/motty/logs`; an abnormal exit also leaves a `crash-*.log` there.

## MasterGo

For product managers, MasterGo supports online prototype creation, live access to the latest design files, and one-click high-fidelity prototype generation. For designers, it keeps design files stored and updated in the cloud, supports real-time collaboration, and makes creative work smoother. For engineers, it provides anytime access to design files, automatically extracts annotated code, and exports sliced assets in multiple formats.

![](https://mastergo.com/images/home/develop2.png)

[Professional UI/UX collaborative design software - MasterGo product overview](https://mastergo.com/recommend)

```shell
paru -S mastergo
```
