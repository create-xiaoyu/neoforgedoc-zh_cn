---
sidebar_position: 3
---
# 生物实体、生物与玩家

生物实体是[实体][entities]的一个大型子组，它们都继承自共同的 `LivingEntity` 超类。这包括生物（通过 `Mob` 子类）、玩家（通过 `Player` 子类）以及盔甲架（通过 `ArmorStand` 子类）。

生物实体拥有普通实体没有的许多额外属性。这些包括[属性][attributes]、[生物效果][mobeffects]、伤害追踪等等。

## 生命值、伤害与治疗 {#health-damage-and-healing}

_另请参阅：[属性][attributes]。_

使生物实体区别于其他实体的最显著特性之一，是完整的生命值系统。生物实体通常有最大生命值、当前生命值，有时还会有护甲或自然恢复等内容。

默认情况下，最大生命值由 `minecraft:max_health` [属性][attributes]决定，而当前生命值会在[生成][spawning]时设为相同的值。当通过调用实体上的 [`Entity#hurtServer`][hurt] 使其受到伤害时，当前生命值会根据伤害计算降低。许多实体（例如僵尸）默认会保持在降低后的生命值，而玩家等一些实体则可以再次治疗这些失去的生命值。

要获取或设置最大生命值，可以直接读取或写入该属性，如下所示：

```java
// 获取我们实体的属性映射。
AttributeMap attributes = entity.getAttributes();

// 获取我们实体的最大生命值。
float maxHealth = attributes.getValue(Attributes.MAX_HEALTH);
// 上面的快捷方式。
maxHealth = entity.getMaxHealth();

// 设置最大生命值必须通过获取 AttributeInstance 并调用 #setBaseValue 来完成，或者通过
// 添加属性修饰符完成。这里我们使用前者。更多细节请参阅属性文章。
attributes.getInstance(Attributes.MAX_HEALTH).setBaseValue(50);
```

在[受到伤害][damage]时，生物实体会应用一些额外计算，例如考虑 `minecraft:armor` 属性（除了位于 `minecraft:bypasses_armor` [标签][tags]中的[伤害类型][damagetypes]）以及 `minecraft:absorption` 属性。生物实体也可以重写 `#onDamageTaken` 以执行攻击后的行为；只有最终伤害值大于零时才会调用它。

### 伤害事件 {#damage-events}

由于伤害流程比较复杂，你可以挂接多个事件；这些事件会按照下面列出的顺序触发。它们通常用于你想对不属于你（或不一定属于你）的实体进行伤害修改，也就是说，如果你想修改对 Minecraft 或其他模组实体造成的伤害，或者想修改对任何实体造成的伤害，而该实体可能属于你也可能不属于你。

这些事件共同使用 `DamageContainer`。一次攻击开始时会实例化一个新的 `DamageContainer`，并在攻击结束后丢弃。它包含原始 [`DamageSource`][damagesources]、原始伤害量，以及所有单独修改的列表：护甲、伤害吸收、[附魔][enchantments]、[生物效果][mobeffects]等。`DamageContainer` 会传递给下面列出的所有事件，你可以检查哪些修改已经完成，并按需进行自己的更改。

#### `EntityInvulnerabilityCheckEvent`

该事件允许模组绕过实体的无敌状态，也允许为实体添加无敌状态。该事件也会为非生物实体触发。你会使用此事件让实体免疫某次攻击，或移除它可能已有的免疫。

出于技术原因，挂接到此事件的逻辑应当是确定性的，并且只依赖伤害类型。这意味着随机概率无敌，或只在伤害量不超过某个值时生效的无敌，应改为在 `LivingIncomingDamageEvent` 中添加（见下文）。

#### `LivingIncomingDamageEvent`

该事件只在服务端调用，应当用于两个主要场景：动态取消攻击，以及添加减伤修饰回调。

动态取消攻击基本上是在添加非确定性无敌，例如随机概率取消伤害、取决于一天中时间或所受伤害量的无敌等等。一致性的无敌应通过 `EntityInvulnerabilityCheckEvent` 执行（见上文）。

减伤修饰回调允许你修改已执行减伤的一部分。例如，它可以让你将护甲减伤效果降低 50%。这随后也会正确传播到生物效果等后续步骤，使它们使用不同的伤害量继续计算。可以像这样添加减伤修饰回调：

