# 资源 {#resources}

资源是游戏会使用、但不属于代码的外部文件。最常见的资源类型是纹理，不过 Minecraft 生态中还存在许多其他资源类型。当然，所有这些资源都需要代码侧有对应的消费者，因此消费这些资源的系统也一并归入本节。

Minecraft 通常有两类资源：客户端资源称为 assets，服务端资源称为 data。assets 大多只是显示信息，例如纹理、显示模型、翻译或声音；data 则包含会影响玩法的各种内容，例如战利品表、配方或世界生成信息。它们分别从资源包和数据包中加载。NeoForge 会为每个 mod 生成一个内置资源包和数据包。

资源包和数据包通常都需要一个 [`pack.mcmeta` 文件][packmcmeta]；不过，现代 NeoForge 会在运行时为你生成它们，所以你无需担心。

如果你不确定某个内容的格式，可以查看原版资源。你的 NeoForge 开发环境不仅包含原版代码，也包含原版资源。它们可以在 External Resources 区域（IntelliJ）/Project Libraries 区域（Eclipse）中找到，名称为 `ng_dummy_ng.net.minecraft:client:client-extra:<minecraft_version>`（Minecraft 资源）或 `ng_dummy_ng.net.neoforged:neoforge:<neoforge_version>`（NeoForge 资源）。

## 资源包资源 {#assets}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Resource Packs][mcwikiresourcepacks]_

Assets，也就是客户端资源，是所有只与[客户端][sides]相关的资源。它们从资源包中加载；资源包有时也被称作旧术语 texture pack（材质包），这个名称来自早期版本，那时资源包只能影响纹理。资源包本质上就是一个 `assets` 文件夹。`assets` 文件夹包含资源包所包含的各个命名空间的子文件夹；每个命名空间都是一个子文件夹。例如，id 为 `coolmod` 的 mod 的资源包通常会包含一个 `coolmod` 命名空间，但也可以额外包含其他命名空间，例如 `minecraft`。

NeoForge 会自动把所有 mod 资源包收集到 `Mod resources` 包中，该包位于资源包菜单中 Selected Packs 一侧的最底部。目前无法禁用 `Mod resources` 包。不过，位于 `Mod resources` 包上方的资源包会覆盖其下方资源包中定义的资源。这个机制允许资源包制作者覆盖你的 mod 资源，也允许 mod 开发者在需要时覆盖 Minecraft 资源。

资源包可以包含[模型][models]、[方块状态文件][bsfile]、[纹理][textures]、[声音][sounds]、[粒子定义][particles]和[翻译文件][translations]。

## 数据包数据 {#data}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Data Packs][mcwikidatapacks]_

与 assets 相对，data 是所有[服务端][sides]资源的统称。与资源包类似，data 通过数据包（data pack 或 datapack）加载。和资源包一样，数据包由一个 [`pack.mcmeta` 文件][packmcmeta]和一个名为 `data` 的根文件夹组成。然后，同样类似资源包，`data` 文件夹包含数据包所包含的各个命名空间的子文件夹；每个命名空间都是一个子文件夹。例如，id 为 `coolmod` 的 mod 的数据包通常会包含一个 `coolmod` 命名空间，但也可以额外包含其他命名空间，例如 `minecraft`。

NeoForge 会在创建新世界时自动应用所有 mod 数据包。目前无法禁用 mod 数据包。不过，大多数数据文件可以被优先级更高的数据包覆盖（因此也可以通过替换为空文件的方式移除）。可以把额外数据包放入世界的 `datapacks` 子文件夹，然后通过 [`/datapack`][datapackcmd] 命令启用或禁用它们。

:::info
目前没有内置方式可以把一组自定义数据包应用到每个世界。不过，有一些 mod 实现了这个功能。
:::

数据包可以包含会影响下列内容的文件夹：

