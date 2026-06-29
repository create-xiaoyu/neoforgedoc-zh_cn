# 标签

简单来说，标签是一组同类型已注册对象的列表。它们从数据文件加载，并可用于成员检查。例如，合成木棍会接受任意木板组合（带有 `minecraft:planks` 标签的物品）。标签通常通过在前面加上 `#` 与“普通”对象区分（例如 `#minecraft:planks`，但 `minecraft:oak_planks`）。

任何[注册表][registry]都可以拥有标签文件。虽然方块和物品是最常见的用例，但流体、实体类型或伤害类型等其他注册表也经常使用标签。如果需要，也可以创建你自己的标签。

对于 Minecraft 注册表，标签位于 `data/<tag_namespace>/tags/<registry_path>/<tag_path>.json`；对于非 Minecraft 注册表，标签位于 `data/<tag_namespace>/tags/<registry_namespace>/<registry_path>/<tag_path>.json`。例如，若要修改 `minecraft:planks` 物品标签，应把标签文件放在 `data/minecraft/tags/item/planks.json`。

:::info
与大多数其他 NeoForge 数据文件不同，NeoForge 添加的标签通常不使用 `neoforge` 命名空间。相反，它们使用 `c` 命名空间（例如 `c:ingots/gold`）。这是因为应许多同时在多个加载器上开发的 modder 请求，这些标签在 NeoForge 和 Fabric mod loader 之间是统一的。

对于某些与 NeoForge 系统紧密关联的标签，此规则有少数例外。其中包括许多[伤害类型][damagetype]标签。
:::

覆盖标签文件通常是追加式的，而不是替换式的。这意味着，如果两个数据包指定了同一 id 的标签文件，两个文件的内容会被合并（除非另有指定）。这种行为让标签不同于大多数其他数据文件，后者会替换任何和所有现有值。

## 标签文件格式

标签文件具有以下语法：

```json5
{
    // 标签的值。
    "values": [
        // 值对象。必须指定要添加对象的 id，以及它是否必需。
        // 如果条目是必需的，但对象不存在，则标签不会加载。"required" 字段
        // 技术上是可选的，但移除后，该条目等价于下面的简写。
        {
            "id": "examplemod:example_ingot",
            "required": false
        }
        // {"id": "minecraft:gold_ingot", "required": true} 的简写，即必需条目。
        "minecraft:gold_ingot",
        // 标签对象。通过前导 # 与普通条目区分。在这种情况下，所有木板
        // 都会被视为该标签的条目。和普通条目一样，它也可以使用 "id"/"required" 格式。
        // 警告：循环标签依赖会导致数据包无法加载！
        "#minecraft:planks"
    ],
    // 是否在添加你自己的条目前移除所有预先存在的条目（true），或只添加你自己的条目（false）。
    // 通常应为 false；把它设为 true 的选项主要面向包开发者。
    "replace": false,
    // 如果存在，以更细粒度的方式再次从标签中移除条目。可选，NeoForge 添加。
    // 条目语法与 "values" 数组相同。
    "remove": [
        "minecraft:iron_ingot"
    ]
}
```

## 查找和命名标签

尝试查找现有标签时，通常建议遵循以下步骤：

- 查看 Minecraft 的标签，看看你要找的标签是否在那里。Minecraft 的标签可在 `BlockTags`、`ItemTags`、`EntityTypeTags` 等中找到。
- 如果没有，查看 NeoForge 的标签，看看你要找的标签是否在那里。NeoForge 的标签可在 `Tags.Blocks`、`Tags.Items`、`Tags.EntityTypes` 等中找到。
- 否则，假设该标签未在 Minecraft 或 NeoForge 中指定，因此你需要创建自己的标签。

创建自己的标签时，应问自己以下问题：

- 这是否会修改我的 mod 行为？如果是，标签应位于你的 mod 命名空间中。（这常见于“我的东西可以生成在此方块上”这类标签。）
- 其他 mod 是否也会想使用此标签？如果是，标签应位于 `c` 命名空间中。（这常见于新金属或宝石。）
- 否则，使用你的 mod 命名空间。

标签本身的命名也有一些约定：

- 使用复数形式。例如：`minecraft:planks`、`c:ingots`。
- 对同类型的多个对象使用文件夹，并为每个文件夹创建一个总体标签。例如：`c:ingots/iron`、`c:ingots/gold`，以及包含两者的 `c:ingots`。（注意：这是 NeoForge 约定，Minecraft 对大多数标签不遵循此约定。）

