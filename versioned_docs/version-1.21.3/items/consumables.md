---
sidebar_position: 3
---
# 消耗品

消耗品是可以在一段时间内使用，并在过程中被“消耗”的[物品][item]。Minecraft 中任何可以吃或喝的东西，本质上都是某种消耗品。

## `Consumable` 数据组件 {#the-consumable-data-component}

任何可以被消耗的物品都拥有 [`DataComponents#CONSUMABLE` 组件][datacomponent]。底层 record `Consumable` 定义了物品如何被消耗，以及消耗后应用哪些效果。

`Consumable` 可以通过直接调用 record 构造器创建，也可以通过 `Consumable#builder` 创建；后者会为每个字段设置默认值，完成后调用 `build`：

- `consumeSeconds` - 一个 `float`，表示完全消耗该物品所需的秒数。经过指定时间后会调用 `Item#finishUsingItem`。默认为 1.6 秒，即 32 tick。
- `animation` - 设置使用物品时播放的 [`ItemUseAnimation`][animation]。默认为 `ItemUseAnimation#EAT`。
- `sound` - 设置消耗物品时播放的 [`SoundEvent`][sound]。它必须是 `Holder` 实例。默认为 `SoundEvents#GENERIC_EAT`。
    - 如果某个原版实例不是 `Holder<SoundEvent>`，可以通过调用 `BuiltInRegistries.SOUND_EVENT.wrapAsHolder(soundEvent)` 获取包装后的 `Holder` 版本。
- `soundAfterConsume` - 设置物品消耗完成后播放的 [`SoundEvent`][sound]。这会委托给 [`PlaySoundConsumeEffect`][consumeeffect]。
- `hasConsumeParticles` - 为 `true` 时，每四 tick 生成一次物品[粒子][particles]，并在物品完全消耗时生成一次。默认为 `true`。
- `onConsume` - 添加一个 [`ConsumeEffect`][consumeeffect]，在物品通过 `Item#finishUsingItem` 完全消耗后应用。

原版在其 `Consumables` 类中提供了一些消耗品，例如用于[食物][food]物品的 `#defaultFood`，以及用于[药水][potions]和牛奶桶的 `#defaultDrink`。

可以通过调用 `Item.Properties#component` 添加 `Consumable` 组件：

```java
// 假设存在某个 DeferredRegister.Items ITEMS
public static final DeferredItem<Item> CONSUMABLE = ITEMS.registerSimpleItem(
    "consumable",
    props -> props.component(
        DataComponents.CONSUMABLE,
        Consumable.builder()
            // 花费 2 秒，即 40 tick 来消耗
            .consumeSeconds(2f)
            // 设置消耗时播放的动画
            .animation(ItemUseAnimation.BLOCK)
            // 消耗期间每 tick 播放声音
            .sound(SoundEvents.ARMOR_EQUIP_CHAIN)
            // 消耗完成后播放声音
            .soundAfterConsume(SoundEvents.BREEZE_WIND_CHARGE_BURST)
            // 进食时不显示粒子
            .hasConsumeParticles(false)
            .onConsume(
                // 消耗完成后，有 30% 概率应用效果
                new ApplyStatusEffectsConsumeEffect(new MobEffectInstance(MobEffects.HUNGER, 600, 0), 0.3F)
            )
            // 可以有多个
            .onConsume(
                // 在 50 方块半径内随机传送实体
                new TeleportRandomlyConsumeEffect(100f)
            )
            .build()
    )
);
```

### `ConsumeEffect` {#consumeeffect}

当消耗品完成使用后，你可能想触发某种逻辑，例如添加药水效果。这些逻辑由 `ConsumeEffect` 处理，并通过调用 `Consumable.Builder#onConsume` 添加到 `Consumable`。

原版效果列表可以在 `ConsumeEffect` 中找到。

每个 `ConsumeEffect` 都有两个方法：`getType` 指定注册对象 `ConsumeEffect.Type`；`apply` 在物品完全消耗后被调用。`apply` 接收三个参数：消耗实体所在的 `Level`、调用消耗品时使用的 `ItemStack`，以及正在消耗该对象的 `LivingEntity`。当效果成功应用时，该方法返回 `true`；如果失败则返回 `false`。

