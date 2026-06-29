# 原料 {#ingredients}

`Ingredient` 用于在[配方][recipes]中检查给定 [`ItemStack`][itemstack] 是否是该配方的有效输入。为此，`Ingredient` 实现了 `Predicate<ItemStack>`，可以调用 `#test` 来确认给定的 `ItemStack` 是否匹配该原料。

遗憾的是，`Ingredient` 的许多内部实现相当混乱。NeoForge 会尽可能绕开 `Ingredient` 类，转而为自定义原料引入 `ICustomIngredient` 接口。这并不是常规 `Ingredient` 的直接替代品，但我们可以分别使用 `ICustomIngredient#toVanilla` 和 `Ingredient#getCustomIngredient` 在二者之间转换。

## 内置原料类型 {#built-in-ingredient-types}

获取原料最简单的方式是使用 `Ingredient#of` 辅助方法。存在若干变体：

- `Ingredient.of()` 返回一个空原料。
- `Ingredient.of(Blocks.IRON_BLOCK, Items.GOLD_BLOCK)` 返回一个接受铁块或金块的原料。参数是 [`ItemLike`][itemlike] 的可变参数，这意味着可以使用任意数量的方块和物品。
- `Ingredient.of(Stream.of(Items.DIAMOND_SWORD))` 返回一个接受某个物品的原料。它类似上一个方法，但接收 `Stream<ItemLike>`，用于你恰好拿到这种流的情况。
- `Ingredient.of(BuiltInRegistries.ITEM.getOrThrow(ItemTags.WOODEN_SLABS))` 返回一个接受指定[标签][tag]中任意物品的原料，例如任意木台阶。

另外，NeoForge 添加了一些额外原料：

- `new BlockTagIngredient(BlockTags.CONVERTABLE_TO_MUD)` 返回一个类似于 `Ingredient.of()` 标签变体的原料，但使用的是方块标签。如果你想使用物品标签，但只有可用的方块标签（例如 `minecraft:convertable_to_mud`），则应使用它。
- `CustomDisplayIngredient.of(Ingredient.of(Items.DIRT), SlotDisplay.Empty.INSTANCE)` 返回一个带有自定义 [`SlotDisplay`][slotdisplay] 的原料；你提供的显示用于决定该槽位在客户端渲染时如何被消费。
- `CompoundIngredient.of(Ingredient.of(Items.DIRT))` 返回一个带有子原料的原料，子原料通过构造函数传入（可变参数）。如果任一子原料匹配，则该原料匹配。
- `DataComponentIngredient.of(true, new ItemStack(Items.DIAMOND_SWORD))` 返回一个除物品之外还会匹配数据组件的原料。布尔参数表示严格匹配（true）或部分匹配（false）。严格匹配意味着数据组件必须完全一致；部分匹配意味着指定的数据组件必须匹配，但也允许存在其他数据组件。还存在额外的 `#of` 重载，允许指定多个 `Item` 或提供其他选项。
- `DifferenceIngredient.of(Ingredient.of(BuiltInRegistries.ITEM.getOrThrow(ItemTags.PLANKS)), Ingredient.of(BuiltInRegistries.ITEM.getOrThrow(ItemTags.NON_FLAMMABLE_WOOD)))` 返回一个匹配第一个原料中所有内容，但排除同样匹配第二个原料内容的原料。给出的示例只匹配可燃的木板（即除绯红木板、诡异木板和模组添加的下界木木板之外的所有木板）。
- `IntersectionIngredient.of(Ingredient.of(BuiltInRegistries.ITEM.getOrThrow(ItemTags.PLANKS)), Ingredient.of(BuiltInRegistries.ITEM.getOrThrow(ItemTags.NON_FLAMMABLE_WOOD)))` 返回一个匹配同时匹配两个子原料内容的原料。给出的示例只匹配不可燃的木板（即绯红木板、诡异木板和模组添加的下界木木板）。

:::note
如果你在数据生成中使用会接收标签实例 `HolderSet` 的原料（即调用 `Registry#getOrThrow` 的那些），则该 `HolderSet` 应通过 `HolderLookup.Provider` 获取：使用 `HolderLookup.Provider#lookupOrThrow` 获取物品注册表，再使用带 `TagKey` 的 `HolderGetter#getOrThrow` 获取 holder set。
:::

请记住，NeoForge 提供的原料类型都是 `ICustomIngredient`，必须先调用 `#toVanilla` 才能在原版上下文中使用它们，正如本文开头所述。

## 自定义原料类型 {#custom-ingredient-types}

模组作者可以通过 `ICustomIngredient` 系统添加自己的自定义原料类型。为了举例，我们来制作一个附魔物品原料，它接受一个物品标签，以及从附魔到最低等级的映射：

