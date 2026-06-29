---
sidebar_position: 1
---
# 实体

实体是世界中的对象，可以通过各种方式与世界交互。常见例子包括生物、抛射物、可骑乘对象，甚至玩家。每个实体都由多个系统组成，乍一看可能并不容易理解。本节会拆解与构造实体并让它按模组作者意图行动相关的一些关键组件。

## 术语 {#terminology}

一个简单实体由三部分组成：

- [`Entity`][entity] 子类，它保存实体的大部分逻辑
- [`EntityType`][type]，它会被[注册][registration]并保存一些通用属性
- [`EntityRenderer`][renderer]，它负责在游戏中显示实体

更复杂的实体可能需要更多部分。例如，许多更复杂的 `EntityRenderer` 会使用底层的 `EntityModel` 实例。或者，一个自然生成的实体会需要某种[生成机制][spawning]。

## `EntityType` {#entitytype}

`EntityType` 与 `Entity` 之间的关系类似于 [`Item`][item] 与 [`ItemStack`][itemstack] 之间的关系。和 `Item` 一样，`EntityType` 是注册到对应注册表（实体类型注册表）中的单例，并持有该类型所有实体共有的一些值；而 `Entity` 和 `ItemStack` 一样，是该单例类型的“实例”，持有某一个具体实体实例特有的数据。不过这里的关键区别是：大多数行为不是定义在单例 `EntityType` 中，而是定义在实例化后的 `Entity` 类本身中。

假设我们有一个扩展 `Entity` 的类 `MyEntity`（更多信息见[下文][entity]），让我们创建 `EntityType` 注册表并为它注册一个 `EntityType`。除了末尾的 `#build` 调用以外，`EntityType.Builder` 上的所有方法都是可选的。

```java
public static final DeferredRegister.Entities ENTITY_TYPES =
    DeferredRegister.createEntities(ExampleMod.MOD_ID);

public static final Supplier<EntityType<MyEntity>> MY_ENTITY = ENTITY_TYPES.register(
    "my_entity",
    // 使用构建器创建实体类型。
    () -> EntityType.Builder.of(
        // 一个 EntityType.EntityFactory<T>，其中 T 是使用的实体类，这里是 MyEntity。
        // 你可以把它看作 BiFunction<EntityType<T>, Level, T>。
        // 它通常是实体构造器的引用。
        MyEntity::new,
        // 我们实体使用的 MobCategory。这主要与生成有关。
        // 更多信息见下文。
        MobCategory.MISC
    )
    // 宽度和高度，以方块为单位。宽度用于两个水平方向。
    // 这也意味着不支持非正方形占地。默认值为 0.6f 和 1.8f。
    .sized(1.0f, 1.0f)
    // 由会以不同尺寸生成的生物使用的乘法因子（标量）。
    // 在原版中，只有史莱姆和岩浆怪使用它，两者都使用 4.0f。
    .spawnDimensionsScale(4.0f)
    // 眼睛高度，从尺寸底部开始，以方块为单位。默认是 height * 0.85。
    // 必须在 #sized 之后调用才会生效。
    .eyeHeight(0.5f)
    // 禁止通过 /summon 召唤实体。
    .noSummon()
    // 阻止实体被保存到磁盘。
    .noSave()
    // 使实体免疫火焰。
    .fireImmune()
    // 使实体免疫某个方块造成的伤害。原版用它让
    // 狐狸免疫甜浆果丛，让凋灵和凋灵骷髅免疫凋灵玫瑰，
    // 以及让北极熊、雪傀儡和流浪者免疫细雪。
    .immuneTo(Blocks.POWDER_SNOW)
    // 禁用生成处理器中限制实体生成距离的一条规则。
    // 这意味着无论离玩家多远，该实体都可以生成。
    // 原版会为掠夺者和潜影贝启用它。
    .canSpawnFarFromPlayer()
    // 客户端保持该实体加载的范围，以区块为单位。
    // 原版值各不相同，但通常大约是 8 或 10。默认是 5。
    // 注意，如果这个值大于客户端区块视距，
    // 那么实际会改用该区块视距。
    .clientTrackingRange(8)
    // 该实体发送更新数据包的频率，即每 x tick 发送一次。对于有可预测移动模式的实体，
    // 例如抛射物，这个值会设置得更高。默认是 3。
    .updateInterval(10)
    // 使用资源键构建实体类型。第二个参数应与实体 id 相同。
    .build(ResourceKey.create(
        Registries.ENTITY_TYPE,
        Identifier.fromNamespaceAndPath("examplemod", "my_entity")
    ))
);

// 用于避免样板代码的简写版本。以下调用等同于
// ENTITY_TYPES.register("my_entity", () -> EntityType.Builder.of(MyEntity::new, MobCategory.MISC).build(
//     ResourceKey.create(Registries.ENTITY_TYPE, Identifier.fromNamespaceAndPath("examplemod", "my_entity"))
// );
public static final Supplier<EntityType<MyEntity>> MY_ENTITY =
    ENTITY_TYPES.registerEntityType("my_entity", MyEntity::new, MobCategory.MISC);

// 仍然允许调用额外构建器方法的简写版本，
// 通过提供 UnaryOperator<EntityType.Builder> 参数实现。
public static final Supplier<EntityType<MyEntity>> MY_ENTITY = ENTITY_TYPES.registerEntityType(
    "my_entity", MyEntity::new, MobCategory.MISC,
    builder -> builder.sized(2.0f, 2.0f).eyeHeight(1.5f).updateInterval(5));
```

