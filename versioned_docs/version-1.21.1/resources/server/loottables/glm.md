# 全局战利品修改器

全局战利品修改器（Global Loot Modifiers，简称 GLM）是一种数据驱动的掉落修改方式，无需覆盖几十甚至几百个原版战利品表，也能处理那些需要与其他 mod 的战利品表交互、但又不知道加载了哪些 mod 的效果。

GLM 的工作方式是先抽取关联的[战利品表][loottable]，然后把 GLM 应用到该表抽取结果上。GLM 也是叠加式的，而不是“最后加载者获胜”，以允许多个 mod 修改同一个战利品表；这类似于[标签][tags]。

若要注册 GLM，你需要三样东西：

- 一个表示你的战利品修改器的 JSON 文件。此文件包含修改所需的所有数据，允许数据包调整你的效果。它位于 `data/<namespace>/loot_modifiers/<path>.json`。
- 一个实现 `IGlobalLootModifier` 或扩展 `LootModifier`（后者又实现 `IGlobalLootModifier`）的类。此类包含让修改器工作的代码。
- 一个用于编码和解码你的战利品修改器类的 map [codec][codec]。通常它会在战利品修改器类中实现为 `public static final` 字段。

## 战利品修改器 JSON

此文件包含与你的修改器相关的所有值，例如应用概率、要添加的物品等。JSON 位于 `data/<namespace>/loot_modifiers/<path>.json`，其中 `<namespace>` 和 `<path>` 是唯一 [`Identifier`][identifier] 的部分。建议尽可能避免硬编码值，这样数据包制作者如果愿意就可以调整平衡。战利品修改器至少必须包含两个字段，并可能根据情况包含更多字段：

- `type` 字段包含战利品修改器的注册名。
- `conditions` 字段是此修改器激活所需战利品表条件的列表。
- 根据所使用的 codec，可能需要或可选额外属性。

:::tip
GLM 的常见用例是向某个特定战利品表添加额外战利品。为实现这一点，可以使用 [`neoforge:loot_table_id` 条件][loottableid]。
:::

示例用法大致如下：

```json5
{
    // 这是战利品修改器的注册名
    "type": "examplemod:my_loot_modifier",
    "conditions": [
        // 这里放战利品表条件
    ],
    // 战利品修改器通常提供的可选属性，
    // 表示修改器应应用的顺序，
    // 从高到低。
    // 通常默认为 1000。
    "priority": 900,
    // 由 codec 指定的额外属性
    "field1": "somestring",
    "field2": 10,
    "field3": "minecraft:dirt"
}
```

## `IGlobalLootModifier` 和 `LootModifier`

若要实际把战利品修改器应用到战利品表，必须指定一个 `IGlobalLootModifier` 实现。大多数情况下，你会想使用 `LootModifier` 子类，它会为你处理条件和优先级等内容。首先，在我们的战利品修改器类中扩展 `LootModifier`：

```java
// 不能使用 record，因为 record 不能扩展其他类。
public class MyLootModifier extends LootModifier {
    // codec 如何工作见下文。
    public static final MapCodec<MyLootModifier> CODEC = ...;
    // 我们的额外属性。
    private final String field1;
    private final int field2;
    private final Item field3;
    
    // 第一个构造函数参数是条件列表。其余是我们的额外属性。
    public MyLootModifier(LootItemCondition[] conditions, int priority, String field1, int field2, Item field3) {
        super(conditions, priority);
        this.field1 = field1;
        this.field2 = field2;
        this.field3 = field3;
    }
    
    // 在这里返回我们的 codec。
    @Override
    public MapCodec<? extends IGlobalLootModifier> codec() {
        return CODEC;
    }
    
    // 魔法发生的地方。如有需要，在这里使用你的额外属性。
    // 参数是现有战利品和战利品上下文。
    @Override
    protected ObjectArrayList<ItemStack> doApply(ObjectArrayList<ItemStack> generatedLoot, LootContext context) {
        // 在这里把你的物品添加到 generatedLoot。
        return generatedLoot;
    }
}
```

