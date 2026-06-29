# 配方生成 {#recipe-generation}

模组可以通过继承 `RecipeProvider` 并实现 `#buildRecipes` 来生成配方。当 consumer 接收一个 `FinishedRecipe` 视图时，该配方就会被供应给数据生成。`FinishedRecipe` 既可以手动创建并供应，也可以为了方便而用 `RecipeBuilder` 创建。

实现后，provider 必须被[添加][datagen]到 `DataGenerator`。

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(
        // 告诉生成器仅在生成服务器数据时运行
        event.includeServer(),
        MyRecipeProvider::new
    );
}
```

## `RecipeBuilder` {#recipebuilder}

`RecipeBuilder` 是用于创建待生成 `FinishedRecipe` 的便捷实现。它分别通过 `#unlockedBy`、`#group`、`#save` 和 `#getResult` 提供解锁、分组、保存以及获取配方结果的基础定义。

:::important
原版配方构建器不支持配方中的 [`ItemStack` 输出][stack]。要让已有原版配方 serializer 生成此数据，必须以不同方式构建 `FinishedRecipe`。
:::

:::warning
正在生成的物品结果必须指定有效的 `RecipeCategory`；否则会抛出 `NullPointerException`。
:::

除了 [`SpecialRecipeBuilder`][special] 之外，所有配方构建器都需要指定一个进度条件。所有配方都会生成一个条件：如果玩家之前使用过该配方，就解锁该配方。不过，还必须指定一个额外条件，允许玩家在没有任何先验知识的情况下获得该配方。如果指定的任一条件为 true，则玩家会在配方书中获得该配方。

:::tip
配方条件通常使用 `InventoryChangeTrigger`，在用户物品栏中存在某些物品时解锁配方。
:::

### ShapedRecipeBuilder

`ShapedRecipeBuilder` 用于生成有序配方。构建器可以通过 `#shaped` 初始化。保存之前，可以指定配方分组、输入符号图案、符号对应的材料定义以及配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
ShapedRecipeBuilder builder = ShapedRecipeBuilder.shaped(RecipeCategory.MISC, result)
  .pattern("a a") // 创建配方图案
  .define('a', item) // 定义该符号代表什么
  .unlockedBy("criteria", criteria) // 配方如何解锁
  .save(writer); // 向构建器添加数据
```

#### 额外校验 {#additional-validation-checks}

有序配方在构建前会执行一些额外校验：

- 必须定义图案，并且包含超过一个物品。
- 所有图案行必须宽度相同。
- 同一个符号不能被定义超过一次。
- 空格字符（`' '`）保留用于表示槽位中没有物品，因此不能被定义。
- 图案必须使用用户定义的所有符号。

### ShapelessRecipeBuilder

`ShapelessRecipeBuilder` 用于生成无序配方。构建器可以通过 `#shapeless` 初始化。保存之前，可以指定配方分组、输入材料以及配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
ShapelessRecipeBuilder builder = ShapelessRecipeBuilder.shapeless(RecipeCategory.MISC, result)
  .requires(item) // 向配方添加物品
  .unlockedBy("criteria", criteria) // 配方如何解锁
  .save(writer); // 向构建器添加数据
```

### SimpleCookingRecipeBuilder

`SimpleCookingRecipeBuilder` 用于生成熔炼、高炉、烟熏和营火烹饪配方。此外，使用 `SimpleCookingSerializer` 的自定义烹饪配方也可以用该构建器进行数据生成。构建器可分别通过 `#smelting`、`#blasting`、`#smoking`、`#campfireCooking` 或 `#cooking` 初始化。保存之前，可以指定配方分组和配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
SimpleCookingRecipeBuilder builder = SimpleCookingRecipeBuilder.smelting(input, RecipeCategory.MISC, result, experience, cookingTime)
  .unlockedBy("criteria", criteria) // 配方如何解锁
  .save(writer); // 向构建器添加数据
```

### SingleItemRecipeBuilder

`SingleItemRecipeBuilder` 用于生成切石机配方。此外，使用类似 `SingleItemRecipe.Serializer` 的 serializer 的自定义单物品配方也可以用该构建器进行数据生成。构建器可分别通过 `#stonecutting` 或构造器初始化。保存之前，可以指定配方分组和配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
SingleItemRecipeBuilder builder = SingleItemRecipeBuilder.stonecutting(input, RecipeCategory.MISC, result)
  .unlockedBy("criteria", criteria) // 配方如何解锁
  .save(writer); // 向构建器添加数据