### `MobCategory` {#mobcategory}

_另请参阅[自然生成][mobspawn]。_

实体的 `MobCategory` 决定了该实体的一些属性，这些属性与[生成和消失][mobspawn]有关。原版默认总共添加了八个 `MobCategory`：

| 名称 | 生成上限 | 示例 |
|------|----------|------|
| `MONSTER` | 70 | 各种怪物 |
| `CREATURE` | 10 | 各种动物 |
| `AMBIENT` | 15 | 蝙蝠 |
| `AXOLOTS` | 5 | 美西螈 |
| `UNDERGROUND_WATER_CREATURE` | 5 | 发光鱿鱼 |
| `WATER_CREATURE` | 5 | 鱿鱼、海豚 |
| `WATER_AMBIENT` | 20 | 鱼 |
| `MISC` | N/A | 所有非生物实体，例如抛射物；使用此 `MobCategory` 会使实体完全无法自然生成 |

还有一些其他属性，每个属性只在一两个 `MobCategory` 上设置：

- `isFriendly`：对 `MONSTER` 设为 false，对其他所有类别设为 true。
- `isPersistent`：对 `CREATURE` 和 `MISC` 设为 true，对其他所有类别设为 false。
- `despawnDistance`：对 `WATER_AMBIENT` 设为 64，对其他所有类别设为 128。

:::info
`MobCategory` 是一个[可扩展枚举][extenum]，这意味着你可以向它添加自定义条目。如果你这么做，也必须为该自定义 `MobCategory` 的实体添加某种生成机制。
:::

## 实体类 {#the-entity-class}

首先，我们创建一个 `Entity` 子类。除了构造器之外，`Entity`（它是一个抽象类）定义了四个必须实现的方法。前三个会在[数据与网络文章][data]中解释，以免让本文继续膨胀；`#hurtServer` 则会在[伤害实体一节][damaging]中解释。

```java
public class MyEntity extends Entity {
    // 我们继承这个构造器，但不继承泛型通配符上的边界。
    // 下面注册时需要这个边界，所以我们在这里添加它。
    public MyEntity(EntityType<? extends MyEntity> type, Level level) {
        super(type, level);
    }

    // 有关这些方法的信息，请参阅数据与网络文章。
    @Override
    protected void readAdditionalSaveData(ValueInput input) {}

    @Override
    protected void addAdditionalSaveData(ValueOutput output) {}

    @Override
    protected void defineSynchedData(SynchedEntityData.Builder builder) {}

    @Override
    public boolean hurtServer(ServerLevel level, DamageSource damageSource, float amount) {
        return true;
    }
}
```

