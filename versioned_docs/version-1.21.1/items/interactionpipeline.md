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
        - 如果 `ItemInteractionResult` 为 `PASS_TO_DEFAULT_BLOCK_INTERACTION`，且执行用手是主手，则调用 `Block#useWithoutItem`。如果它返回确定结果，流程结束。
        - 如果事件没有拒绝物品使用，则调用 `Item#useOn`。如果它返回确定结果，流程结束。
- 调用 `Item#use`。如果它返回确定结果，流程结束。
- 上述流程会再运行第二次，这次使用副手而不是主手。

## 结果类型 {#result-types}

结果有三种不同类型：`InteractionResult`、`ItemInteractionResult` 和 `InteractionResultHolder<T>`。大多数情况下使用 `InteractionResult`，只有 `Item#use` 使用 `InteractionResultHolder<ItemStack>`，也只有 `BlockBehaviour#useItemOn` 和 `CauldronInteraction#interact` 使用 `ItemInteractionResult`。

`InteractionResult` 是一个包含五个值的枚举：`SUCCESS`、`CONSUME`、`CONSUME_PARTIAL`、`PASS` 和 `FAIL`。此外，还有 `InteractionResult#sidedSuccess` 方法，它会在服务端返回 `SUCCESS`，在客户端返回 `CONSUME`。

`InteractionResultHolder<T>` 是对 `InteractionResult` 的包装，会为 `T` 添加额外上下文。`T` 可以是任何东西，但在 99.99% 的情况下，它都是 `ItemStack`。`InteractionResultHolder<T>` 为枚举值提供包装方法（`#success`、`#consume`、`#pass` 和 `#fail`），也提供 `#sidedSuccess`，它会在服务端调用 `#success`，在客户端调用 `#consume`。

`ItemInteractionResult` 是专门用于物品被用于方块时、与 `InteractionResult` 平行的一套结果。它是一个包含六个值的枚举：`SUCCESS`、`CONSUME`、`CONSUME_PARTIAL`、`PASS_TO_DEFAULT_BLOCK_INTERACTION`、`SKIP_DEFAULT_BLOCK_INTERACTION` 和 `FAIL`。每个 `ItemInteractionResult` 都可以通过 `#result` 映射到一个 `InteractionResult`；`PASS_TO_DEFAULT_BLOCK_INTERACTION` 和 `SKIP_DEFAULT_BLOCK_INTERACTION` 都表示 `InteractionResult#PASS`。类似地，`ItemInteractionResult` 也存在 `#sidedSucess`。

一般来说，不同值的含义如下：

- 如果操作应被视为成功，并且你想让手臂挥动，应使用 `InteractionResult#sidedSuccess`（或在需要时使用 `InteractionResultHolder#sidedSuccess` / `ItemInteractionResult#sidedSucess`）。流程会结束。
- 如果操作应被视为成功，并且你想让手臂挥动，但只在一侧如此，应使用 `InteractionResult#SUCCESS`（或在需要时使用 `InteractionResultHolder#success` / `ItemInteractionResult#SUCCESS`）。只有当你出于某种原因想在另一个逻辑侧返回不同值时才使用它。流程会结束。
- 如果操作应被视为成功，但你不想让手臂挥动，应使用 `InteractionResult#CONSUME`（或在需要时使用 `InteractionResultHolder#consume` / `ItemInteractionResult#CONSUME`）。流程会结束。
- `InteractionResult#CONSUME_PARTIAL` 与 `InteractionResult#CONSUME` 基本相同，唯一差别在于它在 [`Item#useOn`][itemuseon] 中的用法。
    - `ItemInteractionResult#CONSUME_PARTIAL` 在 `BlockBehaviour#useItemOn` 中的用法也类似。
- 如果物品功能应被视为失败，并且不应再执行进一步交互，应使用 `InteractionResult.FAIL`（或在需要时使用 `InteractionResultHolder#fail` / `ItemInteractionResult#FAIL`）。流程会结束。它可以在任何地方使用，但在 `Item#useOn` 和 `Item#use` 之外应谨慎使用。很多情况下，使用 `InteractionResult.PASS` 更合理。
- 如果操作不应被视为成功，也不应被视为失败，应使用 `InteractionResult.PASS`（或在需要时使用 `InteractionResultHolder#pass`）。流程会继续。这是默认行为（除非另有说明）。
    - `ItemInteractionResult#PASS_TO_DEFAULT_BLOCK_INTERACTION` 允许为主手调用 `BlockBehaviour#useWithoutItem`，而 `#SKIP_DEFAULT_BLOCK_INTERACTION` 会完全阻止该方法执行。`#PASS_TO_DEFAULT_BLOCK_INTERACTION` 是默认行为（除非另有说明）。

一些方法具有特殊行为或要求，会在下面的小节中说明。

## `IItemExtension#onItemUseFirst`

`InteractionResult#sidedSuccess` 和 `InteractionResult.CONSUME` 在这里没有效果。这里只应使用 `InteractionResult.SUCCESS`、`InteractionResult.FAIL` 或 `InteractionResult.PASS`。

## `Item#useOn`

如果你希望操作被视为成功，但不希望手臂挥动，也不希望授予 `ITEM_USED` 统计点数，请使用 `InteractionResult.CONSUME_PARTIAL`。

## `Item#use`

这是唯一一个返回类型为 `InteractionResultHolder<ItemStack>` 的实例。如果 `InteractionResultHolder<ItemStack>` 中生成的 `ItemStack` 发生了变化，它会替换发起使用时的那个 `ItemStack`。

`Item#use` 的默认实现会在物品可食用且玩家可以食用该物品时（因为玩家饥饿，或因为物品始终可食用）返回 `InteractionResultHolder#consume`；在物品可食用但玩家不能食用时返回 `InteractionResultHolder#fail`；如果物品不可食用则返回 `InteractionResultHolder#pass`。

在考虑主手时，如果这里返回 `InteractionResultHolder#fail`，会阻止副手行为运行。如果你希望副手行为运行（通常你会希望如此），请改为返回 `InteractionResultHolder#pass`。

[itemuseon]: #itemuseon
