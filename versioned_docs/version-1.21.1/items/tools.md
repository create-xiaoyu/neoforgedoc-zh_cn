---
sidebar_position: 4
---
# 工具

工具是主要用途为破坏[方块][block]的[物品][item]。许多模组会添加新的工具套装（例如铜工具）或新的工具类型（例如锤子）。

## 自定义工具套装 {#custom-tool-sets}

一个工具套装通常由六个物品组成：镐、斧、锹、锄、剑和矛（剑和矛在传统意义上不算工具，但为了统一性也包含在这里）。所有这些工具都通过以下十四个[数据组件][datacomponents]的组合实现：

- `DataComponents#MAX_DAMAGE` 和 `#DAMAGE` 用于耐久
- `#MAX_STACK_SIZE` 用于把堆叠大小设为 `1`
- `#REPAIRABLE` 用于在铁砧中修复工具
- `#ENCHANTABLE` 用于最大[附魔][enchantment]值
- `#ATTRIBUTE_MODIFIERS` 用于攻击伤害和攻击速度
- `#TOOL` 用于挖掘信息
- `#WEAPON` 用于物品承受的损伤和盾牌禁用
- `#ATTACK_RANGE` 用于挥动武器时的攻击范围
- `#DAMAGE_TYPE` 用于要造成的伤害类型
- `#MINIMUM_ATTACK_CHARGE` 用于此武器可发动攻击前所需的最少 tick 数
- `#SWING_ANIMATION` 用于挥动武器时播放的动画
- `#PIERCING_WEAPON` 用于对多个实体进行刺击攻击
- `#KINETIC_WEAPON` 用于基于动量对多个实体进行物品使用攻击
- `#USE_EFFECTS` 用于在使用物品时向实体应用某些效果

通常，每个工具都使用 `Item.Properties#tool`、`#sword`、`#spear` 或某个工具委托（`pickaxe`、`axe`、`hoe`、`shovel`）设置。这些通常通过传入工具 record `ToolMaterial` 处理。注意，其他通常被认为是工具的物品，例如剪刀，并不通过数据组件实现其通用挖掘逻辑。相反，它们直接扩展 `Item` 并通过重写相关方法处理挖掘。交互行为（默认右键）也没有数据组件，这意味着锹、斧和锄分别有自己的工具类 `ShovelItem`、`AxeItem` 和 `HoeItem`。

要创建一组标准工具，必须先定义 `ToolMaterial`。参考值可以在 `ToolMaterial` 中的常量里找到。此示例使用铜工具，你可以在这里使用自己的材料，并按需调整这些值。

```java
// 我们把铜放在石和铁之间。
public static final ToolMaterial COPPER_MATERIAL = new ToolMaterial(
        // 决定该材料不能破坏哪些方块的标签。更多信息见下文。
        MyBlockTags.INCORRECT_FOR_COPPER_TOOL,
        // 决定材料的耐久。
        // 石是 131，铁是 250。
        200,
        // 决定材料的挖掘速度。剑不会使用它。
        // 石使用 4，铁使用 6。
        5f,
        // 决定攻击伤害加成。不同工具会以不同方式使用它。例如，剑造成 (getAttackDamageBonus() + 4) 点伤害。
        // 石使用 1，铁使用 2，分别对应剑的 5 和 6 点攻击伤害；我们的剑现在造成 5.5 点伤害。
        1.5f,
        // 决定材料的附魔能力。这表示该工具上的附魔会有多好。
        // 金使用 22，我们把铜稍微放低一点。
        20,
        // 决定哪些物品可以修复该材料的标签。
        Tags.Items.INGOTS_COPPER
);
```

现在有了 `ToolMaterial`，我们可以用它[注册][registering]工具。所有 `tool` 委托都有相同的三个参数：

