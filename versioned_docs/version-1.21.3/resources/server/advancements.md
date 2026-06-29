# 进度

进度是类似任务的目标，玩家可以完成它们。进度会基于进度条件授予，并可在完成时运行行为。

可以通过在你命名空间的 `advancement` 子文件夹中创建 JSON 文件来添加新进度。例如，如果我们想为 mod id 为 `examplemod` 的 mod 添加名为 `example_name` 的进度，它会位于 `data/examplemod/advancement/example_name.json`。进度的 ID 会相对于 `advancement` 目录，因此在我们的示例中是 `examplemod:example_name`。名称可以任意选择，游戏会自动拾取该进度。只有当你想添加新条件，或从代码触发某个条件时，才需要 Java 代码（见下文）。

## 规范

进度 JSON 文件可以包含以下条目：

- `parent`：此进度的父进度 ID。循环引用会被检测出来并导致加载失败。可选；如果缺失，此进度会被视为根进度。根进度是不设置父级的进度。它们会成为其[进度树][tree]的根。
- `display`：保存多个用于在进度 GUI 中显示进度的属性的对象。可选；如果缺失，此进度不可见，但仍可被触发。
    - `icon`：[物品堆叠的 JSON 表示][itemstackjson]。
    - `title`：用作进度标题的[文本 component][text]。
    - `description`：用作进度描述的[文本 component][text]。
    - `frame`：进度的边框类型。接受 `challenge`、`goal` 和 `task`。可选，默认为 `task`。
    - `background`：树背景使用的纹理。它相对于 `textures` 目录，也就是说不应包含 `textures/` 文件夹前缀。可选，默认为缺失纹理。仅对根进度有效。
    - `show_toast`：完成时是否在右上角显示 toast。可选，默认为 true。
    - `announce_to_chat`：是否在聊天中宣布进度完成。可选，默认为 true。
    - `hidden`：是否在完成前从进度 GUI 中隐藏此进度及其所有子进度。对根进度自身没有影响，但仍会隐藏其所有子进度。可选，默认为 false。
- `criteria`：此进度应跟踪的条件映射。每个条件由其映射键标识。Minecraft 添加的条件触发器列表可在 `CriteriaTriggers` 类中找到，JSON 规范可在 [Minecraft Wiki][triggers] 上找到。关于实现你自己的条件或从代码触发条件，见下文。
- `requirements`：决定需要哪些条件的列表的列表。它是一个 OR 列表的列表，这些 OR 列表会一起进行 AND；换句话说，每个子列表必须至少有一个条件匹配。可选，默认要求所有条件。
- `rewards`：表示此进度完成时要授予奖励的对象。可选；对象中的所有值也都是可选的。
    - `experience`：授予玩家的经验数量。
    - `recipes`：要解锁的[配方][recipe] ID 列表。
    - `loot`：要抽取并给予玩家的[战利品表][loottable]列表。
    - `function`：要运行的[函数][function]。如果你想运行多个函数，请创建一个包装函数来运行所有其他函数。
- `sends_telemetry_event`：决定完成此进度时是否应收集遥测数据。只有位于 `minecraft` 命名空间时才实际有作用。可选，默认为 false。
- `neoforge:conditions`：NeoForge 添加。进度加载前必须通过的[条件][conditions]列表。可选。

### 进度树 {#advancement-trees}

进度文件可以按目录分组，这会告诉游戏创建多个进度标签页。一个进度标签页可以包含一棵或多棵进度树，具体取决于根进度数量。空进度标签页会自动隐藏。

:::tip
Minecraft 每个标签页始终只有一个根进度，并且总是把根进度命名为 `root`。建议遵循这一做法。
:::

## 条件触发器

若要解锁一个进度，必须满足指定条件。条件通过触发器跟踪，触发器会在关联动作发生时从代码执行（例如，当玩家杀死指定[实体][entity]时，`player_killed_entity` 触发器会执行）。每当进度被加载进游戏，其定义的条件都会被读取，并作为监听器添加到触发器。当触发器执行时，所有拥有对应条件监听器的进度都会重新检查是否完成。如果进度完成，监听器会被移除。