```java
@SubscribeEvent // 在游戏事件总线上
public static void decreaseArmor(LivingIncomingDamageEvent event) {
    // 我们只把这个降低效果应用到玩家身上，保持僵尸等不变
    if (event.getEntity() instanceof Player) {
        // 添加我们的减伤修饰回调。
        event.addReductionModifier(
            // 要作用的减伤类型。可用值见 DamageContainer.Reduction 枚举。
            DamageContainer.Reduction.ARMOR,
            // 要执行的修改。输入为伤害容器和基础减伤，
            // 输出新的减伤。输入和输出的减伤都是 float。
            (container, baseReduction) -> baseReduction * 0.5f
        );
    }
}
```

回调会按添加顺序应用。这意味着在具有更高[优先级][priority]的事件处理器中添加的回调会先运行。

#### `LivingShieldBlockEvent`

该事件可用于完全自定义盾牌格挡。这包括引入额外的盾牌格挡、阻止盾牌格挡、修改原版盾牌格挡检查、更改对盾牌或攻击物品造成的伤害、更改盾牌视角弧度、允许抛射物但格挡近战攻击（或反过来）、被动格挡攻击（即不使用盾牌）、只格挡一定百分比的伤害等等。

注意，该事件并不是为“类似盾牌”的物品范围之外的免疫或攻击取消而设计的。

#### `ArmorHurtEvent`

该事件应该很直观。它会在一次攻击计算护甲伤害时触发，可用于修改哪件护甲会受到多少耐久损伤（或者是否完全不受耐久损伤）。

#### `LivingDamageEvent.Pre`

该事件会在真正造成伤害之前立即调用。此时 `DamageContainer` 已完全填充，最终伤害量可用，并且该事件不能再被取消，因为攻击到此时被认为已经成功。

此时，各种修饰符都可用，让你能精细地修改伤害量。请注意，护甲伤害之类的事情在此时已经完成。

#### `LivingDamageEvent.Post`

该事件会在伤害已经造成、伤害吸收已减少、战斗追踪器已更新、统计和游戏事件已处理之后调用。它不可取消，因为攻击已经发生。该事件通常用于攻击后效果。注意，即使伤害量为零，该事件也会触发，因此如有需要请相应检查该值。

如果你是在自己的实体上调用相关逻辑，应考虑改为重写 `ILivingEntityExtension#onDamageTaken()`。与 `LivingDamageEvent.Post` 不同，只有当伤害大于零时才会调用它。

## 生物效果 {#mob-effects}

_参阅[生物效果与药水][mobeffects]。_

## 装备 {#equipment}

_参阅[实体上的容器][containers]。_

## 层级 {#hierarchy}

生物实体有一个复杂的类层级。如前所述，有三个直接子类（红色类是 `abstract`，蓝色类不是）：

```mermaid
graph LR;
    LivingEntity-->ArmorStand;
    LivingEntity-->Mob;
    LivingEntity-->Avatar;
    
    class LivingEntity,Mob,Avatar red;
    class ArmorStand blue;
```

其中，`ArmorStand` 没有子类（也是唯一的非抽象类），所以我们会重点关注 `Mob` 和 `Avatar` 的类层级。

### `Mob` 的层级 {#hierarchy-of-mob}

`Mob` 的类层级如下（红色类是 `abstract`，蓝色类不是）：

```mermaid
graph LR;
    Mob-->AmbientCreature;
    AmbientCreature-->Bat;
    Mob-->EnderDragon;
    Mob-->Ghast;
    Mob-->Phantom;
    Mob-->PathfinderMob;
    PathfinderMob-->AbstractGolem;
    AbstractGolem-->CopperGolem;
    AbstractGolem-->IronGolem;
    AbstractGolem-->Shulker;
    AbstractGolem-->SnowGolem;
    PathfinderMob-->AgeableMob;
    AgeableMob-->AbstractVillager;
    AbstractVillager-->Villager;
    AbstractVillager-->WanderingTrader;
    AgeableMob-->AgeableWaterCreature;
    AgeableWaterCreature-->Dolphin;
    AgeableWaterCreature-->Squid;
    Squid-->GlowSquid;
    AgeableMob-->Animal;
    PathfinderMob-->Allay;
    PathfinderMob-->Monster;
    PathfinderMob-->WaterAnimal;
    WaterAnimal-->AbstractFish;
    AbstractFish-->AbstractSchoolingFish;
    AbstractSchoolingFish-->Cod;
    AbstractSchoolingFish-->Salmon;
    AbstractSchoolingFish-->TropicalFish;
    AbstractFish-->Pufferfish;
    AbstractFish-->Tadpole;
    Mob-->Slime;
    Slime-->MagmaCube;
    
    class Mob,AmbientCreature,PathfinderMob,AbstractGolem,AgeableMob,AbstractVillager,AgeableWaterCreature,Animal,Monster,WaterAnimal,AbstractFish,AbstractSchoolingFish red;
    class Bat,CopperGolem,EnderDragon,Ghast,Phantom,IronGolem,Shulker,SnowGolem,Villager,WanderingTrader,Dolphin,Squid,GlowSquid,Allay,Cod,Salmon,TropicalFish,Pufferfish,Tadpole,Slime,MagmaCube blue;
```

