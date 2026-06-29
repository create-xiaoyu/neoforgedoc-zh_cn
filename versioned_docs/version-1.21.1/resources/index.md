# 资源

资源是游戏会使用、但不属于代码的外部文件。最常见的资源类型是纹理，不过 Minecraft 生态中还存在许多其他资源类型。当然，所有这些资源都需要代码侧有对应的消费者，因此消费这些资源的系统也一并归入本节。

Minecraft 通常有两类资源：用于[逻辑客户端][logicalsides]的资源称为 assets（资源包资源），用于[逻辑服务端][logicalsides]的资源称为 data（数据包数据）。assets 大多只是显示信息，例如纹理、显示模型、翻译或声音；data 则包含会影响玩法的各种内容，例如战利品表、配方或世界生成信息。它们分别从资源包和数据包中加载。NeoForge 会为每个 mod 生成一个内置资源包和数据包。

资源包和数据包通常都需要一个 [`pack.mcmeta` 文件][packmcmeta]；不过，现代 NeoForge 会在运行时为你生成它们，所以你无需担心。

如果你不确定某个内容的格式，可以查看原版资源。你的 NeoForge 开发环境不仅包含原版代码，也包含原版资源。它们可以在 External Resources 区域（IntelliJ）/Project Libraries 区域（Eclipse）中找到，名称为 `ng_dummy_ng.net.minecraft:client:client-extra:<minecraft_version>`（Minecraft 资源）或 `ng_dummy_ng.net.neoforged:neoforge:<neoforge_version>`（NeoForge 资源）。

## 资源包资源 {#assets}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Resource Packs][mcwikiresourcepacks]_

Assets，也就是客户端资源，是所有只与[客户端][sides]相关的资源。它们从资源包中加载；资源包有时也被称作旧术语 texture pack（材质包），这个名称来自早期版本，那时资源包只能影响纹理。资源包本质上就是一个 `assets` 文件夹。`assets` 文件夹包含资源包所包含的各个命名空间的子文件夹；每个命名空间都是一个子文件夹。例如，id 为 `coolmod` 的 mod 的资源包通常会包含一个 `coolmod` 命名空间，但也可以额外包含其他命名空间，例如 `minecraft`。

NeoForge 会自动把所有 mod 资源包收集到 `Mod resources` 包中，该包位于资源包菜单中 Selected Packs 一侧的最底部。目前无法禁用 `Mod resources` 包。不过，位于 `Mod resources` 包上方的资源包会覆盖其下方资源包中定义的资源。这个机制允许资源包制作者覆盖你的 mod 资源，也允许 mod 开发者在需要时覆盖 Minecraft 资源。

资源包可以包含会影响下列内容的文件夹：

| 文件夹名称       | 内容                         |
|------------------|------------------------------|
| `atlases`        | 纹理图集源                   |
| `blockstates`    | [方块状态文件][bsfile]       |
| `equipment`      | [装备信息][equipment]        |
| `font`           | 字体定义                     |
| `items`          | [客户端物品][citems]         |
| `lang`           | [翻译文件][translations]     |
| `models`         | [模型][models]               |
| `particles`      | [粒子定义][particles]        |
| `post_effect`    | 后处理屏幕效果               |
| `shaders`        | 元数据、片段着色器和顶点着色器 |
| `sounds`         | [声音文件][sounds]           |
| `texts`          | 杂项文本文件                 |
| `textures`       | [纹理][textures]             |
| `waypoint_style` | 路径点图标元数据             |

## 数据包数据 {#data}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Data Packs][mcwikidatapacks]_

与 assets 相对，data 是所有[服务端][sides]资源的统称。与资源包类似，data 通过数据包（data pack 或 datapack）加载。和资源包一样，数据包由一个 [`pack.mcmeta` 文件][packmcmeta]和一个名为 `data` 的根文件夹组成。然后，同样类似资源包，`data` 文件夹包含数据包所包含的各个命名空间的子文件夹；每个命名空间都是一个子文件夹。例如，id 为 `coolmod` 的 mod 的数据包通常会包含一个 `coolmod` 命名空间，但也可以额外包含其他命名空间，例如 `minecraft`。

