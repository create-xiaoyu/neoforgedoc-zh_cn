# 方块状态 {#blockstates}

你经常会遇到希望一个方块拥有不同状态的情况。例如，小麦作物有八个生长阶段，为每个阶段单独创建一个方块显然不合适。又或者你有一个台阶或类似台阶的方块：一个下半部分状态、一个上半部分状态，以及一个两者都有的状态。

这就是方块状态发挥作用的地方。方块状态是一种表示方块可拥有不同状态的简单方式，例如生长阶段或台阶放置类型。

## 方块状态属性 {#blockstate-properties}

方块状态使用属性系统。一个方块可以拥有多个不同类型的属性。例如，末地传送门框架有两个属性：是否有末影之眼（`eye`，2 个选项），以及它朝向哪个方向放置（`facing`，4 个选项）。因此，末地传送门框架总共有 8（2 * 4）种不同方块状态：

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

如果你的方块没有定义任何方块状态属性，它仍然恰好有一个方块状态，也就是没有任何属性的状态，因为没有可指定的属性。它可以写成 `minecraft:oak_planks[]`，或简单写成 `minecraft:oak_planks`。

与方块一样，每个 `BlockState` 在内存中都只存在一次。这意味着可以也应该使用 `==` 比较 `BlockState`。`BlockState` 也是 final 类，意味着它不能被扩展。**任何功能都应放在对应的 [Block][block] 类中！**

## 何时使用方块状态 {#when-to-use-blockstates}

### 方块状态与独立方块 {#blockstates-vs-separate-blocks}

一个很好的经验法则是：**如果它有不同名称，就应该是独立方块**。例如制作椅子方块时，椅子的方向应是一个属性，而不同木材类型应拆分为不同方块。因此，每种木材类型都有一个椅子方块，而每个椅子方块有四个方块状态（每个方向一个）。

### 方块状态与[方块实体][blockentity] {#blockstates-vs-block-entities}

这里的经验法则是：**如果状态数量有限，使用方块状态；如果状态数量无限或接近无限，使用方块实体。** 方块实体可以存储任意数量的数据，但比方块状态更慢。

方块状态和方块实体可以一起使用。例如，箱子使用方块状态属性处理方向、是否含水或是否成为双箱等内容，而存储物品栏、当前是否打开，或与漏斗交互，则由方块实体处理。

“多少状态对方块状态来说算太多？”这个问题没有明确答案，但我们建议，如果你需要超过 8-9 bit 的数据（即超过几百种状态），就应改用方块实体。

## 实现方块状态 {#implementing-blockstates}

若要实现方块状态属性，请在你的方块类中创建或引用一个 `public static final Property<?>` 常量。虽然你可以自由创建自己的 `Property<?>` 实现，但原版代码提供了几个便利实现，应该能覆盖大多数用例：

- `IntegerProperty`
    - 实现 `Property<Integer>`。定义一个保存整数值的属性。注意，不支持负值。
    - 通过调用 `IntegerProperty#create(String propertyName, int minimum, int maximum)` 创建。
- `BooleanProperty`
    - 实现 `Property<Boolean>`。定义一个保存 `true` 或 `false` 值的属性。
    - 通过调用 `BooleanProperty#create(String propertyName)` 创建。
- `EnumProperty<E extends Enum<E>>`
    - 实现 `Property<E>`。定义一个可以取某个 Enum 类值的属性。
    - 通过调用 `EnumProperty#create(String propertyName, Class<E> enumClass)` 创建。
    - 也可以只使用 Enum 值的一个子集（例如 16 种 `DyeColor` 中的 4 种），详见 `EnumProperty#create` 的重载。
- `DirectionProperty`
    - 扩展 `EnumProperty<Direction>`。定义一个可以取 `Direction` 的属性。
    - 通过调用 `DirectionProperty#create(String propertyName)` 创建。
    - 提供了几个便利谓词。例如，若要获得表示水平方向的属性，调用 `DirectionProperty.create("<name>", Direction.Plane.HORIZONTAL)`；若要获得 X 方向，调用 `DirectionProperty.create("<name>", Direction.Axis.X)`。

`BlockStateProperties` 类包含共享的原版属性，应尽可能使用或引用它们，而不是创建自己的属性。

获得属性常量后，在你的方块类中重写 `Block#createBlockStateDefinition(StateDefinition$Builder)`。在该方法中，调用 `StateDefinition.Builder#add(YOUR_PROPERTY);`。`StateDefinition.Builder#add` 有一个可变参数，因此如果你有多个属性，可以一次性全部添加。

每个方块也都有默认状态。如果没有另外指定，默认状态会使用每个属性的默认值。你可以在构造器中调用 `Block#registerDefaultState(BlockState)` 方法来修改默认状态。

如果你想改变放置方块时使用的 `BlockState`，请重写 `Block#getStateForPlacement(BlockPlaceContext)`。例如，可以根据玩家放置时所站的位置或看向的位置设置方块方向。

