# 战利品条件

战利品条件可用于检查当前上下文中是否应使用某个[战利品条目][entry]或[战利品池][pool]。两种情况下都会定义条件列表；只有所有条件都通过时，才会使用该条目或池。在 datagen 期间，可通过使用所需条件实例调用 `#when`，把条件添加到 `LootPoolEntryContainer.Builder<?>` 或 `LootPool.Builder`。本文将概述可用的战利品条件。若要创建你自己的战利品条件，请参阅[自定义战利品条件][custom]。

## `minecraft:inverted`

此条件接受另一个条件并反转其结果。需要另一个条件所需的任何战利品参数。

```json5
{
    "condition": "minecraft:inverted",
    "term": {
        // 某个其他战利品条件。
    }
}
```

在 datagen 期间，调用 `InvertedLootItemCondition#invert` 并传入要反转的条件，为此条件构造 builder。

## `minecraft:all_of`

此条件接受任意数量的其他条件，并在所有子条件都返回 true 时返回 true。如果列表为空，则返回 false。需要其他条件所需的任何战利品参数。

```json5
{
    "condition": "minecraft:all_of",
    "terms": [
        {
            // 一个战利品条件。
        },
        {
            // 另一个战利品条件。
        },
        {
            // 又一个战利品条件。
        }
    ]
}
```

在 datagen 期间，调用 `AllOfCondition#allOf` 并传入所需条件，为此条件构造 builder。

## `minecraft:any_of`

此条件接受任意数量的其他条件，并在至少一个子条件返回 true 时返回 true。如果列表为空，则返回 false。需要其他条件所需的任何战利品参数。

```json5
{
    "condition": "minecraft:any_of",
    "terms": [
        {
            // 一个战利品条件。
        },
        {
            // 另一个战利品条件。
        },
        {
            // 又一个战利品条件。
        }
    ]
}
```

在 datagen 期间，调用 `AnyOfCondition#anyOf` 并传入所需条件，为此条件构造 builder。

## `minecraft:random_chance`

此条件接受一个表示 0 到 1 之间概率的[数值提供器][numberprovider]，并根据该概率随机返回 true 或 false。数值提供器通常不应返回 `[0, 1]` 区间之外的值。

```json5
{
    "condition": "minecraft:random_chance",
    // 条件应用的固定 50% 概率。
    "chance": 0.5
}
```

在 datagen 期间，调用 `LootItemRandomChanceCondition#randomChance` 并传入数值提供器或（常量）float 值，为此条件构造 builder。

## `minecraft:random_chance_with_enchanted_bonus`

此条件接受附魔 id、[`LevelBasedValue`][numberprovider] 和常量 fallback float 值。如果指定附魔存在，会向 `LevelBasedValue` 查询值。如果指定附魔不存在，或无法从 `LevelBasedValue` 获取值，则使用常量 fallback 值。随后条件会随机返回 true 或 false，其中先前确定的值表示返回 true 的概率。需要 `minecraft:attacking_entity` 参数；如果缺失，则回退到等级 0。

```json5
{
    "condition": "minecraft:random_chance_with_enchanted_bonus",
    // 每级抢夺添加 20% 成功概率。
    "enchantment": "minecraft:looting",
    "enchanted_chance": {
        "type": "linear",
        "base": 0.2,
        "per_level_above_first": 0.2
    },
    // 如果抢夺附魔不存在，则始终失败。
    "unenchanted_chance": 0.0
}
```

在 datagen 期间，调用 `LootItemRandomChanceWithEnchantedBonusCondition#randomChanceAndLootingBoost` 并传入注册表查询（`HolderLookup.Provider`）、基础值和每级增量，为此条件构造 builder。或者，调用 `new LootItemRandomChanceWithEnchantedBonusCondition` 以进一步指定值。

## `minecraft:value_check`

此条件接受一个[数值提供器][numberprovider]和 `IntRange`，如果所提供数值的结果位于该范围内，则返回 true。

