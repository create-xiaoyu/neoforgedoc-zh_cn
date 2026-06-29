# 方块 {#blocks}

方块是 Minecraft 世界的基础。它们构成了所有地形、结构和机器。如果你对制作 mod 感兴趣，很可能就会想添加一些方块。本页会引导你创建方块，并介绍你可以用它们做的一些事情。

## 唯一方块统领一切 {#one-block-to-rule-them-all}

在开始之前，需要理解一件重要的事：游戏中每种方块永远只有一个实例。一个世界由许多不同位置上对这一个方块的成千上万个引用组成。换句话说，同一个方块只是被显示了很多次。

因此，方块只应实例化一次，并且只应在[注册][registration]期间实例化。方块注册后，你就可以按需使用已注册的引用。

不同于大多数其他注册表，方块可以使用 `DeferredRegister` 的专门版本，名为 `DeferredRegister.Blocks`。`DeferredRegister.Blocks` 基本上类似 `DeferredRegister<Block>`，但有一些小差异：

- 它们通过 `DeferredRegister.createBlocks("yourmodid")` 创建，而不是常规的 `DeferredRegister.create(...)` 方法。
- `#register` 返回 `DeferredBlock<T extends Block>`，它扩展 `DeferredHolder<Block, T>`。`T` 是我们正在注册的方块类类型。
- 有一些用于注册方块的辅助方法。更多详情见[下文][below]。

现在，来注册我们的方块：

```java
// BLOCKS 是 DeferredRegister.Blocks
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.register("my_block", () -> new Block(...));
```

注册方块后，对新 `my_block` 的所有引用都应使用这个常量。例如，如果你想检查给定位置的方块是否为 `my_block`，代码大致如下：

```java
level.getBlockState(position) // 返回给定关卡（世界）中给定位置放置的方块状态
        //highlight-next-line
        .is(MyBlockRegistrationClass.MY_BLOCK);
```

这种做法还有一个便利效果：`block1 == block2` 可以工作，并且可以用来代替 Java 的 `equals` 方法（当然，使用 `equals` 仍然能工作，但没有意义，因为它本来就是按引用比较）。

:::danger
不要在注册之外调用 `new Block()`！一旦这样做，事情就可能并且将会出问题：

- 方块必须在注册表未冻结时创建。NeoForge 会为你解冻注册表并稍后再次冻结，因此注册阶段就是创建方块的时间窗口。
- 如果你在注册表再次冻结后尝试创建和/或注册方块，游戏会崩溃并报告一个 `null` 方块，这可能非常令人困惑。
- 如果你仍然设法留下了一个悬空的方块实例，游戏在同步和保存时不会识别它，并会用空气替换它。
:::

## 创建方块 {#creating-blocks}

如前所述，我们从创建 `DeferredRegister.Blocks` 开始：

```java
public static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks("yourmodid");
```

### 基础方块 {#basic-blocks}

对于不需要特殊功能的简单方块（例如圆石、木板等），可以直接使用 `Block` 类。为此，在注册期间，用 `BlockBehaviour.Properties` 参数实例化 `Block`。该 `BlockBehaviour.Properties` 参数可以使用 `BlockBehaviour.Properties#of` 创建，并可以通过调用其方法进行自定义。其中最重要的方法包括：

- `destroyTime` - 决定方块被破坏所需的时间。
    - 石头的破坏时间为 1.5，泥土为 0.5，黑曜石为 50，基岩为 -1（不可破坏）。
- `explosionResistance` - 决定方块的爆炸抗性。
    - 石头的爆炸抗性为 6.0，泥土为 0.5，黑曜石为 1,200，基岩为 3,600,000。
- `sound` - 设置方块被敲击、破坏或放置时发出的声音。
    - 默认值为 `SoundType.STONE`。更多详情见[声音页面][sounds]。
- `lightLevel` - 设置方块的发光等级。接收一个以 `BlockState` 为参数并返回 0 到 15 之间值的函数。
    - 例如，荧石使用 `state -> 15`，火把使用 `state -> 14`。
