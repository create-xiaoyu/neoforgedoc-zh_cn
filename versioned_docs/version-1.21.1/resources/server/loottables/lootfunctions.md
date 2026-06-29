# 战利品函数

战利品函数可用于修改[战利品条目][entry]的结果，或[战利品池][pool]、[战利品表][table]的多个结果。两种情况下都会定义一个函数列表，并按顺序运行。在 datagen 期间，可以通过调用 `#apply`，把战利品函数应用到 `LootPoolSingletonContainer.Builder<?>`、`LootPool.Builder` 和 `LootTable.Builder`。本文将概述可用的战利品函数。若要创建自己的战利品函数，请参阅[自定义战利品函数][custom]。

:::note
战利品函数不能应用到复合战利品条目（`CompositeEntryBase` 的子类及其关联 builder 类）。它们必须手动添加到每个 singleton 条目。
:::

除 `minecraft:sequence` 外，所有原版战利品函数都可以在 `conditions` 块中指定[战利品条件][conditions]。如果其中一个条件失败，函数不会被应用。在代码侧，这由 `LootItemConditionalFunction` 控制，除 `SequenceFunction` 外的所有战利品函数都扩展它。

## `minecraft:set_item`

设置结果物品堆叠中要使用的不同物品。

```json5
{
    "function": "minecraft:set_item",
    // 要使用的物品。
    "item": "minecraft:dirt"
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:set_count`

设置结果物品堆叠中要使用的物品数量。使用[数值提供器][numberprovider]。

```json5
{
    "function": "minecraft:set_count",
    // 要使用的数量。
    "count": {
        "type": "minecraft:uniform",
        "min": 1,
        "max": 3
    },
    // 是否添加到现有值，而不是设置它。可选，默认为 false。
    "add": true
}
```

在 datagen 期间，调用 `SetItemCountFunction#setCount` 并传入所需数值提供器以及可选 `add` boolean，为此函数构造 builder。

## `minecraft:explosion_decay`

应用爆炸衰减。物品有 1 / `explosion_radius` 的概率“幸存”。它会根据数量运行多次。需要 `minecraft:explosion_radius` 战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:explosion_decay"
}
```

在 datagen 期间，调用 `ApplyExplosionDecay#explosionDecay` 为此函数构造 builder。

## `minecraft:limit_count`

把物品堆叠数量钳制在给定 `IntRange` 之间。

```json5
{
    "function": "minecraft:limit_count",
    // 要使用的限制。可以有 min、max，或两者都有。
    "limit": {
        "max": 32
    }
}
```

在 datagen 期间，调用 `LimitCount#limitCount` 并传入所需 `IntRange`，为此函数构造 builder。

## `minecraft:set_custom_data`

在物品堆叠上设置自定义 NBT 数据。

```json5
{
    "function": "minecraft:set_custom_data",
    "tag": {
        "exampleproperty": 0
    }
}
```

在 datagen 期间，调用 `SetCustomDataFunction#setCustomData` 并传入所需 [`CompoundTag`][nbt]，为此函数构造 builder。

:::warning
通常应认为此函数已弃用。请改用 `minecraft:set_components`。
:::

## `minecraft:copy_custom_data`

把自定义 NBT 数据从方块实体或实体来源复制到物品堆叠。不建议对方块实体使用它，请改用 `minecraft:copy_components` 或 `minecraft:set_contents`。对于实体，需要设置[实体目标][entitytarget]。需要与指定来源（实体目标或方块实体）对应的战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:copy_custom_data",
    // 要使用的来源。有效值可以是实体目标、"block_entity"（使用战利品上下文的
    // 方块实体参数），或 "storage"（用于命令存储）。如果是 "storage"，也可以是一个
    // JSON 对象，额外指定要使用的命令存储路径。
    "source": "this",
    // 使用 "storage" 的示例。
    "source": {
        "type": "storage",
        "source": "examplepath"
    },
    // 复制操作。
    "ops": [
        {
            // 来源和目标路径。在此示例中，我们从来源中的 "src" 复制到目标中的 "dest"。
            "source": "src",
            "target": "dest",
            // 合并策略。有效值为 "replace"、"append" 和 "merge"。
            "op": "merge"
        }
    ]
}
```

在 datagen 期间，调用 `CopyCustomDataFunction#copyData` 并传入关联的 `NbtProvider` 以获取 builder。然后，在 builder 上调用 `Builder#copy`，传入所需来源和目标值，以及合并策略（可选，默认为 `replace`），为此函数构造 builder。

