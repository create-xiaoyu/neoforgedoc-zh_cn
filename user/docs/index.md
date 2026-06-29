---
sidebar_position: 0
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# NeoForge 用户指南

无论你是普通玩家、整合包开发者还是服务器管理员，本指南都旨在帮助你准备好电脑以运行 NeoForge，并回答一些常见问题。

本指南主要帮助你使用 Mojang 提供的官方 Minecraft 启动器安装 NeoForge。也有许多第三方启动器会为你自动完成大部分流程，其中一些会在[第三方启动器][launchers]一文中提到。

## Java

要运行 NeoForge，你首先需要在电脑上安装 Java。Java 是 Minecraft 和 NeoForge 所使用的编程语言。虽然 Minecraft 会使用启动器下载所需的 Java 版本，但 NeoForge 要求你自行安装 Java。

所需 Java 版本取决于你想运行的 Minecraft 版本：

| Minecraft 版本 | Java 版本 |
|:---------------:|:---------:|
|   1.20.2-1.20.4 |     17    |
|   1.20.5-latest |     21    |

:::info
虽然 NeoForge 存在适用于 Minecraft **1.20.1** 的版本，但我们建议在该版本上改用 Forge，因为 Forge 对 Minecraft 1.20.1 有更长的支持周期。我们只建议在 Minecraft 1.20.2 及更新版本上使用 NeoForge。
:::

### 测试 Java {#testing-for-java}

_如果你确定自己没有安装 Java，可以跳到[安装 Java][installingjava]。_

在许多情况下，你的系统上可能已经安装了 Java。因此，你需要验证版本是否正确。

- 打开终端。打开方式取决于你正在运行的操作系统：

<Tabs defaultValue="windows">
  <TabItem value="windows" label="Windows">
在左下角的开始菜单中搜索 `Command Prompt` 并按 Enter。
  </TabItem>
  <TabItem value="macos" label="MacOS">
打开 Finder。在 Finder 中打开 Applications/Utilities 文件夹，并双击 Terminal。
  </TabItem>
  <TabItem value="linux" label="Linux">
打开你的 Linux 发行版的终端。常见名称包括 `GNOME Terminal` 或 `Konsole`，不过会因具体设置而异。
  </TabItem>
</Tabs>

- 输入以下命令：`java -version`，然后按 Enter。
- 如果显示错误，则说明未安装 Java，可以跳到[安装 Java][installingjava]一节。
- 如果已安装 Java，你应看到以下输出（或类似内容）：
```
openjdk version "21.0.4" 2024-07-16 LTS
OpenJDK Runtime Environment Temurin-21.0.4+7 (build 21.0.4+7-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.4+7 (build 21.0.4+7-LTS, mixed mode, sharing)
```
- 验证 `version` 后的第一个数字是否与目标 Minecraft 版本所需 Java 版本匹配。
  - 例如，`openjdk version "21.0.4" 2024-07-16 LTS` 是 Java 21 版本，因此适用于 Minecraft 1.20.5 及更新版本。
  - 如果版本不匹配，则需要[安装正确的 Java 版本][installingjava]。
- 如果一切顺利，请继续到[安装 NeoForge][installingneoforge]。

### 安装 Java {#installing-java}

安装 Java 的方式取决于你的操作系统。请始终确保获取正确版本的 Java，并确保获取 64 位版本，因为现代 Minecraft 版本不再支持 32 位 Java。

<Tabs defaultValue="windows">
  <TabItem value="windows" label="Windows">
从 [Adoptium 项目](https://adoptium.net/temurin/releases/?version=21&os=windows)下载 JDK `.msi`。在文件系统中打开刚刚下载的 `.msi` 文件，双击它，并完成安装程序。
  </TabItem>
  <TabItem value="windows_server" label="Windows（服务器）">
使用以下 `winget` 命令下载 JDK（如有必要，请更改版本号）：

```
winget install -e --id=Microsoft.OpenJDK.21
```
  </TabItem>
  <TabItem value="macos" label="MacOS">
从 [Adoptium 项目](https://adoptium.net/temurin/releases/?version=21&os=mac)下载 JDK `.pkg`。在文件系统中打开刚刚下载的 `.pkg` 文件，双击它，并完成安装程序。
  </TabItem>
  <TabItem value="linux" label="Linux">
打开你的 Linux 发行版的终端。常见名称包括 `GNOME Terminal` 或 `Konsole`，不过会因具体设置而异。

然后，使用系统的包管理器（例如 Ubuntu 和 Debian 上的 `apt`、CentOS 上的 `yum`、Fedora 上的 `dnf`，或 Arch 上的 `pacman`）安装 Java。包的确切名称可能不同，但类似 `openjdk-21`（如果需要，请替换版本号）通常是不错的尝试。

一些发行版还提供用于安装 Java 的文档和/或额外工具：

<ul>
  <li>[在 Arch 上安装 Java][arch]</li>
  <li>[在 Debian 上安装 Java][debian]</li>
  <li>[在 Fedora 上安装 Java][fedora]</li>
  <li>[在 Ubuntu 上安装 Java][ubuntu]</li>
</ul>

  </TabItem>
</Tabs>

安装后，建议再次[测试 Java][testingforjava]，以确保一切正常。

## 安装 NeoForge {#installing-neoforge}

成功安装 Java 后，现在就可以安装 NeoForge 本身。

- 如果你想在单人游戏中使用 NeoForge，或加入 NeoForge 服务器，请阅读[安装 NeoForge 客户端][client]。
- 如果你想使用 NeoForge 运行服务器，请阅读[安装 NeoForge 服务器][server]。

## 进一步帮助 {#further-help}

本指南涵盖了你作为 NeoForge 用户可能遇到的大多数问题，但它并不打算穷尽所有情况，你可能会遇到这里未涵盖的问题。

常见问题可以在[故障排除与 FAQ][faq] 一文中找到。如需进一步支持，请参阅 FAQ 的[获取支持][support]一节。

[arch]: https://wiki.archlinux.org/title/Java
[client]: client.md
[debian]: https://wiki.debian.org/Java
[faq]: faq.md
[fedora]: https://docs.fedoraproject.org/en-US/quick-docs/installing-java
[installingjava]: #installing-java
[installingneoforge]: #installing-neoforge
[launchers]: launchers.md
[server]: server.md
[support]: faq.md#getting-support
[testingforjava]: #testing-for-java
[ubuntu]: https://ubuntu.com/tutorials/install-jre
