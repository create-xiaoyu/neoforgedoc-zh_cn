# 方块

方块是 Minecraft 世界的核心。它们组成了所有地形、结构和机器。如果你有兴趣制作模组，很可能会想添加一些方块。本页会指导你创建方块，并介绍你可以用它们做的一些事情。

## 唯一的方块实例 {#one-block-to-rule-them-all}

在开始之前，必须理解：游戏中每种方块始终只有一个实例。一个世界由成千上万个指向该方块实例、位于不同位置的引用组成。换句话说，同一个方块只是被显示了很多次。

因此，方块只能实例化一次，而且只能在[注册][registration]期间实例化。方块注册完成后，你就可以按需使用已注册引用。

与大多数其他注册表不同，方块可以使用 `DeferredRegister` 的专门版本，称为 `DeferredRegister.Blocks`。`DeferredRegister.Blocks` 基本上类似 `DeferredRegister<Block>`，但有一些小差异：

- 它通过 `DeferredRegister.createBlocks("yourmodid")` 创建，而不是常规的 `DeferredRegister.create(...)` 方法。
- `#register` 返回 `DeferredBlock<T extends Block>`，它扩展 `DeferredHolder<Block, T>`。`T` 是我们正在注册的方块类的类型。
- 它有一些用于注册方块的辅助方法。更多细节见[下文][below]。

现在，让我们注册方块：

```java
// BLOCKS 是 DeferredRegister.Blocks
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.register("my_block", registryName -> new Block(...));
```

注册方块后，所有对新 `my_block` 的引用都应使用此常量。例如，如果你想检查给定位置的方块是否为 `my_block`，代码大致如下：

```java
level.getBlockState(position) // 返回给定 level（世界）中给定位置放置的方块状态
    //highlight-next-line
    .is(MyBlockRegistrationClass.MY_BLOCK);
```

这种方式还有一个便利效果：`block1 == block2` 可以工作，并可代替 Java 的 `equals` 方法使用（当然，使用 `equals` 仍然有效，但没有意义，因为它无论如何都是按引用比较）。

:::danger
不要在注册之外调用 `new Block()`！一旦这样做，事情就可能并且会出问题：

- 方块必须在注册表未冻结时创建。NeoForge 会为你解冻注册表，并稍后再次冻结它们，因此注册就是你创建方块的时间窗口。
- 如果你在注册表再次冻结后尝试创建和/或注册方块，游戏会崩溃并报告 `null` 方块，这可能非常令人困惑。
- 如果你仍然设法得到一个悬空的方块实例，游戏在同步和保存时不会识别它，并会将其替换为空气。
:::

## 创建方块 {#creating-blocks}

如前所述，我们先创建 `DeferredRegister.Blocks`：

```java
public static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks("yourmodid");
```

### 基础方块 {#basic-blocks}

对于不需要特殊功能的简单方块（例如圆石、木板等），可以直接使用 `Block` 类。为此，在注册期间，使用 `BlockBehaviour.Properties` 参数实例化 `Block`。该 `BlockBehaviour.Properties` 参数可以使用 `BlockBehaviour.Properties#of` 创建，并可通过调用其方法自定义。最重要的方法包括：

- `setId` - 设置方块的资源键。
    - 这**必须**为每个方块设置；否则会抛出异常。
- `destroyTime` - 决定方块被破坏所需的时间。
    - 石头的破坏时间为 1.5，泥土为 0.5，黑曜石为 50，基岩为 -1（不可破坏）。
- `explosionResistance` - 决定方块的爆炸抗性。
    - 石头的爆炸抗性为 6.0，泥土为 0.5，黑曜石为 1,200，基岩为 3,600,000。
- `sound` - 设置方块被击打、破坏或放置时发出的声音。
    - 默认值为 `SoundType.STONE`。更多细节请参阅[声音页面][sounds]。
- `lightLevel` - 设置方块的发光等级。接受一个带 `BlockState` 参数并返回 0 到 15 之间值的函数。
    - 例如，萤石使用 `state -> 15`，火把使用 `state -> 14`。
