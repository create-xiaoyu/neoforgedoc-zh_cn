---
sidebar_position: 4
---
# 数据附件

数据附件系统允许模组在方块实体、区块、实体和 level 上附加并存储额外数据。

_要存储额外 level 数据，可以使用 [SavedData][saveddata]。_

:::note
物品堆叠的数据附件已被原版[数据组件][datacomponents]取代。
:::

## 创建附件类型 {#creating-an-attachment-type}

要使用该系统，需要注册一个 `AttachmentType`。附件类型包含以下配置：

- 一个默认值 supplier，在首次访问数据时创建实例。
- 如果附件应持久化，则提供可选序列化器。
- （如果配置了序列化器）`copyOnDeath` 标志，用于在死亡时自动复制实体数据（见下文）。

:::tip
如果不想让附件持久化，请不要提供序列化器。
:::

提供附件序列化器有几种方式：直接实现 `IAttachmentSerializer`，实现 [`ValueIOSerializable`][valueio] 并使用静态 `AttachmentType#serializable` 方法创建 builder，或向 builder 提供 map codec。

无论哪种情况，该附件都**必须注册**到 `NeoForgeRegistries.ATTACHMENT_TYPES` 注册表。示例如下：

```java
// 为附件类型创建 DeferredRegister
private static final DeferredRegister<AttachmentType<?>> ATTACHMENT_TYPES = DeferredRegister.create(NeoForgeRegistries.ATTACHMENT_TYPES, MOD_ID);

// 通过 ValueIOSerializable 序列化
private static final Supplier<AttachmentType<ItemStacksResourceHandler>> HANDLER = ATTACHMENT_TYPES.register(
    "handler", () -> AttachmentType.serializable(() -> new ItemStacksResourceHandler(1)).build()
);
// 通过 map codec 序列化
private static final Supplier<AttachmentType<Integer>> MANA = ATTACHMENT_TYPES.register(
    "mana", () -> AttachmentType.builder(() -> 0).serialize(Codec.INT.fieldOf("mana")).build()
);
// 不序列化
private static final Supplier<AttachmentType<SomeCache>> SOME_CACHE = ATTACHMENT_TYPES.register(
    "some_cache", () -> AttachmentType.builder(() -> new SomeCache()).build()
);

// 在你的模组构造函数中，别忘了将 DeferredRegister 注册到模组总线：
ATTACHMENT_TYPES.register(modBus);
```

## 使用附件类型 {#using-the-attachment-type}

附件类型注册后，就可以在任何 holder 对象上使用。如果没有现有数据，调用 `getData` 会附加新的默认实例。

```java
// 如果已存在则获取 ItemStacksResourceHandler，否则附加一个新的：
ItemStacksResourceHandler handler = chunk.getData(HANDLER);
// 如果当前玩家魔力可用则获取它，否则附加 0：
int playerMana = player.getData(MANA);
// 以此类推...
```

如果不希望附加默认实例，可以添加 `hasData` 检查：

```java
// 在做任何事情之前，检查区块是否有 HANDLER 附件。
if (chunk.hasData(HANDLER)) {
    ItemStacksResourceHandler handler = chunk.getData(HANDLER);
    // 对 chunk.getData(HANDLER) 做一些事情。
}
```

数据也可以通过 `setData` 更新：

```java
// 魔力增加 10。
player.setData(MANA, player.getData(MANA) + 10);
```

:::important
通常，方块实体和区块在被修改时需要标记为 dirty（使用 `setChanged` 和 `setUnsaved(true)`）。对 `setData` 的调用会自动完成这件事：

```java
chunk.setData(MANA, chunk.getData(MANA) + 10); // 会自动调用 setUnsaved
```

但如果你修改的是从 `getData` 获得的数据（包括新创建的默认实例），则必须显式将方块实体和区块标记为 dirty：

```java
var mana = chunk.getData(MUTABLE_MANA);
mana.set(10);
chunk.setUnsaved(true); // 必须手动完成，因为我们没有使用 setData
```
:::

## 与客户端共享数据 {#sharing-data-with-the-client}

要将方块实体、区块、level 或实体附件同步到客户端，可以在 builder 中实现 `sync`。随后，当附件通过 `AttachmentHolder#getData` 默认创建、通过 `AttachmentHolder#setData` 更新，或通过 `AttachmentHolder#removeData` 移除时，附件会发送到客户端。如果数据应在其他时间发送，则可以使用 `AttachmentHolder#syncData` 并传入 `AttachmentType` 进行同步。

