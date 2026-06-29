# 自定义战利品对象

由于战利品表系统很复杂，其中有多个[注册表][registries]在工作，modder 可以使用它们添加更多行为。

所有战利品表相关注册表都遵循类似模式。若要添加新的注册表条目，通常需要扩展某个类或实现某个保存功能的接口。然后，定义用于序列化的 [codec][codec]，并像平常一样使用 `DeferredRegister` 把该 codec 注册到对应注册表。这与大多数注册表（例如方块/方块状态和物品/物品堆叠）使用的“一个基础对象，多个实例”方法一致。

## 自定义战利品条目 {#custom-loot-entry-types}

若要创建自定义战利品条目，请扩展 `LootPoolEntryContainer` 或其两个直接子类之一：`LootPoolSingletonContainer` 或 `CompositeEntryBase`。为了示例，我们想创建一个返回某个[实体][entity]掉落物的战利品条目。这纯粹是示例用途，实践中直接引用另一个战利品表会更理想。先创建我们的战利品条目类：

```java
// 我们扩展 LootPoolSingletonContainer，因为我们有一个“有限”的掉落集合。
// 部分代码改编自 NestedLootTable。
public class EntityLootEntry extends LootPoolSingletonContainer {
    public static final MapCodec<EntityLootEntry> CODEC = RecordCodecBuilder.mapCodec(inst ->
        // 添加我们自己的字段。
        inst.group(
                        // 引用实体类型 id 的值。
                        BuiltInRegistries.ENTITY_TYPE.holderByNameCodec().fieldOf("entity").forGetter(e -> e.entity)
                )
                // 添加通用字段：weight、display、conditions 和 functions。
                .and(singletonFields(inst))
                .apply(inst, EntityLootEntry::new)
    );

    // 要为其抽取另一张表的实体类型 Holder。
    private final Holder<EntityType<?>> entity;

    // 常见做法是使用私有构造函数，并提供静态工厂方法。
    // 这是因为 weight、quality、conditions 和 functions 由下方 lambda 提供。
    private EntityLootEntry(Holder<EntityType<?>> entity, int weight, int quality, List<LootItemCondition> conditions, List<LootItemFunction> functions) {
        // 把 lambda 提供的参数传给 super。
        super(weight, quality, conditions, functions);
        // 设置我们的值。
        this.entity = entity;
    }

    // 静态 builder 方法，接受我们的自定义参数，并将其与提供所有条目通用值的 lambda 组合。
    public static LootPoolSingletonContainer.Builder<?> entityLoot(Holder<EntityType<?>> entity) {
        // 使用 LootPoolSingletonContainer 中定义的静态 simpleBuilder() 方法。
        return simpleBuilder((weight, quality, conditions, functions) -> new EntityLootEntry(entity, weight, quality, conditions, functions));
    }

    // 魔法发生的地方。若要添加物品堆叠，通常调用 consumer 上的 #accept。
    // 不过，在此情况下，我们让 #getRandomItems 替我们做这件事。
    @Override
    public void createItemStack(Consumer<ItemStack> consumer, LootContext context) {
        // 获取实体的战利品表。如果它不存在，会返回空战利品表，因此不需要 null 检查。
        LootTable table = context.getLevel().reloadableRegistries().getLootTable(entity.value().getDefaultLootTable());
        // 这里使用 raw 版本，因为原版也这么做。 :P
        // #getRandomItemsRaw 会替我们在抽取结果上调用 consumer#accept。
        table.getRandomItemsRaw(context, consumer);
    }

    // 告诉条目使用什么进行序列化。
    @Override
    public MapCodec<EntityLootEntry> codec() {
        return CODEC;
    }
}
```

然后在[注册][registries]中使用 map codec：

```java
public static final DeferredRegister<MapCodec<? extends LootPoolEntryContainer>> LOOT_POOL_ENTRY_TYPES =
        DeferredRegister.create(Registries.LOOT_POOL_ENTRY_TYPE, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<EntityLootEntry>> ENTITY_LOOT =
        LOOT_POOL_ENTRY_TYPES.register("entity_loot", () -> EntityLootEntry.CODEC);
```

## 自定义数值提供器 {#custom-number-providers}

若要创建自定义数值提供器，请实现 `NumberProvider` 接口。为了示例，假设我们想创建一个改变所提供数值符号的数值提供器：