- `friction` - 设置方块的摩擦力（滑度）。
    - 默认值为 0.6。冰使用 0.98。

例如，一个简单实现大致如下：

```java
// BLOCKS 是 DeferredRegister.Blocks
public static final DeferredBlock<Block> MY_BETTER_BLOCK = BLOCKS.register(
    "my_better_block",
    registryName -> new Block(BlockBehaviour.Properties.of()
        //highlight-start
        .setId(ResourceKey.create(Registries.BLOCK, registryName))
        .destroyTime(2.0f)
        .explosionResistance(10.0f)
        .sound(SoundType.GRAVEL)
        .lightLevel(state -> 7)
        //highlight-end
    ));
```

更多文档请参阅 `BlockBehaviour.Properties` 的源码。若想查看更多示例，或查看 Minecraft 使用的值，请查看 `Blocks` 类。

:::note
理解世界中的方块与物品栏中的方块不是同一回事非常重要。物品栏中看起来像方块的东西实际上是 `BlockItem`，一种使用时会放置方块的特殊[物品][item]。这也意味着创造模式标签页或最大堆叠数量等内容由对应的 `BlockItem` 处理。

`BlockItem` 必须与方块分开注册。这是因为方块不一定需要物品，例如当它不应被收集时（比如火）。
:::

### 更多功能 {#more-functionality}

直接使用 `Block` 只能创建非常基础的方块。如果你想添加功能，例如玩家交互或不同碰撞箱，就需要一个扩展 `Block` 的自定义类。`Block` 类有许多可重写方法，用于执行不同事情；更多信息请参阅 `Block`、`BlockBehaviour` 和 `IBlockExtension` 类。另请参阅下方[使用方块][usingblocks]一节，了解方块最常见的一些用例。

如果你想制作拥有不同变体的方块（例如一个有底部、顶部和双层变体的台阶），应使用[方块状态][blockstates]。最后，如果你想制作存储额外数据的方块（例如存储物品栏的箱子），则应使用[方块实体][blockentities]。这里的经验法则是：如果你的状态数量有限且相对较少（= 最多几百个状态），使用方块状态；如果状态数量无限或接近无限，使用方块实体。

#### 方块类型 {#block-types}

方块类型是用于序列化和反序列化方块对象的 [`MapCodec`][codec]。此 `MapCodec` 通过 `BlockBehaviour#codec` 设置，并[注册][registration]到方块类型注册表。目前，它唯一的用途是在生成方块列表报告时使用。每个 `Block` 子类都应创建一次方块类型。例如，`FlowerBlock#CODEC` 表示大多数花的方块类型，而其子类 `WitherRoseBlock` 有一个单独的方块类型。

如果方块子类只接收 `BlockBehaviour.Properties`，则可以使用 `BlockBehaviour#simpleCodec` 创建 `MapCodec`。

```java
// 对于某个方块子类
public class SimpleBlock extends Block {
    public SimpleBlock(BlockBehavior.Properties properties) {
        // ...
    }

    @Override
    public MapCodec<SimpleBlock> codec() {
        return SIMPLE_CODEC.get();
    }
}

// 位于某个注册类中
public static final DeferredRegister<MapCodec<? extends Block>> REGISTRAR = DeferredRegister.create(BuiltInRegistries.BLOCK_TYPE, "yourmodid");

public static final Supplier<MapCodec<SimpleBlock>> SIMPLE_CODEC = REGISTRAR.register(
    "simple",
    () -> BlockBehaviour.simpleCodec(SimpleBlock::new)
);
```

如果方块子类包含更多参数，则应使用 [`RecordCodecBuilder#mapCodec`][codec] 创建 `MapCodec`，并为 `BlockBehaviour.Properties` 参数传入 `BlockBehaviour#propertiesCodec`。