## `minecraft:set_components`

在物品堆叠上设置[数据组件][datacomponent]值。大多数原版用例都有专门函数，下文会解释。

```json5
{
    "function": "minecraft:set_components",
    // 可以使用任何组件。在此示例中，我们把物品染色设为红色。
    "components": {
        "dyed_color": {
            "rgb": 16711680
        }
    }
}
```

在 datagen 期间，调用 `SetComponentsFunction#setComponent` 并传入所需数据组件和值，为此函数构造 builder。

## `minecraft:copy_components`

把[数据组件][datacomponent]值从方块实体复制到物品堆叠。需要来自 `LootContext.BlockEntityTarget`、`LootContext.EntityTarget` 或 `LootContext.ItemStackTarget` 的某个战利品参数。

```json5
{
    "function": "minecraft:copy_components",
    // 上下文中指定的某个战利品参数
    // 对实体：'this'、'attacker'、'direct_attacker'、'attacking_player'、'target_entity'、'interacting_entity'
    // 对方块实体：'block_entity'
    // 对物品堆叠：'tool'
    "source": "block_entity",
    // 默认情况下，会复制所有组件。"exclude" 列表允许排除某些组件，
    // "include" 列表允许显式重新包含组件。两个字段都是可选的。
    "exclude": [],
    "include": []
}
```

在 datagen 期间，对方块实体来源调用 `CopyComponentsFunction#copyComponentsFromBlockEntity`，或对实体来源调用 `copyComponentsFromEntity`，为此函数构造 builder。你也可以使用 `CopyComponentsFunction.ItemStackSource`，前提是[拓宽 builder 构造函数的访问权限][at]。

## `minecraft:copy_state`

把方块状态属性复制到物品堆叠的 `block_state` [数据组件][datacomponent]中，在尝试放置方块时使用。必须显式指定要复制的方块状态属性。需要 `minecraft:block_state` 战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:copy_state",
    // 期望的方块。如果它与实际被破坏的方块不匹配，则函数不运行。
    "block": "minecraft:oak_slab",
    // 要保存的方块状态属性。
    "properties": {
        "type": "top"
    }
}
```

在 datagen 期间，调用 `CopyBlockState#copyState` 并传入方块，为此条件构造 builder。随后可使用 `#copy` 在 builder 上设置所需方块状态属性值。

## `minecraft:set_contents`

设置物品堆叠的内容。

```json5
{
    "function": "minecraft:set_contents",
    // 要使用的 contents 组件。有效值为 "container"、"bundle_contents" 和 "charged_projectiles"。
    "component": "container",
    // 要添加到内容中的战利品条目列表。
    "entries": [
        {
            "type": "minecraft:empty",
            "weight": 3
        },
        {
            "type": "minecraft:item",
            "item": "minecraft:arrow"
        }
    ]
}
```

在 datagen 期间，调用 `SetContainerContents#setContents` 并传入所需 contents 组件，为此函数构造 builder。然后，在 builder 上调用 `#withEntry` 添加条目。

## `minecraft:modify_contents`

向物品堆叠的内容应用函数。

```json5
{
    "function": "minecraft:modify_contents",
    // 要使用的 contents 组件。有效值为 "container"、"bundle_contents" 和 "charged_projectiles"。
    "component": "container",
    // 要使用的函数。
    "modifier": "apply_explosion_decay"
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:set_loot_table`

在结果物品堆叠上设置容器战利品表。用于箱子和其他战利品容器，它们放置后会保留此属性。

```json5
{
    "function": "minecraft:set_loot_table",
    // 要使用的战利品表 id。
    "name": "minecraft:entities/enderman",
    // 目标方块实体的方块实体类型 id。
    "type": "minecraft:chest",
    // 生成战利品表的随机 seed。可选，默认为 0。
    "seed": 42
}
```

