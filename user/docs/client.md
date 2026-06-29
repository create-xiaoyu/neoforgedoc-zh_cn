---
sidebar_position: 1
---

# 安装 NeoForge 客户端

_本文假设你[已经安装了正确版本的 Java][java]，并且使用的是（原版）Minecraft 启动器。如果你使用[第三方启动器][launchers]，请改为查阅它们的文档。_

## 安装 {#installing}

要安装 NeoForge：

- 关闭 Minecraft Launcher。
- 从 [NeoForged 网站][neoforged]下载安装器 `.jar`。
- 确保选择了 `Install client`，然后点击 `Proceed`。
- 打开 Minecraft Launcher。此时应出现一个 NeoForged 运行选项。

现在，虽然你可以使用该运行选项，但在处理模组实例时，建议改用自定义启动配置，以便将模组与原版游戏隔离。为此，Minecraft Launcher 允许你在 Installations 选项卡中创建自定义配置：

- 前往 Installations 选项卡。
- 点击 “New Installation”。
- 为新的安装配置命名。
- 选择所需的 NeoForge 版本。
- 选择游戏目录。它应当是标准 [`.minecraft`][dotminecraft] 目录之外的单独文件夹。
- 按 “Install” 并启动该配置。

## 添加模组 {#adding-mods}

启动游戏一次后，指定的游戏目录中会出现一个 `mods` 文件夹。这里就是你放置模组文件的位置。

模组文件只应从可信来源下载。通常建议你从 [CurseForge][curseforge] 或 [Modrinth][modrinth] 获取模组。

## 更新 {#updating}

要更新 NeoForge 版本，只需按上文所述下载并运行新版 NeoForge 的安装器。然后，在启动器中前往 Installations 选项卡，将你的 NeoForge 配置中的版本改为新版本。

:::danger
更新 NeoForge 或模组之前，务必备份你的世界！

要备份世界，请打开游戏目录并选择 `saves` 子文件夹。然后，将与你的世界名称相同的文件夹（例如 `New World`）复制到安全位置。

如果更新期间出现任何问题，请删除已更新的世界文件夹，将 NeoForge 和/或模组降级回之前使用的版本，然后把世界备份复制回 `saves` 文件夹。
:::

## 安装整合包 {#installing-modpacks}

Minecraft Launcher 不提供自动安装模组集合及其关联配置文件（即整合包）的功能。这通常属于[第三方启动器][launchers]的范围。

:::tip
如果你正在自己构建整合包，建议阅读[整合包文档][modpack]，其中包含一些技巧和建议。
:::

[curseforge]: https://www.curseforge.com/minecraft/search?class=mc-mods
[dotminecraft]: https://minecraft.wiki/w/.minecraft
[java]: index.md#java
[launchers]: launchers.md
[modpack]: /modpack/docs
[modrinth]: https://modrinth.com/mods
[neoforged]: https://neoforged.net
