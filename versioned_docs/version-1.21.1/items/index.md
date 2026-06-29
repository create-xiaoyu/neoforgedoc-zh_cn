# 物品

和方块一样，物品是 Minecraft 的关键组成部分。方块构成你周围的世界，而物品存在于物品栏中。

## 物品到底是什么？ {#what-even-is-an-item}

在进一步创建物品之前，理解物品到底是什么，以及它与[方块][block]之类的东西有什么区别非常重要。让我们用一个例子说明：

- 在世界中，你遇到一个泥土方块并想挖掘它。这是一个**方块**，因为它被放置在世界中。（实际上，它不是一个方块，而是一个方块状态。更多详细信息请参阅 [Blockstates 文章][blockstates]。）
    - 并非所有方块在破坏时都会掉落自身（例如树叶），更多信息请参阅[战利品表][loottables]文章。
- 一旦你[挖掘了该方块][breaking]，它会被移除（= 被空气方块替换），并掉落泥土。掉落的泥土是一个物品**[实体][entity]**。这意味着和其他实体（猪、僵尸、箭等）一样，它本身可以被水流推动，或被火和熔岩烧毁。
- 一旦你捡起泥土物品实体，它就会成为你物品栏中的一个**物品堆叠**。简单来说，物品堆叠是物品的一个实例，并带有一些额外信息，例如堆叠大小。
- 物品堆叠由其对应的**物品**支持（这正是我们要创建的东西）。物品持有[数据组件][datacomponents]，其中包含所有物品堆叠初始化时使用的默认信息（例如，每把铁剑都有 250 的最大耐久度）；而物品堆叠可以修改这些数据组件，使同一种物品的两个不同堆叠拥有不同信息（例如，一把铁剑还剩 100 次使用，另一把铁剑还剩 200 次使用）。关于哪些事情通过物品完成、哪些事情通过物品堆叠完成，请继续阅读。
    - 物品和物品堆叠之间的关系，大致类似于[方块][block]和[方块状态][blockstates]之间的关系，因为方块状态始终由方块支持。这并不是非常精确的比较（例如物品堆叠不是单例），但它能很好地传达这里的基本概念。

## 创建物品 {#creating-an-item}

现在我们理解了物品是什么，让我们创建一个！

和基础方块一样，对于不需要特殊功能的基础物品（想想木棍、糖等），可以直接使用 `Item` 类。为此，在注册期间，用 `Item.Properties` 参数实例化 `Item`。该 `Item.Properties` 参数可以通过 `Item.Properties#of` 创建，并可以通过调用其方法进行自定义：

- `setId` - 设置物品的资源键。
    - 这**必须**在每个物品上设置；否则会抛出异常。
- `overrideDescription` - 设置物品的翻译键。创建的 `Component` 会存储在 `DataComponents#ITEM_NAME` 中。
- `useBlockDescriptionPrefix` - 便利辅助方法，它用翻译键 `block.<modid>.<registry_name>` 调用 `overrideDescription`。任何 `BlockItem` 都应调用它。
- `requiredFeatures` - 设置此物品所需的特性标志。这主要用于原版在次要版本中的特性锁定系统。除非你要集成一个被原版特性标志锁定的系统，否则不建议使用它。
- `stacksTo` - 设置此物品的最大堆叠大小（通过 `DataComponents#MAX_STACK_SIZE`）。默认为 64。例如末影珍珠或其他只能堆叠到 16 的物品会使用它。
- `durability` - 设置此物品的耐久度（通过 `DataComponents#MAX_DAMAGE`），并将初始损伤设为 0（通过 `DataComponents#DAMAGE`）。默认为 0，表示“无耐久”。例如铁质工具在这里使用 250。注意，设置耐久度会自动把最大堆叠大小锁定为 1。
- `fireResistant` - 使使用此物品的物品实体免疫火和熔岩（通过 `DataComponents#FIRE_RESISTANT`）。各种下界合金物品会使用它。
- `rarity` - 设置此物品的稀有度（通过 `DataComponents#RARITY`）。当前，这只会改变物品颜色。`Rarity` 是一个枚举，包含四个值：`COMMON`（白色，默认）、`UNCOMMON`（黄色）、`RARE`（青色）和 `EPIC`（浅紫色）。请注意，模组可能会添加更多稀有度类型。
- `setNoCombineRepair` - 禁用此物品在砂轮和合成网格中的修复。原版未使用。
- `jukeboxPlayable` - 设置插入唱片机时要播放的数据包 `JukeboxSong` 的资源键。
- `food` - 设置此物品的 [`FoodProperties`][food]（通过 `DataComponents#FOOD`）。

