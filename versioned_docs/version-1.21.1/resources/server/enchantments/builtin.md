import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 内置附魔效果组件

原版 Minecraft 为[附魔][enchantment]定义提供了许多不同类型的附魔效果组件。本文会解释每一种组件，包括它们的用法和代码内定义。

## 值效果组件

_另请参阅 Minecraft Wiki 上的 [Value Effect Components]_

值效果组件用于会改变游戏中某处数值的附魔，并由 `EnchantmentValueEffect` 类实现。如果某个值被多个值效果组件修改（例如被多个附魔修改），它们的效果都会应用。

值效果组件可以设置为对给定值使用以下任意操作：
- `minecraft:set`：覆盖给定的基于等级的值。
- `minecraft:add`：把指定的基于等级的值添加到旧值上。
- `minecraft:all_of`：接受其他值效果列表，并按声明顺序应用它们。
- `minecraft:multiply`：把指定的基于等级的因子乘到旧值上。
- `minecraft:remove_binomial`：使用二项分布抽取给定的（基于等级的）概率。如果成功，从值中减去 1。注意，许多值实际上是标志，1 表示完全开启，0 表示完全关闭。
- `minecraft:exponential`：抽取给定的（基于等级的）底数和（基于等级的）指数，然后计算底数的该指数次幂。把结果乘到旧值上。

锋利附魔使用 `minecraft:damage` 这个值效果组件来实现其效果，如下：

<Tabs>
<TabItem value="sharpness.json" label="JSON">

```json5
"effects": {
    // 此效果组件的类型是 "minecraft:damage"。
    // 这意味着效果会修改武器伤害。
    // 更多效果组件类型列表见下文。
    "minecraft:damage": [
        {
            // 要应用的值效果。
            // 在此情况下，因为只有一个，所以这个值效果就命名为 "effect"。
            "effect": {
                // 要使用的值效果类型。此处为 "minecraft:add"，因此下方给出的值
                // 会添加到武器伤害值上。
                "type": "minecraft:add",

                // value 块。此处的值是 LevelBasedValue，从 1 开始，并且每个附魔等级增加 0.5。
                "value": {
                    "type": "minecraft:linear",
                    "base": 1.0,
                    "per_level_above_first": 0.5
                }
            }
        }
    ]
}
```

</TabItem>
<TabItem value="sharpness.datagen" label="数据生成">

```java
// 在数据生成期间传入 Enchantment 的 'effects'
// 查看附魔条目的数据生成章节以了解更多
DataComponentMap.builder().set(
    // 选择 "minecraft:damage" 组件。
    EnchantmentEffectComponents.DAMAGE,

    // 构造一个没有任何要求的 conditional AddValue 列表，列表中只有一个元素。
    List.of(new ConditionalEffect<>(
        new AddValue(LevelBasedValue.perLevel(1.0F, 0.5F)),
        Optional.empty()))
).build()
```

</TabItem>
</Tabs>

`value` 块内的对象是 [LevelBasedValue]，可用于创建效果强度会随等级变化的值效果组件。

`EnchantmentValueEffect#process` 方法可用于根据提供的数值操作调整值，如下：

```java
// `valueEffect` 是 EnchantmentValueEffect 实例。
// `enchantLevel` 是表示附魔等级的整数
float baseValue = 1.0;
float modifiedValue = valueEffect.process(enchantLevel, server.random, baseValue);
```

### 原版附魔值效果组件类型

#### 定义为 `DataComponentType<EnchantmentValueEffect>`

- `minecraft:crossbow_charge_time`：修改此弩的拉弦时间，单位为秒。由快速装填使用。
- `minecraft:trident_spin_attack_strength`：修改三叉戟旋身攻击的“强度”（见 `TridentItem#releaseUsing`）。由激流使用。

#### 定义为 `DataComponentType<List<ConditionalEffect<EnchantmentValueEffect>>>`

盔甲相关：
- `minecraft:armor_effectiveness`：以 0（无防护）到 1（正常防护）的尺度决定盔甲对该武器的有效性。由破甲使用。
- `minecraft:damage_protection`：每“点”伤害减免会在持有此物品时减少 4% 受到的伤害，最大减少 80%。由爆炸保护、摔落保护、火焰保护、保护和弹射物保护使用。

