---
sidebar_position: 2
---
# 侧 {#sides}

和许多其他程序一样，Minecraft 遵循客户端-服务器概念：客户端负责显示数据，服务器负责更新数据。使用这些术语时，我们通常会很直观地理解它们的含义……对吧？

事实证明，并没有那么简单。许多困惑源于 Minecraft 根据上下文拥有两种不同的“侧”概念：物理侧和逻辑侧。

## 逻辑侧与物理侧 {#logical-vs-physical-side}

### 物理侧 {#the-physical-side}

当你打开 Minecraft 启动器，选择一个 Minecraft 安装并点击游玩时，你启动的是一个**物理客户端**。这里的“物理”指的是“这是一个客户端程序”。这尤其意味着客户端侧功能，例如所有渲染相关内容，在这里可用，并可按需使用。相比之下，**物理服务器**，也称专用服务器，是启动 Minecraft 服务器 JAR 时打开的东西。虽然 Minecraft 服务器带有一个基础 GUI，但它缺少所有仅客户端功能。最明显的是，服务器 JAR 中缺少各种客户端类。在物理服务器上调用这些类会导致类缺失错误，也就是崩溃，因此我们需要对此进行防护。

### 逻辑侧 {#the-logical-side}

逻辑侧主要关注 Minecraft 的内部程序结构。**逻辑服务器**是运行游戏逻辑的地方。时间和天气变化、实体 tick、实体生成等都在服务器上运行。各种数据，例如物品栏内容，也都是服务器的职责。另一方面，**逻辑客户端**负责显示所有需要显示的内容。Minecraft 将所有客户端代码隔离在 `net.minecraft.client` 包中，并在名为 Render Thread 的独立线程中运行它，而其他所有代码都被视为通用（即客户端和服务器共用）代码。

### 区别是什么？ {#whats-the-difference}

物理侧和逻辑侧之间的区别最适合通过两个场景来说明：

- 玩家加入一个**多人游戏**世界。这相当直接：玩家的物理（也是逻辑）客户端连接到别处的物理（也是逻辑）服务器；玩家不关心服务器在哪里，只要能够连接，这就是客户端知道且需要知道的一切。
- 玩家加入一个**单人游戏**世界。这时事情就变得有趣了。玩家的物理客户端会启动一个逻辑服务器，然后以逻辑客户端的身份连接到同一台机器上的该逻辑服务器。如果你熟悉网络，可以把它理解为连接到 `localhost`（只是概念上如此；实际并不涉及 socket 或类似机制）。

这两个场景也展示了其中的主要问题：如果逻辑服务器可以与你的代码协作，仅凭这一点并不能保证物理服务器也能正常协作。这就是为什么你应始终使用专用服务器进行测试，以检查意外行为。由于客户端和服务器分离不正确而导致的 `NoClassDefFoundError` 和 `ClassNotFoundException` 是模组开发中最常见的错误之一。另一个常见错误是使用 static 字段并从两个逻辑侧访问它们；这尤其棘手，因为通常没有迹象表明出了问题。

:::tip
如果你需要将数据从一侧传输到另一侧，必须[发送数据包][networking]。
:::

在 NeoForge 代码库中，物理侧由名为 `Dist` 的枚举表示，逻辑侧由名为 `LogicalSide` 的枚举表示。

:::info
历史上，服务器 JAR 中曾包含客户端没有的类。在现代版本中已经不是这样了；如果你愿意这样理解，物理服务器是物理客户端的一个子集。
:::

## 执行特定侧操作 {#performing-side-specific-operations}

### `Level#isClientSide()` {#levelisclientside}

这个布尔检查将是你最常用的侧检查方式。在 `Level` 对象上查询此字段可以确定该 level 所属的**逻辑**侧：如果该字段为 `true`，则该 level 运行在逻辑客户端上。如果该字段为 `false`，则该 level 运行在逻辑服务器上。因此，物理服务器中的这个字段始终为 `false`，但我们不能假设 `false` 就意味着物理服务器，因为物理客户端内部的逻辑服务器（即单人世界）中该字段也可以为 `false`。

当你需要确定是否应运行游戏逻辑和其他机制时，请使用此检查。例如，如果你想让玩家每次点击你的方块时受到伤害，或让你的机器把泥土处理成钻石，那么你只应在确认 `#isClientSide` 为 `false` 后才这样做。将游戏逻辑应用到逻辑客户端，最好情况下会导致不同步（幽灵实体、不同步的统计信息等），最坏情况下会导致崩溃。

:::tip
这个检查应作为你的默认首选。只要你有可用的 `Level`，就使用这个检查。
:::

### `FMLEnvironment.dist`

`FMLEnvironment.dist` 是 `Level#isClientSide()` 检查的**物理**侧对应项。如果该字段为 `Dist.CLIENT`，你就在物理客户端上。如果该字段为 `Dist.DEDICATED_SERVER`，你就在物理服务器上。

#### `@Mod`

处理仅客户端类时，检查物理环境很重要。分离只应在某个物理客户端上执行的代码的推荐方式，是指定单独的 [`@Mod` 注解][mod]，并将 `dist` 参数设置为该模组类应加载到的物理侧：

```java
@Mod("examplemod")
public class ExampleMod {
    public ExampleMod(IEventBus modBus) {
        // 执行应在两侧都运行的逻辑
    }
}

@Mod(value = "examplemod", dist = Dist.CLIENT) 
public class ExampleModClient {
    public ExampleModClient(IEventBus modBus) {
        // 执行只应在物理客户端上运行的逻辑
        Minecraft.getInstance().whatever();
    }
}

@Mod(value = "examplemod", dist = Dist.DEDICATED_SERVER) 
public class ExampleModDedicatedServer {
    public ExampleModDedicatedServer(IEventBus modBus) {
        // 执行只应在物理服务器上运行的逻辑
    }
}
```

```java

```

:::tip
通常期望模组能在任一侧运行。这尤其意味着，如果你正在开发仅客户端模组，应验证该模组确实运行在物理客户端上；如果不是，则不执行任何操作。
:::

[networking]: ../networking/index.md
[mod]: ../gettingstarted/modfiles.md#javafml-and-mod