```json5
{
    "condition": "minecraft:value_check",
    // 可以是任何数值提供器。
    "value": {
        "type": "minecraft:uniform",
        "min": 0.0,
        "max": 10.0
    },
    // 带有 min/max 值的范围。
    "range": {
        "min": 2.0,
        "max": 5.0
    }
}
```

在 datagen 期间，调用 `ValueCheckCondition#hasValue` 并传入数值提供器和范围，为此条件构造 builder。

## `minecraft:time_check`

此条件检查给定 `WorldClock` 是否在 `IntRange` 内。可选提供 `period` 参数，用于对时间取模；例如，如果 `period` 为 24000（一个游戏内昼夜循环有 24000 tick），它可用于检查 `minecraft:overworld` 的一天时间。

```json5
{
    "condition": "minecraft:time_check",
    // 要检查时间的 clock 实例。
    // 指向注册在 `data/<namespace>/world_clock/<path>.json` 的 clock。
    "clock": "minecraft:overworld",
    // 可选，可以省略。如果省略，不执行取模操作。
    // 这里使用 24000，即一个游戏内昼夜循环的长度。
    "period": 24000,
    // 带有 min/max 值的范围。此示例检查时间是否在 0 到 12000 之间。
    // 结合上面指定的 24000 取模操作，此示例检查当前是否为白天。
    "value": {
        "min": 0,
        "max": 12000
    }
}
```

在 datagen 期间，调用 `TimeCheck#time` 并传入 clock 和所需范围，为此条件构造 builder。随后可使用 `#setPeriod` 在 builder 上设置 `period` 值。

## `minecraft:weather_check`

此条件检查当前天气是否正在下雨和打雷。

```json5
{
    "condition": "minecraft:weather_check",
    // 可选。如果未指定，不检查下雨状态。
    "raining": true,
    // 可选。如果未指定，不检查雷暴状态。
    // 指定 "raining": true 和 "thundering": true 在功能上等价于只指定
    // "thundering": true，因为雷暴发生时一定在下雨。
    "thundering": false
}
```

在 datagen 期间，调用 `WeatherCheck#weather` 为此条件构造 builder。随后可分别使用 `#setRaining` 和 `#setThundering` 在 builder 上设置 `raining` 和 `thundering` 值。

## `minecraft:location_check`

此条件接受一个 `LocationPredicate`，以及每个轴方向上的可选偏移值。`LocationPredicate` 允许检查条件，例如位置本身、该位置的方块或流体状态、该位置所在的维度、生物群系或结构、光照等级、天空是否可见等。所有可能值可在 `LocationPredicate` 类定义中查看。需要 `minecraft:origin` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:location_check",
    "predicate": {
        // 如果目标位于下界任意位置，则成功。
        "dimension": "the_nether"
    },
    // 可选位置偏移值。仅在你以某种方式检查位置时相关。
    // 必须要么一次性全部提供，要么完全不提供。
    "offsetX": 10,
    "offsetY": 10,
    "offsetZ": 10
}
```

在 datagen 期间，调用 `LocationCheck#checkLocation` 并传入 `LocationPredicate` 以及可选 `BlockPos`，为此条件构造 builder。

## `minecraft:block_state_property`

此条件检查被破坏方块状态是否具有指定值的指定方块状态属性。需要 `minecraft:block_state` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:block_state_property",
    // 期望的方块。如果它与实际被破坏的方块不匹配，则条件失败。
    "block": "minecraft:oak_slab",
    // 要匹配的方块状态属性。未指定属性可以具有任意值。
    // 在此示例中，我们只想在破坏上半台阶时成功，无论是否含水。
    // 如果这里指定了方块上不存在的属性，会打印日志警告。
    "properties": {
        "type": "top"
    }
}
```

在 datagen 期间，调用 `LootItemBlockStatePropertyCondition#hasBlockStateProperties` 并传入方块，为此条件构造 builder。随后可使用 `#setProperties` 在 builder 上设置所需方块状态属性值。

## `minecraft:survives_explosion`

