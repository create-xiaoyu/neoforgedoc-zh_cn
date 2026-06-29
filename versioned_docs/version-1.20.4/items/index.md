# 物品 {#items}

和方块一样，物品是 Minecraft 的关键组成部分。方块构成你周围的世界，而物品存在于物品栏中。

## 物品到底是什么？ {#what-even-is-an-item}

在进一步创建物品之前，理解物品到底是什么，以及它与[方块][block]之类的东西有什么区别非常重要。让我们用一个例子说明：

- 在世界中，你遇到一个泥土方块并想挖掘它。这是一个**方块**，因为它被放置在世界中。（实际上，它不是一个方块，而是一个方块状态。更多详细信息请参阅 [Blockstates 文章][blockstates]。）
  - 并非所有方块在破坏时都会掉落自身（例如树叶），更多信息请参阅[战利品表][loottables]文章。
- 一旦你[挖掘了该方块][breaking]，它会被移除（= 被空气方块替换），并掉落泥土。掉落的泥土是一个物品**实体**。这意味着和其他实体（猪、僵尸、箭等）一样，它本身可以被水流推动，或被火和熔岩烧毁。
- 一旦你捡起泥土物品实体，它就会成为你物品栏中的一个**物品堆叠**。简单来说，物品堆叠是物品的一个实例，并带有一些额外信息，例如堆叠大小。
- 物品堆叠由其对应的**物品**支持（这正是我们要创建的东西）。物品持有所有物品共有的信息（例如，每把铁剑都有 250 的最大耐久度），而物品堆叠持有两个相似物品之间可以不同的信息（例如，一把铁剑还剩 100 次使用，另一把铁剑还剩 200 次使用）。关于哪些事情通过物品完成、哪些事情通过物品堆叠完成，请继续阅读。
  - 物品和物品堆叠之间的关系，大致类似于[方块][block]和[方块状态][blockstates]之间的关系，因为方块状态始终由方块支持。这并不是非常精确的比较（例如物品堆叠不是单例），但它能很好地传达这里的基本概念。

## 创建物品 {#creating-an-item}

现在我们理解了物品是什么，让我们创建一个！

和基础方块一样，对于不需要特殊功能的基础物品（想想木棍、糖等），可以直接使用 `Item` 类。为此，在注册期间，用 `Item.Properties` 参数实例化 `Item`。该 `Item.Properties` 参数可以通过 `Item.Properties#of` 创建，并可以通过调用其方法进行自定义：

- `stacksTo` - 设置此物品的最大堆叠大小。默认为 64。例如末影珍珠或其他只能堆叠到 16 的物品会使用它。
- `durability` - 设置此物品的耐久度。默认为 0，表示“无耐久”。例如铁质工具在这里使用 250。注意，设置耐久度会自动把堆叠大小锁定为 1。
- `craftRemainder` - 设置此物品的合成剩余物。原版将它用于装满的桶，使其在合成后留下空桶。
- `fireResistant` - 使使用此物品的物品实体免疫火和熔岩。各种下界合金物品会使用它。
- `setNoRepair` - 禁用此物品在铁砧和合成网格中的修复。原版未使用。
- `rarity` - 设置此物品的稀有度。当前，这只会改变物品颜色。`Rarity` 是一个枚举，包含四个值：`COMMON`（白色，默认）、`UNCOMMON`（黄色）、`RARE`（青色）和 `EPIC`（浅紫色）。请注意，模组可能会添加更多稀有度类型。
- `requiredFeatures` - 设置此物品所需的特性标志。这主要用于原版在次要版本中的特性锁定系统。除非你要集成一个被原版特性标志锁定的系统，否则不建议使用它。
- `food` - 设置此物品的 [`FoodProperties`][food]。

如需示例，或查看 Minecraft 使用的各种值，请参阅 `Items` 类。

### 食物 {#food}