```java
public class MinEnchantedIngredient implements ICustomIngredient {
    private final TagKey<Item> tag;
    private final Map<Holder<Enchantment>, Integer> enchantments;
    // 用于序列化该原料的 codec。
    public static final MapCodec<MinEnchantedIngredient> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
            TagKey.codec(Registries.ITEM).fieldOf("tag").forGetter(e -> e.tag),
            Codec.unboundedMap(Enchantment.CODEC, Codec.INT)
                    .optionalFieldOf("enchantments", Map.of())
                    .forGetter(e -> e.enchantments)
    ).apply(inst, MinEnchantedIngredient::new));
    // 从常规 codec 创建 stream codec。在某些情况下，从零定义新的 stream codec 可能更合适。
    public static final StreamCodec<RegistryFriendlyByteBuf, MinEnchantedIngredient> STREAM_CODEC =
            ByteBufCodecs.fromCodecWithRegistries(CODEC.codec());

    // 允许传入预先存在的附魔到等级映射。
    public MinEnchantedIngredient(TagKey<Item> tag, Map<Holder<Enchantment>, Integer> enchantments) {
        this.tag = tag;
        this.enchantments = enchantments;
    }

    // 检查传入的 ItemStack 是否匹配我们的原料：
    // 验证物品位于标签中，并测试所有必需附魔是否存在且至少达到所需等级。
    @Override
    public boolean test(ItemStack stack) {
        return stack.is(tag) && enchantments.keySet()
                .stream()
                .allMatch(ench -> EnchantmentHelper.getEnchantmentsForCrafting(stack).getLevel(ench) >= enchantments.get(ench));
    }

    // 决定此原料是否执行 NBT 或数据组件匹配（false）或不执行（true）。
    // 也决定同步时是否使用 stream codec，后面会进一步说明。
    // 我们会查询物品堆上的附魔，因此我们的原料不是 simple。
    @Override
    public boolean isSimple() {
        return false;
    }

    // 返回匹配此原料的物品流。主要用于显示目的。
    // 这里有几个值得遵循的良好实践：
    // - 始终至少包含一个物品，以避免被意外识别为空。
    // - 每个接受的 Item 至少包含一次。
    // - 如果 #isSimple 为 true，这里应精确并包含所有匹配物品。
    //   如果不是，则应尽可能准确，但不必极其精确。
    // 在我们的例子中，我们使用标签中的所有物品。
    @Override
    public Stream<Holder<Item>> items() {
        return BuiltInRegistries.ITEM.getOrThrow(tag).stream();
    }
}
```

自定义原料是一个[注册表][registry]，因此必须注册我们的原料。我们使用 NeoForge 提供的 `IngredientType` 类来完成，它基本上是 [`MapCodec`][codec] 和可选 [`StreamCodec`][streamcodec] 的包装器。

```java
public static final DeferredRegister<IngredientType<?>> INGREDIENT_TYPES =
        DeferredRegister.create(NeoForgeRegistries.Keys.INGREDIENT_TYPE, ExampleMod.MOD_ID);

public static final Supplier<IngredientType<MinEnchantedIngredient>> MIN_ENCHANTED =
        INGREDIENT_TYPES.register("min_enchanted",
                // stream codec 参数是可选的；如果未指定 stream codec，
                // 会使用 ByteBufCodecs#fromCodec 或 #fromCodecWithRegistries 从 codec 创建。
                () -> new IngredientType<>(MinEnchantedIngredient.CODEC, MinEnchantedIngredient.STREAM_CODEC));
```

完成后，我们还需要在原料类中重写 `#getType`：

```java
public class MinEnchantedIngredient implements ICustomIngredient {
    // 这里还有其他内容

    @Override    
    public IngredientType<?> getType() {
        return MIN_ENCHANTED.get();
    }
}
```

这样就完成了！我们的原料类型已经可以使用了。

## JSON 表示 {#json-representation}

由于原版原料相当受限，而 NeoForge 又为它们引入了一个全新的注册表，因此也值得看看内置原料和我们自己的原料在 JSON 中是什么样子。

如果原料是对象并指定了 `neoforge:ingredient_type`，通常就认为它不是原版原料。例如：

```json5
{
    "neoforge:ingredient_type": "neoforge:block_tag",
    "tag": "minecraft:convertable_to_mud"
}
```

或者另一个使用我们自己原料的示例：

```json5
{
    "neoforge:ingredient_type": "examplemod:min_enchanted",
    "tag": "c:swords",
    "enchantments": {
        "minecraft:sharpness": 4
    }
}
```

如果原料是字符串，也就是说未指定 `neoforge:ingredient_type`，那么它就是原版原料。原版原料是表示物品的字符串，或以 `#` 为前缀时表示标签的字符串。

原版物品原料示例：

```json5
"minecraft:dirt"
```

原版标签原料示例：

```json5
"#c:ingots"
```

[codec]: ../../../datastorage/codecs.md
[itemlike]: ../../../items/index.md#itemlike
[itemstack]: ../../../items/index.md#itemstacks
[recipes]: index.md
[registry]: ../../../concepts/registries.md
[slotdisplay]: index.md#slot-displays
[streamcodec]: ../../../networking/streamcodecs.md
[tag]: ../tags.md
