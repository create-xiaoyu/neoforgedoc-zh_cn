---
sidebar_position: 4
---
# 属性

属性是[生物实体][livingentity]的特殊字段，用来决定最大生命值、速度或护甲等基本属性。所有属性都以 double 值存储，并会自动同步。原版提供了大量默认属性，你也可以添加自己的属性。

由于历史实现原因，并非所有属性都能作用于所有实体。例如，飞行速度会被恶魂忽略，跳跃力量只影响马而不影响玩家。

## 内置属性 {#built-in-attributes}

### Minecraft

以下属性位于 `minecraft` 命名空间中，它们在代码中的值可以在 `Attributes` 类中找到。

| 名称 | 代码中 | 范围 | 默认值 | 用途 |
|------|--------|------|--------|------|
| `armor` | `ARMOR` | `[0,30]` | 0 | 实体的护甲值。值为 1 表示快捷栏上方半个胸甲图标。 |
| `armor_toughness` | `ARMOR_TOUGHNESS` | `[0,20]` | 0 | 实体的护甲韧性值。更多信息请参阅 [Minecraft Wiki][wiki] 上的 [Armor Toughness][toughness]。 |
| `attack_damage` | `ATTACK_DAMAGE` | `[0,2048]` | 2 | 实体造成的基础攻击伤害，不包含任何武器或类似物品。 |
| `attack_knockback` | `ATTACK_KNOCKBACK` | `[0,5]` | 0 | 实体造成的额外击退。击退还另有一个不由该属性表示的基础强度。 |
| `attack_speed` | `ATTACK_SPEED` | `[0,1024]` | 4 | 实体的攻击冷却。数值越高表示冷却越长；将其设为 0 会实际重新启用 1.9 之前的战斗方式。 |
| `block_break_speed` | `BLOCK_BREAK_SPEED` | `[0,1024]` | 1 | 实体挖掘方块的速度，作为乘法修饰值。更多信息请参阅[挖掘速度][miningspeed]。 |
| `block_interaction_range` | `BLOCK_INTERACTION_RANGE` | `[0,64]` | 4.5 | 实体能与方块交互的范围，以方块为单位。 |
| `burning_time` | `BURNING_TIME` | `[0,1024]` | 1 | 实体被点燃后燃烧时长的乘数。 |
| `camera_distance` | `CAMERA_DISTANCE` | `[0,32]` | 4 | 第三人称下摄像机与实体的距离，包括旁观或骑乘其他实体时。 |
| `explosion_knockback_resistance` | `EXPLOSION_KNOCKBACK_RESISTANCE` | `[0,1]` | 0 | 实体的爆炸击退抗性。这是一个百分比值，即 0 表示无抗性，0.5 表示一半抗性，1 表示完全抗性。 |
| `entity_interaction_range` | `ENTITY_INTERACTION_RANGE` | `[0,64]` | 3 | 实体能与其他实体交互的范围，以方块为单位。 |
| `fall_damage_multiplier` | `FALL_DAMAGE_MULTIPLIER` | `[0,100]` | 1 | 实体受到摔落伤害的乘数。 |
| `flying_speed` | `FLYING_SPEED` | `[0,1024]` | 0.4 | 飞行速度的乘数。它实际上并不会被所有飞行实体使用，例如会被恶魂忽略。 |
| `follow_range` | `FOLLOW_RANGE` | `[0,2048]` | 32 | 实体会锁定/跟随玩家的距离，以方块为单位。 |
| `gravity` | `GRAVITY` | `[1,1]` | 0.08 | 作用在实体上的重力，以每 tick 平方的方块数为单位。 |
| `jump_strength` | `JUMP_STRENGTH` | `[0,32]` | 0.42 | 实体的跳跃力量。值越高，跳得越高。 |
| `knockback_resistance` | `KNOCKBACK_RESISTANCE` | `[0,1]` | 0 | 实体的击退抗性。这是一个百分比值，即 0 表示无抗性，0.5 表示一半抗性，1 表示完全抗性。 |
| `luck` | `LUCK` | `[-1024,1024]` | 0 | 实体的幸运值。它会在掷取[战利品表][loottables]时用于给予额外掷取次数，或以其他方式修改结果物品的品质。 |
| `max_absorption` | `MAX_ABSORPTION` | `[0,2048]` | 0 | 实体的最大伤害吸收值（黄心）。值为 1 表示半颗心。 |
| `max_health` | `MAX_HEALTH` | `[1,1024]` | 20 | 实体的最大生命值。值为 1 表示半颗心。 |
| `mining_efficiency` | `MINING_EFFICIENCY` | `[0,1024]` | 0 | 实体挖掘方块的速度，作为加法修饰值，且仅在使用正确工具时生效。更多信息请参阅[挖掘速度][miningspeed]。 |
| `movement_efficiency` | `MOVEMENT_EFFICIENCY` | `[0,1]` | 0 | 当实体在灵魂沙等带有减速效果的方块上行走时，应用到实体的线性插值移动速度加成。 |
| `movement_speed` | `MOVEMENT_SPEED` | `[0,1024]` | 0.7 | 实体的移动速度。值越高越快。 |
| `oxygen_bonus` | `OXYGEN_BONUS` | `[0,1024]` | 0 | 实体的氧气加成。值越高，实体开始溺水所需的时间越长。 |
| `safe_fall_distance` | `SAFE_FALL_DISTANCE` | `[-1024,1024]` | 3 | 对实体而言安全的摔落距离，即不会受到摔落伤害的距离。 |
| `scale` | `SCALE` | `[0.0625,16]` | 1 | 实体渲染时的缩放比例。 |
| `sneaking_speed` | `SNEAKING_SPEED` | `[0,1]` | 0.3 | 实体潜行时应用的移动速度乘数。 |
| `spawn_reinforcements` | `SPAWN_REINFORCEMENTS_CHANCE` | `[0,1]` | 0 | 僵尸生成其他僵尸的概率。这只与困难难度相关，因为普通或更低难度不会出现僵尸援军。 |
| `step_height` | `STEP_HEIGHT` | `[0,10]` | 0.6 | 实体的步高，以方块为单位。如果它是 1，玩家就可以像走上台阶一样走上 1 格高的边缘。 |
| `submerged_mining_speed` | `SUBMERGED_MINING_SPEED` | `[0,20]` | 0.2 | 实体挖掘方块的速度，作为乘法修饰值，且仅当实体在水下时生效。更多信息请参阅[挖掘速度][miningspeed]。 |
| `sweeping_damage_ratio` | `SWEEPING_DAMAGE_RATIO` | `[0,1]` | 0 | 横扫攻击造成的伤害量，占主攻击的百分比。这是一个百分比值，即 0 表示无伤害，0.5 表示一半伤害，1 表示完整伤害。 |
| `tempt_range` | `TEMPT_RANGE` | `[0,2048]` | 10 | 实体能被物品引诱的范围。主要用于牛、猪等被动动物。 |
| `water_movement_efficiency` | `WATER_MOVEMENT_EFFICIENCY` | `[0,1]` | 0 | 实体在水下时应用的移动速度乘数。 |
| `waypoint_transmit_range` | `WAYPOINT_TRANSMIT_RANGE` | `[0,60000000]` | 0 | 实体能向某个路径点追踪器发送自身位置的范围。 |
| `waypoint_receive_range` | `WAYPOINT_RECEIVE_RANGE` | `[0,60000000]` | 0 | 实体能接收其他发送器的范围。 |

