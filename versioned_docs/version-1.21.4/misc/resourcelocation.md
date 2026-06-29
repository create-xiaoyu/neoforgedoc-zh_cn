# 资源位置 {#resource-locations}

`ResourceLocation` 是 Minecraft 中最重要的概念之一。它们会被用作[注册表][registries]中的键、数据或资源文件的标识符、代码中模型的引用，以及许多其他地方。`ResourceLocation` 由两部分组成：命名空间和路径，中间用 `:` 分隔。

命名空间表示该位置引用的是哪个模组、资源包或数据包。例如，mod id 为 `examplemod` 的模组会使用 `examplemod` 命名空间。Minecraft 使用 `minecraft` 命名空间。额外命名空间可以通过创建对应的数据文件夹随意定义；这通常由数据包完成，用来把自己的逻辑与其接入原版的位置分离开来。

路径是在你的命名空间内对你想要的任意对象的引用。例如，`minecraft:cow` 是对 `minecraft` 命名空间中名为 `cow` 的某物的引用；通常这个位置会用于从实体注册表获取牛实体。另一个例子是 `examplemod:example_item`，它很可能用于从物品注册表获取你的模组的 `example_item`。

`ResourceLocation` 只能包含小写字母、数字、下划线、点和连字符。路径还可以额外包含正斜杠。注意，由于 Java 模块限制，mod id 不能包含连字符，因此模组命名空间也不能包含连字符（但路径中仍然允许使用连字符）。

:::info
`ResourceLocation` 本身并不会说明我们要用它引用哪种对象。例如，名为 `minecraft:dirt` 的对象存在于多个地方。由接收 `ResourceLocation` 的对象决定如何将某个对象与它关联起来。
:::

可以通过调用 `ResourceLocation.fromNamespaceAndPath("examplemod", "example_item")` 或 `ResourceLocation.parse("examplemod:example_item")` 创建新的 `ResourceLocation`。如果使用 `withDefaultNamespace`，该字符串会被用作路径，并使用 `minecraft` 作为命名空间。因此，例如 `ResourceLocation.withDefaultNamespace("example_item")` 会得到 `minecraft:example_item`。

可以分别使用 `ResourceLocation#getNamespace()` 和 `#getPath()` 获取 `ResourceLocation` 的命名空间和路径，并可以通过 `ResourceLocation#toString` 获取组合后的形式。

`ResourceLocation` 是不可变的。`ResourceLocation` 上的所有工具方法，例如 `withPrefix` 或 `withSuffix`，都会返回新的 `ResourceLocation`。

## 解析 `ResourceLocation` {#resolving-resourcelocations}

有些地方（例如注册表）会直接使用 `ResourceLocation`。不过，另一些地方会在需要时解析 `ResourceLocation`。例如：

- `ResourceLocation` 可用作 GUI 背景的标识符。例如，熔炉 GUI 使用资源位置 `minecraft:textures/gui/container/furnace.png`。它会映射到磁盘上的文件 `assets/minecraft/textures/gui/container/furnace.png`。注意，此资源位置中需要 `.png` 后缀。
- `ResourceLocation` 可用作方块模型的标识符。例如，泥土的方块模型使用资源位置 `minecraft:block/dirt`。它会映射到磁盘上的文件 `assets/minecraft/models/block/dirt.json`。这里不需要 `.json` 后缀。还要注意，此资源位置会自动映射到 `models` 子文件夹中。
- `ResourceLocation` 可用作客户端物品的标识符。例如，苹果的客户端物品使用资源位置 `minecraft:apple`（由 `DataComponents#ITEM_MODEL` 定义）。它会映射到文件 `assets/minecraft/items/apple.json`。这里不需要 `.json` 后缀。还要注意，此资源位置会自动映射到 `items` 子文件夹中。
- `ResourceLocation` 可用作配方的标识符。例如，铁块合成配方使用资源位置 `minecraft:iron_block`。它会映射到磁盘上的文件 `data/minecraft/recipe/iron_block.json`。这里不需要 `.json` 后缀。还要注意，此资源位置会自动映射到 `recipe` 子文件夹中。

`ResourceLocation` 是否需要文件后缀，或者资源位置具体会解析为什么，取决于用例。

## `ModelResourceLocation`

`ModelResourceLocation` 是一种用于方块状态的特殊资源位置，它包含第三部分，称为变体。Minecraft 主要使用它们来区分模型的不同变体。变体是由方块状态属性-值对组成的逗号分隔字符串（例如 `facing=north,waterlogged=false`；没有方块状态属性的方块则为空），并通过 `#` 追加到普通资源位置后面。

`ModelResourceLocation` 是[仅客户端][sides]类。这意味着服务端引用此类会因 `NoClassDefFoundError` 崩溃。

## `ResourceKey`

`ResourceKey` 将注册表 id 和注册表名称组合在一起。例如，一个注册表键可能具有注册表 id `minecraft:item` 和注册表名称 `minecraft:diamond_sword`。与 `ResourceLocation` 不同，`ResourceKey` 实际上会引用唯一元素，因此可以清楚地标识某个元素。它们最常用于许多不同注册表互相接触的上下文中。一个常见用例是数据包，尤其是世界生成。

可以通过静态方法 `ResourceKey#create(ResourceKey<? extends Registry<T>>, ResourceLocation)` 创建新的 `ResourceKey`。这里第二个参数是注册表名称，第一个参数则称为注册表键。注册表键是一种特殊的 `ResourceKey`，它的注册表是根注册表（也就是所有其他注册表的注册表）。可以使用所需注册表的 id 通过 `ResourceKey#createRegistryKey(ResourceLocation)` 创建注册表键。

`ResourceKey` 在创建时会被驻留。这意味着可以且建议使用引用相等（`==`）进行比较，但它们的创建成本相对较高。

[registries]: ../concepts/registries.md
[sides]: ../concepts/sides.md
