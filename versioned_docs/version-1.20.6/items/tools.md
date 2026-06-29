# 工具与护甲 {#tools--armor}

工具是主要用途为破坏[方块][block]的[物品][item]。许多模组会添加新的工具套装（例如铜工具）或新的工具类型（例如锤子）。

## 自定义工具套装 {#custom-tool-sets}

一个工具套装通常由五个物品组成：镐、斧、锹、锄和剑。（剑在传统意义上不算工具，但为了统一性也包含在这里。）所有这些物品都有对应的类：`PickaxeItem`、`AxeItem`、`ShovelItem`、`HoeItem` 和 `SwordItem`。工具的类层级如下：

```text
Item
- TieredItem
  - DiggerItem
    - AxeItem
    - HoeItem
    - PickaxeItem
    - ShovelItem
  - SwordItem
```

`TieredItem` 是一个包含针对特定 `Tier`（见下文）物品的辅助逻辑的类。`DiggerItem` 包含为破坏方块而设计的物品所用的辅助逻辑。注意，其他通常被认为是工具的物品（例如剪刀）不包含在这个层级中。它们会直接扩展 `Item`，并自己持有破坏逻辑。

要创建一组标准工具，必须先定义一个 `Tier`。参考值可以查看 Minecraft 的 `Tiers` 枚举。此示例使用铜工具；你可以在这里使用自己的材料，并按需调整这些值。

```java
// 我们把铜放在石和铁之间。
public static final Tier COPPER_TIER = new SimpleTier(
        // 决定该工具不能破坏哪些方块的标签。更多信息见下文。
        MyBlockTags.INCORRECT_FOR_COPPER_TOOL,
        // 决定该工具的等级。由于这是 int，无法很好地把工具放在石和铁之间。
        // NeoForge 引入 TierSortingRegistry 来解决这个问题，更多信息见下文。这里使用一个尽力而为的近似值。
        // 石是 1，铁是 2。
        1,
        // 决定该 tier 的耐久。
        // 石是 131，铁是 250。
        200,
        // 决定该 tier 的挖掘速度。剑不会使用它。
        // 石使用 4，铁使用 6。
        5f,
        // 决定攻击伤害加成。不同工具会以不同方式使用它。例如，剑造成 (getAttackDamageBonus() + 4) 点伤害。
        // 石使用 1，铁使用 2，分别对应剑的 5 和 6 点攻击伤害；我们的剑现在造成 5.5 点伤害。
        1.5f,
        // 决定该 tier 的附魔能力。这表示该工具上的附魔会有多好。
        // 金使用 22，我们把铜稍微放低一点。
        20,
        // 决定该 tier 的修复材料。使用 supplier 进行惰性初始化。
        () -> Ingredient.of(Tags.Items.INGOTS_COPPER)
);
```

现在有了 `Tier`，我们可以用它注册工具。所有工具构造器都有相同的四个参数。

```java
//ITEMS 是 DeferredRegister<Item>
public static final Supplier<SwordItem> COPPER_SWORD = ITEMS.register("copper_sword", () -> new SwordItem(
        // 要使用的 tier。
        COPPER_TIER,
        // 物品属性。这里不需要设置耐久，因为 TieredItem 会替我们处理。
        new Item.Properties().attributes(
            // 每个 DiggerItem 的类或子类中都有 `createAttributes` 方法
            SwordItem.createAttributes(
                // 要使用的 tier。
                COPPER_TIER,
                // 特定类型的攻击伤害加成。剑为 3，锹为 1.5，镐为 1，斧和锄各不相同。
                3,
                // 特定类型的攻击速度修饰符。玩家默认攻击速度为 4，因此为了达到想要的
                // 1.6f，我们使用 -2.4f。剑为 -2.4f，锹为 -3f，镐为 -2.8f，斧和锄各不相同。
                -2.4f,
            )
        )
));
public static final Supplier<AxeItem> COPPER_AXE = ITEMS.register("copper_axe", () -> new AxeItem(...));
public static final Supplier<PickaxeItem> COPPER_PICKAXE = ITEMS.register("copper_pickaxe", () -> new PickaxeItem(...));
public static final Supplier<ShovelItem> COPPER_SHOVEL = ITEMS.register("copper_shovel", () -> new ShovelItem(...));
public static final Supplier<HoeItem> COPPER_HOE = ITEMS.register("copper_hoe", () -> new HoeItem(...));
```

