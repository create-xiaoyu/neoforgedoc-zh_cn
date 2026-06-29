---
sidebar_position: 4
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 故障排除与 FAQ

本页列出安装或运行 NeoForge 整合包时的一些常见问题。如果你的问题未在此处涵盖，请参阅[获取支持][support]一节。

## 安装 Java 或 NeoForge {#installing-java-or-neoforge}

### 我下载了安装器文件，但没有办法运行它！ {#i-downloaded-the-installer-file-but-i-have-no-way-of-running-it}

请参阅[安装 Java][installjava]一节。是的，即使你已经安装了 Minecraft: Java Edition，也请这样做。

### 我安装了 Java，但仍然得到错误版本！ {#i-installed-java-but-im-still-getting-the-wrong-version}

这很可能意味着你的 PATH 变量没有设置，或设置不正确。PATH 变量是一个系统变量，用于告诉你的电脑在哪里寻找 Java。要修复它，请根据你的操作系统执行以下操作：

<Tabs defaultValue="windows">
  <TabItem value="windows" label="Windows">
下载并运行 [Jarfix 程序][jarfix]。
  </TabItem>
  <TabItem value="macos" label="MacOS">
打开 Finder。在 Finder 中打开 Applications/Utilities 文件夹，并双击 Terminal。

运行以下命令：

- `echo export "JAVA_HOME=\$(/usr/libexec/java_home)" >> ~/.zshenv`
- `echo export "PATH=$PATH:$JAVA_HOME/bin" >> ~/.zshenv`

然后关闭 Terminal 并重试。
  </TabItem>
  <TabItem value="linux" label="Linux">
许多常见 Linux 发行版都有专门用于管理 PATH 变量的程序。请参阅它们各自的 Java 安装说明：

<ul>
  <li>[在 Arch 上安装 Java][arch]</li>
  <li>[在 Debian 上安装 Java][debian]</li>
  <li>[在 Fedora 上安装 Java][fedora]</li>
  <li>[在 Ubuntu 上安装 Java][ubuntu]</li>
</ul>

如果你使用不同发行版，需要查找该发行版的具体方法，或通过控制台手动设置 PATH 变量。

为此，请打开你的 Linux 发行版的终端。常见名称包括 `GNOME Terminal` 或 `Konsole`，不过会因具体设置而异。

找到 Java 的存储位置。通常，它会类似 `/usr/lib/jvm/java-21-openjdk-amd64`。

运行以下命令：

- `echo export "JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64/" >> ~/.bashrc`（如有需要，请将路径替换为实际路径）
- `echo export "PATH=$PATH:$JAVA_HOME/bin" >> ~/.bashrc`

然后关闭终端并重试。
  </TabItem>
</Tabs>

### 我遇到 “Could not find or load main class @user_jvm_args.txt” 错误，该怎么办？ {#i-am-getting-an-error-saying-could-not-find-or-load-main-class-user_jvm_argstxt-what-do-i-do}

这通常有两个原因：

- 你正在运行过时版本的 Java。请参阅[安装 Java][installjava]一节。
- 你的电脑上安装了多个 Java 版本，可能刚刚安装了其中一个，但电脑仍在使用旧版本。这意味着你的 PATH 变量没有正确设置。请按照[这里][wrongjava]列出的步骤操作。

## 游玩 NeoForge {#playing-neoforge}

<!--
此小节用作 links.neoforged.net/early-display-errors 的目标。请避免更改标题；如确有必要，请同步更新短链接目标。
-->
### 早期显示错误 {#early-display-errors}

如果你正在阅读这里，很可能是因为启动早期出现的错误消息把你重定向到了此处。原因是在尝试构建“早期加载进度”窗口时出了问题，这通常意味着你的系统图形设置有问题。

- 参考 [Minecraft 自己的视频和图形问题 FAQ][mcdriver]，并按其中列出的步骤操作。
- 如果这没有帮助，请尝试更新显卡驱动。请参阅下方的[我遇到视觉问题！][visual]。
- 如果这仍然没有帮助，请[来 Discord 服务器找我们][support]，因为很明显有东西不对。不过作为临时解决方案：
    - 打开你的实例文件夹。如果你使用[第三方启动器][launcher]，它们通常会提供一个类似 “Open Instance Folder” 的按钮。如果你使用原版启动器，请使用你在[模组配置][clientinstall]中设置的文件夹。
    - 导航到 `config` 文件夹。
    - 使用你喜欢的文本编辑器（例如 Windows Notepad）打开 `fml.toml` 文件。
    - 将 `earlyWindowControl=true` 这一行改为 `earlyWindowControl=false`。
    - 保存更改后的文件。
    - 尝试再次启动游戏。

### 我的游戏很卡！我能做什么？ {#my-game-is-lagging-what-can-i-do}

确定问题是在服务器还是客户端（或两者都有）。

- 如果你的游戏 FPS（每秒帧数）很低，请阅读[我的客户端很卡！我能做什么？][clientlag]
- 如果你的游戏 FPS 还可以，但世界很卡（机器运行过慢、生物视觉上落后等），请阅读[我的服务器很卡！我能做什么？][serverlag]

### 我的服务器很卡！我能做什么？ {#my-server-is-lagging-what-can-i-do}

这可能有多种原因。常见元凶是附近实体（= 生物或掉落物）过多，或方块实体（= 箱子、机器等）过多。

如果你想精确拆解到底是什么在造成卡顿，可以尝试使用 [Spark][spark] 模组。Spark 是一个性能分析器，可以告诉你哪些代码路径耗时多久。使用方法：

