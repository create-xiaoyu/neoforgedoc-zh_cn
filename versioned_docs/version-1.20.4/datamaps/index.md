# 数据映射 {#data-maps}

注册表数据映射包含数据驱动、可重载的对象，它们可以附加到注册表对象上。该系统让游戏行为更容易数据驱动，因为它提供同步、冲突解决等功能，从而带来更好且更可配置的用户体验。

你可以把标签看作“注册表对象 ➜ boolean”的映射，而数据映射则是更灵活的“注册表对象 ➜ 对象”映射。

数据映射既可以附加到静态内置注册表，也可以附加到动态、数据驱动的数据包注册表。

数据映射支持通过 `/reload` 命令或任何其他会重新加载服务器资源的方式进行重载。

## 注册 {#registration}

数据映射类型应静态创建，然后注册到 `RegisterDataMapTypesEvent`（该事件在[模组事件总线][events]上触发）。`DataMapType` 可以通过 `DataMapType#builder` 使用 `DataMapType.Builder` 创建。

builder 提供了 `synced` 方法，可用于将数据映射标记为已同步，并将其发送给客户端。

一个简单的 `DataMapType` 有两个泛型参数：`R`（该数据映射面向的注册表类型）和 `T`（正在附加的值）。因此，附加到 `Item` 的 `SomeObject` 数据映射可以表示为 `DataMapType<Item, SomeObject>`。

数据映射使用 [Codec][codecs] 进行序列化和反序列化。

以下面表示数据映射值的 record 为例：

```java
public record DropHealing(
    float amount, float chance
) {
    public static final Codec<DropHealing> CODEC = RecordCodecBuilder.create(in -> in.group(
        Codec.FLOAT.fieldOf("amount").forGetter(DropHealing::amount),
        Codec.floatRange(0, 1).fieldOf("chance").forGetter(DropHealing::chance)
    ).apply(in, DropHealing::new));
}
```

:::warning
值（`T`）应为*不可变*对象，否则如果该对象被附加到标签内的所有条目上，可能导致奇怪行为（因为不会创建副本）。
:::

在此示例中，我们会使用该数据映射，让玩家丢弃物品时获得治疗。`DataMapType` 可以这样创建：

```java
public static final DataMapType<Item, DropHealing> DROP_HEALING = DataMapType.builder(
    new ResourceLocation("mymod:drop_healing"), Registries.ITEM, DropHealing.CODEC
).build();
```

然后使用 `RegisterDataMapTypesEvent#register` 将其注册到 `RegisterDataMapTypesEvent`。

## 同步 {#syncing}

同步的数据映射会将其值同步到客户端。可以使用 `DataMapType$Builder#synced(Codec<T> networkCodec, boolean mandatory)` 将数据映射标记为同步。数据映射的值随后会使用 `networkCodec` 同步。如果 `mandatory` 标志设为 `true`，不支持该数据映射的客户端（包括原版客户端）将无法连接到服务器，反之亦然。另一方面，非强制数据映射是可选的，因此不会阻止任何客户端加入。

:::tip
单独的网络 codec 可以让数据包更小，因为你可以选择发送哪些数据以及使用什么格式。否则也可以使用默认 codec。
:::

## JSON 结构和位置 {#json-structure-and-location}

数据映射从位于 `mapNamespace/data_maps/registryNamespace/registryPath/mapPath.json` 的 JSON 文件加载，其中：
- `mapNamespace` 是数据映射 ID 的命名空间
- `mapPath` 是数据映射 ID 的路径
- `registryNamespace` 是注册表 ID 的命名空间；如果命名空间为 `minecraft`，则会省略此值
- `registryPath` 是注册表 ID 的路径

更多信息请[查看专门页面][structure]。

## 用法 {#usage}

由于数据映射可用于任何注册表，它们通过 `Holder` 查询，而不是通过实际注册表对象查询。可以使用 `Holder#getData(DataMapType)` 查询数据映射值。如果该对象没有附加值，该方法会返回 `null`。

:::note
只有 reference holder 会在该方法中返回值。`Direct` holder **不会**。通常，你只会遇到 reference holder（它们由 `Registry#wrapAsHolder`、`Registry#getHolder` 或不同的 `builtInRegistryHolder` 方法返回）。
:::

继续前面的示例，我们可以这样实现预期行为：

```java
@SubscribeEvent // 在游戏事件总线上
public static void onItemDrop(final ItemTossEvent event) {
    final ItemStack stack = event.getEntity().getItem();
    // ItemStack 有一个 getItemHolder 方法，会返回 Holder<Item>，它指向该堆叠所属的物品
    //highlight-next-line
    final DropHealing value = stack.getItemHolder().getData(DROP_HEALING);
    // 由于如果物品没有附加 drop healing 值，getData 会返回 null，因此我们要防止其为 null
    if (value != null) {
        // 然后在这里直接使用这些值
        if (event.getPlayer().level().getRandom().nextFloat() > value.chance()) {
            event.getPlayer().heal(value.amount());
        }
    }
}
```

## 高级数据映射 {#advanced-data-maps}

高级数据映射是拥有额外功能的数据映射。具体来说，它们具备合并值以及通过 remover 选择性移除值的能力。对于值类似集合（如 `Map` 或 `List`）的数据映射，强烈建议实现某种合并和 remover。