在 datagen 期间，调用 `SetContainerLootTable#withLootTable` 并传入所需方块实体类型、战利品表资源键和可选 seed，为此函数构造 builder。

## `minecraft:set_name`

设置结果物品堆叠的名称。名称可以是 [`Component`][component]，而不是字面字符串。它也可以从[实体目标][entitytarget]解析。如果适用，需要对应的实体战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:set_name",
    "name": "Funny Item",
    // 要使用的实体目标。
    "entity": "this",
    // 是设置自定义名称（"custom_name"）还是物品名称（"item_name"）本身。
    // 自定义名称会以斜体显示，并可在铁砧中更改，而物品名称不能。
    "target": "custom_name"
}
```

在 datagen 期间，调用 `SetNameFunction#setName` 并传入所需名称 component、所需名称目标和可选实体目标，为此函数构造 builder。

## `minecraft:copy_name`

把[实体目标][entitytarget]或方块实体的名称复制到结果物品堆叠。需要与指定来源（实体目标或方块实体）对应的战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:copy_name",
    // 实体目标；如果应复制方块实体名称，则为 "block_entity"。
    "source": "this"
}
```

在 datagen 期间，调用 `CopyNameFunction#copyName` 并传入 `LootContext.BlockEntityTarget` 或 `LootContext.EntityTarget` 的所需上下文参数，为此函数构造 builder。

## `minecraft:set_lore`

设置结果物品堆叠的 lore（tooltip 行）。这些行可以是 [`Component`][component]，而不是字面字符串。它也可以从[实体目标][entitytarget]解析。如果适用，需要对应的实体战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:set_lore",
    "lore": [
        "Funny Lore",
        "Funny Lore 2"
    ],
    // 使用的合并模式。有效值为：
    // - "append"：把条目追加到任何现有 lore 条目之后。
    // - "insert"：在某个位置插入条目。该位置由名为 "offset" 的额外字段表示。
    //   "offset" 是可选的，默认为 0。
    // - "replace_all"：移除所有先前条目，然后追加这些条目。
    // - "replace_section"：移除一段条目，然后在该位置添加这些条目。
    //   被移除的区段通过 "offset" 和可选 "size" 字段表示。
    //   如果省略 "size"，则使用 "lore" 中的行数。
    "mode": {
        "type": "insert",
        "offset": 0
    },
    // 要使用的实体目标。
    "entity": "this"
}
```

在 datagen 期间，调用 `SetLoreFunction#setLore` 为此函数构造 builder。然后，按需在 builder 上调用 `#addLine`、`#setMode` 和 `#setResolutionContext`。

## `minecraft:toggle_tooltips`

启用或禁用某些组件 tooltip。

```json5
{
    "function": "minecraft:toggle_tooltips",
    "toggles": {
        // 所有值都是可选的。如果省略，这些值会使用堆叠上预先存在的值。
        // 预先存在的值通常为 true，除非它们已经被另一个函数修改。
        "minecraft:attribute_modifiers": false,
        "minecraft:can_break": false,
        "minecraft:can_place_on": false,
        "minecraft:dyed_color": false,
        "minecraft:enchantments": false,
        "minecraft:jukebox_playable": false,
        "minecraft:stored_enchantments": false,
        "minecraft:trim": false,
        "minecraft:unbreakable": false
    }
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:enchant_with_levels`

用给定等级数量随机附魔物品堆叠。使用[数值提供器][numberprovider]。

```json5
    {
    "function": "minecraft:enchant_with_levels",
    // 要使用的等级数量。
    "levels": {
        "type": "minecraft:uniform",
        "min": 10,
        "max": 30
    },
    // 可能的附魔列表。可选，默认为该物品所有适用附魔。
    "options": [
        "minecraft:sharpness",
        "minecraft:fire_aspect"
    ],
    // 是否允许此函数在成功时应用额外交易成本。
    "include_additional_cost_component": true
}
```

在 datagen 期间，调用 `EnchantWithLevelsFunction#enchantWithLevels` 并传入所需数值提供器，为此函数构造 builder。然后，如有需要，使用 `#fromOptions` 在 builder 上设置附魔列表。

