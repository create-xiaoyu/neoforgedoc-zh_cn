# 模组文件

模组文件负责决定哪些模组会被打包进你的 JAR、在“Mods”菜单中显示哪些信息，以及你的模组应如何在游戏中加载。

## `gradle.properties`

`gradle.properties` 文件保存了模组的各种通用属性，例如模组 ID 或模组版本。在构建期间，Gradle 会读取这些文件中的值，并将它们内联到多个位置，例如 [neoforge.mods.toml][neoforgemodstoml] 文件。这样你只需要在一个地方修改值，它们就会自动应用到所有相关位置。

大多数值也在 [MDK 的 `gradle.properties` 文件][mdkgradleproperties]中以注释形式进行了说明。

| 属性                      | 说明                                                                                                                                                                                                                                      | 示例                                      |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| `org.gradle.jvmargs`      | 允许你向 Gradle 传递额外的 JVM 参数。最常见的用途是为 Gradle 分配更多或更少内存。注意这是给 Gradle 自身使用的，不是给 Minecraft 使用的。                                                                                                  | `org.gradle.jvmargs=-Xmx3G`               |
| `org.gradle.daemon`       | Gradle 在构建时是否应使用守护进程。                                                                                                                                                                                                       | `org.gradle.daemon=false`                 |
| `org.gradle.parallel`     | Gradle 是否应派生 JVM 来并行执行项目。                                                                                                                                                                                                    | `org.gradle.parallel=false`               |
| `org.gradle.caching`      | Gradle 是否应复用之前构建的任务输出。                                                                                                                                                                                                     | `org.gradle.caching=false`                |
| `org.gradle.configuration-cache` | Gradle 是否应复用之前构建的构建配置。                                                                                                                                                                                             | `org.gradle.configuration-cache=false`    |
| `org.gradle.debug`        | Gradle 是否设置为调试模式。调试模式主要意味着更多 Gradle 日志输出。注意这是给 Gradle 自身使用的，不是给 Minecraft 使用的。                                                                                                                | `org.gradle.debug=false`                  |
| `minecraft_version`       | 你正在进行模组开发的 Minecraft 版本。必须与 `neo_version` 匹配。                                                                                                                                                                           | `minecraft_version=1.20.6`                |
| `minecraft_version_range` | 此模组可使用的 Minecraft 版本范围，格式为 [Maven Version Range][mvr]。注意，[快照、预发布版和候选发布版][mcversioning]不保证能正确排序，因为它们不遵循 maven 版本命名。                                                                   | `minecraft_version_range=[1.20.6,1.21)`   |
| `neo_version`             | 你正在进行模组开发的 NeoForge 版本。必须与 `minecraft_version` 匹配。有关 NeoForge 版本命名工作方式的更多信息，请参阅 [NeoForge 版本命名][neoversioning]。                                                                                 | `neo_version=20.6.62`                     |
| `mod_id`                  | 见[模组 ID][modid]。                                                                                                                                                                                                                      | `mod_id=examplemod`                       |
| `mod_name`                | 模组的人类可读显示名称。默认情况下，它只会在模组列表中可见；不过，[JEI][jei] 等模组也会在物品提示中醒目显示模组名称。                                                                                                                    | `mod_name=Example Mod`                    |
| `mod_license`             | 你的模组所采用的许可证。建议将其设置为你使用的 [SPDX 标识符][spdx]和/或许可证链接。你可以访问 https://choosealicense.com/ 来帮助选择想要使用的许可证。                                                                                    | `mod_license=MIT`                         |
| `mod_version`             | 模组版本，会显示在模组列表中。更多信息请参阅[版本命名页面][versioning]。                                                                                                                                                                  | `mod_version=1.0`                         |
| `mod_group_id`            | 见 [Group ID][group]。                                                                                                                                                                                                                    | `mod_group_id=com.example.examplemod`     |

### 模组 ID {#the-mod-id}

模组 ID 是区分你的模组与其他模组的主要方式。它会在许多地方使用，包括作为你的模组[注册表][registration]命名空间，以及作为你的[资源包和数据包][resource]命名空间。两个模组拥有相同 ID 会阻止游戏加载。