```java
// 对于某个方块子类
public class ComplexBlock extends Block {
    public ComplexBlock(int value, BlockBehavior.Properties properties) {
        // ...
    }

    @Override
    public MapCodec<ComplexBlock> codec() {
        return COMPLEX_CODEC.get();
    }

    public int getValue() {
        return this.value;
    }
}

// 位于某个注册类中
public static final DeferredRegister<MapCodec<? extends Block>> REGISTRAR = DeferredRegister.create(BuiltInRegistries.BLOCK_TYPE, "yourmodid");

public static final Supplier<MapCodec<ComplexBlock>> COMPLEX_CODEC = REGISTRAR.register(
    "simple",
    () -> RecordCodecBuilder.mapCodec(instance ->
        instance.group(
            Codec.INT.fieldOf("value").forGetter(ComplexBlock::getValue),
            BlockBehaviour.propertiesCodec() // 表示 BlockBehavior.Properties 参数
        ).apply(instance, ComplexBlock::new)
    )
);
```

:::note
虽然方块类型目前基本未使用，但随着 Mojang 持续转向以 codec 为中心的结构，预计它们未来会变得更加重要。
:::

### `DeferredRegister.Blocks` 辅助方法 {#deferredregisterblocks-helpers}

前面已经讨论了如何创建 `DeferredRegister.Blocks`，以及它会返回 `DeferredBlock`。现在看看这个专用 `DeferredRegister` 还提供了哪些其他工具。先从 `#registerBlock` 开始：

```java
public static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks("yourmodid");

public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.register(
    "example_block", registryName -> new Block(
        BlockBehaviour.Properties.of()
            // 必须在方块上设置 ID
            .setId(ResourceKey.create(Registries.BLOCK, registryName))
    )
);

// 与上面相同，只是方块属性单独提供。
// 内部也会在属性对象上调用 setId。
public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerBlock(
    "example_block",
    Block::new, // 属性会传入的工厂。
    () -> BlockBehaviour.Properties.of() // 要使用的已提供属性。
);

// 与上面相同，只是提供 `Properties#of` 并对其执行操作。
// 内部也会在属性对象上调用 setId。
public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerBlock(
    "example_block",
    Block::new, // 属性会传入的工厂。
    props -> props // 要使用的属性的一元运算符。
);
```

如果你想使用 `Block::new`，可以完全省略工厂：

```java
public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerSimpleBlock(
    "example_block",
    () -> BlockBehaviour.Properties.of() // 要使用的已提供属性。
);

public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerSimpleBlock(
    "example_block",
    props -> props // 要使用的属性的一元运算符。
);
```

这与前一个示例做的事情完全相同，只是稍短一些。当然，如果你想使用 `Block` 的子类而不是 `Block` 本身，就必须使用前一个方法。

### 资源 {#resources}

如果你注册方块并将其放入世界，会发现它缺少纹理等内容。这是因为[纹理][textures]等由 Minecraft 的资源系统处理。在 Minecraft 中添加新方块时，应编写或[生成][datagen]以下文件：

- [方块状态文件][bsfile]
- [方块模型][model]
- [翻译][i18n]
- [战利品表][loottable]
- 一些方块[标签][tags]，例如用于挖掘

对于以上所有内容，也请参考类似原版方块的文件和数据生成器。

## 使用方块 {#using-blocks}

方块很少被直接用于执行事情。事实上，可能 Minecraft 中最常见的两个操作，即获取某个位置的方块、设置某个位置的方块，都使用方块状态，而不是方块。总体设计思路是让方块定义行为，但让行为实际通过方块状态运行。因此，`BlockState` 经常作为参数传给 `Block` 的方法。有关如何使用方块状态，以及如何从方块获取方块状态的更多信息，请参阅[使用方块状态][usingblockstates]。

在若干情况下，`Block` 的多个方法会在不同时间使用。以下小节列出最常见的方块相关流程。除非另有说明，所有方法都会在两个逻辑侧调用，并且应在两侧返回相同结果。

### 放置方块 {#placing-a-block}

方块放置逻辑从 `BlockItem#useOn`（或某个子类的实现，例如用于睡莲的 `PlaceOnWaterBlockItem`）调用。有关游戏如何到达这里的更多信息，请参阅[右键点击物品][rightclick]。实践中，这意味着一旦右键点击某个 `BlockItem`（例如圆石物品），此行为就会被调用。