自定义条件触发器由两部分组成：触发器，它在代码中通过调用 `#trigger` 激活；以及实例，它定义触发器应在什么条件下授予该条件。触发器扩展 `SimpleCriterionTrigger<T>`，而实例实现 `SimpleCriterionTrigger.SimpleInstance`。泛型值 `T` 表示触发器实例类型。

### `SimpleCriterionTrigger.SimpleInstance`

`SimpleCriterionTrigger.SimpleInstance` 表示 `criteria` 对象中定义的单个条件。触发器实例负责保存定义的条件，并返回输入是否匹配该条件。

条件通常通过构造函数传入。`SimpleCriterionTrigger.SimpleInstance` 接口只要求一个函数，名为 `#player`，它以 `Optional<ContextAwarePredicate>` 返回玩家必须满足的条件。如果子类是带有此类型 `player` 参数的 record（如下），自动生成的 `#player` 方法就足够了。

```java
public record ExampleTriggerInstance(Optional<ContextAwarePredicate> player/*, other parameters here*/)
        implements SimpleCriterionTrigger.SimpleInstance {}
```

通常，触发器实例有静态辅助方法，用于根据实例参数构造完整的 `Criterion<T>` 对象。这允许在数据生成期间轻松创建这些实例，但它们是可选的。

```java
// 在此示例中，EXAMPLE_TRIGGER 是 DeferredHolder<CriterionTrigger<?>, ExampleTrigger>。
// 如何注册触发器见下文。
public static Criterion<ExampleTriggerInstance> instance(ContextAwarePredicate player, ItemPredicate item) {
    return EXAMPLE_TRIGGER.get().createCriterion(new ExampleTriggerInstance(Optional.of(player), item));
}
```

最后，应添加一个方法，它接收当前数据状态，并返回用户是否满足必要条件。玩家条件已经通过 `SimpleCriterionTrigger#trigger(ServerPlayer, Predicate)` 检查。大多数触发器实例把此方法命名为 `#matches`。

```java
// 假设我们有一个额外的 ItemPredicate 参数。它可以是你需要的任何内容。
// 例如，它也可以是 Predicate<LivingEntity>。
public record ExampleTriggerInstance(Optional<ContextAwarePredicate> player, ItemPredicate predicate)
        implements SimpleCriterionTrigger.SimpleInstance {
    // 此方法对每个实例来说都是独有的，因此不会重写。
    // 参数可以是你正确匹配所需的任何内容，例如它也可以是 LivingEntity。
    // 如果除了玩家之外不需要任何上下文，也可以完全不接收参数。
    public boolean matches(ItemStack stack) {
        // 由于 ItemPredicate 匹配 stack，这里使用 stack 作为输入。
        return this.predicate.test(stack);
    }
}
```

### `SimpleCriterionTrigger`

`SimpleCriterionTrigger<T>` 实现有两个用途：提供一个方法，用于检查触发器实例并在成功时运行附加监听器；以及指定一个用于序列化触发器实例（`T`）的 [codec][codec]。

首先，我们想添加一个方法，接收所需输入并调用 `SimpleCriterionTrigger#trigger`，以正确处理所有监听器的检查。大多数触发器实例也把此方法命名为 `#trigger`。复用上面的示例触发器实例，我们的触发器大致如下：

```java
public class ExampleCriterionTrigger extends SimpleCriterionTrigger<ExampleTriggerInstance> {
    // 此方法对每个触发器来说都是独有的，因此不是要重写的方法
    public void trigger(ServerPlayer player, ItemStack stack) {
        this.trigger(player,
                // SimpleCriterionTrigger.SimpleInstance 子类中的条件检查方法
                triggerInstance -> triggerInstance.matches(stack)
        );
    }
}
```

触发器必须注册到 `Registries.TRIGGER_TYPE` [注册表][registration]：

