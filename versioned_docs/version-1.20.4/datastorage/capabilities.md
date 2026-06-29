# 能力 {#capabilities}

能力（capability）允许以动态且灵活的方式暴露功能，而无需直接实现许多接口。

概括地说，每个 capability 都以接口的形式提供一种功能。

NeoForge 为方块、实体和物品堆叠添加了 capability 支持。后续小节会更详细地说明。

## 为什么使用 capability？ {#why-use-capabilities}

Capability 旨在将方块、实体或物品堆叠**能做什么**与它**如何做到**分离。如果你不确定 capability 是否适合某项工作，可以问自己以下问题：

1. 我是否只关心方块、实体或物品堆叠**能做什么**，而不关心它**如何做到**？
1. 这个**能做什么**，也就是行为，是否只适用于某些方块、实体或物品堆叠，而不是全部？
1. 这个**如何做到**，也就是该行为的实现，是否依赖于具体的方块、实体或物品堆叠？

以下是一些适合使用 capability 的例子：

- *“我希望我的流体容器兼容其他模组的流体容器，但我不知道每种流体容器的具体细节。”* - 是，使用 `IFluidHandler` capability。
- *“我想统计某个实体中有多少物品，但我不知道该实体可能如何存储它们。”* - 是，使用 `IItemHandler` capability。
- *“我想给某个物品堆叠充能，但我不知道该物品堆叠可能如何存储能量。”* - 是，使用 `IEnergyStorage` capability。
- *“我想把某种颜色应用到玩家当前瞄准的任何方块上，但我不知道该方块会如何转换。”* - 是。NeoForge 没有提供给方块上色的 capability，但你可以自己实现一个。

以下是不推荐使用 capability 的例子：

- *“我想检查一个实体是否位于我的机器范围内。”* - 否，请改用 helper 方法。

## NeoForge 提供的 capability {#neoforge-provided-capabilities}

NeoForge 为以下三个接口提供 capability：`IItemHandler`、`IFluidHandler` 和 `IEnergyStorage`。

`IItemHandler` 暴露用于处理物品栏槽位的接口。`IItemHandler` 类型的 capability 包括：

- `Capabilities.ItemHandler.BLOCK`：方块中可由自动化访问的物品栏（箱子、机器等）。
- `Capabilities.ItemHandler.ENTITY`：实体的物品栏内容（额外玩家槽位、生物/实体物品栏/背包）。
- `Capabilities.ItemHandler.ENTITY_AUTOMATION`：实体中可由自动化访问的物品栏（船、矿车等）。
- `Capabilities.ItemHandler.ITEM`：物品堆叠的内容（便携背包之类）。

`IFluidHandler` 暴露用于处理流体库存的接口。`IFluidHandler` 类型的 capability 包括：

- `Capabilities.FluidHandler.BLOCK`：方块中可由自动化访问的流体库存。
- `Capabilities.FluidHandler.ENTITY`：实体的流体库存。
- `Capabilities.FluidHandler.ITEM`：物品堆叠的流体库存。
由于桶持有流体的方式，此 capability 属于特殊的 `IFluidHandlerItem` 类型。

`IEnergyStorage` 暴露用于处理能量容器的接口。它基于 TeamCoFH 的 RedstoneFlux API。`IEnergyStorage` 类型的 capability 包括：

- `Capabilities.EnergyStorage.BLOCK`：方块内包含的能量。
- `Capabilities.EnergyStorage.ENTITY`：实体内包含的能量。
- `Capabilities.EnergyStorage.ITEM`：物品堆叠内包含的能量。

## 创建 capability {#creating-a-capability}

NeoForge 支持方块、实体和物品堆叠的 capability。

Capability 允许通过某些分发逻辑查找一些 API 的实现。NeoForge 中实现了以下几种 capability：

- `BlockCapability`：用于方块和方块实体的 capability；行为取决于具体 `Block`。
- `EntityCapability`：用于实体的 capability；行为取决于具体 `EntityType`。
- `ItemCapability`：用于物品堆叠的 capability；行为取决于具体 `Item`。

:::tip
为了与其他模组兼容，如果可能，建议使用 NeoForge 在 `Capabilities` 类中提供的 capability。否则，你可以按本节所述创建自己的 capability。
:::

创建 capability 只需一次函数调用，并且生成的对象应存储在 `static final` 字段中。必须提供以下参数：

- capability 的名称。
    - 多次创建同名 capability 总是会返回同一个对象。
    - 名称不同的 capability **完全独立**，可用于不同用途。
- 正在查询的行为类型。这是 `T` 类型参数。
- 查询中额外上下文的类型。这是 `C` 类型参数。

例如，下面展示如何声明一个感知方向的方块 `IItemHandler` capability：

```java
public static final BlockCapability<IItemHandler, @Nullable Direction> ITEM_HANDLER_BLOCK =
    BlockCapability.create(
        // 提供一个名称，用于唯一标识该 capability。
        new ResourceLocation("mymod", "item_handler"),
        // 提供被查询的类型。这里我们想查找 `IItemHandler` 实例。
        IItemHandler.class,
        // 提供上下文类型。我们允许查询接收一个额外的 `Direction side` 参数。
        Direction.class);
```

