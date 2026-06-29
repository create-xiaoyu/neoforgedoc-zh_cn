---
sidebar_position: 6
---
# 生物效果与药水

状态效果有时被称为药水效果，在代码中称为 `MobEffect`，它们是每 tick 影响 [`LivingEntity`][livingentity] 的效果。本文会解释如何使用它们、效果和药水之间有什么区别，以及如何添加你自己的效果。

## 术语 {#terminology}

- `MobEffect` 每 tick 影响实体。和[方块][block]或[物品][item]一样，`MobEffect` 是注册对象，这意味着它们必须被[注册][registration]，并且是单例。
    - **即时生物效果**是一种特殊生物效果，设计为只应用一个 tick。原版有两个即时效果：瞬间治疗和瞬间伤害。
- `MobEffectInstance` 是 `MobEffect` 的一个实例，设置了持续时间、倍率和一些其他属性（见下文）。`MobEffectInstance` 之于 `MobEffect`，就像 [`ItemStack`][itemstack] 之于 `Item`。
- `Potion` 是一组 `MobEffectInstance` 的集合。原版主要把药水用于四种药水物品（继续阅读），不过它们可以随意应用到任何物品上。物品随后是否以及如何使用设置在其上的药水，由该物品决定。
- **药水物品**是指被设计为可设置药水的物品。这是一个非正式术语，原版 `PotionItem` 类与这个概念无关（它指的是“普通”药水物品）。Minecraft 目前有四种药水物品：药水、喷溅型药水、滞留型药水和药箭；不过模组可能会添加更多。

## `MobEffect` {#mobeffects}

要创建自己的 `MobEffect`，请扩展 `MobEffect` 类：

```java
public class MyMobEffect extends MobEffect {
    public MyMobEffect(MobEffectCategory category, int color) {
        super(category, color);
    }
    
    @Override
    public boolean applyEffectTick(ServerLevel level, LivingEntity entity, int amplifier) {
        // 在这里应用你的效果逻辑。

        // 如果 shouldApplyEffectTickThisTick 返回 true 时这里返回 false，该效果会立即被移除
        return true;
    }
    
    // 效果是否应在此 tick 应用。例如再生效果会使用它，根据 tick 计数和倍率
    // 每 x tick 只应用一次。
    @Override
    public boolean shouldApplyEffectTickThisTick(int tickCount, int amplifier) {
        return tickCount % 2 == 0; // 替换为你想要的任意检查
    }
    
    // 效果第一次添加到实体时调用的工具方法。
    // 直到该效果的所有实例都从实体上移除前，它不会再次调用。
    @Override
    public void onEffectAdded(LivingEntity entity, int amplifier) {
        super.onEffectAdded(entity, amplifier);
    }

    // 效果添加到实体时调用的工具方法。
    // 每次该效果添加到实体时都会调用。
    @Override
    public void onEffectStarted(LivingEntity entity, int amplifier) {
    }
}
```

和所有注册对象一样，`MobEffect` 必须被[注册][registration]，如下所示：

```java
// MOB_EFFECTS 是 DeferredRegister<MobEffect>
public static final Holder<MobEffect> MY_MOB_EFFECT = MOB_EFFECTS.register("my_mob_effect", () -> new MyMobEffect(
        //可以是 BENEFICIAL、NEUTRAL 或 HARMFUL。用于确定该效果的药水提示颜色。
        MobEffectCategory.BENEFICIAL,
        //效果粒子的颜色，RGB 格式。
        0xffffff
));
```

`MobEffect` 类还提供了默认功能，用于向受影响实体添加[属性修饰符][attributemodifier]，并在效果到期或通过其他方式移除时也移除它们。例如，速度效果会为移动速度添加属性修饰符。效果属性修饰符像这样添加：

```java
public static final Holder<MobEffect> MY_MOB_EFFECT = MOB_EFFECTS.register("my_mob_effect", () -> new MyMobEffect(...)
        .addAttributeModifier(Attributes.ATTACK_DAMAGE, Identifier.fromNamespaceAndPath("examplemod", "effect.strength"), 2.0, AttributeModifier.Operation.ADD_VALUE)
);
```

### `InstantenousMobEffect`

如果你想创建即时效果，可以使用辅助类 `InstantenousMobEffect` 代替常规 `MobEffect` 类，如下所示：

```java
public class MyMobEffect extends InstantenousMobEffect {
    public MyMobEffect(MobEffectCategory category, int color) {
        super(category, color);
    }

    @Override
    public void applyEffectTick(ServerLevel level, LivingEntity entity, int amplifier) {
        // 在这里应用你的效果逻辑。
    }
}
```

然后，像平常一样[注册][registration]你的效果。

### 事件 {#events}

许多效果会在其他地方应用其逻辑。例如，漂浮效果是在生物实体移动处理器中应用的。对于模组 `MobEffect`，通常把它们应用在[事件处理器][events]中是合理的。NeoForge 也提供了一些与效果相关的事件：