此条件会随机销毁掉落物。掉落物幸存概率为 1 / `explosion_radius` 战利品参数。此函数由所有方块掉落使用，少数例外如信标或龙蛋。需要 `minecraft:explosion_radius` 战利品参数；如果该参数缺失，则始终成功。

```json5
{
    "condition": "minecraft:survives_explosion"
}
```

在 datagen 期间，调用 `ExplosionCondition#survivesExplosion` 为此条件构造 builder。

## `minecraft:match_tool`

此条件接受一个针对 `tool` 战利品参数检查的 `ItemPredicate`。`ItemPredicate` 可以指定有效物品 id 列表（`items`）、物品数量的 min/max 范围（`count`）、`DataComponentPredicate`（`components`）以及 `ItemSubPredicate` 映射（`predicates`）；所有字段都是可选的。需要 `minecraft:tool` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:match_tool",
    // 匹配下界合金镐或斧。
    "predicate": {
        "items": [
            "minecraft:netherite_pickaxe",
            "minecraft:netherite_axe"
        ]
    }
}
```

在 datagen 期间，调用 `MatchTool#toolMatches` 并传入 `ItemPredicate.Builder`，为此条件构造 builder。

## `minecraft:enchantment_active`

此条件返回附魔是否激活。需要 `minecraft:enchantment_active` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:enchantment_active",
    // 附魔是否应激活（true）或不激活（false）。
    "active": true
}
```

在 datagen 期间，调用 `EnchantmentActiveCheck#enchantmentActiveCheck` 或 `#enchantmentInactiveCheck`，为此条件构造 builder。

## `minecraft:table_bonus`

此条件类似 `minecraft:random_chance_with_enchanted_bonus`，但使用固定值而非随机值。需要 `minecraft:tool` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:table_bonus",
    // 如果时运附魔存在，则应用 bonus。
    "enchantment": "minecraft:fortune",
    // 每级使用的概率。此示例在未附魔时有 20% 成功概率，
    // 1 级附魔时为 30%，2 级或以上时为 60%。
    "chances": [0.2, 0.3, 0.6]
}
```

在 datagen 期间，调用 `BonusLevelTableCondition#bonusLevelFlatChance` 并传入附魔 id 和概率，为此条件构造 builder。

## `minecraft:entity_properties`

此条件针对[实体目标][entitytarget]检查给定 `EntityPredicate`。`EntityPredicate` 可以检查实体类型、生物效果、nbt 值、装备、位置等。

```json5
{
    "condition": "minecraft:entity_properties",
    // 要使用的实体目标。有效值为 "this"、"attacker"、"direct_attacker" 或 "attacking_player"。
    // 它们分别对应 "this_entity"、"attacking_entity"、"direct_attacking_entity" 和
    // "last_damage_player" 战利品参数。
    "entity": "attacker",
    // 仅在目标为猪时成功。predicate 也可以为空，可用于
    // 检查指定实体目标是否被设置。
    "predicate": {
        "type": "minecraft:pig"
    }
}
```

在 datagen 期间，调用 `LootItemEntityPropertyCondition#entityPresent` 并传入实体目标，或调用 `LootItemEntityPropertyCondition#hasProperties` 并传入实体目标和 `EntityPredicate`，为此条件构造 builder。

## `minecraft:damage_source_properties`

此条件针对 damage source 战利品参数检查给定 `DamageSourcePredicate`。需要 `minecraft:origin` 和 `minecraft:damage_source` 战利品参数；如果这些参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:damage_source_properties",
    "predicate": {
        // 检查来源实体是否为僵尸。
        "source_entity": {
            "type": "zombie"
        }
    }
}
```

在 datagen 期间，调用 `DamageSourceCondition#hasDamageSource` 并传入 `DamageSourcePredicate.Builder`，为此条件构造 builder。

## `minecraft:killed_by_player`

