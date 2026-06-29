---
sidebar_position: 1
---
# 注册 Payload

Payload 是在客户端与服务器之间发送任意数据的一种方式。它们使用 `RegisterPayloadHandlersEvent` 事件中的 `PayloadRegistrar` 注册。

```java
@SubscribeEvent // 在模组事件总线上
public static void register(RegisterPayloadHandlersEvent event) {
    // 设置当前网络版本
    final PayloadRegistrar registrar = event.registrar("1");
}
```

假设我们想发送以下数据：

```java
public record MyData(String name, int age) {}
```

那么我们可以实现 `CustomPacketPayload` 接口，创建一个可用于发送和接收这些数据的 payload。

```java
public record MyData(String name, int age) implements CustomPacketPayload {
    
    public static final CustomPacketPayload.Type<MyData> TYPE = new CustomPacketPayload.Type<>(Identifier.fromNamespaceAndPath("mymod", "my_data"));

    // 每一对元素定义了要编码/解码的元素所使用的 stream codec，以及用于获取待编码元素的 getter
    // 'name' 会作为字符串编码和解码
    // 'age' 会作为整数编码和解码
    // 最后一个参数会按前面参数提供的顺序接收它们，用于构造 payload 对象
    public static final StreamCodec<ByteBuf, MyData> STREAM_CODEC = StreamCodec.composite(
        ByteBufCodecs.STRING_UTF8,
        MyData::name,
        ByteBufCodecs.VAR_INT,
        MyData::age,
        MyData::new
    );
    
    @Override
    public CustomPacketPayload.Type<? extends CustomPacketPayload> type() {
        return TYPE;
    }
}
```

从上面的示例可以看到，`CustomPacketPayload` 接口要求我们实现 `type` 方法。`type` 方法负责为此 payload 返回唯一标识符。随后我们还需要一个读取器，以便之后通过 `StreamCodec` 注册它，用于读取和写入 payload 数据。

最后，我们可以用 registrar 注册此 payload：

```java
// 位于某个通用事件类中

@SubscribeEvent // 在模组事件总线上
public static void register(RegisterPayloadHandlersEvent event) {
    final PayloadRegistrar registrar = event.registrar("1");
    registrar.playBidirectional(
        MyData.TYPE,
        MyData.STREAM_CODEC,
        ServerPayloadHandler::handleDataOnMain
    );
}

// 位于某个仅客户端事件类中

@SubscribeEvent // 只在物理客户端上的模组事件总线中
public static void register(RegisterClientPayloadHandlersEvent event) {
    event.register(
        MyData.TYPE,
        ClientPayloadHandler::handleDataOnMain
    );
}
```

拆解上面的代码，可以注意到几件事：

- registrar 有 `play*` 方法，可用于注册在游戏游玩阶段发送的 payload。
    - 这段代码中没有展示 `configuration*` 和 `common*` 方法；不过，它们也可用于注册配置阶段的 payload。`common` 方法可以同时为配置阶段和游玩阶段注册 payload。
- registrar 使用了 `*Bidirectional` 方法，可用于注册发送到逻辑服务器和逻辑客户端双方的 payload。
    - 这段代码中没有展示 `*ToClient` 和 `*ToServer` 方法；不过，它们也可分别用于只向逻辑客户端或只向逻辑服务器注册 payload。
- payload 的类型被用作 payload 的唯一标识符。
- [stream codec][streamcodec] 用于向通过网络发送的缓冲区读写 payload。
- payload 处理器是 payload 抵达某个逻辑侧时调用的回调。
    - 如果使用 `*ToServer` 方法，payload 处理器会是该方法的最后一个参数。
    - 如果使用 `*ToClient` 方法，payload 处理器需要通过 `RegisterClientPayloadHandlersEvent` 注册，传入 payload 类型和处理器。
    - 如果使用 `*Bidirectional` 方法，则 payload 处理器需要同时使用两者。

:::note
客户端 payload 处理器有自己的事件 `RegisterClientPayloadHandlersEvent`，用于防止代码同时跨越逻辑侧和物理[侧][sides]。
:::

既然已经注册 payload，我们需要实现处理器。这个示例将专门查看客户端侧处理器，不过服务器侧处理器非常类似。

```java
public class ClientPayloadHandler {
    
    public static void handleDataOnMain(final MyData data, final IPayloadContext context) {
        // 在主线程上对数据执行某些操作
        blah(data.age());
    }
}
```

这里有几点值得注意：

- 这里的处理方法会获得 payload 和一个上下文对象。
- payload 的处理方法默认在主线程上调用。

