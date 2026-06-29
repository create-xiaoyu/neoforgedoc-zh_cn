# 生物效果与药水 {#mob-effects--potions}

状态效果有时也称为药水效果，在代码中称为 `MobEffect`，它们是每 tick 影响实体的效果。本文说明如何使用它们、效果和药水之间有什么区别，以及如何添加你自己的效果。

## 术语 {#terminology}

- `MobEffect` 会每 tick 影响实体。和[方块][block]或[物品][item]一样，`MobEffect` 是注册对象，这意味着它们必须被[注册][registration]，并且是单例。
  - **即时生物效果**是一种特殊的生物效果，设计上只应用一 tick。原版有两个即时效果：Instant Health 和 Instant Harming。
- `MobEffectInstance` 是某个 `MobEffect` 的实例，并设置了持续时间、放大倍率和一些其他属性（见下文）。`MobEffectInstance` 之于 `MobEffect`，就像 [`ItemStack`][itemstack] 之于 `Item`。
- `Potion` 是一组 `MobEffectInstance`。原版主要将药水用于四种药水物品（见下文），不过它们可以任意应用到任何物品上。至于该物品之后是否以及如何使用设置在它上面的药水，则取决于物品本身。
- **药水物品**是指应该在其上设置药水的物品。这是一个非正式术语；原版 `PotionItem` 类与此无关（它指“普通”的药水物品）。Minecraft 目前有四种药水物品：药水、喷溅药水、滞留药水和药箭；不过模组可能添加更多。

## `MobEffect`

要创建你自己的 `MobEffect`，扩展 `MobEffect` 类：

```java
public class MyMobEffect extends MobEffect {
    public MyMobEffect(MobEffectCategory category, int color) {
        super(category, color);
    }
    
    @Override
    public void applyEffectTick(LivingEntity entity, int amplifier) {
        // 在这里应用你的效果逻辑。
    }
    
    // 该效果是否应在这一 tick 应用。例如 Regeneration 效果会根据 tick 计数和 amplifier
    // 每 x tick 才应用一次。
    @Override
    public boolean shouldApplyEffectTickThisTick(int tickCount, int amplifier) {
        return tickCount % 2 == 0; // 替换为你想要的任何检查
    }
    
    // 当效果首次添加到实体时调用的工具方法。
    @Override
    public void onEffectStarted(LivingEntity entity, int amplifier) {
    }
}
```

和所有注册对象一样，`MobEffect` 必须注册，如下所示：

```java
//MOB_EFFECTS 是 DeferredRegister<MobEffect>
public static final Holder<MyMobEffect> MY_MOB_EFFECT = MOB_EFFECTS.register("my_mob_effect", () -> new MyMobEffect(
        // 可以是 BENEFICIAL、NEUTRAL 或 HARMFUL。用于决定此效果的药水 tooltip 颜色。
        MobEffectCategory.BENEFICIAL,
        // 效果粒子的颜色。
        0xffffff
));
```

如果你希望效果只作为标记，也可以像使用 `Block` 或 `Item` 类那样，直接使用 `MobEffect` 类。

`MobEffect` 类还提供了为受影响实体添加属性修饰符的默认功能。例如，速度效果会为移动速度添加属性修饰符。效果属性修饰符可以像这样添加：

```java
public static final String MY_MOB_EFFECT_UUID = "01234567-89ab-cdef-0123-456789abcdef";
public static final Holder<MyMobEffect> MY_MOB_EFFECT = MOB_EFFECTS.register("my_mob_effect", () -> new MyMobEffect(...)
        .addAttributeModifier(Attribute.ATTACK_DAMAGE, MY_MOB_EFFECT_UUID, 2.0, AttributeModifier.Operation.ADD)
);
```

:::note
使用的 UUID 必须是有效且唯一的 UUIDv4，因为不知道为什么，Mojang 在这里决定使用 UUID，而不是基于文本的标识符。UUID 最好通过在线生成器获取，例如 [uuidgenerator.net][uuidgen]。
:::

### `InstantenousMobEffect`

如果你想创建即时效果，可以使用辅助类 `InstantenousMobEffect`，而不是普通的 `MobEffect` 类，如下所示：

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

然后，像平常一样注册你的效果。

### 事件 {#events}

许多效果的逻辑会在其他位置应用。例如，漂浮效果应用在 living entity 的移动处理器中。对于模组 `MobEffect`，通常将它们应用在[事件处理器][events]中更合理。NeoForge 也提供了一些与效果相关的事件：

- `MobEffectEvent.Applicable` 会在游戏检查某个 `MobEffectInstance` 是否能应用到实体时触发。此事件可用于拒绝或强制向目标添加该效果实例。
- `MobEffectEvent.Added` 会在 `MobEffectInstance` 被添加到目标时触发。该事件包含目标上可能已经存在的前一个 `MobEffectInstance` 的信息。
- `MobEffectEvent.Expired` 会在 `MobEffectInstance` 过期时触发，也就是计时器归零时。
- `MobEffectEvent.Remove` 会在效果通过过期以外的方式从实体上移除时触发，例如喝牛奶或通过命令移除。

## `MobEffectInstance`

简单来说，`MobEffectInstance` 是应用到实体上的效果。创建 `MobEffectInstance` 需要调用构造器：

