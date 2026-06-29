# 数据映射

数据映射包含数据驱动、可重载的对象，这些对象可以附加到已注册对象上。该系统使游戏行为更容易数据驱动，因为它提供了同步或冲突解决等功能，从而带来更好、更可配置的用户体验。你可以把[标签][tags]理解为“注册表对象 ➜ boolean”的映射，而数据映射是更灵活的“注册表对象 ➜ 对象”的映射。与[标签][tags]类似，数据映射会向其对应数据映射追加内容，而不是覆盖。

数据映射既可以附加到静态内置注册表，也可以附加到动态、数据驱动的数据包注册表。数据映射支持通过 `/reload` 命令或任何其他重载服务端资源的方式进行重载。

NeoForge 为常见用例提供了各种[内置数据映射][builtin]，用于替换硬编码的原版字段。更多信息可在链接文章中找到。

## 文件位置

数据映射从位于 `<mapNamespace>/data_maps/<registryNamespace>/<registryPath>/<mapPath>.json` 的 JSON 文件加载，其中：

- `<mapNamespace>` 是数据映射 ID 的命名空间，
- `<mapPath>` 是数据映射 ID 的路径，
- `<registryNamespace>` 是注册表 ID 的命名空间（如果是 `minecraft` 则省略），并且
- `<registryPath>` 是注册表 ID 的路径。

示例：

- 对于 `minecraft:item` 注册表上名为 `mymod:drop_healing` 的数据映射（如下方示例），路径为 `mymod/data_maps/item/drop_healing.json`。
- 对于 `minecraft:block` 注册表上名为 `somemod:somemap` 的数据映射，路径为 `somemod/data_maps/block/somemap.json`。
- 对于 `somemod:custom` 注册表上名为 `example:stuff` 的数据映射，路径为 `example/data_maps/somemod/custom/stuff.json`。

## JSON 结构

数据映射文件本身可以包含以下字段：

- `replace`：一个 boolean，会在添加此文件的值之前清空数据映射。mod 绝不应发布带有此字段的内容，只应由想为自身目的覆盖此映射的包开发者使用。
- `neoforge:conditions`：[加载条件][conditions]列表。
- `values`：注册表 ID 或标签 ID 到值的映射，表示你的 mod 应向数据映射添加哪些内容。值本身的结构由数据映射的 codec 定义（见下文）。
- `remove`：要从数据映射中移除的注册表 ID 或标签 ID 列表。

### 添加值 {#adding-values}

例如，假设我们有一个用于 `minecraft:item` 注册表的数据映射对象，它带有两个 float 键 `amount` 和 `chance`。对应的数据映射文件大致如下：

```json5
{
    "values": {
        // 给胡萝卜物品附加一个值
        "minecraft:carrot": {
            "amount": 12,
            "chance": 1
        },
        // 给 logs 标签中的所有物品附加一个值
        "#minecraft:logs": {
            "amount": 1,
            "chance": 0.1
        }
    }
}
```

数据映射可以支持[合并器][mergers]，在发生冲突时会产生自定义合并行为，例如两个 mod 都为同一物品添加数据映射值时。若要避免触发合并器，可以在元素级别指定 `replace` 字段，如下：

```json5
{
    "values": {
        // 覆盖胡萝卜物品的值
        "minecraft:carrot": {
            // highlight-next-line
            "replace": true,
            // 新值会位于 value 子对象下
            "value": {
                "amount": 12,
                "chance": 1
            }
        }
    }
}
```

### 移除现有值

可以通过指定要移除的物品 ID 或标签 ID 列表来移除元素：

```json5
{
    // 即使另一个 mod 的数据映射添加了土豆，我们也不想让土豆拥有值
    "remove": [
        "minecraft:potato"
    ]
}
```

移除会在添加之后运行，因此我们可以包含一个标签，然后再次从中排除某些元素：

```json5
{
    "values": {
        "#minecraft:logs": { /* ... */ }
    },
    // 再次排除绯红菌柄
    "remove": [
        "minecraft:crimson_stem"
    ]
}
```