## 使用标签

若要在代码中引用标签，必须创建一个 `TagKey<T>`，其中 `T` 是标签类型（`Block`、`Item`、`EntityType<?>` 等），并使用[注册表键][regkey]和[标识符][identifier]：

```java
public static final TagKey<Block> MY_TAG = TagKey.create(
        // 注册表键。注册表类型必须与标签的泛型类型匹配。
        Registries.BLOCK,
        // 标签位置。此示例会把我们的标签放在 data/examplemod/tags/blocks/example_tag.json。
        Identifier.fromNamespaceAndPath("examplemod", "example_tag")
);
```

:::warning
由于 `TagKey` 是 record，其构造函数是 public。不过，不应直接使用构造函数，因为这样做可能导致各种问题，例如查找标签条目时的问题。
:::

然后，我们可以使用标签对其执行各种操作。先从最明显的一个开始：检查某个对象是否在标签中。以下示例会假设使用方块标签，但功能对每种标签类型都完全相同（除非另有说明）：

```java
// 检查 dirt 是否在我们的标签中。
// 假设可以访问 Level level
boolean isInTag = level.registryAccess().lookupOrThrow(BuiltInRegistries.BLOCK).getOrThrow(MY_TAG).stream().anyMatch(holder -> holder.is(Items.DIRT));
```

由于这条语句非常冗长，尤其是在频繁使用时，`BlockState` 和 `ItemStack` 这两个标签系统最常见用户各自定义了一个 `#is` 辅助方法，用法如下：

```java
// 检查 blockState 的方块是否在我们的标签中。
boolean isInBlockTag = blockState.is(MY_TAG);
// 检查 itemStack 的物品是否在我们的标签中。假设存在 MY_ITEM_TAG，类型为 TagKey<Item>。
boolean isInItemTag = itemStack.is(MY_ITEM_TAG);
```

如有需要，我们也可以获取一组标签条目并进行 stream，如下：

```java
// 假设可以访问 Level level
Stream<Holder<Block>> blocksInTag = level.registryAccess().lookupOrThrow(BuiltInRegistries.BLOCK).getOrThrow(MY_TAG).stream();
```

### Bootstrap 期间静态注册表的标签

有时，你需要在注册表流程期间访问 `HolderSet`。在[数据组件上下文][datacomponent]中，初始化器会提供一个 `HolderLookup.Provider` 用于解析：

```java
Item.Properties props = new Item.Properties().delayedComponent(
    // 要初始化的组件
    DataComponents.DAMAGE_RESISTANT,
    // 初始化器函数，通常至少提供注册表查询
    registries -> new DamageResistant(
        // 从 TagKey 获取 HolderSet
        registries.getOrThrow(DamageTypeTags.IS_FIRE)
    )
);
```

在数据组件上下文之外，仅对于**静态注册表**，你可以通过 `BuiltInRegistries#acquireBootstrapRegistrationLookup` 获取必要的 `HolderGetter`：

```java
// 假设可以访问 Level level
HolderSet<Block> blockTag = BuiltInRegistries.acquireBootstrapRegistrationLookup(BuiltInRegistries.BLOCK).getOrThrow(MY_TAG);
```

## 数据生成 {#datagen}

和许多其他 JSON 文件一样，标签可以通过 [datagen][datagen] 生成。每种标签都有自己的 datagen 基类：一个用于方块标签，一个用于物品标签，等等。因此，我们也需要为每种标签创建一个类。所有这些类都扩展 `TagsProvider<T>` 基类，其中 `T` 同样是标签类型（`Block`、`Item` 等）。随后，`TagsProvider` 会进一步分为两大类：`IntrinsicHolderTagsProvider<T>` 用于通常是静态注册表对象的对象，允许你直接把对象传给标签；`KeyTagProvider` 用于通常是数据包注册表对象的对象，允许你把对象的 `ResourceKey` 传给标签。还有一个额外类别 `HolderTagProvider<T>`，用于被 `Holder` 包装的静态注册表对象，不过原版只将其用于药水标签。

下表列出了不同对象的标签提供器：