:::warning
有些属性上限是 Mojang 相对随意设置的。护甲尤其明显，它被限制为 30。NeoForge 不会改动这些上限，不过有一些模组会修改它们。
:::

### NeoForge

以下属性位于 `neoforge` 命名空间中，它们在代码中的值可以在 `NeoForgeMod` 类中找到。

| 名称 | 代码中 | 范围 | 默认值 | 用途 |
|------|--------|------|--------|------|
| `creative_flight` | `CREATIVE_FLIGHT` | `[0,1]` | 0 | 决定是否为实体启用（\> 0）或禁用（\<\= 0）创造模式飞行。 |
| `nametag_distance` | `NAMETAG_DISTANCE` | `[0,32]` | 32 | 实体名称标签可见的距离，以方块为单位。 |
| `swim_speed` | `SWIM_SPEED` | `[0,1024]` | 1 | 实体在水下时应用的移动速度乘数。它会独立于 `minecraft:water_movement_efficiency` 应用。 |

## 默认属性 {#default-attributes}

创建 `LivingEntity` 时，必须为其注册一组默认属性。当实体被[生成][spawning]进世界时，它的默认属性会被设置到实体上。默认属性在 [`EntityAttributeCreationEvent`][event] 中注册，如下所示：

```java
@SubscribeEvent // 在模组事件总线上
public static void createDefaultAttributes(EntityAttributeCreationEvent event) {
    event.put(
        // 你的实体类型。
        MY_ENTITY.get(),
        // 一个 AttributeSupplier。它通常通过调用 LivingEntity#createLivingAttributes、
        // 在其上设置你的值，然后调用 #build 来创建。你也可以从零创建 AttributeSupplier；
        // 如需示例，请查看 LivingEntity#createLivingAttributes 的源码。
        LivingEntity.createLivingAttributes()
            // 添加一个使用默认值的属性。
            .add(Attributes.MAX_HEALTH)
            // 添加一个使用非默认值的属性。
            .add(Attributes.MAX_HEALTH, 50)
            // 构建 AttributeSupplier。
            .build()
    );
}
```

