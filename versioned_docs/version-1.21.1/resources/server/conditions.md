# 数据加载条件

有时，如果另一个 mod 存在，或者任何 mod 添加了另一种矿石等，你可能希望禁用或启用某些功能。对于这些用例，NeoForge 添加了数据加载条件。它们最初称为配方条件，因为配方是该系统最早的用例，但后来已经扩展到其他系统。这也是为什么某些内置条件仅限于物品。

大多数 JSON 文件都可以在根部可选声明 `neoforge:conditions` 块，它会在数据文件实际加载前被求值。当且仅当所有条件通过时，加载才会继续；否则该数据文件会被忽略。（此规则的例外是[战利品表][loottable]，它们会被替换为空战利品表。）

```json5
{
    "neoforge:conditions": [
        {
            // 条件 1
        },
        {
            // 条件 2
        },
        // ...
    ],
    // 数据文件的其余部分
}
```

:::note
如果要加载的值不是 map/object，则它会存储在 `neoforge:value` 中：

```json5
{
    "neoforge:conditions": [ /* ...*/ ],
    "neoforge:value": 2 // 要加载的值
}
```
:::

例如，如果我们只想在 id 为 `examplemod` 的 mod 存在时加载文件，该文件大致如下：

```json5
{
    // highlight-start
    "neoforge:conditions": [
        {
            "type": "neoforge:mod_loaded",
            "modid": "examplemod"
        }
    ],
    // highlight-end
    "type": "minecraft:crafting_shaped",
    // ...
}
```

:::note
大多数原版文件已经被修补为使用 `ConditionalCodec` 包装器来使用条件。不过，并非所有系统，尤其是不使用 [codec][codec] 的系统，都能使用条件。若要了解某个数据文件是否能使用条件，请检查其底层 codec 定义。
:::

## 内置条件

### `neoforge:always` 和 `neoforge:never`

这些条件不包含任何数据，并返回预期值。

```json5
{
    // 始终返回 true（或对于 "neoforge:never" 返回 false）
    "type": "neoforge:always"
}
```

:::tip
使用 `neoforge:never` 条件可以非常干净地禁用任何数据文件。只需在所需位置放置包含以下内容的文件：

```json5
{"neoforge:conditions":[{"type":"neoforge:never"}]}
```

以这种方式禁用文件**不会**导致日志刷屏。
:::

### `neoforge:not`

此条件接受另一个条件并反转它。

```json5
{
    // 反转所存储条件的结果
    "type": "neoforge:not",
    "value": {
        // 另一个条件
    }
}
```

### `neoforge:and` 和 `neoforge:or`

这些条件接受要操作的条件，并应用预期逻辑。接受的条件数量没有限制。

```json5
{
    // 把存储的条件一起 AND（或对于 "neoforge:or" 一起 OR）
    "type": "neoforge:and",
    "values": [
        {
            // 第一个条件
        },
        {
            // 第二个条件
        }
    ]
}
```

### `neoforge:mod_loaded`

如果给定 mod id 的 mod 已加载，此条件返回 true，否则返回 false。

```json5
{
    "type": "neoforge:mod_loaded",
    // 如果 "examplemod" 已加载，返回 true
    "modid": "examplemod"
}
```

### `neoforge:registered`

如果特定注册表中具有给定注册名的对象已经注册，此条件返回 true，否则返回 false。

```json5
{
    "type": "neoforge:registered",
    // 要检查值的注册表
    // 默认为 `minecraft:item`
    "registry": "minecraft:item",
    // 如果 "examplemod:example_item" 已注册，返回 true
    "value": "examplemod:example_item"
}
```

### `neoforge:tag_empty`

如果给定注册表[标签][tag]为空，此条件返回 true，否则返回 false。

```json5
{
    "type": "neoforge:tag_empty",
    // 要检查标签的注册表
    // 默认为 `minecraft:item`
    "registry": "minecraft:item",
    // 如果 "examplemod:example_tag" 是空标签，返回 true
    "tag": "examplemod:example_tag"
}
```

### `neoforge:feature_flags_enabled`

如果提供的[功能标志][flags]已启用，此条件返回 true，否则返回 false。

```json5
{
    "type": "neoforge:feature_flags_enabled",
    // 如果 "examplemod:example_feature" 已启用，返回 true
    "flags": [
        "examplemod:example_feature"
    ]
}
```

## 创建自定义条件

可以通过实现 `ICondition` 及其 `#test(IContext)` 方法，并为其创建[map codec][codec] 来创建自定义条件。`#test` 中的 `IContext` 参数可访问游戏状态的一些部分。目前，这只允许你从注册表查询标签。某些带条件的对象可能早于标签加载，在这种情况下 context 会是 `IContext.EMPTY`，且根本不包含任何标签信息。

例如，假设我们想实现一个 `xor` 条件，那么条件大致如下：

```java
public record XorCondition(ICondition first, ICondition second) implements ICondition {
    public static final MapCodec<XorCondition> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
            ICondition.CODEC.fieldOf("first").forGetter(XorCondition::first),
            ICondition.CODEC.fieldOf("second").forGetter(XorCondition::second)
    ).apply(inst, XorCondition::new));

    @Override
    public boolean test(ICondition.IContext context) {
        return this.first.test(context) ^ this.second.test(context);
    }

    @Override
    public MapCodec<? extends ICondition> codec() {
        return CODEC;
    }
}
```

条件是 codec 的注册表。因此，我们需要[注册][register]我们的 codec，如下：

```java
public static final DeferredRegister<MapCodec<? extends ICondition>> CONDITION_CODECS =
        DeferredRegister.create(NeoForgeRegistries.Keys.CONDITION_CODECS, ExampleMod.MOD_ID);

public static final Supplier<MapCodec<XorCondition>> XOR =
        CONDITION_CODECS.register("xor", () -> XorCondition.CODEC);
```

然后，我们就可以在某个数据文件中使用我们的条件（假设我们把条件注册在 `examplemod` 命名空间下）：

```json5
{
    "neoforge:conditions": [
        {
            "type": "examplemod:xor",
            "first": {
                // 要么此条件为 true
                "type": "..."
            },
            "second": {
                // 要么此条件为 true，但不能两者都为 true！
                "type": "..."
            }
        }
    ],
    // 数据文件的其余部分
}
```

## 数据生成 {#datagen}

虽然任何数据包 JSON 文件都可以使用加载条件，但只有少数[数据提供器][datagen]已经被修改为能够生成它们。这些包括：

- [`RecipeProvider`][recipeprovider]（通过 `RecipeOutput#withConditions`），包括配方进度
- `JsonCodecProvider` 及其子类 `SpriteSourceProvider`
- [`DataMapProvider`][datamapprovider]
- [`GlobalLootModifierProvider`][glmprovider]
- [`DatapackBuiltinEntriesProvider`][datapackentries]（通过 `Map<ResourceKey<?>, List<ICondition>>` 参数）

对于条件本身，`NeoForgeConditions` 类为每种内置条件类型提供静态辅助方法，返回对应的 `ICondition`。

[codec]: ../../datastorage/codecs.md
[datagen]: ../index.md#data-generation
[datamapprovider]: datamaps/index.md#data-generation
[datapackentries]: ../../concepts/registries.md#data-generation-for-datapack-registries
[flags]: pathname:///docs/advanced/featureflags
[glmprovider]: loottables/glm.md#datagen
[loottable]: loottables/index.md
[recipeprovider]: recipes/index.md#data-generation
[register]: ../../concepts/registries.md
[tag]: tags.md
