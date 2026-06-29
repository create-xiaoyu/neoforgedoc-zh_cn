# Ingredient {#ingredients}

`Ingredient` 是面向物品输入的谓词处理器，用于检查某个 `ItemStack` 是否满足作为配方有效输入的条件。所有接收输入的[原版配方][recipes]都会使用一个 `Ingredient` 或一个 `Ingredient` 列表，后者随后会合并为单个 `Ingredient`。

## 自定义 Ingredient {#custom-ingredients}

可以通过将 `type` 设置为 [ingredient 序列化器][serializer]的名称来指定自定义 ingredient，但[复合 ingredient][compound] 例外。未指定 type 时，会使用原版 ingredient。也可以通过调用 `ICustomIngredient#toVanilla` 轻松在[数据生成][datagen]中使用自定义 ingredient。

### NeoForge 类型 {#neoforge-types}

NeoForge 提供了一些额外的 `Ingredient` 类型供程序员实现。

#### CompoundIngredient

虽然功能上相同，但复合 ingredient 会替代在配方中实现 ingredient 列表的方式。它们作为集合 OR 工作，传入的堆叠必须至少属于所提供 ingredient 中的一个。进行此更改是为了让自定义 ingredient 能在列表中正确工作。因此，**不需要**指定 type。

```json5
// 对于某个输入
[
    // 这些 ingredient 中至少有一个必须匹配才会成功
    {
      // Ingredient
    },
    {
        // 自定义 ingredient
        "type": "examplemod:example_ingredient"
    }
]
```

#### DataComponentIngredient

`DataComponentIngredient` 会比较 `ItemStack` 上的物品、伤害值和[数据组件][datacomponents]。当 `strict` 为 `true` 时，会检查 `ItemStack` 是否精确匹配。否则，只要指定的组件匹配，该 ingredient 就会通过。可以通过将 `type` 指定为 `neoforge:components` 来使用它。

```json5
// 对于某个输入
{
    "type": "neoforge:components",
    // 可以是单个物品，也可以是物品列表
    "items": "examplemod:example_item",
    "components": {
        // 添加组件信息
    },
    // true 要求精确匹配
    // false 只要求指定组件匹配
    "strict": true
}
```

### IntersectionIngredient

`IntersectionIngredient` 作为集合 AND 工作，传入的堆叠必须匹配所有提供的 ingredient。这里必须至少提供两个 ingredient。可以通过将 `type` 指定为 `neoforge:intersection` 来使用它。

```json5
// 对于某个输入
{
    "type": "neoforge:intersection",

    // 所有这些 ingredient 都必须返回 true 才会成功
    "children": [
        {
            // Ingredient 1
        },
        {
            // Ingredient 2
        }
        // ...
    ]
}
```

### DifferenceIngredient

`DifferenceIngredient` 作为集合减法（SUB）工作，传入的堆叠必须匹配第一个 ingredient，但不得匹配第二个 ingredient。可以通过将 `type` 指定为 `neoforge:difference` 来使用它。

```json5
// 对于某个输入
{
    "type": "neoforge:difference",
    "base": {
        // 堆叠属于的 ingredient
    },
    "subtracted": {
        // 堆叠不属于的 ingredient
    }
}
```

## 创建自定义 Ingredient {#creating-custom-ingredients}

可以通过实现 `ICustomIngredient` 并将关联的 [IngredientType][type] [注册][registering]到 `NeoForgeRegistries.Keys.INGREDIENT_TYPES` 来创建自定义 ingredient。

### ICustomIngredient

需要实现四个重要方法：

| 方法       | 描述
|:---------:|:---
`test`      | 如果堆叠匹配此 ingredient，则返回 true。
`getItems`  | 返回此 ingredient 接受的堆叠列表；不过它不需要穷尽所有情况，因为这只用于显示目的。
`isSimple`  | 如果需要测试堆叠上的信息，则返回 `false`；如果只需要检查物品，则返回 `true`。
`getType`   | 返回此 ingredient 的[类型][type]。

### IngredientType

`IngredientType` 包含两个值：用于编码和解码 ingredient 的 [map codec][codec]，以及当 `ICustomIngredient#isSimple` 返回 `false` 时用于同步 ingredient 的 [`StreamCodec`][streamcodec]。如果 `#isSimple` 为 `true`，则 `IngredientType` 有一个只接收 map codec 的构造器重载。

`IngredientType` 需要被[注册][registering]。

```java
// 对于某个 DeferredRegister<IngredientType<?>> REGISTRAR
public static final DeferredHolder<IngredientType<?>, IngredientType<ExampleIngredient>> EXAMPLE_INGREDIENT = REGISTRAR.register(
  "example_ingredient", () -> new IngredientType(...)
);

// 在 ExampleIngredient 中
@Override
public IngredientType<?> getType() {
  return EXAMPLE_INGREDIENT.get();
}
```

[recipes]: https://minecraft.wiki/w/Recipe#List_of_recipe_types
[compound]: #compoundingredient
[type]: #ingredienttype
[registering]: ../../../concepts/registries.md
[codec]: ../../../datastorage/codecs.md
[datagen]: ../../../datagen/recipes.md
[datacomponents]: ../../../items/datacomponents.md
[streamcodec]: ../../../networking/streamcodecs.md