如需示例，或查看 Minecraft 使用的各种值，请参阅 `Items` 类。

### 剩余物与冷却 {#remainders-and-cooldowns}

物品可能拥有一些额外属性，这些属性会在使用时应用，或阻止物品在一段时间内再次使用：

- `craftRemainder` - 设置此物品的合成剩余物。原版将它用于装满的桶，使其在合成后留下空桶。
- `usingConvertsTo` - 设置物品通过 `Item#use`、`IItemExtension#finishUsingItem` 或 `Item#releaseUsing` 完成使用后返回的物品。该 `ItemStack` 存储在 `DataComponents#USE_REMAINDER` 上。
- `useCooldown` - 设置物品再次可用前需要等待的秒数（通过 `DataComponents#USE_COOLDOWN`）。

### 工具和护甲 {#tools-and-armor}

有些物品的行为类似[工具][tools]和[护甲][armor]。它们通过一系列物品属性构造，只有部分使用会委托给关联类：

- `enchantable` - 设置堆叠的最大[附魔][enchantment]值，允许物品被附魔（通过 `DataComponents#ENCHANTABLE`）。
- `repairable` - 设置可用于修复此物品耐久的物品或标签（通过 `DataComponents#REPAIRABLE`）。必须有耐久组件，且不能有 `DataComponents#UNBREAKABLE`。
- `equippable` - 设置该物品可以装备到的槽位（通过 `DataComponents#EQUIPPABLE`）。
- `equippableUnswappable` - 与 `equippable` 相同，但禁用通过使用物品按钮（默认右键）进行快速替换。

更多信息可在它们各自的相关页面找到。

### 更多功能 {#more-functionality}

直接使用 `Item` 只允许非常基础的物品。如果你想添加功能，例如右键交互，则需要一个扩展 `Item` 的自定义类。`Item` 类有许多可重写的方法，可以用于做不同事情；更多信息请参阅 `Item` 和 `IItemExtension` 类。

物品最常见的两个用例是左键点击和右键点击。由于它们比较复杂，并且会触及其他系统，因此会在单独的[交互文章][interactions]中解释。

### `DeferredRegister.Items` {#deferredregisteritems}

所有注册表都使用 `DeferredRegister` 注册其内容，物品也不例外。不过，由于添加新物品是大量模组最基础的功能之一，NeoForge 提供了 `DeferredRegister.Items` 辅助类，它扩展 `DeferredRegister<Item>` 并提供一些特定于物品的辅助方法：

```java
public static final DeferredRegister.Items ITEMS = DeferredRegister.createItems(ExampleMod.MOD_ID);

public static final DeferredItem<Item> EXAMPLE_ITEM = ITEMS.registerItem(
    "example_item",
    Item::new, // properties 会被传入的工厂。
    props -> props // 要使用的 properties 一元运算符。
);
```

在内部，这会通过把 properties 参数应用到提供的物品工厂（通常是构造器）上，简单调用 `ITEMS.register("example_item", registryName -> new Item(new Item.Properties().setId(ResourceKey.create(Registries.ITEM, registryName))))`。id 会设置到 properties 上。

如果你想使用 `Item::new`，可以完全省略工厂并使用 `simple` 方法变体：

```java
public static final DeferredItem<Item> EXAMPLE_ITEM = ITEMS.registerSimpleItem(
    "example_item",
    props -> props // 要使用的 properties 一元运算符。
);
```

这与前一个示例完全相同，只是稍短一些。当然，如果你想使用 `Item` 的子类而不是 `Item` 本身，则必须改用前一个方法。

这两个方法也都有省略 `new Item.Properties()` 参数的重载：

```java
public static final DeferredItem<Item> EXAMPLE_ITEM = ITEMS.registerItem("example_item", Item::new);

// 也省略 Item::new 参数的变体
public static final DeferredItem<Item> EXAMPLE_ITEM = ITEMS.registerSimpleItem("example_item");
```