| 文件夹名称                                                           | 内容                           |
|-----------------------------------------------------------------------|--------------------------------|
| `advancements`                                                        | [进度][advancements]           |
| `damage_type`                                                         | 伤害类型                       |
| `loot_tables`                                                         | [战利品表][loottables]         |
| `recipes`                                                             | [配方][recipes]                |
| `structures`                                                          | 结构                           |
| `tags`                                                                | [标签][tags]                   |
| `dimension`, `dimension_type`, `worldgen`, `neoforge/biome_modifiers` | 世界生成文件                   |
| `neoforge/global_loot_modifiers`                                      | [全局战利品修改器][glm]        |

此外，它们还可以包含一些与命令集成的系统所使用的子文件夹。这些系统很少与 mod 一起使用，但仍值得一提：

| 文件夹名称      | 内容                     |
|------------------|--------------------------|
| `chat_type`      | [聊天类型][chattype]     |
| `functions`      | [函数][function]         |
| `item_modifiers` | [物品修改器][itemmodifier] |
| `predicates`     | [谓词][predicate]        |

## `pack.mcmeta` {#packmcmeta}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [`pack.mcmeta`（资源包）][packmcmetaresourcepack]和 [`pack.mcmeta`（数据包）][packmcmetadatapack]_

`pack.mcmeta` 文件保存资源包或数据包的元数据。对于 mod 来说，NeoForge 会合成生成 `pack.mcmeta`，因此这个文件已经不是必需的。如果你仍然需要 `pack.mcmeta` 文件，完整规范可以在链接的 Minecraft Wiki 文章中找到。

## 数据生成 {#data-generation}

数据生成，常简称为 datagen，是一种以编程方式生成 JSON 资源文件的方式，用来避免手写这些文件时繁琐且容易出错的流程。这个名称有点误导，因为它既适用于 assets，也适用于 data。

Datagen 通过 Data 运行配置执行；该配置会与 Client 和 Server 运行配置一起为你生成。data 运行配置会沿着 [mod 生命周期][lifecycle]运行到注册表事件触发之后。随后它会触发 [`GatherDataEvent`][event]，你可以在其中以数据提供器（data provider）的形式注册要生成的对象，将这些对象写入磁盘，然后结束流程。

所有数据提供器都扩展 `DataProvider` 接口，并且通常需要重写一个方法。下面列出了 Minecraft 和 NeoForge 提供的一些值得注意的数据生成器（链接文章包含更多信息，例如辅助方法）：

| 类                                                   | 方法                             | 生成内容                               | 侧       | 备注                                                                                                                                                           |
|------------------------------------------------------|----------------------------------|----------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`BlockStateProvider`][blockstateprovider]           | `registerStatesAndModels()`      | 方块状态文件、方块模型                 | 客户端   |                                                                                                                                                                |
| [`ItemModelProvider`][itemmodelprovider]             | `registerModels()`               | 物品模型                               | 客户端   |                                                                                                                                                                |
| [`LanguageProvider`][langprovider]                   | `addTranslations()`              | 翻译                                   | 客户端   | 还需要在构造函数中传入语言。                                                                                                                                   |
| [`ParticleDescriptionProvider`][particleprovider]    | `addDescriptions()`              | 粒子定义                               | 客户端   |                                                                                                                                                                |
| [`SoundDefinitionsProvider`][soundprovider]          | `registerSounds()`               | 声音定义                               | 客户端   |                                                                                                                                                                |
| `SpriteSourceProvider`                               | `gather()`                       | 精灵图源 / 图集                        | 客户端   |                                                                                                                                                                |
| [`AdvancementProvider`][advancementprovider]         | `generate()`                     | 进度                                   | 服务端   | 请确保使用 NeoForge 变体，而不是 Minecraft 的变体。                                                                                                            |
| [`LootTableProvider`][loottableprovider]             | `generate()`                     | 战利品表                               | 服务端   | 需要额外方法和类才能正常工作，详情见链接文章。                                                                                                                 |
| [`RecipeProvider`][recipeprovider]                   | `buildRecipes(RecipeOutput)`     | 配方                                   | 服务端   |                                                                                                                                                                |
| [`TagsProvider` 的各种子类][tagsprovider]            | `addTags(HolderLookup.Provider)` | 标签                                   | 服务端   | 存在多个专门子类，例如 `BlockTagsProvider`。如果你需要的子类不存在，请扩展 `TagsProvider`（适用时也可扩展 `IntrinsicHolderTagsProvider`），并以你的标签类型作为泛型参数。 |
| [`DatapackBuiltinEntriesProvider`][datapackprovider] | N/A                              | 数据包内置条目，例如世界生成           | 服务端   | 详情见链接文章。                                                                                                                                               |
| [`DataMapProvider`][datamapprovider]                 | `gather()`                       | 数据映射条目                           | 服务端   |                                                                                                                                                                |
| [`GlobalLootModifierProvider`][glmprovider]          | `start()`                        | 全局战利品修改器                       | 服务端   |                                                                                                                                                                |
| `PackMetadataGenerator`                              | N/A                              | `pack.mcmeta`                          | 双方     | 元数据节通过 `#add` 进行构造器链式添加。                                                                                                                       |
| `JsonCodecProvider`（抽象类）                        | `gather()`                       | 带有 codec 的对象                      | 双方     | 可扩展它以用于任何拥有 codec、可编码为数据的对象。                                                                                                             |

