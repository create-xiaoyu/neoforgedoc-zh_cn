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
        // 决定此工具能破坏哪些方块的标签。更多信息见下文。
        MyBlockTags.NEEDS_COPPER_TOOL,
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
        // 特定类型的攻击伤害加成。剑为 3，锹为 1.5，镐为 1，斧和锄各不相同。
        3,
        // 特定类型的攻击速度修饰符。玩家默认攻击速度为 4，因此为了达到想要的
        // 1.6f，我们使用 -2.4f。剑为 -2.4f，锹为 -3f，镐为 -2.8f，斧和锄各不相同。
        -2.4f,
        // 物品属性。这里不需要设置耐久，因为 TieredItem 会替我们处理。
        new Item.Properties()
));
public static final Supplier<AxeItem> COPPER_AXE = ITEMS.register("copper_axe", () -> new AxeItem(...));
public static final Supplier<PickaxeItem> COPPER_PICKAXE = ITEMS.register("copper_pickaxe", () -> new PickaxeItem(...));
public static final Supplier<ShovelItem> COPPER_SHOVEL = ITEMS.register("copper_shovel", () -> new ShovelItem(...));
public static final Supplier<HoeItem> COPPER_HOE = ITEMS.register("copper_hoe", () -> new HoeItem(...));
```

### 标签 {#tags}

创建 `Tier` 时，会为其分配一个方块[标签][tags]，其中包含需要该工具（或更好的工具）才能破坏的方块。例如，`minecraft:needs_iron_tool` 标签包含钻石矿石等方块，`minecraft:needs_diamond_tool` 标签包含黑曜石和远古残骸等方块。

如果你觉得可以，可以为你的工具复用这些标签之一。例如，如果我们希望铜工具只是更耐用的石制工具，就可以传入 `BlockTags.NEEDS_STONE_TOOL`。

或者，我们也可以像这样创建自己的标签：

```java
public static final TagKey<Block> NEEDS_COPPER_TOOL = TagKey.create(BuiltInRegistries.BLOCK.key(), new ResourceLocation(MOD_ID, "needs_copper_tool"));
```

然后，我们填充标签。例如，让铜能够挖掘金矿石、金块和红石矿石，但不能挖掘钻石或绿宝石。（红石块已经可以由石制工具挖掘。）标签文件位于 `src/main/resources/data/mod_id/tags/blocks/needs_copper_tool.json`（其中 `mod_id` 是你的模组 id）：

```json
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

最后，可以像上面那样把我们的标签传入 tier 创建。

### `TierSortingRegistry`

为了让游戏实际把你的 tier 识别为位于另外两个 tier 之间，你必须把它注册到 `TierSortingRegistry`。这必须发生在物品注册之前；在与你的 tier 定义相同的类中使用 `static` 初始化器是一个不错的位置。如果没有把 tier 添加到注册表中，它会回退到原版本来会做的行为。

```java
public static final Tier COPPER_TIER = new SimpleTier(...);

static {
    TierSortingRegistry.registerTier(
            COPPER_TIER,
            // 用于内部解析的名称。适合时可以使用 Minecraft 命名空间。
            new ResourceLocation("minecraft", "copper"),
            // 被视为低于要添加类型的 tier 列表。例如，石低于铜。
            // 这里不需要添加木和金，因为它们已经低于石。
            List.of(Tiers.STONE),
            // 被视为高于要添加类型的 tier 列表。例如，铁高于铜。
            // 这里不需要添加钻石和下界合金，因为它们已经高于铁。
            List.of(Tiers.IRON)
    );
}
```

除了 `Tier`，或在 `Tier` 之外，你也可以把其他 tier 的 id 传入这些列表。例如，假设我们希望自己的材料被视为弱于铁以及 [Mekanism Tools][mektools] 的 Osmium 工具，可以这样做：

```java
public static final Tier COPPER_TIER = new SimpleTier(...);

static {
    TierSortingRegistry.registerTier(
            COPPER_TIER,
            new ResourceLocation("minecraft", "copper"),
            List.of(Tiers.STONE),
            // 这里可以混合使用 Tier 和 ResourceLocation。
            List.of(Tiers.IRON, new ResourceLocation("mekanism", "osmium"))
    );
}
```

