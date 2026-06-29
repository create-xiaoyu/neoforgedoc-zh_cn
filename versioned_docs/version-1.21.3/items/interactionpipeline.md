---
sidebar_position: 1
---
# 交互流程 {#the-interaction-pipeline}

本页旨在让玩家右键点击事物时那套相当复杂且容易混淆的流程更容易理解，同时说明应该在哪里使用哪种结果，以及为什么。

## 我右键点击时会发生什么？ {#what-happens-when-i-right-click}

当你在世界中的任意位置右键点击时，会根据你当前看向的对象，以及你手中的 `ItemStack` 发生一系列事情。若干方法会被调用，并返回两种结果类型之一（见下文）。如果这些方法中的大多数返回了明确成功或明确失败，流程就会被取消。为了便于阅读，从现在开始，这种“明确成功或明确失败”会被称为“确定结果”。

- 使用鼠标右键和主手触发 `InputEvent.InteractionKeyMappingTriggered`。如果事件被取消，流程结束。
- 检查若干条件，例如你不处于旁观者模式，或主手 `ItemStack` 所需的所有 feature flag 都已启用。如果至少有一项检查失败，流程结束。
- 根据你看向的对象不同，会发生不同事情：
    - 如果你看向的是一个在可触及范围内、且没有位于世界边界外的实体：
        - 触发 `PlayerInteractEvent.EntityInteractSpecific`。如果事件被取消，流程结束。
        - 会在**你看向的实体上**调用 `Entity#interactAt`。如果它返回确定结果，流程结束。
            - 如果你想为自己的实体添加行为，重写此方法。如果你想为原版实体添加行为，使用事件。
        - 如果实体打开了一个界面（例如村民交易 GUI 或箱子矿车 GUI），流程结束。
        - 触发 `PlayerInteractEvent.EntityInteract`。如果事件被取消，流程结束。
        - 会在**你看向的实体上**调用 `Entity#interact`。如果它返回确定结果，流程结束。
            - 如果你想为自己的实体添加行为，重写此方法。如果你想为原版实体添加行为，使用事件。
            - 对于 `Mob`，`Entity#interact` 的重写会处理拴绳、当主手 `ItemStack` 是刷怪蛋时生成幼年实体等事项，然后把特定于 mob 的处理转交给 `Mob#mobInteract`。这里同样适用 `Entity#interact` 的结果规则。
        - 如果你看向的实体是 `LivingEntity`，会在主手 `ItemStack` 上调用 `Item#interactLivingEntity`。如果它返回确定结果，流程结束。
    - 如果你看向的是一个在可触及范围内、且没有位于世界边界外的方块：
        - 触发 `PlayerInteractEvent.RightClickBlock`。如果事件被取消，流程结束。你也可以在此事件中只专门拒绝方块使用或物品使用。
        - 调用 `IItemExtension#onItemUseFirst`。如果它返回确定结果，流程结束。
        - 如果玩家没有潜行且事件没有拒绝方块使用，则触发 `UseItemOnBlockEvent`。如果事件被取消，使用取消结果。否则调用 `Block#useItemOn`。如果它返回确定结果，流程结束。
        - 如果 `InteractionResult` 为 `TRY_WITH_EMPTY_HAND`，且执行用手是主手，则调用 `Block#useWithoutItem`。如果它返回确定结果，流程结束。
        - 如果事件没有拒绝物品使用，则调用 `Item#useOn`。如果它返回确定结果，流程结束。
- 调用 `Item#use`。如果它返回确定结果，流程结束。
- 上述流程会再运行第二次，这次使用副手而不是主手。

## `InteractionResult`

`InteractionResult` 是一个 sealed interface，表示物品或空手与某个对象（例如实体、方块等）之间某次交互的结果。该接口分为四个 record，并有六种可能的默认状态。

