# 模组文件 {#mod-files}

模组文件负责决定哪些模组会被打包进你的 JAR、在“Mods”菜单中显示哪些信息，以及你的模组应如何在游戏中加载。

## `gradle.properties`

`gradle.properties` 文件保存模组的各种通用属性，例如模组 id 或模组版本。构建期间，Gradle 会读取这些文件中的值，并把它们内联到各个位置，例如 [mods.toml][modstoml] 文件。这样，你只需要在一个地方修改值，它们就会自动应用到所有位置。

大多数值也会在 [MDK 的 `gradle.properties` 文件][mdkgradleproperties]注释中解释。

| 属性 | 描述 | 示例 |
|------|------|------|
| `org.gradle.jvmargs` | 允许你向 Gradle 传递额外 JVM 参数。最常见用途是给 Gradle 分配更多/更少内存。注意，这是给 Gradle 本身的，不是给 Minecraft 的。 | `org.gradle.jvmargs=-Xmx3G` |
| `org.gradle.daemon` | Gradle 构建时是否应使用 daemon。 | `org.gradle.daemon=false` |
| `org.gradle.debug` | Gradle 是否设为调试模式。调试模式主要意味着更多 Gradle 日志输出。注意，这是给 Gradle 本身的，不是给 Minecraft 的。 | `org.gradle.debug=false` |
| `minecraft_version` | 你正在开发模组所面向的 Minecraft 版本。必须与 `neo_version` 匹配。 | `minecraft_version=1.20.2` |
| `minecraft_version_range` | 该模组可使用的 Minecraft 版本范围，表示为 [Maven Version Range][mvr]。注意，[快照版、预发布版和候选发布版][mcversioning]不保证能正确排序，因为它们不遵循 Maven 版本规则。 | `minecraft_version_range=[1.20.2,1.20.3)` |
| `neo_version` | 你正在开发模组所面向的 NeoForge 版本。必须与 `minecraft_version` 匹配。更多关于 NeoForge 版本规则的信息，请参阅 [NeoForge 版本控制][neoversioning]。 | `minecraft_version=1.20.2` |
| `neo_version_range` | 该模组可使用的 NeoForge 版本范围，表示为 [Maven Version Range][mvr]。 | `minecraft_version_range=[1.20.2,1.20.3)` |
| `loader_version_range` | 该模组可使用的模组加载器版本范围，表示为 [Maven Version Range][mvr]。注意，加载器版本控制与 NeoForge 版本控制是解耦的。 | `loader_version_range=[1,)` |
| `mod_id` | 你的模组 id。它应当独特且容易记住，因为两个模组拥有相同 id 会阻止游戏加载。模组 id 会出现在许多地方，例如作为你所有已注册内容的命名空间，或作为资源包和数据包的命名空间。 | `mod_id=examplemod` |
| `mod_name` | 模组的人类可读显示名称。默认情况下，它只能在模组列表中看到；不过，像 [JEI][jei] 这样的模组也会在物品提示中显著显示模组名称。 | `mod_name=Example Mod` |
| `mod_license` | 你的模组所使用的许可证。建议将其设为你使用的 [SPDX 标识符][spdx]和/或许可证链接。你可以访问 https://choosealicense.com/ 来帮助选择要使用的许可证。 | `mod_license=MIT` |
| `mod_version` | 模组版本，会显示在模组列表中。更多信息请参阅[版本控制页面][versioning]。 | `mod_version=1.0` |
| `mod_group_id` | 见[组 ID][group]。 | `mod_group_id=com.example.examplemod` |
| `mod_authors` | 模组作者，会显示在模组列表中。 | `mod_authors=ExampleModder` |
| `mod_description` | 模组描述，以多行字符串形式显示在模组列表中。可以使用换行字符（`\n`），它们会被正确替换。 | `mod_authors=Example mod description.` |
| `pack_format_number` | 模组数据包和资源包的版本号。Mojang 会在没有一致方案的情况下提高它，所以最好查一下当前数字。截至 Minecraft 1.20.2，pack 版本为 `18`。 | `pack_version_number=18` |

### 组 ID {#the-group-id}

虽然 `build.gradle` 中的 `group` 属性只有在你计划把模组发布到 Maven 时才是必要的，但始终正确设置它被认为是良好实践。这会通过 `gradle.properties` 的 `mod_group_id` 属性为你完成。

组 id 应设置为你的顶层包。更多信息请参阅[包结构][packaging]。

```properties
# 在你的 gradle.properties 文件中
mod_group_id=com.example
```

你的 Java 源代码（`src/main/java`）中的包也应符合这个结构，并使用一个内部包表示模组 id：