图中缺失的所有其他生物实体都是 `Animal` 或 `Monster` 的子类。

你可能已经注意到，这里非常混乱。例如，为什么蜜蜂、鹦鹉等不也是飞行生物？当查看 `Animal` 和 `Monster` 的子类层级时，这个问题还会变得更严重，而这里不会详细讨论它们（如果感兴趣，可以用 IDE 的 Show Hierarchy 功能查看）。最好承认它的存在，但不必为此纠结。

让我们看一下最重要的几个类：

- `PathfinderMob`：包含（惊喜！）寻路逻辑。
- `AgeableMob`：包含年龄增长和幼年实体的逻辑。僵尸和其他带有幼年变体的怪物不扩展该类，它们反而是 `Monster` 的子类。
- `Animal`：大多数动物扩展的类。它还有进一步的抽象子类，例如 `AbstractHorse` 或 `TamableAnimal`。
- `Monster`：游戏认为是怪物的大多数实体的抽象类。和 `Animal` 一样，它还有进一步的抽象子类，例如 `AbstractPiglin`、`AbstractSkeleton`、`Raider` 和 `Zombie`。
- `WaterAnimal`：水生动物的抽象类，例如鱼、鱿鱼和海豚。由于寻路差异很大，它们与其他动物保持分离。

### `Avatar` 的层级 {#hierarchy-of-avatar}

Avatar 不仅定义玩家，也定义类似玩家的人偶。根据 avatar 所在的端，会使用不同的类。除了 `FakePlayer` 和 `Mannequin` 外，你永远不应该需要构造 avatar。

```mermaid
graph LR;
    Avatar-->Mannequin;
    Mannequin-->ClientMannequin;
    Avatar-->Player;
    Player-->AbstractClientPlayer;
    AbstractClientPlayer-->LocalPlayer;
    AbstractClientPlayer-->RemotePlayer;
    Player-->ServerPlayer;
    ServerPlayer-->FakePlayer;
    
    class Avatar,Player,AbstractClientPlayer red;
    class ClientMannequin,LocalPlayer,RemotePlayer,ServerPlayer,FakePlayer blue;
```

- `AbstractClientPlayer`：该类作为两个客户端玩家的基类，两者都用于表示[逻辑客户端][logicalsides]上的玩家。
- `LocalPlayer`：该类用于表示当前运行游戏的玩家。
- `RemotePlayer`：该类用于表示 `LocalPlayer` 在多人游戏中可能遇到的其他玩家。因此，`RemotePlayer` 不会存在于单人游戏上下文中。
- `ServerPlayer`：该类用于表示[逻辑服务端][logicalsides]上的玩家。
- `FakePlayer`：这是 `ServerPlayer` 的特殊子类，设计用于作为玩家的模拟对象，供需要玩家上下文的非玩家机制使用。
- `Mannequin`：该类设计用于作为可摆姿势的玩家，通常没有任何 AI。
- `ClientMannequin`：该类用于表示[逻辑客户端][logicalsides]上的 mannequin。

## 生成 {#spawning}

除了[常规生成方式][spawning]，也就是 `/summon` 命令以及代码中的 `EntityType#spawn` 或 `Level#addFreshEntity` 之外，`Mob` 也可以通过其他方式生成。`ArmorStand` 可以通过常规方式生成，而 `Player` 不应由你自己实例化，`FakePlayer` 除外。

### 刷怪蛋 {#spawn-eggs}

为生物[注册][register]一个刷怪蛋很常见（但不是必需）。这通过 `SpawnEggItem` 类和 `DataComponents#ENTITY_DATA` [数据组件][datacomponent]完成：

```java
// 假设我们有一个名为 ITEMS 的 DeferredRegister.Items
DeferredItem<SpawnEggItem> MY_ENTITY_SPAWN_EGG = ITEMS.registerItem("my_entity_spawn_egg",
    properties -> new SpawnEggItem(
        // 传入 lambda 的 properties。
        // 使用 `spawnEgg` 设置 DataComponent。
        // 这在 lambda 中完成，以防止实体类型在注册前被解析。
        properties.spawnEgg(MY_ENTITY_TYPE.get())
    ));
```

和任何其他物品一样，该物品应添加到[创造模式标签页][creative]，并应添加[客户端物品][clientitem]、[模型][model]和[翻译][translation]。

