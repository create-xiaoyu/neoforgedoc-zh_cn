# 数据附件 {#data-attachments}

数据附件系统允许模组在方块实体、区块、实体和物品堆叠上附加并存储额外数据。

_要存储额外 level 数据，可以使用 [SavedData](saveddata)。_

## 创建附件类型 {#creating-an-attachment-type}

要使用该系统，需要注册一个 `AttachmentType`。附件类型包含以下配置：

- 一个默认值 supplier，在首次访问数据时创建实例。也用于比较拥有该数据的堆叠和没有该数据的堆叠。
- 如果附件应持久化，则提供可选序列化器。
- （如果配置了序列化器）`copyOnDeath` 标志，用于在死亡时自动复制实体数据（见下文）。
- （高级）（如果配置了序列化器）自定义 `comparator`，用于检查两个物品堆叠的数据是否相同。

:::tip
如果不想让附件持久化，请不要提供序列化器。
:::

提供附件序列化器有几种方式：直接实现 `IAttachmentSerializer`，实现 `INBTSerializable` 并使用静态 `AttachmentSerializer.serializable()` 方法创建 builder，或向 builder 提供 codec。

:::warning
避免对物品堆叠附件使用 codec 序列化，因为它相对较慢。
:::

无论哪种情况，该附件都**必须注册**到 `NeoForgeRegistries.ATTACHMENT_TYPES` 注册表。示例如下：

```java
// 为附件类型创建 DeferredRegister
private static final DeferredRegister<AttachmentType<?>> ATTACHMENT_TYPES = DeferredRegister.create(NeoForgeRegistries.ATTACHMENT_TYPES, MOD_ID);

// 通过 INBTSerializable 序列化
private static final Supplier<AttachmentType<ItemStackHandler>> HANDLER = ATTACHMENT_TYPES.register(
        "handler", () -> AttachmentType.serializable(() -> new ItemStackHandler(1)).build());
// 通过 codec 序列化
private static final Supplier<AttachmentType<Integer>> MANA = ATTACHMENT_TYPES.register(
        "mana", () -> AttachmentType.builder(() -> 0).serialize(Codec.INT).build());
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
// 如果已存在则获取 ItemStackHandler，否则附加一个新的：
ItemStackHandler stackHandler = stack.getData(HANDLER);
// 如果当前玩家魔力可用则获取它，否则附加 0：
int playerMana = player.getData(MANA);
// 以此类推...
```

如果不希望附加默认实例，可以添加 `hasData` 检查：

```java
// 在做任何事情之前，检查堆叠是否有 HANDLER 附件。
if (stack.hasData(HANDLER)) {
    ItemStackHandler stackHandler = stack.getData(HANDLER);
    // 对 stack.getData(HANDLER) 做一些事情。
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

目前，只有可序列化的物品堆叠附件会在客户端和服务器之间同步。这会自动完成。

要将方块实体、区块或实体附件同步到客户端，你需要自己[向客户端发送数据包][network]。对于区块，可以使用 `ChunkWatchEvent.Sent` 来知道何时向玩家发送区块数据。

## 在玩家死亡时复制数据 {#copying-data-on-player-death}

默认情况下，实体数据附件不会在玩家死亡时复制。要在玩家死亡时自动复制附件，请在附件 builder 中设置 `.copyOnDeath()`。

更复杂的处理可以通过 `PlayerEvent.Clone` 实现，方式是从原始实体读取数据并将其分配给新实体。在此事件中，可以使用 `#isWasDeath` 方法区分死亡后重生和从末地返回。这很重要，因为从末地返回时数据已经存在，因此必须小心避免在这种情况下重复值。

例如：

```java
NeoForge.EVENT_BUS.register(PlayerEvent.Clone.class, event -> {
    if (event.isWasDeath() && event.getOriginal().hasData(MY_DATA)) {
        event.getEntity().getData(MY_DATA).fieldToCopy = event.getOriginal().getData(MY_DATA).fieldToCopy;
    }
});
```

[network]: ../networking/index.md
