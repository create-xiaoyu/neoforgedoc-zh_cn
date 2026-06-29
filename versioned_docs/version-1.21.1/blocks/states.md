# 方块状态

你经常会遇到想让一个方块拥有不同状态的情况。例如，小麦作物有八个生长阶段，为每个阶段单独创建一个方块会显得不合适。又或者你有一个台阶或类似台阶的方块：一个底部状态，一个顶部状态，以及一个同时包含两者的状态。

这正是方块状态发挥作用的地方。方块状态是表示一个方块可拥有不同状态的简单方式，例如生长阶段或台阶放置类型。

## 方块状态属性 {#blockstate-properties}

方块状态使用属性系统。一个方块可以拥有多个不同类型的属性。例如，末地传送门框架有两个属性：是否有眼睛（`eye`，2 个选项）以及放置朝向（`facing`，4 个选项）。因此，末地传送门框架总共有 8（2 * 4）种不同方块状态：

```
minecraft:end_portal_frame[facing=north,eye=false]
minecraft:end_portal_frame[facing=east,eye=false]
minecraft:end_portal_frame[facing=south,eye=false]
minecraft:end_portal_frame[facing=west,eye=false]
minecraft:end_portal_frame[facing=north,eye=true]
minecraft:end_portal_frame[facing=east,eye=true]
minecraft:end_portal_frame[facing=south,eye=true]
minecraft:end_portal_frame[facing=west,eye=true]
```

记法 `blockid[property1=value1,property2=value,...]` 是以文本形式表示方块状态的标准方式，并在原版的一些位置使用，例如命令中。

如果你的方块没有定义任何方块状态属性，它仍然恰好有一个方块状态，即没有任何属性的那个状态，因为没有属性需要指定。它可以表示为 `minecraft:oak_planks[]`，也可以简单表示为 `minecraft:oak_planks`。

与方块一样，每个 `BlockState` 在内存中都只存在一次。这意味着可以且应该使用 `==` 比较 `BlockState`。`BlockState` 也是 final 类，意味着它不能被扩展。**任何功能都应放在对应的 [Block][block] 类中！**

## 何时使用方块状态 {#when-to-use-blockstates}

### 方块状态与单独方块 {#blockstates-vs-separate-blocks}

一个很好的经验法则是：**如果它有不同名称，它就应该是单独方块**。以制作椅子方块为例：椅子的方向应是一个属性，而不同木材类型应拆分为不同方块。因此，你会为每种木材类型创建一个椅子方块，而每个椅子方块有四种方块状态（每个方向一种）。

### 方块状态与[方块实体][blockentity] {#blockstates-vs-block-entities}

这里的经验法则是：**如果你的状态数量有限，使用方块状态；如果你的状态数量无限或接近无限，使用方块实体。**方块实体可以存储任意数量的数据，但比方块状态更慢。

方块状态和方块实体可以相互配合使用。例如，箱子使用方块状态属性表示方向、是否含水、是否变成大箱子等，而存储物品栏、当前是否打开、与漏斗交互等则由方块实体处理。

“对方块状态来说多少状态算太多？”这个问题没有明确答案，但我们建议，如果你需要超过 8-9 位数据（即超过几百个状态），就应改用方块实体。

## 实现方块状态 {#implementing-blockstates}

要实现方块状态属性，请在你的方块类中创建或引用一个 `public static final Property<?>` 常量。虽然你可以自由创建自己的 `Property<?>` 实现，原版代码已经提供了几个便利实现，应能覆盖大多数用例：

- `IntegerProperty`
    - 实现 `Property<Integer>`。定义一个保存整数值的属性。注意不支持负值。
    - 通过调用 `IntegerProperty#create(String name, int min, int max)` 创建。
- `BooleanProperty`
    - 实现 `Property<Boolean>`。定义一个保存 `true` 或 `false` 值的属性。
    - 通过调用 `BooleanProperty#create(String name)` 创建。
- `EnumProperty<E extends Enum<E>>`
    - 实现 `Property<E>`。定义一个可取某个 Enum 类值的属性。
    - 通过调用 `EnumProperty#create(String name, Class<E> enumClass)` 创建。
    - 也可以只使用 Enum 值的一个子集（例如 16 个 `DyeColor` 中的 4 个），请参阅 `EnumProperty#create` 的重载。

`BlockStateProperties` 类包含共享的原版属性，应尽可能使用或引用它们，而不是创建自己的属性。

拥有属性常量后，在方块类中重写 `Block#createBlockStateDefinition(StateDefinition.Builder)`。在该方法中调用 `StateDefinition.Builder#add(YOUR_PROPERTY);`。`StateDefinition.Builder#add` 有 vararg 参数，因此如果你有多个属性，可以一次性全部添加。

每个方块也会有一个默认状态。如果没有指定其他内容，默认状态会使用每个属性的默认值。你可以在构造函数中调用 `Block#registerDefaultState(BlockState)` 方法更改默认状态。

如果你希望改变放置方块时使用哪个 `BlockState`，请重写 `Block#getStateForPlacement(BlockPlaceContext)`。例如，这可用于根据玩家放置方块时所站位置或所看方向来设置方块方向。

为了进一步说明，下面是 `EndPortalFrameBlock` 类相关部分的样子：