攻击相关：
- `minecraft:damage`：修改此武器的攻击伤害。由锋利、穿刺、节肢杀手、力量和亡灵杀手使用。
- `minecraft:smash_damage_per_fallen_block`：为重锤添加每下落方块的伤害。由致密使用。
- `minecraft:knockback`：修改持有此武器时造成的击退量，以游戏单位衡量。由击退和冲击使用。
- `minecraft:mob_experience`：修改击杀 mob 的经验数量。未使用。

耐久相关：
- `minecraft:item_damage`：修改物品受到的耐久损伤。低于 1 的值表现为物品受到损伤的概率。由耐久使用。
- `minecraft:repair_with_xp`：使物品使用获得的 XP 修复自身，并决定修复效果。由经验修补使用。

弹射物相关：
- `minecraft:ammo_use`：修改发射弓或弩时使用的弹药数量。该值会被钳制为整数，因此低于 1 的值会导致弹药使用量为 0。由无限使用。
- `minecraft:projectile_piercing`：修改此武器发射的弹射物穿透实体数量。由穿透使用。
- `minecraft:projectile_count`：修改射出此弓时生成的弹射物数量。由多重射击使用。
- `minecraft:projectile_spread`：修改弹射物相对发射方向的最大散布角度，以度为单位。由多重射击使用。
- `minecraft:trident_return_acceleration`：使三叉戟返回其所有者，并修改返回过程中施加到此三叉戟的加速度。由忠诚使用。

其他：
- `minecraft:block_experience`：修改破坏方块获得的 XP 数量。由精准采集使用。
- `minecraft:fishing_time_reduction`：减少使用此钓竿钓鱼时浮漂下沉所需时间，单位为秒。由饵钓使用。
- `minecraft:fishing_luck_bonus`：修改钓鱼战利品表中使用的[幸运][luck]数量。由海之眷顾使用。

#### 定义为 `DataComponentType<List<TargetedConditionalEffect<EnchantmentValueEffect>>>`

- `minecraft:equipment_drops`：修改被此武器杀死的实体掉落装备的概率。由抢夺使用。

## 基于位置的效果组件

_另请参阅 Minecraft Wiki 上的 [Location Based Effect Components]_

基于位置的效果组件是实现 `EnchantmentLocationBasedEffect` 的组件。这些组件定义需要知道附魔持有者在 level 中位置的动作。它们使用两个主要方法：`EnchantmentEntityEffect#onChangedBlock`，在附魔物品被装备以及持有者改变其 `BlockPos` 时调用；以及 `onDeactivate`，在附魔物品被移除时调用。

下面是一个使用 `minecraft:attributes` 位置效果组件类型修改持有者实体 scale 的示例：

<Tabs>
<TabItem value="attribute.json" label="JSON">

```json5
// 类型是 "minecraft:attributes"（下文描述）。
// 简而言之，它会应用属性修改器。
"minecraft:attributes": [
    {
        // 此 "amount" 块是 LevelBasedValue。
        "amount": {
            "type": "minecraft:linear",
            "base": 1,
            "per_level_above_first": 1
        },

        // 要修改哪个属性。此处修改 "minecraft:scale"
        "attribute": "minecraft:scale",
        // 此属性修改器的唯一标识符。不应与其他标识符重叠，但不需要注册。
        "id": "examplemod:enchantment.size_change",
        // 要对属性使用哪种操作。可以是 "add_value"、"add_multiplied_base" 或 "add_multiplied_total"。
        "operation": "add_value"
    }
],
```

</TabItem>
<TabItem value="attribute.datagen" label="数据生成">

```java
// 在数据生成期间传入 Enchantment 的 effects
DataComponentMap.builder().set(
    // 指定 "minecraft:attributes" 组件类型。
    EnchantmentEffectComponents.ATTRIBUTES,

    // 此组件接收这些 EnchantmentAttributeEffect 对象的列表。
    List.of(new EnchantmentAttributeEffect(
        Identifier.fromNamespaceAndPath("examplemod", "enchantment.size_change"),
        Attributes.SCALE,
        LevelBasedValue.perLevel(1F, 1F),
        AttributeModifier.Operation.ADD_VALUE
    ))
).build()
```