```text
com
- example（group 属性指定的顶层包）
  - mymod（模组 id）
    - MyMod.java（重命名后的 ExampleMod.java）
```

## `mods.toml`

`mods.toml` 文件位于 `src/main/resources/META-INF/mods.toml`，它是一个 [TOML][toml] 格式文件，用于定义你的模组元数据。它还包含关于模组应如何加载到游戏中的额外信息，以及会显示在“Mods”菜单中的展示信息。[MDK 提供的 `mods.toml` 文件][mdkmodstoml]包含解释每个条目的注释，本文会更详细地解释它们。

`mods.toml` 可以分为三部分：与模组文件关联的非模组特定属性；每个模组一节的模组属性；以及每个模组或多个模组依赖项一节的依赖配置。`mods.toml` 文件中的一些属性是必需的；必需属性必须指定值，否则会抛出异常。

:::note
在默认 MDK 中，Gradle 会用 `gradle.properties` 文件中指定的值替换该文件中的各种属性。例如，`license="${mod_license}"` 这一行意味着 `license` 字段会被 `gradle.properties` 中的 `mod_license` 属性替换。像这样被替换的值应在 `gradle.properties` 中修改，而不是在这里修改。
:::

### 非模组特定属性 {#non-mod-specific-properties}

非模组特定属性是与 JAR 本身关联的属性，用于指明如何加载模组以及任何额外的全局元数据。

| 属性 | 类型 | 默认值 | 描述 | 示例 |
|------|:---:|:---:|------|------|
| `modLoader` | string | **必需** | 模组使用的语言加载器。可用于支持替代语言结构，例如主文件使用 Kotlin object，或使用不同方式确定入口点，例如接口或方法。NeoForge 提供 Java 加载器 [`"javafml"`][javafml] 和 lowcode/nocode 加载器 [`"lowcodefml"`][lowcodefml]。 | `modLoader="javafml"` |
| `loaderVersion` | string | **必需** | 可接受的语言加载器版本范围，表示为 [Maven Version Range][mvr]。对于 `javafml` 和 `lowcodefml`，当前版本为 `1`。 | `loaderVersion="[1,)"` |
| `license` | string | **必需** | 此 JAR 中模组所使用的许可证。建议将其设为你使用的 [SPDX 标识符][spdx]和/或许可证链接。你可以访问 https://choosealicense.com/ 来帮助选择要使用的许可证。 | `license="MIT"` |
| `showAsResourcePack` | boolean | `false` | 为 `true` 时，模组资源会在“Resource Packs”菜单中显示为单独资源包，而不是与“Mod resources”包合并。 | `showAsResourcePack=true` |
| `services` | array | `[]` | 模组使用的服务数组。NeoForge 的 Java Platform Module System 实现会在为模组创建模块时消费它。 | `services=["net.neoforged.neoforgespi.language.IModLanguageProvider"]` |
| `properties` | table | `{}` | 替换属性表。`StringSubstitutor` 使用它把 `${file.<key>}` 替换为对应值。 | `properties={"example"="1.2.3"}`（随后可用 `${file.example}` 引用） |
| `issueTrackerURL` | string | *无* | 一个 URL，表示报告和追踪模组问题的位置。 | `"https://github.com/neoforged/NeoForge/issues"` |

:::note
`services` 属性在功能上等价于在模块中指定 [`uses` 指令][uses]，它允许[加载给定类型的服务][serviceload]。

或者，它也可以定义在 `src/main/resources/META-INF/services` 文件夹中的服务文件内，文件名为服务的完全限定名，文件内容为要加载的服务名称（另见 [AtlasViewer 模组中的这个示例][atlasviewer]）。
:::

### 模组特定属性 {#mod-specific-properties}

模组特定属性通过 `[[mods]]` 头与指定模组绑定。这是一个[表数组][array]；直到下一个头之前，所有键/值属性都会附加到该模组上。

```toml
# examplemod1 的属性
[[mods]]
modId = "examplemod1"

# examplemod2 的属性
[[mods]]
modId = "examplemod2"
```

