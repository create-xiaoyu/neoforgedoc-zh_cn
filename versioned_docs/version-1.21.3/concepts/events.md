---
sidebar_position: 3
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 事件

NeoForge 的主要功能之一是事件系统。游戏中发生各种事情时都会触发事件。例如，玩家右键点击时、玩家或其他实体跳跃时、方块被渲染时、游戏加载时等，都有对应事件。模组作者可以为这些事件订阅事件处理器，然后在事件处理器中执行想要的行为。

事件会在各自对应的事件总线上触发。最重要的总线是 `NeoForge.EVENT_BUS`，也称为**游戏**总线。除此之外，在启动期间，每个已加载模组都会生成一个模组总线，并传入该模组的构造函数。许多模组总线事件会并行触发（不同于始终在同一线程上运行的主总线事件），这显著提高了启动速度。更多信息见[下文][modbus]。

## 注册事件处理器 {#registering-an-event-handler}

注册事件处理器有多种方式。这些方式的共同点是：每个事件处理器都是一个方法，它只有一个事件参数且没有返回结果（即返回类型为 `void`）。

### `IEventBus#addListener`

注册方法处理器最简单的方式是注册方法引用，如下所示：

```java
@Mod("yourmodid")
public class YourMod {
    public YourMod(IEventBus modBus) {
        NeoForge.EVENT_BUS.addListener(YourMod::onLivingJump);
    }

    // 实体每次跳跃时，为其治疗半颗心。
    private static void onLivingJump(LivingEvent.LivingJumpEvent event) {
        LivingEntity entity = event.getEntity();
        // 只在服务端侧治疗
        if (!entity.level().isClientSide()) {
            entity.heal(1);
        }
    }
}
```

### `@SubscribeEvent`

另一种方式是使用注解驱动事件处理器：创建一个事件处理器方法，并为其添加 `@SubscribeEvent` 注解。然后，你可以将包含该方法的类的实例传递给事件总线，从而注册该实例上所有带有 `@SubscribeEvent` 注解的事件处理器：

```java
public class EventHandler {
    @SubscribeEvent
    public void onLivingJump(LivingEvent.LivingJumpEvent event) {
        LivingEntity entity = event.getEntity();
        if (!entity.level().isClientSide()) {
            entity.heal(1);
        }
    }
}

@Mod("yourmodid")
public class YourMod {
    public YourMod(IEventBus modBus) {
        NeoForge.EVENT_BUS.register(new EventHandler());
    }
}
```

你也可以用静态方式注册。只需让所有事件处理器变为 static，并传入类本身，而不是类实例：

```java
public class EventHandler {
	@SubscribeEvent
    public static void onLivingJump(LivingEvent.LivingJumpEvent event) {
        LivingEntity entity = event.getEntity();
        if (!entity.level().isClientSide()) {
            entity.heal(1);
        }
    }
}

@Mod("yourmodid")
public class YourMod {
    public YourMod(IEventBus modBus) {
        NeoForge.EVENT_BUS.register(EventHandler.class);
    }
}
```

### `@EventBusSubscriber`

我们还可以进一步，为事件处理器类添加 `@EventBusSubscriber` 注解。NeoForge 会自动发现此注解，让你可以从模组构造函数中移除所有与事件相关的代码。本质上，它等价于在模组构造函数末尾调用 `NeoForge.EVENT_BUS.register(EventHandler.class)` 和 `modBus.register(EventHandler.class)`。这意味着所有处理器也都必须是 static。

虽然不是必需的，但强烈建议在注解中指定 `modid` 参数，以便更容易调试（尤其是在处理模组冲突时）。

```java
@EventBusSubscriber(modid = "yourmodid")
public class EventHandler {
    @SubscribeEvent
    public static void onLivingJump(LivingEvent.LivingJumpEvent event) {
        LivingEntity entity = event.getEntity();
        if (!entity.level().isClientSide()) {
            entity.heal(1);
        }
    }
}
```