`@Nullable Direction` 对方块来说非常常见，因此有专门的 helper：

```java
public static final BlockCapability<IItemHandler, @Nullable Direction> ITEM_HANDLER_BLOCK =
    BlockCapability.createSided(
        // 提供一个名称，用于唯一标识该 capability。
        new ResourceLocation("mymod", "item_handler"),
        // 提供被查询的类型。这里我们想查找 `IItemHandler` 实例。
        IItemHandler.class);
```

如果不需要上下文，应使用 `Void`。对于无上下文 capability，也有专门的 helper：

```java
public static final BlockCapability<IItemHandler, Void> ITEM_HANDLER_NO_CONTEXT =
    BlockCapability.createVoid(
        // 提供一个名称，用于唯一标识该 capability。
        new ResourceLocation("mymod", "item_handler_no_context"),
        // 提供被查询的类型。这里我们想查找 `IItemHandler` 实例。
        IItemHandler.class);
```

对于实体和物品堆叠，`EntityCapability` 和 `ItemCapability` 中也分别存在类似方法。

## 查询 capability {#querying-capabilities}

当我们在 static 字段中拥有 `BlockCapability`、`EntityCapability` 或 `ItemCapability` 对象后，就可以查询 capability。

对于实体和物品堆叠，我们可以使用 `getCapability` 尝试查找某个 capability 的实现。如果结果为 `null`，则没有可用实现。

例如：

```java
var object = entity.getCapability(CAP, context);
if (object != null) {
    // 使用 object
}
```

```java
var object = stack.getCapability(CAP, context);
if (object != null) {
    // 使用 object
}
```

方块 capability 的使用略有不同，因为没有方块实体的方块也可以拥有 capability。查询现在会在 `level` 上执行，并额外接收我们要查找的 `pos` 位置参数：

```java
var object = level.getCapability(CAP, pos, context);
if (object != null) {
    // 使用 object
}
```

如果已知方块实体和/或方块状态，可以传入它们以节省查询时间：

```java
var object = level.getCapability(CAP, pos, blockState, blockEntity, context);
if (object != null) {
    // 使用 object
}
```

举一个更具体的例子，下面展示如何从 `Direction.NORTH` 方向查询某个方块的 `IItemHandler` capability：

```java
IItemHandler handler = level.getCapability(Capabilities.ItemHandler.BLOCK, pos, Direction.NORTH);
if (handler != null) {
    // 使用 handler 执行某些物品相关操作。
}
```

## 方块 capability 缓存 {#block-capability-caching}

查找 capability 时，系统会在底层执行以下步骤：

1. 如果没有提供方块实体和方块状态，则获取它们。
1. 获取已注册的 capability provider。（更多内容见下文。）
1. 遍历 provider，并询问它们是否可以提供该 capability。
1. 某个 provider 会返回 capability 实例，可能会分配新对象。

实现本身相当高效，但对于频繁执行的查询，例如每个游戏 tick 执行的查询，这些步骤可能占用大量服务器时间。`BlockCapabilityCache` 系统为频繁查询给定位置的 capability 提供了显著加速。

:::tip
通常，`BlockCapabilityCache` 会创建一次，然后存储在执行频繁 capability 查询的对象字段中。具体何时何地存储该缓存由你决定。
:::

要创建缓存，请使用要查询的 capability、level、位置和查询上下文调用 `BlockCapabilityCache.create`。

```java
// 声明字段：
private BlockCapabilityCache<IItemHandler, @Nullable Direction> capCache;

// 稍后，例如在方块实体的 `onLoad` 中：
this.capCache = BlockCapabilityCache.create(
    Capabilities.ItemHandler.BLOCK, // 要缓存的 capability
    level, // level
    pos, // 目标位置
    Direction.NORTH // 上下文
);
```

随后通过 `getCapability()` 查询缓存：

```java
IItemHandler handler = this.capCache.getCapability();
if (handler != null) {
    // 使用 handler 执行某些物品相关操作。
}
```

**缓存会由垃圾收集器自动清理，不需要取消注册。**

也可以在 capability 对象变化时接收通知！这包括 capability 发生变化（`oldHandler != newHandler`）、变为不可用（`null`），或再次变为可用（不再为 `null`）。

此时创建缓存需要两个额外参数：

- 有效性检查，用于判断缓存是否仍然有效。
    - 在作为方块实体字段的最简单用法中，`() -> !this.isRemoved()` 即可。
- 失效监听器，会在 capability 发生变化时调用。
    - 你可以在这里响应 capability 变化、移除或出现。

```java
// 带可选失效监听器：
this.capCache = BlockCapabilityCache.create(
    Capabilities.ItemHandler.BLOCK, // 要缓存的 capability
    level, // level
    pos, // 目标位置
    Direction.NORTH, // 上下文
    () -> !this.isRemoved(), // 有效性检查（因为缓存可能比所属对象活得更久）
    () -> onCapInvalidate() // 失效监听器
);
```

