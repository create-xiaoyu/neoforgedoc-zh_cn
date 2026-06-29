# 方块实体 {#block-entities}

`BlockEntity` 类似绑定到方块上的简化版 `Entity`。它们用于存储动态数据、执行基于 tick 的任务，以及进行动态渲染。原版 Minecraft 中的一些例子包括箱子的物品栏处理、熔炉的烧炼逻辑，或信标的区域效果。mod 中还存在更高级的例子，例如采石场、分拣机器、管道和显示器。

:::note
`BlockEntity` 并不能解决所有问题，使用不当还会造成卡顿。能避免时，请尽量避免使用它们。
:::

## 注册 {#registering}

方块实体会动态创建和移除，因此它们本身不是注册表对象。

若要创建 `BlockEntity`，需要扩展 `BlockEntity` 类。因此，会改为注册另一个对象，以便轻松创建并引用该动态对象的*类型*。对于 `BlockEntity`，这些对象称为 `BlockEntityType`。

`BlockEntityType` 可以像其他注册表对象一样被[注册][registration]。若要构造 `BlockEntityType`，可以通过 `BlockEntityType$Builder#of` 使用其构建器形式。它接收两个参数：一个 `BlockEntityType.BlockEntitySupplier`，该 supplier 接收 `BlockPos` 和 `BlockState` 来创建关联 `BlockEntity` 的新实例；以及一个 `Block` 可变参数列表，表示此 `BlockEntity` 可以附加到哪些方块上。通过调用 `BlockEntityType$Builder#build` 构建 `BlockEntityType`。它接收一个 `Type`，表示在 `DataFixer` 中用于引用此注册表对象的类型安全引用。由于 `DataFixer` 对 mod 来说是可选系统，这里可以传入 `null`。

```java
// 对于某个 DeferredRegister<BlockEntityType<?>> REGISTER
public static final Supplier<BlockEntityType<MyBE>> MY_BE = REGISTER.register("mybe", () -> BlockEntityType.Builder.of(MyBE::new, validBlocks).build(null));

// 在 MyBE 中，一个 BlockEntity 子类
public MyBE(BlockPos pos, BlockState state) {
  super(MY_BE.get(), pos, state);
}
```

## 创建 `BlockEntity` {#creating-a-blockentity}

若要创建 `BlockEntity` 并将其附加到 `Block`，必须在你的 `Block` 子类上实现 `EntityBlock` 接口。必须实现 `EntityBlock#newBlockEntity(BlockPos, BlockState)` 方法，并返回你的 `BlockEntity` 的新实例。

## 在 `BlockEntity` 中存储数据 {#storing-data-within-your-blockentity}

若要保存数据，请重写以下两个方法：

```java
BlockEntity#saveAdditional(CompoundTag tag, HolderLookup.Provider registries)

BlockEntity#loadAdditional(CompoundTag tag, HolderLookup.Provider registries)
```

每当包含该 `BlockEntity` 的 `LevelChunk` 从标签加载或保存到标签时，都会调用这些方法。使用它们读写你的方块实体类中的字段。

:::note
每当你的数据发生变化时，都需要调用 `BlockEntity#setChanged`；否则，保存关卡时，包含你的 `BlockEntity` 的 `LevelChunk` 可能会被跳过。
:::

:::danger
调用 `super` 方法非常重要！

标签名称 `id`、`x`、`y`、`z`、`NeoForgeData` 和 `neoforge:attachments` 被 `super` 方法保留。
:::

## 让 `BlockEntity` tick {#ticking-blockentities}

如果你需要会 tick 的 `BlockEntity`，例如跟踪烧炼过程中的进度，则必须在 `EntityBlock` 中实现并重写另一个方法：`EntityBlock#getTicker(Level, BlockState, BlockEntityType)`。它可以根据用户所处的逻辑侧实现不同 ticker，也可以只实现一个通用 ticker。无论哪种情况，都必须返回一个 `BlockEntityTicker`。由于这是一个函数式接口，它可以直接接收一个表示 ticker 的方法：