这些提供器都遵循同一种模式。首先，创建一个子类并添加你自己的待生成资源。然后，在[事件处理器][eventhandler]中把提供器添加到事件。下面是使用 `RecipeProvider` 的示例：

```java
public class MyRecipeProvider extends RecipeProvider {
    public MyRecipeProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        super(output, lookupProvider);
    }
    
    @Override
    protected void buildRecipes(RecipeOutput output) {
        // 在这里注册你的配方。
    }
}

// 在某个事件处理器类中
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent event) {
    // 数据生成器可能需要其中一些作为构造器参数。
    // 下面会更详细说明每一项。
    DataGenerator generator = event.getGenerator();
    PackOutput output = generator.getPackOutput();
    ExistingFileHelper existingFileHelper = event.getExistingFileHelper();
    CompletableFuture<HolderLookup.Provider> lookupProvider = event.getLookupProvider();
    
    // 注册提供器。
    generator.addProvider(
            // 一个布尔值，决定是否真的要生成该数据。
            // 事件提供了用于判定这一点的方法：
            // event.includeClient(), event.includeServer(),
            // event.includeDev() 和 event.includeReports()。
            // 由于配方是服务端数据，我们只在服务端 datagen 中运行它们。
            event.includeServer(),
            // 我们的提供器。
            new MyRecipeProvider(output, lookupProvider)
    );
    // 这里放其他数据提供器。
}
```

该事件提供了一些可用的上下文：

- `event.getGenerator()` 返回你用于注册提供器的 `DataGenerator`。
- `event.getPackOutput()` 返回某些提供器用于确定文件输出位置的 `PackOutput`。
- `event.getExistingFileHelper()` 返回 `ExistingFileHelper`，供提供器处理可引用其他文件的内容（例如可以指定父文件的方块模型）。
- `event.getLookupProvider()` 返回 `CompletableFuture<HolderLookup.Provider>`，主要由标签和 datagen 注册表用来引用其他可能尚不存在的元素。
- `event.includeClient()`、`event.includeServer()`、`event.includeDev()` 和 `event.includeReports()` 是 `boolean` 方法，可用于检查特定命令行参数（见下文）是否已启用。

### 命令行参数 {#command-line-arguments}

数据生成器可以接受多个命令行参数：