这对较低和较高 tier 都适用。如果有多个可用选项，系统会选择最严格的边界。

:::caution
请注意，如果设置错误可能出现循环依赖，因此请确保你的边界确实合理，并且不会互相交叉引用。
:::

如果你想检查某个 tier 是否适用于某个方块状态，请调用 `TierSortingRegistry#isCorrectTierForDrops`。

## 自定义工具类型 {#custom-tool-types}

可以通过扩展 `DiggerItem`（如果你在制作自定义武器类型，也可以扩展 `TieredItem`）来创建自定义工具类型。它们不需要太大的设置；它就是一个和其他物品类一样的物品类，并具有同样的各种含义。

值得注意的一点是 `DiggerItem` 的参数。前四个参数与其子类相同（见上文对 `SwordItem` 的解释），第五个参数是该工具类型的 `mineable` 标签。通常这里的格式是 `<mod_id>:mineable/<tool_type>`，不过如果你希望其他模组添加类似工具，也可以使用 `forge` 作为命名空间。例如，[Farmer's Delight][farmersdelight] 使用 `forge:mineable/knives` 标签。

如果你计划制作类似多功能工具的物品（即把两个或更多工具组合为一个的物品，例如斧镐合一），适用时最好扩展 `AxeItem`。这是因为 Sharpness 或 Knockback 等附魔检查会硬编码为 `instanceof AxeItem`。

## `ToolAction` {#toolactions}

`ToolAction` 是对工具能做什么和不能做什么的抽象。这包括左键和右键行为。NeoForge 在 `ToolActions` 类中提供默认 `ToolAction`：

- 挖掘动作。除了剑和剪刀的挖掘外，这些动作也覆盖上文提到的全部四种 `DiggerItem` 类型。
- 斧的右键动作：去皮（原木）、刮除（氧化铜）和除蜡（涂蜡铜）。
- 剪刀动作：采收（蜜脾）、雕刻（南瓜）和解除（绊线）。
- 锹平整（土径）、剑横扫、锄耕作、盾牌格挡以及钓鱼竿抛竿等动作。

要创建你自己的 `ToolAction`，使用 `ToolAction#get`；如果需要，它会创建新的 `ToolAction`。然后，在自定义工具类型中按需重写 `IItemExtension#canPerformAction`。

要查询某个 `ItemStack` 是否能执行特定 `ToolAction`，请调用 `IItemStackExtension#canPerformAction`。注意，这适用于任何 `Item`，不仅仅是工具。

## 护甲 {#armor}

类似工具，护甲也使用 tier 系统（虽然是另一套系统）。工具中称为 `Tier` 的东西，在护甲中称为 `ArmorMaterial`。与上面一样，此示例展示如何添加铜护甲；你可以按需调整它。原版值请参阅 `ArmorMaterials` 枚举。

```java
// 我们把铜放在锁链甲和铁之间。
public static final ArmorMaterial COPPER_ARMOR_MATERIAL = new ArmorMaterial() {
    // 护甲材料的名称。主要决定护甲纹理位于何处。应包含前导 mod id 以保证唯一性，
    // 否则当两个 mod 尝试添加同一个护甲材料时可能出现问题。
    //（如果省略 mod id，会使用 "minecraft" 命名空间。）
    @Override
    public String getName() {
        return "modid:copper";
    }

    // 对 StringRepresentable 的重写。通常应返回与 getName() 相同的值。
    @Override
    public String getSerializedName() {
        return getName();
    }

    // 根据护甲部位决定该护甲材料的耐久。
    // ArmorItem.Type 是一个包含四个值的枚举：HELMET、CHESTPLATE、LEGGINGS 和 BOOTS。
    // 原版护甲材料通过使用基础值并乘以类型特定常量来决定耐久。
    // 这些常量是：BOOTS 为 13，LEGGINGS 为 15，CHESTPLATE 为 16，HELMET 为 11。
    // 锁链甲和铁都使用 15 作为基础值，因此我们也使用它。
    @Override
    public int getDurabilityForType(ArmorItem.Type type) {
        return switch (type) {
            case HELMET -> 11 * 15;
            case CHESTPLATE -> 16 * 15;
            case LEGGINGS -> 15 * 15;
            case BOOTS -> 13 * 15;
        };
    }

    // 根据护甲部位决定该护甲材料的防御值。
    @Override
    public int getDurabilityForType(ArmorItem.Type type) {
        return switch (type) {
            case HELMET -> 2;
            case CHESTPLATE -> 4;
            case LEGGINGS -> 6;
            case BOOTS -> 2;
        };
    }

    // 返回护甲的韧性值。韧性值是伤害计算中包含的额外值，
    // 更多信息请参阅 Minecraft Wiki 关于护甲机制的文章：
    // https://minecraft.wiki/w/Armor#Armor_toughness
    // 只有钻石和下界合金在这里有大于 0 的值，所以我们直接返回 0。
    @Override
    public float getToughness() {
        return 0;
    }

    // 返回护甲的击退抗性值。穿着此护甲时，玩家会在一定程度上免疫击退。
    // 如果玩家从所有护甲部件合计得到的击退抗性值大于等于 1，
    // 就完全不会受到击退。
    // 只有下界合金在这里有大于 0 的值，所以我们直接返回 0。
    @Override
    public float getKnockbackResistance() {
        return 0;
    }

    // 决定该 tier 的附魔能力。这表示该护甲上的附魔会有多好。
    // 金使用 25，我们把铜稍微放低一点。
    @Override
    public int getEnchantmentValue(ArmorItem.Type type) {
        return 20;
    }

    // 决定装备此护甲时播放的声音。
    @Override
    public SoundEvent getEquipSound() {
        return SoundEvents.ARMOR_EQUIP_GENERIC;
    }

    // 决定该护甲的修复物品。
    @Override
    public Ingredient getRepairIngredient() {
        return Ingredient.of(Tags.Items.INGOTS_COPPER);
    }
    
    // 可选，你也可以在这里重写 #getArmorTexture。此方法返回一个 ResourceLocation，
    // 用于决定护甲位置存储在哪里，以便你想把它存到非默认位置时使用。
    // 示例请参阅 Tier 中的默认实现。
}
```

然后，我们在物品注册中使用该护甲材料。

```java
//ITEMS 是 DeferredRegister<Item>
public static final Supplier<ArmorItem> COPPER_HELMET = ITEMS.register("copper_helmet", () -> new ArmorItem(
        // 要使用的护甲材料。
        COPPER_ARMOR_MATERIAL,
        // 要使用的护甲类型。
        ArmorItem.Type.HELMET,
        // 物品属性。这里不需要设置耐久，因为 ArmorItem 会替我们处理。
        new Item.Properties()
));
public static final Supplier<ArmorItem> COPPER_CHESTPLATE = ITEMS.register("copper_chestplate", () -> new ArmorItem(...));
public static final Supplier<ArmorItem> COPPER_LEGGINGS = ITEMS.register("copper_leggings", () -> new ArmorItem(...));
public static final Supplier<ArmorItem> COPPER_BOOTS = ITEMS.register("copper_boots", () -> new ArmorItem(...));
```

除了常规资源外，护甲还需要穿戴护甲纹理，用于在装备护甲时渲染到玩家模型上。对于头盔、胸甲和靴子的纹理，该纹理必须位于 `src/main/resources/assets/<mod_id>/textures/models/armor/<material>_layer_1.png`；对于护腿，则必须位于同一目录下的 `<material>_layer_2.png`。

创建护甲纹理时，最好基于原版护甲纹理来制作，以便看清哪一部分对应哪里。

[block]: ../blocks/index.md
[farmersdelight]: https://www.curseforge.com/minecraft/mc-mods/farmers-delight
[item]: index.md
[mektools]: https://www.curseforge.com/minecraft/mc-mods/mekanism-tools
[tags]: ../resources/server/tags.md