### 标签 {#tags}

创建 `Tier` 时，会为其分配一个方块[标签][tags]，其中包含用此工具破坏时不会掉落任何东西的方块。例如，`minecraft:incorrect_for_stone_tool` 标签包含钻石矿石等方块，`minecraft:incorrect_for_iron_tool` 标签包含黑曜石和远古残骸等方块。为了更容易把方块分配到它们不正确的挖掘等级中，也存在一个表示需要该工具才能挖掘的方块标签。例如，`minecraft:needs_iron_tool` 标签包含钻石矿石等方块，`minecraft:needs_diamond_tool` 标签包含黑曜石和远古残骸等方块。

如果你觉得可以，可以为你的工具复用某个 incorrect 标签。例如，如果我们希望铜工具只是更耐用的石制工具，就可以传入 `BlockTags#INCORRECT_FOR_STONE_TOOL`。

或者，我们也可以像这样创建自己的标签：

```java
// 该标签允许我们把这些方块添加到无法挖掘它们的 incorrect 标签中
public static final TagKey<Block> NEEDS_COPPER_TOOL = TagKey.create(BuiltInRegistries.BLOCK.key(), new ResourceLocation(MOD_ID, "needs_copper_tool"));

// 该标签会传入我们的 tier
public static final TagKey<Block> INCORRECT_FOR_COPPER_TOOL = TagKey.create(BuiltInRegistries.BLOCK.key(), new ResourceLocation(MOD_ID, "incorrect_for_cooper_tool"));
```

然后，我们填充标签。例如，让铜能够挖掘金矿石、金块和红石矿石，但不能挖掘钻石或绿宝石。（红石块已经可以由石制工具挖掘。）标签文件位于 `src/main/resources/data/mod_id/tags/blocks/needs_copper_tool.json`（其中 `mod_id` 是你的模组 id）：

```json5
{
  "values": [
    "minecraft:gold_block",
    "minecraft:raw_gold_block",
    "minecraft:gold_ore",
    "minecraft:deepslate_gold_ore",
    "minecraft:redstone_ore",
    "minecraft:deepslate_redstone_ore"
  ]
}
```

然后，对于要传入 tier 的标签，我们可以为所有不适合石制工具但位于铜工具标签内的工具提供一个负约束。标签文件位于 `src/main/resources/data/mod_id/tags/blocks/incorrect_for_cooper_tool.json`：

```json5
{
    "values": [
        "#minecraft:incorrect_for_stone_tool"
    ],
    "remove": [
        "#mod_id:needs_copper_tool"
    ]
}
```

最后，可以像上面那样把我们的标签传入 tier 创建。

如果你想检查某个工具是否能让某个方块状态掉落其方块，请调用 `Tool#isCorrectForDrops`。可以通过用 `DataComponents#TOOL` 调用 `ItemStack#get` 来获取 `Tool`。

## 自定义工具 {#custom-tools}

可以通过 `Item.Properties#component` 向物品的默认组件列表添加 `Tool` [数据组件][datacomponents]（通过 `DataComponents#TOOL`），来创建自定义工具。`DiggerItem` 是一种实现，它会接收上文解释的 `Tier` 来构造 `Tool`。`DiggerItem` 还提供了一个名为 `#createAttributes` 的便捷方法，可为你的工具提供 `Item.Properties#attributes` 所需的属性，例如修改后的攻击伤害和攻击速度。

