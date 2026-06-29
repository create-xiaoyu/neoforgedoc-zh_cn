# 状态效果与药水 {#mob-effects--potions}

状态效果有时也称为药水效果，在代码中称为 `MobEffect`，它们会每 tick 影响实体。本文说明如何使用它们、效果和药水之间有什么区别，以及如何添加自己的效果。

## 术语 {#terminology}

- `MobEffect` 每 tick 影响一个实体。和[方块][block]或[物品][item]一样，`MobEffect` 是注册表对象，这意味着它们必须被[注册][registration]，并且是单例。
  - **瞬时状态效果**是一种特殊的状态效果，设计为只应用一个 tick。原版有两个瞬时效果：Instant Health 和 Instant Harming。
- `MobEffectInstance` 是 `MobEffect` 的一个实例，其中设置了持续时间、放大等级以及一些其他属性（见下文）。`MobEffectInstance` 之于 `MobEffect`，就像 [`ItemStack`][itemstack] 之于 `Item`。
- `Potion` 是一组 `MobEffectInstance`。原版主要把药水用于四种药水物品（见下文），不过它们也可以按需应用到任何物品上。随后由该物品决定是否以及如何使用设置在其上的药水。
- **药水物品**是指应当设置药水的物品。这是一个非正式术语，原版 `PotionItem` 类与这个说法无关（它指的是“普通”药水物品）。Minecraft 目前有四种药水物品：药水、喷溅药水、滞留药水和药箭；不过模组可能添加更多。

## `MobEffect` {#mobeffects}

要创建自己的 `MobEffect`，请扩展 `MobEffect` 类：

```java
public class MyMobEffect extends MobEffect {
    public MyMobEffect(MobEffectCategory category, int color) {
        super(category, color);
    }
    
    @Override
    public boolean applyEffectTick(LivingEntity entity, int amplifier) {
        // 在这里应用你的效果逻辑。

        // 如果 shouldApplyEffectTickThisTick 返回 true 时这里返回 false，该效果会立即被移除
        return true;
    }
    
    // 该效果是否应在此 tick 应用。例如再生效果会使用它，根据 tick 计数和放大等级，
    // 每 x tick 才应用一次。
    @Override
    public boolean shouldApplyEffectTickThisTick(int tickCount, int amplifier) {
        return tickCount % 2 == 0; // 替换为你想要的任何检查
    }
    
    // 当该效果第一次添加到实体上时调用的工具方法。
    // 在该效果的所有实例都从实体上移除之前，不会再次调用。
    @Override
    public void onEffectAdded(LivingEntity entity, int amplifier) {
        super.onEffectAdded(entity, amplifier);
    }

    // 当该效果添加到实体上时调用的工具方法。
    // 每次该效果添加到实体上时都会调用。
    @Override
    public void onEffectStarted(LivingEntity entity, int amplifier) {
    }
}
```

和所有注册表对象一样，`MobEffect` 必须被注册，如下所示：

```java
//MOB_EFFECTS 是 DeferredRegister<MobEffect>
public static final Holder<MyMobEffect> MY_MOB_EFFECT = MOB_EFFECTS.register("my_mob_effect", () -> new MyMobEffect(
        // 可以是 BENEFICIAL、NEUTRAL 或 HARMFUL。用于决定该效果的药水提示颜色。
        MobEffectCategory.BENEFICIAL,
        // 效果粒子的颜色。
        0xffffff
));
```

`MobEffect` 类还提供了默认功能，用于向受影响实体添加属性修饰符。例如，速度效果会为移动速度添加属性修饰符。效果属性修饰符按如下方式添加：

```java
public static final String MY_MOB_EFFECT_UUID = "01234567-89ab-cdef-0123-456789abcdef";
public static final Holder<MyMobEffect> MY_MOB_EFFECT = MOB_EFFECTS.register("my_mob_effect", () -> new MyMobEffect(...)
        .addAttributeModifier(Attribute.ATTACK_DAMAGE, MY_MOB_EFFECT_UUID, 2.0, AttributeModifier.Operation.ADD_VALUE)
);
```

:::note
使用的 UUID 必须是有效且唯一的 UUIDv4，因为出于某种原因，Mojang 在这里决定使用 UUID，而不是某种基于文本的标识符。最好通过在线生成器获取 UUID，例如 [uuidgenerator.net][uuidgen]。
:::

### `InstantenousMobEffect`

如果你想创建瞬时效果，可以使用辅助类 `InstantenousMobEffect`，而不是常规的 `MobEffect` 类，如下所示：

```java
public class MyMobEffect extends InstantenousMobEffect {
    public MyMobEffect(MobEffectCategory category, int color) {
        super(category, color);
    }

    @Override
    public void applyEffectTick(LivingEntity entity, int amplifier) {
        // 在这里应用你的效果逻辑。
    }
}
```

然后像平常一样注册你的效果。

### 事件 {#events}