可以通过实现接口，并把带有关联 `MapCodec` 和 `StreamCodec` 的 `ConsumeEffect.Type` [注册][registering]到 `BuiltInRegistries#CONSUME_EFFECT_TYPE` 来创建 `ConsumeEffect`：

```java
public record UsePortalConsumeEffect(ResourceKey<Level> level)
    implements ConsumeEffect, Portal {

    @Override
    public boolean apply(Level level, ItemStack stack, LivingEntity entity) {
        if (entity.canUsePortal(false)) {
            entity.setAsInsidePortal(this, entity.blockPosition());

            // 可以成功使用传送门
            return true;
        }

        // 不能使用传送门
        return false;
    }

    @Override
    public ConsumeEffect.Type<? extends ConsumeEffect> getType() {
        // 设置为已注册对象
        return USE_PORTAL.get();
    }

    @Override
    @Nullable
    public TeleportTransition getPortalDestination(ServerLevel level, Entity entity, BlockPos pos) {
        // 设置传送位置
    }
}

// 在某个注册类中
// 假设存在某个 DeferredRegister<ConsumeEffect.Type<?>> CONSUME_EFFECT_TYPES
public static final Supplier<ConsumeEffect.Type<UsePortalConsumeEffect>> USE_PORTAL =
    CONSUME_EFFECT_TYPES.register("use_portal", () -> new ConsumeEffect.Type<>(
        ResourceKey.codec(Registries.DIMENSION).optionalFieldOf("dimension")
            .xmap(UsePortalConsumeEffect::new, UsePortalConsumeEffect::level),
        ResourceKey.streamCodec(Registries.DIMENSION)
            .map(UsePortalConsumeEffect::new, UsePortalConsumeEffect::level)
    ));

// 对于某个正在添加 CONSUMABLE 组件的 Item.Properties
Consumable.builder()
    .onConsume(
        new UsePortalConsumeEffect(Level.END)
    )
    .build();
```

### `ItemUseAnimation` {#itemuseanimation}

`ItemUseAnimation` 在功能上是一个 enum，除了 id 和名称之外不定义任何内容。它的用途被硬编码到第一人称的 `ItemHandRenderer#renderArmWithItem` 和第三人称的 `AvatarRenderer#getArmPose` 中。因此，简单创建一个新的 `ItemUseAnimation` 只会像 `ItemUseAnimation#NONE` 一样工作。

要应用某种动画，你需要为第一人称实现 `IClientItemExtensions#applyForgeHandTransform`，和/或为第三人称渲染实现 `IClientItemExtensions#getArmPose`。

#### 创建 `ItemUseAnimation` {#creating-the-itemuseanimation}

首先，让我们创建一个新的 `ItemUseAnimation`。这通过[可扩展枚举][extensibleenum]系统完成：

```json5
{
    "entries": [
        {
            "enum": "net/minecraft/world/item/ItemUseAnimation",
            "name": "EXAMPLEMOD_ITEM_USE_ANIMATION",
            "constructor": "(ILjava/lang/String;)V",
            "parameters": [
                // id，应始终为 -1
                -1,
                // 名称，应是唯一标识符
                "examplemod:item_use_animation"
            ]
        }
    ]
}
```

然后可以通过 `valueOf` 获取枚举常量：

```java
public static final ItemUseAnimation EXAMPLE_ANIMATION = ItemUseAnimation.valueOf("EXAMPLEMOD_ITEM_USE_ANIMATION");
```

接下来，我们就可以开始应用变换了。为此，必须创建新的 `IClientItemExtensions`，实现所需方法，并在 [**模组事件总线**][modbus]上通过 `RegisterClientExtensionsEvent` 注册它：

```java
public class ConsumableClientItemExtensions implements IClientItemExtensions {
    // 在这里实现方法
}

// 在某个事件处理器类中
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerClientExtensions(RegisterClientExtensionsEvent event) {
    event.registerItem(
        // 物品扩展实例
        new ConsumableClientItemExtensions(),
        // 使用它的物品 vararg
        CONSUMABLE
    )
}
```

#### 第一人称 {#first-person}

所有消耗品都有的第一人称变换，通过 `IClientItemExtensions#applyForgeHandTransform` 实现：