- `friction` - 设置方块的摩擦力（滑溜程度）。
    - 默认值为 0.6。冰使用 0.98。

因此，一个简单实现大致如下：

```java
// BLOCKS 是 DeferredRegister.Blocks
public static final DeferredBlock<Block> MY_BETTER_BLOCK = BLOCKS.register(
        "my_better_block", 
        () -> new Block(BlockBehaviour.Properties.of()
                //highlight-start
                .destroyTime(2.0f)
                .explosionResistance(10.0f)
                .sound(SoundType.GRAVEL)
                .lightLevel(state -> 7)
                //highlight-end
        ));
```

更多文档请查看 `BlockBehaviour.Properties` 的源代码。若要查看更多示例，或查看 Minecraft 使用的值，请查看 `Blocks` 类。

:::note
需要理解的是，世界中的方块和物品栏中的方块并不是同一回事。物品栏中看起来像方块的东西实际上是 `BlockItem`，这是一种特殊[物品][item]，使用时会放置方块。这也意味着创造模式标签页或最大堆叠数量等内容由对应的 `BlockItem` 处理。

`BlockItem` 必须与方块分开注册。这是因为方块不一定需要物品，例如它本来就不打算被收集（比如火）。
:::

### 更多功能 {#more-functionality}

直接使用 `Block` 只能创建非常基础的方块。如果你想添加功能，例如玩家交互或不同的碰撞箱，就需要一个扩展 `Block` 的自定义类。`Block` 类有许多方法可以重写以执行不同操作；更多信息请参阅 `Block`、`BlockBehaviour` 和 `IBlockExtension` 类。另请参阅下方[使用方块][usingblocks]部分，其中列出了一些方块最常见的用例。

如果你想制作具有不同变体的方块（比如有下半、上半和双层变体的台阶），应使用[方块状态][blockstates]。最后，如果你想让方块存储额外数据（比如会存储物品栏的箱子），应使用[方块实体][blockentities]。这里的经验法则是：如果状态数量有限且相对较少（最多几百种状态），使用方块状态；如果状态数量无限或接近无限，使用方块实体。

### `DeferredRegister.Blocks` 辅助方法 {#deferredregisterblocks-helpers}

上文已经讨论过如何创建 `DeferredRegister.Blocks`，以及它会返回 `DeferredBlock`。现在来看一下这个专门的 `DeferredRegister` 还提供了哪些其他工具。先从 `#registerBlock` 开始：

```java
public static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks("yourmodid");

public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerBlock(
        "example_block",
        Block::new, // 属性将传入的工厂。
        BlockBehaviour.Properties.of() // 要使用的属性。
);
```

在内部，它只是通过把 properties 参数应用到提供的方块工厂（通常是构造器），调用 `BLOCKS.register("example_block", () -> new Block(BlockBehaviour.Properties.of()))`。

如果你想使用 `Block::new`，可以完全省略工厂：

```java
public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerSimpleBlock(
        "example_block",
        BlockBehaviour.Properties.of() // 要使用的属性。
);
```

这与前一个示例做的事情完全相同，只是稍短一些。当然，如果你想使用 `Block` 的子类，而不是 `Block` 本身，就必须使用前一个方法。

### 资源 {#resources}

如果你注册方块并将其放入世界，会发现它缺少纹理等内容。这是因为[纹理][textures]等内容由 Minecraft 的资源系统处理。若要把纹理应用到方块上，必须提供一个[模型][model]和一个[方块状态文件][bsfile]，将该方块与纹理和形状关联起来。更多信息请阅读链接文章。

## 使用方块 {#using-blocks}

方块很少被直接用来执行操作。事实上，Minecraft 中最常见的两个操作：获取某位置的方块，以及在某位置设置方块，使用的是方块状态，而不是方块。整体设计思路是让方块定义行为，但行为实际通过方块状态运行。因此，`BlockState` 经常作为参数传入 `Block` 的方法。关于方块状态如何使用，以及如何从方块获取方块状态，见[使用方块状态][usingblockstates]。