NeoForge 会在创建新世界时自动应用所有 mod 数据包。目前无法禁用 mod 数据包。不过，大多数数据文件可以被优先级更高的数据包覆盖（因此也可以通过替换为空文件的方式移除）。可以把额外数据包放入世界的 `datapacks` 子文件夹，然后通过 [`/datapack`][datapackcmd] 命令启用或禁用它们。

:::info
目前没有内置方式可以把一组自定义数据包应用到每个世界。不过，有一些 mod 实现了这个功能。
:::

数据包可以包含会影响下列内容的文件夹：

| 文件夹名称                                                                                                                | 内容                           |
|---------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| `advancement`                                                                                                             | [进度][advancements]           |
| `banner_pattern`                                                                                                          | 旗帜图案                       |
| `cat_variant`, `chicken_variant`, `cow_variant`, `frog_variant`, `pig_variant`, `wolf_variant`, `zombie_nautilus_variant` | 实体变种                       |
| `cat_sound_variant`, `chicken_sound_variant`, `cow_sound_variant`, `pig_sound_variant`, `wolf_sound_variant`              | 实体声音变种                   |
| `damage_type`                                                                                                             | [伤害类型][damagetypes]        |
| `datapacks`                                                                                                               | 内置数据包                     |
| `dialog`                                                                                                                  | 对话菜单                       |
| `enchantment`, `enchantment_provider`                                                                                     | [附魔][enchantment]            |
| `instrument`, `jukebox_song`                                                                                              | 声音引用元数据                 |
| `painting_variant`                                                                                                        | 画                             |
| `loot_table`                                                                                                              | [战利品表][loottables]         |
| `recipe`                                                                                                                  | [配方][recipes]                |
| `tags`                                                                                                                    | [标签][tags]                   |
| `test_environment`, `test_instance`                                                                                       | [游戏测试][gmt]               |
| `trade_set`, `villager_trade`                                                                                             | 村民交易                       |
| `trial_spawner`                                                                                                           | 战斗挑战                       |
| `trim_material`, `trim_pattern`                                                                                           | 盔甲纹饰                       |
| `neoforge/data_maps`                                                                                                      | [数据映射][datamap]            |
| `neoforge/loot_modifiers`                                                                                                 | [全局战利品修改器][glm]        |
| `dimension`, `dimension_type`, `structure`, `timeline`, `worldgen`, `neoforge/biome_modifier`                             | 世界生成文件                   |

此外，它们还可以包含一些与命令集成的系统所使用的子文件夹。这些系统很少与 mod 一起使用，但仍值得一提：

| 文件夹名称      | 内容                     |
|-----------------|--------------------------|
| `chat_type`     | [聊天类型][chattype]     |
| `function`      | [函数][function]         |
| `item_modifier` | [物品修改器][itemmodifier] |
| `predicate`     | [谓词][predicate]        |

<a id="packmcmeta"></a>

## `pack.mcmeta`

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [`pack.mcmeta`（资源包）][packmcmetaresourcepack]和 [`pack.mcmeta`（数据包）][packmcmetadatapack]_

[`pack.mcmeta` 文件][meta]保存资源包或数据包的元数据。对于 mod 来说，NeoForge 会合成生成 `pack.mcmeta`，因此这个文件已经不是必需的。如果你仍然需要 `pack.mcmeta` 文件，完整规范可以在链接的 Minecraft Wiki 文章中找到。

## 数据生成 {#data-generation}

数据生成，常简称为 datagen，是一种以编程方式生成 JSON 资源文件的方式，用来避免手写这些文件时繁琐且容易出错的流程。这个名称有点误导，因为它既适用于 assets，也适用于 data。

Datagen 通过 Data 运行配置执行；该配置会与 Client 和 Server 运行配置一起为你生成。data 运行配置会沿着 [mod 生命周期][lifecycle]运行到注册表事件触发之后。随后它会触发某个 [`GatherDataEvent`][event]，你可以在其中以数据提供器（data provider）的形式注册要生成的对象，将这些对象写入磁盘，然后结束流程。

