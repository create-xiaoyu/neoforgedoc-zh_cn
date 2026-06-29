---
sidebar_position: 1
---
# 能力

能力允许以动态且灵活的方式暴露功能，而不必直接实现大量接口。

从一般意义上说，每个能力都以接口的形式提供一种功能。

NeoForge 为方块、实体和物品堆叠添加了能力支持。以下各节会更详细地解释这一点。

## 为什么使用能力？ {#why-use-capabilities}

能力旨在把方块、实体或物品堆叠能做**什么**，与它如何做到这件事分离开来。如果你在思考能力是否适合某项工作，请问自己以下问题：

1. 我是否只关心方块、实体或物品堆叠能做**什么**，而不关心它**如何**做到？
1. 这个**什么**，也就是该行为，是否只对部分方块、实体或物品堆叠可用，而不是对所有对象都可用？
1. 这个**如何**，也就是该行为的实现，是否依赖具体的方块、实体或物品堆叠？

下面是一些适合使用能力的例子：

- *“我希望我的流体容器兼容其他模组的流体容器，但我不知道每个流体容器的具体细节。”* - 是，使用 `ResourceHandler<FluidResource>` 能力。
- *“我想统计某个实体里有多少物品，但我不知道该实体可能如何存储它们。”* - 是，使用 `ResourceHandler<ItemResource>` 能力。
- *“我想向某个物品堆叠充能，但我不知道这个物品堆叠可能如何存储能量。”* - 是，使用 `EnergyHandler` 能力。
- *“我想给玩家当前瞄准的任意方块应用某种颜色，但我不知道该方块会如何被转换。”* - 是。NeoForge 没有提供给方块着色的能力，但你可以自己实现一个。

下面是一个不推荐使用能力的例子：

- *“我想检查某个实体是否处于我的机器范围内。”* - 否，改用辅助方法。

## NeoForge 提供的能力 {#neoforge-provided-capabilities}

NeoForge 为以下三种[资源处理器][resourcehandler]提供能力：`ResourceHandler<ItemResource>`、`ResourceHandler<FluidResource>` 和 `EnergyHandler`。

`ResourceHandler<ItemResource>` 暴露一个用于管理物品栏槽位的接口。`ResourceHandler<ItemResource>` 类型的能力有：

- `Capabilities.Item.BLOCK`：方块中可被自动化访问的物品栏（用于箱子、机器等）。
- `Capabilities.Item.ENTITY`：实体的物品栏内容（额外玩家槽位、生物/动物物品栏/背包）。
- `Capabilities.Item.ENTITY_AUTOMATION`：实体中可被自动化访问的物品栏（船、矿车等）。
- `Capabilities.Item.ITEM`：物品堆叠的内容（便携背包等）。

`ResourceHandler<FluidResource>` 暴露一个用于管理流体库存的接口。`ResourceHandler<FluidResource>` 类型的能力有：

- `Capabilities.Fluid.BLOCK`：方块中可被自动化访问的流体库存。
- `Capabilities.Fluid.ENTITY`：实体的流体库存。
- `Capabilities.Fluid.ITEM`：物品堆叠的流体库存。

`EnergyHandler` 暴露一个用于处理能量容器的接口。它基于 TeamCoFH 的 RedstoneFlux API。[`EnergyHandler`][energyhandler] 类型的能力有：

- `Capabilities.Energy.BLOCK`：方块内部包含的能量。
- `Capabilities.Energy.ENTITY`：实体内部包含的能量。
- `Capabilities.Energy.ITEM`：物品堆叠内部包含的能量。

## 创建能力 {#creating-a-capability}

NeoForge 支持方块、实体和物品堆叠的能力。

能力允许通过一些分发逻辑查找某些 API 的实现。NeoForge 中实现了以下几类能力：

- `BlockCapability`：用于方块和方块实体的能力；行为取决于具体的 `Block`。
    - 该能力通常会为不同侧面的不同资源指定一个 `Direction` 上下文。