```java
public static final DeferredRegister<CriterionTrigger<?>> TRIGGER_TYPES =
        DeferredRegister.create(Registries.TRIGGER_TYPE, ExampleMod.MOD_ID);

public static final Supplier<ExampleCriterionTrigger> EXAMPLE_TRIGGER =
        TRIGGER_TYPES.register("example", ExampleCriterionTrigger::new);
```

然后，触发器必须通过重写 `#codec` 定义一个 [codec][codec]，用于序列化和反序列化触发器实例。这个 codec 通常在实例实现中创建为常量。

```java
public record ExampleTriggerInstance(Optional<ContextAwarePredicate> player/*, other parameters here*/)
        implements SimpleCriterionTrigger.SimpleInstance {
    public static final Codec<ExampleTriggerInstance> CODEC = ...;

    // ...
}

public class ExampleTrigger extends SimpleCriterionTrigger<ExampleTriggerInstance> {
    @Override
    public Codec<ExampleTriggerInstance> codec() {
        return ExampleTriggerInstance.CODEC;
    }

    // ...
}
```

对于前面带有 `ContextAwarePredicate` 和 `ItemPredicate` 的 record 示例，其 codec 可以是：

```java
public static final Codec<ExampleTriggerInstace> CODEC = RecordCodecBuilder.create(instance -> instance.group(
        EntityPredicate.ADVANCEMENT_CODEC.optionalFieldOf("player").forGetter(ExampleTriggerInstance::player),
        ItemPredicate.CODEC.fieldOf("item").forGetter(ExampleTriggerInstance::item)
).apply(instance, ExampleTriggerInstance::new));
```

### 调用条件触发器

每当被检查的动作执行时，都应调用由我们的 `SimpleCriterionTrigger` 子类定义的 `#trigger` 方法。当然，你也可以调用原版触发器，它们位于 `CriteriaTriggers` 中。

```java
// 在执行该动作的某段代码中
// 同样，EXAMPLE_TRIGGER 是自定义条件触发器已注册实例的 supplier
public void performExampleAction(ServerPlayer player, additionalContextParametersHere) {
    // 在这里运行执行动作的代码
    EXAMPLE_TRIGGER.get().trigger(player, additionalContextParametersHere);
}
```

## 数据生成 {#data-generation}

进度可以使用 `AdvancementProvider` 进行 [datagen][datagen]。`AdvancementProvider` 接收 `AdvancementSubProvider` 列表，这些 sub-provider 会实际使用 `Advancement.Builder` 生成进度。

首先，在某个 `GatherDataEvent` 中创建一个 `AdvancementProvider` 实例：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，请先调用 event.createDatapackRegistryObjects(...)

    event.createProvider((output, lookupProvider) -> new AdvancementProvider(
        output, lookupProvider,
        // 在这里添加生成器
        List.of(...)
    ));

     // 其他提供器
}
```

现在，下一步是用我们的生成器填充列表。为此，我们既可以把生成器作为类添加，也可以作为 lambda 添加，然后把它们每一个的实例添加到构造函数参数中当前为空的列表里。

```java
// 类示例
public class MyAdvancementGenerator implements AdvancementSubProvider {

    @Override
    public void generate(HolderLookup.Provider registries, Consumer<AdvancementHolder> saver) {
        // 在这里生成你的进度。
    }
}

// 方法示例
public class ExampleClass {

    // 匹配 AdvancementSubProvider#generate 提供的参数
    public static void generateExampleAdvancements(HolderLookup.Provider registries, Consumer<AdvancementHolder> saver) {
        // 在这里生成你的进度。
    }
}

// 在某个 `GatherDataEvent` 中
event.createProvider((output, lookupProvider) -> new AdvancementProvider(
    output, lookupProvider,
    // 在这里添加生成器
    List.of(
        // 向列表参数添加我们生成器的实例。可以按需添加任意多次。
        // 拥有多个生成器纯粹是为了组织结构；所有功能都可以用单个生成器实现。
        new MyAdvancementGenerator(),
        ExampleClass::generateExampleAdvancements
    )
));
```

若要生成进度，你需要使用 `Advancement.Builder`：

```java
// 所有方法都遵循 builder 模式，也就是说可以链式调用，并且鼓励这样做。
// 为了让说明更易读，这里不会链式调用。