## 方块 capability 失效 {#block-capability-invalidation}

:::info
失效处理只适用于方块 capability。实体和物品堆叠 capability 不能被缓存，也不需要失效处理。
:::

为了确保缓存能正确更新其存储的 capability，**模组作者必须在 capability 变化、出现或消失时调用 `level.invalidateCapabilities(pos)`**。

```java
// 每当 capability 变化、出现或消失时：
level.invalidateCapabilities(pos);
```

NeoForge 已经处理了区块加载/卸载、方块实体创建/移除等常见情况，但其他情况需要模组作者显式处理。例如，模组作者必须在以下情况下使 capability 失效：

- 先前返回的 capability 不再有效。
- 提供 capability 的方块（没有方块实体）被放置或状态发生变化，此时通过重写 `onPlace` 处理。
- 提供 capability 的方块（没有方块实体）被移除，此时通过重写 `onRemove` 处理。

普通方块示例可参考 `ComposterBlock.java` 文件。

更多信息请参阅 [`IBlockCapabilityProvider`][block-cap-provider] 的 javadoc。

## 注册 capability {#registering-capabilities}

Capability _provider_ 是最终提供 capability 的东西。Capability provider 是一个函数，它可以返回 capability 实例；如果无法提供该 capability，则返回 `null`。Provider 特定于：

- 它们要提供的给定 capability，以及
- 它们要为其提供 capability 的方块实例、方块实体类型、实体类型或物品实例。

它们需要在 `RegisterCapabilitiesEvent` 中注册。

方块 provider 使用 `registerBlock` 注册。例如：

```java
@SubscribeEvent // 在模组事件总线上
public static void registerCapabilities(RegisterCapabilitiesEvent event) {
    event.registerBlock(
        Capabilities.ItemHandler.BLOCK, // 要注册的 capability
        (level, pos, state, be, side) -> <return the IItemHandler>,
        // 要注册的方块
        MY_ITEM_HANDLER_BLOCK,
        MY_OTHER_ITEM_HANDLER_BLOCK
    );
}
```

通常，注册会特定于某些方块实体类型，因此也提供了 `registerBlockEntity` helper 方法：

```java
event.registerBlockEntity(
    Capabilities.ItemHandler.BLOCK, // 要注册的 capability
    MY_BLOCK_ENTITY_TYPE, // 要注册的方块实体类型
    (myBlockEntity, side) -> <return the IItemHandler for myBlockEntity and side>
);
```

:::danger
如果方块或方块实体 provider 先前返回的 capability 不再有效，**你必须通过调用 `level.invalidateCapabilities(pos)` 使缓存失效**。更多信息请参阅上文的[失效小节][invalidation]。
:::

实体注册类似，使用 `registerEntity`：

```java
event.registerEntity(
    Capabilities.ItemHandler.ENTITY, // 要注册的 capability
    MY_ENTITY_TYPE, // 要注册的实体类型
    (myEntity, context) -> <return the IItemHandler for myEntity>
);
```

物品注册也类似。注意，provider 会接收堆叠：

```java
event.registerItem(
    Capabilities.ItemHandler.ITEM, // 要注册的 capability
    (itemStack, context) -> <return the IItemHandler for the itemStack>,
    // 要注册的物品
    MY_ITEM,
    MY_OTHER_ITEM
);
```

## 为所有对象注册 capability {#registering-capabilities-for-all-objects}

如果出于某种原因需要为所有方块、实体或物品注册 provider，你需要遍历对应注册表，并为每个对象注册 provider。

例如，NeoForge 使用此系统为所有 `BucketItem`（不包括子类）注册流体处理器 capability：

```java
// 作为参考，你可以在 `CapabilityHooks` 类中找到这段代码。
for (Item item : BuiltInRegistries.ITEM) {
    if (item.getClass() == BucketItem.class) {
        event.registerItem(Capabilities.FluidHandler.ITEM, (stack, ctx) -> new FluidBucketWrapper(stack), item);
    }
}
```

Provider 会按照注册顺序被询问 capability。如果你想在 NeoForge 已经为你的某个对象注册的 provider 之前运行，请使用更高优先级注册你的 `RegisterCapabilitiesEvent` 处理器。

例如：

```java
modBus.addListener(RegisterCapabilitiesEvent.class, event -> {
    event.registerItem(
        Capabilities.FluidHandler.ITEM,
        (stack, ctx) -> new MyCustomFluidBucketWrapper(stack),
        // 要注册的方块
        MY_CUSTOM_BUCKET);
}, EventPriority.HIGH); // 使用 HIGH 优先级在 NeoForge 之前注册！
```

NeoForge 自身注册的 provider 列表见 [`CapabilityHooks`][capability-hooks]。

[block-cap-provider]: https://github.com/neoforged/NeoForge/blob/1.20.x/src/main/java/net/neoforged/neoforge/capabilities/IBlockCapabilityProvider.java
[capability-hooks]: https://github.com/neoforged/NeoForge/blob/1.20.x/src/main/java/net/neoforged/neoforge/capabilities/CapabilityHooks.java
[invalidation]: #block-capability-invalidation