有两个在[**物理侧**][physicalside]运行的子类型：`GatherDataEvent.Client` 和 `GatherDataEvent.Server`。`GatherDataEvent.Client` 可以包含所有要生成的提供器。另一方面，`GatherDataEvent.Server` 只能包含用于生成数据包条目的提供器。

:::note
注册提供器有两种推荐做法。第一种是把它们全部注册到 `GatherDataEvent.Client`，并使用 `runClientData` 任务生成数据。第二种是把客户端提供器注册到 `GatherDataEvent.Client`，把服务端提供器注册到 `GatherDataEvent.Server`，然后分别运行 `runClientData` 和 `runServerData` 任务生成它们。

由于 MDK 通过设置默认的 `clientData` 配置采用第一种方案，下面所有示例都会使用第一种方式，也就是把所有提供器注册到 `GatherDataEvent.Client`。
:::

所有数据提供器都扩展 `DataProvider` 接口，并且通常需要重写一个方法。下面列出了 Minecraft 和 NeoForge 提供的一些值得注意的数据生成器（链接文章包含更多信息，例如辅助方法）：

| 类                                                   | 方法                             | 生成内容                                                                  | 侧       | 备注                                                                                                         |
|------------------------------------------------------|----------------------------------|---------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------|
| [`ModelProvider`][modelprovider]                     | `registerModels()`               | 模型、方块状态文件、客户端物品                                            | 客户端   |                                                                                                              |
| [`LanguageProvider`][langprovider]                   | `addTranslations()`              | 翻译                                                                      | 客户端   | 还需要在构造函数中传入语言。                                                                                 |
| [`EquipmentAssetProvider`][equipmentasset]           | `registerModels()`               | 盔甲模型的资源                                                            | 客户端   |                                                                                                              |
| [`ParticleDescriptionProvider`][particleprovider]    | `addDescriptions()`              | 粒子定义                                                                  | 客户端   |                                                                                                              |
| [`SoundDefinitionsProvider`][soundprovider]          | `registerSounds()`               | 声音定义                                                                  | 客户端   |                                                                                                              |
| `SpriteSourceProvider`                               | `gather()`                       | 精灵图源 / 图集                                                           | 客户端   |                                                                                                              |
| [`AdvancementProvider`][advancementprovider]         | `generate()`                     | 进度                                                                      | 服务端   | 需要额外类才能正常工作，详情见链接文章。                                                                     |
| [`LootTableProvider`][loottableprovider]             | `generate()`                     | 战利品表                                                                  | 服务端   | 需要额外方法和类才能正常工作，详情见链接文章。                                                               |
| [`RecipeProvider`][recipeprovider]                   | `buildRecipes(RecipeOutput)`     | 配方                                                                      | 服务端   | 需要额外类才能正常工作，详情见链接文章。                                                                     |
| [`RecipePrioritiesProvider`][recipepriorities]       | `start()`                        | 配方的优先级顺序                                                          | 服务端   |                                                                                                              |
| [`TagsProvider` 的各种子类][tagsprovider]            | `addTags(HolderLookup.Provider)` | 标签                                                                      | 服务端   | 存在多个专门子类，详情见链接文章。                                                                           |
| [`DataMapProvider`][datamapprovider]                 | `gather()`                       | 数据映射条目                                                              | 服务端   |                                                                                                              |
| [`GlobalLootModifierProvider`][glmprovider]          | `start()`                        | 全局战利品修改器                                                          | 服务端   |                                                                                                              |
| [`DatapackBuiltinEntriesProvider`][datapackprovider] | N/A                              | 数据包内置条目，例如世界生成和[伤害类型][damagetypes]                    | 服务端   | 不重写方法，而是在构造函数的 lambda 中添加条目。详情见链接文章。                                             |
| `JsonCodecProvider`（抽象类）                        | `gather()`                       | 带有 codec 的对象                                                         | 双方     | 可扩展它以用于任何拥有 [codec]、可编码为数据的对象。                                                         |
| [`PackMetadataGenerator`][metagen]                   | `add(MetadataSectionType<T>, T)` | `pack.mcmeta`                                                             | 双方     |                                                                                                              |