```java
// 我们接受另一个数值提供器作为基础。
public record InvertedSignProvider(NumberProvider base) implements NumberProvider {
    public static final MapCodec<InvertedSignProvider> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
            NumberProviders.CODEC.fieldOf("base").forGetter(InvertedSignProvider::base)
    ).apply(inst, InvertedSignProvider::new));

    // 返回 float 值。按需使用 context 和 record 参数。
    @Override
    public float getFloat(LootContext context) {
        return -this.base.getFloat(context);
    }

    // 返回 int 值。按需使用 context 和 record 参数。
    // 重写此方法是可选的，默认实现会对 #getFloat 的结果进行四舍五入。
    @Override
    public int getInt(LootContext context) {
        return -this.base.getInt(context);
    }

    // 返回此提供器使用的战利品上下文参数集合。更多信息见下文。
    // 由于我们有基础值，直接委托给基础值。
    @Override
    public Set<ContextKey<?>> getReferencedContextParams() {
        return this.base.getReferencedContextParams();
    }

    // 告诉提供器使用什么进行序列化。
    @Override
    public MapCodec<InvertedSignProvider> codec() {
        return CODEC;
    }
}
```

和自定义战利品条目一样，我们随后在[注册][registries]中使用此 codec：

```java
public static final DeferredRegister<MapCodec<? extends NumberProvider>> LOOT_NUMBER_PROVIDER_TYPES =
        DeferredRegister.create(Registries.LOOT_NUMBER_PROVIDER_TYPE, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<? extends NumberProvider>> INVERTED_SIGN =
        LOOT_NUMBER_PROVIDER_TYPES.register("inverted_sign", () -> InvertedSignProvider.CODEC);
```

## 自定义基于等级的值 {#custom-level-based-values}

可以通过在 record 中实现 `LevelBasedValue` 接口来创建自定义 `LevelBasedValue`。同样为了示例，假设我们想反转另一个 `LevelBasedValue` 的输出：

```java
public record InvertedSignLevelBasedValue(LevelBasedValue base) implements LevelBaseValue {
    public static final MapCodec<InvertedLevelBasedValue> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
            LevelBasedValue.CODEC.fieldOf("base").forGetter(InvertedLevelBasedValue::base)
    ).apply(inst, InvertedLevelBasedValue::new));

    // 执行我们的操作。
    @Override
    public float calculate(int level) {
        return -this.base.calculate(level);
    }

    // 告诉值使用什么进行序列化。
    @Override
    public MapCodec<InvertedLevelBasedValue> codec() {
        return CODEC;
    }
}
```

同样，我们随后在[注册][registries]中使用该 codec：

```java
public static final DeferredRegister<MapCodec<? extends LevelBasedValue>> LEVEL_BASED_VALUES =
        DeferredRegister.create(Registries.ENCHANTMENT_LEVEL_BASED_VALUE_TYPE, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<InvertedSignLevelBasedValue>> INVERTED_SIGN =
        LEVEL_BASED_VALUES.register("inverted_sign", () -> InvertedSignLevelBasedValue.CODEC);
```

## 自定义战利品条件 {#custom-loot-conditions}

首先，创建实现 `LootItemCondition` 的战利品物品条件类。为了示例，假设我们只想在杀死 mob 的玩家具有某个经验等级时让条件通过：

```java
public record HasXpLevelCondition(int level) implements LootItemCondition {
    // 添加此条件需要的 context。在我们的例子中，是玩家必须拥有的经验等级。
    public static final MapCodec<HasXpLevelCondition> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
            Codec.INT.fieldOf("level").forGetter(HasXpLevelCondition::level)
    ).apply(inst, HasXpLevelCondition::new));
    
    // 在这里求值条件。从提供的 LootContext 获取必需的战利品上下文参数。
    // 在我们的例子中，我们希望 KILLER_ENTITY 至少拥有所需等级。
    @Override
    public boolean test(LootContext context) {
        @Nullable
        Entity entity = context.getOptionalParameter(LootContextParams.KILLER_ENTITY);
        return entity instanceof Player player && player.experienceLevel >= level; 
    }
    
    // 告诉游戏我们期望战利品上下文提供哪些参数。用于验证。
    @Override
    public Set<ContextKey<?>> getReferencedContextParams() {
        return ImmutableSet.of(LootContextParams.KILLER_ENTITY);
    }

    // 告诉条件使用什么进行序列化。
    @Override
    public MapCodec<HasXpLevelCondition> codec() {
        return CODEC;
    }
}
```

