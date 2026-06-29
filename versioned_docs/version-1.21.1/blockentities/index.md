# 方块实体

当[方块][block]需要存储不适合用[方块状态][blockstate]表示的数据时，可以使用方块实体。对于选项数量不有限的数据（例如物品栏），尤其如此。方块实体是静止的并绑定到一个方块，但除此之外与[实体][entities]有很多相似之处，因此得名。

:::note
如果你的方块可能状态数量有限且相对较少（= 最多几百个），可能应考虑改用[方块状态][blockstate]。
:::

## 创建并注册方块实体 {#creating-and-registering-block-entities}

与实体类似、但不同于方块，`BlockEntity` 类表示方块实体实例，而不是[已注册][registration]的单例对象。单例则通过 `BlockEntityType<?>` 类表示。要创建新的方块实体，我们两者都需要。

先创建我们的方块实体类：

```java
public class MyBlockEntity extends BlockEntity {
    public MyBlockEntity(BlockPos pos, BlockState state) {
        super(type, pos, state);
    }
}
```

你可能已经注意到，我们向 super 构造函数传入了一个未定义变量 `type`。先暂时保留这个未定义变量，然后转到注册部分。

[注册][registration]的方式与实体类似。我们创建关联单例类 `BlockEntityType<?>` 的实例，并将其注册到方块实体类型注册表，如下所示：

```java
public static final DeferredRegister<BlockEntityType<?>> BLOCK_ENTITY_TYPES =
        DeferredRegister.create(Registries.BLOCK_ENTITY_TYPE, ExampleMod.MOD_ID);

public static final Supplier<BlockEntityType<MyBlockEntity>> MY_BLOCK_ENTITY = BLOCK_ENTITY_TYPES.register(
        "my_block_entity",
        // 方块实体类型。
        () -> new BlockEntityType<>(
                // 用于构造方块实体实例的 supplier。
                MyBlockEntity::new,
                // 一个可选值；为 true 时，只允许拥有 OP 权限的玩家
                // 加载 NBT 数据（例如放置一个方块物品）
                false,
                // 可以拥有此方块实体的方块 vararg。
                // 这里假设被引用的方块作为 DeferredBlock<Block> 存在。
                MyBlocks.MY_BLOCK_1.get(), MyBlocks.MY_BLOCK_2.get()
        )
);
```

:::note
记得必须将 `DeferredRegister` 注册到[模组事件总线][modbus]！
:::

现在有了方块实体类型，我们可以用它替换之前留下的 `type` 变量：

```java
public class MyBlockEntity extends BlockEntity {
    public MyBlockEntity(BlockPos pos, BlockState state) {
        super(MY_BLOCK_ENTITY.get(), pos, state);
    }
}
```

:::info
这个设置流程之所以相当令人困惑，是因为 `BlockEntityType` 期望一个 `BlockEntityType.BlockEntitySupplier<T extends BlockEntity>`，它基本上是一个 `BiFunction<BlockPos, BlockState, T extends BlockEntity>`。因此，拥有一个可直接用 `::new` 引用的构造函数非常有利。不过，我们还需要向 `BlockEntity` 默认且唯一的构造函数提供构造出的方块实体类型，因此需要在若干位置传递引用。
:::

最后，我们需要修改与该方块实体关联的方块类。这意味着不能把方块实体附加到简单的 `Block` 实例上，而是需要一个子类：

```java
// 关键部分是实现 EntityBlock 接口，并重写 #newBlockEntity 方法。
public class MyEntityBlock extends Block implements EntityBlock {
    // 委托给 super 的构造函数。
    public MyEntityBlock(BlockBehaviour.Properties properties) {
        super(properties);
    }

    // 在这里返回我们的方块实体新实例。
    @Override
    public BlockEntity newBlockEntity(BlockPos pos, BlockState state) {
        return new MyBlockEntity(pos, state);
    }
}
```

然后，当然还需要在[方块注册][blockreg]中使用此类作为类型：

```java
public static final DeferredBlock<MyEntityBlock> MY_BLOCK_1 =
        BLOCKS.register("my_block_1", () -> new MyEntityBlock( /* ... */ ));
public static final DeferredBlock<MyEntityBlock> MY_BLOCK_2 =
        BLOCKS.register("my_block_2", () -> new MyEntityBlock( /* ... */ ));
```

## 存储数据 {#storing-data}

`BlockEntity` 的主要用途之一是存储数据。方块实体上的数据存储可以通过两种方式完成：读取和写入[值 I/O][valueio]，或使用[数据附件][dataattachments]。本节会介绍读取和写入值 I/O；关于数据附件，请参阅链接文章。

:::info
顾名思义，数据附件的主要用途是向现有方块实体附加数据，例如原版或其他模组提供的方块实体。对于你自己模组的方块实体，更推荐直接保存到值 I/O 并从中加载。
:::