因此，你的模组 ID 应当独特且易记。通常它会是模组显示名称的小写形式，或其某种变体。模组 ID 只能包含小写字母、数字和下划线，并且长度必须在 2 到 64 个字符之间（含两端）。

:::info
在 `gradle.properties` 文件中更改此属性会自动将更改应用到所有位置，但你的主模组类中的 [`@Mod` 注解][javafml]除外。在那里，你需要手动修改它，使其与 `gradle.properties` 文件中的值匹配。
:::

### Group ID {#the-group-id}

虽然 `build.gradle` 中的 `group` 属性只有在你计划将模组发布到 maven 时才是必要的，但始终正确设置它被认为是良好实践。默认工程会通过 `gradle.properties` 的 `mod_group_id` 属性为你完成这件事。

group id 应设置为你的顶级包。更多信息请参阅[包结构][packaging]。

```properties
# 在你的 gradle.properties 文件中
mod_group_id=com.example
```

你的 Java 源码（`src/main/java`）中的包现在也应符合这一结构，并用内部包表示模组 ID：

```text
com
- example (group 属性中指定的顶级包)
    - mymod (模组 id)
        - MyMod.java (由 ExampleMod.java 重命名而来)
```

<a id="modstoml"></a>

## `neoforge.mods.toml` {#neoforgemodstoml}

`neoforge.mods.toml` 文件位于 `src/main/resources/META-INF/neoforge.mods.toml`，它是一个 [TOML][toml] 格式文件，用于定义你的模组元数据。它还包含有关模组应如何加载进游戏的额外信息，以及在“Mods”菜单中显示的展示信息。[MDK 提供的 `neoforge.mods.toml` 文件][mdkneoforgemodstoml]包含解释每个条目的注释，下面会更详细地说明它们。

`neoforge.mods.toml` 可以分为三部分：与模组文件关联的非特定模组属性；每个模组各自一节的模组属性；以及每个模组或多个模组依赖项各自一节的依赖配置。与 `neoforge.mods.toml` 文件关联的一些属性是必填的；必填属性必须指定值，否则会抛出异常。

:::note
在默认 MDK 中，Gradle 会使用 `gradle.properties` 文件中指定的值替换此文件中的各种属性。例如，`license="${mod_license}"` 这一行表示 `license` 字段会被 `gradle.properties` 中的 `mod_license` 属性替换。像这样被替换的值应在 `gradle.properties` 中修改，而不是在这里修改。
:::

### 非特定模组属性

非特定模组属性是与 JAR 本身关联的属性，用于指示如何加载模组，以及附加的全局元数据。

| 属性                 | 类型     | 默认值       | 说明                                                                                                                                                                                                                                                                                                                                                          | 示例                                                                           |
|----------------------|----------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| `modLoader`          | string   | `javafml`    | 模组使用的语言加载器。可用于支持替代语言结构，例如主文件使用 Kotlin object，或使用不同方式确定入口点，例如接口或方法。NeoForge 提供 Java 加载器 [`"javafml"`][javafml]。                                                                                                                        | `modLoader="javafml"`                                                          |
| `loaderVersion`      | string   | `""`         | 语言加载器可接受的版本范围，表示为 [Maven Version Range][mvr]。对于 `javafml`，当前版本为 `1`。如果未指定版本，则可以使用任意版本的模组加载器。                                                                                                                                                    | `loaderVersion="[1,)"`                                                         |
| `license`            | string   | **必填**     | 此 JAR 中模组所采用的许可证。建议将其设置为你使用的 [SPDX 标识符][spdx]和/或许可证链接。你可以访问 https://choosealicense.com/ 来帮助选择想要使用的许可证。                                                                                                                                         | `license="MIT"`                                                                |
| `showAsResourcePack` | boolean  | `false`      | 当为 `true` 时，模组资源会在“Resource Packs”菜单中显示为单独资源包，而不是合并到“Mod Resources”包中。                                                                                                                                                                                            | `showAsResourcePack=true`                                                      |
| `showAsDataPack`     | boolean  | `false`      | 当为 `true` 时，模组数据文件会在“Data Packs”菜单中显示为单独数据包，而不是合并到“Mod Data”包中。                                                                                                                                                                                                 | `showAsDataPack=true`                                                          |
| `services`           | array    | `[]`         | 你的模组使用的服务数组。这会作为 NeoForge 对 Java Platform Module System 的实现所创建的模组模块的一部分被消费。                                                                                                                                                                                   | `services=["net.neoforged.neoforgespi.language.IModLanguageProvider"]`         |
| `properties`         | table    | `{}`         | 替换属性表。它由 `StringSubstitutor` 使用，用于将 `${file.<key>}` 替换为对应值。                                                                                                                                                                                                                  | `properties={"example"="1.2.3"}`（之后可通过 `${file.example}` 引用）          |
| `issueTrackerURL`    | string   | _无_         | 表示用于报告和跟踪模组问题的位置的 URL。                                                                                                                                                                                                                                                        | `"https://github.com/neoforged/NeoForge/issues"`                               |