## `minecraft:enchant_randomly`

用一个随机附魔附魔物品。

```json5
{
    "function": "minecraft:enchant_randomly",
    // 可能的附魔列表。可选，默认为所有附魔。
    "options": [
        "minecraft:sharpness",
        "minecraft:fire_aspect"
    ],
    // 是否只允许兼容附魔，或允许任何附魔。可选，默认为 true。
    "only_compatible": true,
    // 是否允许此函数在成功时应用额外交易成本。
    "include_additional_cost_component": true
}
```

在 datagen 期间，调用 `EnchantRandomlyFunction#randomEnchantment` 或 `EnchantRandomlyFunction#randomApplicableEnchantment`，为此函数构造 builder。然后，如有需要，在 builder 上调用 `#withEnchantment`、`#withOneOf` 或 `#withOptions`。

## `minecraft:set_enchantments`

在结果物品堆叠上设置附魔。

```json5
{
    "function": "minecraft:set_enchantments",
    // 附魔到数值提供器的映射。
    "enchantments": {
        "minecraft:fire_aspect": 2,
        "minecraft:sharpness": {
        "type": "minecraft:uniform",
        "min": 3,
        "max": 5,
        }
    },
    // 是否把附魔等级添加到现有等级，而不是覆盖它们。可选，默认为 false。
    "add": true
}
```

在 datagen 期间，调用 `new SetEnchantmentsFunction.Builder` 并传入 `add` boolean 值（可选），为此函数构造 builder。然后，调用 `#withEnchantment` 添加要设置的附魔。

## `minecraft:enchanted_count_increase`

基于附魔值增加物品堆叠数量。使用[数值提供器][numberprovider]。需要 `minecraft:attacking_entity` 战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:enchanted_count_increase",
    // 要使用的附魔。
    "enchantment": "minecraft:fortune",
    // 每级增加数量。数值提供器每个函数抽取一次，而不是每级抽取一次。
    "count": {
        "type": "minecraft:uniform",
        "min": 1,
        "max": 3
    },
    // 堆叠大小限制，无论附魔等级如何都不会超过它。可选。
    "limit": 5
}
```

在 datagen 期间，调用 `EnchantedCountIncreaseFunction#lootingMultiplier` 并传入所需数值提供器，为此函数构造 builder。可选地，之后在 builder 上调用 `#setLimit`。

## `minecraft:apply_bonus`

基于附魔值和各种公式对物品堆叠数量应用增加。需要 `minecraft:tool` 战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:apply_bonus",
    // 要查询的附魔值。
    "enchantment": "minecraft:fortune",
    // 要使用的公式。有效值为：
    // - "minecraft:binomial_with_bonus_count"：基于二项分布应用 bonus，
    //   其中 n = 附魔等级 + extra，p = probability。
    // - "minecraft:ore_drops"：基于矿石掉落的特殊公式应用 bonus，包括随机性。
    // - "minecraft:uniform_bonus_count"：基于按常量乘数缩放的附魔等级添加 bonus。
    "formula": "ore_drops",
    // 参数值，取决于公式。
    // 如果公式是 "minecraft:binomial_with_bonus_count"，需要 "extra" 和 "probability"。
    // 如果公式是 "minecraft:ore_drops"，不需要参数。
    // 如果公式是 "minecraft:uniform_bonus_count"，需要 "bonusMultiplier"。
    "parameters": {}
}
```

在 datagen 期间，根据公式调用 `ApplyBonusCount#addBonusBinomialDistributionCount`、`ApplyBonusCount#addOreBonusCount` 或 `ApplyBonusCount#addUniformBonusCount`，并传入附魔及其他必需参数，为此函数构造 builder。

## `minecraft:furnace_smelt`

尝试像在熔炉中一样烧炼物品；如果无法烧炼，则返回未修改的物品堆叠。

```json5
{
    "function": "minecraft:furnace_smelt",
    // 为 true 时，会使用当前输入材料来决定
    // 基础数量。否则，会输出一个结果。
    "use_input_count": true
}
```

在 datagen 期间，调用 `SmeltItemFunction#smelted` 为此函数构造 builder。