`Item` 类为食物物品提供默认功能，这意味着你不需要为此编写单独的类。要让物品可以食用，只需要通过 `Item.Properties` 中的 `food` 方法设置 `FoodProperties`。

`FoodProperties` 使用 `FoodProperties.Builder` 创建。随后可以在其上设置各种属性：

- `nutrition` - 可能是最直观的部分。设置恢复多少饥饿值。以半格饥饿值计数，例如 Minecraft 的牛排会恢复 8 点饥饿值。
- `saturationMod` - 计算食用该食物时恢复的[饱和度][hunger]所用的饱和度修饰符。计算公式为 `min(2 * nutrition * saturationMod, playerNutrition)`，这意味着使用 `0.5` 会让有效饱和度值与营养值相同。
- `meat` - 该物品是否应被视为肉类。例如用于判断是否可以用该食物治疗狗。
- `alwaysEat` - 该物品是否总是可以食用，即使饥饿条已满。默认为 `false`；金苹果以及其他不仅仅填饱饥饿条、还提供额外加成的物品会使用 `true`。
- `fast` - 是否为该食物启用快速食用。默认为 `false`；原版中的干海带为 `true`。
- `effect` - 添加食用此物品时要应用的 [`MobEffectInstance`][mobeffectinstance]。第二个参数表示效果被应用的概率；例如，腐肉在食用时有 80% 的概率（= 0.8）施加饥饿效果。此方法有两个变体；你应使用接收 supplier 的那个（另一个会直接接收药水效果实例，并因类加载问题被 NeoForge 弃用）。
- `build` - 设置完所有想设置的内容后，调用 `build` 获得可继续使用的 `FoodProperties` 对象。

如需示例，或查看 Minecraft 使用的各种值，请参阅 `Foods` 类。

要获取某个物品的 `FoodProperties`，调用 `Item#getFoodProperties(ItemStack, LivingEntity)`。由于并非所有物品都可食用，该方法可能返回 null。要判断一个物品是否可食用，请调用 `Item#isEdible()`，或对 `getFoodProperties` 调用结果进行 null 检查。

### 更多功能 {#more-functionality}

直接使用 `Item` 只允许非常基础的物品。如果你想添加功能，例如右键交互，则需要一个扩展 `Item` 的自定义类。`Item` 类有许多可重写的方法，可以用于做不同事情；更多信息请参阅 `Item` 和 `IItemExtension` 类。

物品最常见的两个用例是左键点击和右键点击。左键点击请参阅[破坏方块][breaking]和攻击实体（WIP）。右键点击请参阅[交互管线][interactionpipeline]。

### `DeferredRegister.Items` {#deferredregisteritems}

所有注册表都使用 `DeferredRegister` 注册其内容，物品也不例外。不过，由于添加新物品是大量模组最基础的功能之一，NeoForge 提供了 `DeferredRegister.Items` 辅助类，它扩展 `DeferredRegister<Item>` 并提供一些特定于物品的辅助方法：

```java
public static final DeferredRegister.Items ITEMS = DeferredRegister.createItems(ExampleMod.MOD_ID);

public static final Supplier<Item> EXAMPLE_ITEM = ITEMS.registerItem(
        "example_item",
        Item::new, // properties 会被传入的工厂。
        new Item.Properties() // 要使用的 properties。
);
```

在内部，这会通过把 properties 参数应用到提供的物品工厂（通常是构造器）上，简单调用 `ITEMS.register("example_item", () -> new Item(new Item.Properties()))`。

如果你想使用 `Item::new`，可以完全省略工厂并使用 `simple` 方法变体：

```java
public static final Supplier<Item> EXAMPLE_ITEM = ITEMS.registerSimpleItem(
        "example_item",
        new Item.Properties() // 要使用的 properties。
);
```

这与前一个示例完全相同，只是稍短一些。当然，如果你想使用 `Item` 的子类而不是 `Item` 本身，则必须改用前一个方法。