最后，还有用于方块物品的快捷方式。除了 `setId` 之外，它们还会调用 `useBlockDescriptionPrefix`，把翻译键设置为方块使用的翻译键：

```java
public static final DeferredItem<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(
    "example_block",
    ExampleBlocksClass.EXAMPLE_BLOCK,
    props -> props
);

// 省略 properties 参数的变体：
public static final DeferredItem<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(
    "example_block",
    ExampleBlocksClass.EXAMPLE_BLOCK
);

// 省略 name 参数，改用方块注册名的变体：
public static final DeferredItem<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(
    // 必须是 `Holder<Block>` 的实例
    // DeferredBlock<T> 也可用
    ExampleBlocksClass.EXAMPLE_BLOCK,
    props -> props
);

// 同时省略 name 和 properties 的变体：
public static final DeferredItem<BlockItem> EXAMPLE_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(
    // 必须是 `Holder<Block>` 的实例
    // DeferredBlock<T> 也可用
    ExampleBlocksClass.EXAMPLE_BLOCK
);
```

:::note
如果你把已注册方块保存在单独的类中，应在物品类之前加载方块类。
:::

### 资源 {#resources}

如果你注册物品并获得该物品（通过 `/give` 或[创造模式标签页][creativetabs]），会发现它缺少合适的模型和纹理。这是因为纹理和模型由 Minecraft 的资源系统处理。

对于每个物品，你都需要为以下内容添加或[生成][datagen] JSON 文件：

- 带有关联[纹理][texture]的[客户端物品][citems]
- [翻译][i18n]
- [配方][recipes]（可选）
- 一些物品[标签][tags]（可选）

对于以上所有内容，也请参考类似原版方块的文件和数据生成器。

## `ItemStack` {#itemstacks}

和方块与方块状态一样，大多数你预期会使用 `Item` 的地方，实际上会改用 `ItemStack`。`ItemStack` 表示容器（例如物品栏）中一个或多个物品的堆叠。同样类似方块和方块状态，方法应由 `Item` 重写并在 `ItemStack` 上调用，`Item` 中许多方法也会传入一个 `ItemStack` 实例。

`ItemStack` 由三个主要部分组成：

- 它表示的 `Item`，可通过 `ItemStack#getItem` 获取，或通过 `getItemHolder` 获取 `Holder<Item>`。
- 堆叠大小，通常介于 1 和 64 之间，可通过 `getCount` 获取，并可通过 `setCount` 或 `shrink` 更改。
- [数据组件][datacomponents]映射，存储堆叠特定的数据。可通过 `getComponents` 获取。组件值通常通过 `has`、`get`、`set`、`update` 和 `remove` 访问和修改。

要创建新的 `ItemStack`，调用 `new ItemStack(Item)` 并传入底层物品。默认情况下，这会使用数量 1 且没有 NBT 数据；如果需要，也有接受数量和 NBT 数据的构造器重载。注意，在组件绑定之前/关卡存在之前，`ItemStack` 不能存在。在那之前，你应使用下文详述的 `ItemStackTemplate`。

`ItemStack` 是可变对象（见下文），不过有时必须把它们视为不可变对象。如果你需要修改一个应被视为不可变的 `ItemStack`，可以用 `#copy` 克隆该堆叠，或在需要特定堆叠大小时使用 `#copyWithCount`。

如果你想表示某个堆叠没有物品，请使用 `ItemStack.EMPTY`。如果你想检查 `ItemStack` 是否为空，请调用 `#isEmpty`。

### `ItemStack` 的可变性 {#mutability-of-itemstacks}

`ItemStack` 是可变对象。这意味着如果你调用例如 `#setCount` 或任何数据组件映射方法，`ItemStack` 本身会被修改。原版广泛使用 `ItemStack` 的可变性，多个方法也依赖它。例如，`#split` 会从调用它的堆叠中分离给定数量，同时修改调用者并返回一个新的 `ItemStack`。

不过，在同时处理多个 `ItemStack` 时，这有时会导致问题。最常见的情况是处理物品栏槽位，因为你必须同时考虑光标当前选中的 `ItemStack`，以及你正在尝试插入/提取的 `ItemStack`。