```java
// 在某个 Block 子类中

// 由于泛型转换，这里使用第二个方法
// 如果扩展 `BaseEntityBlock`，该方法也会作为 protected static 方法在那里可用
private static <E extends BlockEntity, A extends BlockEntity> @Nullable BlockEntityTicker<A> createTickerHelper(
    BlockEntityType<A> type, BlockEntityType<E> checkedType, BlockEntityTicker<? super E> ticker
) {
    return checkedType == type ? (BlockEntityTicker<A>) ticker : null;
}

@Nullable
@Override
public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level level, BlockState state, BlockEntityType<T> type) {
    // 你可以根据任何想要的因素在这里返回不同 ticker。常见用例包括
    // 在客户端或服务端返回不同 ticker，一开始就只让一侧 tick，
    // 或只为某些方块状态返回 ticker（例如使用“我的机器正在工作”的方块状态属性时）。
    return createTickerHelper(type, MY_BLOCK_ENTITY.get(), MyBlockEntity::tick);
}

// 在 MyBlockEntity 中
public static void tick(Level level, BlockPos pos, BlockState state, MyBlockEntity blockEntity) {
  // 执行操作
}
```

:::note
该方法每 tick 调用一次；因此，应避免在这里进行复杂计算。如果可以，应每 X tick 执行一次更复杂的计算。（一秒内的 tick 数可能低于 20（二十），但不会更高。）
:::

## 将数据同步到客户端 {#synchronizing-the-data-to-the-client}

将数据同步到客户端有三种方式：在区块加载时同步、在方块更新时同步，以及使用自定义网络消息同步。

### 在 LevelChunk 加载时同步 {#synchronizing-on-levelchunk-load}

为此，你需要重写：

```java
BlockEntity#getUpdateTag(HolderLookup.Provider registries)

IBlockEntityExtension#handleUpdateTag(CompoundTag tag, HolderLookup.Provider registries)
```

第一个方法收集应发送给客户端的数据，第二个方法处理该数据。如果你的 `BlockEntity` 不包含太多数据，也许可以使用[在 `BlockEntity` 中存储数据][storing-data]一节中的方法。

:::caution
为方块实体同步过多或无用数据可能导致网络拥塞。你应优化网络使用，只在客户端需要时发送客户端需要的信息。例如，通常没有必要在更新标签中发送方块实体的物品栏，因为这可以通过其 [`AbstractContainerMenu`][menu] 同步。
:::

### 在方块更新时同步 {#synchronizing-on-block-update}

此方法稍微复杂一些，但同样只需要重写两到三个方法。下面是一个很小的示例实现：

```java
// 在某个 BlockEntity 子类中
@Override
public CompoundTag getUpdateTag(HolderLookup.Provider registries) {
  CompoundTag tag = new CompoundTag();
  // 将你的数据写入 tag
  return tag;
}

@Override
public Packet<ClientGamePacketListener> getUpdatePacket() {
  // 会从 #getUpdateTag 获取 tag
  return ClientboundBlockEntityDataPacket.create(this);
}

// 可以重写 IBlockEntityExtension#onDataPacket。默认情况下，它会转交给 BlockEntity#loadWithComponents。
```

静态构造器 `ClientboundBlockEntityDataPacket#create` 接收：

- `BlockEntity`。
- 一个可选函数，用于从 `BlockEntity` 获取 `CompoundTag`。默认使用 `BlockEntity#getUpdateTag`。

现在，若要发送数据包，必须在服务端给出更新通知。

```java
Level#sendBlockUpdated(BlockPos pos, BlockState oldState, BlockState newState, int flags)
```

- `pos` 应是你的 `BlockEntity` 的位置。
- 对于 `oldState` 和 `newState`，可以传入该位置当前的 `BlockState`。
- `flags` 是一个位掩码，应包含 `2`，这会将变更同步到客户端。关于其余 flag 的更多信息，另请参阅 `Block`。flag `2` 等价于 `Block#UPDATE_CLIENTS`。

### 使用自定义网络消息同步 {#synchronizing-using-a-custom-network-message}

这种同步方式可能最复杂，但通常也最优化，因为你可以确保只有实际需要同步的数据被同步。在尝试这种方式前，应先查看 [`Networking`][networking] 一节，尤其是 [`PayloadRegistrar`][payload]。创建自定义网络消息后，可以使用 `PacketDistrubtor#sendToPlayersTrackingChunk` 将它发送给所有已加载该 `BlockEntity` 的用户。

:::caution
执行安全检查很重要：消息到达玩家时，`BlockEntity` 可能已经被破坏或替换！还应检查区块是否已加载（`Level#hasChunkAt(BlockPos)`）。
:::

[registration]: ../concepts/registries.md#methods-for-registering
[storing-data]: #storing-data-within-your-blockentity
[menu]: ../gui/menus.md
[networking]: ../networking/index.md
[payload]: ../networking/payload.md