## `minecraft:set_damage`

在结果物品堆叠上设置耐久损伤值。使用[数值提供器][numberprovider]。

```json5
{
    "function": "minecraft:set_damage",
    // 要设置的损伤。
    "damage": {
        "type": "minecraft:uniform",
        "min": 10,
        "max": 300
    },
    // 是否添加到现有损伤，而不是设置它。可选，默认为 false。
    "add": true
}
```

在 datagen 期间，调用 `SetItemDamageFunction#setDamage` 并传入所需数值提供器以及可选 `add` boolean，为此函数构造 builder。

## `minecraft:set_attributes`

向结果物品堆叠添加一组[属性修改器][attributemodifier]。

```json5
{
    "function": "minecraft:set_attributes",
    // 属性修改器列表。
    "modifiers": [
        {
            // 修改器的资源位置 id。应以你的 mod id 为前缀。
            "id": "examplemod:example_modifier",
            // 此修改器对应的属性 id。
            "attribute": "minecraft:attack_damage",
            // 属性修改器操作。
            // 有效值为 "add_value"、"add_multiplied_base" 和 "add_multiplied_total"。
            "operation": "add_value",
            // 修改器数量。它也可以是数值提供器。
            "amount": 5,
            // 修改器应用到的槽位。有效值为 "any"（任意物品栏槽位）、
            // "mainhand"、"offhand"、"hand"（主手/副手/双手）、
            // "feet"、"legs"、"chest"、"head"、"armor"（靴子/护腿/胸甲/头盔/任意盔甲槽位）
            // 和 "body"（马铠和类似槽位）。
            "slot": "armor"
        }
    ],
    // 是否替换现有值，而不是添加到它们。可选，默认为 true。
    "replace": false
}
```

在 datagen 期间，调用 `SetAttributesFunction#setAttributes` 为此函数构造 builder。然后，使用 builder 上的 `#withModifier` 添加修改器。使用 `SetAttributesFunction#modifier` 获取修改器。

## `minecraft:set_potion`

在结果物品堆叠上设置药水。

```json5
{
    "function": "minecraft:set_potion",
    // 药水 id。
    "id": "minecraft:strength"
}
```

在 datagen 期间，调用 `SetPotionFunction#setPotion` 并传入所需药水，为此函数构造 builder。

## `minecraft:set_random_dyes`

向结果物品堆叠应用随机数量的染料，并把结果颜色存储在 `DataComponents#DYED_COLOR` 中。

```json5
{
    "function": "minecraft:set_random_dyes",
    // 要应用到结果上的染料数量数值提供器。
    "number_of_dyes": 3
}
```

在 datagen 期间，调用 `SetRandomDyesFunction#withCount` 并传入染料数量，为此函数构造 builder。

## `minecraft:set_random_potion`

从结果物品堆叠上可用的选项中设置随机药水。如果没有可用选项，则选择任意已注册药水。

```json5
{
    "function": "minecraft:set_random_potion",
    // 可选择的药水。
    // 可以是药水 id，例如 "minecraft:strength"；
    // 也可以是药水 id 列表，例如 ["minecraft:strength", "minecraft:night_vision", ...]；
    // 或药水标签，例如 "#minecraft:tradeable"。
    "options": "minecraft:strength"
}
```

在 datagen 期间，调用 `SetRandomPotionFunction#fromTagKey` 并传入可选的药水 `HolderSet`，为此函数构造 builder。

## `minecraft:set_stew_effect`

在结果物品堆叠上设置炖菜效果列表。

```json5
{
    "function": "minecraft:set_stew_effect",
    // 要设置的效果。
    "effects": [
        {
        // 效果 id。
        "type": "minecraft:fire_resistance",
        // 效果持续时间，单位为 tick。它也可以是数值提供器。
        "duration": 100
        }
    ]
}
```

在 datagen 期间，调用 `SetStewEffectFunction#stewEffect` 为此函数构造 builder。然后，在 builder 上调用 `#withModifier`。

## `minecraft:set_ominous_bottle_amplifier`

在结果物品堆叠上设置不祥之瓶 amplifier。使用[数值提供器][numberprovider]。

