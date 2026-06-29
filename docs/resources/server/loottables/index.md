# 战利品表

战利品表是用于定义随机掉落的 data 文件。战利品表可以被抽取，返回一组（可能为空的）物品堆叠。此过程的输出取决于（伪）随机性。战利品表位于 `data/<mod_id>/loot_table/<name>.json`。例如，泥土方块使用的战利品表 `minecraft:blocks/dirt` 位于 `data/minecraft/loot_table/blocks/dirt.json`。

Minecraft 在游戏中的多个位置使用战利品表，包括[方块][block]掉落、[实体][entity]掉落、箱子战利品、钓鱼战利品以及许多其他内容。战利品表如何被引用取决于上下文：

- 默认情况下，每个方块都会获得一个关联战利品表，位于 `<block_namespace>:blocks/<block_name>`。可以在方块的 `Properties` 上调用 `#noLootTable` 禁用它，这会导致不创建战利品表且方块不掉落任何内容；这主要用于类似空气的方块或技术性方块。
- 默认情况下，每个没有调用 `EntityType.Builder#noLootTable` 的实体（通常是 `MobCategory#MISC` 中的实体）都会获得一个关联战利品表，位于 `<entity_namespace>:entities/<entity_name>`。可以通过重写 `#getLootTable` 修改它。例如，羊使用它根据羊毛颜色抽取不同战利品表。
- 结构中的箱子会在其方块实体数据中指定战利品表。Minecraft 把所有箱子战利品表存储在 `minecraft:chests/<chest_name>`；建议 mod 遵循此做法，但不是必需的。
- 袭击后村民可能扔给玩家的礼物物品的战利品表定义在 [`neoforge:raid_hero_gifts` 数据映射][raidherogifts]中。
- 其他战利品表，例如钓鱼战利品表，会在需要时从 `level.getServer().reloadableRegistries().getLootTable(lootTableKey)` 获取。所有原版战利品表位置列表可在 `BuiltInLootTables` 中找到。

:::warning
通常只应为属于你 mod 的东西创建战利品表。若要修改现有战利品表，应改用[全局战利品修改器（GLM）][glm]。
:::

由于战利品表系统很复杂，战利品表由多个子系统组成，每个子系统都有不同用途。

## 战利品条目 {#loot-entry}

战利品条目（或战利品池条目）在代码中由抽象 `LootPoolEntryContainer` 类表示，是单个战利品元素。它可以指定一个或多个要掉落的物品。

战利品条目通常分为两组：singleton（通用超类为 `LootPoolSingletonContainer`）和 composite（通用超类为 `CompositeEntryBase`），其中 composite 由多个 singleton 组成。Minecraft 提供以下 singleton 类型：

- `minecraft:empty`：空战利品条目，表示没有物品。通过调用 `EmptyLootItem#emptyItem` 在代码中创建。
- `minecraft:item`：单个战利品物品条目，抽取时掉落指定物品。通过用所需物品调用 `LootItem#lootTableItem` 在代码中创建。
    - 设置堆叠大小、数据组件等可以使用战利品函数完成。
- `minecraft:tag`：标签条目，抽取时掉落指定标签中的所有物品。根据 boolean `expand` 属性值有两种变体。如果 `expand` 为 true，会为标签中的每个物品生成单独条目；否则使用一个条目掉落所有物品。通过调用 `TagEntry#tagContents`（`expand=false`）或 `TagEntry#expandTag`（`expand=true`）创建，两者都接收物品[标签键][tags]参数。
    - 例如，如果 `expand` 为 true 且标签为 `#minecraft:planks`，会为每种木板类型生成一个条目（也就是 11 个原版木板条目 + 每个 modded 木板一个条目），每个条目都有指定权重、质量和函数；而如果 `expand` 为 false，则使用一个掉落所有木板的单一条目。
- `minecraft:slots`：引用任意物品栏槽位（例如实体、物品等）的战利品条目。`minecraft:slot_range` 源可用于定位实体和方块实体，而 `minecraft:contents` 可用于定位带有基于内容的数据组件的物品，这些数据组件具有已定义并注册的 `ContainerComponentManipulator`。
- `minecraft:dynamic`：引用动态掉落的战利品条目。动态掉落是一个系统，用来向战利品表添加无法预先指定、而是在代码中添加的条目。动态掉落条目由一个 id 和实际添加物品的 `Consumer<ItemStack>` 组成。若要添加动态掉落条目，请指定一个带有所需 id 的 `minecraft:dynamic` 条目，然后在[战利品上下文][context]中添加对应 consumer。使用 `DynamicLoot#dynamicEntry` 创建。
- `minecraft:loot_table`：抽取另一个战利品表的战利品条目，会把该战利品表的结果作为单个条目添加。另一个战利品表可以通过 id 指定，也可以作为整体内联。代码中通过用 `Identifier` 参数调用 `NestedLootTable#lootTableReference` 创建，或通过用 `LootTable` 对象参数调用 `NestedLootTable#inlineLootTable` 创建内联战利品表。