可以分别使用 `#loadAdditional` 和 `#saveAdditional` 方法从[值 I/O][valueio]读取数据和向其写入数据。这些方法会在方块实体同步到磁盘或通过网络同步时调用。

```java
public class MyBlockEntity extends BlockEntity {
    // 这可以是你想要的任意类型的任意值，只要能以某种方式序列化到值 I/O。
    // 为了示例，我们使用 int。
    private int value;

    public MyBlockEntity(BlockPos pos, BlockState state) {
        super(MY_BLOCK_ENTITY.get(), pos, state);
    }

    // 在这里从传入的 ValueInput 读取值。
    @Override
    public void loadAdditional(ValueInput input) {
        super.loadAdditional(input);
        // 如果不存在，则默认为 0。更多信息请参阅 ValueIO 文章。
        this.value = input.getIntOr("value", 0);
    }

    // 在这里将值保存到传入的 ValueOutput。
    @Override
    public void saveAdditional(ValueOutput output) {
        super.saveAdditional(output);
        output.putInt("value", this.value);
    }
}
```

在两个方法中，调用 super 都很重要，因为它会添加位置等基础信息。标签名 `id`、`x`、`y`、`z`、`NeoForgeData` 和 `neoforge:attachments` 被 super 方法保留，因此你不应自行使用它们。

当然，你会想设置其他值，而不是只使用默认值。可以像处理任何其他字段一样自由设置。不过，如果你希望游戏保存这些更改，之后必须调用 `#setChanged()`，它会将方块实体所在区块标记为 dirty（= 需要保存）。如果不调用该方法，方块实体可能会在保存期间被跳过，因为 Minecraft 的保存系统只会保存已标记为 dirty 的区块。

### 移除方块实体 {#removing-block-entities}

有时，你可能希望方块实体在移除时导出其存储数据（例如，被玩家破坏时掉落其物品栏）。在这些情况下，逻辑应在 `BlockEntity#preRemoveSideEffects` 中处理。默认情况下，如果你的方块实体实现了 [`Container`][container]，则方块实体会掉落其存储内容。

```java
public class MyBlockEntity extends BlockEntity {

    @Override
    public void preRemoveSideEffects(BlockPos pos, BlockState state) {
        super.preRemoveSideEffects(pos, state);
        // 在这里执行移除时任何剩余的导出逻辑。
    }
}
```

:::warning
使用设置了 `Block.UPDATE_SKIP_BLOCK_ENTITY_SIDEEFFECTS` 标志移除的方块不会调用此方法。这通常发生在使用 clone 命令，或以严格模式放置结构时。
:::

如果相邻方块需要知道方块实体被破坏（例如，物品栏通过比较器输出红石信号），那么你的方块应重写 `BlockBehaviour#affectNeighborsAfterRemoval`。输出红石信号的方块实体通常会在这里调用 `Containers#updateNeighboursAfterDestroy`。

```java
public class MyEntityBlock extends Block implements EntityBlock {

    @Override
    protected void affectNeighborsAfterRemoval(BlockState state, ServerLevel level, BlockPos pos, boolean movedByPiston) {
        // 处理你想对周围相邻方块执行的任何逻辑
        Containers.updateNeighboursAfterDestroy(state, level, pos);
    }
}
```

## Ticker {#tickers}

方块实体另一个非常常见的用途是 ticking，通常会与某些已存储数据结合使用。Ticking 指每个游戏 tick 执行一些代码。这通过重写 `EntityBlock#getTicker` 并返回一个 `BlockEntityTicker` 完成；它基本上是一个带四个参数（level、位置、blockstate 和方块实体）的 consumer，如下所示：

```java
// 注意：ticker 定义在方块中，而不是方块实体中。不过，将 ticking 逻辑以某种方式
// 保留在方块实体中是好习惯，例如定义一个 static #tick 方法。
public class MyEntityBlock extends Block implements EntityBlock {
    // 这里还有其他内容

    // 由于泛型转换，我们这里使用第二个方法
    // 如果扩展 `BaseEntityBlock`，该方法在那里也作为 protected static 方法可用
    private static <E extends BlockEntity, A extends BlockEntity> @Nullable BlockEntityTicker<A> createTickerHelper(
        BlockEntityType<A> type, BlockEntityType<E> checkedType, BlockEntityTicker<? super E> ticker
    ) {
        return checkedType == type ? (BlockEntityTicker<A>) ticker : null;
    }

    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState state, BlockEntityType<T> type) {
        // 你可以根据想要的任意因素返回不同 ticker。常见用例包括
        // 在客户端或服务器上返回不同 ticker，一开始只 tick 一侧，
        // 或只为某些 blockstate 返回 ticker（例如使用“我的机器正在工作”这类方块状态属性时）。
        return createTickerHelper(type, MY_BLOCK_ENTITY.get(), MyBlockEntity::tick);
    }
}

public class MyBlockEntity extends BlockEntity {
    // 这里还有其他内容

    // 此方法签名与 BlockEntityTicker 函数式接口的签名匹配。
    public static void tick(Level level, BlockPos pos, BlockState state, MyBlockEntity blockEntity) {
        // 你想在 ticking 期间做的任何事情。
        // 例如，你可以在这里改变制作进度值或消耗能量。
    }
}
```