:::info
虽然可以直接扩展 `Entity`，但通常使用它众多子类之一作为基类会更合理。更多信息请参阅[实体类层级][hierarchy]。
:::

如果需要（例如因为你要从代码中生成实体），你也可以添加自定义构造器。这些构造器通常会把实体类型硬编码为已注册对象的引用，如下所示：

```java
public MyEntity(EntityType<? extends MyEntity> type, Level level, double x, double y, double z) {
    // 委托给工厂构造器，使用我们之前注册的 EntityType。
    this(type, level);
    this.setPos(x, y, z);
}
```

:::warning
自定义构造器绝不应恰好拥有两个参数，因为那会与上面的 `(EntityType, Level)` 构造器造成混淆。
:::

现在，我们基本上可以自由地让实体做任何想做的事了。下面的小节会展示各种常见实体用例。

### 实体上的数据存储 {#data-storage-on-entities}

_参阅[实体/数据与网络][data]。_

### 渲染实体 {#rendering-entities}

_参阅[实体/实体渲染器][renderer]。_

### 生成实体 {#spawning-entities}

如果我们现在启动游戏并进入世界，我们只有一种生成方式：通过 [`/summon`][summon] 命令（前提是没有调用 `EntityType.Builder#noSummon`）。

显然，我们想用其他方式添加实体。最简单的方式是使用 `LevelWriter#addFreshEntity` 方法。该方法只接受一个 `Entity` 实例并将其添加到世界中，如下所示：

```java
// 位于某个能访问 level 的方法中，仅在服务端执行
if (!level.isClientSide()) {
    MyEntity entity = new MyEntity(level, 100.0, 200.0, 300.0);
    level.addFreshEntity(entity);
}
```

另外，你也可以调用 `EntityType#spawn`，在生成[生物实体][livingentity]时尤其推荐这样做，因为它会执行一些额外设置，例如触发生成[事件][event]。

这基本上会用于所有非生物实体。玩家显然不应该由你自行生成，`Mob` 有[自己的生成方式][mobspawn]（尽管它们也可以通过 `#addFreshEntity` 添加），原版[抛射物][projectile]也在 `Projectile` 类中提供了用于生成的静态辅助方法。

### 伤害实体 {#damaging-entities}

_另请参阅[左键点击物品][leftclick]。_

虽然并非所有实体都有生命值的概念，但它们仍然都可以受到伤害。这不只用于生物和玩家之类的对象：想想物品实体（掉落物），它们也会受到火焰或仙人掌等来源的伤害，在这种情况下通常会被立即删除。

可以通过调用 `Entity#hurt` 或 `Entity#hurtOrSimulate` 来伤害实体，两者之间的区别见下文。两个方法都接受两个参数：[`DamageSource`][damagesource] 和伤害量，后者是以半颗心为单位的 float。例如，调用 `entity.hurt(entity.damageSources().wither(), 4.25)` 会造成略高于两颗心的凋零伤害。

反过来，实体也可以修改这种行为。这不是通过重写 `#hurt` 完成的，因为它是 final 方法。相反，有两个方法 `#hurtServer` 和 `#hurtClient`，分别处理对应端的伤害逻辑。`#hurtClient` 常用于告诉客户端一次攻击已经成功，尽管这并不总是真的，主要用于无论结果如何都播放攻击音效和其他效果。要更改伤害行为，我们主要关注 `#hurtServer`，可以像这样重写它：