Minecraft 提供以下 composite 类型：

- `minecraft:group`：包含其他战利品条目列表的战利品条目，这些条目会按顺序运行。代码中通过调用 `EntryGroup#list` 创建，或在另一个 `LootPoolSingletonContainer.Builder` 上调用 `#append` 并传入其他战利品条目 builder 创建。
- `minecraft:sequence`：类似 `minecraft:group`，但只要一个子条目失败，战利品条目就会停止运行，并丢弃之后所有条目。代码中通过调用 `SequentialEntry#sequential` 创建，或在另一个 `LootPoolSingletonContainer.Builder` 上调用 `#then` 并传入其他战利品条目 builder 创建。
- `minecraft:alternatives`：有点像 `minecraft:sequence` 的反面，但只要一个子条目成功，战利品条目就会停止运行（而不是失败时停止），并丢弃之后所有条目。代码中通过调用 `AlternativesEntry#alternatives` 创建，或在另一个 `LootPoolSingletonContainer.Builder` 上调用 `#otherwise` 并传入其他战利品条目 builder 创建。

通过通用 `LootPoolEntryContainer` 超类，它们都拥有 `conditions` 属性，该属性提供要应用到此战利品条目的[战利品条件][lootcondition]列表。如果某个条件失败，该条目会被视为不存在。

对于扩展 `LootPoolSingletonContainer` 的 singleton，它们还拥有：

- `weight`：权重值。默认为 1。用于某些物品应比其他物品更常见的情况。例如，给定两个战利品条目，一个权重为 3，一个权重为 1，则第一个条目有 75% 概率被选中，第二个条目有 25% 概率被选中。
- `quality`：质量值。默认为 0。如果非零，则在抽取战利品表时，此值会乘以 luck 值（在[战利品上下文][context]中设置）并加到权重上。
- `functions`：要应用到此战利品条目输出的一组[战利品函数][lootfunction]。

对于 modder，也可以定义[自定义战利品条目类型][customentry]。

## 战利品池 {#loot-pool}

战利品池本质上是一组战利品条目的列表。战利品表可以包含多个战利品池，每个战利品池都会独立于其他战利品池抽取。

战利品池可以包含以下内容：

- `entries`：战利品条目列表。
- `conditions`：要应用到此战利品池的一组[战利品条件][lootcondition]。如果某个条件失败，则不会抽取该战利品池的任何条目。
- `functions`：要应用到此战利品池所有战利品条目输出的一组[战利品函数][lootfunction]。
- `rolls` 和 `bonus_rolls`：两个数值提供器（继续阅读），它们共同决定此战利品池会被抽取多少次。公式为 rolls + bonus_rolls * luck，其中 luck 值在[战利品参数][parameters]中设置。
- `name`：战利品池名称。NeoForge 添加。可由 [GLM][glm] 使用。如果未指定，则为该战利品池的哈希码，并带有 `custom#` 前缀。

## 数值提供器 {#number-provider}

数值提供器是在数据包上下文中获取（伪）随机数的一种方式。它主要由战利品表使用，也用于其他上下文，例如世界生成。原版提供以下六种数值提供器：

