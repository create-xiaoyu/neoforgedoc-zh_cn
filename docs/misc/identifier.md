# 标识符

`Identifier` 是 Minecraft 中最重要的东西之一。它们用作[注册表][registries]中的键、数据或资源文件的标识符、代码中模型的引用，以及许多其他地方。`Identifier` 由两部分组成：命名空间和路径，中间用 `:` 分隔。

命名空间表示该位置指向哪个模组、资源包或数据包。例如，模组 id 为 `examplemod` 的模组会使用 `examplemod` 命名空间。Minecraft 使用 `minecraft` 命名空间。额外命名空间可以随意定义，只需要创建对应的数据文件夹；数据包通常会这样做，以便让自己的逻辑与它们集成到原版的位置保持分离。

路径是你想在自己命名空间内引用的任意对象。例如，`minecraft:cow` 是对 `minecraft` 命名空间中名为 `cow` 的东西的引用，通常这个位置会用于从实体注册表获取牛实体。另一个例子是 `examplemod:example_item`，它可能会用于从物品注册表获取你的模组的 `example_item`。

`Identifier` 只能包含小写字母、数字、下划线、点和连字符。路径还可以额外包含正斜杠。注意，由于 Java 模块限制，模组 id 不能包含连字符，这也意味着模组命名空间也不能包含连字符（它们仍允许出现在路径中）。

:::info
单独一个 `Identifier` 并不会说明我们要把它用于什么类型的对象。例如，名为 `minecraft:dirt` 的对象存在于多个地方。由接收 `Identifier` 的对象负责将它与某个对象关联起来。
:::

可以通过调用 `Identifier.fromNamespaceAndPath("examplemod", "example_item")` 或 `Identifier.parse("examplemod:example_item")` 创建新的 `Identifier`。如果使用 `withDefaultNamespace`，字符串会被用作路径，而 `minecraft` 会被用作命名空间。例如，`Identifier.withDefaultNamespace("example_item")` 会得到 `minecraft:example_item`。

可以分别使用 `Identifier#getNamespace()` 和 `#getPath()` 获取 `Identifier` 的命名空间和路径，并可以通过 `Identifier#toString` 获取组合形式。

`Identifier` 是不可变的。`Identifier` 上的所有工具方法，例如 `withPrefix` 或 `withSuffix`，都会返回新的 `Identifier`。

## 解析 `Identifier` {#resolving-identifiers}

有些地方，例如注册表，会直接使用 `Identifier`。而另一些地方会按需解析 `Identifier`。例如：

- `Identifier` 用作 GUI 背景的标识符。例如，熔炉 GUI 使用标识符 `minecraft:textures/gui/container/furnace.png`。它会映射到磁盘上的文件 `assets/minecraft/textures/gui/container/furnace.png`。注意，此标识符中需要 `.png` 后缀。
- `Identifier` 用作方块模型的标识符。例如，泥土的方块模型使用标识符 `minecraft:block/dirt`。它会映射到磁盘上的文件 `assets/minecraft/models/block/dirt.json`。注意，这里不需要 `.json` 后缀。也请注意，此标识符会自动映射到 `models` 子文件夹中。
- `Identifier` 用作客户端物品的标识符。例如，苹果的客户端物品使用标识符 `minecraft:apple`（由 `DataComponents#ITEM_MODEL` 定义）。它会映射到文件 `assets/minecraft/items/apple.json`。注意，这里不需要 `.json` 后缀。也请注意，此标识符会自动映射到 `items` 子文件夹中。
- `Identifier` 用作配方的标识符。例如，铁块合成配方使用标识符 `minecraft:iron_block`。它会映射到磁盘上的文件 `data/minecraft/recipe/iron_block.json`。注意，这里不需要 `.json` 后缀。也请注意，此标识符会自动映射到 `recipe` 子文件夹中。

`Identifier` 是否需要文件后缀，或该标识符究竟会解析为什么，取决于使用场景。

## `ResourceKey` {#resourcekeys}

`ResourceKey` 把注册表 id 和注册名组合在一起。一个例子是注册表 id 为 `minecraft:item`、注册名为 `minecraft:diamond_sword` 的注册表键。不同于 `Identifier`，`ResourceKey` 实际上指向一个唯一元素，因此能够清楚地标识某个元素。它们最常用于许多不同注册表彼此接触的上下文。一个常见用例是数据包，尤其是世界生成。

可以通过静态方法 `ResourceKey#create(ResourceKey<? extends Registry<T>>, Identifier)` 创建新的 `ResourceKey`。这里的第二个参数是注册名，而第一个参数称为注册表键。注册表键是一种特殊的 `ResourceKey`，其注册表是根注册表（即所有其他注册表的注册表）。可以通过 `ResourceKey#createRegistryKey(Identifier)` 并传入所需注册表的 id 来创建注册表键。

`ResourceKey` 会在创建时驻留（intern）。这意味着可以并且鼓励使用引用相等性（`==`）进行比较，但创建它们相对昂贵。

[registries]: ../concepts/registries.md
[sides]: ../concepts/sides.md
