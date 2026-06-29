# 自定义配方 {#custom-recipes}

每个配方定义都由三个组件组成：保存数据并使用提供的输入处理执行逻辑的 `Recipe` 实现；表示配方将在哪个类别或上下文中使用的 `RecipeType`；以及负责解码配方数据并处理网络通信的 `RecipeSerializer`。具体如何使用配方由实现者决定。

## Recipe {#recipe}

`Recipe` 接口描述配方数据和执行逻辑。这包括匹配输入并提供对应结果。由于配方子系统默认执行物品转换，输入会通过某个 `Container` 子类型提供。

:::caution
传入配方的 `Container` 应当被视为其中内容不可变。任何可变操作都应通过 `ItemStack#copy` 在输入副本上执行。
:::

为了能从管理器中取得配方实例，`#matches` 必须返回 true。该方法会检查提供的容器，判断对应输入是否有效。可以调用 `Ingredient#test` 用 `Ingredient` 进行验证。

如果该配方被选中，随后会使用 `#assemble` 构建结果；该方法可以使用输入中的数据来创建结果。

:::tip
`#assemble` 应始终产生一个唯一的 `ItemStack`。如果不确定 `#assemble` 是否已经做到这一点，请在返回前对结果调用 `ItemStack#copy`。
:::

大多数其他方法纯粹用于与配方书集成。

```java
public record ExampleRecipe(Ingredient input, int data, ItemStack output) implements Recipe<Container> {
    // 在这里实现方法
}
```

:::note
虽然上面的示例使用了 record，但你自己的实现并不一定要这样做。
:::

## RecipeType {#recipetype}

`RecipeType` 负责定义配方将在哪个类别或上下文中使用。例如，如果某个配方要在熔炉中烧炼，它的类型就是 `RecipeType#SMELTING`；如果要在高炉中烧炼，则类型就是 `RecipeType#BLASTING`。

如果现有类型都不匹配该配方的使用上下文，那么必须[注册][registries]一个新的 `RecipeType`。

随后，新的配方子类型必须在 `Recipe#getType` 中返回该 `RecipeType` 实例。

```java
// 对于某个 Supplier<RecipeType<?>> EXAMPLE_TYPE
// 在 ExampleRecipe 中
@Override
public RecipeType<?> getType() {
  return EXAMPLE_TYPE.get();
}
```

## RecipeSerializer {#recipeserializer}

`RecipeSerializer` 负责为关联的 `Recipe` 子类型解码 JSON 并处理网络通信。序列化器解码出的每个配方都会作为唯一实例保存到 `RecipeManager` 中。`RecipeSerializer` 必须被[注册][registries]。

`RecipeSerializer` 只需要实现两个方法：

| 方法      | 描述
|:-----------:|:----------
`codec`       | 用于将配方读写到磁盘的 [map codec][codec]。
`streamCodec` | 用于通过网络发送配方的[流编解码器][streamcodec]。

随后，新的配方子类型必须在 `Recipe#getSerializer` 中返回该 `RecipeSerializer` 实例。

```java
// 对于某个 DeferredHolder<RecipeSerializer<?>, ExampleRecipeSerializer> EXAMPLE_SERIALIZER
// 在 ExampleRecipe 中
@Override
public RecipeSerializer<?> getSerializer() {
  return EXAMPLE_SERIALIZER.get();
}
```

:::tip
有一些实用的编解码器可以让配方数据的读写更轻松。`Ingredient` 拥有 `#CODEC`、`#CODEC_NONEMPTY` 和 `#CONTENTS_STREAM_CODEC`，而 `ItemStack` 可以使用 `#STRICT_CODEC` 和 `#STREAM_CODEC`。
:::

## 构建 JSON {#building-the-json}

自定义配方 JSON 与其他[配方][json]存放在相同位置。指定的 `type` 应表示**配方序列化器**的注册名。任何额外数据都由序列化器在解码期间指定。

```json5
{
    // 自定义序列化器注册名
    "type": "examplemod:example_serializer",
    "input": {
        // 某个 Ingredient 输入
    },
    "data": 0, // 配方所需的某些数据
    "output": {
        // 某个物品栈输出
    }
}
```

## 非物品逻辑 {#non-item-logic}

如果物品并不是配方输入或结果的一部分，那么 [`RecipeManager`][manager] 提供的普通方法就派不上用场。此时应在自定义 `Recipe` 实例中额外添加用于测试配方有效性和/或提供结果的方法。然后可以通过 `RecipeManager#getAllRecipesFor` 取得该特定 `RecipeType` 的所有配方，再使用新实现的方法检查配方和/或提供结果。

```java
// 在某个 Recipe 子实现 ExampleRecipe 中

// 检查该位置的方块是否匹配已存储的数据
boolean matches(Level level, BlockPos pos);

// 创建要设置到指定位置的方块状态
BlockState assemble(HolderLookup.Provider lookupProvider);

// 在某个管理器类中
public Optional<ExampleRecipe> getRecipeFor(Level level, BlockPos pos) {
  return level.getRecipeManager()
    .getAllRecipesFor(exampleRecipeType) // 获取所有配方
    .stream() // 遍历该类型的所有配方
    .filter(recipe -> recipe.matches(level, pos)) // 检查配方输入是否有效
    .findFirst(); // 找到第一个输入匹配的配方
}
```

## 数据生成 {#data-generation}

所有自定义配方，无论输入或输出数据是什么，都可以使用 `RecipeProvider` 提供给 `RecipeOutput#accept` 以进行[数据生成][datagen]。

[registries]: ../../../concepts/registries.md#methods-for-registering
[json]: https://minecraft.wiki/w/Recipe#JSON_format
[codec]: ../../../datastorage/codecs.md
[manager]: ./index.md#recipe-manager
[datagen]: ../../../datagen/recipes.md#custom-recipe-serializers
[streamcodec]: ../../../networking/streamcodecs.md