## 事件选项 {#event-options}

### 字段和方法 {#fields-and-methods}

字段和方法可能是事件中最直观的部分。大多数事件都会包含事件处理器可使用的上下文，例如导致事件发生的实体，或事件发生所在的 level。

### 层级结构 {#hierarchy}

为了利用继承的优势，一些事件不会直接扩展 `Event`，而是扩展它的某个子类。例如 `BlockEvent`（包含方块相关事件的方块上下文）或 `EntityEvent`（类似地包含实体上下文），以及后者的子类 `LivingEvent`（用于 `LivingEntity` 专属上下文）和 `PlayerEvent`（用于 `Player` 专属上下文）。这些提供上下文的上级事件是 `abstract`，不能被监听。

:::danger
如果你监听 `abstract` 事件，游戏会崩溃，因为这绝不是你想要的行为。你总是应该监听它的某个子事件。
:::

```mermaid
graph TD;
    Event-->BlockEvent;
    BlockEvent-->BlockDropsEvent;
    Event-->EntityEvent;
    EntityEvent-->LivingEvent;
    LivingEvent-->PlayerEvent;
    PlayerEvent-->CanPlayerSleepEvent;

    class Event,BlockEvent,EntityEvent,LivingEvent,PlayerEvent red;
    class BlockDropsEvent,CanPlayerSleepEvent blue;
```

### 可取消事件 {#cancellable-events}

一些事件实现了 `ICancellableEvent` 接口。可以使用 `#setCanceled(boolean canceled)` 取消这些事件，并使用 `#isCanceled()` 检查取消状态。如果事件被取消，该事件的其他事件处理器将不会运行，并会启用某种与“取消”相关的行为。例如，取消 `LivingChangeTargetEvent` 会阻止实体的目标实体发生变化。

事件处理器可以选择显式接收已取消事件。这可以通过将 `IEventBus#addListener` 中的 `receiveCanceled` 布尔参数设置为 true 来完成（也可以在 `@SubscribeEvent` 中设置，具体取决于你附加事件处理器的方式）。

### TriState 和结果 {#tristates-and-results}

一些事件有三种潜在返回状态，它们由 `TriState` 表示，或由事件类上的 `Result` 枚举直接表示。返回状态通常可以取消事件正在处理的动作（`TriState#FALSE`），强制动作运行（`TriState#TRUE`），或执行默认原版行为（`TriState#DEFAULT`）。

具有三种潜在返回状态的事件会有某个 `set*` 方法，用于设置期望结果。

```java
// 位于某个事件处理器类中

@SubscribeEvent // 在游戏事件总线上
public static void renderNameTag(RenderNameTagEvent.CanRender event) {
    // 使用 TriState 设置返回状态
    event.setCanRender(TriState.FALSE);
}

@SubscribeEvent // 在游戏事件总线上
public static void mobDespawn(MobDespawnEvent event) {
    // 使用 Result 枚举设置返回状态
    event.setResult(MobDespawnEvent.Result.DENY);
}
```

### 优先级 {#priority}

事件处理器可以选择分配优先级。`EventPriority` 枚举包含五个值：`HIGHEST`、`HIGH`、`NORMAL`（默认）、`LOW` 和 `LOWEST`。事件处理器会按优先级从最高到最低执行。如果它们具有相同优先级，则在主总线上按注册顺序触发，这大致与模组加载顺序相关；在模组总线上则严格按模组加载顺序触发（见下文）。

优先级可以通过设置 `IEventBus#addListener` 或 `@SubscribeEvent` 中的 `priority` 参数来定义，具体取决于你附加事件处理器的方式。请注意，对于并行触发的事件，优先级会被忽略。

### 分侧事件 {#sided-events}

一些事件只会在某一[侧][side]触发。常见示例包括各种渲染事件，它们只在客户端触发。由于仅客户端事件通常需要访问 Minecraft 代码库中的其他仅客户端部分，因此需要相应地注册它们。

