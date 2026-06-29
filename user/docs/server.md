---
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 安装 NeoForge 服务器

_本文假设你[已经安装了正确版本的 Java][java]。_

## 安装 {#installing}

<Tabs defaultValue="unix">
  <TabItem value="unix" label="类 UNIX（Linux、macOS、FreeBSD 等）">
在 Linux、macOS、BSD 或任何类 UNIX 操作系统上运行 NeoForge 服务器，默认你具备使用基础终端命令的能力。


- 导航到你想安装服务器的文件夹。
- 使用以下命令从 Maven 下载安装器 `.jar`（按需替换版本号和 `-beta` 标签）：
<Tabs defaultValue="linux">
  <TabItem value="linux" label="GNU/Linux">
```shell
wget https://maven.neoforged.net/releases/net/neoforged/neoforge/21.4.111-beta/neoforge-21.4.111-beta-installer.jar
```
</TabItem>
<TabItem value="mac" label="macOS">
```shell
curl -LO https://maven.neoforged.net/releases/net/neoforged/neoforge/21.4.111-beta/neoforge-21.4.111-beta-installer.jar
```
</TabItem>
<TabItem value="freebsd" label="FreeBSD">
```shell
fetch https://maven.neoforged.net/releases/net/neoforged/neoforge/21.4.111-beta/neoforge-21.4.111-beta-installer.jar
```
</TabItem>
<TabItem value="openbsd" label="OpenBSD">
```shell
ftp https://maven.neoforged.net/releases/net/neoforged/neoforge/21.4.111-beta/neoforge-21.4.111-beta-installer.jar
```
</TabItem>
</Tabs>
- 使用 `java -jar /path/to/neoforge-installer.jar --installServer` 运行安装器。
- （可选）在新创建的 `user_jvm_args.txt` 文件中修改提供给服务器的 RAM 数量，以及可能的其他 JVM 参数。更多信息请查看该文件中的注释。
- 使用 `./run.sh` 启动服务器。它会在首次运行时关闭。
- 打开 `eula.txt` 文件，将 `eula=false` 改为 `eula=true`。这样做表示你同意在运行服务器时遵守 [Minecraft EULA][eula]。
- 再次使用 `./run.sh` 启动服务器。

你的服务器现在应该可以运行了。你可能还需要进行一些环境设置，例如在系统和/或网络防火墙中开放 Minecraft 端口（默认为 25565）。如果你计划让服务器 24/7 运行，还应安排 cronjob 或类似机制来定期重启。
  </TabItem>
  <TabItem value="windows" label="Windows">
在 Windows 上运行 NeoForge 服务器，默认你具备使用基础终端命令的能力。

- 导航到你想安装服务器的文件夹。
- 使用 `curl` 从 Maven 下载安装器 `.jar`（按需替换版本号和 `-beta` 标签）：
```shell
curl -O https://maven.neoforged.net/releases/net/neoforged/neoforge/21.4.111-beta/neoforge-21.4.111-beta-installer.jar
```
- 使用 `java -jar /path/to/neoforge-installer.jar --installServer` 运行安装器。
- （可选）在新创建的 `user_jvm_args.txt` 文件中修改提供给服务器的 RAM 数量，以及可能的其他 JVM 参数。更多信息请查看该文件中的注释。
- 使用 `.\run.bat` 启动服务器。它会在首次运行时关闭。
- 打开 `eula.txt` 文件，将 `eula=false` 改为 `eula=true`。这样做表示你同意在运行服务器时遵守 [Minecraft EULA][eula]。
- 再次使用 `.\run.bat` 启动服务器。

你的服务器现在应该可以运行了。你可能还需要进行一些环境设置，例如在系统和/或网络防火墙中开放 Minecraft 端口（默认为 25565）。如果你计划让服务器 24/7 运行，还应在 Windows 任务计划程序中安排一个任务来定期重启。
  </TabItem>
</Tabs>

## 添加模组 {#adding-mods}

启动游戏一次后，会出现一个 `mods` 文件夹。这里就是你放置模组文件的位置。

模组文件只应从可信来源下载。通常建议你从 [CurseForge][curseforge] 或 [Modrinth][modrinth] 获取模组。

## 更新 {#updating}

要更新服务器的 NeoForge 版本，只需像旧版本一样下载并运行新版安装器。安装器会在需要时自动替换旧版本的使用位置。

:::danger
更新 NeoForge 或模组之前，务必备份你的世界！
:::

## 安装整合包 {#installing-modpacks}

在服务器上安装预制整合包通常需要一些额外设置。由于整合包是[第三方启动器][launchers]功能，因此在服务器上安装整合包需要此类启动器。

- 按上文所述安装服务器。
- 在你的启动器中，如果整合包提供“server pack”，请安装一个单独的服务器包实例。否则，安装一个单独的普通包实例。
- 将新安装实例的所有内容移动到服务器的游戏文件夹中。
- （可选）从服务器中移除客户端侧模组。
  - 什么算作客户端侧模组并不总是清晰，通常需要试错。客户端侧模组常做的事情是视觉相关内容，例如启用光影或额外资源包功能。
  - 如果你安装的是服务器包，这一步应该已经为你完成。
- 使用 `./run.sh`（Linux）或 `.\run.bat`（Windows）启动服务器。

## 另请参阅 {#see-also}

- [Minecraft Wiki][wiki] 上的[设置 Java 版服务器][wiki1]和[服务器维护][wiki2]；注意，这些文章讨论的是设置原版 Minecraft 服务器，而不是模组服务器

[curseforge]: https://www.curseforge.com/minecraft/search?class=mc-mods
[eula]: https://www.minecraft.net/en-us/eula
[java]: index.md#java
[launchers]: launchers.md
[modrinth]: https://modrinth.com/mods
[wiki]: https://minecraft.wiki/
[wiki1]: https://minecraft.wiki/w/Tutorial:Setting_up_a_Java_Edition_server
[wiki2]: https://minecraft.wiki/w/Tutorial:Server_maintenance