- `minecraft:constant`：常量 float 值，在需要时舍入为整数。通过 `ConstantValue#exactly` 创建。
- `minecraft:uniform`：均匀分布的随机整数或 float 值，带有 min 和 max 值。min 和 max 之间所有值出现概率相同。通过 `UniformGenerator#between` 创建。
- `minecraft:binomial`：二项分布的随机整数值，带有 n 和 p 值。关于这些值含义的更多信息见[二项分布][binomial]。通过 `BinomialDistributionGenerator#binomial` 创建。
- `minecraft:score`：给定实体目标、分数名称和（可选）缩放值，获取实体目标的给定计分板值，并将其乘以给定缩放值（如果可用）。通过 `ScoreboardValue#fromScoreboard` 创建。
- `minecraft:storage`：命令存储中给定 nbt 路径处的值。通过 `new StorageValue` 创建。
- `minecraft:sum`：把其他数值提供器的值相加。通过 `new Sum` 创建。
- `minecraft:enchantment_level`：为每个附魔等级提供值的提供器。通过 `EnchantmentLevelProvider#forEnchantmentLevel` 创建，并提供 `LevelBasedValue`。有效的 `LevelBasedValue` 包括：
    - 简单常量值，不指定类型。通过 `LevelBasedValue#constant` 创建。
    - `minecraft:linear`：每个附魔等级线性增加的值，加上可选常量基础值。通过 `LevelBasedValue#perLevel` 创建。
    - `minecraft:levels_squared`：对附魔值平方，然后向其添加可选基础值。通过 `new LevelBasedValue.LevelsSquared` 创建。
    - `minecraft:fraction`：接受两个其他 `LevelBasedValue`，用它们创建分数。通过 `new LevelBasedValue.Fraction` 创建。
    - `minecraft:clamped`：接受另一个 `LevelBasedValue`，以及 min 和 max 值。使用另一个 `LevelBasedValue` 计算值并钳制结果。通过 `new LevelBasedValue.Clamped` 创建。
    - `minecraft:exponent`：接受两个其他 `LevelBasedValue`，把第一个值提升到第二个值的幂。通过 `new LevelBasedValue.Exponent` 创建。
    - `minecraft:lookup`：接受 `List<Float>` 和 fallback `LevelBasedValue`。在列表中查找要使用的值（等级 1 是列表中的第一个元素，等级 2 是第二个元素，依此类推），如果某等级的值缺失则使用 fallback 值。通过 `LevelBasedValue#lookup` 创建。
- `minecraft:environment_attribute`：获取当前位置或维度的环境属性数值。通过 `new EnvironmentAttributeValue` 创建。

如有需要，modder 也可以注册[自定义数值提供器][customnumber]和[自定义基于等级的值][customlevelbased]。

## 战利品参数 {#loot-parameters}

战利品参数在内部称为 `ContextKey<T>`，是抽取战利品表时提供给战利品表的参数，其中 `T` 是所提供参数的类型，例如 `BlockPos` 或 `Entity`。它们可由[战利品条件][lootcondition]和[战利品函数][lootfunction]使用。例如，`minecraft:killed_by_player` 战利品条件会检查是否存在 `minecraft:player` 参数。

Minecraft 提供以下战利品参数：

- `minecraft:this_entity`：与战利品表关联的实体，通常是被杀死的实体。通过 `LootContextParams.THIS_ENTITY` 访问。
- `minecraft:interacting_entity`：正在与战利品表交互的实体，例如挖掘方块的玩家。通过 `LootContextParams.INTERACTING_ENTITY` 访问。
- `minecraft:target_entity`：与战利品表关联的实体，通常是某次交互的目标。通过 `LootContextParams.TARGET_ENTITY` 访问。
- `minecraft:last_damage_player`：与战利品表关联的玩家，通常是最后攻击被杀死实体的玩家，即使该玩家击杀是间接的（例如玩家碰了一下实体，然后实体被尖刺杀死）。例如用于仅玩家击杀才掉落的内容。通过 `LootContextParams.LAST_DAMAGE_PLAYER` 访问。
- `minecraft:damage_source`：与战利品表关联的[伤害源][damagesource]，通常是杀死实体的伤害源。通过 `LootContextParams.DAMAGE_SOURCE` 访问。
- `minecraft:attacking_entity`：与战利品表关联的攻击实体，通常是实体的击杀者。通过 `LootContextParams.ATTACKING_ENTITY` 访问。
- `minecraft:direct_attacking_entity`：与战利品表关联的直接攻击实体。例如，如果攻击实体是骷髅，直接攻击实体就是箭。通过 `LootContextParams.DIRECT_ATTACKING_ENTITY` 访问。
- `minecraft:origin`：与战利品表关联的位置，例如战利品箱的位置。通过 `LootContextParams.ORIGIN` 访问。
- `minecraft:block_state`：与战利品表关联的方块状态，例如被破坏的方块状态。通过 `LootContextParams.BLOCK_STATE` 访问。
- `minecraft:block_entity`：与战利品表关联的方块实体，例如与被破坏方块关联的方块实体。例如潜影盒用它把物品栏保存到掉落物品中。通过 `LootContextParams.BLOCK_ENTITY` 访问。
- `minecraft:tool`：与战利品表关联的物品实例，例如用于破坏方块的物品。它不一定是工具。通过 `LootContextParams.TOOL` 访问。
- `minecraft:explosion_radius`：当前上下文中的爆炸半径。主要用于对掉落物应用爆炸衰减。通过 `LootContextParams.EXPLOSION_RADIUS` 访问。
- `minecraft:enchantment_level`：附魔等级，由附魔逻辑使用。通过 `LootContextParams.ENCHANTMENT_LEVEL` 访问。
- `minecraft:enchantment_active`：所用物品是否具有附魔，例如用于精准采集检查。通过 `LootContextParams.ENCHANTMENT_ACTIVE` 访问。
- `minecraft:additional_cost_component_allowed`：允许村民交易在交易元数据需要时产生额外成本。

