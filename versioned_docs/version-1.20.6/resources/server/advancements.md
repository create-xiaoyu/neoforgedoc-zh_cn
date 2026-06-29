# 进度 {#advancements}

进度是玩家可以完成的任务，可能会推进游戏进程。进度可以基于玩家可能直接参与的任何动作触发。

原版中的所有进度实现都通过 JSON 数据驱动。这意味着创建新的进度不一定需要 mod，只需要一个[数据包][datapack]。关于如何创建这些进度并将它们放入 mod 的 `resources` 中，可以在 [Minecraft Wiki][wiki] 上找到完整说明。此外，进度可以根据当前存在的信息（mod 是否加载、物品是否存在等）进行[条件加载并设置默认值][conditional]。和其他数据驱动功能一样，进度可以通过[数据生成器][datagen]生成。

## 进度条件 {#advancement-criteria}

若要解锁进度，必须满足指定条件。条件通过触发器追踪，触发器会在执行某个动作时执行：击杀实体、改变物品栏、繁殖动物等。每当进度被加载进游戏时，定义的条件都会被读取并作为监听器添加到触发器上。随后会调用触发函数（通常名为 `#trigger`），检查所有监听器，判断当前状态是否满足进度条件。只有在通过完成所有要求获得该进度后，该进度的条件监听器才会被移除。

要求被定义为字符串数组的数组，表示该进度上指定的条件名称。只要满足其中一个字符串数组中的条件，该进度就会完成：

```json5
// 在某个进度 JSON 中

// 需要满足的已定义条件列表
"criteria": {
    "example_criterion1": { /*...*/ },
    "example_criterion2": { /*...*/ },
    "example_criterion3": { /*...*/ },
    "example_criterion4": { /*...*/ }
},

// 此进度只会在以下情况之一发生后解锁：
// - 条件 1 和 2 都已满足
// 或
// - 条件 3 和 4 都已满足
"requirements": [
    [
        "example_criterion1",
        "example_criterion2"
    ],
    [
        "example_criterion3",
        "example_criterion4"
    ]
]
```

原版定义的条件触发器列表可以在 `CriteriaTriggers` 中找到。此外，JSON 格式也定义在 [Minecraft Wiki][triggers] 上。

### 自定义条件触发器 {#custom-criteria-triggers}

自定义条件触发器由两部分组成：触发器，以及实例。触发器会在你指定的代码位置通过调用 `#trigger` 激活；实例则定义触发器应在什么条件下授予该条件。触发器扩展 `SimpleCriterionTrigger<T>`，实例实现 `SimpleCriterionTrigger.SimpleInstance`。泛型值 `T` 表示触发器实例类型。

### `SimpleCriterionTrigger.SimpleInstance` 实现 {#the-simplecriteriontriggersimpleinstance-implementation}

`SimpleCriterionTrigger.SimpleInstance` 表示 `criteria` 对象中定义的单个条件。触发器实例负责保存定义的条件，并返回输入是否匹配该条件。

条件通常通过构造器传入。`SimpleCriterionTrigger.SimpleInstance` 接口只要求一个函数，名为 `#player`，它返回玩家必须满足的条件，类型为 `Optional<ContextAwarePredicate>`。如果子类是 Java record，并带有该类型的 `player` 参数（如下所示），自动生成的 `#player` 方法就足够了。

```java
public record ExampleTriggerInstance(Optional<ContextAwarePredicate> player, ItemPredicate item) implements SimpleCriterionTrigger.SimpleInstance {
    // 这里放额外方法
}
```

:::note
通常，触发器实例会有静态辅助方法，用实例参数构造完整的 `Criterion<T>` 对象。这允许在数据生成期间轻松创建这些实例，但它们不是必需的。

```java
// 在此示例中，EXAMPLE_TRIGGER 是 DeferredHolder<CriterionTrigger<?>, ExampleTrigger>
public static Criterion<ExampleTriggerInstance> instance(ContextAwarePredicate player, ItemPredicate item) {
    return EXAMPLE_TRIGGER.get().createCriterion(new ExampleTriggerInstance(Optional.of(player), item));
}
```
:::

最后，应添加一个方法，它接收当前数据状态并返回用户是否满足必要条件。玩家条件已经通过 `SimpleCriterionTrigger#trigger(ServerPlayer, Predicate)` 检查。大多数触发器实例将此方法命名为 `#matches`。