如果你需要执行一些资源密集型计算，那么工作应在网络线程上完成，而不是阻塞主线程。对于发往服务器的连接，可以在注册 payload 之前，通过 `PayloadRegistrar#executesOn` 将 `PayloadRegistrar` 的 `HandlerThread` 设置为 `HandlerThread#NETWORK`；对于发往客户端的连接，则可以将 `HandlerThread` 传入 `RegisterClientPayloadHandlersEvent#register`。

```java
// 位于某个通用事件类中

@SubscribeEvent // 在模组事件总线上
public static void register(RegisterPayloadHandlersEvent event) {
    final PayloadRegistrar registrar = event.registrar("1")
        .executesOn(HandlerThread.NETWORK); // 后续所有 payload 都会注册到网络线程
    registrar.playBidirectional(
        MyData.TYPE,
        MyData.STREAM_CODEC,
        ServerPayloadHandler::handleDataOnNetwork
    );
}

// 位于某个仅客户端事件类中

@SubscribeEvent // 只在物理客户端上的模组事件总线中
public static void register(RegisterClientPayloadHandlersEvent event) {
    event.register(
        MyData.TYPE,
        HandlerThread.NETWORK // Payload 处理器会在网络线程上调用
        ClientPayloadHandler::handleDataOnNetwork
    );
}
```

:::note
一次 `executesOn` 调用之后注册的所有 payload 都会保留相同的线程执行位置，直到再次调用 `executesOn`。

```java
PayloadRegistrar registrar = event.registrar("1");

registrar.playBidirectional(...); // 在主线程上
registrar.playBidirectional(...); // 在主线程上

// 配置方法会通过创建新实例来修改 registrar 的状态，
// 因此需要存储结果来更新它
registrar = registrar.executesOn(HandlerThread.NETWORK);

registrar.playBidirectional(...); // 在网络线程上
registrar.playBidirectional(...); // 在网络线程上

registrar = registrar.executesOn(HandlerThread.MAIN);

registrar.playBidirectional(...); // 在主线程上
registrar.playBidirectional(...); // 在主线程上
```
:::

这里有几点值得注意：

- 如果你想在游戏主线程上运行代码，可以使用 `enqueueWork` 向主线程提交任务。
    - 该方法会返回一个将在主线程上完成的 `CompletableFuture`。
    - 注意：返回的是 `CompletableFuture`，这意味着你可以将多个任务串联起来，并在一个地方处理异常。
    - 如果你没有处理 `CompletableFuture` 中的异常，它会被吞掉，**并且你不会收到通知**。

```java
public class ClientPayloadHandler {
    
    public static void handleDataOnNetwork(final MyData data, final IPayloadContext context) {
        // 在网络线程上对数据执行某些操作
        blah(data.name());
        
        // 在主线程上对数据执行某些操作
        context.enqueueWork(() -> {
            blah(data.age());
        })
        .exceptionally(e -> {
            // 处理异常
            context.disconnect(Component.translatable("my_mod.networking.failed", e.getMessage()));
            return null;
        });
    }
}
```

有了你自己的 payload 之后，就可以使用它们通过[配置任务][configuration]来配置客户端和服务器。

## 发送 Payload {#sending-payloads}

`CustomPacketPayload` 通过原版的数据包系统跨网络发送：发送到服务器时，将 payload 包装为 `ServerboundCustomPayloadPacket`；发送到客户端时，将 payload 包装为 `ClientboundCustomPayloadPacket`。发送到客户端的 payload 最多只能包含 1 MiB 数据，而发送到服务器的 payload 必须小于 32 KiB。

所有 payload 都会通过带有某种抽象层的 `Connection#send` 发送；不过，如果你想根据给定条件向多个人发送数据包，直接调用这些方法通常不方便。因此，`PacketDistributor` 包含许多用于向客户端发送 payload 的便利实现，而 `ClientPacketDistributor` 包含一个向服务器发送数据包的方法（`sendToServer`）。

```java
// 在客户端上

// 向服务器发送 payload
ClientPacketDistributor.sendToServer(new MyData(...));

// 在服务器上

// 发送给一个玩家（ServerPlayer serverPlayer）
PacketDistributor.sendToPlayer(serverPlayer, new MyData(...));

/// 发送给所有正在跟踪此区块的玩家（ServerLevel serverLevel, ChunkPos chunkPos）
PacketDistributor.sendToPlayersTrackingChunk(serverLevel, chunkPos, new MyData(...));

/// 发送给所有已连接玩家
PacketDistributor.sendToAllPlayers(new MyData(...));
```

更多实现请参阅 `PacketDistributor` 和 `ClientPacketDistributor` 类。

[configuration]: configuration-tasks.md
[sides]: ../concepts/sides.md
[streamcodec]: streamcodecs.md