数据映射可以支持带有额外参数的自定义[移除器][removers]。若要提供这些参数，`remove` 列表可以转换为一个 JSON 对象，其中要移除的元素作为映射键，额外数据作为关联值。例如，假设我们的移除器对象序列化为字符串，那么移除器映射大致如下：

```json5
{
    "remove": {
        // 移除器会从值（此处为 `somekey1`）反序列化，
        // 并应用到附加在胡萝卜物品上的值
        "minecraft:carrot": "somekey1"
    }
}
```

## 自定义数据映射

首先，我们定义数据映射条目的格式。**数据映射条目必须是不可变的**，因此 record 很适合。复用上面带有两个 float 值 `amount` 和 `chance` 的示例，我们的数据映射条目大致如下：

```java
public record ExampleData(float amount, float chance) {}
```

和许多其他内容一样，数据映射使用 [codec][codecs] 进行序列化和反序列化。这意味着我们需要为稍后使用的数据映射条目提供 codec：

```java
public record ExampleData(float amount, float chance) {
    public static final Codec<ExampleData> CODEC = RecordCodecBuilder.create(instance -> instance.group(
            Codec.FLOAT.fieldOf("amount").forGetter(ExampleData::amount),
            Codec.floatRange(0, 1).fieldOf("chance").forGetter(ExampleData::chance)
    ).apply(instance, ExampleData::new));
}
```

接下来，创建数据映射本身：

```java
// 在此示例中，我们为 minecraft:item 注册表注册数据映射，因此泛型使用 Item。
// 如果你想为不同注册表创建数据映射，请相应调整类型。
public static final DataMapType<Item, ExampleData> EXAMPLE_DATA = DataMapType.builder(
        // 数据映射的 ID。此数据映射的数据映射文件会位于
        // <yourmodid>:examplemod/data_maps/item/example_data.json。
        Identifier.fromNamespaceAndPath("examplemod", "example_data"),
        // 要为其注册数据映射的注册表。
        Registries.ITEM,
        // 数据映射条目的 codec。
        ExampleData.CODEC
).build();
```

最后，在 [mod 事件总线][modbus]上的 [`RegisterDataMapTypesEvent`][events] 期间注册数据映射：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void registerDataMapTypes(RegisterDataMapTypesEvent event) {
    event.register(EXAMPLE_DATA);
}
```

### 同步

已同步的数据映射会把它们的值同步到客户端。可以通过在 builder 上调用 `#synced` 把数据映射标记为已同步，如下：

```java
public static final DataMapType<Item, ExampleData> EXAMPLE_DATA = DataMapType.builder(...)
        .synced(
                // 用于同步的 codec。可以与普通 codec 相同，但也可以是
                // 字段更少的 codec，省略客户端不需要的对象部分。
                ExampleData.CODEC,
                // 数据映射是否是强制性的。把数据映射标记为强制性会断开
                // 缺少该数据映射的客户端，包括原版客户端。
                false
        ).build();
```

### 用法

由于数据映射可用于任何注册表，它们必须通过 `Holder` 查询，而不是通过实际注册表对象查询。此外，它只对引用 holder 有效，对 `Direct` holder 无效。不过，大多数位置都会返回引用 holder，例如 `Registry#wrapAsHolder`、`Registry#getHolder` 或不同的 `builtInRegistryHolder` 方法，因此在大多数情况下这不应成为问题。

随后可以通过 `Holder#getData(DataMapType)` 查询数据映射值。如果对象没有附加数据映射值，该方法会返回 `null`。复用先前的 `ExampleData`，我们用它们让玩家拾取物品时被治疗：

```java
@SubscribeEvent // 位于游戏事件总线
public static void itemPickup(ItemEntityPickupEvent.Post event) {
    ItemStack stack = event.getOriginalStack();
    // 通过 ItemStack#getItemHolder 获取 Holder<Item>。
    Holder<Item> holder = stack.getItemHolder();
    // 从 holder 获取数据。
    //highlight-next-line
    ExampleData data = holder.getData(EXAMPLE_DATA);
    if (data != null) {
        // 值存在，所以做点事情！
        Player player = event.getPlayer();
        if (player.getLevel().getRandom().nextFloat() > data.chance()) {
            player.heal(data.amount());
        }
    }
}
```

