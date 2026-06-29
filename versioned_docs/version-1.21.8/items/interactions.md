---
sidebar_position: 1
---
# 交互

本页旨在让玩家左键点击、右键点击或中键点击事物这一相当复杂且容易混淆的过程更容易理解，并说明应该在何处使用什么结果，以及为什么。

## `HitResult` {#hitresults}

为了确定玩家当前正在看什么，Minecraft 使用 `HitResult`。`HitResult` 在某种程度上等同于其他游戏引擎中的射线投射结果，最显著的是它包含一个 `#getLocation` 方法。

命中结果可以是三种类型之一，通过 `HitResult.Type` 枚举表示：`BLOCK`、`ENTITY` 或 `MISS`。类型为 `BLOCK` 的 `HitResult` 可以转换为 `BlockHitResult`，类型为 `ENTITY` 的 `HitResult` 可以转换为 `EntityHitResult`；这两种类型都会提供关于命中的[方块][block]或[实体][entity]的额外上下文。如果类型为 `MISS`，则表示既没有命中方块也没有命中实体，不应转换为任一子类。

在[物理客户端][physicalside]的每一帧，`Minecraft` 类都会更新并在 `hitResult` 字段中存储当前正在看的 `HitResult`。随后可通过 `Minecraft.getInstance().hitResult` 访问该字段。

## 左键点击物品 {#left-clicking-an-item}

- 检查主手中 [`ItemStack`][itemstack] 所需的所有[特性标志][featureflag]是否已启用。如果此检查失败，流程结束。
- 如果 `Player#cannotAttackWithItem`（它会检查攻击延迟和 `DataComponents#MINIMUM_ATTACK_CHARGE`）返回 false，流程结束。
- 使用左键和主手触发 `InputEvent.InteractionKeyMappingTriggered`。如果[事件][event]被[取消][cancel]，流程结束。
- 根据你正在看什么（使用 `Minecraft` 中的 [`HitResult`][hitresult]），会发生不同事情：
    - 如果你正持有带有某个 `DataComponents#PIERCING_WEAPON` 的物品：
        - 仅服务端：调用 `PiercingWeapon#attack`。
            - 使用 `ProjectileUtil#getHitEntitiesAlong` 获取所有满足以下条件的实体：
                - 位于攻击者交互范围和物品攻击范围（`DataComponents#ATTACK_RANGE`）内。
                - 不是无敌状态，且可被抛射物命中。
                - 不是同一载具的乘客。
            - 对每个实体调用 `LivingEntity#stabAttack`，如果目标成功受到伤害、被击退或被卸下，则返回 true：
                - 伤害来源通过 `ItemStack#getDamageSource` 获取。
                - 调用 [`Entity#hurtServer`][hurt]。
                - 如果穿刺武器造成击退，则调用 `LivingEntity#causeExtraKnockback`。
                - 如果穿刺武器命中时会卸下目标，且目标是乘客，则调用 `Entity#stopRiding`。
                - 如果目标是 `LivingEntity`，则调用 `ItemStack#hurtEnemy`。
                - 如果目标成功受到伤害，则应用 `EnchantmentHelper#doPostAttackEffects`。
                - 如果目标成功受到伤害、被击退或被卸下，则：
                    - 用目标实体调用 `LivingEntity#setLastHurtMob`。
                    - 调用 `LivingEntity#playAttackSound`。
        - 调用 `LivingEntity#onAttack`。
        - 调用 `LivingEntity#lungerForwardMaybe`。它会通过 `EnchantmentHelper#doLungeEffects` 应用突进效果。
        - 仅服务端：如果 `LivingEntity#stabAttack` 对至少一个目标返回 true，则调用 `PiercingWeapon#makeHitSound`。
        - 仅服务端：调用 `PiercingWeapon#makeSound`。
        - 调用 `LivingEntity#swing`。
    - 如果你正在看一个位于触及范围内的[实体][entity]：
        - 触发 `AttackEntityEvent`。如果事件被取消，流程结束。
        - 调用 `IItemExtension#onLeftClickEntity`。如果它返回 true，流程结束。
        - 在目标上调用 `Entity#isAttackable`。如果它返回 false，流程结束。
        - 在目标上调用 `Entity#skipAttackInteraction`。如果它返回 true，流程结束。
        - 如果目标位于 `minecraft:redirectable_projectile` 标签中（默认情况下是火球和风弹），且是 `Projectile` 的实例，则目标会被偏转，流程结束。
        - 实体基础伤害（`minecraft:attack_damage` [属性][attribute]的值）和附魔加成伤害会作为两个独立 float 计算。如果两者都为 0，流程结束。
            - 注意，这不包括主手物品的[属性修饰符][attributemodifier]，这些会在检查之后添加。
        - 来自主手物品的 `minecraft:attack_damage` 属性修饰符会添加到基础伤害。
        - 触发 `CriticalHitEvent`。如果事件的 `#isCriticalHit` 方法返回 true，基础伤害会乘以事件的 `#getDamageMultiplier` 方法返回的值；如果[若干条件][critical]通过，该值默认为 1.5，否则为 1.0，但可被事件修改。
        - 附魔加成伤害会添加到基础伤害，得到最终伤害值。
        - 触发 `SweepAttackEvent`。如果事件的 `isSweeping` 方法返回 true，玩家将执行横扫攻击。默认情况下，这会检查攻击冷却是否 > 90%、攻击是否不是暴击、玩家是否在地面上，以及移动速度是否不快于其 `minecraft:movement_speed` 属性值。
        - 调用 [`Entity#hurtOrSimulate`][hurt]。如果它返回 false，流程结束。
        - 如果目标是 `LivingEntity` 的实例，攻击强度大于 90%，玩家正在疾跑，并且经过附魔修改后的 `minecraft:attack_knockback` 属性值大于 0，则调用 `LivingEntity#knockback`。
            - 在该方法内，会触发 `LivingKnockBackEvent`。如果事件被取消，则不会应用击退。
        - 玩家会根据 `SweepAttackEvent#isSweeping` 对附近 `LivingEntity` 执行横扫攻击。
            - 在该方法内，如果实体位于玩家触及范围内且 `Entity#hurtServer` 返回 true，则会再次调用 `LivingEntity#knockback`，进而再次触发 `LivingKnockBackEvent`。
        - 调用 `Item#hurtEnemy`。这可用于攻击后效果。例如，如果适用，重锤会在这里把玩家发射回空中。
        - 调用 `Item#postHurtEnemy`。耐久损伤会在这里应用。
            - 如果耐久归零，使堆叠变为 `ItemStack#EMPTY`，则触发 `PlayerDestroyItemEvent`。
    - 如果你正在看一个位于触及范围内的[方块][block]：
        - 启动[方块破坏子流程][blockbreak]。
    - 否则：
        - 触发 `PlayerInteractEvent.LeftClickEmpty`。