```java
@Override
// boolean 返回值决定实体是否真的受到了伤害。
public boolean hurtServer(ServerLevel level, DamageSource damageSource, float amount) {
    if (damageSource.is(DamageTypeTags.IS_FIRE)) {
        // 这里假设 super#hurtServer() 已经实现。其他常见做法
        // 是自行设置某个字段。原版实现在不同实体间差异很大。
        // 值得注意的是，生物实体通常会调用 #actuallyHurt，
        // 而后者又会调用 #setHealth。
        return super.hurtServer(level, damageSource, amount * 2);
    } else {
        return false;
    }
}
```

这种服务端/客户端分离也是 `Entity#hurt` 和 `Entity#hurtOrSimulate` 的区别：`Entity#hurt` 只在服务端运行（并调用 `Entity#hurtServer`），而 `Entity#hurtOrSimulate` 会在两端运行，并根据所在端调用 `Entity#hurtServer` 或 `Entity#hurtClient`。

也可以通过事件修改对不属于你的实体造成的伤害，也就是 Minecraft 或其他模组添加的实体。这些事件包含大量特定于 `LivingEntity` 的代码；因此，它们的文档位于[生物实体文章][livingentity]中的[伤害事件一节][damageevents]。

### 实体 Tick {#ticking-entities}

你经常会希望实体每 tick 做某件事（例如移动）。该逻辑分散在几个方法中：

- `#tick`：这是核心 tick 方法，也是你在 99% 情况下会想要重写的方法。
    - 默认情况下，它会转发到 `#baseTick`，不过几乎每个子类都会重写它。
- `#baseTick`：该方法处理一些所有实体共有的值更新，包括“着火”状态、细雪冻结、游泳状态以及穿过传送门。`LivingEntity` 还会在这里处理溺水、方块内伤害以及伤害追踪器更新。如果你想更改或追加该逻辑，可以重写这个方法。
    - 默认情况下，`Entity#tick` 会转发到这个方法。
- `#rideTick`：该方法会为其他实体的乘客调用，例如骑马的玩家，或任何因使用 `/ride` 命令而骑乘另一个实体的实体。
    - 默认情况下，它会执行一些检查，然后调用 `#tick`。骷髅和玩家会重写该方法，以对骑乘实体进行特殊处理。

此外，实体还有一个名为 `tickCount` 的字段，表示实体在关卡中已经存在的时间（以 tick 为单位），以及一个名为 `firstTick` 的 boolean 字段，它的含义应当不言自明。例如，如果你想每 5 tick [生成一个粒子][particle]，可以使用下面的代码：

```java
@Override
public void tick() {
    // 除非有充分理由，否则总是调用 super。
    super.tick();
    // 每 5 tick 运行一次这段代码。
    if (this.tickCount % 5 == 0) {
        this.level().addParticle(...);
    }
}
```

### 拾取实体 {#picking-entities}

_另请参阅[中键点击][middleclick]。_

拾取是选择玩家当前正在看着的东西，并随后拾取相关物品的过程。中键点击的结果称为“拾取结果”，你的实体可以修改这个结果（注意，`Mob` 类会为你选择正确的刷怪蛋）：

```java
@Override
@Nullable
public ItemStack getPickResult() {
    // 假设 MY_CUSTOM_ITEM 是 DeferredItem<?>，更多信息请参阅物品文章。
    // 如果实体不应被拾取，建议在这里返回 null。
    return new ItemStack(MY_CUSTOM_ITEM.get());
}
```

虽然实体通常应当可以被拾取，但也存在一些不希望如此的小众场景。原版中一个用例是末影龙，它由多个部分组成。父实体禁用了拾取，但各个部分又重新启用了拾取，以便更精细地调整碰撞箱。

如果你有类似的小众用例，也可以像这样完全禁止实体被拾取：

```java
@Override
public boolean isPickable() {
    // 如有需要，可以在这里执行额外检查。
    return false;
}
```

如果你想自己执行拾取（即射线投射），可以在希望射线从其开始的实体上调用 `Entity#pick`。它会返回一个 [`HitResult`][hitresult]，你可以进一步检查射线究竟命中了什么。

### 实体附着点 {#entity-attachments}