这个流程当然也适用于 NeoForge 提供的所有数据映射。

## 高级数据映射

高级数据映射是使用 `AdvancedDataMapType` 而非标准 `DataMapType` 的数据映射（`AdvancedDataMapType` 是其子类）。它们拥有一些额外功能，即能够指定自定义合并器和自定义移除器。对于值为集合或类似集合的数据映射，例如 `List` 或 `Map`，强烈建议实现这一点。

`DataMapType` 有两个泛型 `R`（注册表类型）和 `T`（数据映射值类型），而 `AdvancedDataMapType` 还有一个额外泛型：`VR extends DataMapValueRemover<R, T>`。此泛型允许以正确类型安全性对移除器进行 datagen。

`AdvancedDataMapType` 使用 `AdvancedDataMapType#builder()` 创建，而不是 `DataMapType#builder()`，返回 `AdvancedDataMapType.Builder`。此 builder 有两个额外方法 `#remover` 和 `#merger`，分别用于指定移除器和合并器（见下文）。包括同步在内的所有其他功能保持相同。

### 合并器 {#mergers}

合并器可用于处理多个数据包尝试为同一对象添加值时的冲突。默认合并器（`DataMapValueMerger#defaultMerger`）会用新值覆盖现有值（例如来自优先级较低数据包的值），因此如果这不是期望行为，就需要自定义合并器。

合并器会获得两个冲突值、这些值要附加到的对象（作为 `Either<TagKey<R>, ResourceKey<R>>`，因为值可以附加到标签中的所有对象或单个对象）以及对象所属注册表，并应返回实际应附加的值。通常，合并器应尽可能只合并而不执行覆盖（也就是说，只有正常合并方式无法工作时才覆盖）。如果数据包想绕过合并器，应在对象上指定 `replace` 字段（见[添加值][add]）。

想象一个场景：我们有一个向物品添加整数的数据映射。我们可以通过把两个值相加来简单解决冲突，如下：

```java
public class IntMerger implements DataMapValueMerger<Item, Integer> {
    @Override
    public Integer merge(Registry<Item> registry,
            Either<TagKey<Item>, ResourceKey<Item>> first, Integer firstValue,
            Either<TagKey<Item>, ResourceKey<Item>> second, Integer secondValue) {
        return firstValue + secondValue;
    }
}
```

这样，如果一个包为 `minecraft:carrot` 指定值 12，另一个包为 `minecraft:carrot` 指定值 15，那么 `minecraft:carrot` 的最终值会是 27。如果其中任意对象指定 `"replace": true`，则使用该对象的值。如果两者都指定 `"replace": true`，则使用更高数据包的值。

最后，不要忘记在 builder 中实际指定合并器，如下：

```java
// 数据映射的类型必须与合并器类型匹配。
AdvancedDataMapType<Item, Integer> ADVANCED_MAP = AdvancedDataMapType.builder(...)
        .merger(new IntMerger())
        .build();
```

:::tip
NeoForge 在 `DataMapValueMerger` 中为列表、集合和映射提供默认合并器。
:::

### 移除器 {#removers}

与用于更复杂数据的合并器类似，移除器可用于正确处理某个元素的 `remove` 子句。默认移除器（`DataMapValueRemover.Default.INSTANCE`）会简单移除与指定对象相关的任何和所有信息，因此我们想使用自定义移除器，只移除对象数据的一部分。

传给 builder 的 codec（继续阅读）会用于解码移除器实例。随后，移除器会接收当前附加到对象的值及其来源，并应返回一个用于替换旧值的 `Optional`。或者，空 `Optional` 会导致该值被实际移除。

考虑以下移除器示例，它会从基于 `Map<String, String>` 的数据映射中移除带有特定键的值：