:::tip
有些类提供了 `LivingEntity#createLivingAttributes` 的专用版本。例如，`Monster` 类有一个名为 `Monster#createMonsterAttributes` 的方法，可以改用它。
:::

在某些情况下，例如创建[你自己的属性][custom]时，需要向现有实体的 `AttributeSupplier` 添加属性。这可以通过 `EntityAttributeModificationEvent` 完成，如下所示：

```java
@SubscribeEvent // 在模组事件总线上
public static void modifyDefaultAttributes(EntityAttributeModificationEvent event) {
    event.add(
        // 要为其添加属性的 EntityType。
        EntityType.VILLAGER,
        // 要添加到 EntityType 的 Holder<Attribute>。也可以是自定义属性。
        Attributes.ARMOR,
        // 要添加的属性值。
        // 可以省略；如果省略，将改用该属性的默认值。
        10.0
    );
    // 我们也可以检查某个 EntityType 是否已经拥有某个属性。
    // 在这个示例中，如果村民还没有护甲属性，我们就添加它。
    if (!event.has(EntityType.VILLAGER, Attributes.ARMOR)) {
        event.add(...);
    }
}
```

请注意，与某些其他注册表不同，自定义属性的存在不会阻止原版客户端连接到 NeoForge 服务器。如果原版客户端连接，它只会接收 `minecraft` 命名空间中的属性。

## 查询属性 {#querying-attributes}

属性值存储在实体的 `AttributeMap` 中，它基本上就是一个 `Map<Attribute, AttributeInstance>`。属性实例和物品堆叠之于物品类似：属性是已注册的单例，而属性实例则是绑定到某个具体实体上的具体属性对象。

可以通过调用 `LivingEntity#getAttributes` 获取实体的 `AttributeMap`。然后你可以像这样查询该映射：

```java
// 获取属性映射。
AttributeMap attributes = livingEntity.getAttributes();
// 获取属性实例。如果实体没有该属性，这可能为 null。
AttributeInstance instance = attributes.getInstance(Attributes.ARMOR);
// 获取某个属性的值。必要时会回退到该实体的默认值。
double value = attributes.getValue(Attributes.ARMOR);
// 当然，我们也可以先检查某个属性是否存在。
if (attributes.hasAttribute(Attributes.ARMOR)) { ... }

// 另外，LivingEntity 也提供了快捷方法：
AttributeInstance instance = livingEntity.getAttribute(Attributes.ARMOR);
double value = livingEntity.getAttributeValue(Attributes.ARMOR);
```

:::info
处理属性时，你几乎总是会使用 `Holder<Attribute>` 而不是 `Attribute`。这也是为什么在自定义属性（见下文）中，我们会显式存储 `Holder<Attribute>`。
:::

## 属性修饰符 {#attribute-modifiers}

与查询相比，更改属性值并没有那么简单。这主要是因为同一个属性可能同时需要多个更改。

考虑这种情况：你是一个玩家，攻击伤害属性为 1。你手持钻石剑，它提供 6 点额外攻击伤害，因此总攻击伤害为 7。然后你喝下一瓶力量药水，添加了一个伤害乘数。接着你还装备了某种饰品，它又添加了另一个乘数。

为了避免计算错误，并更清楚地表达属性值是如何被修改的，Minecraft 引入了属性修饰符系统。在这个系统中，每个属性都有一个**基础值**，它通常来自我们前面讨论过的默认属性。然后我们可以添加任意数量的**属性修饰符**，这些修饰符可以被单独移除，而无需担心操作是否被正确应用。

首先，让我们创建一个属性修饰符：

```java
// 修饰符的名称。稍后会用它从属性映射中查询修饰符，
// 因此它必须在语义上唯一。
Identifier id = Identifier.fromNamespaceAndPath("yourmodid", "my_modifier");
// 修饰符本身。
AttributeModifier modifier = new AttributeModifier(
    // 我们前面定义的名称。
    id,
    // 我们修改属性值的数量。
    2.0,
    // 用于应用修饰符的操作。可能的值包括：
    // - AttributeModifier.Operation.ADD_VALUE：将该值加到总属性值上。
    // - AttributeModifier.Operation.ADD_MULTIPLIED_BASE：将该值与属性基础值相乘，
    //   并加到总属性值上。
    // - AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL：将该值与总属性值相乘，
    //   即属性基础值加上所有此前已执行修改后的值，
    //   并加到总属性值上。
    AttributeModifier.Operation.ADD_VALUE
);
```