这些提供器都遵循同一种模式。首先，创建一个子类并添加你自己的待生成资源。然后，在[事件处理器][eventhandler]中把提供器添加到事件。下面是使用 `RecipeProvider` 的示例：

```java
public class MyRecipeProvider extends RecipeProvider {
    public MyRecipeProvider(HolderLookup.Provider registries, RecipeOutput output) {
        super(registries, output);
    }

    @Override
    protected void buildRecipes() {
        // 在这里注册你的配方。
    }

    // 数据提供器类
    public static class Runner extends RecipeProvider.Runner {

        public Runner(PackOutput output, CompletableFuture<HolderLookup.Provider> registries) {
            super(output, registries);
        }

        @Override
        protected RecipeProvider createRecipeProvider(HolderLookup.Provider registries, RecipeOutput output) {
            return new MyRecipeProvider(registries, output);
        }
    }
}

// 在某个事件处理器类中
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    // 数据提供器应先调用 event.createDatapackRegistryObjects(...)
    // 来注册它们的数据包注册表对象。这允许其他提供器
    // 在自己的数据生成过程中使用这些对象。

    // 之后，通常可以使用 event.createProvider(...) 注册提供器，
    // 它会作为一个函数，提供 PackOutput，以及可选的
    // CompletableFuture<HolderLookup.Provider>。

    // 注册提供器。
    event.createProvider(MyRecipeProvider.Runner::new);
    // 这里放其他数据提供器。

    // 如果你想在全局包内创建数据包，可以调用
    // DataGenerator#getBuiltinDatapack。之后必须使用
    // PackGenerator#addProvider 方法向该包添加提供器。
    DataGenerator.PackGenerator examplePack = event.getGenerator().getBuiltinDatapack(
        true, // 应始终为 true。
        "examplemod", // mod id。
        "example_pack" // 包名。
    );

    examplePack.addProvider(output -> ...);
}
```

该事件提供了一些可用的辅助方法和上下文：

- `event.createDatapackRegistryObjects(...)` 使用提供的 `RegistrySetBuilder` 创建并注册一个 `DatapackBuiltinEntriesProvider`。它还会强制之后对查询提供器的任何使用都包含你通过 datagen 生成的条目。
- `event.createProvider(...)` 通过 lambda 中提供的 `PackOutput` 以及可选的 `CompletableFuture<HolderLookup.Provider>` 注册提供器。
- `event.createBlockAndItemTags(...)` 通过使用 `TagsProvider<Block>` 构造 `TagsProvider<Item>` 来注册 `TagsProvider<Block>` 和 `TagsProvider<Item>`。
- `event.getGenerator()` 返回用于注册提供器的 `DataGenerator`。
- `event.getPackOutput()` 返回一个 `PackOutput`，某些提供器会用它确定文件输出位置。
- `event.getResourceManager(PackType)` 返回一个 `ResourceManager`，提供器可用它检查已经存在的文件。
- `event.getLookupProvider()` 返回一个 `CompletableFuture<HolderLookup.Provider>`，主要由标签和 datagen 注册表用来引用其他可能尚未存在的元素。
- `event.includeDev()` 和 `event.includeReports()` 是 `boolean` 方法，可用于检查特定命令行参数（见下文）是否已启用。

### 命令行参数

数据生成器可以接受多个命令行参数：

