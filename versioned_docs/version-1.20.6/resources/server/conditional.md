# 条件加载数据 {#conditionally-loaded-data}

有时，模组开发者可能希望使用另一个 mod 的信息来包含数据驱动对象，却不想显式把该 mod 作为依赖。另一些情况则可能是在其他 mod 条目存在时，用它们替换某些对象。这可以通过条件子系统完成。

## 实现 {#implementations}

条件会从顶层 `neoforge:conditions` 对象数组中加载，这些对象表示要检查的条件。如果指定的所有条件都满足，则会加载 JSON 的其余部分；如果值不是对象，则加载 `neoforge:value`；否则会被丢弃。

```json5
{
    "neoforge:conditions": [
        // 条件 1
        {
        
        },
        // 条件 2
        {

        }
    ],

    // 对象的其余部分
    // ...
}
```

所有 JSON 文件都支持条件；不过，只有少数数据提供器已被直接修补以支持[数据生成][datagen]。目前，以下数据生成器支持条件：

- 通过 `RecipeOutput#withConditions` 支持的配方
- 通过 `conditionally` 支持的 `JsonCodecProvider` 实现（例如 `SpriteSourceProvider`）
- 通过 `DataMapProvider.Builder#add` 支持的数据映射

:::note
不满足加载条件的战利品表不会被忽略，而是会被替换为空战利品表。
:::

```json5 title="仅在 examplemod mod 已加载时才会加载的示例配方"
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
    "category": "redstone",
    "key": {
        "#": {
            "item": "examplemod:example_planks"
        }
    },
    "pattern": [
        "##",
        "##",
        "##"
    ],
    "result": {
        "count": 3,
        "item": "mymod:compat_door"
    }
}
```

## 条件 {#conditions}

### True 和 False {#true-and-false}

布尔条件不包含任何数据，并返回该条件的预期值。它们由 `neoforge:true` 和 `neoforge:false` 表示。

```json5
// 对于某个条件
{
    // 始终返回 true（或对于 'neoforge:false' 返回 false）
    "type": "neoforge:true"
}
```

### Not、And 和 Or {#not-and-and-or}

布尔运算符条件由被操作的条件组成，并应用相应逻辑。它们由 `neoforge:not`、`neoforge:and` 和 `neoforge:or` 表示。


```json5
// 对于某个条件
{
    // 反转所存储条件的结果
    "type": "neoforge:not",
    "value": {
        // 一个条件
    }
}
```

```json5
// 对于某个条件
{
    // 对存储的条件执行 AND（或对于 'neoforge:or' 执行 OR）
    "type": "neoforge:and",
    "values": [
        {
            // 第一个条件
        },
        {
            // 第二个要 AND 的条件（或对于 'neoforge:or' 要 OR 的条件）
        }
    ]
}
```

### Mod 已加载 {#mod-loaded}

只要当前应用中加载了给定 id 的指定 mod，`ModLoadedCondition` 就会返回 true。它由 `neoforge:mod_loaded` 表示。

```json5
// 对于某个条件
{
    "type": "neoforge:mod_loaded",
    // 如果 'examplemod' 已加载，则返回 true
    "modid": "examplemod"
}
```

### 物品存在 {#item-exists}

只要给定物品已在当前应用中注册，`ItemExistsCondition` 就会返回 true。它由 `neoforge:item_exists` 表示。

```json5
// 对于某个条件
{
    "type": "neoforge:item_exists",
    // 如果 'examplemod:example_item' 已注册，则返回 true
    "item": "examplemod:example_item"
}
```

### 标签为空 {#tag-empty}

只要给定物品标签内没有任何物品，`TagEmptyCondition` 就会返回 true。它由 `neoforge:tag_empty` 表示。

```json5
// 对于某个条件
{
    "type": "neoforge:tag_empty",
    // 如果 'examplemod:example_tag' 是没有条目的物品标签，则返回 true
    "tag": "examplemod:example_tag"
}
```

## 创建自定义条件 {#creating-custom-conditions}

可以通过实现 `ICondition` 并为其创建 [map codec][codec] 来创建自定义条件。

### ICondition {#icondition}

条件需要实现 `ICondition#test(IContext)` 方法。如果对象应被加载，该方法返回 `true`；否则返回 `false`。

:::note
每个 `#test` 都可以访问某个表示游戏状态的 `IContext`。目前，这只允许从注册表中获取标签。
:::

:::info
某些对象可能早于标签加载。在这些情况下，条件上下文会是 `IContext.EMPTY`。
:::

`ICondition#codec` 方法应返回用于编码和解码该条件的 codec。该 codec **必须**被[注册][registered]到 `NeoForgeRegistries#CONDITION_SERIALIZERS` 注册表。该 codec 注册时使用的名称，将是在 `type` 字段中引用该条件时使用的名称。


[datagen]: ../index.md#data-generation
[condition]: #icondition
[codec]: ../../datastorage/codecs
[registered]: ../../concepts/registries