```json5
{
    "function": "minecraft:set_ominous_bottle_amplifier",
    // 要使用的 amplifier。
    "amplifier": {
        "type": "minecraft:uniform",
        "min": 1,
        "max": 3
    }
}
```

在 datagen 期间，调用 `SetOminousBottleAmplifierFunction#setAmplifier` 并传入所需数值提供器，为此函数构造 builder。

## `minecraft:exploration_map`

当且仅当结果物品堆叠是地图时，将其转换为探险家地图。需要 `minecraft:origin` 战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:exploration_map",
    // 结构标签，包含探险家地图可指向的结构。
    // 可选，默认为 "minecraft:on_treasure_maps"，默认只包含埋藏的宝藏。
    "destination": "minecraft:eye_of_ender_located",
    // 要使用的地图装饰类型。可用值见 MapDecorationTypes 类。
    // 可选，默认为 "minecraft:mansion"。
    "decoration": "minecraft:target_x",
    // 要使用的缩放等级。可选，默认为 2。
    "zoom": 4,
    // 要使用的搜索半径。可选，默认为 50。
    "search_radius": 25,
    // 搜索结构时是否跳过已有区块。可选，默认为 true。
    "skip_existing_chunks": true
}
```

在 datagen 期间，调用 `ExplorationMapFunction#makeExplorationMap` 为此函数构造 builder。然后，如有需要，在 builder 上调用各种 setter。

## `minecraft:fill_player_head`

基于给定[实体目标][entitytarget]设置结果物品堆叠上的玩家头颅所有者。需要对应战利品参数；如果该参数缺失，则不执行修改。

```json5
{
    "function": "minecraft:fill_player_head",
    // 要使用的实体目标。如果它没有解析为玩家，堆叠不会被修改。
    "entity": "this_entity"
}
```

在 datagen 期间，调用 `FillPlayerHead#fillPlayerHead` 并传入所需实体目标，为此函数构造 builder。

## `minecraft:set_banner_pattern`

在结果物品堆叠上设置旗帜图案。这用于旗帜，不用于旗帜图案物品。

```json5
{
    "function": "minecraft:set_banner_patterns",
    // 旗帜图案层列表。
    "patterns": [
        {
            // 要使用的旗帜图案 id。
            "pattern": "minecraft:globe",
            // 该层的染料颜色。
            "color": "light_blue"
        }
    ],
    // 是否追加到现有层，而不是替换它们。
    "append": true
}
```

在 datagen 期间，调用 `SetBannerPatternFunction#setBannerPattern` 并传入 `append` boolean，为此函数构造 builder。然后，调用 `#addPattern` 向函数添加图案。

## `minecraft:set_instrument`

在结果物品堆叠上设置乐器标签。

```json5
{
    "function": "minecraft:set_instrument",
    // 要使用的乐器标签。
    // 可以是乐器 id，例如 "minecraft:admire_goat_horn"；
    // 也可以是乐器 id 列表，例如 ["minecraft:admire_goat_horn", "minecraft:seek_goat_horn", ...]；
    // 或乐器标签，例如 "#minecraft:goat_horns"。
    "options": "#minecraft:goat_horns"
}
```

在 datagen 期间，调用 `SetInstrumentFunction#setInstrumentOptions` 并传入乐器的 `HolderSet`，为此函数构造 builder。

## `minecraft:set_fireworks`

```json5
{
    "function": "minecraft:set_fireworks",
    // 要使用的爆炸。可选，缺失时使用现有数据组件值。
    "explosions": [
        {
            // 要使用的烟花爆炸形状。有效原版值为 "small_ball"、"large_ball"、
            // "star"、"creeper" 和 "burst"。可选，默认为 "small_ball"。
            "shape": "star",
            // 要使用的颜色。可选，默认为空列表。
            "colors": [
                16711680,
                65280
            ],
            // 要使用的淡出颜色。可选，默认为空列表。
            "fade_colors": [
                65280,
                255
            ],
            // 爆炸是否有轨迹。可选，默认为 false。
            "has_trail": true,
            // 爆炸是否有闪烁。可选，默认为 false。
            "has_twinkle": true
        }
    ],
    // 烟花飞行持续时间。可选，缺失时使用现有数据组件值。
    "flight_duration": 5
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:set_firework_explosion`