- 加入一个世界。
- 运行 `/spark profiler` 命令。
- 等待几分钟。
- 运行 `/spark profiler --stop` 命令。
- 打开链接查看；如果你看不懂，可以把它发到 [Discord 服务器][support]的 `#user-support` 频道，我们会尽力帮助你。

### 我的客户端很卡！我能做什么？ {#my-client-is-lagging-what-can-i-do}

这通常是因为 Minecraft 不是一个非常优化的游戏，而模组可能会让情况更糟。

如果你正在运行光影，很可能是你的显卡不够强，无法支持它们。尝试禁用光影，看看问题是否解决。

如果你想精确拆解到底是什么在造成卡顿，可以尝试使用 [Spark][spark] 模组。Spark 是一个性能分析器，可以告诉你哪些代码路径耗时多久。使用方法：

- 加入一个世界。
- 运行 `/sparkc profiler` 命令。（注意这里使用 `/sparkc`，区别于用于分析服务器的 `/spark`。）
- 等待几分钟。
- 运行 `/sparkc profiler --stop` 命令。
- 打开链接查看；如果你看不懂，可以把它发到 [Discord 服务器][support]的 `#user-support` 频道，我们会尽力帮助你。

### 如何找出有问题的模组？ {#how-do-i-find-a-faulty-mod}

如果你需要找出有问题的模组，但没有任何线索知道从哪里开始，最佳选择可能是二分搜索。二分搜索是在许多东西中找出有问题项目的常见方法，不需要逐个检查。换成模组语境，它的步骤如下：

1. 移除现有模组的一半，并把它们放到另一个文件夹中。
    - 确保依赖关系（需要其他模组的模组）保持完整。
2. 运行游戏。
3. 判断问题是否仍然存在。
    - 如果存在：保留当前模组，从第 1 步重复。
    - 如果不存在：将最近添加回来的模组与最近移走的模组交换，并从第 1 步重复。
4. 重复此过程，直到找到有问题的模组。

### 我遇到视觉问题！ {#i-am-having-visual-issues}

视觉问题通常由过时的显卡驱动导致。请根据你的显卡品牌更新显卡驱动：[AMD][amd] | [Intel][intel] | [NVIDIA][nvidia]

如果更新显卡驱动后问题仍然存在，请参阅[获取支持][support]。

## 获取支持 {#getting-support}

如果你的问题未在此处涵盖，可以随时加入 [Discord 服务器][discord]，并在 `#user-support` 频道中寻求帮助。这样做时，如果可以，请提供以下信息：

- 日志（一种特殊的文本文件）。
    - 如果你在安装期间遇到问题，日志位于安装器本身所在位置，文件名是在安装器名称后追加 `.jar`（如果你启用了文件扩展名，则追加 `.log`）。
    - 如果你在游玩期间遇到问题，日志位于你的实例文件夹中。进入 `logs` 文件夹并使用名为 `debug` 的文件；如果你启用了文件扩展名，则使用 `debug.log`。
- 如果你创建了 [Spark 报告][sparkreport]，也请提供。

### 没有 `debug.log`！ {#there-is-no-debuglog}

如果你使用 [CurseForge app][curseforge] 游玩，它可能禁用了 `debug.log` 文件的创建。如果是这样，你需要重新启用它。操作如下：

- 打开 Settings（左下角齿轮图标）。
- 在 Game-Specific Settings 下，导航到 Minecraft。
- 在 Advanced 下，打开 “Enable Forge debug.log” 选项。

然后重新启动游戏，以提供新的 `debug.log`。

如果你没有使用 CurseForge，或者你使用 CurseForge 并启用了日志选项但仍然没有 `debug.log`，则游戏可能在 `debug.log` 甚至还没来得及创建之前就崩溃了。在这种情况下，启动器日志可以帮助我们。

要获取启动器日志，请打开你的 [`.minecraft`][dotminecraft] 文件夹，并找到 `launcher_log` 文件（如果你启用了文件扩展名，则为 `launcher_log.txt`）。

### 我的 .minecraft 文件夹在哪里？ {#where-is-my-minecraft-folder}

根据你的操作系统，`.minecraft` 文件夹可以在以下位置找到：

<Tabs defaultValue="windows">
  <TabItem value="windows" label="Windows">
`%APPDATA%\.minecraft`
  </TabItem>
  <TabItem value="macos" label="MacOS">
`~/Library/Application Support/minecraft`
  </TabItem>
  <TabItem value="linux" label="Linux">
`~/.minecraft`
  </TabItem>
</Tabs>

[amd]: https://www.amd.com/en/support
[arch]: https://wiki.archlinux.org/title/Java
[clientinstall]: client.md#installing
[clientlag]: #my-client-is-lagging-what-can-i-do
[curseforge]: launchers.md#curseforge-app
[debian]: https://wiki.debian.org/Java
[discord]: https://discord.neoforged.net/
[dotminecraft]: #where-is-my-minecraft-folder
[fedora]: https://docs.fedoraproject.org/en-US/quick-docs/installing-java
[intel]: https://www.intel.com/content/www/us/en/support/detect.html
[installjava]: index.md#installing-java
[jarfix]: https://johann.loefflmann.net/en/software/jarfix/index.html
[launcher]: launchers.md
[mcdriver]: https://aka.ms/mcdriver
[nvidia]: https://www.nvidia.com/download/index.aspx
[serverlag]: #my-server-is-lagging-what-can-i-do
[spark]: https://www.curseforge.com/minecraft/mc-mods/spark
[sparkreport]: #my-game-is-lagging-what-can-i-do
[support]: #getting-support
[ubuntu]: https://ubuntu.com/tutorials/install-jre
[visual]: #i-am-having-visual-issues
[wrongjava]: #i-installed-java-but-im-still-getting-the-wrong-version
