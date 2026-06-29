import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 附魔

附魔是可以应用到工具和其他物品上的特殊效果。从 1.21 开始，附魔以[数据组件][Data Components]形式存储在物品上，在 JSON 中定义，并由所谓的附魔效果组件组成。游戏过程中，特定物品上的附魔包含在 `DataComponents.ENCHANTMENTS` 组件中，具体为一个 `ItemEnchantments` 实例。

可以通过在你命名空间的 `enchantment` 数据包子文件夹中创建 JSON 文件来添加新附魔。例如，若要创建名为 `examplemod:example_enchant` 的附魔，需要创建文件 `data/examplemod/enchantment/example_enchantment.json`。

## 附魔 JSON 格式

```json5
{
    // 将用作附魔游戏内名称的文本 component。
    // 可以是翻译键，也可以是字面字符串。
    // 如果使用翻译键，记得在 lang 文件中翻译它！
    "description": {
        "translate": "enchantment.examplemod.enchant_name"
    },
    
    // 此附魔可以应用到哪些物品。
    // 可以是物品 id，例如 "minecraft:trident"；
    // 也可以是物品 id 列表，例如 ["examplemod:red_sword", "examplemod:blue_sword"]；
    // 或物品标签，例如 "#examplemod:enchantable/enchant_name"。
    // 注意，这不会让附魔在附魔台中为这些物品出现。
    "supported_items": "#examplemod:enchantable/enchant_name",

    // （可选）此附魔会在附魔台中或作为附魔提供器的一部分为哪些物品出现。
    // 若要让附魔在附魔台中为该物品显示，它必须添加到 `minecraft:in_enchanting_table` 标签。
    // `minecraft:non_treasure` 条目默认已经在附魔台标签中。
    // 可以是物品、物品列表或物品标签。
    // 如果未指定，它与 `supported_items` 相同。
    "primary_items": [
        "examplemod:item_a",
        "examplemod:item_b"
    ],

    // （可选）哪些附魔与此附魔互斥。
    // 可以是附魔 id，例如 "minecraft:sharpness"；
    // 也可以是附魔 id 列表，例如 ["minecraft:sharpness", "minecraft:fire_aspect"]；
    // 或附魔标签，例如 "#examplemod:exclusive_to_enchant_name"。
    // 原版机制不会把互斥附魔添加到同一物品上。
    "exclusive_set": "#examplemod:exclusive_to_enchant_name",
    
    // 此附魔出现在附魔台中的可能性。
    // 范围为 [1, 1024]。
    "weight": 6,
    
    // 此附魔允许达到的最高等级。
    // 范围为 [1, 255]。
    "max_level": 3,
    
    // 此附魔的最大成本，以“附魔能力”衡量。
    // 它对应但不等同于玩家需要满足才能赋予此附魔的等级阈值。
    // 详情见下文。
    // 实际成本会位于此值和 min_cost 之间。
    "max_cost": {
        "base": 45,
        "per_level_above_first": 9
    },
    
    // 指定此附魔的最小成本；其他同上。
    "min_cost": {
        "base": 2,
        "per_level_above_first": 8
    },

    // 此附魔在铁砧中为物品修复增加的等级成本。成本会乘以附魔等级。
    // 如果物品具有 DataComponentTypes.STORED_ENCHANTMENTS 组件，成本会减半。在原版中，这只适用于附魔书。
    // 范围为 [1, inf)。
    "anvil_cost": 2,
    
    // （可选）此附魔在哪些槽位组中提供效果的列表。
    // 槽位组定义为 EquipmentSlotGroup 枚举的可能值之一。
    // 原版中包括：`any`、`hand`、`mainhand`、`offhand`、`armor`、`feet`、`legs`、`chest`、`head` 和 `body`。
    "slots": [
        "mainhand"
    ],

    // 此附魔提供的效果，作为附魔效果组件映射（继续阅读）。
    "effects": {
        "examplemod:custom_effect": [
            {
                "effect": {
                    "type": "minecraft:add",
                    "value": {
                        "type": "minecraft:linear",
                        "base": 1,
                        "per_level_above_first": 1
                    }
                }
            }
        ]
    }
}
```

### 附魔成本与等级 {#enchantment-costs-and-levels}

`max_cost` 和 `min_cost` 字段指定创建此附魔所需附魔能力的边界。不过，实际使用这些值的流程有些绕。

首先，附魔台会考虑周围方块的 `IBlockExtension#getEnchantPowerBonus()` 返回值。然后，它调用 `EnchantmentHelper#getEnchantmentCost` 为每个槽位推导“基础等级”。该等级在游戏中显示为菜单里附魔旁边的绿色数字。对于每个附魔，基础等级会由从物品附魔能力派生出的随机值修改两次（附魔能力是从 `DataComponents#ENCHANTABLE` 数据组件通过 `Enchantable#value` 提取的返回值），如下：

`(Modified Level) = (Base Level) + random.nextInt(e / 4 + 1) + random.nextInt(e / 4 + 1)`，其中 `e` 是附魔能力分数。