</TabItem>
</Tabs>

原版添加了以下基于位置的事件：

- `minecraft:all_of`：按顺序运行实体效果列表。
- `minecraft:apply_mob_effect`：向受影响 mob 应用[生物效果][mob effect]。
- `minecraft:attribute`：向附魔持有者应用[属性修改器][attribute modifier]。
- `minecraft:change_item_damage`：损伤此物品的耐久。
- `minecraft:damage_entity`：对受影响实体造成伤害。如果处于攻击上下文，会与攻击伤害叠加。
- `minecraft:explode`：召唤爆炸。
- `minecraft:ignite`：点燃实体。
- `minecraft:apply_impulse`：向实体应用指定速度（拆分为方向、坐标和幅度）。
- `minecraft:apply_exhaustion`：向玩家添加指定数量的食物消耗。
- `minecraft:play_sound`：播放指定声音。
- `minecraft:replace_block`：替换给定偏移处的方块。
- `minecraft:replace_disk`：替换一片圆盘状方块。
- `minecraft:run_function`：运行指定[数据包函数][datapack function]。
- `minecraft:set_block_properies`：修改指定方块的方块状态属性。
- `minecraft:spawn_particles`：生成粒子。
- `minecraft:summon_entity`：召唤实体。

### 原版基于位置的效果组件类型

#### 定义为 `DataComponentType<List<ConditionalEffect<EnchantmentLocationBasedEffect>>>`

- `minecraft:location_changed`：当持有者的方块位置变化以及此物品被装备时运行基于位置的效果。由冰霜行者和灵魂疾行使用。

#### 定义为 `DataComponentType<List<EnchantmentAttributeEffect>>`

- `minecraft:attributes`：向持有者应用属性修改器，并在附魔物品不再装备时移除它。

## 实体效果组件

_另请参阅 Minecraft Wiki 上的 [Entity Effect Components]。_

实体效果组件是实现 `EnchantmentEntityEffect` 的组件，后者是 `EnchantmentLocationBasedEffect` 的子类型。它们会覆盖 `EnchantmentLocationBasedEffect#onChangedBlock`，改为运行 `EnchantmentEntityEffect#apply`；根据组件的具体类型，这个 `apply` 方法也会在代码库中的其他位置被直接调用。这允许效果发生，而不必等待持有者的方块位置改变。

所有类型的基于位置效果组件也都是有效的实体效果组件类型，但 `minecraft:attribute` 除外，它只注册为基于位置的效果组件。

下面是火焰附加附魔中一个此类组件的 JSON 定义示例：

<Tabs>
<TabItem value="fire.json" label="JSON">

```json5
// 此组件的类型是 "minecraft:post_attack"（见下文）。
"minecraft:post_attack": [
    {
        // 决定攻击的 "victim"、"attacker" 或 "damaging entity"（若有弹射物则为弹射物，否则为攻击者）谁接收效果。
        "affected": "victim",
        
        // 决定要应用哪个附魔实体效果。
        "effect": {
            // 此效果类型为 "minecraft:ignite"。
            "type": "minecraft:ignite",
            // "minecraft:ignite" 需要一个 LevelBasedValue，作为实体被点燃多久的持续时间。
            "duration": {
                "type": "minecraft:linear",
                "base": 4.0,
                "per_level_above_first": 4.0
            }
        },

        // 决定谁（"victim"、"attacker" 或 "damaging entity"）必须拥有该附魔才能使其生效。
        "enchanted": "attacker",

        // 控制效果是否应用的可选 predicate。
        "requirements": {
            "condition": "minecraft:damage_source_properties",
            "predicate": {
                "is_direct": true
            }
        }
    }
]
```

</TabItem>
<TabItem value="fire.datagen" label="数据生成">