| 属性 | 类型 | 默认值 | 描述 | 示例 |
|------|:---:|:---:|------|------|
| `modId` | string | **必需** | 表示该模组的唯一标识符。id 必须匹配 `^[a-z][a-z0-9_]{1,63}$`（2-64 个字符的字符串；以小写字母开头；由小写字母、数字或下划线组成）。 | `modId="examplemod"` |
| `namespace` | string | `modId` 的值 | 模组的覆盖命名空间。命名空间必须匹配 `^[a-z][a-z0-9_.-]{1,63}$`（2-64 个字符的字符串；以小写字母开头；由小写字母、数字、下划线、点或短横线组成）。当前未使用。 | `namespace="example"` |
| `version` | string | `"1"` | 模组版本，最好使用 [Maven 版本控制的某种变体][versioning]。设为 `${file.jarVersion}` 时，它会被 JAR manifest 中 `Implementation-Version` 属性的值替换（在开发环境中显示为 `0.0NONE`）。 | `version="1.20.2-1.0.0"` |
| `displayName` | string | `modId` 的值 | 模组显示名称。在屏幕上表示该模组时使用（例如模组列表、模组不匹配）。 | `displayName="Example Mod"` |
| `description` | string | `'''MISSING DESCRIPTION'''` | 模组列表屏幕中显示的模组描述。建议使用[多行字面量字符串][multiline]。 | `description='''This is an example.'''` |
| `logoFile` | string | *无* | 模组列表屏幕中使用的图片文件名称和扩展名。logo 必须位于 JAR 根目录，或直接位于 source set 的根目录（例如主 source set 的 `src/main/resources`）。 | `logoFile="example_logo.png"` |
| `logoBlur` | boolean | `true` | 渲染 `logoFile` 时是否使用 `GL_LINEAR*`（true）或 `GL_NEAREST*`（false）。简单来说，这表示尝试缩放 logo 时是否应模糊它。 | `logoBlur=false` |
| `updateJSONURL` | string | *无* | 指向 JSON 的 URL，供[更新检查器][update]用于确认正在游玩的模组是否为最新版本。 | `updateJSONURL="https://example.github.io/update_checker.json"` |
| `modUrl` | string | *无* | 指向模组下载页面的 URL。当前未使用。 | `modUrl="https://neoforged.net/"` |
| `credits` | string | *无* | 在模组列表屏幕中显示的模组致谢。 | `credits="The person over here and there."` |
| `authors` | string | *无* | 在模组列表屏幕中显示的模组作者。 | `authors="Example Person"` |
| `displayURL` | string | *无* | 在模组列表屏幕中显示的模组展示页面 URL。 | `displayURL="https://neoforged.net/"` |
| `displayTest` | string | `"MATCH_VERSION"` | 见[端][sides]。 | `displayTest="NONE"` |

:::note
一些属性（`displayName` 和 `description`）也可以使用语言文件本地化。更多细节请参阅[翻译模组元数据][i18n]。
:::

#### 特性 {#features}

特性系统允许模组要求系统加载时具备某些设置、软件或硬件。当某个特性不满足时，模组加载会失败，并通知用户相关要求。这些配置使用[表数组][array] `[[features.<modid>]]` 创建，其中 `modid` 是消费该特性的模组标识符。当前，NeoForge 提供以下特性：

| 特性 | 描述 | 示例 |
|------|------|------|
| `javaVersion` | 可接受的 Java 版本范围，表示为 [Maven Version Range][mvr]。它应当是 Minecraft 使用的受支持版本。 | `javaVersion="[17,)"` |
| `openGLVersion` | 可接受的 OpenGL 版本范围，表示为 [Maven Version Range][mvr]。Minecraft 需要 OpenGL 3.2 或更新版本。如果你想要求更新的 OpenGL 版本，可以在这里指定。 | `openGLVersion="[4.6,)"` |

#### 模组属性 {#mod-properties}

模组属性系统是与特定模组关联的任意键到值的映射。当一个模组文件定义多个提供不同元数据的模组时，这会很有用。之后，可以通过 `IModInfo#getModProperties` 从映射获取对象值，从而获得某个键的特定属性值。这些配置使用[表数组][array] `[[modproperties.<modid>]]` 创建，其中 `modid` 是消费所定义属性的模组标识符。

```java
// 假设我们有两个模组 `mod1` 和 `mod2`，并拥有以下属性配置
// [[modproperties.mod1]]
// key="value1"
// [[modproperties.mod2]]
// key="value2"

@Mod("mod1")
public class ModOne {

    private final String key;

    public ModOne(ModContainer container) {
        // 会把 'value1' 存储到 key 中
        this.key = (String) container.getModInfo().getModProperties().get("key");
    }
}

@Mod("mod2")
public class ModTwo {

    private final String key;

    public ModTwo(ModContainer container) {
        // 会把 'value2' 存储到 key 中
        this.key = (String) container.getModInfo().getModProperties().get("key");
    }
}
```

### 依赖配置 {#dependency-configurations}

模组可以指定自己的依赖项，NeoForge 会在加载模组之前检查这些依赖项。这些配置使用[表数组][array] `[[dependencies.<modid>]]` 创建，其中 `modid` 是消费该依赖项的模组标识符。