首先是 `InteractionResult.Success`，它表示操作应被视为成功，并结束流程。成功状态有两个参数：`SwingSource` 表示实体是否应在对应[逻辑侧][side]挥手；`InteractionResult.ItemContext` 保存该交互是否由手持物品引起，以及手持物品在使用后转换成了什么。挥手来源由默认状态之一决定：`InteractionResult#SUCCESS` 表示客户端挥手，`InteractionResult#SUCCESS_SERVER` 表示服务端挥手，`InteractionResult#CONSUME` 表示不挥手。如果 `ItemStack` 发生变化，则通过 `Success#heldItemTransformedTo` 设置物品上下文；如果手持物品与对象之间没有发生交互，则通过 `withoutItem` 设置。默认状态表示发生了物品交互，但没有转换。

```java
// 在某个返回 interaction result 的方法中

// 手中的物品会变成一个苹果
return InteractionResult.SUCCESS.heldItemTransformedTo(new ItemStack(Items.APPLE));
```

:::note
通常不应在同一个方法中同时使用 `SUCCESS` 和 `SUCCESS_SERVER`。如果客户端有足够信息判断何时挥手，就应始终使用 `SUCCESS`。否则，如果它依赖客户端不存在的服务端信息，则应使用 `SUCCESS_SERVER`。
:::

然后是 `InteractionResult.Fail`，由 `InteractionResult#FAIL` 实现，表示操作应被视为失败，并且不允许继续发生其他交互。流程会结束。它可以在任何地方使用，但在 `Item#useOn` 和 `Item#use` 之外应谨慎使用。很多情况下，使用 `InteractionResult#PASS` 更合理。

最后是 `InteractionResult.Pass` 和 `InteractionResult.TryWithEmptyHandInteraction`，分别由 `InteractionResult#PASS` 和 `InteractionResult#TRY_WITH_EMPTY_HAND` 实现。这些 record 表示操作不应被视为成功，也不应被视为失败，并且流程应继续。除 `BlockBehaviour#useItemOn` 之外，`PASS` 是所有 `InteractionResult` 方法的默认行为；`BlockBehaviour#useItemOn` 默认返回 `TRY_WITH_EMPTY_HAND`。更具体地说，如果 `BlockBehaviour#useItemOn` 返回的不是 `TRY_WITH_EMPTY_HAND`，那么无论物品是否在主手中，都不会调用 `BlockBehaviour#useWithoutItem`。

一些方法具有特殊行为或要求，会在下面的小节中说明。

## `Item#useOn`

如果你希望操作被视为成功，但不希望手臂挥动，也不希望授予 `ITEM_USED` 统计点数，请使用 `InteractionResult#CONSUME` 并调用 `#withoutItem`。

```java
// 在 Item#useOn 中
return InteractionResult.CONSUME.withoutItem();
```

## `Item#use`

这是唯一会使用 `Success` 变体（`SUCCESS`、`SUCCESS_SERVER`、`CONSUME`）中已转换 `ItemStack` 的地方。如果 `Success#heldItemTransformedTo` 设置的生成 `ItemStack` 发生了变化，它会替换发起使用时的那个 `ItemStack`。

`Item#use` 的默认实现会在物品可食用（具有 `DataComponents#CONSUMABLE`）且玩家可以食用该物品时（因为玩家饥饿，或因为物品始终可食用）返回 `InteractionResult#CONSUME`；在物品可食用（具有 `DataComponents#CONSUMABLE`）但玩家不能食用时返回 `InteractionResult#FAIL`。如果物品可装备（具有 `DataComponents#EQUIPPABLE`），那么交换时会返回 `InteractionResult#SUCCESS`，并用交换后的物品替换手持物品（通过 `heldItemTransformedTo`）；如果盔甲上的附魔具有 `EnchantmentEffectComponents#PREVENT_ARMOR_CHANGE` 组件，则返回 `InteractionResult#FAIL`。否则返回 `InteractionResult#PASS`。

在考虑主手时，如果这里返回 `InteractionResult#FAIL`，会阻止副手行为运行。如果你希望副手行为运行（通常你会希望如此），请改为返回 `InteractionResult#PASS`。

[itemuseon]: #itemuseon
[side]: ../concepts/sides.md#the-logical-side