在结果物品堆叠上设置烟花爆炸。

```json5
{
    "function": "minecraft:set_firework_explosion",
    // 要使用的烟花爆炸形状。有效原版值为 "small_ball"、"large_ball"、
    // "star"、"creeper" 和 "burst"。可选，默认为 "small_ball"。
    "shape": "star",
    // 要使用的颜色。可选，默认为空列表。
    "colors": [
        16711680,
        65280
    ],
    // 要使用的淡出颜色。可选，默认为空列表。
    "fade_colors": [
        65280,
        255
    ],
    // 爆炸是否有轨迹。可选，默认为 false。
    "trail": true,
    // 爆炸是否有闪烁。可选，默认为 false。
    "twinkle": true
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:set_book_cover`

设置成书的非页面特定内容。

```json5
{
    "function": "minecraft:set_book_cover",
    // 书标题。可选，如果缺失，书标题保持不变。
    "title": "Hello World!",
    // 书作者。可选，如果缺失，书作者保持不变。
    "author": "Steve",
    // 书的 generation，即它被复制了多少次。钳制在 0 到 3 之间。
    // 可选，如果缺失，书 generation 保持不变。
    "generation": 2
}
```

在 datagen 期间，调用 `new SetBookCoverFunction` 并传入所需参数，为此函数构造 builder。

## `minecraft:set_written_book_pages`

设置成书的页面。

```json5
{
    "function": "minecraft:set_written_book_pages",
    // 要设置的页面，作为字符串列表。
    "pages": [
        "Hello World!",
        "Hello World on page 2!",
        "Never Gonna Give You Up!"
    ],
    // 使用的合并模式。有效值为：
    // - "append"：把条目追加到任何现有 lore 条目之后。
    // - "insert"：在某个位置插入条目。该位置由名为 "offset" 的额外字段表示。
    //   "offset" 是可选的，默认为 0。
    // - "replace_all"：移除所有先前条目，然后追加这些条目。
    // - "replace_section"：移除一段条目，然后在该位置添加这些条目。
    //   被移除的区段通过 "offset" 和可选 "size" 字段表示。
    //   如果省略 "size"，则使用 "lore" 中的行数。
    "mode": {
        "type": "insert",
        "offset": 0
    }
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:set_writable_book_pages`

设置可写书（书与笔）的页面。

```json5
{
    "function": "minecraft:set_writable_book_pages",
    // 要设置的页面，作为字符串列表。
    "pages": [
        "Hello World!",
        "Hello World on page 2!",
        "Never Gonna Give You Up!"
    ],
    // 使用的合并模式。有效值为：
    // - "append"：把条目追加到任何现有 lore 条目之后。
    // - "insert"：在某个位置插入条目。该位置由名为 "offset" 的额外字段表示。
    //   "offset" 是可选的，默认为 0。
    // - "replace_all"：移除所有先前条目，然后追加这些条目。
    // - "replace_section"：移除一段条目，然后在该位置添加这些条目。
    //   被移除的区段通过 "offset" 和可选 "size" 字段表示。
    //   如果省略 "size"，则使用 "lore" 中的行数。
    "mode": {
        "type": "insert",
        "offset": 0
    }
}
```

目前无法在 datagen 期间创建此函数。

## `minecraft:set_custom_model_data`

设置结果物品堆叠在渲染期间使用的 custom model data。

