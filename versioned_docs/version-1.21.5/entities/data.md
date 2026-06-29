---
sidebar_position: 2
---
# 数据与网络

没有数据的实体几乎没有用，因此在实体上存储数据非常重要。所有实体都会存储一些默认数据，例如它们的类型和位置。本文将说明如何添加你自己的数据，以及如何同步这些数据。

添加数据最简单的方式，是在你的 `Entity` 类中加入一个字段。之后你可以按任何需要的方式与这些数据交互。不过，一旦你必须同步这些数据，这种做法很快就会变得很烦人。这是因为大多数实体逻辑只在服务端运行，而且只有偶尔（取决于 [`EntityType`][entitytype] 的 `clientUpdateInterval` 值）才会向客户端发送更新；这也正是服务器 tick 速度过慢时容易出现实体“延迟”的原因。

因此，原版引入了一些系统来提供帮助，每个系统都有特定用途。必要时，你也始终可以选择[发送自定义数据][custom]。

## `SynchedEntityData`

`SynchedEntityData` 是一个用于在运行时存储值并通过网络同步这些值的系统。它分为三个类：

- `EntityDataSerializer` 基本上是 [`StreamCodec`][streamcodec] 的包装器。
    - Minecraft 使用一个硬编码的序列化器映射。NeoForge 会把这个映射转换为注册表，这意味着如果你想添加新的 `EntityDataSerializer`，必须通过[注册][registration]来添加。
    - Minecraft 在 `EntityDataSerializers` 类中定义了各种默认的 `EntityDataSerializer`。
- `EntityDataAccessor` 由实体持有，用于获取和设置数据值。
- `SynchedEntityData` 本身持有某个实体的所有 `EntityDataAccessor`，并会按需自动调用 `EntityDataSerializer` 来同步值。

首先，在你的实体类中创建一个 `EntityDataAccessor`：

```java
public class MyEntity extends Entity {
    // 泛型类型必须与下面第二个参数的类型匹配。
    public static final EntityDataAccessor<Integer> MY_DATA =
        SynchedEntityData.defineId(
            // 实体的类。
            MyEntity.class,
            // 实体数据访问器类型。
            EntityDataSerializers.INT
        );
}
```

:::danger
虽然编译器允许你在 `SynchedEntityData#defineId()` 的第一个参数中使用拥有类以外的类，但这样做可能并且确实会导致难以调试的问题，因此应当不惜一切代价避免。（这也包括通过 mixin 或类似方法添加字段。）
:::

然后，我们必须在 `defineSynchedData` 方法中定义默认值，如下所示：

```java
public class MyEntity extends Entity {
    public static final EntityDataAccessor<Integer> MY_DATA = SynchedEntityData.defineId(MyEntity.class, EntityDataSerializers.INT);

    @Override
    protected void defineSynchedData(SynchedEntityData.Builder builder) {
        // 我们的默认值是零。
        builder.define(MY_DATA, 0);
    }
}
```

最后，我们可以像这样获取和设置实体数据（假设我们位于 `MyEntity` 内的某个方法中）：

```java
int data = this.getEntityData().get(MY_DATA);
this.getEntityData().set(MY_DATA, 1);
```

## `readAdditionalSaveData` 和 `addAdditionalSaveData`

这两个方法用于从磁盘读取数据和向磁盘写入数据。它们通过从 [value I/O][valueio] 加载你的值、或将值保存到其中来工作，如下所示：

```java
// 假设类中存在一个 `int data`。
@Override
protected void readAdditionalSaveData(ValueInput input) {
    this.data = input.getIntOr("my_data", 0);
}

@Override
protected void addAdditionalSaveData(ValueOutput output) {
    output.putInt("my_data", this.data);
}
```

## 自定义生成数据 {#custom-spawn-data}

在某些情况下，实体生成时客户端需要一些自定义数据，但这些数据之后不会随时间变化。此时，你可以在实体上实现 `IEntityWithComplexSpawn` 接口，并使用它的 `#writeSpawnData` 和 `#readSpawnData` 两个方法向网络缓冲区写入数据、或从中读取数据：

```java
@Override
public void writeSpawnData(RegistryFriendlyByteBuf buf) {
    buf.writeInt(1234);
}

@Override
public void readSpawnData(RegistryFriendlyByteBuf buf) {
    int i = buf.readInt();
}
```

此外，你也可以在生成时发送自己的数据包。为此，重写 `IEntityExtension#sendPairingData`，并像发送其他数据包一样在那里发送你的数据包：

```java
@Override
public void sendPairingData(ServerPlayer player, Consumer<CustomPacketPayload> packetConsumer) {
    // 调用 super 以执行一些基础功能。
    super.sendPairingData(player, packetConsumer);
    // 添加你自己的数据包。
    packetConsumer.accept(new MyPacket(...));
}
```

有关自定义网络数据包的更多信息，请参阅[网络文章][networking]。

## 数据附件 {#data-attachments}

实体已经被补丁修改为扩展 `AttachmentHolder`，因此支持通过[数据附件][attachment]进行数据存储。它的主要用途是在不属于你的实体上定义自定义数据，也就是由 Minecraft 或其他模组添加的实体。更多信息请参阅链接的文章。

## 自定义网络消息 {#custom-network-messages}

对于同步，你也始终可以选择在需要时使用自定义数据包发送额外信息。更多信息请参阅[网络文章][networking]。

[attachment]: ../datastorage/attachments.md
[custom]: #custom-network-messages
[entitytype]: index.md#entitytype
[networking]: ../networking/index.md
[registration]: ../concepts/registries.md#methods-for-registering
[streamcodec]: ../networking/streamcodecs.md
[valueio]: pathname:///docs/datastorage/valueio