在多种情况下，`Block` 的多个方法会在不同时间使用。以下小节列出最常见的方块相关流程。除非另有说明，所有方法都会在两个逻辑侧调用，并应在两侧返回相同结果。

### 放置方块 {#placing-a-block}

方块放置逻辑从 `BlockItem#useOn` 调用（或其某个子类的实现，例如用于睡莲的 `PlaceOnWaterBlockItem`）。关于游戏如何到达这里，见[交互流程][interactionpipeline]。实际来说，这意味着一旦右键点击 `BlockItem`（例如圆石物品），该行为就会被调用。

- 会检查若干先决条件，例如你不是旁观者模式、方块所需的所有功能标志均已启用，或目标位置不在世界边界之外。如果任一检查失败，流程结束。
- 对当前位于尝试放置方块位置的方块调用 `Block#canBeReplaced`。如果它返回 `false`，流程结束。这里返回 `true` 的显著例子包括高草和雪层。
- 调用 `Block#getStateForPlacement`。这里可以根据上下文（包括位置、旋转以及方块放置在哪一侧等信息）返回不同方块状态。例如，这对可朝不同方向放置的方块很有用。
- 使用上一步获得的方块状态调用 `Block#canSurvive`。如果它返回 `false`，流程结束。
- 通过 `Level#setBlock` 调用把方块状态设置到关卡中。
    - 在该 `Level#setBlock` 调用中，会调用 `Block#onPlace`。
- 调用 `Block#setPlacedBy`。

### 破坏方块 {#breaking-a-block}

破坏方块稍微复杂一些，因为它需要时间。这个过程大致可以分为三个阶段：“开始”、“挖掘”和“实际破坏”。

- 点击鼠标左键时，进入“开始”阶段。
- 接着，需要按住鼠标左键，进入“挖掘”阶段。**此阶段的方法每 tick 都会调用。**
- 如果“持续”阶段没有被中断（松开鼠标左键），并且方块被破坏，则进入“实际破坏”阶段。

如果你更喜欢伪代码：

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

以下小节进一步把这些阶段拆分为实际方法调用。

#### “开始”阶段 {#the-initiating-stage}

- 仅客户端：使用鼠标左键和主手触发 `InputEvent.InteractionKeyMappingTriggered`。如果事件被取消，流程结束。
- 会检查若干先决条件，例如你不是旁观者模式、主手中 `ItemStack` 所需的所有功能标志均已启用，或相关方块不在世界边界之外。如果任一检查失败，流程结束。
- 触发 `PlayerInteractEvent.LeftClickBlock`。如果事件被取消，流程结束。
    - 注意，当客户端上的事件被取消时，不会向服务端发送数据包，因此服务端不会运行任何逻辑。
    - 不过，在服务端取消该事件仍会导致客户端代码运行，这可能造成不同步！
- 调用 `Block#attack`。

#### “挖掘”阶段 {#the-mining-stage}

- 触发 `PlayerInteractEvent.LeftClickBlock`。如果事件被取消，流程移动到“结束”阶段。
    - 注意，当客户端上的事件被取消时，不会向服务端发送数据包，因此服务端不会运行任何逻辑。
    - 不过，在服务端取消该事件仍会导致客户端代码运行，这可能造成不同步！
- 调用 `Block#getDestroyProgress`，并将其加入内部破坏进度计数器。
    - `Block#getDestroyProgress` 返回 0 到 1 之间的 float 值，表示每 tick 破坏进度计数器应增加多少。
- 相应更新进度叠加层（裂纹纹理）。
- 如果破坏进度大于 1.0（即完成，也就是方块应被破坏），则退出“挖掘”阶段并进入“实际破坏”阶段。

#### “实际破坏”阶段 {#the-actually-breaking-stage}