| 属性 | 类型 | 默认值 | 描述 | 示例 |
|------|:---:|:---:|------|------|
| `modId` | string | **必需** | 作为依赖添加的模组标识符。 | `modId="jei"` |
| `type` | string | `"required"` | 指定该依赖的性质：`"required"` 是默认值，如果缺少此依赖会阻止模组加载；`"optional"` 在依赖缺失时不会阻止模组加载，但仍会验证该依赖是否兼容；`"incompatible"` 在此依赖存在时阻止模组加载；`"discouraged"` 在依赖存在时仍允许模组加载，但会向用户显示警告。 | `type="incompatible"` |
| `reason` | string | *无* | 可选的面向用户消息，用于说明为什么需要该依赖，或为什么它不兼容。 | |
| `versionRange` | string | `""` | 可接受的语言加载器版本范围，表示为 [Maven Version Range][mvr]。空字符串匹配任意版本。 | `versionRange="[1, 2)"` |
| `ordering` | string | `"NONE"` | 定义该模组是否必须在此依赖之前（`"BEFORE"`）或之后（`"AFTER"`）加载。如果加载顺序无关，则返回 `"NONE"`。 | `ordering="AFTER"` |
| `side` | string | `"BOTH"` | 依赖必须存在的[物理端][sides]：`"CLIENT"`、`"SERVER"` 或 `"BOTH"`。 | `side="CLIENT"` |
| `referralUrl` | string | *无* | 指向依赖下载页面的 URL。当前未使用。 | `referralUrl="https://library.example.com/"` |

:::danger
两个模组的 `ordering` 可能因循环依赖而导致崩溃，例如模组 A 必须在模组 B `"BEFORE"` 加载，同时模组 B 又必须在模组 A `"BEFORE"` 加载。
:::

## 模组入口点 {#mod-entrypoints}

现在 `mods.toml` 已经填写完毕，我们需要为模组提供入口点。入口点本质上是执行模组的起点。入口点本身由 `mods.toml` 中使用的语言加载器决定。

### `javafml` 与 `@Mod` {#javafml-and-mod}

`javafml` 是 NeoForge 为 Java 编程语言提供的语言加载器。入口点使用一个带有 `@Mod` 注解的 public 类定义。`@Mod` 的值必须包含 `mods.toml` 中指定的某个模组 id。之后，所有初始化逻辑（例如[注册事件][events]或[添加 `DeferredRegister`][registration]）都可以在该类的构造器中指定。

```java
@Mod("examplemod") // 必须匹配 mods.toml 中的模组 id
public class Example {
  public Example(IEventBus modBus) { // 参数是模组特定事件总线，例如注册和事件会需要它
    // 在这里初始化逻辑
  }
}
```

:::note
`mods.toml` 文件中的模组和 `@Mod` 入口点之间必须一一对应。这意味着对于定义的每个模组，必须恰好有一个带有该模组 id 的 `@Mod` 注解。
:::

### `lowcodefml`

`lowcodefml` 是一种语言加载器，用作把数据包和资源包作为模组分发的方式，而不需要代码中的入口点。它被指定为 `lowcodefml` 而不是 `nocodefml`，是为了将来可能需要少量代码的细微新增内容。

[array]: https://toml.io/en/v1.0.0#array-of-tables
[atlasviewer]: https://github.com/XFactHD/AtlasViewer/blob/1.20.2/neoforge/src/main/resources/META-INF/services/xfacthd.atlasviewer.platform.services.IPlatformHelper
[events]: ../concepts/events.md
[features]: #features
[group]: #the-group-id
[i18n]: ../resources/client/i18n.md#translating-mod-metadata
[javafml]: #javafml-and-mod
[jei]: https://www.curseforge.com/minecraft/mc-mods/jei
[lowcodefml]: #lowcodefml
[mcversioning]: versioning.md#minecraft
[mdkgradleproperties]: https://github.com/neoforged/MDK/blob/main/gradle.properties
[mdkmodstoml]: https://github.com/neoforged/MDK/blob/main/src/main/resources/META-INF/mods.toml
[modstoml]: #modstoml
[mojmaps]: https://github.com/neoforged/NeoForm/blob/main/Mojang.md
[multiline]: https://toml.io/en/v1.0.0#string
[mvr]: https://maven.apache.org/enforcer/enforcer-rules/versionRanges.html
[neoversioning]: versioning.md#neoforge
[packaging]: ./structuring.md#packaging
[registration]: ../concepts/registries.md#deferredregister
[serviceload]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ServiceLoader.html#load(java.lang.Class)
[sides]: ../concepts/sides.md
[spdx]: https://spdx.org/licenses/
[toml]: https://toml.io/
[update]: ../misc/updatechecker.md
[uses]: https://docs.oracle.com/javase/specs/jls/se17/html/jls-7.html#jls-7.7.3
[versioning]: ./versioning.md
