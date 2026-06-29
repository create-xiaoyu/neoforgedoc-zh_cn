# 注册 Payload {#registering-payloads}

Payload 是在客户端与服务器之间发送任意数据的一种方式。它们使用 `RegisterPayloadHandlerEvent` 事件中可为给定命名空间获取的 `IPayloadRegistrar` 注册。

```java
@SubscribeEvent // 在模组事件总线上
public static void register(final RegisterPayloadHandlerEvent event) {
    final IPayloadRegistrar registrar = event.registrar("mymod");
}
```

假设我们想发送以下数据：

```java
public record MyData(String name, int age) {}
```

那么我们可以实现 `CustomPacketPayload` 接口，创建一个可用于发送和接收这些数据的 payload。

```java
public record MyData(String name, int age) implements CustomPacketPayload {
    
    public static final ResourceLocation ID = new ResourceLocation("mymod", "my_data");
    
    public MyData(final FriendlyByteBuf buffer) {
        this(buffer.readUtf(), buffer.readInt());
    }
    
    @Override
    public void write(final FriendlyByteBuf buffer) {
        buffer.writeUtf(name());
        buffer.writeInt(age());
    }
    
    @Override
    public ResourceLocation id() {
        return ID;
    }
}
```

从上面的示例可以看出，`CustomPacketPayload` 接口要求我们实现 `write` 和 `id` 方法。`write` 方法负责把数据写入缓冲区，`id` 方法负责返回该 payload 的唯一标识符。
随后我们还需要一个读取器，以便稍后注册；这里可以使用自定义构造器从缓冲区读取数据。

最后，可以用 registrar 注册该 payload：

```java
@SubscribeEvent // 在模组事件总线上
public static void register(final RegisterPayloadHandlerEvent event) {
    final IPayloadRegistrar registrar = event.registrar("mymod");
    registrar.play(MyData.ID, MyData::new, handler -> handler
            .client(ClientPayloadHandler.getInstance()::handleData)
            .server(ServerPayloadHandler.getInstance()::handleData));
}
```

拆解上面的代码，可以注意到几件事：

- registrar 有一个 `play` 方法，可用于注册在游戏 play 阶段发送的 payload。
  - 这段代码中没有展示 `configuration` 和 `common` 方法；不过，它们也可用于注册配置阶段的 payload。`common` 方法可以同时为配置阶段和 play 阶段注册 payload。
- `MyData` 的构造器会作为方法引用使用，用来为 payload 创建读取器。
- 注册方法的第三个参数是一个回调，可用于在 payload 到达客户端侧或服务器侧时注册处理器。
  - `client` 方法用于注册 payload 到达客户端侧时的处理器。
  - `server` 方法用于注册 payload 到达服务器侧时的处理器。
  - registrar 本身还额外有一个次级注册方法 `play`，它接收同时面向客户端和服务器侧的处理器，可用于一次性为两侧注册处理器。

现在已经注册了 payload，我们需要实现处理器。
此示例中我们会专门查看客户端侧处理器，不过服务器侧处理器非常相似。

```java
public class ClientPayloadHandler {
    
    private static final ClientPayloadHandler INSTANCE = new ClientPayloadHandler();
    
    public static ClientPayloadHandler getInstance() {
        return INSTANCE;
    }
    
    public void handleData(final MyData data, final PlayPayloadContext context) {
        // 在网络线程上对数据做一些事情
        blah(data.name());
        
        // 在主线程上对数据做一些事情
        context.workHandler().submitAsync(() -> {
            blah(data.age());
        })
        .exceptionally(e -> {
            // 处理异常
            context.packetHandler().disconnect(Component.translatable("my_mod.networking.failed", e.getMessage()));
            return null;
        });
    }
}
```

这里有几件事值得注意：

- 这里的处理方法会获得 payload 和一个上下文对象。play 阶段和配置阶段的上下文对象不同；如果注册 common 数据包，则它需要接收两种上下文的共同超类型。
- payload 方法的处理器会在网络线程上调用，因此最好在这里完成所有繁重工作，而不是阻塞游戏主线程。
- 如果想在游戏主线程上运行代码，可以使用上下文的 `workHandler` 向主线程提交任务。
  - `workHandler` 会返回一个 `CompletableFuture`，它将在主线程上完成，并可用于向主线程提交任务。
  - 注意：返回的是 `CompletableFuture`，这意味着你可以把多个任务串联在一起，并在一个位置处理异常。
  - 如果你没有处理 `CompletableFuture` 中的异常，它会被吞掉，**并且你不会收到任何通知**。

现在你已经知道如何为模组促进客户端与服务器之间的通信，就可以开始实现自己的 payload。
有了自己的 payload 后，就可以用它们通过[配置任务][Configuration Tasks]配置客户端和服务器。

[Configuration Tasks]: ./configuration-tasks.md
