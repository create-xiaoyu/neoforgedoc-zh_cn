# 内置数据映射

NeoForge 为常见用例提供了各种内置[数据映射][datamap]，用于替换硬编码的原版字段。原版值由 NeoForge 中的数据映射文件提供，因此对玩家来说没有功能差异。

## `neoforge:acceptable_villager_distances`

允许配置村民会注意到某个实体的最大方块距离，用作 `VillagerHostilesSensor.ACCEPTABLE_DISTANCE_FROM_HOSTILES` 的替代（它会在 26.2 中被忽略）。此数据映射位于 `neoforge/data_maps/entity_type/acceptable_villager_distances.json`，其对象具有以下结构：

```json5
{
    // 村民会把此实体检测为敌对实体的最大方块距离
    "acceptable_villager_distance": 4.0
}
```

示例：

```json5
{
    "values": {
        // 如果烈焰人在村民位置 4 格范围内，村民会将其检测为敌对实体
        "minecraft:blaze": {
            "acceptable_villager_distance": 4.0
        }
    }
}
```

## `neoforge:compostables`

允许配置堆肥桶值，用作 `ComposterBlock.COMPOSTABLES` 的替代（现在已被忽略）。此数据映射位于 `neoforge/data_maps/item/compostables.json`，其对象具有以下结构：

```json5
{
    // 0 到 1（含）之间的 float，表示物品更新堆肥桶等级的概率
    "chance": 1,
    // 可选，默认为 false：农民村民是否可以堆肥此物品
    "can_villager_compost": false
}
```

示例：

```json5
{
    "values": {
        // 让金合欢原木有 50% 概率填充堆肥桶
        "minecraft:acacia_log": {
            "chance": 0.5
        }
    }
}
```

## `neoforge:furnace_fuels`

允许配置物品燃烧时间。此数据映射位于 `neoforge/data_maps/item/furnace_fuels.json`，其对象具有以下结构：

```json5
{
    // 表示物品燃烧时间的正整数，单位为 tick
    "burn_time": 1000
}
```

示例：

```json5
{
    "values": {
        // 给予铁砧 2 秒燃烧时间
        "minecraft:anvil": {
            "burn_time": 40
        }
    }
}
```

:::info
NeoForge 还添加了 `IItemExtension#getBurnTime` 方法，可在自定义物品中重写，并覆盖此数据映射。`#getBurnTime` 只应在 datamap 不足以表达的场景中使用，例如依赖[数据组件][datacomponent]的燃烧时间。
:::

:::warning
原版为 `#minecraft:logs` 和 `#minecraft:planks` 隐式添加 300 tick（15 秒）的燃烧时间，然后硬编码移除绯红和诡异物品。这意味着如果你添加另一种不可燃木材，应从此映射中为该木材类型的物品添加移除项，如下：

```json5
{
    "replace": false,
    "values": [
        // 值写在这里
    ],
    "remove": [
        "examplemod:example_nether_wood_planks",
        "#examplemod:example_nether_wood_stems",
        "examplemod:example_nether_wood_door",
        // 等等。
        // 这里放其他移除项
    ]
}
```
:::

## `neoforge:monster_room_mobs`

允许配置怪物房间刷怪笼中可能出现的 mob，用作 `MonsterRoomFeature#MOBS` 的替代（现在已被忽略）。此数据映射位于 `neoforge/data_maps/entity_type/monster_room_mobs.json`，其对象具有以下结构：

```json5
{
    // 此 mob 相对于 datamap 中其他 mob 的权重
    "weight": 100
}
```

示例：

```json5
{
    "values": {
        // 让鱿鱼以 100 权重出现在怪物房间刷怪笼中
        "minecraft:squid": {
            "weight": 100
        }
    }
}
```

## `neoforge:oxidizables`

允许配置氧化阶段，用作 `WeatheringCopper#NEXT_BY_BLOCK` 的替代。此数据映射也用于构建反向去氧化映射（用于斧头刮除）。它位于 `neoforge/data_maps/block/oxidizables.json`，其对象具有以下结构：

```json5
{
    // 此方块氧化后会变成的方块
    "next_oxidation_stage": "examplemod:oxidized_block"
}
```

:::note
自定义方块必须实现 `WeatheringCopperFullBlock` 或 `WeatheringCopper`，并在 `randomTick` 中调用 `changeOverTime`，才能自然氧化。
:::

示例：