- 会检查若干前置条件，例如你不是旁观者模式、方块所需的所有特性标志都已启用、目标位置不在世界边界之外。如果至少一个检查失败，流程结束。
- 会对当前位于尝试放置位置的方块调用 `BlockBehaviour#canBeReplaced`。如果返回 `false`，流程结束。在这里返回 `true` 的典型情况包括高草或雪层。
- 调用 `Block#getStateForPlacement`。这里可以根据上下文（包括位置、旋转、方块放置所在面等信息）返回不同方块状态。这对可朝不同方向放置的方块很有用。
- 使用上一步获得的 blockstate 调用 `BlockBehaviour#canSurvive`。如果返回 `false`，流程结束。
- 通过 `Level#setBlock` 调用将 blockstate 设置到 level 中。
    - 在该 `Level#setBlock` 调用中，会调用 `BlockBehaviour#onPlace`。
- 调用 `Block#setPlacedBy`。

### 破坏方块 {#breaking-a-block}

破坏方块稍微复杂一些，因为它需要时间。这个过程可以大致分为三个阶段：“发起”、“挖掘”和“实际破坏”。

- 点击鼠标左键时，进入“发起”阶段。
- 接下来，需要按住鼠标左键，进入“挖掘”阶段。**此阶段的方法每个 tick 都会调用。**
- 如果“继续”阶段未被打断（释放鼠标左键），并且方块被破坏，就进入“实际破坏”阶段。

或者，对于喜欢伪代码的人：

```java
leftClick();
initiatingStage();
while (leftClickIsBeingHeld()) {
    miningStage();
    if (blockIsBroken()) {
        actuallyBreakingStage();
        break;
    }
}
```

以下小节进一步将这些阶段拆解为实际方法调用。有关游戏如何从左键点击到达此流程的信息，请参阅[左键点击物品][leftclick]。

#### “发起”阶段 {#the-initiating-stage}

- 会检查若干前置条件，例如你不是旁观者模式、主手 `ItemStack` 所需的所有特性标志都已启用、相关方块不在世界边界之外。如果至少一个检查失败，流程结束。
- 触发 `PlayerInteractEvent.LeftClickBlock`。如果事件被取消，流程结束。
    - 注意，当事件在客户端被取消时，不会向服务器发送数据包，因此服务器上不会运行逻辑。
    - 不过，在服务器上取消此事件仍会导致客户端代码运行，这可能导致不同步！
- 调用 `BlockBehaviour#attack`。

#### “挖掘”阶段 {#the-mining-stage}

- 触发 `PlayerInteractEvent.LeftClickBlock`。如果事件被取消，流程进入“收尾”阶段。
    - 注意，当事件在客户端被取消时，不会向服务器发送数据包，因此服务器上不会运行逻辑。
    - 不过，在服务器上取消此事件仍会导致客户端代码运行，这可能导致不同步！
- 调用 `BlockBehaviour#getDestroyProgress`，并将其添加到内部破坏进度计数器。
    - `BlockBehaviour#getDestroyProgress` 返回 0 到 1 之间的 float 值，表示每个 tick 应让破坏进度计数器增加多少。
- 相应更新进度叠加层（裂纹纹理）。
- 如果破坏进度大于 1.0（即完成，也就是方块应被破坏），退出“挖掘”阶段并进入“实际破坏”阶段。

#### “实际破坏”阶段 {#the-actually-breaking-stage}