```json5
{
    "function": "minecraft:set_custom_model_data",
    // 对于带有 `minecraft:custom_model_data` range property 的客户端物品，
    // 指定索引在物品模型选择期间使用的 float
    "floats": [
        // 当 "index": 0 时，会选择 property 小于 0.5 的模型
        0.5,
        // 当 "index": 1 时，会选择 property 小于 0.25 的模型
        0.25
    ],
    // 对于带有 `minecraft:custom_model_data` condition property 的客户端物品，
    // 指定索引在物品模型选择期间使用的 boolean
    "flags": [
        // 当 "index": 0 时，会选择 condition 为 true 的模型
        true,
        // 当 "index": 1 时，会选择 condition 为 false 的模型
        false
    ],
    // 对于带有 `minecraft:custom_model_data` select property 的客户端物品，
    // 指定索引在物品模型选择期间使用的 string
    "strings": [
        // 当 "index": 0 时，会选择带有 "dummy" case 的模型
        "dummy",
        // 当 "index": 1 时，会选择带有 "example" case 的模型
        "example"
    ],
    // 对于带有 `minecraft:custom_model_data` tint source 的客户端物品，
    // 指定索引要使用的着色颜色。
    // 0xFF000000 会与此值 OR，以生成不透明颜色。
    "colors": [
        // 当 "index": 0 时为蓝色
        255,
        // 当 "index": 1 时为绿色
        65280
    ]
}
```

在 datagen 期间，调用 `new SetCustomModelDataFunction()` 并传入条件列表、可选数值提供器、boolean、string 和数值提供器，以构造关联对象。

## `minecraft:filtered`

此函数接受一个针对生成堆叠检查的 `ItemPredicate`。根据检查是否成功（`on_pass`）或失败（`on_fail`），运行定义的函数。`ItemPredicate` 可以指定有效物品 id 列表（`items`）、物品数量的 min/max 范围（`count`）、`DataComponentPredicate`（`components`）以及 `ItemSubPredicate` 映射（`predicates`）；所有字段都是可选的。

```json5
{
    "function": "minecraft:filtered",
    // 要使用的 custom model data 值。它也可以是数值提供器。
    "item_filter": {
        "items": [
            "minecraft:diamond_shovel"
        ]
    },
    // predicate 成功时要运行的战利品函数。
    // 战利品修改器文件或内联函数列表。
    "on_pass": "examplemod:example_pass",
    // predicate 失败时要运行的战利品函数。
    // 战利品修改器文件或内联函数列表。
    "on_fail": "examplemod:example_fail"
}
```

目前无法在 datagen 期间创建此函数。

:::warning
通常应认为此函数已弃用。请改用带有 `minecraft:match_tool` 条件的 passed function。
:::

## `minecraft:reference`

此函数引用 item modifier，并把它应用到结果物品堆叠。更多信息见[物品修改器][itemmodifiers]。

```json5
{
    "function": "minecraft:reference",
    // 指向 data/examplemod/item_modifier/example_modifier.json 处的 item modifier 文件。
    "name": "examplemod:example_modifier"
}
```

在 datagen 期间，调用 `FunctionReference#functionReference` 并传入引用 predicate 文件的 id，为此函数构造 builder。

## `minecraft:sequence`

此函数会依次运行其他战利品函数。

```json5
{
    "function": "minecraft:sequence",
    // 要运行的函数列表。
    "functions": [
        {
            "function": "minecraft:set_count",
            // ...
        },
        {
            "function": "minecraft:explosion_decay"
        }
    ],
}
```

在 datagen 期间，调用 `SequenceFunction#of` 并传入其他函数，为此函数构造 builder。

## `minecraft:discard`

此函数丢弃原始堆叠，返回空物品。

```json5
{
    "function": "minecraft:discard"
}
```

在 datagen 期间，调用 `DiscardItem#discardItem` 并传入其他函数，为此函数构造 builder。

## 另请参阅

- [Minecraft Wiki][mcwiki] 上的 [Item Modifiers][itemmodifiers]

[at]: ../../../advanced/accesstransformers.md
[attributemodifier]: pathname:///docs/entities/attributes#attribute-modifiers
[component]: ../../client/i18n.md#components
[conditions]: lootconditions.md
[custom]: custom.md#custom-loot-functions
[datacomponent]: ../../../items/datacomponents.md
[entitytarget]: index.md#entity-targets
[entry]: index.md#loot-entry
[itemmodifiers]: https://minecraft.wiki/w/Item_modifier#JSON_format
[mcwiki]: https://minecraft.wiki
[nbt]: ../../../datastorage/nbt.md
[numberprovider]: index.md#number-provider
[pool]: index.md#loot-pool
[table]: index.md#loot-table