| 类型                       | 标签提供器类                           | 提供器类型                    |
|----------------------------|----------------------------------------|-------------------------------|
| `BannerPattern`            | `BannerPatternTagsProvider`            | `KeyTagProvider`              |
| `Biome`                    | `BiomeTagsProvider`                    | `KeyTagProvider`              |
| `Block`                    | `BlockTagsProvider`\*                  | `IntrinsicHolderTagsProvider` |
| `ConfiguredFeature`        | `FeatureTagsProvider`                  | `KeyTagProvider`              |
| `DamageType`               | `DamageTypeTagsProvider`               | `KeyTagProvider`              |
| `Dialog`                   | `DialogTagsProvider`                   | `KeyTagProvider`              |
| `Enchantment`              | `EnchantmentTagsProvider`              | `KeyTagProvider`              |
| `EntityType`               | `EntityTypeTagsProvider`               | `IntrinsicHolderTagsProvider` |
| `FlatLevelGeneratorPreset` | `FlatLevelGeneratorPresetTagsProvider` | `IntrinsicHolderTagsProvider` |
| `Fluid`                    | `FluidTagsProvider`                    | `KeyTagProvider`              |
| `GameEvent`                | `GameEventTagsProvider`                | `KeyTagProvider`              |
| `Instrument`               | `InstrumentTagsProvider`               | `KeyTagProvider`              |
| `Item`                     | `ItemTagsProvider`\*                   | `IntrinsicHolderTagsProvider` |
| `PaintingVariant`          | `PaintingVariantTagsProvider`          | `KeyTagProvider`              |
| `PoiType`                  | `PoiTypeTagsProvider`                  | `KeyTagProvider`              |
| `Potion`                   | `PotionTagsProvider`                   | `HolderTagProvider`           |
| `Structure`                | `StructureTagsProvider`                | `KeyTagProvider`              |
| `Timeline`                 | `TimelineTagsProvider`                 | `KeyTagProvider`              |
| `VillagerTrade`            | `VillagerTradesTagsProvider`           | `KeyTagProvider`              |
| `WorldPreset`              | `WorldPresetTagsProvider`              | `KeyTagProvider`              |

\* 这些提供器由 NeoForge 提供。

为了示例，假设我们想生成方块标签（intrinsic holder）：

```java
public class MyBlockTagsProvider extends BlockTagsProvider {
    // 从某个 `GatherDataEvent` 获取参数。
    public MyBlockTagsProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        super(output, lookupProvider, ExampleMod.MOD_ID);
    }

    // 在这里添加你的标签条目。
    @Override
    protected void addTags(HolderLookup.Provider lookupProvider) {
        // 为我们的标签创建注册表对象的 TagAppender。这也可以是例如原版或 NeoForge 标签。
        this.tag(MY_TAG)
            // 添加条目。这是 vararg 参数。
            // Key tag provider 必须在这里提供 ResourceKey，而不是实际对象。
            .add(Blocks.DIRT, Blocks.COBBLESTONE)
            // 添加可选条目，如果缺失会被忽略。此示例使用 Botania 的 Pure Daisy。
            // 这不是 vararg 参数。
            .add(TagEntry.optionalElement(Identifier.fromNamespaceAndPath("botania", "pure_daisy")))
            // 添加标签条目。
            .addTag(BlockTags.PLANKS)
            // 添加多个标签条目。这是 vararg 参数。
            // 可能导致 unchecked 警告，可以安全抑制。
            .addTags(BlockTags.LOGS, BlockTags.WOODEN_SLABS)
            // 添加可选标签条目，如果缺失会被忽略。
            .addOptionalTag(ItemTags.create(Identifier.fromNamespaceAndPath("c", "ingots/tin")))
            // 添加多个可选标签条目。这是 vararg 参数。
            // 可能导致 unchecked 警告，可以安全抑制。
            .addOptionalTags(ItemTags.create(Identifier.fromNamespaceAndPath("c", "nuggets/tin")), ItemTags.create(Identifier.fromNamespaceAndPath("c", "storage_blocks/tin")))
            // 将 replace 属性设为 true。
            .replace()
            // 将 replace 属性设回 false。
            .replace(false)
            // 移除条目。这是 vararg 参数。
            // Key tag provider 必须在这里提供 ResourceKey，而不是实际对象。
            // 可能导致 unchecked 警告，可以安全抑制。
            .remove(Blocks.CRIMSON_SLAB, Blocks.WARPED_SLAB);
    }
}
```