请注意，`#tick` 方法确实每个 tick 都会调用。因此，如果可以，应避免在这里进行大量复杂计算，例如只每 X 个 tick 计算一次，或缓存结果。

## 同步 {#syncing}

方块实体逻辑通常在服务器上运行。因此，我们需要告诉客户端我们正在做什么。做到这一点有三种方式：在区块加载时同步、在方块更新时同步，或使用自定义数据包。通常应只在必要时同步信息，以免不必要地堵塞网络。

### 在区块加载时同步 {#syncing-on-chunk-load}

每次从网络或磁盘读取区块时，都会加载区块（进而使用此方法）。要在这里发送数据，需要重写以下方法：

```java
public class MyBlockEntity extends BlockEntity {
    // ...

    // 在这里创建更新标签。对于只有少数字段的方块实体，可以直接调用 #saveWithoutMetadata。
    @Override
    public CompoundTag getUpdateTag(HolderLookup.Provider registries) {
        return this.saveWithoutMetadata(registries);
    }

    // 在这里处理收到的更新标签。默认实现会在这里调用 #loadWithComponents，
    // 因此如果你不打算做除此之外的任何事情，就不需要重写此方法。
    @Override
    public void handleUpdateTag(ValueInput input) {
        super.handleUpdateTag(input);
    }
}
```

### 在方块更新时同步 {#syncing-on-block-update}

此方法会在每次发生方块更新时使用。方块更新必须手动触发，但通常处理速度比区块同步更快。

```java
public class MyBlockEntity extends BlockEntity {
    // ...

    // 在这里创建更新标签，如上所示。
    @Override
    public CompoundTag getUpdateTag(HolderLookup.Provider registries) {
        return this.saveWithoutMetadata(registries);
    }

    // 在这里返回我们的数据包。此方法返回非 null 结果会告诉游戏使用此数据包进行同步。
    @Override
    public Packet<ClientGamePacketListener> getUpdatePacket() {
        // 数据包使用 #getUpdateTag 返回的 CompoundTag。#create 还有一个替代重载，
        // 允许你指定自定义更新标签，包括省略客户端可能不需要的数据。
        return ClientboundBlockEntityDataPacket.create(this);
    }

    // 可选：在收到数据包时运行某些自定义逻辑。
    // super/默认实现会转发到 #loadWithComponents。
    @Override
    public void onDataPacket(Connection connection, ValueInput input) {
        super.onDataPacket(connection, input);
        // 在这里做你需要做的事情。
    }
}
```

要实际发送数据包，必须在服务器上调用 `Level#sendBlockUpdated(BlockPos pos, BlockState oldState, BlockState newState, int flags)` 来触发更新通知。位置应是方块实体的位置，可通过 `BlockEntity#getBlockPos` 获取。两个 blockstate 参数可以都是方块实体位置处的 blockstate，可通过 `BlockEntity#getBlockState` 获取。最后，`flags` 参数是一个更新掩码，与 [`Level#setBlock`][setblock] 中使用的一样。

### 使用自定义数据包 {#using-a-custom-packet}

通过使用专用更新数据包，你可以在需要时自行发送数据包。这是最灵活但也最复杂的变体，因为它需要设置网络处理器。你可以使用 `PacketDistrubtor#sendToPlayersTrackingChunk` 向所有正在跟踪该方块实体的玩家发送数据包。更多信息请参阅[网络][networking]部分。

:::caution
进行安全检查很重要，因为消息到达玩家时，`BlockEntity` 可能已经被销毁/替换。还应通过 `Level#hasChunkAt` 检查区块是否已加载。
:::

[block]: ../blocks/index.md
[blockreg]: ../blocks/index.md#basic-blocks
[blockstate]: ../blocks/states.md
[container]: ../inventories/container.md
[dataattachments]: ../datastorage/attachments.md
[entities]: pathname:///docs/entities
[modbus]: ../concepts/events.md#event-buses
[networking]: ../networking/index.md
[registration]: ../concepts/registries.md#methods-for-registering
[setblock]: ../blocks/states.md#levelsetblock
[valueio]: pathname:///docs/datastorage/valueio
