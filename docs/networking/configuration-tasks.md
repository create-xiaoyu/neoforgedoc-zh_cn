---
sidebar_position: 3
---
# 使用配置任务

客户端和服务器的网络协议有一个特定阶段，服务器可以在玩家实际加入游戏之前配置客户端。这个阶段称为配置阶段，例如原版服务器会使用它向客户端发送资源包信息。

模组也可以使用这个阶段，在玩家加入游戏之前配置客户端。

## 注册配置任务 {#registering-a-configuration-task}

使用配置阶段的第一步是注册配置任务。这可以通过在 `RegisterConfigurationTasksEvent` 事件中注册新的配置任务来完成。

```java
@SubscribeEvent // 在模组事件总线上
public static void register(final RegisterConfigurationTasksEvent event) {
    event.register(new MyConfigurationTask());
}
```

`RegisterConfigurationTasksEvent` 事件在模组总线上触发，并暴露服务器用于配置相关客户端的当前 listener。模组作者可以使用暴露的 listener 判断客户端是否正在运行该模组；如果是，则注册配置任务。

## 实现配置任务 {#implementing-a-configuration-task}

配置任务是一个简单接口：`ICustomConfigurationTask`。该接口有两个方法：`void run(Consumer<CustomPacketPayload> sender);`，以及 `ConfigurationTask.Type type();`，后者返回配置任务的类型。该类型用于识别配置任务。下面展示了一个配置任务示例：

```java
public record MyConfigurationTask implements ICustomConfigurationTask {
    public static final ConfigurationTask.Type TYPE = new ConfigurationTask.Type(Identifier.fromNamespaceAndPath("mymod", "my_task"));
    
    @Override
    public void run(final Consumer<CustomPacketPayload> sender) {
        final MyData payload = new MyData();
        sender.accept(payload);
    }

    @Override
    public ConfigurationTask.Type type() {
        return TYPE;
    }
}
```

## 确认配置任务 {#acknowledging-a-configuration-task}

你的配置在服务器上执行，而服务器需要知道什么时候可以执行下一个配置任务。这通过确认该配置任务已经执行来完成。

实现这一点主要有两种方式：

### 捕获 listener {#capturing-the-listener}

当客户端不需要确认配置任务时，可以捕获 listener，并直接在服务器侧确认配置任务。

```java
public record MyConfigurationTask(ServerConfigurationPacketListener listener) implements ICustomConfigurationTask {
    public static final ConfigurationTask.Type TYPE = new ConfigurationTask.Type(Identifier.fromNamespaceAndPath("mymod", "my_task"));
    
    @Override
    public void run(final Consumer<CustomPacketPayload> sender) {
        final MyData payload = new MyData();
        sender.accept(payload);
        this.listener().finishCurrentTask(this.type());
    }

    @Override
    public ConfigurationTask.Type type() {
        return TYPE;
    }
}
```

要使用这样的配置任务，需要在 `RegisterConfigurationTasksEvent` 事件中捕获 listener。

```java
@SubscribeEvent // 在模组事件总线上
public static void register(final RegisterConfigurationTasksEvent event) {
    event.register(new MyConfigurationTask(event.getListener()));
}
```

这样，下一个配置任务会在当前配置任务完成后立即执行，客户端不需要确认该配置任务。此外，服务器不会等待客户端正确处理已发送的 payload。

### 确认配置任务 {#acknowledging-the-configuration-task}

当客户端需要确认配置任务时，你需要向客户端发送自己的 payload：

```java
public record AckPayload() implements CustomPacketPayload {
    public static final CustomPacketPayload.Type<AckPayload> TYPE = new CustomPacketPayload.Type<>(Identifier.fromNamespaceAndPath("mymod", "ack"));
    
    // 没有数据需要写入的 unit codec
    public static final StreamCodec<ByteBuf, AckPayload> STREAM_CODEC = StreamCodec.unit(new AckPayload());

    @Override
    public CustomPacketPayload.Type<? extends CustomPacketPayload> type() {
        return TYPE;
    }
}
```

当来自服务器侧配置任务的 payload 被正确处理后，你可以将此 payload 发送到服务器，以确认配置任务。

```java
public void onMyData(MyData data, IPayloadContext context) {
    context.enqueueWork(() -> {
        blah(data.name());
    })
    .exceptionally(e -> {
        // 处理异常
        context.disconnect(Component.translatable("my_mod.configuration.failed", e.getMessage()));
        return null;
    })
    .thenAccept(v -> {
        context.reply(new AckPayload());
    });     
}
```

其中，`onMyData` 是服务器侧配置任务所发送 payload 的处理器。

当服务器收到此 payload 时，它会确认配置任务，随后执行下一个配置任务：

```java
public void onAck(AckPayload payload, IPayloadContext context) {
    context.finishCurrentTask(MyConfigurationTask.TYPE);
}
```

其中，`onAck` 是客户端所发送 payload 的处理器。

## 停滞登录流程 {#stalling-the-login-process}

如果配置没有被确认，服务器会永远等待，客户端也永远无法加入游戏。因此，除非配置任务失败，否则一定要始终确认配置任务；如果配置任务失败，则可以断开客户端连接。