```java
public class ConsumableClientItemExtensions implements IClientItemExtensions {

    // ...

    @Override
    public boolean applyForgeHandTransform(
        PoseStack poseStack, LocalPlayer player, HumanoidArm arm, ItemStack itemInHand,
        float partialTick, float equipProcess, float swingProcess
    ) {
        // 我们首先需要检查物品是否正在使用，并且是否拥有我们的动画
        HumanoidArm usingArm = entity.getUsedItemHand() == InteractionHand.MAIN_HAND
            ? entity.getMainArm()
            : entity.getMainArm().getOpposite();
        if (
            entity.isUsingItem() && entity.getUseItemRemainingTicks() > 0
            && usingArm == arm && itemInHand.getUseAnimation() == EXAMPLE_ANIMATION
        ) {
            // 对 pose stack 应用变换（translate、scale、mulPose）
            // ...
            return true;
        }

        // 什么也不做
        return false;
    }
}
```

#### 第三人称 {#third-person}

除 `EAT` 和 `DRINK` 之外所有动画都有特殊逻辑的第三人称变换，通过 `IClientItemExtensions#getArmPose` 实现，其中 `HumanoidModel.ArmPose` 也可以扩展以用于自定义变换。

由于 `ArmPose` 的构造器一部分需要 lambda，因此必须使用 `EnumProxy` 引用：

```json5
{
    "entries": [
        {
            "name": "EXAMPLEMOD_ITEM_USE_ANIMATION",
            // ...
        },
        {
            "enum": "net/minecraft/client/model/HumanoidModel$ArmPose",
            "name": "EXAMPLEMOD_ARM_POSE",
            "constructor": "(ZLnet/neoforged/neoforge/client/IArmPoseTransformer;)V",
            "parameters": {
                // 指向代理所在的类
                // 应独立放置，因为这是仅客户端类
                "class": "example/examplemod/client/MyClientEnumParams",
                // enum proxy 的字段名称
                "field": "CUSTOM_ARM_POSE"
            }
        }
    ]
}
```

```java
// 创建 enum 参数
public class MyClientEnumParams {
    public static final EnumProxy<HumanoidModel.ArmPose> CUSTOM_ARM_POSE = new EnumProxy<>(
        HumanoidModel.ArmPose.class,
        // 该姿势是否使用双臂
        false,
        // 副手位置是否应受模型姿势影响
        false,
        // 姿势变换器
        (IArmPoseTransformer) MyClientEnumParams::applyCustomModelPose
    );

    private static void applyCustomModelPose(
        HumanoidModel<?> model, HumanoidRenderState state, HumanoidArm arm
    ) {
        // 在这里应用模型变换
        // ...
    }
}

// 在某个仅客户端类中
public static final HumanoidModel.ArmPose EXAMPLE_POSE = HumanoidModel.ArmPose.valueOf("EXAMPLEMOD_ARM_POSE");
```

然后，通过 `IClientItemExtensions#getArmPose` 设置手臂姿势：

```java
public class ConsumableClientItemExtensions implements IClientItemExtensions {

    // ...

    @Override
    public HumanoidModel.ArmPose getArmPose(
        LivingEntity entity, InteractionHand hand, ItemStack stack
    ) {
        // 我们首先需要检查物品是否正在使用，并且是否拥有我们的动画
        if (
            entity.isUsingItem() && entity.getUseItemRemainingTicks() > 0
            && entity.getUsedItemHand() == hand
            && itemInHand.getUseAnimation() == EXAMPLE_ANIMATION
        ) {
            // 返回要应用的姿势
            return EXAMPLE_POSE;
        }

        // 否则返回 null
        return null;
    }
}
```

### 重写实体上的声音 {#overriding-sounds-on-entity}

有时，实体可能希望在消耗物品时播放不同声音。在这些情况下，[`LivingEntity`][livingentity] 实例可以实现 `Consumable.OverrideConsumeSound`，并让 `getConsumeSound` 返回希望其实体播放的 `SoundEvent`。

```java
public class MyEntity extends LivingEntity implements Consumable.OverrideConsumeSound {
    
    // ...

    @Override
    public SoundEvent getConsumeSound(ItemStack stack) {
        // 返回要播放的声音
    }
}
```

## `ConsumableListener`