```json5
{
    "values": {
        "mymod:custom_copper": {
            // 让自定义铜方块氧化为自定义氧化铜
            "next_oxidation_stage": "mymod:custom_oxidized_copper"
        }
    }
}
```

## `neoforge:parrot_imitations`

允许配置鹦鹉想模仿 mob 时发出的声音，用作 `Parrot#MOB_SOUND_MAP` 的替代（现在已被忽略）。此数据映射位于 `neoforge/data_maps/entity_type/parrot_imitations.json`，其对象具有以下结构：

```json5
{
    // 鹦鹉模仿该 mob 时会发出的声音 ID
    "sound": "minecraft:entity.parrot.imitate.creeper"
}
```

示例：

```json5
{
    "values": {
        // 让鹦鹉在模仿悦灵时发出洞穴环境音
        "minecraft:allay": {
            "sound": "minecraft:ambient.cave"
        }
    }
}
```

## `neoforge:raid_hero_gifts`

允许配置如果你阻止袭击，具有某个 `VillagerProfession` 的村民可能送给你的礼物，用作 `GiveGiftToHero#GIFTS` 的替代（现在已被忽略）。此数据映射位于 `neoforge/data_maps/villager_profession/raid_hero_gifts.json`，其对象具有以下结构：

```json5
{
    // 袭击后某个村民职业会发放的战利品表 ID
    "loot_table": "minecraft:gameplay/hero_of_the_village/armorer_gift"
}
```

示例：

```json5
{
    "values": {
        "minecraft:armorer": {
            // 让盔甲匠把盔甲匠礼物战利品表给袭击英雄
            "loot_table": "minecraft:gameplay/hero_of_the_village/armorer_gift"
        }
    }
}
```

## `neoforge:strippables`

允许配置方块被剥皮时（用斧头右键，或使用带物品能力 `ItemAbilities#AXE_STRIP` 的物品）会变成哪个方块，用作 `AxeItem#STRIPPABLES` 的替代（它会在 26.2 中被忽略）。此数据映射位于 `neoforge/data_maps/block/strippables.json`，其对象具有以下结构：

```json5
{
    // 此方块被具有物品能力 `ItemAbilities#AXE_STRIP` 的工具剥皮后会变成的方块
    "stripped_block": "examplemod:stripped_wood"
}
```

示例：

```json5
{
    "values": {
        "examplemod:wood": {
            // 让自定义木头方块剥皮为自定义去皮木头方块
            "stripped_block": "examplemod:stripped_wood"
        }
    }
}
```

## `neoforge:vibration_frequencies`

允许配置游戏事件发出的幽匿振动频率，用作 `VibrationSystem#VIBRATION_FREQUENCY_FOR_EVENT` 的替代（现在已被忽略）。此数据映射位于 `neoforge/data_maps/game_event/vibration_frequencies.json`，其对象具有以下结构：

```json5
{
    // 1 到 15（含）之间的整数，表示事件的振动频率
    "frequency": 2
}
```

示例：

```json5
{
    "values": {
        // 让水中飞溅游戏事件在第二频率上振动
        "minecraft:splash": {
            "frequency": 2
        }
    }
}
```

## `neoforge:villager_types`

允许配置根据生物群系生成的村民类型，用作 `VillagerType#BY_BIOME` 的替代（它会在 26.2 中被忽略）。它位于 `neoforge/data_maps/worldgen/biome/villager_types.json`，其对象具有以下结构：

```json5
{
    // 在此生物群系中生成的村民类型
    // 如果没有为生物群系指定村民类型，则使用 `minecraft:plains`
    "villager_type": "minecraft:desert"
    
}
```

示例：

```json5
{
    "values": {
        // 让丛林生物群系中的村民为沙漠类型
        "minecraft:jungle": {
            "villager_type": "minecraft:desert"
        }
    }
}
```

## `neoforge:waxables`

允许配置方块被涂蜡时（用蜜脾右键）会变成哪个方块，用作 `HoneycombItem#WAXABLES` 的替代。此数据映射也用于构建反向去蜡映射（用于斧头刮除）。它位于 `neoforge/data_maps/block/waxables.json`，其对象具有以下结构：

```json5
{
    // 此方块的涂蜡变体
    "waxed": "minecraft:iron_block"
}
```

示例：

```json5
{
    "values": {
        // 让金块涂蜡后变成铁块
        "minecraft:gold_block": {
            "waxed": "minecraft:iron_block"
        }
    }
}
```

[datacomponent]: ../../../items/datacomponents.md
[datamap]: index.md