- `EntityCapability`：用于实体的能力；行为取决于具体的 `EntityType`。
    - 该能力通常会为不同侧面的不同资源指定一个 `Direction` 上下文。
- `ItemCapability`：用于物品堆叠的能力；行为取决于具体的 `Item`。
    - 该能力通常会为持有该物品资源的对象指定一个 [`ItemAccess`][itemaccess] 上下文。

:::tip
为了兼容其他模组，我们建议在可能的情况下使用 NeoForge 在 `Capabilities` 类中提供的能力。否则，你可以按本节所述创建自己的能力。
:::

创建能力只需要一次函数调用，并且得到的对象应存储在 `static final` 字段中。必须提供以下参数：

- 能力的名称。
    - 多次创建同名能力始终会返回同一个对象。
    - 不同名称的能力**完全独立**，可用于不同目的。
- 正在查询的行为类型。这是 `T` 类型参数。
- 查询中额外上下文的类型。这是 `C` 类型参数。

例如，可以像这样声明一个具备侧面感知的方块 `ResourceHandler<ItemResource>` 能力：

```java
public static final BlockCapability<ResourceHandler<ItemResource>, @Nullable Direction> ITEM_HANDLER_BLOCK =
    BlockCapability.create(
        // 提供一个名称以唯一标识该能力。
        Identifier.fromNamespaceAndPath("mymod", "item_handler"),
        // 提供被查询的类型。这里我们想查找 `ResourceHandler<ItemResource>` 实例。
        ResourceHandler.asClass(),
        // 提供上下文类型。我们允许查询接收额外的 `Direction side` 参数。
        Direction.class
    );
```

`@Nullable Direction` 对方块非常常见，因此有一个专用辅助方法：

```java
public static final BlockCapability<ResourceHandler<ItemResource>, @Nullable Direction> ITEM_HANDLER_BLOCK =
    BlockCapability.createSided(
        // 提供一个名称以唯一标识该能力。
        Identifier.fromNamespaceAndPath("mymod", "item_handler"),
        // 提供被查询的类型。这里我们想查找 `ResourceHandler<ItemResource>` 实例。
        ResourceHandler.asClass()
    );
```

如果不需要上下文，应使用 `Void`。对于无上下文能力，也有一个专用辅助方法：

```java
public static final BlockCapability<ResourceHandler<ItemResource>, Void> ITEM_HANDLER_NO_CONTEXT =
    BlockCapability.createVoid(
        // 提供一个名称以唯一标识该能力。
        Identifier.fromNamespaceAndPath("mymod", "item_handler_no_context"),
        // 提供被查询的类型。这里我们想查找 `ResourceHandler<ItemResource>` 实例。
        ResourceHandler.asClass()
    );
```

对于实体和物品堆叠，`EntityCapability` 和 `ItemCapability` 中分别存在类似方法。

## 查询能力 {#querying-capabilities}

一旦我们在静态字段中有了 `BlockCapability`、`EntityCapability` 或 `ItemCapability` 对象，就可以查询能力。

对于实体和物品堆叠，可以用 `getCapability` 尝试查找某个能力的实现。如果结果为 `null`，则没有可用实现。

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

方块能力的使用略有不同，因为没有方块实体的方块也可以拥有能力。查询现在在 `level` 上执行，并额外提供要查询的 `pos` 位置参数：

```java
var object = level.getCapability(CAP, pos, context);
if (object != null) {
    // 使用 object
}
```

如果已知方块实体和/或方块状态，可以将它们传入以节省查询时间：

```java
var object = level.getCapability(CAP, pos, blockState, blockEntity, context);
if (object != null) {
    // 使用 object
}
```

举一个更具体的例子，下面展示如何从 `Direction.NORTH` 侧查询某个方块的 `ResourceHandler<ItemResource>` 能力：

```java
ResourceHandler<ItemResource> handler = level.getCapability(Capabilities.Item.BLOCK, pos, Direction.NORTH);
if (handler != null) {
    // 将 handler 用于某个与物品相关的操作。
}
```