- 调用 `IItemExtension#onBlockStartBreak`。如果它返回 `true`（表示方块不应被破坏），流程移动到“结束”阶段。
- 仅服务端：调用 `IBlockExtension#canHarvestBlock`。这会决定方块是否可收获，也就是破坏后是否有掉落物。
- 调用 `IBlockExtension#onDestroyedByPlayer`。如果它返回 `false`，流程移动到“结束”阶段。在该 `IBlockExtension#onDestroyedByPlayer` 调用中：
    - 调用 `Block#playerWillDestroy`。
    - 通过 `Level#setBlock` 调用从关卡移除方块状态，方块状态参数为 `Blocks.AIR.defaultBlockState()`。
        - 在该 `Level#setBlock` 调用中，会调用 `Block#onRemove`。
- 调用 `Block#destroy`。
- 仅服务端：如果先前对 `IBlockExtension#canHarvestBlock` 的调用返回 `true`，则调用 `Block#playerDestroy`。
- 仅服务端：调用 `IBlockExtension#getExpDrop`。
- 仅服务端：如果先前的 `IBlockExtension#getExpDrop` 调用返回大于 0 的值，则用该结果调用 `Block#popExperience`。

### Tick 机制 {#ticking}

Ticking 是一种每 1 / 20 秒，也就是 50 毫秒（“一个 tick”）更新游戏部分内容的机制。方块提供了不同的 ticking 方法，它们会以不同方式调用。

#### 服务端 ticking 和 tick 调度 {#server-ticking-and-tick-scheduling}

`Block#tick` 通过计划 tick 调用。计划 tick 可以通过 `Level#scheduleTick(BlockPos, Block, int)` 创建，其中 `int` 表示延迟。原版在许多地方使用它，例如大垂滴叶的倾斜机制严重依赖该系统。其他显著使用者还包括各种红石组件。

#### 客户端 ticking {#client-ticking}

`Block#animateTick` 只在客户端调用，每帧调用一次。客户端专用行为（例如火把粒子生成）就在这里发生。

#### 天气 ticking {#weather-ticking}

天气 ticking 由 `Block#handlePrecipitation` 处理，并独立于常规 ticking 运行。它只在服务端调用，并且只在以某种形式下雨时调用，概率为 1/16。例如，雨或雪中会装水的炼药锅就使用了它。

#### 随机 ticking {#random-ticking}

随机 tick 系统独立于常规 ticking 运行。必须通过方块的 `BlockBehaviour.Properties` 调用 `BlockBehaviour.Properties#randomTicks()` 方法启用随机 tick。这会让方块成为随机 ticking 机制的一部分。

随机 tick 每 tick 会在一个区块中对固定数量的方块发生。该数量由 `randomTickSpeed` 游戏规则定义。默认值为 3 时，每 tick 会从区块中选择 3 个随机方块。如果这些方块启用了随机 ticking，则会调用它们各自的 `Block#randomTick` 方法。

`Block#randomTick` 默认调用 `Block#tick`，通常应重写的是后者。只有当你明确想让随机 ticking 和常规（计划）ticking 拥有不同行为时，才应重写 `Block#randomTick`。

Minecraft 中大量机制使用随机 ticking，例如植物生长、冰雪融化或铜氧化。

[above]: #one-block-to-rule-them-all
[below]: #deferredregisterblocks-helpers
[blockentities]: ../blockentities/index.md
[blockstates]: states.md
[bsfile]: ../resources/client/models/index.md#blockstate-files
[events]: ../concepts/events.md
[interactionpipeline]: ../items/interactionpipeline.md
[item]: ../items/index.md
[model]: ../resources/client/models/index.md
[registration]: ../concepts/registries.md#methods-for-registering
[resources]: ../resources/index.md#assets
[sounds]: ../resources/client/sounds.md
[textures]: ../resources/client/textures.md
[usingblocks]: #using-blocks
[usingblockstates]: states.md#using-blockstates