除了 `T` 和 `R` 之外，`AdvancedDataMapType` 还有一个额外泛型：`VR extends DataMapValueRemover<R, T>`。这个额外泛型允许你以更高类型安全性通过数据生成移除对象。

### 创建 {#creation}

可以使用 `AdvancedDataMapType#builder` 创建 `AdvancedDataMapType`。与普通 builder 不同，该方法返回的 builder 会额外拥有两个方法（`merger` 和 `remover`），并会返回 `AdvancedDataMapType`。注册方法保持不变。

### Merger {#mergers}

高级数据映射可以通过 `AdvancedDataMapType#merger` 提供 `DataMapValueMerger`。该 merger 会用于处理多个数据包尝试向同一对象附加值时的冲突。Merger 会收到两个冲突值以及它们的来源（作为 `Either<TagKey<R>, ResourceKey<R>>`，因为值可以附加到标签中的所有条目，而不仅是单个条目），并应返回实际要附加的值。通常，merger 应简单合并这些值，除非必要（即无法合并时），不应执行“硬”覆盖。如果某个包想绕过 merger，可以通过指定对象级 `replace` 字段来实现。

设想一个场景：我们有一个向物品附加整数的数据映射：

```java
public class IntMerger implements DataMapValueMerger<Item, Integer> {
    @Override
    public Integer merge(Registry<Item> registry, Either<TagKey<Item>, ResourceKey<Item>> first, Integer firstValue, Either<TagKey<Item>, ResourceKey<Item>> second, Integer secondValue) {
        //highlight-next-line
        return firstValue + secondValue;
    }
}
```

如果两个数据包附加到同一对象，上面的 merger 会合并这些值。因此，如果第一个包向 `minecraft:carrot` 附加值 `12`，第二个包向 `minecraft:carrot` 附加值 `15`，最终值将为 `27`。不过，如果第二个包指定对象级 `replace` 字段，最终值会是 `15`，因为 merger 不会被调用。

NeoForge 在 `DataMapValueMerger` 中提供了一些用于合并列表、集合和映射的默认 merger。

默认 merger（`DataMapValueMerger#defaultMerger`）具有普通数据包中通常预期的行为：最新值（来自最高优先级数据包）会覆盖之前的值。

### Remover {#removers}

高级数据映射可以通过 `AdvancedDataMapType#remover` 提供 `DataMapValueRemover`。Remover 允许选择性移除数据映射值，本质上是一种分解。默认情况下，数据包只能移除附加到注册表条目的整个对象；而有了 remover，它可以只移除附加对象中的特定值（例如，对于 map，移除给定键的条目；对于 list，移除具有特定属性的条目）。

传给 builder 的 codec 会解码 remover 实例。随后，这些 remover 会收到当前附加的值及其来源，并应创建一个新对象替换旧值。或者，空的 `Optional` 会导致该值被完全移除。

以下是一个 remover 示例，它会从基于 `Map` 的数据映射中移除具有特定键的值：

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

考虑上面的 remover，我们正在向物品附加 string 到 string 的映射。看下面的数据映射 JSON 文件：

```json5
{
    "values": {
        //highlight-start
        "minecraft:carrot": {
            "somekey1": "value1",
            "somekey2": "value2"
        }
        //highlight-end
    }
}
```

该文件会将映射 `[somekey1=value1, somekey2=value2]` 附加到 `minecraft:carrot` 物品。现在，另一个数据包可以叠在它上面，只移除键为 `somekey1` 的值，如下：

```json5
{
    "remove": {
        // 由于 remover 会被解码为字符串，这里可以使用字符串作为值。如果它被解码为对象，则需要使用对象。
        //highlight-next-line
        "minecraft:carrot": "somekey1"
    }
}
```

第二个数据包被读取并应用后，附加到 `minecraft:carrot` 物品的新值将为 `[somekey2=value2]`。

## 数据生成 {#datagen}

数据映射可以通过 `DataMapProvider` [生成][datagen]。你应扩展该类，然后重写 `generate` 方法来创建条目，类似标签生成。

考虑开头的 drop healing 示例，我们可以这样生成一些值：

```java
public class DropHealingGen extends DataMapProvider {

    public DropHealingGen(PackOutput packOutput, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        super(packOutput, lookupProvider);
    }

    @Override
    protected void gather() {
        // 在下面的示例中，我们不需要强制替换任何值，因为没有提供 merger 时这就是默认行为，所以第三个参数可以为 false。

        // 如果你为数据映射提供了 merger，那么第三个参数在设为 true 时会导致旧值被覆盖，而不会调用 merger
        builder(DROP_HEALING)
            // 始终让丢弃 minecraft:fox_food 标签中任意物品的实体恢复 12 颗心
            .add(ItemTags.FOX_FOOD, new DropHealing(12, 1f), false)
            // 让丢弃金合欢木船的实体有 10% 概率恢复一点生命
            .add(Items.ACACIA_BOAT.builtInRegistryHolder(), new DropHealing(1, 0.1f), false);
    }
}
```

:::tip
如果你想把值附加到可选依赖添加的对象上，有一些 `add` 重载接受原始 `ResourceLocation`。在这种情况下，还应通过可变参数提供[加载条件][conditional]以避免崩溃。
:::

[events]: ../concepts/events.md
[codecs]: ../datastorage/codecs.md
[structure]: ./structure.md
[datagen]: ../resources/index.md#data-generation
[conditional]: ../resources/server/conditional.md