虽然消耗品以及消耗后应用的效果很有用，但有时效果的属性需要作为其他[数据组件][datacomponents]对外可用。例如，猫和狼也会吃[食物][food]并查询其营养值，或者带药水内容的物品会查询其颜色用于渲染。在这些情况下，数据组件会实现 `ConsumableListener` 来提供消耗逻辑。

`ConsumableListener` 只有一个方法：`#onConsume`，它接收当前关卡、正在消耗物品的实体、被消耗的物品，以及物品上的 `Consumable` 实例。当物品完全消耗后，`Item#finishUsingItem` 期间会调用 `onConsume`。

添加你自己的 `ConsumableListener` 只需要[注册一个新的数据组件][datacompreg]并实现 `ConsumableListener`。

```java
public record MyConsumableListener() implements ConsumableListener {

    @Override
    public void onConsume(
        Level level, LivingEntity entity, ItemStack stack, Consumable consumable
    ) {
        // 在这里做事情
    }
}
```

### 食物 {#food}

食物是 `ConsumableListener` 的一种，是饥饿系统的一部分。食物物品的所有功能都已经在 `Item` 类中处理，因此只需要把 `FoodProperties` 添加到 `DataComponents#FOOD`，并附带一个消耗品即可。有一个名为 `food` 的辅助方法，它接收 `FoodProperties` 和 `Consumable` 对象；如果未指定，则使用 `Consumables#DEFAULT_FOOD`。

`FoodProperties` 可以通过直接调用 record 构造器创建，也可以通过 `new FoodProperties.Builder()` 创建，完成后调用 `build`：

- `nutrition` - 设置恢复多少饥饿点。按半个饥饿点计数，因此例如 Minecraft 的牛排会恢复 8 个饥饿点。
- `saturationModifier` - 用于计算吃下该食物时恢复的[饱和度值][hunger]的饱和度修饰符。计算公式是 `min(2 * nutrition * saturationModifier, playerNutrition)`，这意味着使用 `0.5` 会让有效饱和度值与营养值相同。
- `alwaysEdible` - 该物品是否始终可食用，即使饥饿条已满。默认为 `false`，金苹果和其他会提供填满饥饿条以外加成的物品为 `true`。

```java
// 假设存在某个 DeferredRegister.Items ITEMS
public static final DeferredItem<Item> FOOD = ITEMS.registerSimpleItem(
    "food",
    props -> props.food(
        new FoodProperties.Builder()
            // 治疗 1.5 颗心
            .nutrition(3)
            // 胡萝卜是 0.3
            // 生鳕鱼是 0.1
            // 熟鸡肉是 0.6
            // 熟牛肉是 0.8
            // 金苹果是 1.2
            .saturationModifier(0.3f)
            // 设置后，即使饥饿条已满，
            // 食物也始终可以被食用。
            .alwaysEdible()
    )
);
```

如需示例，或查看 Minecraft 使用的各种值，请参阅 `Foods` 类。

要获取某个物品的 `FoodProperties`，调用 `ItemStack.get(DataComponents.FOOD)`。由于并非每个物品都可食用，这可能返回 null。要判断物品是否可食用，请对 `getFoodProperties` 调用结果进行 null 检查。

### 药水内容 {#potion-contents}

通过 `PotionContents` 表示的[药水][potions]内容，是另一个在消耗时应用其效果的 `ConsumableListener`。它们包含一个可选的要应用药水、一个可选的药水颜色 tint、一组随药水一同应用的自定义 [`MobEffectInstance`][mobeffectinstance]，以及一个可选翻译键，用于获取堆叠名称。如果不是 `PotionItem` 的子类型，模组作者需要重写 `Item#getName`。

[animation]: #itemuseanimation
[consumeeffect]: #consumeeffect
[datacomponent]: datacomponents.md
[datacompreg]: datacomponents.md#creating-custom-data-components
[extensibleenum]: ../advanced/extensibleenums.md
[food]: #food
[hunger]: https://minecraft.wiki/w/Hunger#Mechanics
[item]: index.md
[livingentity]: pathname:///docs/entities/livingentity
[modbus]: ../concepts/events.md#event-buses
[mobeffectinstance]: mobeffects.md#mobeffectinstances
[particles]: ../resources/client/particles.md
[potions]: mobeffects.md#potions
[sound]: ../resources/client/sounds.md#creating-soundevents
[registering]: ../concepts/registries.md#methods-for-registering