自定义战利品参数可以通过用所需 id 调用 `new ContextKey<T>` 创建。由于它们只是资源位置包装器，不需要注册。

### 实体目标 {#entity-targets}

实体目标是战利品条件和函数中使用的类型，在代码中由 `LootContext.EntityTarget` 枚举表示。它们用于指定在条件或函数上下文中要查询的实体战利品参数。有效值为：

- `"this"` 或 `LootContext.EntityTarget.THIS`：表示 `"minecraft:this_entity"` 参数。
- `"attacker"` 或 `LootContext.EntityTarget.ATTACKER`：表示 `"minecraft:attacking_entity"` 参数。
- `"direct_attacker"` 或 `LootContext.EntityTarget.DIRECT_ATTACKER`：表示 `"minecraft:direct_attacking_entity"` 参数。
- `"attacking_player"` 或 `LootContext.EntityTarget.ATTACKING_PLAYER`：表示 `"minecraft:last_damage_player"` 参数。
- `"target_entity"` 或 `LootContext.EntityTarget.TARGET_ENTITY`：表示 `"minecraft:target_entity"` 参数。
- `"interacting_entity"` 或 `LootContext.EntityTarget.INTERACTING_ENTITY`：表示 `"minecraft:interacting_entity"` 参数。

例如，`minecraft:entity_properties` 战利品条件接受实体目标，以允许检查所有四个战利品参数，如果这正是你（作为战利品表作者）需要的。

### 战利品参数集合

战利品参数集合，也称为战利品表类型，在代码中称为 `ContextKeySet`，是一组必需和可选战利品参数。尽管名字里有 set，它们不是 `Set`（甚至不是 `Collection`）。相反，它们是两个 `Set<ContextKey<?>>` 的包装器，一个保存必需参数（`#required`），一个保存可选参数（`#allowed`）。它们用于验证战利品参数使用者只使用预期可用的参数，并验证抽取表时必需参数是否存在。除此之外，它们也用于进度和附魔逻辑。

原版提供以下战利品参数集合（必需参数为**粗体**，可选参数为_斜体_；代码内名称是 `LootContextParamSets` 中的常量）：