```java
// 在数据生成期间传入 Enchantment 的 effects
DataComponentMap.builder().set(
    // 指定 "minecraft:post_attack" 组件类型。
    EnchantmentEffectComponents.POST_ATTACK,

    // 定义此组件的数据。在此情况下，是一个 TargetedConditionalEffect 的列表。
    List.of(
        new TargetedConditionalEffect<>(

            // 决定 "enchanted" 字段。
            EnchantmentTarget.ATTACKER,

            // 决定 "affected" 字段。
            EnchantmentTarget.VICTIM,

            // 附魔实体效果。
            new Ignite(LevelBasedValue.perLevel(4.0F, 4.0F)),

            // "requirements" 子句。
            // 在此情况下，唯一启用的可选部分是 isDirect boolean 标记。
            Optional.of(
                new DamageSourceCondition(
                    Optional.of(
                        new DamageSourcePredicate(
                            List.of(),
                            Optional.empty(),
                            Optional.empty(),
                            Optional.of(true)
                        )
                    )
                )
            )
        )
    )
).build()
```

</TabItem>
</Tabs>

这里，实体效果组件是 `minecraft:post_attack`。它的效果是 `minecraft:ignite`，由 `Ignite` record 实现。此 record 对 `EnchantmentEntityEffect#apply` 的实现会点燃目标实体。

### 原版附魔实体效果组件类型

#### 定义为 `DataComponentType<List<ConditionalEffect<EnchantmentEntityEffect>>>`

- `minecraft:post_piercing_attack`：当生物实体向前突刺时运行实体效果。由突刺使用。
- `minecraft:hit_block`：当实体（例如弹射物）击中方块时运行实体效果。由引雷使用。
- `minecraft:tick`：每 tick 运行实体效果。由灵魂疾行使用。
- `minecraft:projectile_spawned`：在弹射物实体从弓或弩生成后运行实体效果。由火矢使用。

#### 定义为 `DataComponentType<List<TargetedConditionalEffect<EnchantmentEntityEffect>>>`

- `minecraft:post_attack`：攻击伤害实体后运行实体效果。由节肢杀手、引雷、火焰附加、荆棘和风爆使用。

有关这些组件的更多细节，请查看[相关 Minecraft Wiki 页面][relevant minecraft wiki page]。

## 其他原版附魔组件类型

#### 定义为 `DataComponentType<List<ConditionalEffect<DamageImmunity>>>`

- `minecraft:damage_immunity`：应用对指定伤害类型的免疫。由冰霜行者使用。

#### 定义为 `DataComponentType<Unit>`

- `minecraft:prevent_equipment_drop`：阻止此物品在玩家死亡时掉落。由消失诅咒使用。
- `minecraft:prevent_armor_change`：阻止此物品从盔甲槽卸下。由绑定诅咒使用。

#### 定义为 `DataComponentType<List<CrossbowItem.ChargingSounds>>`

- `minecraft:crossbow_charge_sounds`：决定弩装填时发生的声音事件。每个条目表示一个附魔等级。

#### 定义为 `DataComponentType<List<Holder<SoundEvent>>>`

- `minecraft:trident_sound`：决定使用三叉戟时发生的声音事件。每个条目表示一个附魔等级。

[enchantment]: index.md
[Value Effect Components]: https://minecraft.wiki/w/Enchantment_definition#Components_with_value_effects
[Entity Effect Components]: https://minecraft.wiki/w/Enchantment_definition#Components_with_entity_effects
[Location Based Effect Components]: https://minecraft.wiki/w/Enchantment_definition#location_changed
[text component]: ../../client/i18n.md
[LevelBasedValue]: ../loottables/index.md#number-provider
[Attribute Effect Component]: https://minecraft.wiki/w/Enchantment_definition#Attribute_effects
[datapack function]: https://minecraft.wiki/w/Function_(Java_Edition)
[luck]: https://minecraft.wiki/w/Luck
[mob effect]: ../../../items/mobeffects.md
[attribute modifier]: pathname:///docs/entities/attributes#attribute-modifiers
[relevant minecraft wiki page]: https://minecraft.wiki/w/Enchantment_definition#Components_with_entity_effects