```java
// 此方法对每个实例都是独有的，因此不是重写方法
public boolean matches(ItemStack stack) {
    // 由于 ItemPredicate 匹配物品栈，因此输入是一个物品栈
    return this.item.test(stack);
}
```

### SimpleCriterionTrigger {#simplecriteriontrigger}

`SimpleCriterionTrigger<T>` 子类负责指定用于[序列化][serialize]触发器实例 `T` 的 codec，并提供一个方法来检查触发器实例，并在成功时运行已附加的监听器。

后者通过定义一个方法来完成：该方法检查所有触发器实例，并在其条件满足时运行监听器。此方法接收 `ServerPlayer`，以及 `SimpleCriterionTrigger.SimpleInstance` 子类中匹配方法定义的任何其他数据。该方法内部应调用 `SimpleCriterionTrigger#trigger`，以正确处理所有监听器的检查。大多数触发器实例将此方法命名为 `#trigger`。

```java
// 此方法对每个触发器都是独有的，因此不是要重写的方法
public void trigger(ServerPlayer player, ItemStack stack) {
    this.trigger(player,
        // SimpleCriterionTrigger.SimpleInstance 子类中的条件检查方法
        triggerInstance -> triggerInstance.matches(stack)
    );
}
```

最后，实例必须注册到 `Registries.TRIGGER_TYPE` 注册表。有关注册技巧，请参阅[注册表][registration]。

### 序列化 {#serialization}

必须定义一个 [codec][codec] 来序列化和反序列化触发器实例。原版通常会把该 codec 作为实例实现中的常量创建，然后由触发器的 `#codec` 方法返回。


```java
class ExampleTrigger extends SimpleCriterionTrigger<ExampleTrigger.ExampleTriggerInstance> {

    @Override
    public Codec<ExampleTriggerInstance> codec() {
        return ExampleTriggerInstance.CODEC;
    }

    // ...

    public class ExampleTriggerInstance implements SimpleCriterionTrigger.SimpleInstance {

        public static final Codec<ExampleTriggerInstance> CODEC = ...;

        // ...
    }
}
```

对于前面带有 `ContextAwarePredicate` 和 `ItemPredicate` 的 record 示例，codec 可以是：

```java
RecordCodecBuilder.create(instance -> instance.group(
    EntityPredicate.ADVANCEMENT_CODEC.optionalFieldOf("player").forGetter(ExampleTriggerInstance::player),
    ItemPredicate.CODEC.fieldOf("item").forGetter(ExampleTriggerInstance::item)
).apply(instance, ExampleTriggerInstance::new));
```

### 调用触发器 {#calling-the-trigger}

每当被检查的动作执行时，都应调用 `SimpleCriterionTrigger` 子类定义的 `#trigger` 方法。

```java
// 在执行该动作的某段代码中
// 同样，EXAMPLE_TRIGGER 是自定义条件触发器已注册实例的 supplier
public void performExampleAction(ServerPlayer player, ItemStack stack) {
    // 运行用于执行动作的代码
    EXAMPLE_TRIGGER.get().trigger(player, stack);
}
```

## 进度奖励 {#advancement-rewards}

完成进度时，可以发放奖励。这些奖励可以是经验值、战利品表、配方书配方，或作为创造模式玩家执行的[函数][function]的组合。

```json5
// 在某个进度 JSON 中
"rewards": {
    "experience": 10,
    "loot": [
        "examplemod:example_loot_table",
        "examplemod:example_loot_table2"
        // ...
    ],
    "recipes": [
        "examplemod:example_recipe",
        "examplemod:example_recipe2"
        // ...
    ],
    "function": "examplemod:example_function"
}
```

[datapack]: https://minecraft.wiki/w/Data_pack
[wiki]: https://minecraft.wiki/w/Advancement/JSON_format
[conditional]: ./conditional.md#implementations
[function]: https://minecraft.wiki/w/Function_(Java_Edition)
[triggers]: https://minecraft.wiki/w/Advancement/JSON_format#List_of_triggers
[datagen]: ../../datagen/advancements.md#advancement-generation
[codec]: ../../datastorage/codecs.md
[registration]: ../../concepts/registries.md#methods-for-registering
[serialize]: #serialization
