# NeoForge 入门 {#getting-started-with-neoforge}

本节介绍如何设置 NeoForge 工作区，以及如何运行并测试你的模组。

## 前置要求 {#prerequisites}

- 熟悉 Java 编程语言，尤其是它的面向对象、多态、泛型和函数式特性。
- 安装 Java 21 开发工具包（JDK）和 64 位 Java 虚拟机（JVM）。NeoForge 推荐并官方支持 [Microsoft builds of OpenJDK][jdk]，但其他 JDK 通常也可以正常工作。

:::caution
请确保你使用的是 64 位 JVM。一种检查方法是在终端中运行 `java -version`。Minecraft 不再支持 32 位 JVM。
:::

- 熟悉你选择的集成开发环境（IDE）。
    - NeoForge 官方支持 [IntelliJ IDEA][intellij] 和 [Eclipse][eclipse]，二者都集成了 Gradle 支持。不过你也可以使用任何 IDE，从 NetBeans、Visual Studio Code 到 Vim 或 Emacs 都可以。
- 熟悉 [Git][git] 和 [GitHub][github]。从技术上说这不是必需的，但会让你的开发过程轻松很多。

## 设置工作区 {#setting-up-the-workspace}

- 打开 [Mod Developer Kit（MDK）][mdk] GitHub 仓库，点击 “Use this template”，并将新创建的仓库克隆到本地机器。
      - 如果你不想使用 GitHub，或者想获取较旧提交的模板，也可以下载该仓库的 ZIP（在 Code -> Download ZIP 下）并解压。
- 打开你的 IDE 并导入 Gradle 项目。Eclipse 和 IntelliJ IDEA 会自动为你完成这一步。如果你的 IDE 不会自动导入，也可以通过终端命令 `gradlew` 来完成。
      - 第一次执行时，Gradle 会下载 NeoForge 的所有依赖，包括 Minecraft 本身，并对它们进行反编译。这可能需要相当长的时间（取决于你的硬件和网络状况，最多可能需要一小时）。
      - 每当你修改 Gradle 文件后，都需要重新加载 Gradle 更改，可以通过 IDE 中的 “Reload Gradle” 按钮完成，也可以再次使用终端命令 `gradlew`。

## 自定义你的模组信息 {#customizing-your-mod-information}

模组的许多基础属性都可以在 `gradle.properties` 文件中修改，例如模组名称或模组版本。更多信息请参阅 `gradle.properties` 文件中的注释，或查看 [`gradle.properties` 文件的文档][properties]。

如果你还想进一步修改构建流程，可以编辑 `build.gradle` 文件。NeoGradle 这个 NeoForge 的 Gradle 插件提供了若干配置选项，其中一部分已经在 `build.gradle` 文件中以注释形式说明。完整文档请参阅 [NeoGradle 文档][neogradle]。

## 构建并测试你的模组 {#building-and-testing-your-mod}

要构建你的模组，请运行 `gradlew build`。这会在 `build/libs` 中输出一个名为 `<archivesBaseName>-<version>.jar` 的文件。`<archivesBaseName>` 和 `<version>` 是由 `build.gradle` 设置的属性，默认分别对应 `gradle.properties` 文件中的 `mod_id` 和 `mod_version` 值；如果需要，也可以在 `build.gradle` 中更改它们。生成的 JAR 文件可以放入启用了 NeoForge 的 Minecraft 安装环境的 `mods` 文件夹中，也可以上传到模组分发平台。

要在测试环境中运行你的模组，可以使用生成的运行配置，也可以使用对应任务（例如 `gradlew runClient`）。这会从相应的 runs 目录（例如 `runs/client` 或 `runs/server`）启动 Minecraft，并加载指定的源集。默认 MDK 包含 `main` 源集，因此写在 `src/main/java` 中的任何代码都会生效。

### 服务器测试 {#server-testing}

如果你运行的是专用服务器，无论是通过运行配置还是 `gradlew runServer`，服务器都会立即关闭。你需要编辑运行目录中的 `eula.txt` 文件来接受 Minecraft EULA。

接受后，服务器会加载并可通过 `localhost`（或默认的 `127.0.0.1`）访问。不过你仍然无法加入，因为服务器默认会处于在线模式，需要进行身份验证（开发环境中的 Dev 玩家没有该验证）。要修复这个问题，请再次停止服务器，并将 `server.properties` 文件中的 `online-mode` 属性设置为 `false`。现在重新启动服务器，你应该就能连接了。

你应始终在专用服务器环境中测试你的模组。这也包括[仅客户端模组][client]，因为它们在服务器上加载时不应执行任何操作。

[client]: ../concepts/sides.md
[eclipse]: https://www.eclipse.org/downloads/
[git]: https://www.git-scm.com/
[github]: https://github.com/
[intellij]: https://www.jetbrains.com/idea/
[jdk]: https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-21
[mdk]: https://github.com/NeoForgeMDKs/MDK-1.20.6-NeoGradle
[neogradle]: https://docs.neoforged.net/neogradle/docs/
[properties]: modfiles.md#gradleproperties