`AttachmentType.Builder#sync` 有三个重载；不过，它们都会创建一个 `AttachmentSyncHandler<T>`，其中 `T` 是数据附件的类型。处理器有三个方法：两个用于向网络 `read` 和 `write`，另一个用于确定给定玩家是否可以看到 holder 广播的数据（`sendToPlayer`）。如果数据附件被移除，同步处理器会被忽略。

```java
public class ExampleSyncHandler implements AttachmentSyncHandler<ExampleData> {

    @Override
    public void write(RegistryFriendlyByteBuf buf, ExampleData attachment, boolean initialSync) {
        // 将附件数据写入缓冲区
        // 如果 `initialSync` 为 true，应写入整个附件，因为客户端没有任何先前数据
        // 如果 `initialSync` 为 false，可以选择只写入想要更新的数据

        // 示例：
        if (initialSync) {
            // 写入整个附件
            ExampleData.STREAM_CODEC.encode(buf, attachment);
        } else {
            // 写入更新数据
        }
    }

    @Override
    @Nullable
    public ExampleData read(IAttachmentHolder holder, RegistryFriendlyByteBuf buf, @Nullable ExampleData previousValue) {
        // 从缓冲区读取数据并返回新的数据附件
        // 如果客户端先前没有数据，`previousValue` 为 `null`
        // 如果应移除数据附件，结果应返回 `null`

        // 示例：
        if (previousValue == null) {
            // 读取整个附件
            return ExampleData.STREAM_CODEC.decode(buf);
        } else {
            // 读取更新数据并合并到先前值
            return previousValue;
        }
    }

    @Override
    public boolean sendToPlayer(IAttachmentHolder holder, ServerPlayer to) {
        // 返回 holder 数据是否同步到给定玩家客户端
        // 被检查的玩家根据附件 holder 的不同而不同：
        // - 方块实体：所有正在跟踪该方块实体所在区块的玩家
        // - 区块：所有正在跟踪该区块的玩家
        // - 实体：所有正在跟踪当前实体的玩家，如果当前玩家是附件 holder，也包含当前玩家
        // - Level：当前维度 / level 中的所有玩家

        // 示例：
        // 只有当他们就是附件 holder 时才发送附件
        return holder == to;
    }
}
```

另外两个委托给 `AttachmentSyncHandler` 的重载，会接收一个用于 `read` 和 `write` 的 [`StreamCodec`][streamcodec]，以及一个可选的 `sendToPlayer` 谓词。

```java
// 假设 ExampleData 有某个 stream codec STREAM_CODEC

// 同步处理器
public static final Supplier<AttachmentType<ExampleData>> WITH_SYNC_HANDLER = ATTACHMENT_TYPES.register(
    "with_sync_handler", () -> AttachmentType.builder(() -> new ExampleData())
        .sync(new ExampleSyncHandler())
        .build()
);


// 流编解码器
public static final Supplier<AttachmentType<ExampleData>> WITH_STREAM_CODEC = ATTACHMENT_TYPES.register(
    "with_stream_codec", () -> AttachmentType.builder(() -> new ExampleData())
        .sync(ExampleData.STREAM_CODEC)
        .build()
);

// 带谓词的 stream codec
public static final Supplier<AttachmentType<ExampleData>> WITH_PREDICATE = ATTACHMENT_TYPES.register(
    "with_predicate", () -> AttachmentType.builder(() -> new ExampleData())
        .sync((holder, to) -> holder == to, ExampleData.STREAM_CODEC)
        .build()
);
```

:::note
使用 `StreamCodec` 重载意味着每次都会同步整个数据附件，并忽略客户端上先前存在的任何数据。
:::

## 在玩家死亡时复制数据 {#copying-data-on-player-death}

默认情况下，[实体][entity]数据附件不会在玩家死亡时复制。要在玩家死亡时自动复制附件，请在附件 builder 中设置 `copyOnDeath`。

更复杂的处理可以通过 `PlayerEvent.Clone` 实现，方式是从原始实体读取数据并将其分配给新实体。在此事件中，可以使用 `#isWasDeath` 方法区分死亡后重生和从末地返回。这很重要，因为从末地返回时数据已经存在，因此必须小心避免在这种情况下重复值。

例如：

```java
@SubscribeEvent // 在游戏事件总线上
public static void onClone(PlayerEvent.Clone event) {
    if (event.isWasDeath() && event.getOriginal().hasData(MY_DATA)) {
        event.getEntity().getData(MY_DATA).fieldToCopy = event.getOriginal().getData(MY_DATA).fieldToCopy;
    }
}
```

[datacomponents]: ../items/datacomponents.md
[entity]: pathname:///docs/entities
[saveddata]: saveddata.md
[streamcodec]: ../networking/streamcodecs.md
[valueio]: pathname:///docs/datastorage/valueio#valueioserializable