- `--mod examplemod`：告诉数据生成器为该 mod 运行 datagen。NeoGradle 会自动为所属 mod id 添加它；如果你例如在一个项目中有多个 mod，可以添加此参数。
- `--output path/to/folder`：告诉数据生成器输出到给定文件夹。推荐使用 Gradle 的 `file(...).getAbsolutePath()` 为你生成绝对路径（路径相对于项目根目录）。默认值为 `file('src/generated/resources').getAbsolutePath()`。
- `--existing path/to/folder`：告诉数据生成器在检查已存在文件时考虑给定文件夹。和输出路径一样，推荐使用 Gradle 的 `file(...).getAbsolutePath()`。
- `--existing-mod examplemod`：告诉数据生成器在检查已存在文件时考虑给定 mod 的 JAR 文件中的资源。
- 生成器模式（以下全部是布尔参数，不需要任何额外参数）：
    - `--includeDev`：是否运行开发工具。mod 通常不应使用。运行时可用 `GatherDataEvent#includeDev()` 检查。
    - `--includeReports`：是否导出注册对象列表。运行时可用 `GatherDataEvent#includeReports()` 检查。
    - `--all`：启用所有生成器模式。

所有参数都可以通过向 `build.gradle` 添加以下内容加入运行配置：

```groovy
runs {
    // 这里放其他运行配置

    clientData {
        arguments.addAll '--arg1', 'value1', '--arg2', 'value2', '--all' // 布尔参数没有值
    }
}
```

例如，如果要复现默认参数，可以指定如下内容：

```groovy
runs {
    // 这里放其他运行配置

    clientData {
        arguments.addAll '--mod', 'examplemod', // 填入你自己的 mod id
                '--output', file('src/generated/resources').getAbsolutePath(),
                '--all'
    }
}
```

[advancementprovider]: server/advancements.md#data-generation
[advancements]: server/advancements.md
[bsfile]: client/models/index.md#blockstate-files
[chattype]: https://minecraft.wiki/w/Chat_type
[citems]: pathname:///docs/resources/client/models/items
[codec]: ../datastorage/codecs.md
[damagetypes]: server/damagetypes.md
[datamap]: server/datamaps/index.md
[datamapprovider]: server/datamaps/index.md#data-generation
[datapackcmd]: https://minecraft.wiki/w/Commands/datapack
[datapackprovider]: ../concepts/registries.md#data-generation-for-datapack-registries
[enchantment]: server/enchantments/index.md
[equipment]: pathname:///docs/items/armor#equipment-models
[equipmentasset]: pathname:///docs/items/armor#equipment-assets
[event]: ../concepts/events.md
[eventhandler]: ../concepts/events.md#registering-an-event-handler
[function]: https://minecraft.wiki/w/Function_(Java_Edition)
[glm]: server/loottables/glm.md
[glmprovider]: server/loottables/glm.md#datagen
[gmt]: ../misc/gametest.md
[itemmodifier]: https://minecraft.wiki/w/Item_modifier
[langprovider]: client/i18n.md#datagen
[lifecycle]: ../concepts/events.md#the-mod-lifecycle
[logicalsides]: ../concepts/sides.md#the-logical-side
[loottableprovider]: server/loottables/index.md#datagen
[loottables]: server/loottables/index.md
[mcwiki]: https://minecraft.wiki
[mcwikidatapacks]: https://minecraft.wiki/w/Data_pack
[mcwikiresourcepacks]: https://minecraft.wiki/w/Resource_pack
[meta]: pathname:///docs/resources/metadata
[metagen]: pathname:///docs/resources/metadata#packmetadatagenerator
[modelprovider]: client/models/datagen.md
[models]: client/models/index.md
[packmcmeta]: #packmcmeta
[packmcmetadatapack]: https://minecraft.wiki/w/Data_pack#pack.mcmeta
[packmcmetaresourcepack]: https://minecraft.wiki/w/Resource_pack#Contents
[particleprovider]: client/particles.md#datagen
[particles]: client/particles.md
[physicalside]: ../concepts/sides.md#the-physical-side
[predicate]: https://minecraft.wiki/w/Predicate
[recipeprovider]: server/recipes/index.md#data-generation
[recipes]: server/recipes/index.md
[recipepriorities]: server/recipes/index.md#recipe-priorities
[sides]: ../concepts/sides.md
[soundprovider]: client/sounds.md#datagen
[sounds]: client/sounds.md
[tags]: server/tags.md
[tagsprovider]: server/tags.md#datagen
[textures]: client/textures.md
[translations]: client/i18n.md#language-files