## 方块能力缓存 {#block-capability-caching}

查询能力时，系统会在底层执行以下步骤：

1. 如果未提供方块实体和方块状态，则获取它们。
1. 获取已注册的能力提供器。（下文会进一步说明。）
1. 迭代提供器，并询问它们是否能提供该能力。
1. 某个提供器会返回一个能力实例，过程中可能会分配新对象。

该实现相当高效，但对于频繁执行的查询，例如每个游戏 tick 执行的查询，这些步骤可能占用大量服务端时间。`BlockCapabilityCache` 系统可以为经常在给定位置查询的能力提供显著加速。

:::tip
通常，`BlockCapabilityCache` 会创建一次，然后存储在执行频繁能力查询的对象字段中。具体何时何地存储缓存由你决定。
:::

要创建缓存，请调用 `BlockCapabilityCache.create`，并传入要查询的能力、关卡、位置和查询上下文。

```java
// 声明字段：
private BlockCapabilityCache<ResourceHandler<ItemResource>, @Nullable Direction> capCache;

// 稍后，例如在方块实体的 `onLoad` 中：
this.capCache = BlockCapabilityCache.create(
    Capabilities.Item.BLOCK, // 要缓存的能力
    level, // 关卡
    pos, // 目标位置
    Direction.NORTH // 上下文
);
```

随后通过 `getCapability()` 查询缓存：

```java
ResourceHandler<ItemResource> handler = this.capCache.getCapability();
if (handler != null) {
    // 将 handler 用于某个与物品相关的操作。
}
```

**缓存会由垃圾回收器自动清理，不需要注销它。**

也可以在能力对象发生变化时接收通知！这包括能力发生更改（`oldHandler != newHandler`）、变为不可用（`null`）或再次变为可用（不再是 `null`）。

此时创建缓存需要额外传入两个参数：

- 有效性检查，用于判断缓存是否仍有效。
    - 在最简单的方块实体字段用法中，`() -> !this.isRemoved()` 即可。
- 失效监听器，会在能力变化时调用。
    - 你可以在这里响应能力变化、移除或出现。

```java
// 在方块实体的 `onLoad` 中：
// 带可选失效监听器：
this.capCache = BlockCapabilityCache.create(
    Capabilities.Item.BLOCK, // 要缓存的能力
    level, // 关卡
    pos, // 目标位置
    Direction.NORTH, // 上下文
    () -> !this.isRemoved(), // 有效性检查（因为缓存可能比它所属的对象存活更久）
    () -> onCapInvalidate() // 失效监听器
);
```

## 方块能力失效 {#block-capability-invalidation}

:::info
失效只适用于方块能力。实体和物品堆叠能力不能缓存，也不需要失效。
:::

为了确保缓存能正确更新其存储的能力，**每当能力变化、出现或消失时，模组作者都必须调用 `level.invalidateCapabilities(pos)`**。

```java
// 每当能力变化、出现或消失时：
level.invalidateCapabilities(pos);
```

NeoForge 已经处理了区块加载/卸载和方块实体创建/移除等常见情况，但其他情况需要模组作者显式处理。例如，模组作者必须在以下情况使能力失效：

- 如果之前返回的能力不再有效。
- 如果提供能力的方块（没有方块实体）被放置或状态发生变化，通过重写 `onPlace` 处理。
- 如果提供能力的方块（没有方块实体）被移除，通过重写 `onRemove` 处理。

普通方块的示例请参阅 `ComposterBlock.java` 文件。

更多信息请参阅 [`IBlockCapabilityProvider`][block-cap-provider] 的 javadoc。

## 注册能力 {#registering-capabilities}

能力_提供器_才是最终提供能力的对象。能力提供器是一个函数，它可以返回能力实例，或者在无法提供该能力时返回 `null`。提供器特定于：

- 它所提供的给定能力，以及
- 它为之提供能力的方块实例、方块实体类型、实体类型或物品实例。

它们需要在 `RegisterCapabilitiesEvent` 中注册。

