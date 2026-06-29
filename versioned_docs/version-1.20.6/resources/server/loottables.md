# 战利品表 {#loot-tables}

战利品表是逻辑文件，用于规定各种动作或场景发生时应该执行什么。虽然原版系统只处理物品生成，但该系统可以扩展为执行任意数量的已定义动作。

## 数据驱动表 {#data-driven-tables}

原版中的大多数战利品表都通过 JSON 数据驱动。这意味着创建新的战利品表不一定需要 mod，只需要一个[数据包][datapack]。关于如何创建这些战利品表并将它们放入 mod 的 `resources` 文件夹，可以在 [Minecraft Wiki][wiki] 上找到完整说明。

## 使用战利品表 {#using-a-loot-table}

战利品表通过其 `ResourceKey<LootTable>` 引用，该键指向 `data/<namespace>/loot_tables/<path>.json`。可以使用 `ReloadableServerRegistries.Holder#getLootTable` 获取与该引用关联的 `LootTable`，其中 `ReloadableServerRegistries.Holder` 可通过 `MinecraftServer#reloadableRegistries` 获得。

战利品表总是基于给定参数生成。`LootParams` 包含表生成所在的关卡、用于影响生成结果的 luck、定义场景上下文的 `LootContextParam`，以及激活时应出现的任何动态信息。可以使用 `LootParams.Builder` 构建器的构造器创建 `LootParams`，并通过向 `LootParams$Builder#create` 传入 `LootContextParamSet` 来构建。

战利品表也可以有一些上下文。`LootContext` 接收已构建的 `LootParams`，并可以设置某个带种子的随机实例。上下文通过 `LootContext.Builder` 构建器创建，并通过向 `LootContext$Builder#create` 传入一个表示要使用的随机实例的可选 `ResourceLocation` 来构建。

可以使用 `LootTable` 的可用方法之一生成 `ItemStack`；这些方法可能接收 `LootParams` 或 `LootContext`：

方法              | 描述
:---:               | :---
`getRandomItemsRaw` | 消费战利品表生成的物品。除非你不希望应用[战利品修改器][glm]，否则不要使用此方法。
`getRandomItems`    | 返回战利品表生成的物品。
`fill`              | 用生成的战利品表填充容器。

:::note
战利品表是为生成物品而构建的，因此这些方法预期调用方会对 `ItemStack` 做一些处理。
:::

## 额外功能 {#additional-features}

NeoForge 为战利品表提供了一些额外行为，以便更精细地控制该系统。

### `LootTableLoadEvent`

`LootTableLoadEvent` 是一个在每次加载战利品表时触发的[事件][event]。如果该事件被取消，则会改为加载一个空战利品表。

:::info
**不要**通过此事件修改战利品表的掉落物。这类修改应使用[全局战利品修改器][glm]完成。
:::

### 战利品池名称 {#loot-pool-names}

可以使用 `name` 键为战利品池命名。任何未命名的战利品池都会以该池的哈希码作为名称，并带有 `custom#` 前缀。

```json5
// 对于某个战利品池
{
    "name": "example_pool", // 池将命名为 'example_pool'
    "rolls": {
        // ...
    },
    "entries": {
        // ...
    }
}
```

### 掠夺修改器 {#looting-modifiers}

除了抢夺附魔外，战利品表现在还会受到 NeoForge 事件总线上的 `LootingLevelEvent` 影响。

### 额外上下文参数 {#additional-context-parameters}

NeoForge 扩展了某些参数集合，以补足可能适用但缺失的上下文。`LootContextParamSets#CHEST` 现在允许 `LootContextParams#KILLER_ENTITY`，因为箱子矿车是可以被破坏（或“杀死”）的实体。`LootContextParamSets#FISHING` 也允许 `LootContextParams#KILLER_ENTITY`，因为鱼钩同样是实体，在玩家收回它时会被拉回（或“杀死”）。

### 烧炼产生多个物品 {#multiple-items-on-smelting}

使用 `SmeltItemFunction` 时，烧炼配方现在会返回结果中的实际物品数量，而不是单个烧炼物品。例如，如果某个烧炼配方返回 3 个物品且有 3 个掉落物，则结果会是 9 个烧炼物品，而不是 3 个。

### 战利品表 ID 条件 {#loot-table-id-condition}

NeoForge 添加了一个额外的 `LootItemCondition`，允许某些物品只为特定表生成。它通常用于[全局战利品修改器][glm]。

```json5
// 在某个战利品池或池条目中
{
    "conditions": [
        {
            "condition": "forge:loot_table_id",
            // 当战利品表是泥土的表时应用
            "loot_table_id": "minecraft:blocks/dirt"
        }
    ]
}
```

### 工具能否执行动作条件 {#can-tool-perform-action-condition}

NeoForge 添加了一个额外的 `LootItemCondition`，用于检查给定的 `LootContextParams#TOOL` 是否能够执行指定的 `ToolAction`。

```json5
// 在某个战利品池或池条目中
{
    "conditions": [
        {
            "condition": "forge:can_tool_perform_action",
            // 当工具能像斧头一样给原木去皮时应用
            "action": "axe_strip"
        }
    ]
}
```

[datapack]: https://minecraft.wiki/w/Data_pack
[wiki]: https://minecraft.wiki/w/Loot_table
[event]: ../../concepts/events.md#registering-an-event-handler
[glm]: ./glm.md