### 自然生成 {#natural-spawning}

_另请参阅[实体/`MobCategory`][mobcategory]、[世界生成/生物群系修改器/Add Spawns][addspawns]、[世界生成/生物群系修改器/Add Spawn Costs][addspawncosts]，以及 [Minecraft Wiki][mcwiki] 上的 [Spawn Cycle][spawncycle]。_

对于 `MobCategory#isFriendly()` 返回 true 的实体（默认情况下所有非怪物实体），自然生成每 tick 执行一次；对于 `MobCategory#isFriendly()` 返回 false 的实体（所有怪物），自然生成每 400 tick（\= 20 秒）执行一次。如果 `MobCategory#isPersistent()` 返回 true（主要是动物），该过程还会在区块生成时发生。

对于每个区块和生物类别，系统会检查是否达到生成上限。更技术地说，这是检查周围 `loadedChunks` 区域内该 `MobCategory` 的实体数量是否少于 `MobCategory#getMaxInstancesPerChunk() * loadedChunks / 289`，其中 `loadedChunks` 最多是以当前区块为中心的 17x17 区块区域；如果加载的区块更少（由于渲染距离或类似原因），则使用更少区块。

接下来，对于每个区块，要求至少有一个玩家附近该 `MobCategory` 的实体数量少于 `MobCategory#getMaxInstancesPerChunk()`（附近指生物与玩家之间的距离 \<\= 128），该 `MobCategory` 才会发生生成。

如果条件满足，会从相关生物群系的生成数据中随机选择一个条目，并在能找到合适位置时发生生成。最多会尝试三次寻找随机位置；如果找不到位置，则不会生成。

#### 示例 {#example}

听起来很复杂？让我们用平原生物群系中的动物作为示例过一遍。

在平原生物群系中，游戏每 tick 都会尝试从 `CREATURE` 生物类别生成实体，该类别包含以下条目：

```json5
[
    {"type": "minecraft:sheep",   "minCount": 4, "maxCount": 4, "weight": 12},
    {"type": "minecraft:pig",     "minCount": 4, "maxCount": 4, "weight": 10},
    {"type": "minecraft:chicken", "minCount": 4, "maxCount": 4, "weight": 10},
    {"type": "minecraft:cow",     "minCount": 4, "maxCount": 4, "weight": 8 },
    {"type": "minecraft:horse",   "minCount": 2, "maxCount": 6, "weight": 5 },
    {"type": "minecraft:donkey",  "minCount": 1, "maxCount": 3, "weight": 1 }
]
```

由于 `CREATURE` 的生成上限是 10，系统会扫描以每个玩家当前区块为中心、最多 17x17 的区块，查找其他 `CREATURE` 类型实体。如果发现的实体数量 \<\= 10 * chunkCount / 289（这基本上意味着在未加载区块附近，生成概率会变高），每个已发现实体都会与最近玩家进行距离检查。如果至少其中一个实体与玩家的距离大于 128，就可以发生生成。

如果所有这些检查都通过，会根据权重从上面的列表中选择一个生成条目。假设选中了猪。然后游戏会检查区块中的一个随机位置，判断它是否适合生成该实体。如果位置合适，就会根据生成数据中指定的最小和最大数量生成实体（所以在我们的例子中正好是 4 只猪）。如果位置不合适，游戏会使用不同位置再尝试两次。如果仍然找不到位置，生成就会取消。

[addspawncosts]: ../worldgen/biomemodifier.md#add-spawn-costs
[addspawns]: ../worldgen/biomemodifier.md#add-spawns
[attributes]: attributes.md
[clientitem]: ../resources/client/models/items.md
[containers]: ../inventories/container.md
[creative]: ../items/index.md#creative-tabs
[damage]: index.md#damaging-entities
[damagesources]: ../resources/server/damagetypes.md#creating-and-using-damage-sources
[damagetypes]: ../resources/server/damagetypes.md
[datacomponent]: ../items/datacomponents.md
[enchantments]: ../resources/server/enchantments/index.md
[entities]: index.md
[hurt]: index.md#damaging-entities
[logicalsides]: ../concepts/sides.md#the-logical-side
[mcwiki]: https://minecraft.wiki
[mobcategory]: index.md#mobcategory
[mobeffects]: ../items/mobeffects.md
[model]: ../resources/client/models/index.md
[priority]: ../concepts/events.md#priority
[register]: ../concepts/registries.md
[spawncycle]: https://minecraft.wiki/w/Mob_spawning#Spawn_cycle
[spawning]: index.md#spawning-entities
[tags]: ../resources/server/tags.md
[translation]: ../resources/client/i18n.md