```java
// ITEMS 是 DeferredRegister.Items
public static final DeferredItem<Item> COPPER_SWORD = ITEMS.registerItem(
    "copper_sword",
    props -> new Item(
        // 物品属性。
        props.sword(
            // 要使用的材料。
            COPPER_MATERIAL,
            // 特定类型的攻击伤害加成。剑为 3，锹为 1.5，镐为 1，斧和锄各不相同。
            3,
            // 特定类型的攻击速度修饰符。玩家默认攻击速度为 4，因此为了达到想要的
            // 1.6f，我们使用 -2.4f。剑为 -2.4f，锹为 -3f，镐为 -2.8f，斧和锄各不相同。
            -2.4f,
        )
    )
);

public static final DeferredItem<Item> COPPER_AXE = ITEMS.registerItem("copper_axe", props -> new Item(props.axe(...)));
public static final DeferredItem<Item> COPPER_PICKAXE = ITEMS.registerItem("copper_pickaxe", props -> new Item(props.pickaxe(...)));
public static final DeferredItem<Item> COPPER_SHOVEL = ITEMS.registerItem("copper_shovel", props -> new Item(props.shovel(...)));
public static final DeferredItem<Item> COPPER_HOE = ITEMS.registerItem("copper_hoe", props -> new Item(props.hoe(...)));

public static final DeferredItem<Item> COPPER_SPEAR = ITEMS.registerItem(
    "copper_spear",
    props -> new Item(
        props.spear(
            // 要使用的材料。
            COPPER_MATERIAL,
            // 特定类型的攻击速度修饰符。该值会先取倒数，再减去 4 进行缩放。
            0.85f,
            // 将矛作为动能武器使用时，在满足某个条件的情况下应用的伤害乘数。
            0.82f,
            // 矛可作为动能武器使用前必须经过的秒数。
            0.65f,
            // 使用动能武器卸下命中实体时可经过的最大秒数。
            4.0f,
            // 攻击者使用动能武器卸下命中实体所需的最低速度，以方块为单位。
            9.0f,
            // 使用动能武器击退命中实体时可经过的最大秒数。
            8.25f,
            // 攻击者使用动能武器击退命中实体所需的最低速度，以方块为单位。
            5.1f,
            // 使用动能武器伤害命中实体时可经过的最大秒数。
            12.5f,
            // 攻击者使用动能武器伤害命中实体所需的最低速度，以方块为单位。
            // 这是相对于被攻击实体速度的值。
            4.6f
        )
    )
);
```

:::note
`tool` 还接收两个额外参数：表示哪些方块可被挖掘的 `TagKey`，以及命中时阻挡物（例如盾牌）被禁用的秒数。
:::

### 标签 {#tags}

创建 `ToolMaterial` 时，会为其分配一个方块[标签][tags]，其中包含用此工具破坏时不会掉落任何东西的方块。例如，`minecraft:incorrect_for_stone_tool` 标签包含钻石矿石等方块，`minecraft:incorrect_for_iron_tool` 标签包含黑曜石和远古残骸等方块。为了更容易把方块分配到它们不正确的挖掘等级中，也存在一个表示需要该工具才能挖掘的方块标签。例如，`minecraft:needs_iron_tool` 标签包含钻石矿石等方块，`minecraft:needs_diamond_tool` 标签包含黑曜石和远古残骸等方块。

如果你觉得可以，能为你的工具复用某个 incorrect 标签。例如，如果我们希望铜工具只是更耐用的石制工具，就可以传入 `BlockTags#INCORRECT_FOR_STONE_TOOL`。

或者，我们也可以像这样创建自己的标签：

```java
// 该标签允许我们把这些方块添加到无法挖掘它们的 incorrect 标签中
public static final TagKey<Block> NEEDS_COPPER_TOOL = TagKey.create(BuiltInRegistries.BLOCK.key(), Identifier.fromNamespaceAndPath(MOD_ID, "needs_copper_tool"));

// 该标签会传入我们的材料
public static final TagKey<Block> INCORRECT_FOR_COPPER_TOOL = TagKey.create(BuiltInRegistries.BLOCK.key(), Identifier.fromNamespaceAndPath(MOD_ID, "incorrect_for_cooper_tool"));
```

然后，我们填充标签。例如，让铜能够挖掘金矿石、金块和红石矿石，但不能挖掘钻石或绿宝石。（红石块已经可以由石制工具挖掘。）标签文件位于 `src/main/resources/data/mod_id/tags/block/needs_copper_tool.json`（其中 `mod_id` 是你的模组 id）：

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

然后，对于要传入材料的标签，我们可以为所有不适合石制工具但位于铜工具标签内的工具提供一个负约束。标签文件位于 `src/main/resources/data/mod_id/tags/block/incorrect_for_cooper_tool.json`：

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

