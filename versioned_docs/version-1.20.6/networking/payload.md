# 注册 Payload {#registering-payloads}

Payload 是在客户端与服务器之间发送任意数据的一种方式。它们使用 `RegisterPayloadHandlersEvent` 事件中的 `PayloadRegistrar` 注册。

```java
@SubscribeEvent // 在模组事件总线上
public static void register(final RegisterPayloadHandlersEvent event) {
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
    
    public static final CustomPacketPayload.Type<MyData> TYPE = new CustomPacketPayload.Type<>(new ResourceLocation("mymod", "my_data"));

    // 每一对元素都定义了该元素用于编码/解码的 stream codec，以及用于编码的 getter
    // 'name' 会作为字符串编码和解码
    // 'age' 会作为整数编码和解码
    // 最后一个参数按前面参数提供的顺序接收它们，用于构造 payload 对象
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

从上面的示例可以看出，`CustomPacketPayload` 接口要求我们实现 `type` 方法。`type` 方法负责返回该 payload 的唯一标识符。随后我们还需要一个读取器，以便稍后和 `StreamCodec` 一起注册，用于读写 payload 数据。

最后，可以用 registrar 注册该 payload：

```java
@SubscribeEvent // 在模组事件总线上
public static void register(final RegisterPayloadHandlersEvent event) {
    final PayloadRegistrar registrar = event.registrar("1");
    registrar.playBidirectional(
        MyData.TYPE,
        MyData.STREAM_CODEC,
        new DirectionalPayloadHandler<>(
            ClientPayloadHandler::handleData,
            ServerPayloadHandler::handleData
        )
    );
}
```

拆解上面的代码，可以注意到几件事：

- registrar 拥有 `play*` 方法，可用于注册在游戏 play 阶段发送的 payload。
    - 这段代码中没有展示 `configuration*` 和 `common*` 方法；不过，它们也可用于注册配置阶段的 payload。`common` 方法可以同时为配置阶段和 play 阶段注册 payload。
- registrar 使用 `*Bidirectional` 方法，可用于注册会发送到逻辑服务器和逻辑客户端两侧的 payload。
    - 这段代码中没有展示 `*ToClient` 和 `*ToServer` 方法；不过，它们也可以分别用于只注册发送到逻辑客户端或只发送到逻辑服务器的 payload。
- payload 的类型会作为该 payload 的唯一标识符。
- [stream codec][streamcodec] 用于从跨网络发送的缓冲区中读取 payload，或将 payload 写入该缓冲区。
- payload 处理器是在 payload 到达某个逻辑侧时调用的回调。
    - 如果使用 `*Bidirectional` 方法，可以使用 `DirectionalPayloadHandler` 为每个逻辑侧提供两个独立的 payload 处理器。

现在已经注册了 payload，我们需要实现处理器。此示例中我们会专门查看客户端侧处理器，不过服务器侧处理器非常相似。

```java
public class ClientPayloadHandler {
    
    public static void handleData(final MyData data, final IPayloadContext context) {
        // 在网络线程上对数据做一些事情
        blah(data.name());
        
        // 在主线程上对数据做一些事情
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

这里有几件事值得注意：

- 这里的处理方法会获得 payload 和一个上下文对象。
- payload 方法的处理器会在网络线程上调用，因此最好在这里完成所有繁重工作，而不是阻塞游戏主线程。
- 如果想在游戏主线程上运行代码，可以使用 `enqueueWork` 向主线程提交任务。
    - 该方法会返回一个 `CompletableFuture`，它将在主线程上完成。
    - 注意：返回的是 `CompletableFuture`，这意味着你可以把多个任务串联在一起，并在一个位置处理异常。
    - 如果你没有处理 `CompletableFuture` 中的异常，它会被吞掉，**并且你不会收到任何通知**。

有了自己的 payload 后，就可以用它们通过[配置任务][configuration]配置客户端和服务器。

## 发送 Payload {#sending-payloads}

`CustomPacketPayload` 会通过原版数据包系统跨网络发送：发送到服务器时，payload 会被包装为 `ServerboundCustomPayloadPacket`；发送到客户端时，会被包装为 `ClientboundCustomPayloadPacket`。发送到客户端的 payload 最多只能包含 1 MiB 数据，而发送到服务器的 payload 必须小于 32 KiB。

所有 payload 都会以某种抽象层级通过 `Connection#send` 发送；不过，如果你想根据给定条件向多个人发送数据包，直接调用这些方法通常不方便。因此，`PacketDistributor` 包含了许多用于发送 payload 的便捷实现。发送到服务器只有一个方法（`sendToServer`）；但发送到客户端则有许多方法，取决于哪些玩家应接收该 payload。

```java
// 在客户端

// 向服务器发送 payload
PacketDistributor.sendToServer(new MyData(...));

// 在服务器

// 发送给一个玩家（ServerPlayer serverPlayer）
PacketDistributor.sendToPlayer(serverPlayer, new MyData(...));

/// 发送给正在追踪该区块的所有玩家（ServerLevel serverLevel, ChunkPos chunkPos）
PacketDistributor.sendToPlayersTrackingChunk(serverLevel, chunkPos, new MyData(...));

/// 发送给所有已连接玩家
PacketDistributor.sendToAllPlayers(new MyData(...));
```

更多实现请参阅 `PacketDistributor` 类。

[configuration]: ./configuration-tasks.md
[streamcodec]: ./streamcodecs.md