| ID                               | 代码内名称             | 指定的战利品参数                                                                                                                                                                                                                                                                                                         | 用途                                  |
|----------------------------------|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| `minecraft:empty`                | `EMPTY`                | n/a                                                                                                                                                                                                                                                                                                                      | fallback 用途。                       |
| `minecraft:generic`              | `ALL_PARAMS`           | **`minecraft:origin`**, **`minecraft:tool`**, **`minecraft:block_state`**, **`minecraft:block_entity`**, **`minecraft:explosion_radius`**, **`minecraft:this_entity`**, **`minecraft:damage_source`**, **`minecraft:attacking_entity`**, **`minecraft:direct_attacking_entity`**, **`minecraft:last_damage_player`** | 验证。                                |
| `minecraft:command`              | `COMMAND`              | **`minecraft:origin`**, _`minecraft:this_entity`_                                                                                                                                                                                                                                                                        | 命令。                                |
| `minecraft:selector`             | `SELECTOR`             | **`minecraft:origin`**, _`minecraft:this_entity`_                                                                                                                                                                                                                                                                        | 命令中的实体选择器。                  |
| `minecraft:villager_trade`       | `VILLAGER_TRADE`       | **`minecraft:origin`**, **`minecraft:this_entity`**, **`minecraft:additional_cost_component_allowed`**                                                                                                                                                                                                                    | 村民交易。                            |
| `minecraft:block`                | `BLOCK`                | **`minecraft:origin`**, **`minecraft:tool`**, **`minecraft:block_state`**, _`minecraft:block_entity`_, _`minecraft:explosion_radius`_, _`minecraft:this_entity`_                                                                                                                                                         | 方块破坏。                            |
| `minecraft:block_use`            | `BLOCK_USE`            | **`minecraft:origin`**, **`minecraft:block_state`**, **`minecraft:this_entity`**                                                                                                                                                                                                                                         | 原版未使用。                          |
| `minecraft:block_interact`       | `BLOCK_INTERACT`       | **`minecraft:block_state`**, _`minecraft:block_entity`_, _`minecraft:interacting_entity`_, _`minecraft:tool`_                                                                                                                                                                                                            | 方块交互。                            |
| `minecraft:hit_block`            | `HIT_BLOCK`            | **`minecraft:origin`**, **`minecraft:enchantment_level`**, **`minecraft:block_state`**, **`minecraft:this_entity`**                                                                                                                                                                                                      | 引雷附魔。                            |
| `minecraft:chest`                | `CHEST`                | **`minecraft:origin`**, _`minecraft:this_entity`_, _`minecraft:attacking_entity`_                                                                                                                                                                                                                                        | 战利品箱及类似容器、战利品箱矿车。    |
| `minecraft:archaeology`          | `ARCHAEOLOGY`          | **`minecraft:origin`**, **`minecraft:this_entity`**, **`minecraft:tool`**                                                                                                                                                                                                                                                | 考古。                                |
| `minecraft:vault`                | `VAULT`                | **`minecraft:origin`**, _`minecraft:this_entity`_, _`minecraft:tool`_                                                                                                                                                                                                                                                    | 试炼密室宝库奖励。                    |
| `minecraft:entity`               | `ENTITY`               | **`minecraft:origin`**, **`minecraft:this_entity`**, **`minecraft:damage_source`**, _`minecraft:attacking_entity`_, _`minecraft:direct_attacking_entity`_, _`minecraft:last_damage_player`_                                                                                                                             | 实体击杀。                            |
| `minecraft:entity_interact`      | `ENTITY_INTERACT`      | **`minecraft:target_entity`**, **`minecraft:tool`**, _`minecraft:interacting_entity`_                                                                                                                                                                                                                                    | 实体交互。                            |
| `minecraft:shearing`             | `SHEARING`             | **`minecraft:origin`**, **`minecraft:this_entity`**, **`minecraft:tool`**                                                                                                                                                                                                                                                | 剪实体，例如羊。                      |
| `minecraft:equipment`            | `EQUIPMENT`            | **`minecraft:origin`**, **`minecraft:this_entity`**                                                                                                                                                                                                                                                                      | 实体装备，例如僵尸。                  |
| `minecraft:gift`                 | `GIFT`                 | **`minecraft:origin`**, **`minecraft:this_entity`**                                                                                                                                                                                                                                                                      | 袭击英雄礼物。                        |
| `minecraft:barter`               | `PIGLIN_BARTER`        | **`minecraft:this_entity`**                                                                                                                                                                                                                                                                                              | 猪灵以物易物。                        |
| `minecraft:fishing`              | `FISHING`              | **`minecraft:origin`**, **`minecraft:tool`**, _`minecraft:this_entity`_, _`minecraft:attacking_entity`_                                                                                                                                                                                                                  | 钓鱼。                                |
| `minecraft:enchanted_item`       | `ENCHANTED_ITEM`       | **`minecraft:tool`**, **`minecraft:enchantment_level`**                                                                                                                                                                                                                                                                  | 多种附魔。                            |
| `minecraft:enchanted_entity`     | `ENCHANTED_ENTITY`     | **`minecraft:origin`**, **`minecraft:enchantment_level`**, **`minecraft:this_entity`**                                                                                                                                                                                                                                   | 多种附魔。                            |
| `minecraft:enchanted_damage`     | `ENCHANTED_DAMAGE`     | **`minecraft:origin`**, **`minecraft:enchantment_level`**, **`minecraft:this_entity`**, **`minecraft:damage_source`**, _`minecraft:attacking_entity`_, _`minecraft:direct_attacking_entity`_                                                                                                                            | 伤害和防护附魔。                      |
| `minecraft:enchanted_location`   | `ENCHANTED_LOCATION`   | **`minecraft:origin`**, **`minecraft:enchantment_level`**, **`minecraft:enchantment_active`**, **`minecraft:this_entity`**                                                                                                                                                                                               | 冰霜行者和灵魂疾行附魔。              |
| `minecraft:advancement_entity`   | `ADVANCEMENT_ENTITY`   | **`minecraft:origin`**, **`minecraft:this_entity`**                                                                                                                                                                                                                                                                      | 多种[进度条件][advancement]。         |
| `minecraft:advancement_location` | `ADVANCEMENT_LOCATION` | **`minecraft:origin`**, **`minecraft:tool`**, **`minecraft:block_state`**, **`minecraft:this_entity`**                                                                                                                                                                                                                   | 多种[进度触发器][advancement]。       |
| `minecraft:advancement_reward`   | `ADVANCEMENT_REWARD`   | **`minecraft:origin`**, **`minecraft:this_entity`**                                                                                                                                                                                                                                                                      | [进度奖励][advancement]。             |