// 使用静态 #advancement() 方法创建进度 builder。
// 使用 #advancement() 会自动启用遥测事件。如果你不想这样，
// 可以改用 #recipeAdvancement()；两者没有其他功能差异。
Advancement.Builder builder = Advancement.Builder.advancement();

// 设置进度的父级。你可以使用已经生成的另一个进度，
// 或使用静态 AdvancementSubProvider#createPlaceholder 方法创建占位进度。
builder.parent(AdvancementSubProvider.createPlaceholder("minecraft:story/root"));

// 设置进度的显示属性。它可以是 DisplayInfo 对象，
// 也可以直接传入值。如果直接传入值，会为你创建 DisplayInfo 对象。
builder.display(
        // 进度图标。可以是 ItemStackTemplate 或 ItemLike。
        new ItemStackTemplate(Items.GRASS_BLOCK),
        // 进度标题和描述。不要忘记为它们添加翻译！
        Component.translatable("advancements.examplemod.example_advancement.title"),
        Component.translatable("advancements.examplemod.example_advancement.description"),
        // 背景纹理。如果不想要背景纹理（非根进度），请使用 null。
        null,
        // 边框类型。有效值为 AdvancementType.TASK、CHALLENGE 或 GOAL。
        AdvancementType.GOAL,
        // 是否显示进度 toast。
        true,
        // 是否把进度公告到聊天。
        true,
        // 进度是否应隐藏。
        false
);

// 进度奖励 builder。可以用四种奖励类型中的任意一种创建，并可使用 add 前缀方法添加更多奖励。
// 也可以预先构建它，然后把生成的 AdvancementRewards 在多个进度 builder 之间复用。
builder.rewards(
    // 或者，使用 addExperience() 添加到现有 builder。
    AdvancementRewards.Builder.experience(100)
    // 或者，使用 loot() 创建新 builder。
    .addLootTable(ResourceKey.create(Registries.LOOT_TABLE, Identifier.fromNamespaceAndPath("minecraft", "chests/igloo")))
    // 或者，使用 recipe() 创建新 builder。
    .addRecipe(ResourceKey.create(Registries.RECIPE, Identifier.fromNamespaceAndPath("minecraft", "iron_ingot")))
    // 或者，使用 function() 创建新 builder。
    .runs(Identifier.fromNamespaceAndPath("examplemod", "example_function"))
);

// 向进度添加带有给定名称的条件。使用对应触发器实例的静态方法。
builder.addCriterion("pickup_dirt", InventoryChangeTrigger.TriggerInstance.hasItems(Items.DIRT));

// 添加 requirements handler。Minecraft 原生提供 allOf() 和 anyOf()，更复杂的 requirements
// 必须手动实现。只有在有两个或更多条件时才有效。
builder.requirements(AdvancementRequirements.allOf(List.of("pickup_dirt")));

// 使用给定资源位置把进度保存到磁盘。这会返回 AdvancementHolder，
// 它可以存储在变量中，并作为其他进度 builder 的父级使用。
builder.save(saver, Identifier.fromNamespaceAndPath("examplemod", "example_advancement"));
```

[codec]: ../../datastorage/codecs.md
[conditions]: conditions.md
[datagen]: ../index.md#data-generation
[entity]: pathname:///docs/entities
[function]: https://minecraft.wiki/w/Function_(Java_Edition)
[itemstackjson]: ../../items/index.md#json-representation
[loottable]: loottables/index.md
[recipe]: recipes/index.md
[registration]: ../../concepts/registries.md#methods-for-registering
[root]: #root-advancements
[text]: ../client/i18n.md#components
[tree]: #advancement-trees
[triggers]: https://minecraft.wiki/w/Advancement/JSON_format#List_of_triggers