这个修改后等级会上下随机调整 15%，然后最终用于选择附魔。若要让你的附魔被选中，此等级必须落在该附魔的成本边界内。

实际而言，这意味着你附魔定义中的成本值可能高于 30，有时远高于 30。例如，对于附魔能力为 10 的物品，附魔台可能产生最高 1.15 * (30 + 2 * (10 / 4) + 1) = 40 成本的附魔。

## 附魔效果组件

附魔效果组件是专门注册的[数据组件][Data Components]，决定附魔如何运作。组件类型定义其效果，而它包含的数据用于告知或修改该效果。例如，`minecraft:damage` 组件会按其数据决定的数量修改武器造成的伤害。

原版定义了各种[内置附魔效果组件][built-in enchantment effect components]，用于实现所有原版附魔。

### 自定义附魔效果组件

应用自定义附魔效果组件的逻辑必须完全由其创建者实现。首先，你应定义一个类或 record，用于保存实现给定效果所需的信息。例如，我们创建一个示例 record 类 `Increment`：

```java
// 定义一个带示例数据的 record。
public record Increment(int value) {
    public static final Codec<Increment> CODEC = RecordCodecBuilder.create(instance ->
            instance.group(
                    Codec.INT.fieldOf("value").forGetter(Increment::value)
            ).apply(instance, Increment::new)
    );

    public int add(int x) {
        return value() + x;
    }
}
```

附魔效果组件类型必须[注册][registered]到 `BuiltInRegistries.ENCHANTMENT_EFFECT_COMPONENT_TYPE`，它接收一个 `DataComponentType<?>`。例如，你可以按如下方式注册一个能存储 `Increment` 对象的附魔效果组件：

```java
// 在某个注册类中
public static final DeferredRegister.DataComponents ENCHANTMENT_COMPONENT_TYPES =
    DeferredRegister.createDataComponents(BuiltInRegistries.ENCHANTMENT_EFFECT_COMPONENT_TYPE, "examplemod");

public static final Supplier<DataComponentType<Increment>> INCREMENT =
    ENCHANTMENT_COMPONENT_TYPES.registerComponentType(
        "increment",
        builder -> builder.persistent(Increment.CODEC)
    );
```

现在，我们可以实现一些游戏逻辑，使用此组件修改整数值：

```java
// 位于某个可以访问 `itemStack` 的游戏逻辑中。
// `INCREMENT` 是上面定义的附魔组件类型 holder。
// `value` 是整数。
AtomicInteger atomicValue = new AtomicInteger(value);

EnchantmentHelper.runIterationOnItem(stack, (enchantmentHolder, enchantLevel) -> {
    // 从附魔 holder 获取 Increment 实例（如果这是其他附魔，则为 null）
    Increment increment = enchantmentHolder.value().effects().get(INCREMENT.get());

    // 如果此附魔有 Increment 组件，则使用它。
    if(increment != null){
        atomicValue.set(increment.add(atomicValue.get()));
    }
});

int modifiedValue = atomicValue.get();
// 在你游戏逻辑的其他位置使用现在已修改的值。
```

首先，我们调用 `EnchantmentHelper#runIterationOnItem` 的某个重载。此函数接受 `EnchantmentHelper.EnchantmentVisitor`，这是一个函数式接口，接收附魔及其等级，并会对给定 itemstack 拥有的所有附魔调用（本质上是 `BiConsumer<Holder<Enchantment>, Integer>`）。

若要实际执行调整，请使用提供的 `Increment#add` 方法。由于这位于 lambda 表达式内，我们需要使用可以原子更新的类型，例如 `AtomicInteger`，来修改此值。这也允许多个 `INCREMENT` 组件在同一物品上运行并叠加效果，就像原版中发生的那样。

### `ConditionalEffect`

把类型包装在 `ConditionalEffect<?>` 中，可以让附魔效果组件根据给定 [LootContext] 可选生效。

`ConditionalEffect` 提供 `ConditionalEffect#matches(LootContext context)`，它会根据其内部 `Optional<LootItemConditon>` 返回是否允许效果运行，并处理其 `LootItemCondition` 的序列化和反序列化。

原版添加了额外辅助方法来进一步简化检查这些条件的流程：`Enchantment#applyEffects()`。此方法接收一个 `List<ConditionalEffect<T>>`，求值条件，并对满足条件的 `ConditionalEffect` 所包含的每个 `T` 运行 `Consumer<T>`。由于许多原版附魔效果组件定义为 `List<ConditionalEffect<?>>`，这些可以像这样直接插入辅助方法：

```java
// `enchant` 是 Enchantment 实例。
// `lootContext` 是 LootContext 实例。
enchant.applyEffects(
    // 或任何其他你想要的 List<ConditionalEffect<T>>
    enchant.getEffects(EnchantmentEffectComponents.KNOCKBACK),
    // 用于测试条件的上下文
    lootContext,
    (effectData) -> // 按你想要的方式使用 effectData（在此示例中是 EnchantmentValueEffect）。
);
```

可以按如下方式注册包装了自定义 `ConditionalEffect` 的附魔效果组件类型：