此示例会生成以下标签 JSON：

```json5
{
    "values": [
        "minecraft:dirt",
        "minecraft:cobblestone",
        {
            "id": "botania:pure_daisy",
            "required": false
        },
        "#minecraft:planks",
        "#minecraft:logs",
        "#minecraft:wooden_slabs",
        {
            "id": "c:ingots/tin",
            "required": false
        },
        {
            "id": "c:nuggets/tin",
            "required": false
        },
        {
            "id": "c:storage_blocks/tin",
            "required": false
        }
    ],
    "remove": [
        "minecraft:crimson_slab",
        "minecraft:warped_slab"
    ]
}
```

和所有数据提供器一样，把每个标签提供器添加到 `GatherDataEvent`：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，请先调用 event.createDatapackRegistryObjects(...)

    event.createProvider(MyBlockTagsProvider::new);
}
```

### 自定义标签提供器

无论是用于现有[注册表][registry]还是自定义注册表，自定义标签提供器都可以通过简单扩展 `TagsProvider<T>` 创建，其中 `T` 是你正在为其生成标签的注册表对象。

```java
public class MyRecipeTypeTagsProvider extends TagsProvider<RecipeType<?>> {
    // 从 `GatherDataEvent` 获取参数。
    public MyRecipeTypeTagsProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        // 第二个参数是我们正在为其生成标签的注册表键。
        super(output, Registries.RECIPE_TYPE, lookupProvider, ExampleMod.MOD_ID);
    }
    
    @Override
    protected void addTags(HolderLookup.Provider lookupProvider) { /*...*/ }
}
```

从这里开始，标签由提供器通过 `getOrCreateRawBuilder` 创建 `TagBuilder` 生成。builder 包含按 `Identifier` 添加或移除元素和标签的方法。此外，builder 还可以通过 `setReplace` 指定 `replace` 属性：

```java
public class MyRecipeTypeTagsProvider extends TagsProvider<RecipeType<?>> {
    
    // ...

    // 假设有以下 TagKey<RecipeType<?>>：SMELTERS、CRAFTERS、SMITHERS
    @Override
    protected void addTags(HolderLookup.Provider lookupProvider) {
        // 为 `Identifier` 创建 TagBuilder。
        this.getOrCreateRawBuilder(MY_TAG)
            // 添加条目。
            .addElement(Identifier.fromNamespaceAndPath("minecraft", "crafting"))
            .addElement(Identifier.fromNamespaceAndPath("minecraft", "smelting"))
            // 添加可选条目，如果缺失会被忽略。
            .addOptionalElement(Identifier.fromNamespaceAndPath("minecraft", "blasting"))
            // 添加标签条目。
            .addTag(SMELTERS.location())
            // 添加可选标签条目，如果缺失会被忽略。
            .addOptionalTag(CRAFTERS.location())
            // 将 replace 属性设为 true。
            .setReplace(true)
            // 将 replace 属性设回 false。
            .setReplace(false)
            // 移除条目。
            .removeElement(Identifier.fromNamespaceAndPath("minecraft", "campfire_cooking"))
            // 移除标签条目。
            .removeTag(SMITHERS.location());
    }
}
```

目前，整个标签都是从 `Identifier` 构造的。不过，每次都指定原始标识符可能会很繁琐，尤其是当 `ResourceKey` 或直接对象可用时。这就是 `TagAppender` 的用途。`TagAppender<E, T>` 在功能上是 `TagBuilder` 的包装器，它接收某种任意条目对象 `E`，并将其转换为注册表对象 `T` 的 `TagBuilder` 调用。只要有办法把新对象类型转换为先前条目对象 `E`，`TagAppender` 就可以通过 `map` 重新映射为任意对象。这基本上就是 `KeyTagProvider` 和 `IntrinsicHolderTagsProvider` 所做的事情。它们提供一个 `tag` 方法，创建一个 `TagAppender`，分别把 `ResourceKey` 映射到 `Identifier`，或把直接对象映射到 `Identifier`：

```java

public class MyRecipeTypeTagsProvider extends TagsProvider<RecipeType<?>> {
    
    // ...

