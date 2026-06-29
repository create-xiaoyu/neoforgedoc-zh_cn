# 标签生成 {#tag-generation}

模组可以通过继承 `TagsProvider` 并实现 `#addTags` 来生成[标签][tags]。实现后，provider 必须被[添加][datagen]到 `DataGenerator`。

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(
        // 告诉生成器仅在生成服务器数据时运行
        event.includeServer(),
        // 扩展 net.neoforged.neoforge.common.data.BlockTagsProvider
        output -> new MyBlockTagsProvider(
            output,
            event.getLookupProvider(),
            MOD_ID,
            event.getExistingFileHelper()
        )
    );
}
```

## `TagsProvider` {#tagsprovider}

标签 provider 有两个用于生成标签的方法：通过 `#tag` 创建包含对象和其他标签的标签，或通过 `#getOrCreateRawBuilder` 使用其他对象类型的标签来生成标签数据。

:::note
通常，provider 不会直接调用 `#getOrCreateRawBuilder`，除非某个注册表包含来自另一个注册表的对象表示（方块拥有物品表示，以便在物品栏中获得方块）。
:::

调用 `#tag` 时，会创建一个 `TagAppender`，它作为可链式调用的消费者，用于向标签添加元素：

方法 | 描述
:---: | :---
`add` | 通过资源键向标签添加对象。
`addOptional` | 通过名称向标签添加对象。如果对象不存在，则加载时会跳过该对象。
`addTag` | 通过标签键向标签添加另一个标签。内部标签中的所有元素现在都会成为外部标签的一部分。
`addOptionalTag` | 通过名称向标签添加另一个标签。如果该标签不存在，则加载时会跳过该标签。
`replace` | 为 `true` 时，所有之前由其他数据包加载并添加到该标签的条目都会被丢弃。如果某个数据包在此之后加载，它仍然会向该标签追加条目。
`remove` | 通过名称或键从标签中移除对象或标签。

```java
// 在某个 TagProvider#addTags 中
this.tag(EXAMPLE_TAG)
    .add(EXAMPLE_OBJECT) // 向标签添加对象
    .addOptional(new ResourceLocation("othermod", "other_object")) // 向标签添加来自另一个模组的对象

this.tag(EXAMPLE_TAG_2)
    .addTag(EXAMPLE_TAG) // 向标签添加标签
    .remove(EXAMPLE_OBJECT) // 从该标签移除对象
```

:::important
如果模组的标签软依赖另一个模组的标签（另一个模组在运行时可能存在，也可能不存在），则应使用 optional 方法引用其他模组的标签。
:::

### 现有 Provider {#existing-providers}

Minecraft 为某些注册表包含了一些可以直接继承的标签 provider。此外，一些 provider 还包含额外辅助方法，方便创建标签。

注册表对象类型 | 标签 Provider
:---: | :---
`Block` | `BlockTagsProvider`\*
`Item` | `ItemTagsProvider`
`EntityType` | `EntityTypeTagsProvider`
`Fluid` | `FluidTagsProvider`
`GameEvent` | `GameEventTagsProvider`
`Biome` | `BiomeTagsProvider`
`FlatLevelGeneratorPreset` | `FlatLevelGeneratorPresetTagsProvider`
`WorldPreset` | `WorldPresetTagsProvider`
`Structure` | `StructureTagsProvider`
`PoiType` | `PoiTypeTagsProvider`
`BannerPattern` | `BannerPatternTagsProvider`
`CatVariant` | `CatVariantTagsProvider`
`PaintingVariant` | `PaintingVariantTagsProvider`
`Instrument` | `InstrumentTagsProvider`
`DamageType` | `DamageTypeTagsProvider`
`Enchantment` | `EnchantmentTagsProvider`\*

\* 这些 provider 由 NeoForge 添加。

#### `ItemTagsProvider#copy`

方块拥有物品表示，以便在物品栏中获得它们。因此，许多方块标签也可以是物品标签。要轻松生成与方块标签拥有相同条目的物品标签，可以使用 `#copy` 方法，它接收要复制来源的方块标签和要复制到的物品标签。

```java
// 在 ItemTagsProvider#addTags 中
this.copy(EXAMPLE_BLOCK_TAG, EXAMPLE_ITEM_TAG);
```

## 自定义标签 Provider {#custom-tag-providers}

可以通过 `TagsProvider` 子类创建自定义标签 provider，该子类接收要为其生成标签的注册表键。

```java
public RecipeTypeTagsProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> registries, ExistingFileHelper fileHelper) {
    super(output, Registries.RECIPE_TYPE, registries, MOD_ID, fileHelper);
}
```

### Intrinsic Holder 标签 Provider {#intrinsic-holder-tags-providers}

`TagProvider` 中有一种特殊类型：`IntrinsicHolderTagsProvider`。使用该 provider 通过 `#tag` 创建标签时，可以通过 `#add` 直接使用对象本身把它添加到标签中。为此，构造器中会提供一个函数，用来把对象转换为它的 `ResourceKey`。

```java
// `IntrinsicHolderTagsProvider` 的子类型
public AttributeTagsProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> registries, ExistingFileHelper fileHelper) {
    super(
        output,
        Registries.ATTRIBUTE,
        registries,
        attribute -> BuiltInRegistries.ATTRIBUTE.getResourceKey(attribute).orElseThrow(),
        MOD_ID,
        fileHelper
    );
}
```

[tags]: ../resources/server/tags.md
[datagen]: ../resources/index.md#data-generation
[custom]: ../concepts/registries.md#custom-registries