### 战利品上下文 {#loot-context}

战利品上下文是一个包含抽取战利品表所需情境信息的对象。信息包括：

- 抽取战利品表所在的 `ServerLevel`。通过 `#getLevel` 获取。
- 用于抽取战利品表的 `RandomSource`。通过 `#getRandom` 获取。
- 战利品参数。使用 `#hasParameter` 检查是否存在，使用 `#getParameter` 获取单个参数。
- luck 值，用于计算 bonus rolls 和 quality 值。通常由实体的 luck 属性填充。通过 `#getLuck` 获取。
- 动态掉落 consumer。更多信息见[上文][entry]。通过 `#addDynamicDrops` 设置。没有可用 getter。

## 战利品表 {#loot-table}

结合前面所有元素，我们最终得到战利品表。战利品表 JSON 可以指定以下值：

- `pools`：战利品池列表。
- `neoforge:conditions`：[数据加载条件][conditions]列表。**警告：这些是数据加载条件，不是[战利品条件][lootcondition]！**
- `functions`：要应用到此战利品表所有战利品条目输出的一组[战利品函数][lootfunction]。
- `type`：战利品参数集合，用于验证战利品参数是否正确使用。可选；如果缺失，则跳过验证。
- `random_sequence`：此战利品表的随机序列，形式为资源位置。随机序列由 `Level` 提供，并用于在相同条件下保持战利品表抽取一致。这通常使用战利品表的位置。

示例战利品表可具有以下格式：

```json5
{
    "type": "chest", // 战利品参数集合
    "neoforge:conditions": [
        // 数据加载条件
    ],
    "functions": [
        // 表级战利品函数
    ],
    "pools": [ // 战利品池列表
        {
            "rolls": 1, // 战利品表抽取次数，这里使用 5 会从池中产生 5 个结果
            "bonus_rolls": 0.5, // bonus roll 数量
            "name": "my_pool",
            "conditions": [
                // 池级战利品条件
            ],
            "functions": [
                // 池级战利品函数
            ],
            "entries": [ // 战利品表条目列表
                {
                    "type": "minecraft:item", // 战利品条目类型
                    "name": "minecraft:dirt", // 类型特定属性，例如物品名称
                    "weight": 3, // 条目的权重
                    "quality": 1, // 条目的质量
                    "conditions": [
                        // 条目级战利品条件
                    ],
                    "functions": [
                        // 条目级战利品函数
                    ]
                }
            ]
        }
    ]
}
```

## 抽取战利品表

若要抽取战利品表，我们需要两样东西：战利品表本身和战利品上下文。

先从获取战利品表本身开始。可以使用 `level.getServer().reloadableRegistries().getLootTable(lootTableId)` 获取战利品表。由于战利品数据只能通过服务端获得，此逻辑必须运行在[逻辑服务端][sides]，而不是逻辑客户端。

:::tip
Minecraft 的内置战利品表 ID 可在 `BuiltInLootTables` 类中找到。方块战利品表可以通过 `BlockBehaviour#getLootTable` 获取，实体战利品表可以通过 `EntityType#getDefaultLootTable` 或 `Entity#getLootTable` 获取。
:::

现在有了战利品表，接下来构建参数集合。首先创建 `LootParams.Builder` 实例：

```java
// 确保你在服务端，否则强制转换会失败。
LootParams.Builder builder = new LootParams.Builder((ServerLevel) level);
```

然后可以像这样添加战利品上下文参数：

```java
// 使用你需要的任何上下文参数和值。原版参数可在 LootContextParams 中找到。
builder.withParameter(LootContextParams.ORIGIN, position);
// 此变体可以接受 null 作为值，在这种情况下，该参数的现有值会被移除。
builder.withOptionalParameter(LootContextParams.ORIGIN, null);
// 添加动态掉落。
builder.withDynamicDrop(Identifier.fromNamespaceAndPath("examplemod", "example_dynamic_drop"), stackAcceptor -> {
    // 这里放一些逻辑
});
// 设置 luck 值。假设可以访问玩家。没有玩家的上下文应在这里使用 0。
builder.withLuck(player.getLuck());
```