```java
public static final DeferredHolder<DataComponentType<?>, DataComponentType<ConditionalEffect<Increment>>> CONDITIONAL_INCREMENT =
    ENCHANTMENT_COMPONENT_TYPES.register("conditional_increment",
        () -> DataComponentType.ConditionalEffect<Increment>builder()
            // 所需 ContextKeySet 取决于附魔应该做什么。
            // 它可能是 ENCHANTED_DAMAGE、ENCHANTED_ITEM、ENCHANTED_LOCATION、ENCHANTED_ENTITY 或 HIT_BLOCK 之一，
            // 因为所有这些都会把附魔等级带入上下文（以及所指示的任何其他信息）。
            .persistent(ConditionalEffect.codec(Increment.CODEC, LootContextParamSets.ENCHANTED_DAMAGE))
            .build());
```

`ConditionalEffect.codec` 的参数是泛型 `ConditionalEffect<T>` 的 codec，后面跟着某个 `ContextKeySet` 条目。

## 附魔数据生成

附魔 JSON 文件可以通过[数据生成][data generation]系统自动创建，方式是通过 `GatherDataEvent#createDatapackRegistryObjects` 把 `RegistrySetBuilder` 传入 `DatapackBuiltInEntriesProvider`。JSON 会放在 `<project root>/src/generated/data/<modid>/enchantment/<path>.json`。

关于 `RegistrySetBuilder` 和 `DatapackBuiltinEntriesProvider` 如何工作，更多信息请参阅[数据包注册表的数据生成][Data Generation for Datapack Registries]文章。

<Tabs>
<TabItem value="datagen" label="数据生成">

```java

// 此 RegistrySetBuilder 应传给你的 `GatherDataEvent` 监听器中的 DatapackBuiltinEntriesProvider。
RegistrySetBuilder BUILDER = new RegistrySetBuilder();
BUILDER.add(
    Registries.ENCHANTMENT,
    bootstrap -> bootstrap.register(
        // 为我们的附魔定义 ResourceKey。
        ResourceKey.create(
            Registries.ENCHANTMENT,
            Identifier.fromNamespaceAndPath("examplemod", "example_enchantment")
        ),
        new Enchantment(
            // 指定附魔名称的文本 Component。
            Component.literal("Example Enchantment"),  
            
            // 为我们的附魔指定附魔定义。
            new Enchantment.EnchantmentDefinition(
                // 此附魔兼容的物品 HolderSet。
                HolderSet.direct(...), 

                // 此附魔认为是 "primary" 的物品 Optional<HolderSet>。
                Optional.empty(), 

                // 附魔权重。
                30, 

                // 此附魔可以达到的最高等级。
                3, 

                // 附魔最小成本。第一个参数是基础成本，第二个是每等级成本。
                Enchantment.dynamicCost(3, 1), 

                // 附魔最大成本。同上。
                Enchantment.dynamicCost(4, 2), 

                // 附魔的铁砧成本。
                2, 

                // 此附魔在哪些 EquipmentSlotGroup 中生效的列表。
                List.of(EquipmentSlotGroup.ANY) 
            ),
            // 其他不兼容附魔的 HolderSet。
            HolderSet.empty(), 

            // 与此附魔关联的附魔效果组件及其值的 DataComponentMap。
            DataComponentMap.builder() 
                .set(MY_ENCHANTMENT_EFFECT_COMPONENT_TYPE, new ExampleData())
                .build()
        )
    )
);

```

</TabItem>

<TabItem value="json" label="JSON" default>

```json5
// 有关每个条目的更多细节，请查看上方附魔 JSON 格式章节。
{
    // 附魔的铁砧成本。
    "anvil_cost": 2,

    // 指定附魔名称的文本 Component。
    "description": "Example Enchantment",

    // 与此附魔关联的效果组件及其值的映射。
    "effects": {
        // <effect components>
    },

    // 附魔最大成本。
    "max_cost": {
        "base": 4,
        "per_level_above_first": 2
    },

    // 此附魔可以达到的最高等级。
    "max_level": 3,

    // 附魔最小成本。
    "min_cost": {
        "base": 3,
        "per_level_above_first": 1
    },

    // 此附魔在哪些 EquipmentSlotGroup 别名中生效的列表。
    "slots": [
        "any"
    ],

    // 可使用铁砧应用此附魔的物品集合。
    "supported_items": /* <supported item list> */,

    // 此附魔的权重。
    "weight": 30
}
```

</TabItem>
</Tabs>

[Data Components]: ../../../items/datacomponents.md
[Codec]: ../../../datastorage/codecs.md
[Enchantment definition Minecraft wiki page]: https://minecraft.wiki/w/Enchantment_definition
[registered]: ../../../concepts/registries.md
[Predicate]: https://minecraft.wiki/w/Predicate
[data generation]: ../../../resources/index.md#data-generation
[Data Generation for Datapack Registries]: ../../../concepts/registries.md#data-generation-for-datapack-registries
[relevant minecraft wiki page]: https://minecraft.wiki/w/Enchantment_definition#Entity_effects
[built-in enchantment effect components]: builtin.md
[LootContext]: ../loottables/index.md#loot-context