_不要与[数据附件][dataattachments]混淆。_

实体附着点用于为实体定义视觉附着位置。使用这个系统，可以定义乘客或名称标签之类的东西相对于实体本身显示在哪里。实体本身只控制附着点的默认位置，而附着点随后可以定义相对于该默认位置的偏移。

构建 `EntityType` 时，可以通过调用 `EntityType.Builder#attach` 设置任意数量的附着点。该方法接受一个 `EntityAttachment`（定义要考虑的附着点）以及三个 float（定义位置 x/y/z）。位置应当相对于该附着点默认值所在的位置来定义。

原版定义了以下四个 `EntityAttachment`：

| 名称 | 默认值 | 用途 |
|------|--------|------|
| `PASSENGER` | 碰撞箱的中心 X/顶部 Y/中心 Z | 可骑乘实体，例如马，用于定义乘客出现的位置 |
| `VEHICLE` | 碰撞箱的中心 X/底部 Y/中心 Z | 所有实体，用于定义它们骑乘另一个实体时出现的位置 |
| `NAME_TAG` | 碰撞箱的中心 X/顶部 Y/中心 Z | 定义实体名称标签出现的位置，如适用 |
| `WARDEN_CHEST` | 碰撞箱的中心 X/中心 Y/中心 Z | 由监守者使用，用于定义音波攻击的起点 |

:::info
`PASSENGER` 和 `VEHICLE` 相关，因为它们会在同一上下文中使用。首先，`PASSENGER` 会用于放置骑乘者。然后，`VEHICLE` 会应用到骑乘者身上。
:::

每个附着点都可以理解为从 `EntityAttachment` 到 `List<Vec3>` 的映射。实际使用的点数取决于消费该数据的系统。例如，船和骆驼会使用两个 `PASSENGER` 点，而马或矿车等实体只会使用一个 `PASSENGER` 点。

`EntityType.Builder` 也有一些与 `EntityAttachment` 相关的辅助方法：

- `#passengerAttachment()`：用于定义 `PASSENGER` 附着点。有两个变体。
    - 一个变体接受附着点的 `Vec3...`。
    - 另一个接受 `float...`，它会把每个 float 转换为一个 `Vec3` 并转发给 `Vec3...` 变体，其中该 float 用作 y 值，x 和 z 设为 0。
- `#vehicleAttachment()`：用于定义 `VEHICLE` 附着点。接受一个 `Vec3`。
- `#ridingOffset()`：用于定义 `VEHICLE` 附着点。接受一个 float，并将其转发给 `#vehicleAttachment()`，传入的 `Vec3` 会把 x 和 z 值设为 0，并把 y 值设为传入 float 的相反数。
- `#nameTagOffset()`：用于定义 `NAME_TAG` 附着点。接受一个 float，该值用于 y 值，x 和 z 值使用 0。

或者，你也可以自行调用 `EntityAttachments#builder()`，然后在该构建器上调用 `#attach()` 来定义附着点，如下所示：

```java
// 在某个 EntityType<?> 创建过程中
EntityType.Builder.of(...)
    // 这个 EntityAttachment 会让名称标签漂浮在地面上方半格。
    // 如果未设置，它会默认使用实体的碰撞箱高度。
    .attach(EntityAttachment.NAME_TAG, 0, 0.5f, 0)
    .build();
```

## 实体类层级 {#entity-class-hierarchy}

由于实体类型很多，`Entity` 的子类层级相当复杂。在制作你自己的实体并选择要扩展哪个类时，了解这些类非常重要，因为复用它们的代码可以节省很多工作。

原版实体层级如下（红色类是 `abstract`，蓝色类不是）：