- `MobEffectEvent.Applicable` 会在游戏检查某个 `MobEffectInstance` 是否能应用到实体时触发。该事件可用于拒绝或强制向目标添加效果实例。
- `MobEffectEvent.Added` 会在 `MobEffectInstance` 添加到目标时触发。该事件包含目标上可能曾经存在的先前 `MobEffectInstance` 的信息。
- `MobEffectEvent.Expired` 会在 `MobEffectInstance` 到期时触发，也就是计时器归零时。
- `MobEffectEvent.Remove` 会在效果通过到期以外的方式从实体上移除时触发，例如喝牛奶或通过命令移除。

## `MobEffectInstance` {#mobeffectinstances}

简单来说，`MobEffectInstance` 是应用到实体上的效果。创建 `MobEffectInstance` 通过调用构造器完成：

```java
MobEffectInstance instance = new MobEffectInstance(
        // 要使用的生物效果。
        MobEffects.REGENERATION,
        // 要使用的持续时间，以 tick 为单位。如果未指定，默认为 0。
        500,
        // 要使用的倍率。这是效果的“强度”，即力量 I、力量 II 等。
        // 必须位于 0 到 255（含）之间。如果未指定，默认为 0。
        0,
        // 效果是否为“ambient”效果，表示它由环境来源应用，
        // Minecraft 当前有信标和潮涌核心。未指定时默认为 false。
        false,
        // 效果是否在物品栏中可见。未指定时默认为 true。
        true,
        // 效果图标是否在右上角可见。未指定时默认为 true。
        true
);
```

有多个构造器重载可用，分别省略最后 1-5 个参数。

:::info
`MobEffectInstance` 是可变的。如果需要副本，请调用 `new MobEffectInstance(oldInstance)`。
:::

### 使用 `MobEffectInstance` {#using-mobeffectinstances}

可以像这样把 `MobEffectInstance` 添加到 `LivingEntity`：

```java
MobEffectInstance instance = new MobEffectInstance(...);
livingEntity.addEffect(instance);
```

类似地，也可以从 `LivingEntity` 移除 `MobEffectInstance`。由于一个 `MobEffectInstance` 会覆盖实体上同一 `MobEffect` 的既有 `MobEffectInstance`，每个 `MobEffect` 和实体最多只会有一个 `MobEffectInstance`。因此，移除时指定 `MobEffect` 就足够了：

```java
livingEntity.removeEffect(MobEffects.REGENERATION);
```

:::info
`MobEffect` 只能应用到 `LivingEntity` 或其子类，也就是玩家和生物。物品或投掷出去的雪球等东西不能受 `MobEffect` 影响。
:::

## `Potion` {#potions}

`Potion` 通过调用 `Potion` 构造器并传入你希望药水拥有的 `MobEffectInstance` 来创建。例如：

```java
//POTIONS 是 DeferredRegister<Potion>
public static final Holder<Potion> MY_POTION = POTIONS.register("my_potion", registryName -> new Potion(
    // 应用到药水上的后缀
    registryName.getPath(),
    // 药水使用的效果
    new MobEffectInstance(MY_MOB_EFFECT, 3600)
));
```

药水名称是第一个构造器参数。它会作为翻译键的后缀使用；例如，原版的长效和强效药水变体会用它与基础变体拥有相同名称。

`new Potion` 的 `MobEffectInstance` 参数是可变参数。这意味着你可以向药水添加任意数量的效果。这也意味着可以创建空药水，也就是没有任何效果的药水。只需调用 `new Potion()` 就完成了！（顺便一提，原版就是这样添加 `awkward` 药水的。）

`PotionContents` 类提供各种与药水物品相关的辅助方法。药水物品通过 `DataComponent#POTION_CONTENTS` 存储其 `PotionContents`。

### 酿造 {#brewing}

现在你的药水已被添加，药水物品也可用于你的药水。不过，仍然没有办法在生存模式中获得你的药水，所以让我们改变这一点！

药水传统上是在酿造台中制作的。遗憾的是，Mojang 没有为酿造配方提供[数据包][datapack]支持，因此我们必须稍微传统一点，通过 `RegisterBrewingRecipesEvent` 事件在代码中添加配方。做法如下：

```java
@SubscribeEvent // 在游戏事件总线上
public static void registerBrewingRecipes(RegisterBrewingRecipesEvent event) {
    // 获取用于添加配方的 builder
    PotionBrewing.Builder builder = event.getBuilder();

    // 将为所有容器药水（例如药水、喷溅型药水、滞留型药水）添加酿造配方
    builder.addMix(
        // 要应用到的初始药水
        Potions.AWKWARD,
        // 酿造原料。这是酿造台顶部的物品。
        Items.FEATHER,
        // 结果药水
        MY_POTION
    );
}
```

[attributemodifier]: pathname:///docs/entities/attributes#attribute-modifiers
[block]: ../blocks/index.md
[commonsetup]: ../concepts/events.md#event-buses
[datapack]: ../resources/index.md#data
[events]: ../concepts/events.md
[item]: index.md
[itemstack]: index.md#itemstacks
[livingentity]: pathname:///docs/entities/livingentity
[registration]: ../concepts/registries.md#methods-for-registering
[uuidgen]: https://www.uuidgenerator.net/version4
