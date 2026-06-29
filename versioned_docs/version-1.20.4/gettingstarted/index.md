# NeoForge 入门 {#getting-started-with-neoforge}

本节包含如何设置 NeoForge 工作区，以及如何运行和测试你的模组的信息。

## 前置条件 {#prerequisites}

- 熟悉 Java 编程语言，尤其是其面向对象、多态、泛型和函数式特性。
- 已安装 Java 17 Development Kit（JDK）和 64 位 Java Virtual Machine（JVM）。NeoForge 推荐并正式支持 [Microsoft builds of OpenJDK][jdk]，但其他 JDK 通常也可以使用。

:::caution
请确保你使用的是 64 位 JVM。一种检查方式是在终端运行 `java -version`。使用 32 位 JVM 时可能会出现问题，因为 32 位 JVM 对许多东西的支持正在消失。
:::

- 熟悉你选择的集成开发环境（IDE）。
   - NeoForge 正式支持 [IntelliJ IDEA][intellij] 和 [Eclipse][eclipse]，二者都有集成的 Gradle 支持。不过，任何 IDE 都可以使用，从 Netbeans、Visual Studio Code 到 Vim 或 Emacs 都可以。
- 熟悉 [Git][git] 和 [GitHub][github]。这在技术上不是必需的，但会让你的生活轻松很多。

## 设置工作区 {#setting-up-the-workspace}

- 打开 [Mod Developer Kit（MDK）][mdk] GitHub 仓库，点击“Use this template”，并把新创建的仓库克隆到本地机器。
   - 如果你不想使用 GitHub，或想获取较旧提交的模板，也可以下载仓库 ZIP（Code -> Download ZIP）并解压。
- 打开 IDE 并导入 Gradle 项目。Eclipse 和 IntelliJ IDEA 会自动为你完成。如果你的 IDE 不会自动这样做，也可以通过 `gradlew` 终端命令完成。
   - 第一次这样做时，Gradle 会下载 NeoForge 的所有依赖，包括 Minecraft 本身，并反编译它们。这可能需要相当长时间（最多一小时，取决于硬件和网络强度）。
   - 每当你修改 Gradle 文件后，都需要重新加载 Gradle 变更，可以通过 IDE 中的“Reload Gradle”按钮，或再次通过 `gradlew` 终端命令完成。

## 自定义模组信息 {#customizing-your-mod-information}

模组的许多基本属性都可以在 `gradle.properties` 文件中修改。这包括模组名称、模组版本等基础内容。更多信息请参阅 `gradle.properties` 文件中的注释，或参阅 [`gradle.properties` 文件文档][properties]。

如果想进一步修改构建流程，可以编辑 `build.gradle` 文件。NeoGradle 是 NeoForge 的 Gradle 插件，提供多个配置选项，其中一部分会在 `build.gradle` 文件的注释中解释。完整文档请参阅 [NeoGradle 文档][neogradle]。

:::caution
只有在你知道自己在做什么时，才编辑 `build.gradle` 和 `settings.gradle` 文件。所有基础属性都可以通过 `gradle.properties` 设置。
:::

## 构建并测试模组 {#building-and-testing-your-mod}

要构建你的模组，运行 `gradlew build`。这会在 `build/libs` 中输出一个名为 `<archivesBaseName>-<version>.jar` 的文件。`<archivesBaseName>` 和 `<version>` 是由 `build.gradle` 设置的属性，默认分别来自 `gradle.properties` 文件中的 `mod_id` 和 `mod_version` 值；如果需要，也可以在 `build.gradle` 中修改。生成的 JAR 文件随后可以放入启用 NeoForge 的 Minecraft 设置中的 `mods` 文件夹，或上传到模组分发平台。

要在测试环境中运行模组，可以使用生成的运行配置，或使用相关任务（例如 `gradlew runClient`）。这会从对应的 runs 目录（例如 `runs/client` 或 `runs/server`）启动 Minecraft，并包含任何指定的 source set。默认 MDK 包含 `main` source set，因此写在 `src/main/java` 中的任何代码都会被应用。

### 服务器测试 {#server-testing}

如果你正在运行专用服务器，无论是通过运行配置还是 `gradlew runServer`，服务器都会立即关闭。你需要编辑运行目录中的 `eula.txt` 文件，接受 Minecraft EULA。

接受后，服务器会加载并默认在 `localhost`（或 `127.0.0.1`）下可用。不过，你仍然无法加入，因为服务器默认会进入在线模式，这需要身份验证（Dev 玩家没有该身份验证）。要修复此问题，请再次停止服务器，并把 `server.properties` 文件中的 `online-mode` 属性设为 `false`。现在启动服务器，你就应该能够连接了。

:::tip
你应始终在专用服务器环境中测试你的模组。这包括[仅客户端模组][client]，因为它们加载到服务器上时不应做任何事情。
:::

[client]: ../concepts/sides.md
[eclipse]: https://www.eclipse.org/downloads/
[git]: https://www.git-scm.com/
[github]: https://github.com/
[intellij]: https://www.jetbrains.com/idea/
[jdk]: https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-17
[mdk]: https://github.com/NeoForgeMDKs/MDK-1.20.4-NeoGradle
[neogradle]: https://docs.neoforged.net/neogradle/docs/
[properties]: modfiles.md#gradleproperties