许多效果的逻辑会在其他位置应用。例如，漂浮效果是在生物实体移动处理器中应用的。对于模组添加的 `MobEffect`，通常更适合在[事件处理器][events]中应用它们。NeoForge 也提供了一些与效果相关的事件：

- `MobEffectEvent.Applicable` 会在游戏检查某个 `MobEffectInstance` 是否能应用到实体上时触发。该事件可用于拒绝或强制把效果实例添加到目标上。
- `MobEffectEvent.Added` 会在 `MobEffectInstance` 添加到目标上时触发。该事件包含目标上可能曾经存在的上一个 `MobEffectInstance` 的信息。
- `MobEffectEvent.Expired` 会在 `MobEffectInstance` 过期时触发，也就是计时器归零时。
- `MobEffectEvent.Remove` 会在效果通过过期以外的方式从实体上移除时触发，例如喝牛奶或通过命令移除。

## `MobEffectInstance` {#mobeffectinstances}

简单来说，`MobEffectInstance` 是应用到实体上的效果。创建 `MobEffectInstance` 需要调用构造器：

```java
MobEffectInstance instance = new MobEffectInstance(
        // 要使用的状态效果。
        MobEffects.REGENERATION,
        // 要使用的持续时间，以 tick 为单位。未指定时默认为 0。
        500,
        // 要使用的放大等级。这是效果的“强度”，例如 Strength I、Strength II 等；
        // 从 0 开始。未指定时默认为 0。
        0,
        // 该效果是否是“ambient”效果，意味着它由环境来源施加，
        // Minecraft 目前有信标和潮涌核心。未指定时默认为 false。
        false,
        // 该效果在物品栏中是否可见。未指定时默认为 true。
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

可以像这样把 `MobEffectInstance` 添加到实体上：

```java
MobEffectInstance instance = new MobEffectInstance(...);
entity.addEffect(instance);
```

类似地，也可以从实体上移除 `MobEffectInstance`。由于 `MobEffectInstance` 会覆盖实体上已有的相同 `MobEffect` 的 `MobEffectInstance`，每个 `MobEffect` 和实体组合永远最多只能有一个 `MobEffectInstance`。因此，移除时指定 `MobEffect` 就足够了：

```java
entity.removeEffect(MobEffects.REGENERATION);
```

:::info
`MobEffect` 只能应用到 `LivingEntity` 或其子类，也就是玩家和生物。物品或投掷出的雪球之类的东西不能受到 `MobEffect` 影响。
:::

## `Potion` {#potions}

`Potion` 通过调用 `Potion` 构造器创建，并传入你希望该药水拥有的 `MobEffectInstance`。例如：

```java
//POTIONS 是 DeferredRegister<Potion>
public static final Supplier<Potion> MY_POTION = POTIONS.register("my_potion", () -> new Potion(new MobEffectInstance(MY_MOB_EFFECT, 3600)));
```

注意，`new Potion` 的参数是 vararg。这意味着你可以向药水添加任意数量的效果。这也意味着可以创建空药水，也就是没有任何效果的药水。只需调用 `new Potion()` 就完成了！（顺便说一下，原版就是这样添加 `awkward` 药水的。）

药水名称可以作为第一个构造器参数传入。它用于翻译；例如，原版中的延长和增强药水变体使用它来拥有与基础变体相同的名称。名称不是必需的；如果省略，则会从注册表查询名称。

`PotionContents` 类提供了与药水物品相关的各种辅助方法。药水物品通过 `DataComponent#POTION_CONTENTS` 存储其 `PotionContents`。

### 酿造 {#brewing}

现在你的药水已经添加，药水物品也可以使用你的药水了。不过，还没有办法在生存模式中获得你的药水，所以让我们改变这一点！

药水传统上在酿造台中制作。遗憾的是，Mojang 没有为酿造配方提供[数据包][datapack]支持，所以我们必须稍微老派一点，通过 `RegisterBrewingRecipesEvent` 事件用代码添加配方。做法如下：

```java
@SubscribeEvent // 在游戏事件总线上
public static void registerBrewingRecipes(RegisterBrewingRecipesEvent event) {
    // 获取用于添加配方的构建器
    PotionBrewing.Builder builder = event.getBuilder();

    // 将为所有容器药水添加酿造配方（例如药水、喷溅药水、滞留药水）
    builder.addMix(
        // 要应用到的初始药水
        Potions.AWKWARD,
        // 酿造材料。这是酿造台顶部槽位中的物品。
        Items.FEATHER,
        // 结果药水
        MY_POTION
    );
}
```

[block]: ../blocks/index.md
[commonsetup]: ../concepts/events.md#event-buses
[datapack]: ../resources/server/index.md
[events]: ../concepts/events.md
[item]: index.md
[itemstack]: index.md#itemstacks
[registration]: ../concepts/registries.md
[uuidgen]: https://www.uuidgenerator.net/version4