:::note
`services` 属性在功能上等价于在模块中指定 [`uses` 指令][uses]，它允许[加载给定类型的服务][serviceload]。

或者，它也可以定义在 `src/main/resources/META-INF/services` 文件夹内的服务文件中，其中，文件名是服务的完全限定名，文件内容是要加载的服务名称（另请参阅 [AtlasViewer 模组中的这个示例][atlasviewer]）。
:::

### 特定模组属性

特定模组属性通过 `[[mods]]` 标头绑定到指定模组。这是一个[表数组][array]；在下一个标头之前，所有键/值属性都会附加到该模组。

```toml
# examplemod1 的属性
[[mods]]
modId = "examplemod1"

# examplemod2 的属性
[[mods]]
modId = "examplemod2"
```

| 属性             | 类型     | 默认值                       | 说明                                                                                                                                                                                                                                                                 | 示例                                                            |
|------------------|----------|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| `modId`          | string   | **必填**                     | 见[模组 ID][modid]。                                                                                                                                                                                                                                                 | `modId="examplemod"`                                            |
| `namespace`      | string   | `modId` 的值                 | 模组的覆盖命名空间。它也必须是有效的[模组 ID][modid]，但可以额外包含点或短横线。当前未使用。                                                                                                                                                                         | `namespace="example"`                                           |
| `version`        | string   | `"1"`                        | 模组版本，最好使用 [Maven 版本命名的某种变体][versioning]。当设置为 `${file.jarVersion}` 时，它会被 JAR 清单中 `Implementation-Version` 属性的值替换（在开发环境中显示为 `0.0NONE`）。                                                                                | `version="1.20.2-1.0.0"`                                        |
| `displayName`    | string   | `modId` 的值                 | 模组的显示名称。用于在屏幕上表示模组（例如模组列表、模组不匹配界面）。                                                                                                                                                                                               | `displayName="Example Mod"`                                     |
| `description`    | string   | `'''MISSING DESCRIPTION'''`  | 在模组列表界面中显示的模组描述。建议使用[多行字面量字符串][multiline]。该值也可以翻译，更多信息请参阅[翻译模组元数据][i18n]。                                                                                                                                         | `description='''This is an example.'''`                         |
| `logoFile`       | string   | _无_                         | 模组列表界面上使用的图片文件名和扩展名。位置必须是从 JAR 或源集根目录开始的绝对路径（例如主源集的 `src/main/resources`）。有效文件名字符为小写字母（`a-z`）、数字（`0-9`）、斜杠（`/`）、下划线（`_`）、句点（`.`）和短横线（`-`）。完整字符集是 `[a-z0-9_-.]`。 | `logoFile="test/example_logo.png"`                              |
| `logoBlur`       | boolean  | `true`                       | 渲染 `logoFile` 时是否使用 `GL_LINEAR*`（true）或 `GL_NEAREST*`（false）。更简单地说，这表示尝试缩放 logo 时是否应对其进行模糊处理。                                                                                                                                  | `logoBlur=false`                                                |
| `updateJSONURL`  | string   | _无_                         | 指向一个 JSON 的 URL，[更新检查器][update]会使用它来确认你正在游玩的模组是否为最新版本。                                                                                                                                                                             | `updateJSONURL="https://example.github.io/update_checker.json"` |
| `modUrl`         | string   | _无_                         | 指向模组下载页面的 URL。当前未使用。                                                                                                                                                                                                                                 | `modUrl="https://neoforged.net/"`                               |
| `credits`        | string   | _无_                         | 在模组列表界面显示的模组鸣谢。                                                                                                                                                                                                                                       | `credits="The person over here and there."`                     |
| `authors`        | string   | _无_                         | 在模组列表界面显示的模组作者。                                                                                                                                                                                                                                       | `authors="Example Person"`                                      |
| `displayURL`     | string   | _无_                         | 指向模组展示页面的 URL，会显示在模组列表界面。                                                                                                                                                                                                                       | `displayURL="https://neoforged.net/"`                           |
| `enumExtensions` | string   | _无_                         | 用于[枚举扩展][enumextension]的 JSON 文件路径。                                                                                                                                                                                                                      | `enumExtensions="META_INF/enumextensions.json"`                 |
| `featureFlags`   | string   | _无_                         | 用于[特性标志][featureflags]的 JSON 文件路径。                                                                                                                                                                                                                       | `featureFlags="META-INF/feature_flags.json"`                    |