可以把 map codec [注册][registries]到注册表：

```java
public static final DeferredRegister<MapCodec<? extends LootItemCondition>> LOOT_CONDITION_TYPES =
        DeferredRegister.create(Registries.LOOT_CONDITION_TYPE, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<HasXpLevelCondition>> MIN_XP_LEVEL =
        LOOT_CONDITION_TYPES.register("min_xp_level", () -> HasXpLevelCondition.CODEC);
```

## 自定义战利品函数 {#custom-loot-functions}

首先，创建你自己的类并扩展 `LootItemFunction`。`LootItemFunction` 扩展 `BiFunction<ItemStack, LootContext, ItemStack>`，所以我们想使用现有物品堆叠和战利品上下文返回新的、已修改的物品堆叠。不过，几乎所有战利品函数都不是直接扩展 `LootItemFunction`，而是扩展 `LootItemConditionalFunction`。此类内置了向函数应用战利品条件的功能：只有当战利品条件适用时，函数才会应用。为了示例，我们向物品应用一个带指定等级的随机附魔：

```java
// 代码改编自原版的 EnchantRandomlyFunction 类。
// LootItemConditionalFunction 是抽象类，不是接口，所以这里不能使用 record。
public class RandomEnchantmentWithLevelFunction extends LootItemConditionalFunction {
    // 我们的 context：可选附魔列表和等级。
    private final Optional<HolderSet<Enchantment>> enchantments;
    private final int level;
    // 我们的 codec。
    public static final MapCodec<RandomEnchantmentWithLevelFunction> CODEC =
            // #commonFields 会添加 conditions 字段。
            RecordCodecBuilder.mapCodec(inst -> commonFields(inst).and(inst.group(
                    RegistryCodecs.homogeneousList(Registries.ENCHANTMENT).optionalFieldOf("enchantments").forGetter(e -> e.enchantments),
                    Codec.INT.fieldOf("level").forGetter(e -> e.level)
            ).apply(inst, RandomEnchantmentWithLevelFunction::new));
    
    public RandomEnchantmentWithLevelFunction(List<LootItemCondition> conditions, Optional<HolderSet<Enchantment>> enchantments, int level) {
        super(conditions);
        this.enchantments = enchantments;
        this.level = level;
    }
    
    // 运行我们的附魔应用逻辑。大部分内容复制自 EnchantRandomlyFunction#run。
    @Override
    public ItemStack run(ItemStack stack, LootContext context) {
        RandomSource random = context.getRandom();
        List<Holder<Enchantment>> stream = this.enchantments
                .map(HolderSet::stream)
                .orElseGet(() -> context.getLevel().registryAccess().lookupOrThrow(Registries.ENCHANTMENT).listElements().map(Function.identity()))
                .filter(e -> e.value().canEnchant(stack))
                .toList();
        Optional<Holder<Enchantment>> optional = Util.getRandomSafe(list, random);
        if (optional.isEmpty()) {
            LOGGER.warn("Couldn't find a compatible enchantment for {}", stack);
        } else {
            Holder<Enchantment> enchantment = optional.get();
            if (stack.is(Items.BOOK)) {
                stack = new ItemStack(Items.ENCHANTED_BOOK);
            }
            stack.enchant(enchantment, Mth.nextInt(random, enchantment.value().getMinLevel(), enchantment.value().getMaxLevel()));
        }
        return stack;
    }

    // 告诉函数使用什么进行序列化。
    @Override
    public MapCodec<RandomEnchantmentWithLevelFunction> codec() {
        return CODEC;
    }
}
```

随后可以把 map codec [注册][registries]到注册表：

```java
public static final DeferredRegister<MapCodec<? extends LootItemFunction>> LOOT_FUNCTION_TYPES =
        DeferredRegister.create(Registries.LOOT_FUNCTION_TYPE, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<RandomEnchantmentWithLevelFunction>> RANDOM_ENCHANTMENT_WITH_LEVEL =
        LOOT_FUNCTION_TYPES.register("random_enchantment_with_level", () -> RandomEnchantmentWithLevelFunction.CODEC);
```

[codec]: ../../../datastorage/codecs.md
[entity]: ../../../entities/index.md
[registries]: ../../../concepts/registries.md#methods-for-registering