为了进一步说明，下面是 `EndPortalFrameBlock` 类相关部分的大致样子：

```java
public class EndPortalFrameBlock extends Block {
    // 注意：可以直接使用 BlockStateProperties 中的值，而不必在这里再次引用。
    // 不过，为了简单和可读性，建议像这样添加常量。
    public static final DirectionProperty FACING = BlockStateProperties.FACING;
    public static final BooleanProperty EYE = BlockStateProperties.EYE;

    public EndPortalFrameBlock(BlockBehaviour.Properties pProperties) {
        super(pProperties);
        // stateDefinition.any() 会从内部集合返回一个随机 BlockState，
        // 但我们无所谓，因为无论如何都会自行设置所有值
        registerDefaultState(stateDefinition.any()
                .setValue(FACING, Direction.NORTH)
                .setValue(EYE, false)
        );
    }

    @Override
    protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> pBuilder) {
        // 属性实际添加到状态的地方
        pBuilder.add(FACING, EYE);
    }

    @Override
    @Nullable
    public BlockState getStateForPlacement(BlockPlaceContext pContext) {
        // 根据 BlockPlaceContext 决定放置该方块时
        // 应使用哪个状态的代码
    }
}
```

## 使用方块状态 {#using-blockstates}

若要从 `Block` 得到 `BlockState`，调用 `Block#defaultBlockState()`。如上所述，默认方块状态可以通过 `Block#registerDefaultState` 修改。

可以调用 `BlockState#getValue(Property<?>)` 获取属性值，并传入要获取值的属性。继续使用末地传送门框架示例，它大致如下：

```java
// EndPortalFrameBlock.FACING 是 DirectionProperty，因此可用于从 BlockState 获取 Direction
Direction direction = endPortalFrameBlockState.getValue(EndPortalFrameBlock.FACING);
```

如果你想获得一份带有不同值集合的 `BlockState`，只需在现有方块状态上调用 `BlockState#setValue(Property<T>, T)`，并传入属性及其值。以我们的拉杆为例，大致如下：

```java
endPortalFrameBlockState = endPortalFrameBlockState.setValue(EndPortalFrameBlock.FACING, Direction.SOUTH);
```

:::note
`BlockState` 是不可变的。这意味着当你调用 `#setValue(Property<T>, T)` 时，并没有真的修改该方块状态。相反，内部会执行一次查找，然后给你所请求的方块状态对象，也就是具有这些精确属性值的唯一对象。这也意味着，如果只调用 `state#setValue` 而不把它保存到变量中（例如存回 `state`），那什么也不会发生。
:::

若要从关卡获取 `BlockState`，使用 `Level#getBlockState(BlockPos)`。

### `Level#setBlock`

若要在关卡中设置 `BlockState`，使用 `Level#setBlock(BlockPos, BlockState, int)`。

`int` 参数值得额外说明，因为它的含义不是一眼就能看出。它表示所谓的更新标志。

为了帮助正确设置更新标志，`Block` 中有若干以 `UPDATE_` 为前缀的 `int` 常量。如果希望组合它们，可以用按位 OR 连接这些常量（例如 `Block.UPDATE_NEIGHBORS | Block.UPDATE_CLIENTS`）。

- `Block.UPDATE_NEIGHBORS` 向相邻方块发送更新。更具体地说，它会调用 `Block#neighborChanged`，而该方法会调用一系列方法，其中大多以某种方式与红石有关。
- `Block.UPDATE_CLIENTS` 将方块更新同步到客户端。
- `Block.UPDATE_INVISIBLE` 明确不在客户端更新。这也会覆盖 `Block.UPDATE_CLIENTS`，导致更新不同步。方块始终会在服务端更新。
- `Block.UPDATE_IMMEDIATE` 强制在客户端主线程重新渲染。
- `Block.UPDATE_KNOWN_SHAPE` 停止邻居更新递归。
- `Block.UPDATE_SUPPRESS_DROPS` 禁用该位置旧方块的方块掉落。
- `Block.UPDATE_MOVE_BY_PISTON` 只由活塞代码使用，用于表示方块被活塞移动。这主要负责延迟光照引擎更新。
- `Block.UPDATE_ALL` 是 `Block.UPDATE_NEIGHBORS | Block.UPDATE_CLIENTS` 的别名。
- `Block.UPDATE_ALL_IMMEDIATE` 是 `Block.UPDATE_NEIGHBORS | Block.UPDATE_CLIENTS | Block.UPDATE_IMMEDIATE` 的别名。
- `Block.NONE` 是 `Block.UPDATE_INVISIBLE` 的别名。

还有一个便利方法 `Level#setBlockAndUpdate(BlockPos pos, BlockState state)`，它会在内部调用 `setBlock(pos, state, Block.UPDATE_ALL)`。

[block]: index.md
[blockentity]: ../blockentities/index.md