最后，可以从 builder 创建 `LootParams`，并用它们抽取战利品表：

```java
// 如果需要，在这里指定战利品上下文参数集合。
LootParams params = builder.create(LootContextParamSets.EMPTY);
// 获取战利品表。
LootTable table = level.getServer().reloadableRegistries().getLootTable(location);
// 实际抽取战利品表。
List<ItemStack> list = table.getRandomItems(params);
// 如果你正在为容器内容抽取战利品表，例如战利品箱，请改用这个。
// 此方法会正确处理把战利品物品分配到容器中。
List<ItemStack> containerList = table.fill(container, params, someSeed);
```

:::danger
`LootTable` 还暴露了名为 `#getRandomItemsRaw` 的方法。与各种 `#getRandomItems` 变体不同，`#getRandomItemsRaw` 方法不会应用[全局战利品修改器][glm]。只有在你知道自己在做什么时才使用此方法。
:::

## 数据生成 {#datagen}

战利品表可以通过注册 `LootTableProvider` 并在构造函数中提供 `LootTableSubProvider` 列表进行 [datagen][datagen]：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void onGatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，请先调用 event.createDatapackRegistryObjects(...)

    event.createProvider((output, lookupProvider) -> new LootTableProvider(
        output,
        // 必需表资源位置集合。稍后会验证它们是否存在。
        // 通常不建议 mod 验证存在性，
        // 因此我们传入空集合。
        Set.of(),
        // 子提供器条目列表。这里应使用哪些值见下文。
        List.of(...),
        // 注册表访问
        lookupProvider
    ));
}
```

### `LootTableSubProvider`

`LootTableSubProvider` 是实际生成发生的位置。首先，实现 `LootTableSubProvider` 并重写 `#generate`：

```java
public class MyLootTableSubProvider implements LootTableSubProvider {
    // 参数由 lambda 提供（见下文）。可以存储并用于查找其他注册表条目。
    public MyLootTableSubProvider(HolderLookup.Provider lookupProvider) {
        // 把 lookupProvider 存储在字段中
    }

    @Override
    public void generate(BiConsumer<ResourceKey<LootTable>, LootTable.Builder> consumer) {
        // LootTable.lootTable() 返回一个可向其添加战利品表的战利品表 builder。
        consumer.accept(
                ResourceKey.create(
                    Registries.LOOT_TABLE,
                    Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "example_loot_table")
                ),
                LootTable.lootTable()
                // 添加表级战利品函数。此示例使用数值提供器（见下文）。
                .apply(SetItemCountFunction.setCount(ConstantValue.exactly(5)))
                // 添加战利品池。
                .withPool(LootPool.lootPool()
                        // 添加池级函数，类似上方。
                        .apply(...)
                        // 添加池级条件。此示例只在下雨时抽取该池。
                        .when(WeatherCheck.weather().setRaining(true))
                        // 分别设置 rolls 和 bonus rolls 数量。
                        // 这两个方法都使用数值提供器。
                        .setRolls(UniformGenerator.between(5, 9))
                        .setBonusRolls(ConstantValue.exactly(1))
                        // 添加战利品条目。此示例返回物品战利品条目。更多战利品条目见下文。
                        .add(LootItem.lootTableItem(Items.DIRT))
                )
        );
    }
}
```

有了战利品表子提供器后，像这样把它添加到战利品提供器构造函数：

```java
new LootTableProvider(output, Set.of(), List.of(
        new SubProviderEntry(
                // 对子提供器构造函数的引用。
                // 这是 Function<HolderLookup.Provider, ? extends LootTableSubProvider>。
                MyLootTableSubProvider::new,
                // 关联的战利品上下文集合。如果不确定使用什么，就使用 empty。
                LootContextParamSets.EMPTY
        ),
        // 这里放其他子提供器（如适用）
    ), lookupProvider
);
```

### `BlockLootSubProvider`

`BlockLootSubProvider` 是一个抽象辅助类，包含许多用于创建常见方块战利品表的辅助方法，例如单物品掉落（`#createSingleItemTable`）、掉落创建表的方块（`#dropSelf`）、仅精准采集掉落（`#createSilkTouchOnlyTable`）、类似台阶方块的掉落（`#createSlabItemTable`）等等。遗憾的是，为 modded 用法设置 `BlockLootSubProvider` 需要更多样板代码：