```

## 非 `RecipeBuilder` 构建器 {#non-recipebuilder-builders}

有些配方构建器并不实现 `RecipeBuilder`，因为它们缺少所有前述配方共用的功能。

### SmithingTransformRecipeBuilder

`SmithingTransformRecipeBuilder` 用于生成会转换物品的锻造配方。此外，使用类似 `SmithingTransformRecipe.Serializer` 的 serializer 的自定义配方也可以用该构建器进行数据生成。构建器可分别通过 `#smithing` 或构造器初始化。保存之前，可以指定配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
SmithingTransformRecipeBuilder builder = SmithingTransformRecipeBuilder.smithing(template, base, addition, RecipeCategory.MISC, result)
  .unlocks("criteria", criteria) // 配方如何解锁
  .save(writer, name); // 向构建器添加数据
```

### SmithingTrimRecipeBuilder

`SmithingTrimRecipeBuilder` 用于生成护甲纹饰的锻造配方。此外，使用类似 `SmithingTrimRecipe.Serializer` 的 serializer 的自定义升级配方也可以用该构建器进行数据生成。构建器可分别通过 `#smithingTrim` 或构造器初始化。保存之前，可以指定配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
SmithingTrimRecipe builder = SmithingTrimRecipe.smithingTrim(template, base, addition, RecipeCategory.MISC)
  .unlocks("criteria", criteria) // 配方如何解锁
  .save(writer, name); // 向构建器添加数据
```

### SpecialRecipeBuilder

`SpecialRecipeBuilder` 用于为无法轻易约束到配方 JSON 格式中的动态配方（染色护甲、烟花等）生成空 JSON。构建器可以通过 `#special` 初始化。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
SpecialRecipeBuilder.special(dynamicRecipeSerializer)
  .save(writer, name); // 向构建器添加数据
```

## 条件配方 {#conditional-recipes}

[条件配方][conditional]也可以通过 `ConditionalRecipe.Builder` 进行数据生成。构建器可以使用 `#builder` 获取。

可以先调用 `#addCondition` 指定每个配方的条件，再在指定完所有条件后调用 `#addRecipe`。程序员可以按需重复此过程任意次数。

指定完所有配方后，可以在最后使用 `#generateAdvancement` 为每个配方添加进度。或者，也可以使用 `#setAdvancement` 设置条件进度。

```java
// 在 RecipeProvider#buildRecipes(writer) 中
ConditionalRecipe.builder()
  // 添加该配方的条件
  .addCondition(...)
  // 添加条件为 true 时返回的配方
  .addRecipe(...)

  // 添加下一个配方的下一组条件
  .addCondition(...)
  // 添加下一组条件为 true 时返回的下一个配方
  .addRecipe(...)

  // 创建使用上方条件和配方解锁进度的条件进度
  .generateAdvancement()
  .build(writer, name);
```

### IConditionBuilder

为了简化向条件配方添加条件的过程，避免手动构造每个条件实例，扩展的 `RecipeProvider` 可以实现 `IConditionBuilder`。该接口会添加一些方法，方便构造条件实例。

```java
// 在 ConditionalRecipe$Builder#addCondition 中
(
  // 如果 'examplemod:example_item'
  // 或 'examplemod:example_item2' 存在
  // 并且
  // 非 FALSE

  // 方法由 IConditionBuilder 定义
  and(
    or(
      itemExists("examplemod", "example_item"),
      itemExists("examplemod", "example_item2")
    ),
    not(
      FALSE()
    )
  )
)
```

## 自定义配方序列化器 {#custom-recipe-serializers}

自定义配方序列化器可以通过创建一个能够构造 `FinishedRecipe` 的构建器来进行数据生成。finished recipe 会把配方数据及其解锁进度（如果存在）编码为 JSON。此外，也会指定配方的名称和 serializer，以便知道写入位置以及加载时由什么来解码该对象。构造出 `FinishedRecipe` 后，只需要把它传给 `RecipeProvider#buildRecipes` 提供的 `Consumer`。

:::tip
`FinishedRecipe` 足够灵活，可以对任何对象转换进行数据生成，不仅限于物品。
:::

[datagen]: ../resources/index.md#data-generation
[ingredients]: ../resources/server/recipes/ingredients.md#neoforge-types
[stack]: ../resources/server/recipes/index.md#recipe-itemstack-result
[conditional]: ../resources/server/conditional.md
[special]: #specialrecipebuilder