:::info
修改器返回的掉落列表会按 `priority` 顺序（从高到低）传入其他修改器。因此，修改后的战利品可以并且应预期会被另一个战利品修改器继续修改。
:::

## 战利品修改器 Codec

若要告诉游戏我们的战利品修改器存在，必须为其定义并[注册][register]一个 [codec][codec]。复用前面带三个字段的示例，它大致如下：

```java
public static final MapCodec<MyLootModifier> CODEC = RecordCodecBuilder.mapCodec(inst -> 
        // LootModifier#codecStart 会添加 conditions 字段。
        LootModifier.codecStart(inst).and(inst.group(
                Codec.STRING.fieldOf("field1").forGetter(e -> e.field1),
                Codec.INT.fieldOf("field2").forGetter(e -> e.field2),
                BuiltInRegistries.ITEM.byNameCodec().fieldOf("field3").forGetter(e -> e.field3)
        )).apply(inst, MyLootModifier::new)
);
```

然后，把 codec [注册][register]到注册表：

```java
public static final DeferredRegister<MapCodec<? extends IGlobalLootModifier>> GLOBAL_LOOT_MODIFIER_SERIALIZERS =
        DeferredRegister.create(NeoForgeRegistries.Keys.GLOBAL_LOOT_MODIFIER_SERIALIZERS, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<MyLootModifier>> MY_LOOT_MODIFIER =
        GLOBAL_LOOT_MODIFIER_SERIALIZERS.register("my_loot_modifier", () -> MyLootModifier.CODEC);
```

## 内置战利品修改器

NeoForge 开箱提供了一个可供使用的战利品修改器：

### `neoforge:add_table`

此战利品修改器会抽取第二个战利品表，并把结果添加到应用该修改器的战利品表。

```json5
{
    "type": "neoforge:add_table",
    "conditions": [], // 必需的战利品条件
    "priority": 1000, // 可选的执行优先级
    "table": "minecraft:chests/abandoned_mineshaft" // 要抽取的第二张表
}
```

## 数据生成 {#datagen}

GLM 可以通过 [datagen][datagen] 生成。通过继承 `GlobalLootModifierProvider` 完成：

```java
public class MyGlobalLootModifierProvider extends GlobalLootModifierProvider {
    // 从 `GatherDataEvent` 获取参数。
    public MyGlobalLootModifierProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> registries) {
        super(output, registries, ExampleMod.MOD_ID);
    }
    
    @Override
    protected void start() {
        // 调用 #add 添加新的 GLM。这也会在 global_loot_modifiers.json 中添加对应条目。
        this.add(
                // 修改器名称。它会成为文件名。
                "my_loot_modifier_instance",
                // 要添加的战利品修改器。为了示例，我们添加一个天气战利品条件。
                new MyLootModifier(new LootItemCondition[] {
                        WeatherCheck.weather().setRaining(true).build()
                }, 900, "somestring", 10, Items.DIRT),
                // 数据加载条件列表。注意这些与修改器自身上指定的战利品条件无关。
                // 为了示例，我们添加一个 mod loaded 条件。
                // #add 还有一个重载，接受条件 vararg 而不是列表。
                List.of(new ModLoadedCondition("create"))
        );
    }
}
```

和所有数据提供器一样，必须把提供器注册到 `GatherDataEvent`：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void onGatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，请先调用 event.createDatapackRegistryObjects(...)

    event.createProvider(MyGlobalLootModifierProvider::new);
}
```

[codec]: ../../../datastorage/codecs.md
[datagen]: ../../index.md#data-generation
[loottable]: index.md
[loottableid]: lootconditions.md#neoforgeloot_table_id
[register]: ../../../concepts/registries.md#methods-for-registering
[identifier]: pathname:///docs/misc/identifier
[tags]: ../tags.md