## 右键点击物品 {#right-clicking-an-item}

在右键点击流程中，会调用许多返回两种结果类型之一（见下文）的方法。如果返回显式成功或显式失败，大多数这些方法都会取消流程。为了可读性，从现在开始，这种“显式成功或显式失败”会被称为“确定结果”。

- 使用右键和主手触发 `InputEvent.InteractionKeyMappingTriggered`。如果[事件][event]被[取消][cancel]，流程结束。
- 检查若干情况，例如你没有处于旁观模式，或主手中 [`ItemStack`][itemstack] 所需的所有[特性标志][featureflag]已启用。如果至少一个检查失败，流程结束。
- 根据你正在看什么（使用 `Minecraft` 中的 [`HitResult`][hitresult]），会发生不同事情：
    - 如果你正在看一个位于触及范围内且未处于世界边界外的[实体][entity]：
        - 触发 `PlayerInteractEvent.EntityInteractSpecific`。如果事件被取消，流程结束。
        - 会**在你正在看的实体上**调用 `Entity#interactAt`。如果它返回确定结果，流程结束。
            - 如果你想为自己的实体添加行为，请重写该方法。如果你想为原版实体添加行为，请使用事件。
        - 如果实体打开一个界面（例如村民交易 GUI 或箱子矿车 GUI），流程结束。
        - 触发 `PlayerInteractEvent.EntityInteract`。如果事件被取消，流程结束。
        - 会**在你正在看的实体上**调用 `Entity#interact`。如果它返回确定结果，流程结束。
            - 如果你想为自己的实体添加行为，请重写该方法。如果你想为原版实体添加行为，请使用事件。
            - 对于 [`Mob`][livingentity]，`Entity#interact` 的重写会处理拴绳，以及当主手中的 `ItemStack` 是刷怪蛋时生成幼体之类的事情，然后把特定于生物的处理委托给 `Mob#mobInteract`。`Entity#interact` 的结果规则在这里同样适用。
        - 如果你正在看的实体是 `LivingEntity`，会在主手中的 `ItemStack` 上调用 `Item#interactLivingEntity`。如果它返回确定结果，流程结束。
    - 如果你正在看一个位于触及范围内且未处于世界边界外的[方块][block]：
        - 触发 `PlayerInteractEvent.RightClickBlock`。如果事件被取消，流程结束。你也可以在此事件中特别只拒绝方块使用或物品使用。
        - 调用 `IItemExtension#onItemUseFirst`。如果它返回确定结果，流程结束。
        - 如果 `IItemExtension#doesSneakBypassUse` 返回 false，且事件没有拒绝方块使用，则触发 `UseItemOnBlockEvent`。如果事件被取消，则使用取消结果。否则，调用 `BlockBehaviour#useItemOn`。如果它返回确定结果，流程结束。
        - 如果 `InteractionResult` 是 `TryEmptyHandInteraction` 的实例（例如 `TRY_WITH_EMPTY_HAND`），且执行手是主手，则调用 `BlockBehaviour#useWithoutItem`。如果它返回确定结果，流程结束。
        - 如果事件没有拒绝物品使用，则调用 `Item#useOn`。如果它返回确定结果，流程结束。
     - 否则：
        - 触发 `PlayerInteractEvent.RightClickEmpty`。