- 调用 `Item#canDestroyBlock`。如果返回 `false`（确定该方块不应被破坏），流程进入“收尾”阶段。
- 如果方块是 `GameMasterBlock` 的实例，则调用 `Player#canUseGameMasterBlocks`。这决定玩家是否有能力破坏仅创造模式方块。如果为 `false`，流程进入“收尾”阶段。
- 仅服务器：调用 `Player#blockActionRestricted`。这决定当前玩家是否不能破坏该方块。如果为 `true`，流程进入“收尾”阶段。
- 仅服务器：触发 `BlockEvent.BreakEvent`。如果被取消，流程进入“收尾”阶段。初始取消状态由上述三个方法决定。
- 调用 `Block#playerWillDestroy`。
- 仅服务器：调用 `IBlockExtension#canHarvestBlock`。这决定方块是否可收获，即破坏后是否有掉落。如果 `Player#preventsBlockDrops` 返回 true，则会忽略此项。
    - 仅服务器：如果 `IBlockExtension#canHarvestBlock` 未在不调用 super 的情况下被重写，则触发 `PlayerEvent.HarvestCheck`。如果 `HarvestCheck#canHarvest` 返回 `false`，则不会调用 `Block#playerDestroy`，从而阻止任何资源或经验掉落。
- 仅服务器：调用 `Item#mineBlock`。
- 调用 `IBlockExtension#onDestroyedByPlayer`。如果它返回 `false`，流程进入“收尾”阶段。
    - 通过 `Level#setBlock` 调用从 level 中移除 blockstate，参数为 `Blocks.AIR.defaultBlockState()` 或当前记录的流体作为 blockstate 参数。
        - 在该 `Level#setBlock` 调用中，会调用 `Block#onRemove`。
    - 如果 `IBlockExtension#onDestroyedByPlayer` 返回 `true`，则调用 `Block#destroy`。
- 仅服务器：如果之前对 `IBlockExtension#canHarvestBlock` 和 `IBlockExtension#onDestroyedByPlayer` 的调用都返回 `true`，则调用 `Block#playerDestroy`。
    - 仅服务器：调用 `Block#dropResources`。这决定挖掘方块时会掉落什么，包括经验。
        - 仅服务器：触发 `BlockDropsEvent`。如果事件被取消，则方块破坏时什么都不会掉落。否则，`BlockDropsEvent#getDrops` 中的每个 `ItemEntity` 都会被添加到当前 level。此外，如果 `getDroppedExperience` 大于 0，则调用 `Block#popExperience`。
            - 仅服务器：调用 `IBlockExtension#getExpDrop`，并由 `EnchantmentHelper#processBlockExperience` 增强。这是在被可能修改之前，为 `BlockDropsEvent#getDroppedExperience` 设置的初始值。
- 仅服务器：如果用于挖掘方块的物品在上述过程中任何时刻损坏，则触发 `PlayerDestroyItemEvent`。

#### 挖掘速度 {#mining-speed}

挖掘速度根据方块硬度、所用[工具][tool]的速度，以及若干实体[属性][attributes]，按以下规则计算：

```java
// 这会返回工具的挖掘速度；如果手持物品为空、不是工具，
// 或不适用于正在破坏的方块，则返回 1。
float destroySpeed = item.getDestroySpeed(blockState);
// 如果有适用工具，则将 minecraft:mining_efficiency 属性作为加法修饰符加入。
if (destroySpeed > 1) {
    destroySpeed += player.getAttributeValue(Attributes.MINING_EFFICIENCY);
}
// 应用急迫或潮涌能量效果。
if (player.hasEffect(MobEffects.HASTE) || player.hasEffect(MobEffects.CONDUIT_POWER)) {
    int haste = player.hasEffect(MobEffects.HASTE)
        ? player.getEffect(MobEffects.HASTE).getAmplifier()
        : 0;
    int conduitPower = player.hasEffect(MobEffects.CONDUIT_POWER)
        ? player.getEffect(MobEffects.CONDUIT_POWER).getAmplifier()
        : 0;
    int amplifier = Math.max(haste, conduitPower);
    destroySpeed *= 1 + (amplifier + 1) * 0.2f;
}
// 应用缓慢挖掘效果。
if (player.hasEffect(MobEffects.MINING_FATIGUE)) {
    destroySpeed *= switch (player.getEffect(MobEffects.MINING_FATIGUE).getAmplifier()) {
        case 0 -> 0.3F;
        case 1 -> 0.09F;
        case 2 -> 0.0027F;
        default -> 8.1E-4F;
    };
}
// 将 minecraft:block_break_speed 属性作为乘法修饰符加入。
destroySpeed *= player.getAttributeValue(Attributes.BLOCK_BREAK_SPEED);
// 如果玩家在水下，则以乘法方式应用水下挖掘速度惩罚。
if (player.isEyeInFluid(FluidTags.WATER)) {
    destroySpeed *= player.getAttributeValue(Attributes.SUBMERGED_MINING_SPEED);
}
// 如果玩家试图在空中破坏方块，则让玩家挖掘速度慢 5 倍。
if (!player.onGround()) {
    destroySpeed /= 5;
}
destroySpeed = /* PlayerEvent.BreakSpeed 事件在这里触发，允许模组作者进一步修改此值。 */;
return destroySpeed;
```