```java
public record MapRemover(String key) implements DataMapValueRemover<Item, Map<String, String>> {
    public static final Codec<MapRemover> CODEC = Codec.STRING.xmap(MapRemover::new, MapRemover::key);
    
    @Override
    public Optional<Map<String, String>> remove(Map<String, String> value, Registry<Item> registry, Either<TagKey<Item>, ResourceKey<Item>> source, Item object) {
        final Map<String, String> newMap = new HashMap<>(value);
        newMap.remove(key);
        return Optional.of(newMap);
    }
}
```

记住这个移除器，考虑以下数据文件：

```json5
{
    "values": {
        "minecraft:carrot": {
            "somekey1": "value1",
            "somekey2": "value2"
        }
    }
}
```

现在，考虑第二个数据文件，它的优先级高于第一个：

```json5
{
    "remove": {
        // 由于移除器解码为字符串，这里可以使用字符串作为值。
        // 如果它解码为对象，就需要使用对象。
        "minecraft:carrot": "somekey1"
    }
}
```

这样，在应用两个文件后，最终结果将是（内存中的表示）：

```json5
{
    "values": {
        "minecraft:carrot": {
            "somekey2": "value2"
        }
    }
}
```

和合并器一样，不要忘记把它们添加到 builder。注意这里我们直接使用 codec：

```java
// 假设 AdvancedData 包含某种 Map<String, String> 属性。
AdvancedDataMapType<Item, AdvancedData> ADVANCED_MAP = AdvancedDataMapType.builder(...)
        .remover(MapRemover.CODEC)
        .build();
```

## 数据生成 {#data-generation}

数据映射可以通过扩展 `DataMapProvider` 并重写 `#gather` 来创建条目，从而进行 [datagen][datagen]。复用前面的 `ExampleData`（带有 float 值 `amount` 和 `chance`），我们的 datagen 文件大致如下：

```java
public class MyDataMapProvider extends DataMapProvider {
    public MyDataMapProvider(PackOutput packOutput, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        super(packOutput, lookupProvider);
    }
    
    @Override
    protected void gather() {
        // 我们为 EXAMPLE_DATA 数据映射创建 builder，并使用 #add 添加条目。
        this.builder(EXAMPLE_DATA)
                // 开启替换。绝不要发布这样的 mod！这纯粹用于教学目的。
                .replace(true)
                // 为所有台阶添加值 "amount": 10, "chance": 1。boolean 参数控制
                // "replace" 字段，在 mod 中应始终为 false。
                .add(ItemTags.SLABS, new ExampleData(10, 1), false)
                // 为苹果添加值 "amount": 5, "chance": 0.2。
                .add(Items.APPLE.builtInRegistryHolder(), new ExampleData(5, 0.2f), false) // 也可以使用 Registry#wrapAsHolder 获取注册表对象的 holder
                // 再次移除木质台阶。
                .remove(ItemTags.WOODEN_SLABS)
                // 为 Botania 添加 mod loaded 条件，因为何乐而不为。
                .conditions(new ModLoadedCondition("botania"));
    }
}
```

这会生成以下 JSON 文件：

```json5
{
    "replace": true,
    "values": {
        "#minecraft:slabs": {
            "amount": 10,
            "chance": 1.0
        },
        "minecraft:apple": {
            "amount": 5,
            "chance": 0.2
        }
    },
    "remove": [
        "#minecraft:wooden_slabs"
    ],
    "neoforge:conditions": [
        {
            "type": "neoforge:mod_loaded",
            "modid": "botania"
        }
    ]
}
```

和所有数据提供器一样，不要忘记把提供器添加到事件：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，请先调用 event.createDatapackRegistryObjects(...)

    event.createProvider(MyDataMapProvider::new);
}
```

[builtin]: builtin.md
[codecs]: ../../../datastorage/codecs.md
[conditions]: ../conditions.md
[datagen]: ../../index.md#data-generation
[events]: ../../../concepts/events.md
[add]: #adding-values
[mergers]: #mergers
[modbus]: ../../../concepts/events.md#event-buses
[removers]: #removers
[tags]: ../tags.md