- 触发 `PlayerInteractEvent.RightClickItem`。如果事件被取消，流程结束。
- 调用 `Item#use`。
    - 如果 `InteractionResult` 是 `Success` 的实例（例如 `SUCCESS`），则 `ItemStack` 会被更改为 `Success#heldItemTransformedTo`。
- 如果当前堆叠与原始堆叠不匹配，且新堆叠为空，则触发 `PlayerDestroyItemEvent`。
- 上述过程会第二次运行，这次使用副手而不是主手。

### `InteractionResult` {#interactionresult}

`InteractionResult` 是一个 sealed interface，表示物品或空手与某个对象（例如实体、方块等）之间某次交互的结果。该接口分为四个 record，其中有六种潜在默认状态。

首先是 `InteractionResult.Success`，它表示操作应被视为成功，并结束流程。成功状态有两个参数：`SwingSource`，表示实体是否应在对应[逻辑端][side]挥手；以及 `InteractionResult.ItemContext`，它保存该交互是否由手持物品引起，以及手持物品在使用后转换成了什么。挥手来源由默认状态之一决定：`InteractionResult#SUCCESS` 表示客户端挥手，`InteractionResult#SUCCESS_SERVER` 表示服务端挥手，`InteractionResult#CONSUME` 表示不挥手。如果 `ItemStack` 发生变化，会通过 `Success#heldItemTransformedTo` 设置物品上下文；如果手持物品与对象之间没有交互，则使用 `withoutItem`。默认设置表示存在物品交互，但没有转换。

```java
// 位于某个返回交互结果的方法中

// 手中物品会变成苹果
return InteractionResult.SUCCESS.heldItemTransformedTo(new ItemStack(Items.APPLE));
```

:::note
`SUCCESS` 和 `SUCCESS_SERVER` 通常永远不应在同一个方法中使用。如果客户端有足够信息来确定何时挥手，则应始终使用 `SUCCESS`。否则，如果它依赖客户端上不存在的服务端信息，则应使用 `SUCCESS_SERVER`。
:::

然后是 `InteractionResult.Fail`，由 `InteractionResult#FAIL` 实现，表示操作应被视为失败，不允许发生进一步交互。流程会结束。它可以在任何地方使用，但在 `Item#useOn` 和 `Item#use` 之外应谨慎使用。很多情况下，使用 `InteractionResult#PASS` 更合理。

最后是 `InteractionResult.Pass` 和 `InteractionResult.TryWithEmptyHandInteraction`，分别由 `InteractionResult#PASS` 和 `InteractionResult#TRY_WITH_EMPTY_HAND` 实现。这些 record 表示操作既不应被视为成功，也不应被视为失败，流程应继续。除了返回 `TRY_WITH_EMPTY_HAND` 的 `BlockBehaviour#useItemOn` 之外，`PASS` 是所有 `InteractionResult` 方法的默认行为。更具体地说，如果 `BlockBehaviour#useItemOn` 返回任何不是 `TRY_WITH_EMPTY_HAND` 的结果，无论物品是否在主手，`BlockBehaviour#useWithoutItem` 都不会被调用。

有些方法有特殊行为或要求，会在下面各章解释。

#### `Item#useOn` {#itemuseon}

如果你希望操作被视为成功，但不希望手臂挥动或授予 `ITEM_USED` 统计点，请使用 `InteractionResult#CONSUME` 并调用 `#withoutItem`。

```java
// 在 Item#useOn 中
return InteractionResult.CONSUME.withoutItem();
```

#### `Item#use` {#itemuse}

