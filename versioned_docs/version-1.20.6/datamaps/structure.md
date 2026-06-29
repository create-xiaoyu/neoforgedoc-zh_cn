# JSON 结构 {#json-structure}

在本页中，我们会使用一个数据映射作为示例，它的值对象包含两个 float 键：`amount` 和 `chance`。该对象的 codec 可在[这里][datamapregistration]找到。

## 位置 {#location}

数据映射从位于 `mapNamespace/data_maps/registryNamespace/registryPath/mapPath.json` 的 JSON 文件加载，其中：

- `mapNamespace` 是数据映射 ID 的命名空间
- `mapPath` 是数据映射 ID 的路径
- `registryNamespace` 是注册表 ID 的命名空间
- `registryPath` 是注册表 ID 的路径

:::note
如果注册表命名空间为 `minecraft`，则会省略该命名空间。
:::

示例：

- 对于名为 `mymod:drop_healing`、面向 `minecraft:item` 注册表（如示例所示）的数据映射，路径为 `mymod/data_maps/item/drop_healing.json`。
- 对于名为 `somemod:somemap`、面向 `minecraft:block` 注册表的数据映射，路径为 `somemod/data_maps/block/somemap.json`。
- 对于名为 `example:stuff`、面向 `somemod:custom` 注册表的数据映射，路径为 `example/data_maps/somemod/custom/stuff.json`。

## 全局 `replace` 字段 {#global-replace-field}

JSON 文件有一个可选的全局 `replace` 字段，类似标签；当它为 `true` 时，会移除该数据映射之前附加的所有值。这对想完全改变整个数据映射的数据包很有用。

## 加载条件 {#loading-conditions}

数据映射文件支持[加载条件][conditional]，可通过 `neoforge:conditions` 数组在根级别和条目级别使用。

## 添加值 {#adding-values}

可以使用 `values` 映射将值附加到对象。每个键表示要附加值的单个注册表条目的 ID，或以 `#` 开头的标签键。如果是标签，同一个值会附加到该标签中的所有条目。键就是要附加的对象。

```json5
{
    "values": {
        // 将值附加到胡萝卜物品
        "minecraft:carrot": {
            "amount": 12,
            "chance": 1
        },
        // 将值附加到 logs 标签中的所有物品
        "#minecraft:logs": {
            "amount": 1,
            "chance": 0.1
        }
    }
}
```

:::info
对于[高级数据映射][advanceddatamaps]，上述结构会调用 merger。如果你不想为某个特定对象调用 merger，则必须使用类似以下结构：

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
:::

## 移除值 {#removing-values}

JSON 文件也可以使用 `remove` 数组移除之前附加到对象的值：

```json5
{
    // 移除附加到苹果和土豆的值
    "remove": ["minecraft:apple", "minecraft:potato"]
}
```

该数组包含要从中移除值的注册表条目 ID 或标签列表。

:::warning
移除会发生在当前 JSON 文件中的值已附加之后，因此你可以使用移除功能移除通过标签附加到对象的值：

```json5
{
    "values": {
        "#minecraft:logs": 12
    },
    // 从金合欢原木移除该值，这样除金合欢外的所有原木都会附加值 12
    "remove": ["minecraft:acacia_log"]
}
```
:::

:::info
对于提供自定义 remover 的[高级数据映射][advanceddatamaps]，可以通过把 `remove` 数组转换为映射来提供 remover 的参数。
假设 remover 对象序列化为字符串，并会为基于 `Map` 的数据映射移除给定键对应的值：

```json5
{
    "remove": {
        // remover 会从该值（此例中为 `somekey1`）反序列化，
        // 并应用到附加到胡萝卜物品的值
        "minecraft:carrot": "somekey1"
    }
}
```
:::

[datamapregistration]: ./index.md#registration
[conditional]: ../resources/server/conditional.md
[advanceddatamaps]: ./index.md#advanced-data-maps