具体代码可参考 `Player#getDestroySpeed`。

### Ticking {#ticking}

Ticking 是一种机制，会每 1 / 20 秒，也就是 50 毫秒（“一个 tick”）更新游戏的一部分。方块提供了不同 ticking 方法，并以不同方式调用。

#### 服务器 Ticking 与 Tick 调度 {#server-ticking-and-tick-scheduling}

`BlockBehaviour#tick` 通过计划 tick 调用。计划 tick 可通过 `Level#scheduleTick(BlockPos, Block, int)` 创建，其中 `int` 表示延迟。原版在各种地方使用它，例如大垂滴叶的倾斜机制高度依赖此系统。其他典型使用者包括各种红石组件。

#### 客户端 Ticking {#client-ticking}

`Block#animateTick` 只在客户端调用，每帧调用一次。这里会发生仅客户端行为，例如火把粒子生成。

#### 天气 Ticking {#weather-ticking}

天气 ticking 由 `Block#handlePrecipitation` 处理，并独立于常规 ticking 运行。它只在服务器上、只在以某种形式下雨时调用，概率为 1/16。例如，炼药锅在雨雪中填充就使用此机制。

#### 随机 Ticking {#random-ticking}

随机 tick 系统独立于常规 ticking 运行。必须通过方块的 `BlockBehaviour.Properties` 调用 `BlockBehaviour.Properties#randomTicks()` 方法来启用随机 tick。这会使方块成为随机 ticking 机制的一部分。

随机 tick 每个 tick 会在一个区块中对一定数量的方块发生。该数量由 `randomTickSpeed` 游戏规则定义。默认值为 3 时，每个 tick 会从区块中选出 3 个随机方块。如果这些方块启用了随机 ticking，则会调用它们各自的 `BlockBehaviour#randomTick` 方法。

Minecraft 中大量机制都会使用随机 ticking，例如植物生长、冰雪融化或铜氧化。

[above]: #one-block-to-rule-them-all
[attributes]: pathname:///docs/entities/attributes
[below]: #deferredregisterblocks-helpers
[blockentities]: ../blockentities/index.md
[blockstates]: states.md
[bsfile]: ../resources/client/models/index.md#blockstate-files
[codec]: ../datastorage/codecs.md#records
[datagen]: ../resources/index.md#data-generation
[i18n]: ../resources/client/i18n.md
[item]: ../items/index.md
[leftclick]: pathname:///docs/items/interactions#left-clicking-an-item
[loottable]: ../resources/server/loottables/index.md
[model]: ../resources/client/models/index.md
[registration]: ../concepts/registries.md#methods-for-registering
[resources]: ../resources/index.md#assets
[rightclick]: pathname:///docs/items/interactions#right-clicking-an-item
[sounds]: ../resources/client/sounds.md
[tags]: ../resources/server/tags.md
[textures]: ../resources/client/textures.md
[tool]: ../items/tools.md
[usingblocks]: #using-blocks
[usingblockstates]: states.md#using-blockstates
