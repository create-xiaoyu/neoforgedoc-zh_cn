# 配方 {#recipes}

配方是一种在 Minecraft 世界中将若干对象转换为其他对象的方式。虽然原版系统只处理物品转换，但整个系统可以扩展为使用程序员创建的任何对象。

## 数据驱动配方 {#data-driven-recipes}

原版中的大多数配方实现都通过 JSON 进行数据驱动。这意味着创建新配方不需要模组，只需要一个[数据包][datapack]。关于如何创建这些配方并将其放入模组 `resources` 文件夹中的完整说明，可在 [Minecraft Wiki][wiki] 查看。

配方可以作为完成[进度][advancement]的奖励，在配方书中获得。配方进度始终以 `minecraft:recipes/root` 作为父级，以免显示在进度界面上。获得配方进度的默认条件，是检查用户是否因使用一次该配方，或通过 `/recipe` 等命令接收该配方而解锁了它：

```js
// 在某个配方进度 json 中
"has_the_recipe": { // 条件标签
  // 如果使用了 examplemod:example_recipe，则成功
  "trigger": "minecraft:recipe_unlocked",
  "conditions": {
    "recipe": "examplemod:example_recipe"
  }
}
//...
"requirements": [
  [
    "has_the_recipe"
    // ... 其他要用 OR 判断以解锁配方的条件标签
  ]
]
```

数据驱动配方及其解锁进度可以通过 `RecipeProvider` [生成][datagen]。

## 配方管理器 {#recipe-manager}

配方通过 `RecipeManager` 加载并存储。任何与获取可用配方相关的操作都由此管理器处理。需要了解两个重要方法：

 方法           | 描述
 :---:          | :---
`getRecipeFor`  | 获取第一个匹配当前输入的配方。
`getRecipesFor` | 获取所有匹配当前输入的配方。

每个方法都接收一个 `RecipeType`，表示正在应用什么方式来使用配方（合成、熔炼等）；一个保存输入配置的 `Container`；以及当前关卡，它会与容器一起传给 `Recipe#matches`。

:::tip
NeoForge 提供了 `RecipeWrapper` 工具类，它扩展 `Container`，用于包装 `IItemHandler` 并将其传给需要 `Container` 参数的方法。

```java
// 在某个带有 IItemHandlerModifiable handler 的方法中
recipeManger.getRecipeFor(RecipeType.CRAFTING, new RecipeWrapper(handler), level);
```
:::

## 额外功能 {#additional-features}

NeoForge 为配方 schema 及其实现提供了一些额外行为，以便更细致地控制系统。

### 配方 ItemStack 结果 {#recipe-itemstack-result}

除了 `minecraft:stonecutting` 配方外，所有原版配方序列化器都会扩展 `result` 标签，使其在某些情况下接收完整的 `ItemStack` 作为 `JsonObject`，而不仅仅是物品名称和数量。

```js
// 在某个配方 JSON 中
"result": {
  // 要作为结果给予的注册表物品名称
  "item": "examplemod:example_item",
  // 要返回的物品数量
  "count": 4,
  // 堆叠的标签数据，也可以是字符串
  "nbt": {
      // 在这里添加标签数据
  }
}
```

:::note
对于无法正确表示为 JSON 对象的数据（例如 `IntArrayTag`），`nbt` 标签也可以改为包含字符串化 NBT（或 SNBT）的字符串。
:::

### 条件配方 {#conditional-recipes}

配方及其解锁进度可以根据存在的信息（模组已加载、物品存在等）[有条件地加载并提供默认值][conditional]。

### 更大的合成网格 {#larger-crafting-grids}

默认情况下，原版将合成网格的最大宽度和高度声明为 3x3 正方形。可以在 `FMLCommonSetupEvent` 中调用 `ShapedRecipe#setCraftingSize`，传入新的宽度和高度来扩展它。

:::caution
`ShapedRecipe#setCraftingSize` **不是**线程安全的。因此，应通过 `FMLCommonSetupEvent#enqueueWork` 将其加入同步工作队列。
:::

配方中的更大合成网格可以[通过数据生成][datagen]。

### Ingredient 类型 {#ingredient-types}

添加了一些额外的 [ingredient 类型][ingredients]，允许配方拥有会检查标签数据的输入，或将多个 ingredient 合并为单个输入检查器。

[datapack]: https://minecraft.wiki/w/Data_pack
[wiki]: https://minecraft.wiki/w/Recipe
[advancement]: ../advancements.md
[datagen]: ../../../datagen/recipes.md
[conditional]: ../conditional.md#implementations
[ingredients]: ./ingredients.md#neoforge-types
