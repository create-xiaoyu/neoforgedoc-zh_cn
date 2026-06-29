# 标签 {#tags}

标签是游戏中对象的通用集合，用于把相关事物分组到一起，并提供快速成员检查。

## 声明你自己的分组 {#declaring-your-own-groupings}

标签在你的模组[数据包][datapack]中声明。例如，给定标识符为 `modid:foo/tagname` 的 `TagKey<Block>` 会引用 `/data/<modid>/tags/blocks/foo/tagname.json` 处的标签。`Block`、`Item`、`EntityType`、`Fluid` 和 `GameEvent` 的标签在文件夹位置中使用复数形式，而所有其他注册表使用单数形式（`EntityType` 使用文件夹 `entity_types`，而 `Potion` 会使用文件夹 `potion`）。
类似地，你也可以通过声明自己的 JSON 来追加或覆盖其他域（例如原版）中声明的标签。
例如，要把你自己模组的树苗添加到原版树苗标签中，可以在 `/data/minecraft/tags/blocks/saplings.json` 中指定它；如果 `replace` 选项为 false，原版会在重载时把所有内容合并到一个标签中。
如果 `replace` 为 true，则指定 `replace` 的 json 之前的所有条目都会被移除。
列出的值如果不存在会导致标签报错，除非该值使用 `id` 字符串和设为 false 的 `required` 布尔值列出，如下例所示：

```js
{
  "replace": false,
  "values": [
    "minecraft:gold_ingot",
    "mymod:my_ingot",
    {
      "id": "othermod:ingot_other",
      "required": false
    }
  ]
}
```

基础语法说明见[原版 wiki][tags]。

NeoForge 还对原版语法进行了扩展。
你可以声明一个与 `values` 数组格式相同的 `remove` 数组。这里列出的任何值都会从标签中移除。它相当于原版 `replace` 选项的更细粒度版本。

## 在代码中使用标签 {#using-tags-in-code}

所有注册表的标签都会在登录和重载时自动从服务端发送到任何远程客户端。`Block`、`Item`、`EntityType`、`Fluid` 和 `GameEvent` 是特殊情况，因为它们拥有 `Holder`，允许通过对象本身访问可用标签。

:::note
侵入式 `Holder` 可能会在未来版本的 Minecraft 中移除。如果移除，可以改用下面的方法查询关联的 `Holder`。
:::

### ITagManager

NeoForge 包装的注册表通过 `ITagManager` 提供用于创建和管理标签的额外辅助功能，可通过 `IForgeRegistry#tags` 获取。可以使用 `#createTagKey` 或 `#createOptionalTagKey` 创建标签。也可以分别使用 `#getTag` 或 `#getReverseTag` 检查标签或注册表对象。

#### 自定义注册表 {#custom-registries}

自定义注册表可以在构造其 `DeferredRegister` 时分别通过 `#createTagKey` 或 `#createOptionalTagKey` 创建标签。随后，可以使用调用 `DeferredRegister#makeRegistry` 获得的 `IForgeRegistry`，检查其标签或注册表对象。

### 引用标签 {#referencing-tags}

创建标签包装器有四种方法：

方法                          | 适用对象
:---:                         | :---
`*Tags#create`                 | `BannerPattern`、`Biome`、`Block`、`CatVariant`、`DamageType`、`EntityType`、`FlatLevelGeneratorPreset`、`Fluid`、`GameEvent`、`Instrument`、`Item`、`PaintingVariant`、`PoiType`、`Structure` 和 `WorldPreset`，其中 `*` 表示这些类型之一。
`ITagManager#createTagKey`     | NeoForge 包装的原版注册表，注册表可从 `ForgeRegistries` 获取。
`DeferredRegister#createTagKey` | 自定义 NeoForge 注册表。
`TagKey#create`                | 没有 NeoForge 包装器的原版注册表，注册表可从 `Registry` 获取。

注册表对象可以通过其 `Holder` 检查标签，或者分别通过 `ITag`/`IReverseTag` 检查原版或 NeoForge 注册表对象。

原版注册表对象可以使用 `Registry#getHolder` 或 `Registry#getHolderOrThrow` 获取其关联 holder，然后使用 `Holder#is` 比较注册表对象是否具有某个标签。

NeoForge 注册表对象可以使用 `ITagManager#getTag` 或 `ITagManager#getReverseTag` 获取其标签定义，然后分别使用 `ITag#contains` 或 `IReverseTag#containsTag` 比较注册表对象是否具有某个标签。

持有标签的注册表对象会在其注册表对象或状态感知类中包含名为 `#is` 的方法，用于检查对象是否属于某个标签。

示例：

```java
public static final TagKey<Item> myItemTag = ItemTags.create(new ResourceLocation("mymod", "myitemgroup"));

public static final TagKey<Potion> myPotionTag = ForgeRegistries.POTIONS.tags().createTagKey(new ResourceLocation("mymod", "mypotiongroup"));

public static final TagKey<VillagerType> myVillagerTypeTag = TagKey.create(Registries.VILLAGER_TYPE, new ResourceLocation("mymod", "myvillagertypegroup"));

// 在某个方法中：

ItemStack stack = /*...*/;
boolean isInItemGroup = stack.is(myItemTag);

Potion potion = /*...*/;
boolean isInPotionGroup  = ForgeRegistries.POTIONS.tags().getTag(myPotionTag).contains(potion);

ResourceKey<VillagerType> villagerTypeKey = /*...*/;
boolean isInVillagerTypeGroup = BuiltInRegistries.VILLAGER_TYPE.getHolder(villagerTypeKey).map(holder -> holder.is(myVillagerTypeTag)).orElse(false);
```

## 约定 {#conventions}

有几条约定有助于促进生态系统中的兼容性：

- 如果有适合你的方块或物品的原版标签，请将其添加到该标签中。请参阅[原版标签列表][taglist]。
- 如果有适合你的方块或物品的 NeoForge 标签，请将其添加到该标签中。NeoForge 声明的标签列表可在 [GitHub][forgetags] 上查看。
- 如果你觉得某组事物应该由社区共享，请使用 `forge` 命名空间，而不是你的 mod id。
- 标签命名约定应遵循原版约定。尤其是物品和方块分组使用复数而不是单数（例如 `minecraft:logs`、`minecraft:saplings`）。
- 物品标签应按其类型排序到子目录中（例如 `forge:ingots/iron`、`forge:nuggets/brass` 等）。

## 从 OreDictionary 迁移 {#migration-from-oredictionary}

- 对于配方，标签可以直接用于原版配方格式（见下文）。
- 对于代码中的物品匹配，请参阅上面的章节。
- 如果你要声明一种新的物品分组类型，请遵循一些命名约定：
  - 使用 `domain:type/material`。当名称是所有模组作者都应采用的通用名称时，使用 `forge` 域。
  - 例如，黄铜锭应注册到 `forge:ingots/brass` 标签下，钴粒应注册到 `forge:nuggets/cobalt` 标签下。

## 在配方和进度中使用标签 {#using-tags-in-recipes-and-advancements}

原版直接支持标签。用法详情见对应的原版 wiki 页面：[配方][recipes]和[进度][advancements]。

[datapack]: ./index.md
[tags]: https://minecraft.wiki/w/Tag#JSON_format
[taglist]: https://minecraft.wiki/w/Tag#List_of_tags
[forgetags]: https://github.com/neoforged/NeoForge/tree/1.20.x/src/generated/resources/data/forge/tags
[recipes]: https://minecraft.wiki/w/Recipe#JSON_format
[advancements]: https://minecraft.wiki/w/Advancement