    // 假设我们有 TagKey<RecipeType<?>>：SMELTERS、CRAFTERS、SMITHERS
    @Override
    protected void addTags(HolderLookup.Provider lookupProvider) {
        // 为 `Identifier` 创建 TagAppender。
        this.tag(MY_TAG)
            // replace 属性信息
            .replace()
            // 处理任何可能不存在的可选元素
            .addOptional(Identifier.fromNamespaceAndPath("examplemod", "example_type"))
            // 可以接收 TagKey
            .addOptionalTag(CRAFTERS)

            // 映射到 ResourceKey（KeyTagProvider）
            .map((Function<ResourceKey<RecipeType<?>>, Identifier>) ResourceKey::location)
            .add(BuiltInRegistries.RECIPE_TYPE.getResourceKey(RecipeType.CRAFTING).orElseThrow())

            // 映射到直接对象（IntrinsicHolderTagsProvider）
            .map((Function<RecipeType<?>, ResourceKey<RecipeType<?>>) type -> BuiltInRegistries.RECIPE_TYPE.getResourceKey(type).orElseThrow())
            .add(RecipeType.SMELTING)
            .addTag(SMELTERS)
            .remove(RecipeType.CAMPFIRE_COOKING)
            .remove(SMITHERS);
    }

    private TagAppender<Identifier, RecipeType<?>> tag(TagKey<RecipeType<?>> tag) {
        // 创建 builder
        TagBuilder builder = this.getOrCreateRawBuilder(tag);

        // 生成 appender（也可以改用 TagAppender#forBuilder）
        return new TagAppender<Identifier, T>() {

            @Override
            public TagAppender<Identifier, T> add(Identifier element) {
                builder.addElement(element);
                return this;
            }

            @Override
            public TagAppender<Identifier, T> addOptional(Identifier element) {
                builder.addOptionalElement(element);
                return this;
            }

            @Override
            public TagAppender<Identifier, T> addTag(TagKey<T> tag) {
                builder.addTag(tag.location());
                return this;
            }

            @Override
            public TagAppender<Identifier, T> addOptionalTag(TagKey<T> tag) {
                builder.addOptionalTag(tag.location());
                return this;
            }

            // 用于无法访问当前条目对象的情况
            @Override
            public TagAppender<Identifier, T> add(TagEntry entry) {
                builder.add(entry);
                return this;
            }

            @Override
            public TagAppender<Identifier, T> replace(boolean value) {
                builder.setReplace(value);
                return this;
            }

            @Override
            public TagAppender<Identifier, T> remove(Identifier element) {
                builder.removeElement(element);
                return this;
            }

            @Override
            public TagAppender<ResourceKey<T>, T> remove(TagKey<T> tag) {
                builder.removeTag(tag.location());
                return this;
            }
        };
    }
}
```

#### 复制标签内容

NeoForge 提供一种特殊类型的 `IntrinsicHolderTagsProvider`，名为 `BlockTagCopyingItemTagProvider`，用于镜像其关联方块标签内容的物品标签。不要使用 `TagAppender`，而是调用 `copy`，把要复制的方块标签传给物品标签。

```java
public class ExampleBlockTagCopyingItemTagProvider extends BlockTagCopyingItemTagProvider {

    public ExampleBlockTagCopyingItemTagProvider(
        PackOutput output,
        CompletableFuture<HolderLookup.Provider> lookupProvider,
        CompletableFuture<TagLookup<Block>> blockTags // 从 BlockTagsProvider#contentsGetter 获取
    ) {
        super(output, lookupProvider, blockTags, ExampleMod.MOD_ID);
    }

    @Override
    protected void addTags(HolderLookup.Provider lookupProvider) {
        // 假设两个参数的类型分别为 TagKey<Block> 和 TagKey<Item>
        this.copy(EXAMPLE_BLOCK_TAG, EXAMPLE_ITEM_TAG);

        // 你也可以在这里添加普通物品标签
    }

}
```

和所有数据提供器一样，复制标签提供器必须添加到 `GatherDataEvent`：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，请先调用 event.createDatapackRegistryObjects(...)

    event.createBlockAndItemTags(MyBlockTagsProvider::new, ExampleBlockTagCopyingItemTagProvider::new);
}
```

[damagetype]: damagetypes.md
[datacomponent]: ../../items/datacomponents.md
[datagen]: ../index.md#data-generation
[registry]: ../../concepts/registries.md
[regkey]: pathname:///docs/misc/identifier#resourcekeys
[identifier]: pathname:///docs/misc/identifier