```java
public class EndPortalFrameBlock extends Block {
    // 注意：可以直接使用 BlockStateProperties 中的值，而不是在这里再次引用。
    // 不过，为了简单和可读性，建议像这样添加常量。
    public static final EnumProperty<Direction> FACING = BlockStateProperties.FACING;
    public static final BooleanProperty EYE = BlockStateProperties.EYE;

    public EndPortalFrameBlock(BlockBehaviour.Properties properties) {
        super(properties);
        // stateDefinition.any() 会从内部集合中返回一个随机 BlockState，
        // 这无所谓，因为我们无论如何都会自己设置所有值
        this.registerDefaultState(stateDefinition.any()
                .setValue(FACING, Direction.NORTH)
                .setValue(EYE, false)
        );
    }

    @Override
    protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> builder) {
        // 这里才是真正将属性添加到状态中的地方
        builder.add(FACING, EYE);
    }

    @Override
    @Nullable
    public BlockState getStateForPlacement(BlockPlaceContext ctx) {
        // 根据 BlockPlaceContext，决定放置此方块时
        // 会使用哪个状态的代码
    }
}
```

## 使用方块状态 {#using-blockstates}

要从 `Block` 得到 `BlockState`，请调用 `Block#defaultBlockState()`。默认方块状态可以通过 `Block#registerDefaultState` 更改，如上所述。

可以调用 `BlockState#getValue(Property<?>)` 获取某个属性的值，并传入你想获取值的属性。复用末地传送门框架示例，它大致如下：

```java
// EndPortalFrameBlock.FACING 是 EnumPropery<Direction>，因此可用于从 BlockState 获取 Direction
Direction direction = endPortalFrameBlockState.getValue(EndPortalFrameBlock.FACING);
```

如果你想得到一组不同值的 `BlockState`，只需在现有方块状态上调用 `BlockState#setValue(Property<T>, T)`，并传入属性及其值。对于我们的拉杆，类似这样：

```java
endPortalFrameBlockState = endPortalFrameBlockState.setValue(EndPortalFrameBlock.FACING, Direction.SOUTH);
```

:::note
`BlockState` 是不可变的。这意味着当你调用 `#setValue(Property<T>, T)` 时，并没有真正修改该方块状态。相反，内部会执行一次查找，然后返回你请求的方块状态对象，也就是唯一一个拥有这些精确属性值的对象。这也意味着，只调用 `state#setValue` 而不将其保存到变量中（例如保存回 `state`）不会产生任何效果。
:::

要从 level 中获取 `BlockState`，请使用 `Level#getBlockState(BlockPos)`。

### `Level#setBlock` {#levelsetblock}

要在 level 中设置 `BlockState`，请使用 `Level#setBlock(BlockPos, BlockState, int)`。

`int` 参数值得额外说明，因为它的含义并不直观。它表示所谓的更新标志。

为了帮助正确设置更新标志，`Block` 中有许多以 `UPDATE_` 为前缀的 `int` 常量。如果希望组合它们，可以对这些常量进行按位或（例如 `Block.UPDATE_NEIGHBORS | Block.UPDATE_CLIENTS`）。

- `Block.UPDATE_NEIGHBORS` 向相邻方块发送更新。更具体地说，它会调用 `Block#neighborChanged`，该方法会调用许多方法，其中大多以某种方式与红石相关。
- `Block.UPDATE_CLIENTS` 将方块更新同步到客户端。
- `Block.UPDATE_INVISIBLE` 明确不在客户端更新。这也会覆盖 `Block.UPDATE_CLIENTS`，导致更新不会同步。方块始终会在服务器上更新。
- `Block.UPDATE_IMMEDIATE` 强制在客户端主线程上重新渲染。
- `Block.UPDATE_KNOWN_SHAPE` 停止相邻更新递归。
- `Block.UPDATE_SUPPRESS_DROPS` 禁用该位置旧方块的方块掉落。
- `Block.UPDATE_MOVE_BY_PISTON` 只由活塞代码使用，用于表示方块被活塞移动。这主要负责延迟光照引擎更新。
- `Block.UPDATE_SKIP_SHAPE_UPDATE_ON_WIRE` 由 `ExperimentalRedstoneWireEvaluator` 使用，用于表示是否应跳过形状。这只会在强度改变并非来自放置，或信号的原始来源不是当前红石线时设置。
- `Block.UPDATE_SKIP_BLOCK_ENTITY_SIDEEFFECTS` 阻止调用 `BlockEntity#preRemoveSideEffects`。这通常会阻止方块实体清空其内容。
- `Block.UPDATE_SKIP_ON_PLACE` 阻止调用 `Block#onPlace`。这通常会阻止任何方块处理其初始行为（例如更新铁轨以连接其他方块、生成铁傀儡）。
- `Block.UPDATE_NONE` 是 `Block.UPDATE_INVISIBLE | Block.UPDATE_SKIP_BLOCK_ENTITY_SIDEEFFECTS` 的别名。
- `Block.UPDATE_ALL` 是 `Block.UPDATE_NEIGHBORS | Block.UPDATE_CLIENTS` 的别名。
- `Block.UPDATE_ALL_IMMEDIATE` 是 `Block.UPDATE_NEIGHBORS | Block.UPDATE_CLIENTS | Block.UPDATE_IMMEDIATE` 的别名。
- `Block.UPDATE_SKIP_ALL_SIDEEFFECTS` 是 `Block.UPDATE_SKIP_ON_PLACE | Block.UPDATE_SKIP_BLOCK_ENTITY_SIDEEFFECTS | Block.UPDATE_SUPPRESS_DROPS | Block.UPDATE_KNOWN_SHAPE` 的别名。

还有一个便利方法 `Level#setBlockAndUpdate(BlockPos pos, BlockState state)`，它会在内部调用 `setBlock(pos, state, Block.UPDATE_ALL)`。

[block]: index.md
[blockentity]: ../blockentities/index.md