- `--mod examplemod`：告诉数据生成器为该 mod 运行 datagen。NeoGradle 会自动为所属 mod id 添加它；如果你例如在一个项目中有多个 mod，可以添加此参数。
- `--output path/to/folder`：告诉数据生成器输出到给定文件夹。推荐使用 Gradle 的 `file(...).getAbsolutePath()` 为你生成绝对路径（路径相对于项目根目录）。默认值为 `file('src/generated/resources').getAbsolutePath()`。
- `--existing path/to/folder`：告诉数据生成器在检查已存在文件时考虑给定文件夹。和输出路径一样，推荐使用 Gradle 的 `file(...).getAbsolutePath()`。
- `--existing-mod examplemod`：告诉数据生成器在检查已存在文件时考虑给定 mod 的 JAR 文件中的资源。
- 生成器模式（以下全部是布尔参数，不需要任何额外参数）：
  - `--includeClient`：是否生成客户端资源（assets）。运行时可用 `GatherDataEvent#includeClient()` 检查。
  - `--includeServer`：是否生成服务端资源（data）。运行时可用 `GatherDataEvent#includeServer()` 检查。
  - `--includeDev`：是否运行开发工具。mod 通常不应使用。运行时可用 `GatherDataEvent#includeDev()` 检查。
  - `--includeReports`：是否导出注册对象列表。运行时可用 `GatherDataEvent#includeReports()` 检查。
  - `--all`：启用所有生成器模式。

所有参数都可以通过向 `build.gradle` 添加以下内容加入运行配置：

```groovy
runs {
    // 这里放其他运行配置
    
    data {
        programArguments.addAll '--arg1', 'value1', '--arg2', 'value2', '--all' // 布尔参数没有值
    }
}
```

例如，如果要复现默认参数，可以指定如下内容：

```groovy
runs {
    // 这里放其他运行配置
    
    data {
        programArguments.addAll '--mod', 'examplemod', // 插入你自己的 mod id
                '--output', file('src/generated/resources').getAbsolutePath(),
                '--includeClient',
                '--includeServer'
    }
}
```

[advancementprovider]: ../datagen/advancements.md
[advancements]: server/advancements.md
[blockstateprovider]: client/models/datagen.md#block-model-datagen
[bsfile]: client/models/index.md#blockstate-files
[chattype]: https://minecraft.wiki/w/Chat_type
[datamap]: ../datamaps/index.md
[datamapprovider]: ../datamaps/index.md#datagen
[datapackcmd]: https://minecraft.wiki/w/Commands/datapack
[datapackprovider]: ../concepts/registries.md#data-generation-for-datapack-registries
[event]: ../concepts/events.md
[eventhandler]: ../concepts/events.md#registering-an-event-handler
[function]: https://minecraft.wiki/w/Function_(Java_Edition)
[glm]: server/glm.md
[glmprovider]: ../datagen/glm.md
[itemmodelprovider]: client/models/datagen.md#item-model-datagen
[itemmodifier]: https://minecraft.wiki/w/Item_modifier
[langprovider]: client/i18n.md#datagen
[lifecycle]: ../concepts/events.md#the-mod-lifecycle
[loottableprovider]: ../datagen/loottables.md
[loottables]: server/loottables.md
[mcwiki]: https://minecraft.wiki
[mcwikidatapacks]: https://minecraft.wiki/w/Data_pack
[mcwikiresourcepacks]: https://minecraft.wiki/w/Resource_pack
[models]: client/models/index.md
[packmcmeta]: #packmcmeta
[packmcmetadatapack]: https://minecraft.wiki/w/Data_pack#pack.mcmeta
[packmcmetaresourcepack]: https://minecraft.wiki/w/Resource_pack#Contents
[particleprovider]: client/particles.md#datagen
[particles]: client/particles.md
[predicate]: https://minecraft.wiki/w/Predicate
[recipeprovider]: ../datagen/recipes.md
[recipes]: server/recipes/index.md
[sides]: ../concepts/sides.md
[soundprovider]: client/sounds.md#datagen
[sounds]: client/sounds.md
[tags]: server/tags.md
[tagsprovider]: ../datagen/tags.md
[textures]: client/textures.md
[translations]: client/i18n.md#language-files