`Tool` 包含一个 `Tool.Rule` 列表、持有工具时的默认挖掘速度（默认为 `1`），以及工具挖掘方块时应承受的损伤量（默认为 `1`）。`Tool.Rule` 包含三段信息：要应用规则的方块 `HolderSet`、一个可选挖掘速度，以及一个可选 boolean，用于确定这些方块是否能由该工具掉落。如果 optional 未设置，则会检查其他规则。如果所有规则都失败，默认行为是使用默认挖掘速度，并且方块不能掉落。

:::note
`HolderSet` 可以通过 `Registry#getOrCreateTag` 从 `TagKey` 创建。
:::

创建类似多功能工具的物品（即把两个或更多工具组合为一个的物品，例如斧镐合一）或任何类工具物品，都不需要扩展任何现有 `TieredItem`。它可以通过以下部分组合实现：

- 通过 `Item.Properties#component` 设置 `DataComponents#TOOL`，添加带有你自己规则的 `Tool`。
- 通过 `Item.Properties#attributes` 向物品添加属性（例如攻击伤害、攻击速度）。
- 重写 `IItemExtension#canPerformAction`，确定物品可以执行哪些 [`ToolAction`][toolaction]。
- 如果你希望物品根据 `ToolAction` 在右键点击时修改方块状态，调用 `IBlockExtension#getToolModifiedState`。
- 把工具添加到一些 `minecraft:*_enchantable` 标签，以便该物品可以应用某些附魔；或者使用 `IItemExtension#canApplyAtEnchantingTable` 检查某个附魔是否完全可以应用。

## `ToolAction` {#toolactions}

`ToolAction` 是对工具能做什么和不能做什么的抽象。这包括左键和右键行为。NeoForge 在 `ToolActions` 类中提供默认 `ToolAction`：

- 挖掘动作。除了剑和剪刀的挖掘外，这些动作也覆盖上文提到的全部四种 `DiggerItem` 类型。
- 斧的右键动作：去皮（原木）、刮除（氧化铜）和除蜡（涂蜡铜）。
- 剪刀动作：采收（蜜脾）、雕刻（南瓜）和解除（绊线）。
- 锹平整（土径）、剑横扫、锄耕作、盾牌格挡以及钓鱼竿抛竿等动作。

要创建你自己的 `ToolAction`，使用 `ToolAction#get`；如果需要，它会创建新的 `ToolAction`。然后，在自定义工具类型中按需重写 `IItemExtension#canPerformAction`。

要查询某个 `ItemStack` 是否能执行特定 `ToolAction`，请调用 `IItemStackExtension#canPerformAction`。注意，这适用于任何 `Item`，不仅仅是工具。

## 护甲 {#armor}

类似工具，护甲也使用 tier 系统（虽然是另一套系统）。工具中称为 `Tier` 的东西，在护甲中称为 `ArmorMaterial`。与上面一样，此示例展示如何添加铜护甲；你可以按需调整它。不过，与 `Tier` 不同，`ArmorMaterial` 需要被[注册][registered]。原版值请参阅 `ArmorMaterials` 类。