```mermaid
graph LR;
    Entity-->Projectile;
    Entity-->LivingEntity;
    Entity-->BlockAttachedEntity;
    BlockAttachedEntity-->LeashFenceKnotEntity;
    BlockAttachedEntity-->HangingEntity;
    HangingEntity-->ItemFrame;
    ItemFrame-->GlowItemFrame;
    HangingEntity-->Painting;
    Entity-->PartEntity;
    PartEntity-->EnderDragonPart;
    Entity-->VehicleEntity;
    VehicleEntity-->AbstractBoat;
    AbstractBoat-->AbstractChestBoat;
    AbstractChestBoat-->ChestBoat;
    AbstractChestBoat-->ChestRaft;
    AbstractBoat-->Boat;
    AbstractBoat-->Raft;
    VehicleEntity-->AbstractMinecart;
    AbstractMinecart-->AbstractMinecartContainer;
    AbstractMinecartContainer-->MinecartChest;
    AbstractMinecartContainer-->MinecartHopper;
    AbstractMinecart-->Minecart;
    AbstractMinecart-->MinecartCommandBlock;
    AbstractMinecart-->MinecartFurnace;
    AbstractMinecart-->MinecartSpawner;
    AbstractMinecart-->MinecartTNT;
    
    class Entity,Projectile,LivingEntity,BlockAttachedEntity,HangingEntity,PartEntity,VehicleEntity,AbstractBoat,AbstractChestBoat,AbstractMinecart,AbstractMinecartContainer red;
    class LeashFenceKnotEntity,ItemFrame,GlowItemFrame,Painting,EnderDragonPart,ChestBoat,ChestRaft,Boat,Raft,MinecartChest,MinecartHopper,Minecart,MinecartCommandBlock,MinecartCommandBlock,MinecartFurnace,MinecartSpawner,MinecartTNT blue;
```

让我们逐一拆解：

- `Projectile`：各种抛射物的基类，包括箭、火球、雪球、烟花和类似实体。更多内容见[下文][projectile]。
- `LivingEntity`：任何“有生命”对象的基类，也就是具有生命值、装备、[生物效果][mobeffect]以及其他一些属性的对象。包括怪物、动物、村民和玩家等。更多内容请阅读[生物实体文章][livingentity]。
- `BlockAttachedEntity`：固定不动并附着在方块上的实体的基类。包括拴绳结、物品展示框和画。子类主要用于复用通用代码。
- `PartEntity`：NeoForge 添加的部分实体基类，即由多个较小实体组成的实体。`EnderDragonPart` 被补丁修改为扩展 `PartEntity` 而不是 `Entity`。
- `VehicleEntity`：船和矿车的基类。虽然这些实体与 `LivingEntity` 松散共享生命值概念，但它们并不共享许多其他属性，因此保持分离。子类主要用于复用通用代码。

还有几个实体是 `Entity` 的直接子类，只是因为没有其他合适的超类。它们大多应该不言自明：

- `AreaEffectCloud`（滞留药水云）
- `EndCrystal`
- `EvokerFangs`
- `ExperienceOrb`
- `EyeOfEnder`
- `FallingBlockEntity`（下落的沙子、沙砾等）
- `ItemEntity`（掉落物）
- `LightningBolt`
- `OminousItemSpawner`（用于持续生成试炼刷怪笼的战利品）
- `PrimedTnt`

本图和列表中不包含地图制作者实体（display、interaction 和 marker）。

### 抛射物 {#projectiles}

抛射物是实体的一个子组。它们的共同点是会沿一个方向飞行，直到命中某物，并且拥有一个分配给它们的所有者（例如玩家或骷髅会是箭的所有者，恶魂会是火球的所有者）。

抛射物的类层级如下（红色类是 `abstract`，蓝色类不是）：