使用 `IEventBus#addListener` 的事件处理器应通过 `FMLEnvironment#getDist`，或主模组构造函数中的 `Dist` 参数检查当前物理侧，并在单独的仅客户端类中添加监听器，如[侧][side]一文所述。

使用 `@EventBusSubscriber` 的事件处理器可以通过注解的 `value` 参数指定侧，例如 `@EventBusSubscriber(value = Dist.CLIENT, modid = "yourmodid")`。

## 事件总线 {#event-buses}

虽然大多数事件发布在 `NeoForge.EVENT_BUS` 上，但也有一些事件会发布在模组事件总线上。这些通常称为模组总线事件。模组总线事件可以通过它们的上级接口 `IModBusEvent` 与普通事件区分开。

模组事件总线会作为参数传递给模组构造函数，你可以随后将模组总线事件订阅到它。如果你使用 `@EventBusSubscriber`，事件会自动订阅到正确的总线。

### 模组生命周期 {#the-mod-lifecycle}

大多数模组总线事件都是所谓的生命周期事件。生命周期事件会在启动期间的每个模组生命周期中运行一次。其中许多事件通过继承 `ParallelDispatchEvent` 并行触发；如果你想从这些事件之一在主线程上运行代码，请使用 `#enqueueWork(Runnable runnable)` 将其入队。

生命周期通常遵循以下顺序：

- 调用模组构造函数。在这里注册你的事件处理器，或在下一步注册。
- 调用所有 `@EventBusSubscriber`。
- 触发 `FMLConstructModEvent`。
- 触发注册表事件，包括 [`NewRegistryEvent`][newregistry]、[`DataPackRegistryEvent.NewRegistry`][newdatapackregistry]，以及每个注册表对应的 [`RegisterEvent`][registerevent]。
- 触发 `FMLCommonSetupEvent`。各种杂项设置会在这里发生。
- 触发[分侧][side]设置：如果在物理客户端上，触发 `FMLClientSetupEvent`；如果在物理服务器上，触发 `FMLDedicatedServerSetupEvent`。
- 处理 `InterModComms`（见下文）。
- 触发 `FMLLoadCompleteEvent`。

#### `InterModComms`

`InterModComms` 是一个允许模组作者向其他模组发送消息以实现兼容功能的系统。该类为模组保存消息，所有方法都可以线程安全地调用。该系统主要由两个事件驱动：`InterModEnqueueEvent` 和 `InterModProcessEvent`。

在 `InterModEnqueueEvent` 期间，你可以使用 `InterModComms#sendTo` 向其他模组发送消息。这些方法接受要发送消息到的模组 ID、与消息数据关联的键（用于区分不同消息），以及一个保存消息数据的 `Supplier`。也可以选择性指定发送者。

然后，在 `InterModProcessEvent` 期间，你可以使用 `InterModComms#getMessages` 获取所有已接收消息的流，其元素为 `IMCMessage` 对象。这些对象保存数据发送者、数据的预期接收者、数据键，以及实际数据的 supplier。

### 其他模组总线事件 {#other-mod-bus-events}

除了生命周期事件之外，还有一些杂项事件会在模组事件总线上触发，主要是出于历史原因。它们通常是你可以注册、设置或初始化各种内容的事件。与生命周期事件不同，大多数这类事件不会并行运行。几个示例：

- `RegisterColorHandlersEvent.BlockTintSources`、`.ItemTintSources`、`.ColorResolvers`
- `ModelEvent.BakingCompleted`
- `TextureAtlasStitchedEvent`

:::warning
计划在未来版本中将这些事件的大多数移动到游戏事件总线。
:::

[modbus]: #event-buses
[newdatapackregistry]: registries.md#custom-datapack-registries
[newregistry]: registries.md#custom-registries
[registerevent]: registries.md#registerevent
[side]: sides.md