```java
// 我们把铜放在锁链甲和铁之间。
public static final ArmorMaterial COPPER_ARMOR_MATERIAL = new ArmorMaterial(
    // 根据护甲部位决定该护甲材料的防御值。
    Util.make(new EnumMap<>(ArmorItem.Type.class), map -> {
        map.put(ArmorItem.Type.BOOTS, 2);
        map.put(ArmorItem.Type.LEGGINGS, 4);
        map.put(ArmorItem.Type.CHESTPLATE, 6);
        map.put(ArmorItem.Type.HELMET, 2);
        map.put(ArmorItem.Type.BODY, 4);
    }),
    // 决定该 tier 的附魔能力。这表示该护甲上的附魔会有多好。
    // 金使用 25，我们把铜稍微放低一点。
    20,
    // 决定装备此护甲时播放的声音。
    // 这会被包装为 Holder。
    SoundEvents.ARMOR_EQUIP_GENERIC,
    // 决定该护甲的修复物品。
    () -> Ingredient.of(Tags.Items.INGOTS_COPPER),
    // 决定渲染时要应用到护甲上的纹理位置
    // 如果护甲纹理需要更动态，也可以通过在你的物品上重写 'IItemExtension#getArmorTexture' 指定
    List.of(
        // 创建一个新的护甲纹理，它将位于：
        // - 'assets/mod_id/textures/models/armor/copper_layer_1.png'，用于外层纹理
        // - 'assets/mod_id/textures/models/armor/copper_layer_2.png'，用于内层纹理（仅腿部）
        new ArmorMaterial.Layer(
            new ResourceLocation(MOD_ID, "copper")
        ),
        // 创建一个新的护甲纹理，它会渲染在前一个纹理之上，位置为：
        // - 'assets/mod_id/textures/models/armor/copper_layer_1_overlay.png'，用于外层纹理
        // - 'assets/mod_id/textures/models/armor/copper_layer_2_overlay.png'，用于内层纹理（仅腿部）
        // 'true' 表示护甲材料可染色；不过，该物品也必须被添加到 'minecraft:dyeable' 标签中
        new ArmorMaterial.Layer(
            new ResourceLocation(MOD_ID, "copper"), "_overlay", true
        )
    ),
    // 返回护甲的韧性值。韧性值是伤害计算中包含的额外值，
    // 更多信息请参阅 Minecraft Wiki 关于护甲机制的文章：
    // https://minecraft.wiki/w/Armor#Armor_toughness
    // 只有钻石和下界合金在这里有大于 0 的值，所以我们直接返回 0。
    0,
    // 返回护甲的击退抗性值。穿着此护甲时，玩家会在一定程度上免疫击退。
    // 如果玩家从所有护甲部件合计得到的击退抗性值大于等于 1，
    // 就完全不会受到击退。
    // 只有下界合金在这里有大于 0 的值，所以我们直接返回 0。
    0
);
```

然后，我们在物品注册中使用该护甲材料。

```java
//ITEMS 是 DeferredRegister<Item>
public static final Supplier<ArmorItem> COPPER_HELMET = ITEMS.register("copper_helmet", () -> new ArmorItem(
        // 要使用的护甲材料。
        COPPER_ARMOR_MATERIAL,
        // 要使用的护甲类型。
        ArmorItem.Type.HELMET,
        // 设置耐久的物品属性。
        // ArmorItem.Type 是一个包含五个值的枚举：HELMET、CHESTPLATE、LEGGINGS、BOOTS 和 BODY。
        // BODY 用于狼或马等非玩家实体。
        // 原版护甲材料通过使用基础值并将其乘以类型特定常量来决定耐久。
        // 这些常量是：BOOTS 为 13，LEGGINGS 为 15，CHESTPLATE 为 16，HELMET 为 11，BODY 为 16。
        // 如果我们不想使用这些比例，也可以正常设置耐久。
        new Item.Properties().durability(ArmorItem.Type.HELMET.getDurability(15))
));
public static final Supplier<ArmorItem> COPPER_CHESTPLATE = ITEMS.register("copper_chestplate", () -> new ArmorItem(...));
public static final Supplier<ArmorItem> COPPER_LEGGINGS = ITEMS.register("copper_leggings", () -> new ArmorItem(...));
public static final Supplier<ArmorItem> COPPER_BOOTS = ITEMS.register("copper_boots", () -> new ArmorItem(...));
```

创建护甲纹理时，最好基于原版护甲纹理来制作，以便看清哪一部分对应哪里。

[block]: ../blocks/index.md
[datacomponents]: ./datacomponents.md
[item]: index.md
[toolaction]: #toolactions
[tags]: ../resources/server/tags.md
[registered]: ../concepts/registries.md#methods-for-registering
