# Ingredient {#ingredients}

`Ingredient` 是面向物品输入的谓词处理器，用于检查某个 `ItemStack` 是否满足作为配方有效输入的条件。所有接收输入的[原版配方][recipes]都会使用一个 `Ingredient` 或一个 `Ingredient` 列表，后者随后会合并为单个 `Ingredient`。

## 自定义 Ingredient {#custom-ingredients}

可以通过将 `type` 设置为 [ingredient 序列化器][serializer]的名称来指定自定义 ingredient，但[复合 ingredient][compound] 例外。未指定 type 时，`type` 默认为原版 ingredient `minecraft:item`。自定义 ingredient 也可以轻松用于[数据生成][datagen]。

### NeoForge 类型 {#neoforge-types}

NeoForge 提供了一些额外的 `Ingredient` 类型供程序员实现。

#### CompoundIngredient

虽然功能上相同，但复合 ingredient 会替代在配方中实现 ingredient 列表的方式。它们作为集合 OR 工作，传入的堆叠必须至少属于所提供 ingredient 中的一个。进行此更改是为了让自定义 ingredient 能在列表中正确工作。因此，**不需要**指定 type。

```js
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

#### StrictNBTIngredient

`StrictNBTIngredient` 会比较 `ItemStack` 上的物品、伤害值和 share tag（由 `IForgeItem#getShareTag` 定义），要求完全等价。可以通过将 `type` 指定为 `forge:nbt` 来使用它。

```js
// 对于某个输入
{
  "type": "forge:nbt",
  "item": "examplemod:example_item",
  "nbt": {
    // 添加 nbt 数据（必须与堆叠上的数据完全匹配）
  }
}
```

### PartialNBTIngredient

`PartialNBTIngredient` 是 [`StrictNBTIngredient`][nbt] 的较宽松版本，因为它会对单个或一组物品进行比较，并且只比较 share tag（由 `IForgeItem#getShareTag` 定义）中指定的键。可以通过将 `type` 指定为 `forge:partial_nbt` 来使用它。

```js
// 对于某个输入
{
  "type": "forge:partial_nbt",

  // 必须指定 'item' 或 'items'
  // 如果两者都指定，只会读取 'item'
  "item": "examplemod:example_item",
  "items": [
    "examplemod:example_item",
    "examplemod:example_item2"
    // ...
  ],

  "nbt": {
    // 只检查 'key1' 和 'key2' 是否等价
    // 堆叠中的所有其他键都不会被检查
    "key1": "data1",
    "key2": {
      // Data 2
    }
  }
}
```

### IntersectionIngredient

`IntersectionIngredient` 作为集合 AND 工作，传入的堆叠必须匹配所有提供的 ingredient。这里必须至少提供两个 ingredient。可以通过将 `type` 指定为 `forge:intersection` 来使用它。

```js
// 对于某个输入
{
  "type": "forge:intersection",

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

`DifferenceIngredient` 作为集合减法（SUB）工作，传入的堆叠必须匹配第一个 ingredient，但不得匹配第二个 ingredient。可以通过将 `type` 指定为 `forge:difference` 来使用它。

```js
// 对于某个输入
{
  "type": "forge:difference",
  "base": {
    // 堆叠属于的 ingredient
  },
  "subtracted": {
    // 堆叠不属于的 ingredient
  }
}
```

## 创建自定义 Ingredient {#creating-custom-ingredients}

可以通过为创建的 `Ingredient` 子类实现 `IIngredientSerializer` 来创建自定义 ingredient。

:::tip
自定义 ingredient 应继承 `AbstractIngredient`，因为它提供了一些有用抽象，便于实现。
:::

### Ingredient 子类 {#ingredient-subclass}

每个 ingredient 子类需要实现三个重要方法：

 方法          | 描述
 :---:         | :---
getSerializer  | 返回用于读取和写入 ingredient 的[序列化器][serializer]。
test           | 如果输入对此 ingredient 有效，则返回 true。
isSimple       | 如果 ingredient 会匹配堆叠的标签，则返回 false。`AbstractIngredient` 子类需要定义此行为，而 `Ingredient` 子类默认返回 `true`。

所有其他已定义方法都留给读者根据 ingredient 子类需要自行使用。

### IIngredientSerializer

`IIngredientSerializer` 子类型必须实现三个方法：

 方法            | 描述
 :---:           | :---
parse (JSON)     | 将 `JsonObject` 转换为 `Ingredient`。
parse (Network)  | 读取网络缓冲区以解码 `Ingredient`。
write            | 将 `Ingredient` 写入网络缓冲区。

此外，`Ingredient` 子类应实现 `Ingredient#toJson`，以便用于[数据生成][datagen]。`AbstractIngredient` 子类会将 `#toJson` 设为抽象方法，要求实现该方法。

之后，应声明一个静态实例来保存初始化后的序列化器，然后使用 `CraftingHelper#register` 注册它，注册可以在 `RecipeSerializer` 的 `RegisterEvent` 期间完成，也可以在 `FMLCommonSetupEvent` 期间完成。`Ingredient` 子类会在 `Ingredient#getSerializer` 中返回该序列化器的静态实例。

```java
// 在某个序列化器类中
public static final ExampleIngredientSerializer INSTANCE = new ExampleIngredientSerializer();

// 在某个事件处理器类中
@SubscribeEvent // 在模组事件总线上
public static void registerSerializers(RegisterEvent event) {
  event.register(ForgeRegistries.Keys.RECIPE_SERIALIZERS,
    helper -> CraftingHelper.register(registryName, INSTANCE)
  );
}

// 在某个 ingredient 子类中
@Override
public IIngredientSerializer<? extends Ingredient> getSerializer() {
  return INSTANCE;
}
```

:::tip
如果使用 `FMLCommonSetupEvent` 注册 ingredient 序列化器，必须通过 `FMLCommonSetupEvent#enqueueWork` 将其加入同步工作队列，因为 `CraftingHelper#register` 不是线程安全的。
:::

[recipes]: https://minecraft.wiki/w/Recipe#List_of_recipe_types
[nbt]: #strictnbtingredient
[serializer]: #iingredientserializer
[compound]: #compoundingredient
[datagen]: ../../../datagen/recipes.md