```java
MobEffectInstance instance = new MobEffectInstance(
        // 要使用的生物效果。
        MobEffects.REGENERATION,
        // 要使用的持续时间，以 tick 为单位。如果未指定，默认为 0。
        500,
        // 要使用的放大倍率。这是效果的“强度”，即 Strength I、Strength II 等；
        // 从 0 开始。如果未指定，默认为 0。
        0,
        // 效果是否为“环境”效果，即它来自环境来源；
        // Minecraft 目前的环境来源包括信标和潮涌核心。如果未指定，默认为 false。
        false,
        // 效果是否在物品栏中可见。如果未指定，默认为 true。
        true,
        // 右上角是否显示效果图标。如果未指定，默认为 true。
        true
);
```

有多个构造器重载可用，分别省略最后 1 到 5 个参数。

:::info
`MobEffectInstance` 是可变的。如果你需要副本，请调用 `new MobEffectInstance(oldInstance)`。
:::

### 使用 `MobEffectInstance` {#using-mobeffectinstances}

可以像这样把 `MobEffectInstance` 添加到实体：

```java
MobEffectInstance instance = new MobEffectInstance(...);
entity.addEffect(instance);
```

同样，也可以从实体上移除 `MobEffectInstance`。由于一个 `MobEffectInstance` 会覆盖实体上同一 `MobEffect` 的已有 `MobEffectInstance`，因此每个 `MobEffect` 与实体组合最多只能有一个 `MobEffectInstance`。所以，移除时指定 `MobEffect` 就足够了：

```java
entity.removeEffect(MobEffects.REGENERATION);
```

:::info
`MobEffect` 只能应用到 `LivingEntity` 或其子类，也就是玩家和生物。物品或投掷出的雪球等东西不能受 `MobEffect` 影响。
:::

## `Potion`

`Potion` 通过调用 `Potion` 构造器创建，并传入你希望药水拥有的 `MobEffectInstance`。例如：

```java
//POTIONS 是 DeferredRegister<Potion>
public static final Supplier<Potion> MY_POTION = POTIONS.register("my_potion", () -> new Potion(new MobEffectInstance(MY_MOB_EFFECT.get(), 3600)));
```

请注意，`new Potion` 的参数是可变参数。这意味着你可以向药水添加任意数量的效果。这也意味着可以创建空药水，也就是没有任何效果的药水。直接调用 `new Potion()` 就完成了！（顺便说一下，原版就是这样添加 `awkward` 药水的。）

药水名称可以作为第一个构造器参数传入。它用于翻译；例如，原版的延长版和强化版药水变体会使用它来与基础变体拥有相同名称。名称不是必需的；如果省略，名称会从注册表查询。

`PotionUtils` 类提供各种与药水相关的辅助方法，例如用于物品堆叠的 `getPotion` 和 `setPotion`（可以是任何类型的物品，不限于药水物品），以及用于获取药水显示颜色的 `getColor`。

### 酿造 {#brewing}

现在你的药水已经添加，药水物品也可用于你的药水。不过，在生存模式下还没有办法获得你的药水，所以让我们改变这一点！

药水传统上在酿造台中制作。遗憾的是，Mojang 没有为酿造配方提供[数据包][datapack]支持，因此我们必须稍微老派一些，通过代码添加配方。做法如下：

```java
// 酿造材料。这是酿造台顶部的物品。
Ingredient brewingIngredient = Ingredient.of(Items.FEATHER);
BrewingRecipeRegistry.addRecipe(
        // 输入药水材料，通常是粗制药水。这是酿造台底部的物品。
        // 不一定必须是药水，但通常是。
        PotionUtils.setPotion(new ItemStack(Items.POTION), Potions.AWKWARD),
        // 我们的酿造材料。
        brewingIngredient,
        // 结果物品堆叠。不一定必须是药水，但通常是。
        PotionUtils.setPotion(new ItemStack(Items.POTION), MY_POTION)
);
// 我们还需要分别为喷溅药水和滞留药水执行此操作。
// 药箭配方由 Minecraft 的药箭特殊合成处理器负责。
BrewingRecipeRegistry.addRecipe(
        PotionUtils.setPotion(new ItemStack(Items.SPLASH_POTION), Potions.AWKWARD),
        brewingIngredient,
        PotionUtils.setPotion(new ItemStack(Items.SPLASH_POTION), MY_POTION)
);
BrewingRecipeRegistry.addRecipe(
        PotionUtils.setPotion(new ItemStack(Items.LINGERING_POTION), Potions.AWKWARD),
        brewingIngredient,
        PotionUtils.setPotion(new ItemStack(Items.LINGERING_POTION), MY_POTION)
);
```

这应在设置期间的某个时间调用，例如在 [`FMLCommonSetupEvent`][commonsetup] 中。请确保将其包装在 `event.enqueueWork()` 调用中，因为酿造配方注册表不是线程安全的。

[block]: ../blocks/index.md
[commonsetup]: ../concepts/events.md#event-buses
[datapack]: ../resources/server/index.md
[events]: ../concepts/events.md
[item]: index.md
[itemstack]: index.md#itemstacks
[registration]: ../concepts/registries.md
[uuidgen]: https://www.uuidgenerator.net/version4
