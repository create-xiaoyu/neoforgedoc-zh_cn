# 内置数据映射 {#built-in-data-maps}

NeoForge 提供了一些数据映射，主要用于替代原版代码中硬编码的映射。这些数据映射可在 `NeoForgeDataMaps` 中找到，并且始终是*可选*的，以确保与原版客户端兼容。

## `neoforge:compostables`

NeoForge 提供了一个数据映射，用于配置堆肥桶值，替代 `ComposterBlock#COMPOSTABLES`（现在会被忽略）。该数据映射位于 `neoforge/data_maps/item/compostables.json`，其对象结构如下：

```json5
{
    // 表示物品更新堆肥桶等级概率的 0 到 1（含）浮点数
    "chance": 1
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

NeoForge 提供了一个数据映射，用于配置物品燃烧时间。该数据映射位于 `neoforge/data_maps/item/furnace_fuels.json`，其对象结构如下：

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
        // 让铁砧拥有 2 秒燃烧时间
        "minecraft:anvil": {
            "burn_time": 40
        }
    }
}
```

:::note
其他代码内方法（如 `IItemExtension#getBurnTime`）会优先于数据映射，因此即使在你的模组中，也建议对简单、静态的燃烧时间使用数据映射，以便用户可以配置它们。
:::

:::warning
原版会为 `minecraft:logs` 和 `minecraft:planks` 标签中的原木和木板添加燃烧时间。不过，这些标签也包含下界木材，因此会为 `#minecraft:non_flammable_wood` 中的元素添加移除项。然而，该移除不会影响其他包或模组添加的任何值，所以如果你想更改木材标签的值，需要自己为不可燃标签添加移除项。
:::

## `neoforge:monster_room_mobs`

NeoForge 提供了一个数据映射，用于配置怪物房刷怪笼中可能出现的生物，替代 `MonsterRoomFeature#MOBS`（现在会被忽略）。该数据映射位于 `neoforge/data_maps/entity_type/monster_room_mobs.json`，其对象结构如下：

```json5
{
    // 该生物相对于数据映射中其他生物的权重
    "weight": 100
}
```

示例：

```json5
{
    "values": {
        // 让鱿鱼以权重 100 出现在怪物房刷怪笼中
        "minecraft:squid": {
            "weight": 100
        }
    }
}
```

## `neoforge:parrot_imitations`

NeoForge 提供了一个数据映射，用于配置鹦鹉想模仿某个生物时发出的声音，替代 `Parrot#MOB_SOUND_MAP`（现在会被忽略）。该数据映射位于 `neoforge/data_maps/entity_type/parrot_imitations.json`，其对象结构如下：

```json5
{
    // 鹦鹉模仿该生物时会发出的声音 ID
    "sound": "minecraft:entity.parrot.imitate.creeper"
}
```

示例：

```json5
{
    "values": {
        // 让鹦鹉模仿悦灵时发出洞穴环境音
        "minecraft:allay": {
            "sound": "minecraft:ambient.cave"
        }
    }
}
```

## `neoforge:raid_hero_gifts`

NeoForge 提供了一个数据映射，用于配置具有某个 `VillagerProfession` 的村民在你阻止袭击后可能赠送的礼物，替代 `GiveGiftToHero#GIFTS`（现在会被忽略）。该数据映射位于 `neoforge/data_maps/villager_profession/raid_hero_gifts.json`，其对象结构如下：

```json5
{
    // 村民职业在袭击后会发放的战利品表 ID
    "loot_table": "minecraft:gameplay/hero_of_the_village/armorer_gift"
}
```

示例：

```json5
{
    "values": {
        "minecraft:armorer": {
            // 让盔甲匠向袭击英雄给予盔甲匠礼物战利品表
            "loot_table": "minecraft:gameplay/hero_of_the_village/armorer_gift"
        },
    }
}
```

## `neoforge:vibration_frequencies`

NeoForge 提供了一个数据映射，用于配置游戏事件发出的潜影贝振动频率，替代 `VibrationSystem#VIBRATION_FREQUENCY_FOR_EVENT`（现在会被忽略）。该数据映射位于 `neoforge/data_maps/game_event/vibration_frequencies.json`，其对象结构如下：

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
        // 让水中飞溅游戏事件在第二个频率上振动
        "minecraft:splash": {
            "frequency": 2
        }
    }
}
```