方块提供器通过 `registerBlock` 注册。例如：

```java
@SubscribeEvent // 在模组事件总线上
public static void registerCapabilities(RegisterCapabilitiesEvent event) {
    event.registerBlock(
        Capabilities.Item.BLOCK, // 要为其注册的能力
        (level, pos, state, be, side) -> <return the ResourceHandler<ItemResource>>,
        // 要注册到的方块
        MY_ITEM_HANDLER_BLOCK,
        MY_OTHER_ITEM_HANDLER_BLOCK
    );
}
```

一般来说，注册会特定于某些方块实体类型，因此也提供了 `registerBlockEntity` 辅助方法：

```java
event.registerBlockEntity(
    Capabilities.Item.BLOCK, // 要为其注册的能力
    MY_BLOCK_ENTITY_TYPE, // 要注册到的方块实体类型
    (myBlockEntity, side) -> myBlockEntity.myResourceHandlerForTheGivenSide
);
```

:::danger
如果方块或方块实体提供器之前返回的能力不再有效，**你必须通过调用 `level.invalidateCapabilities(pos)` 使缓存失效**。更多信息请参阅上面的[失效章节][invalidation]。
:::

实体注册类似，使用 `registerEntity`：

```java
event.registerEntity(
    Capabilities.Item.ENTITY, // 要为其注册的能力
    MY_ENTITY_TYPE, // 要注册到的实体类型
    (myEntity, v) -> myEntity.myResourceHandlerForTheGivenContext
);
```

物品注册也类似。注意，提供器会接收堆叠：

```java
event.registerItem(
    Capabilities.Item.ITEM, // 要为其注册的能力
    (stack, itemAccess) -> <return the ResourceHandler<ItemResource> for the itemStack>,
    // 要注册到的物品
    MY_ITEM,
    MY_OTHER_ITEM
);
```

## 为所有对象注册能力 {#registering-capabilities-for-all-objects}

如果出于某种原因你需要为所有方块、实体或物品注册提供器，就需要迭代对应的注册表，并为每个对象注册提供器。

例如，NeoForge 使用这个系统为所有 `BucketItem`（不包括子类）注册流体资源处理器能力：

```java
// 作为参考，你可以在 `CapabilityHooks` 类中找到这段代码。
for (Item item : BuiltInRegistries.ITEM) {
    if (item.getClass() == BucketItem.class) {
        event.registerItem(Capabilities.Fluid.ITEM, (stack, itemAccess) -> new BucketResourceHandler(itemAccess), item);
    }
}
```

提供器会按照注册顺序被询问是否能提供能力。如果你想在 NeoForge 已经为你的某个对象注册的提供器之前运行，请用更高优先级注册你的 `RegisterCapabilitiesEvent` 处理器。

例如：

```java
// 使用 HIGH 优先级，以便在 NeoForge 之前注册！
@SubscribeEvent(priority = EventPriority.HIGH) // 在模组事件总线上
public static void registerCapabilities(RegisterCapabilitiesEvent event) {
    event.registerItem(
        Capabilities.Fluid.ITEM,
        (stack, itemAccess) -> new BucketResourceHandler(itemAccess),
        // 要注册到的物品
        MY_CUSTOM_BUCKET
    );
}
```

NeoForge 自身注册的提供器列表请参阅 [`CapabilityHooks`][capability-hooks]。

[block-cap-provider]: https://github.com/neoforged/NeoForge/blob/26.1.x/src/main/java/net/neoforged/neoforge/capabilities/IBlockCapabilityProvider.java
[capability-hooks]: https://github.com/neoforged/NeoForge/blob/26.1.x/src/main/java/net/neoforged/neoforge/capabilities/CapabilityHooks.java
[energyhandler]: pathname:///docs/inventories/transactions#energy-handler
[invalidation]: #block-capability-invalidation
[itemaccess]: pathname:///docs/inventories/transactions#item-access
[resourcehandler]: pathname:///docs/inventories/transactions#resource-handlers