```java
public class MyBlockLootSubProvider extends BlockLootSubProvider {
    // 如果此类是你的战利品表提供器的内部类，构造函数可以是 private。
    // 参数由 LootTableProvider 构造函数中的 lambda 提供。
    public MyBlockLootSubProvider(HolderLookup.Provider lookupProvider) {
        // 第一个参数是我们正在为其创建战利品表的方块集合。我们不硬编码，
        // 而是使用方块注册表，并在这里传入空集合。
        // 第二个参数是功能标志集合，除非你添加自定义标志（超出本文范围），
        // 否则这是默认标志。
        super(Set.of(), FeatureFlags.DEFAULT_FLAGS, lookupProvider);
    }

    // 此 Iterable 的内容用于验证。
    // 这里返回我们方块注册表值的 Iterable。
    @Override
    protected Iterable<Block> getKnownBlocks() {
        // 我们的 DeferredRegister 内容。
        return MyRegistries.BLOCK_REGISTRY.getEntries()
                .stream()
                // 在这里转换为 Block，否则它会是 ? extends Block，Java 会抱怨。
                .map(e -> (Block) e.value())
                .toList();
    }

    // 实际添加我们的战利品表。
    @Override
    protected void generate() {
        // 等价于调用 add(MyBlocks.EXAMPLE_BLOCK.get(), createSingleItemTable(MyBlocks.EXAMPLE_BLOCK.get()));
        this.dropSelf(MyBlocks.EXAMPLE_BLOCK.get());
        // 添加仅精准采集的战利品表。
        this.add(MyBlocks.EXAMPLE_SILK_TOUCHABLE_BLOCK.get(),
                this.createSilkTouchOnlyTable(MyBlocks.EXAMPLE_SILK_TOUCHABLE_BLOCK.get()));
        // 这里放其他战利品表添加
    }
}
```

然后像其他子提供器一样，把我们的子提供器添加到战利品表提供器构造函数：

```java
new LootTableProvider(output, Set.of(), List.of(new SubProviderEntry(
        MyBlockLootTableSubProvider::new,
        LootContextParamSets.BLOCK // 在这里使用 BLOCK 是合理的
    )), lookupProvider
);
```

### `EntityLootSubProvider`

类似 `BlockLootSubProvider`，`EntityLootSubProvider` 提供许多用于实体战利品表生成的辅助方法。也类似 `BlockLootSubProvider`，我们必须提供一个该提供器已知实体的 `Stream<EntityType<?>>`（而不是之前使用的 `Iterable<Block>`）。总体来说，我们的实现非常类似 `BlockLootSubProvider`，只是把每个提到的方块换成实体类型：

```java
public class MyEntityLootSubProvider extends EntityLootSubProvider {
    public MyEntityLootSubProvider(HolderLookup.Provider lookupProvider) {
        // 与方块不同，我们不提供已知实体类型集合。原版改为在这里使用自定义检查。
        super(FeatureFlags.DEFAULT_FLAGS, lookupProvider);
    }

    // 此类使用 Stream 而不是 Iterable，因此需要稍微调整。
    @Override
    protected Stream<EntityType<?>> getKnownEntityTypes() {
        return MyRegistries.ENTITY_TYPES.getEntries()
                .stream()
                .map(e -> (EntityType<?>) e.value());
    }

    @Override
    protected void generate() {
        this.add(MyEntities.EXAMPLE_ENTITY.get(), LootTable.lootTable());
        // 这里放其他战利品表添加
    }
}
```

同样，然后把我们的子提供器添加到战利品表提供器构造函数：

```java
new LootTableProvider(output, Set.of(), List.of(new SubProviderEntry(
        MyEntityLootTableSubProvider::new,
        LootContextParamSets.ENTITY
    )), lookupProvider
);
```

[advancement]: ../advancements.md
[binomial]: https://en.wikipedia.org/wiki/Binomial_distribution
[block]: ../../../blocks/index.md
[conditions]: ../conditions.md
[context]: #loot-context
[customentry]: custom.md#custom-loot-entry-types
[customlevelbased]: custom.md#custom-level-based-values
[customnumber]: custom.md#custom-number-providers
[damagesource]: ../damagetypes.md#creating-and-using-damage-sources
[datagen]: ../../index.md#data-generation
[entity]: ../../../entities/index.md
[entry]: #loot-entry
[glm]: glm.md
[lootcondition]: lootconditions.md
[lootfunction]: lootfunctions.md
[parameters]: #loot-parameters
[raidherogifts]: ../datamaps/builtin.md#neoforgeraid_hero_gifts
[sides]: ../../../concepts/sides.md
[tags]: ../tags.md