#### 特性 {#features}

特性系统允许模组要求系统加载时具备某些设置、软件或硬件。当某项特性不满足时，模组加载会失败，并向用户说明该要求。这些配置使用[表数组][array] `[[features.<modid>]]` 创建，其中 `modid` 是消费该特性的模组标识符。目前，NeoForge 提供以下特性：

| 特性           | 说明                                                                                                                | 示例                         |
|----------------|---------------------------------------------------------------------------------------------------------------------|------------------------------|
| `javaVersion`  | Java 版本可接受的版本范围，表示为 [Maven Version Range][mvr]。这应当是 Minecraft 使用的受支持版本。                 | `javaVersion="[17,)"`        |

#### 模组属性

模组属性系统是任意键到值的映射，并与特定模组关联。当一个模组文件定义多个提供不同元数据的模组时，它们会很有用。之后，可以通过 `IModInfo#getModProperties` 从映射中获取某个键对应的对象值。这些配置使用[表数组][array] `[[modproperties.<modid>]]` 创建，其中 `modid` 是消费已定义属性的模组标识符。

```java
// 假设我们有两个模组 `mod1` 和 `mod2`，并具有以下属性配置
// [[modproperties.mod1]]
// key="value1"
// [[modproperties.mod2]]
// key="value2"

@Mod("mod1")
public class ModOne {

    private final String key;

    public ModOne(ModContainer container) {
        // 会在 key 中存储 'value1'
        this.key = (String) container.getModInfo().getModProperties().get("key");
    }
}

@Mod("mod2")
public class ModTwo {

    private final String key;

    public ModTwo(ModContainer container) {
        // 会在 key 中存储 'value2'
        this.key = (String) container.getModInfo().getModProperties().get("key");
    }
}
```

### 访问转换器特定属性

[访问转换器特定属性][accesstransformer]通过 `[[accessTransformers]]` 标头绑定到指定访问转换器。这是一个[表数组][array]；在下一个标头之前，所有键/值属性都会附加到该访问转换器。访问转换器标头是可选的；但是一旦指定，所有元素都是必填的。

| 属性   |  类型  |    默认值    |             说明                          |     示例        |
|:------:|:------:|:------------:|:------------------------------------------:|:----------------|
| `file` | string | **必填**     | 见[添加 AT][accesstransformer]。           | `file="at.cfg"` |

### Mixin 配置属性