现在，要应用该修饰符，我们有两个选择：将它添加为临时修饰符，或添加为永久修饰符。永久修饰符会保存到磁盘，而临时修饰符不会。永久修饰符的使用场景包括永久属性加成（例如某种护甲或生命技能），而临时修饰符主要用于[装备][equipment]、[生物效果][mobeffect]以及其他依赖玩家当前状态的修饰符。

```java
AttributeMap attributes = livingEntity.getAttributes();
// 添加临时修饰符。如果已经存在相同 id 的修饰符，将抛出异常。
attributes.getInstance(Attributes.ARMOR).addTransientModifier(modifier);
// 添加临时修饰符。如果已经存在相同 id 的修饰符，会先将其移除。
attributes.getInstance(Attributes.ARMOR).addOrUpdateTransientModifier(modifier);
// 添加永久修饰符。如果已经存在相同 id 的修饰符，将抛出异常。
attributes.getInstance(Attributes.ARMOR).addPermanentModifier(modifier);
// 添加永久修饰符。如果已经存在相同 id 的修饰符，会先将其移除。
attributes.getInstance(Attributes.ARMOR).addOrReplacePermanentModifier(modifier);
```

这些修饰符也可以再次移除：

```java
// 通过修饰符对象移除。
attributes.getInstance(Attributes.ARMOR).removeModifier(modifier);
// 通过修饰符 id 移除。
attributes.getInstance(Attributes.ARMOR).removeModifier(id);
// 移除某个属性的所有修饰符。
attributes.getInstance(Attributes.ARMOR).removeModifiers();
```

最后，我们还可以查询属性映射中是否存在带有某个 ID 的修饰符，并分别查询基础值和修饰符值，如下所示：

```java
// 检查修饰符是否存在。
if (attributes.getInstance(Attributes.ARMOR).hasModifier(id)) { ... }
// 获取基础护甲属性值。
double baseValue = attributes.getBaseValue(Attributes.ARMOR);
// 获取某个修饰符的值。
double modifierValue = attributes.getModifierValue(Attributes.ARMOR, id);
```

## 自定义属性 {#custom-attributes}

如有需要，你也可以添加自己的属性。和许多其他系统一样，属性也是一个[注册表][registry]，你可以向其中注册自己的对象。首先，像这样创建一个 `DeferredRegister<Attribute>`：

```java
public static final DeferredRegister<Attribute> ATTRIBUTES = DeferredRegister.create(
    BuiltInRegistries.ATTRIBUTE, "yourmodid");
```

对于属性本身，你可以从三个类中选择：

- `RangedAttribute`：大多数属性都使用它，这个类为属性定义下限、上限和默认值。
- `PercentageAttribute`：类似于 `RangedAttribute`，但显示为百分比而不是浮点值。由 NeoForge 添加。
- `BooleanAttribute`：语义上只有 true（\> 0）和 false（\<\= 0）的属性。内部仍使用 double。由 NeoForge 添加。

以 `RangedAttribute` 为例（另外两个的工作方式类似），注册属性会像这样：

```java
public static final Holder<Attribute> MY_ATTRIBUTE = ATTRIBUTES.register("my_attribute", () -> new RangedAttribute(
    // 要使用的翻译键。
    "attributes.yourmodid.my_attribute",
    // 默认值。
    0,
    // 最小值和最大值。
    -10000,
    10000
));
```

就是这样！只要别忘了把你的 `DeferredRegister` 注册到模组总线上，就可以继续了。

:::info
这里我们使用 `Holder<Attribute>`，而不是像许多其他注册对象那样使用 `Supplier<RangedAttribute>`，因为它能让与实体相关的工作轻松得多（大多数实体方法都期望 `Holder<Attribute>`）。

如果出于某种原因，你需要一个 `Supplier<RangedAttribute>`（或任何其他 `Attribute` 子类的 supplier），则应使用 `DeferredHolder<Attribute, RangedAttribute>` 作为类型。

同样的规则也适用于任何其他 `Attribute` 子类，也就是说，我们通常使用 `Holder<Attribute>`，而不是 `Supplier<PercentageAttribute>` 或 `Supplier<BooleanAttribute>`。
:::

[custom]: #custom-attributes
[equipment]: ../inventories/container.md#containers-on-entitys
[event]: ../concepts/events.md
[livingentity]: livingentity.md
[loottables]: ../resources/server/loottables/index.md
[miningspeed]: ../blocks/index.md#mining-speed
[mobeffect]: ../items/mobeffects.md
[registry]: ../concepts/registries.md
[spawning]: index.md#spawning-entities
[toughness]: https://minecraft.wiki/w/Armor#Armor_toughness
[wiki]: https://minecraft.wiki