```mermaid
graph LR;
    Projectile-->AbstractArrow;
    AbstractArrow-->Arrow;
    AbstractArrow-->SpectralArrow;
    AbstractArrow-->ThrownTrident;
    Projectile-->AbstractHurtingProjectile;
    AbstractHurtingProjectile-->AbstractWindCharge;
    AbstractWindCharge-->BreezeWindCharge;
    AbstractWindCharge-->WindCharge;
    AbstractHurtingProjectile-->DragonFireball;
    AbstractHurtingProjectile-->Fireball;
    Fireball-->LargeFireball;
    Fireball-->SmallFireball;
    AbstractHurtingProjectile-->WitherSkull;
    Projectile-->FireworkRocketEntity;
    Projectile-->FishingHook;
    Projectile-->LlamaSpit;
    Projectile-->ShulkerBullet;
    Projectile-->ThrowableProjectile;
    ThrowableProjectile-->ThrowableItemProjectile;
    ThrowableItemProjectile-->AbstractThrownPotion;
    AbstractThrownPotion-->ThrownLingeringPotion;
    AbstractThrownPotion-->ThrownSplashPotion;
    ThrowableItemProjectile-->Snowball;
    ThrowableItemProjectile-->ThrownEgg;
    ThrowableItemProjectile-->ThrownEnderpearl;
    ThrowableItemProjectile-->ThrownExperienceBottle;

    class Projectile,AbstractArrow,AbstractHurtingProjectile,AbstractWindCharge,Fireball,ThrowableProjectile,ThrowableItemProjectile,AbstractThrownPotion red;
    class Arrow,SpectralArrow,ThrownTrident,BreezeWindCharge,WindCharge,DragonFireball,LargeFireball,SmallFireball,WitherSkull,FireworkRocketEntity,FishingHook,LlamaSpit,ShulkerBullet,Snowball,ThrownEgg,ThrownEnderpearl,ThrownExperienceBottle,ThrownLingeringPotion,ThrownSplashPotion blue;
```

值得注意的是 `Projectile` 的三个直接抽象子类：

- `AbstractArrow`：该类覆盖不同种类的箭以及三叉戟。一个重要共同属性是它们不会直线飞行，而是会受重力影响。
- `AbstractHurtingProjectile`：该类覆盖风弹、各种火球和凋灵之首。这些是造成伤害且不受重力影响的抛射物。
- `ThrowableProjectile`：该类覆盖鸡蛋、雪球和末影珍珠之类的东西。和箭一样，它们受重力影响；但与箭不同，它们命中目标时不会造成伤害。它们也都通过使用对应的[物品][item]生成。

可以通过扩展 `Projectile` 或合适的子类，并重写添加你的功能所需的方法来创建新的抛射物。常见重写方法包括：

- `#shoot`：计算并设置抛射物的正确速度。
- `#onHit`：命中某物时调用。
    - `#onHitEntity`：当命中的东西是[实体][entity]时调用。
    - `#onHitBlock`：当命中的东西是[方块][block]时调用。
- `#getOwner` 和 `#setOwner`，分别获取和设置拥有者实体。
- `#deflect`，根据传入的 `ProjectileDeflection` 枚举值使抛射物偏转。
- `#onDeflection`，由 `#deflect` 调用，用于任何偏转后的行为。

[block]: ../blocks/index.md
[damageevents]: livingentity.md#damage-events
[damagesource]: ../resources/server/damagetypes.md#creating-and-using-damage-sources
[damaging]: #damaging-entities
[data]: data.md
[dataattachments]: ../datastorage/attachments.md
[entity]: #the-entity-class
[event]: ../concepts/events.md
[extenum]: ../advanced/extensibleenums.md
[hierarchy]: #entity-class-hierarchy
[hitresult]: ../items/interactions.md#hitresults
[item]: ../items/index.md
[itemstack]: ../items/index.md#itemstacks
[leftclick]: ../items/interactions.md#left-clicking-an-item
[livingentity]: livingentity.md
[middleclick]: ../items/interactions.md#middle-clicking
[mobeffect]: ../items/mobeffects.md
[mobspawn]: livingentity.md#spawning
[particle]: ../resources/client/particles.md
[projectile]: #projectiles
[registration]: ../concepts/registries.md#methods-for-registering
[renderer]: renderer.md
[spawning]: #spawning-entities
[summon]: https://minecraft.wiki/w/Commands/summon
[type]: #entitytype