:::tip
拿不准时，为稳妥起见，最好对堆叠执行 `#copy`。
:::

## `ItemStackTemplate` {#itemstacktemplates}

`ItemStackTemplate` 是 `ItemStack` 的不可变形式，通常表示不可变上下文中的堆叠，例如配方。模板包含构成 `ItemStack` 的基本元素：持有的 `Holder<Item>`、堆叠大小，以及物品拥有的[数据组件][datacomponents]，后者以 patch 形式存储。

要创建新的 `ItemStackTemplate`，调用某个 `new ItemStackTemplate(...)` 方法，传入 `Item` 和任何其他所需元素。随后，当需要堆叠时，可以通过 `ItemStackTemplate#create` 创建 `ItemStack`。

### JSON 表示 {#json-representation}

在许多情况下，例如[配方][recipes]，`ItemStackTemplate` 需要表示为 JSON 对象。物品堆叠模板的 JSON 表示如下：

```json5
{
    // 物品 ID。必需。
    "id": "minecraft:dirt",
    // 物品堆叠数量 [1, 99]。可选，默认为 1。
    "count": 4,
    // 数据组件映射。可选，默认为空映射。
    "components": {
        "minecraft:enchantment_glint_override": true
    }
}
```

## `ItemInstance`

`ItemInstance` 是 `ItemStack` 和 `ItemStackTemplate` 实现的超接口。通常，`ItemStack` 和 `ItemStackTemplate` 会在彼此隔离的上下文中使用。不过，当堆叠和模板可以互换使用时（例如堆叠/模板中的物品数量），会提供 `ItemInstance` 超接口，而不是某个具体类型。

`ItemInstance` 提供一些通用方法，用于检查 `Item`（`#is`）、堆叠大小（`count`），以及通过 `DataComponentGetter` 读取数据组件。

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
        event.accept(MyItemsClass.MY_ITEM.get());
        // 接受 ItemLike。这里假设 MY_BLOCK 有对应物品。
        event.accept(MyBlocksClass.MY_BLOCK.get());
    }
}
```

该事件还提供一些额外信息，例如用 `getFlags` 获取已启用特性标志列表，或用 `hasPermissions` 检查玩家是否有权限查看操作员物品标签页。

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
        output.accept(MyItemsClass.MY_ITEM.get());
        // 接受 ItemLike。这里假设 MY_BLOCK 有对应物品。
        output.accept(MyBlocksClass.MY_BLOCK.get());
    })
    .build()
);
```

## `ItemLike` {#itemlike}

`ItemLike` 是原版中由 `Item` 和 [`Block`][block] 实现的接口。它定义了 `#asItem` 方法，该方法返回对象实际内容的物品表示：`Item` 只返回自身，而 `Block` 会在可用时返回其关联的 `BlockItem`，否则返回 `Blocks.AIR`。`ItemLike` 用于各种“不关心物品来源”的上下文，例如许多[数据生成器][datagen]。

也可以在你的自定义对象上实现 `ItemLike`。只需重写 `#asItem`，就可以了。

[armor]: pathname:///docs/items/armor
[block]: ../blocks/index.md
[blockstates]: ../blocks/states.md
[breaking]: ../blocks/index.md#breaking-a-block
[citems]: pathname:///docs/resources/client/models/items
[creativetabs]: #creative-tabs
[datacomponents]: datacomponents.md
[datagen]: ../resources/index.md#data-generation
[enchantment]: ../resources/server/enchantments/index.md#enchantment-costs-and-levels
[entity]: pathname:///docs/entities
[food]: pathname:///docs/items/consumables#food
[hunger]: https://minecraft.wiki/w/Hunger#Mechanics
[interactions]: pathname:///docs/items/interactions
[loottables]: ../resources/server/loottables/index.md
[modbus]: ../concepts/events.md#event-buses
[recipes]: ../resources/server/recipes/index.md
[registering]: ../concepts/registries.md#methods-for-registering
[sides]: ../concepts/sides.md
[tools]: tools.md
[i18n]: ../resources/client/i18n.md
[texture]: ../resources/client/textures.md
[tags]: ../resources/server/tags.md