这两个方法也都有省略 `new Item.Properties()` 参数的重载：

```java
public static final Supplier<Item> EXAMPLE_ITEM = ITEMS.registerItem("example_item", Item::new);
// 也省略 Item::new 参数的变体
public static final Supplier<Item> EXAMPLE_ITEM = ITEMS.registerSimpleItem("example_item");
```

最后，还有用于方块物品的快捷方式：

```java
public static final Supplier<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem("example_block", ExampleBlocksClass.EXAMPLE_BLOCK, new Item.Properties());
// 省略 properties 参数的变体：
public static final Supplier<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem("example_block", ExampleBlocksClass.EXAMPLE_BLOCK);
// 省略 name 参数，改用方块注册名的变体：
public static final Supplier<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(ExampleBlocksClass.EXAMPLE_BLOCK, new Item.Properties());
// 同时省略 name 和 properties 的变体：
public static final Supplier<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(ExampleBlocksClass.EXAMPLE_BLOCK);
```

:::note
如果你把已注册方块保存在单独的类中，应在物品类之前加载方块类。
:::

### 资源 {#resources}

如果你注册物品并获得该物品（通过 `/give` 或[创造模式标签页][creativetabs]），会发现它缺少合适的模型和纹理。这是因为纹理和模型由 Minecraft 的资源系统处理。

要为物品应用简单纹理，你必须添加一个物品模型 JSON 和一个纹理 PNG。更多信息请参阅[资源][resources]章节。

## `ItemStack` {#itemstacks}

和方块与方块状态一样，大多数你预期会使用 `Item` 的地方，实际上会改用 `ItemStack`。`ItemStack` 表示容器（例如物品栏）中一个或多个物品的堆叠。同样类似方块和方块状态，方法应由 `Item` 重写并在 `ItemStack` 上调用，`Item` 中许多方法也会传入一个 `ItemStack` 实例。

`ItemStack` 由三个主要部分组成：

- 它表示的 `Item`，可通过 `itemstack.getItem()` 获取。
- 堆叠大小，通常介于 1 和 64 之间，可通过 `itemstack.getCount()` 获取，并可通过 `itemstack.setCount(int)` 或 `itemstack.shrink(int)` 更改。
- 额外的 [NBT][nbt] 数据，堆叠特定的数据存储在这里。可通过 `itemstack.getTag()` 获取，或通过 `itemstack.getOrCreateTag()` 获取并在尚无标签时创建。还有许多其他 NBT 相关方法，其中最重要的是 `hasTag()` 和 `setTag()`。
  - 值得注意的是，带有空 NBT 的 `ItemStack` 与完全没有 NBT 的 `ItemStack` 并不相同。这意味着尽管二者在功能上等价，它们也不会堆叠。

要创建新的 `ItemStack`，调用 `new ItemStack(Item)` 并传入底层物品。默认情况下，这会使用数量 1 且没有 NBT 数据；如果需要，也有接受数量和 NBT 数据的构造器重载。

`ItemStack` 是可变对象（见下文），不过有时必须把它们视为不可变对象。如果你需要修改一个应被视为不可变的 `ItemStack`，可以用 `itemstack.copy()` 克隆该堆叠。

如果你想表示某个堆叠没有物品，请使用 `ItemStack.EMPTY`。如果你想检查 `ItemStack` 是否为空，请调用 `itemstack.isEmpty()`。

### `ItemStack` 的可变性 {#mutability-of-itemstacks}

`ItemStack` 是可变对象。这意味着如果你调用例如 `setCount`、`setTag` 或 `getOrCreateTag`，`ItemStack` 本身会被修改。原版广泛使用 `ItemStack` 的可变性，多个方法也依赖它。例如，`itemstack.split(int)` 会从调用它的堆叠中分离给定数量，同时修改调用者并返回一个新的 `ItemStack`。