[Mixin 配置属性][mixinconfig]通过 `[[mixins]]` 标头绑定到指定 mixin 配置。这是一个[表数组][array]；在下一个标头之前，所有键/值属性都会附加到该 mixin 块。mixin 标头是可选的；但是一旦指定，所有元素都是必填的。

| 属性 |  类型  |    默认值    |             说明                       |     示例                         |
|:--------:|:------:|:-------------:|:---------------------------------------------:|:----------------------------------|
| `config` | string | **必填** | mixin 配置文件的位置。 | `config="examplemod.mixins.json"` |
| `requiredMods` | array | `[]` | 这些 mixin 要应用时必须存在的模组 ID。 | `requiredMods=["sodium"]` |
| `behaviorVersion` | string | _无_ | 要匹配其行为的 [fabric mixin 版本](https://github.com/FabricMC/Mixin/tags)。必须介于默认行为版本（每次 neo 离开破坏性更改窗口时固定）和运行时存在的 fabric mixin 版本之间。 | `behaviorVersion="0.17.1"` |

### 依赖配置

模组可以指定自己的依赖项，NeoForge 会在加载模组之前检查这些依赖项。这些配置使用[表数组][array] `[[dependencies.<modid>]]` 创建，其中 `modid` 是消费该依赖项的模组标识符。

| 属性           | 类型    | 默认值        | 说明                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 示例                                         |
|----------------|---------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| `modId`        | string  | **必填**      | 作为依赖项添加的模组标识符。                                                                                                                                                                                                                                                                                                                                                                                                                            | `modId="jei"`                                |
| `type`         | string  | `"required"`  | 指定该依赖项的性质：`"required"` 是默认值，如果缺少该依赖项，会阻止模组加载；`"optional"` 在缺少依赖项时不会阻止模组加载，但仍会验证该依赖项是否兼容；`"incompatible"` 会在该依赖项存在时阻止模组加载；`"discouraged"` 在依赖项存在时仍允许模组加载，但会向用户显示警告。                                                                                                                       | `type="incompatible"`                        |
| `reason`       | string  | _无_          | 可选的面向用户消息，用于描述为什么需要此依赖项，或为什么它不兼容。                                                                                                                                                                                                                                                                                                                                                                                       | `reason="integration"`                       |
| `versionRange` | string  | `""`          | 语言加载器可接受的版本范围，表示为 [Maven Version Range][mvr]。空字符串匹配任意版本。                                                                                                                                                                                                                                                                                                                                                                   | `versionRange="[1, 2)"`                      |
| `ordering`     | string  | `"NONE"`      | 定义模组是否必须在该依赖项之前（`"BEFORE"`）或之后（`"AFTER"`）加载。如果加载顺序无关，则返回 `"NONE"`。                                                                                                                                                                                                                                                                                                                                                 | `ordering="AFTER"`                           |
| `side`         | string  | `"BOTH"`      | 该依赖项必须存在的[物理侧][sides]：`"CLIENT"`、`"SERVER"` 或 `"BOTH"`。                                                                                                                                                                                                                                                                                                                                                                                   | `side="CLIENT"`                              |
| `referralUrl`  | string  | _无_          | 指向依赖项下载页面的 URL。当前未使用。                                                                                                                                                                                                                                                                                                                                                                                                                  | `referralUrl="https://library.example.com/"` |

:::danger
两个模组的 `ordering` 可能由于循环依赖导致崩溃，例如模组 A 必须在模组 B `"BEFORE"` 加载，同时模组 B 又必须在模组 A `"BEFORE"` 加载。
:::

## 模组入口点

现在 `neoforge.mods.toml` 已经填写完毕，我们需要为模组提供入口点。入口点本质上是执行模组的起点。入口点本身由 `neoforge.mods.toml` 中使用的语言加载器决定。

### `javafml` 和 `@Mod` {#javafml-and-mod}

`javafml` 是 NeoForge 为 Java 编程语言提供的语言加载器。入口点通过带有 `@Mod` 注解的 public 类定义。`@Mod` 的值必须包含 `neoforge.mods.toml` 中指定的某个模组 ID。之后，所有初始化逻辑（例如[注册事件][events]或[添加 `DeferredRegister`][registration]）都可以在该类的构造函数中指定。

主模组类必须只有一个 public 构造函数；否则会抛出 `RuntimeException`。构造函数可以以**任意**顺序包含以下**任意**参数；它们都不是显式必需的。不过，不允许重复参数。

参数类型          | 说明                                                                                                  |
------------------|-------------------------------------------------------------------------------------------------------|
`IEventBus`       | [模组专用事件总线][modbus]（注册、事件等需要它）                                                      |
`ModContainer`    | 保存此模组元数据的抽象容器                                                                            |
`FMLModContainer` | 由 `javafml` 定义的实际容器，保存此模组元数据；是 `ModContainer` 的扩展                                |
`Dist`            | 此模组正在加载的[物理侧][sides]                                                                       |

```java
@Mod("examplemod") // 必须匹配 neoforge.mods.toml 中的某个模组 id
public class ExampleMod {
    // 有效构造函数，只使用了可用参数类型中的两个
    public ExampleMod(IEventBus modBus, ModContainer container) {
        // 在这里初始化逻辑
    }
}
```

默认情况下，`@Mod` 注解会在两个[侧][sides]上加载。可以通过指定 `dist` 参数来改变这一点：

```java
// 必须匹配 neoforge.mods.toml 中的某个模组 id
// 此模组类只会在物理客户端上加载
@Mod(value = "examplemod", dist = Dist.CLIENT) 
public class ExampleModClient {
    // 有效构造函数
    public ExampleModClient(FMLModContainer container, IEventBus modBus, Dist dist) {
        // 在这里初始化仅客户端逻辑
    }
}
```

:::note
`neoforge.mods.toml` 中的条目不需要对应的 `@Mod` 注解。同样，`neoforge.mods.toml` 中的一个条目也可以有多个 `@Mod` 注解，例如当你想要分离通用逻辑和仅客户端逻辑时。
:::

[accesstransformer]: ../advanced/accesstransformers.md#adding-ats
[array]: https://toml.io/en/v1.0.0#array-of-tables
[atlasviewer]: https://github.com/XFactHD/AtlasViewer/blob/1.20.2/neoforge/src/main/resources/META-INF/services/xfacthd.atlasviewer.platform.services.IPlatformHelper
[events]: ../concepts/events.md
[features]: #features
[group]: #the-group-id
[i18n]: ../resources/client/i18n.md#translating-mod-metadata
[javafml]: #javafml-and-mod
[jei]: https://www.curseforge.com/minecraft/mc-mods/jei
[mcversioning]: versioning.md#minecraft
[mdkgradleproperties]: https://github.com/NeoForgeMDKs/MDK-26.1-NeoGradle/blob/main/gradle.properties
[mdkneoforgemodstoml]: https://github.com/NeoForgeMDKs/MDK-26.1-NeoGradle/blob/main/src/main/resources/META-INF/neoforge.mods.toml
[neoforgemodstoml]: #neoforgemodstoml
[mixinconfig]: https://github.com/SpongePowered/Mixin/wiki/Introduction-to-Mixins---The-Mixin-Environment#mixin-configuration-files
[modbus]: ../concepts/events.md#event-buses
[modid]: #the-mod-id
[multiline]: https://toml.io/en/v1.0.0#string
[mvr]: https://maven.apache.org/enforcer/enforcer-rules/versionRanges.html
[neoversioning]: versioning.md#neoforge
[packaging]: structuring.md#包结构
[registration]: ../concepts/registries.md#deferredregister
[resource]: ../resources/index.md
[serviceload]: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html#load(java.lang.Class)
[sides]: ../concepts/sides.md
[spdx]: https://spdx.org/licenses/
[toml]: https://toml.io/
[update]: ../misc/updatechecker.md
[uses]: https://docs.oracle.com/javase/specs/jls/se21/html/jls-7.html#jls-7.7.3
[versioning]: versioning.md
[enumextension]: ../advanced/extensibleenums.md
[featureflags]: pathname:///docs/advanced/featureflags