这是唯一会使用 `Success` 变体（`SUCCESS`、`SUCCESS_SERVER`、`CONSUME`）中转换后 `ItemStack` 的地方。如果 `Success#heldItemTransformedTo` 设置的结果 `ItemStack` 发生了变化，它会替换本次使用开始时的 `ItemStack`。

`Item#use` 的默认实现是：当物品可食用（拥有 `DataComponents#CONSUMABLE`）且玩家可以吃该物品（因为饥饿，或因为该物品总是可食用）时，返回 `InteractionResult#CONSUME`；当物品可食用（拥有 `DataComponents#CONSUMABLE`）但玩家不能吃该物品时，返回 `InteractionResult#FAIL`。如果物品可装备（拥有 `DataComponents#EQUIPPABLE`），则在与手持物品交换并用交换后的物品替换手持物品时（通过 `heldItemTransformedTo`）返回 `InteractionResult#SUCCESS`；如果护甲上的附魔拥有 `EnchantmentEffectComponents#PREVENT_ARMOR_CHANGE` 组件，则返回 `InteractionResult#FAIL`。如果物品可以格挡攻击（拥有 `DataComponents#BLOCKS_ATTACKS`），则先调用 `Item#startUsingItem`，再返回 `InteractionResult#CONSUME`。否则返回 `InteractionResult#PASS`。

在考虑主手时在这里返回 `InteractionResult#FAIL` 会阻止副手行为运行。如果你希望副手行为运行（通常你会希望如此），请改为返回 `InteractionResult#PASS`。

## 中键点击 {#middle-clicking}

- 如果 `Minecraft.getInstance().hitResult` 中的 [`HitResult`][hitresult] 为 null 或类型为 `MISS`，流程结束。
- 使用左键和主手触发 `InputEvent.InteractionKeyMappingTriggered`。如果[事件][event]被[取消][cancel]，流程结束。
- 根据你正在看什么（使用 `Minecraft.getInstance().hitResult` 中的 `HitResult`），会发生不同事情：
    - 如果你正在看一个位于触及范围内的[实体][entity]：
        - 如果 `Entity#isPickable` 返回 false，流程结束。
        - 如果 `Player#isWithinEntityInteractionRange` 返回 false，流程结束。
        - 调用 `Entity#getPickResult`。如果存在与结果 `ItemStack` 匹配的快捷栏槽位，则将其设为活动槽位。否则，如果玩家处于创造模式，则将结果 `ItemStack` 添加到玩家物品栏。
            - 默认情况下，该方法会转发到 `Entity#getPickResult`，模组作者可以重写它。
    - 如果你正在看一个位于触及范围内的[方块][block]：
        - 如果 `Player#isWithinBlockInteractionRange` 返回 false，流程结束。
        - 调用 `IBlockExtension#getCloneItemStack`（默认委托给 `BlockBehaviour#getCloneItemStack`），并将其作为“选中”的 `ItemStack`。
            - 默认情况下，它返回 `Block` 的 `Item` 表示。
        - 如果按住 Control 键，玩家处于创造模式，并且目标方块拥有 [`BlockEntity`][blockentity]：
            - 通过 `BlockEntity#saveCustomOnly` 获取 `BlockEntity` 的数据
                - 作为后处理步骤调用 `BlockEntity#removeComponentsFromTag`。
            - 将 `BlockEntity` 的数据通过 `DataComponents#BLOCK_ENTITY_DATA` 添加到“选中”的 `ItemStack`。
        - 如果存在与“选中”的 `ItemStack` 匹配的快捷栏槽位，则将其设为活动槽位。否则，如果玩家处于创造模式，则将“选中”的 `ItemStack` 添加到玩家物品栏。

[attribute]: ../entities/attributes.md
[attributemodifier]: ../entities/attributes.md#attribute-modifiers
[block]: ../blocks/index.md
[blockbreak]: ../blocks/index.md#breaking-a-block
[blockentity]: ../blockentities/index.md
[cancel]: ../concepts/events.md#cancellable-events
[critical]: https://minecraft.wiki/w/Damage#Critical_hit
[effect]: mobeffects.md
[entity]: ../entities/index.md
[event]: ../concepts/events.md
[featureflag]: ../advanced/featureflags.md
[hitresult]: #hitresults
[hurt]: ../entities/index.md#damaging-entities
[itemstack]: index.md#itemstacks
[itemuseon]: #itemuseon
[livingentity]: ../entities/livingentity.md
[physicalside]: ../concepts/sides.md#the-physical-side
[side]: ../concepts/sides.md#the-logical-side