不过，在同时处理多个 `ItemStack` 时，这有时会导致问题。最常见的情况是处理物品栏槽位，因为你必须同时考虑光标当前选中的 `ItemStack`，以及你正在尝试插入/提取的 `ItemStack`。

:::tip
拿不准时，为稳妥起见，最好对堆叠执行 `#copy()`。
:::

## 创造模式标签页 {#creative-tabs}

默认情况下，你的物品只能通过 `/give` 获得，不会出现在创造模式物品栏中。让我们改变这一点！

把物品加入创造模式菜单的方式取决于你想把它添加到哪个标签页。

### 现有创造模式标签页 {#existing-creative-tabs}

:::note
此方法用于把你的物品添加到 Minecraft 的标签页，或其他模组的标签页。要把物品添加到你自己的标签页，请见下文。
:::

可以通过 `BuildCreativeModeTabContentsEvent` 将物品添加到现有 `CreativeModeTab`。该事件在[模组事件总线][modbus]上触发，且只在[逻辑客户端][sides]。通过调用 `event#accept` 添加物品。

```java
//MyItemsClass.MY_ITEM 是 Supplier<? extends Item>，MyBlocksClass.MY_BLOCK 是 Supplier<? extends Block>
@SubscribeEvent // 在模组事件总线上
public static void buildContents(BuildCreativeModeTabContentsEvent event) {
    // 这是我们想添加到的标签页吗？
    if (event.getTabKey() == CreativeModeTabs.INGREDIENTS) {
        event.accept(MyItemsClass.MY_ITEM);
        // 接受 ItemLike。这里假设 MY_BLOCK 有对应物品。
        event.accept(MyBlocksClass.MY_BLOCK);
    }
}
```

该事件还提供一些额外信息，例如用 `getFlags()` 获取已启用特性标志列表，或用 `hasPermissions()` 检查玩家是否有权限查看操作员物品标签页。

### 自定义创造模式标签页 {#custom-creative-tabs}

`CreativeModeTab` 是一个注册表，这意味着自定义 `CreativeModeTab` 必须被[注册][registering]。创建创造模式标签页使用构建器系统，构建器可通过 `CreativeModeTab#builder` 获取。构建器提供设置标题、图标、默认物品以及许多其他属性的选项。此外，NeoForge 提供了额外方法来自定义标签页的图片、标签和槽位颜色、标签页排序位置等。

```java
//CREATIVE_MODE_TABS 是 DeferredRegister<CreativeModeTab>
public static final Supplier<CreativeModeTab> EXAMPLE_TAB = CREATIVE_MODE_TABS.register("example", () -> CreativeModeTab.builder()
    //设置标签页标题。别忘了添加翻译！
    .title(Component.translatable("itemGroup." + MOD_ID + ".example"))
    //设置标签页图标。
    .icon(() -> new ItemStack(MyItemsClass.EXAMPLE_ITEM.get()))
    //把你的物品添加到标签页。
    .displayItems((params, output) -> {
        output.accept(MyItemsClass.MY_ITEM);
        // 接受 ItemLike。这里假设 MY_BLOCK 有对应物品。
        output.accept(MyBlocksClass.MY_BLOCK);
    })
    .build()
);
```

[block]: ../blocks/index.md
[blockstates]: ../blocks/states.md
[breaking]: ../blocks/index.md#breaking-a-block
[creativetabs]: #creative-tabs
[food]: #food
[hunger]: https://minecraft.wiki/w/Hunger#Mechanics
[interactionpipeline]: interactionpipeline.md
[loottables]: ../resources/server/loottables.md
[mobeffectinstance]: mobeffects.md#mobeffectinstances
[modbus]: ../concepts/events.md#event-buses
[nbt]: ../datastorage/nbt.md
[registering]: ../concepts/registries.md#methods-for-registering
[resources]: ../resources/index.md#assets
[sides]: ../concepts/sides.md
