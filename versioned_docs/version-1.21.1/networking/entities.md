---
sidebar_position: 4
---
# 实体 {#entities}

除了常规网络消息之外，还提供了多种其他系统来处理实体数据同步。

## 生成数据 {#spawn-data}

自 1.20.2 起，Mojang 引入了 Bundle 数据包的概念，用于一起发送实体生成数据包。这允许在生成数据包中发送更多数据，并更高效地发送这些数据。

可以通过实现下面的接口，向 NeoForge 发送的生成数据包添加额外数据。

### IEntityWithComplexSpawn

如果你的实体有客户端需要、但不会随时间变化的数据，那么可以使用此接口将其添加到实体生成数据包中。`#writeSpawnData` 和 `#readSpawnData` 控制数据应如何编码到网络缓冲区以及如何从中解码。或者，你也可以重写 `IEntityExtension#sendPairingData` 方法；该方法会在实体初始数据发送到客户端时调用。此方法在服务端调用，可用于在与生成数据包相同的 bundle 中向客户端发送额外 payload。

## 动态数据参数 {#dynamic-data-parameters}

这是原版用于从服务端向客户端同步实体数据的主要系统。因此，可以参考许多原版示例。

首先，你需要为希望保持同步的数据准备一个 `EntityDataAccessor<T>`。它应作为 `static final` 字段存储在你的实体类中，通过调用 `SynchedEntityData#defineId` 并传入实体类和该数据类型的序列化器获得。可用的序列化器实现在 `EntityDataSerializers` 类中以静态常量形式提供。

:::caution
你应当__只__为自己的实体创建数据参数，并且要在_该实体的类内部_创建。向你无法控制的实体添加参数可能会导致用于通过网络发送该数据的 ID 不同步，从而造成难以调试的崩溃。
:::

然后，重写 `Entity#defineSynchedData`，并为每个数据参数调用 `SynchedEntityData.Builder#define`，传入参数和要使用的初始值。记得始终先调用 `super` 方法！

随后，你可以通过实体的 `entityData` 实例获取和设置这些值。做出的更改会自动同步到客户端。