最后，可以像上面那样把我们的标签传入材料实例。

如果你想检查工具是否能让某个方块状态掉落其方块，请调用 `Tool#isCorrectForDrops`。可以通过用 `DataComponents#TOOL` 调用 `ItemStack#get` 来获取 `Tool`。

## 自定义工具 {#custom-tools}

可以通过 `Item.Properties#component` 向物品的默认组件列表添加 `Tool` [数据组件][datacomponents]（通过 `DataComponents#TOOL`），来创建自定义工具。

`Tool` 包含一个 `Tool.Rule` 列表、持有工具时的默认挖掘速度（默认为 `1`），以及工具挖掘方块时应承受的损伤量（默认为 `1`）。`Tool.Rule` 包含三段信息：要应用规则的方块 `HolderSet`、一个可选挖掘速度，以及一个可选 boolean，用于确定这些方块是否能由该工具掉落。如果 optional 未设置，则会检查其他规则。如果所有规则都失败，默认行为是使用默认挖掘速度，并且方块不能掉落。

:::note
`HolderSet` 可以通过 `Registry#getOrThrow` 从 `TagKey` 创建。
:::

创建任何工具或类似多功能工具的物品（即把两个或更多工具组合为一个的物品，例如斧镐合一）都可以不使用任何现有 `ToolMaterial` 引用。它可以通过以下部分组合实现：

- 通过 `Item.Properties#component` 设置 `DataComponents#TOOL`，添加带有你自己规则的 `Tool`。
- 通过 `Item.Properties#attributes` 向物品添加[属性修饰符][attributemodifier]（例如攻击伤害、攻击速度）。
- 通过 `Item.Properties#durability` 添加物品耐久。
- 通过 `Item.Properties#repariable` 允许物品被修复。
- 通过 `Item.Properties#enchantable` 允许物品被附魔。
- 通过 `Item.Properties#component` 设置 `DataComponents#WEAPON`，允许物品作为武器使用，并可能禁用阻挡物。
- 重写 `IItemExtension#canPerformAction`，确定物品可以执行哪些 [`ItemAbility`][itemability]。
- 如果你希望物品根据 `ItemAbility` 在右键点击时修改方块状态，调用 `IBlockExtension#getToolModifiedState`。
- 把工具添加到一些 `minecraft:enchantable/*` `ItemTags`，以便该物品可以应用某些附魔。
- 把工具添加到一些 `minecraft:*_preferred_weapons` 标签，让生物倾向于捡起并使用你的武器。

对于盾牌，可以为副手应用 [`DataComponents#EQUIPPABLE`][equippable] 数据组件，并应用 `DataComponents#BLOCKS_ATTACKS`，以在激活时减少持有实体受到的伤害。

## `ItemAbility` {#itemabilitys}

`ItemAbility` 是对物品能做什么和不能做什么的抽象。这包括左键和右键行为。NeoForge 在 `ItemAbilities` 类中提供默认 `ItemAbility`：

- 斧的右键能力：去皮（原木）、刮除（氧化铜）和除蜡（涂蜡铜）。
- 锹的右键能力：平整（土径）和熄灭（营火）。
- 剪刀能力：挖掘（破坏方块）、采收（蜜脾）、移除护甲（带护甲的狼）、雕刻（南瓜）、解除（绊线）和修剪（阻止植物生长）。
- 剑的横扫、锄的耕作、钓鱼竿抛竿、三叉戟投掷、刷子刷扫、点火器点燃以及望远镜观察等能力。

要创建你自己的 `ItemAbility`，使用 `ItemAbility#get`；如果需要，它会创建新的 `ItemAbility`。然后，在自定义工具类型中按需重写 `IItemExtension#canPerformAction`。

要查询某个 `ItemStack` 是否能执行特定 `ItemAbility`，请调用 `IItemStackExtension#canPerformAction`。注意，这适用于任何 `Item`，不仅仅是工具。

[block]: ../blocks/index.md
[datacomponents]: datacomponents.md
[enchantment]: ../resources/server/enchantments/index.md#enchantment-costs-and-levels
[equippable]: pathname:///docs/items/armor#equippable
[item]: index.md
[itemability]: #itemabilitys
[registering]: ../concepts/registries.md#methods-for-registering
[tags]: ../resources/server/tags.md