此条件判断击杀是否为玩家击杀。由某些实体掉落使用，例如烈焰人掉落烈焰棒。需要 `minecraft:last_player_damage` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:killed_by_player"
}
```

在 datagen 期间，调用 `LootItemKilledByPlayerCondition#killedByPlayer` 为此条件构造 builder。

## `minecraft:entity_scores`

此条件检查[实体目标][entitytarget]的计分板。需要对应指定实体目标的战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "minecraft:entity_scores"
    // 要使用的实体目标。有效值为 "this"、"attacker"、"direct_attacker" 或 "attacking_player"。
    // 它们分别对应 "this_entity"、"attacking_entity"、"direct_attacking_entity" 和
    // "last_damage_player" 战利品参数。
    "entity": "attacker",
    // 必须位于给定范围内的一组计分板值。
    "scores": {
        "score1": {
            "min": 0,
            "max": 100
        },
        "score2": {
            "min": 10,
            "max": 20
        }
    }
}
```

在 datagen 期间，调用 `EntityHasScoreCondition#hasScores` 并传入实体目标，为此条件构造 builder。然后，使用 `#withScore` 向 builder 添加所需分数。

## `minecraft:reference`

此条件引用 predicate 文件并返回其结果。更多信息见[物品谓词][predicate]。

```json5
{
    "condition": "minecraft:reference",
    // 指向 data/examplemod/predicate/example_predicate.json 处的 predicate 文件。
    "name": "examplemod:example_predicate"
}
```

在 datagen 期间，调用 `ConditionReference#conditionReference` 并传入引用 predicate 文件的 id，为此条件构造 builder。

## `minecraft:environment_attribute_check`

此条件检查上下文维度中的环境属性是否匹配给定值。如果环境属性是位置性的（它会根据玩家在 level 中的位置变化），它需要 `minecraft:origin` 战利品参数；如果该参数缺失，则始终失败。如果维度中不存在该属性，则会根据默认值检查该值。

```json5
{
    "condition": "minecraft:environment_attribute_check",
    // 要检查其值的环境属性。
    "attribute": "minecraft:gameplay/water_evaporates",
    // 环境属性必须为此值。
    "value": false
}
```

在 datagen 期间，调用 `EnvironmentAttributeCheck#environmentAttribute` 并传入已注册的 `EnvironmentAttribute` 及其值，为此条件构造 builder。

## `neoforge:loot_table_id`

此条件只在周围战利品表 id 匹配时返回 true。它通常在[全局战利品修改器][glm]中使用。

```json5
{
    "condition": "neoforge:loot_table_id",
    // 只在战利品表用于泥土时应用
    "loot_table_id": "minecraft:blocks/dirt"
}
```

在 datagen 期间，调用 `LootTableIdCondition#builder` 并传入所需战利品表 id，为此条件构造 builder。

## `neoforge:can_item_perform_ability`

此条件只在 `tool` 战利品上下文参数（`LootContextParams.TOOL`，通常是破坏方块或击杀实体所用物品）中的物品可以执行指定 [`ItemAbility`][itemability] 时返回 true。需要 `minecraft:tool` 战利品参数；如果该参数缺失，则始终失败。

```json5
{
    "condition": "neoforge:can_item_perform_ability",
    // 只在工具能像斧头一样剥原木时应用
    "ability": "axe_strip"
}
```

在 datagen 期间，调用 `CanItemPerformAbility#canItemPerformAbility` 并传入所需物品能力的 id，为此条件构造 builder。

## 另请参阅

- [Minecraft Wiki][mcwiki] 上的 [Item Predicates][predicatejson]

[custom]: custom.md#custom-loot-conditions
[entitytarget]: index.md#entity-targets
[entry]: index.md#loot-entry
[glm]: glm.md
[itemability]: ../../../items/tools.md#itemabilitys
[mcwiki]: https://minecraft.wiki
[numberprovider]: index.md#number-provider
[pool]: index.md#loot-pool
[predicate]: https://minecraft.wiki/w/Predicate
[predicatejson]: https://minecraft.wiki/w/Predicate#JSON_format
[registry]: ../../../concepts/registries.md
