# 配方生成 {#recipe-generation}

模组可以通过继承 `RecipeProvider` 并实现 `#buildRecipes` 来生成配方。当一个 `Recipe` 对象被提供给 `RecipeOutput` 时，该配方就会被供应给数据生成。`Recipe` 既可以手动创建并供应，也可以为了方便而用 `RecipeBuilder` 创建。

实现后，provider 必须被[添加][datagen]到 `DataGenerator`。

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(
        // 告诉生成器仅在生成服务器数据时运行
        event.includeServer(),
        output -> new MyRecipeProvider(output, event.getLookupProvider())
    );
}
```

## `RecipeBuilder` {#recipebuilder}

`RecipeBuilder` 是一个接口，用于被实现来创建要生成的 `Recipe`。它分别通过 `#unlockedBy`、`#group`、`#save` 和 `#getResult` 提供解锁、分组、保存以及获取配方结果的基础定义。

:::note
虽然原版配方构建器不支持配方中的 [`ItemStack` 输出][stack]，但可以实现 `#save` 方法来做到这一点。`#getResult` 的唯一用途是在未提供名称时确定配方名称。
:::

:::warning
对于原版 `RecipeBuilder`，正在生成的物品结果必须指定有效的 `RecipeCategory`；否则，根据其用法可能会抛出 `NullPointerException`。
:::

除了 [`SpecialRecipeBuilder`][special] 之外，所有配方构建器都需要指定一个进度条件。所有配方都会生成一个条件：如果玩家之前使用过该配方，就解锁该配方。不过，还必须指定一个额外条件，允许玩家在没有任何先验知识的情况下获得该配方。如果指定的任一条件为 true，则玩家会在配方书中获得该配方。

:::tip
配方条件通常使用 `InventoryChangeTrigger`，在用户物品栏中存在某些物品时解锁配方。
:::

### ShapedRecipeBuilder

`ShapedRecipeBuilder` 用于生成有序配方。构建器可以通过 `#shaped` 初始化。保存之前，可以指定配方分组、输入符号图案、符号对应的材料定义以及配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(output) 中
ShapedRecipeBuilder.shaped(RecipeCategory.MISC, result)
    .pattern("a a") // 创建配方图案
    .define('a', item) // 定义该符号代表什么
    .unlockedBy("criteria", criteria) // 配方如何解锁
    .save(output); // 向构建器添加数据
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
// 在 RecipeProvider#buildRecipes(output) 中
ShapelessRecipeBuilder.shapeless(RecipeCategory.MISC, result)
    .requires(item) // 向配方添加物品
    .unlockedBy("criteria", criteria) // 配方如何解锁
    .save(output); // 向构建器添加数据
```

### SimpleCookingRecipeBuilder

`SimpleCookingRecipeBuilder` 用于生成熔炼、高炉、烟熏和营火烹饪配方。此外，使用 `SimpleCookingSerializer` 的自定义烹饪配方也可以用该构建器进行数据生成。构建器可分别通过 `#smelting`、`#blasting`、`#smoking`、`#campfireCooking` 或 `#generic` 初始化。保存之前，可以指定配方分组和配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(output) 中
SimpleCookingRecipeBuilder.smelting(input, RecipeCategory.MISC, result, experience, cookingTime)
    .unlockedBy("criteria", criteria) // 配方如何解锁
    .save(output); // 向构建器添加数据
```

### SingleItemRecipeBuilder

`SingleItemRecipeBuilder` 用于生成切石机配方。此外，使用类似 `SingleItemRecipe.Serializer` 的 serializer 的自定义单物品配方也可以用该构建器进行数据生成。构建器可分别通过 `#stonecutting` 或构造器初始化。保存之前，可以指定配方分组和配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(output) 中
SingleItemRecipeBuilder.stonecutting(input, RecipeCategory.MISC, result)
    .unlockedBy("criteria", criteria) // 配方如何解锁
    .save(output); // 向构建器添加数据
```

## 非 `RecipeBuilder` 构建器 {#non-recipebuilder-builders}

有些配方构建器并不实现 `RecipeBuilder`，因为它们缺少所有前述配方共用的功能。

### SmithingTransformRecipeBuilder

`SmithingTransformRecipeBuilder` 用于生成会转换物品的锻造配方。此外，使用类似 `SmithingTransformRecipe.Serializer` 的 serializer 的自定义配方也可以用该构建器进行数据生成。构建器可分别通过 `#smithing` 或构造器初始化。保存之前，可以指定配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(output) 中
SmithingTransformRecipeBuilder.smithing(template, base, addition, RecipeCategory.MISC, result)
    .unlocks("criteria", criteria) // 配方如何解锁
    .save(output, name); // 向构建器添加数据
```

### SmithingTrimRecipeBuilder

`SmithingTrimRecipeBuilder` 用于生成护甲纹饰的锻造配方。此外，使用类似 `SmithingTrimRecipe.Serializer` 的 serializer 的自定义升级配方也可以用该构建器进行数据生成。构建器可分别通过 `#smithingTrim` 或构造器初始化。保存之前，可以指定配方解锁条件。

```java
// 在 RecipeProvider#buildRecipes(output) 中
SmithingTrimRecipe.smithingTrim(template, base, addition, RecipeCategory.MISC)
    .unlocks("criteria", criteria) // 配方如何解锁
    .save(output, name); // 向构建器添加数据
```

### SpecialRecipeBuilder

`SpecialRecipeBuilder` 用于为无法轻易约束到配方 JSON 格式中的动态配方（染色护甲、烟花等）生成空 JSON。构建器可以通过 `#special` 初始化。

```java
// 在 RecipeProvider#buildRecipes(output) 中
SpecialRecipeBuilder.special(category -> new MyDynamicRecipe(category))
    .save(output, name); // 向构建器添加数据
```

## 条件配方 {#conditional-recipes}

[条件配方][conditional]也可以进行数据生成，方式是使用接收 `ICondition` 的 `#accept` 重载，或在调用 `#withConditions` 指定 `ICondition` 后传入 `RecipeOutput`。

```java
// 在 RecipeProvider#buildRecipes(output) 中
ShapedRecipeBuilder.shaped(RecipeCategory.MISC, result)
    .pattern("a a") // 创建配方图案
    .define('a', item) // 定义该符号代表什么
    .unlockedBy("criteria", criteria) // 配方如何解锁
    .save(output.withConditions(
        // 加载该配方的条件
        new ItemExistsCondition("other_mod", "other_mod_item")
    )
); // 向构建器添加数据

output.accept(
    name, // 配方名称
    recipeObj, // 配方实例
    advancementHolder, // 包含进度名称和进度实例的 holder
    // 加载该配方的条件
    new ItemExistsCondition("other_mod", "other_mod_item")
);
```

### IConditionBuilder

为了简化向条件配方添加条件的过程，避免手动构造每个条件实例，扩展的 `RecipeProvider` 可以实现 `IConditionBuilder`。该接口会添加一些方法，方便构造条件实例。

```java
// 在 RecipeProvider#buildRecipes(output) 中
ShapedRecipeBuilder.shaped(RecipeCategory.MISC, result)
    .pattern("a a") // 创建配方图案
    .define('a', item) // 定义该符号代表什么
    .unlockedBy("criteria", criteria) // 配方如何解锁
    .save(output.withConditions(
        // 加载该配方的条件
        itemExists("other_mod", "other_mod_item")
    )
); // 向构建器添加数据

output.accept(
    name, // 配方名称
    recipeObj, // 配方实例
    advancementHolder, // 包含进度名称和进度实例的 holder
    // 加载该配方的条件
    itemExists("other_mod", "other_mod_item")
);
```

## 自定义配方序列化器 {#custom-recipe-serializers}

自定义配方序列化器可以通过创建一个能够构造 `Recipe` 的构建器来进行数据生成。该构建器会把配方及其解锁进度（如果存在）编码为 JSON。此外，也会指定配方的名称和 serializer，以便知道写入位置以及加载时由什么来解码该对象。构造出 `Recipe` 后，只需要把它传给 `RecipeProvider#buildRecipes` 提供的 `RecipeOutput`。

[datagen]: ../resources/index.md#data-generation
[ingredients]: ../resources/server/recipes/ingredients.md#neoforge-types
[stack]: ../resources/server/recipes/index.md#recipe-itemstack-result
[conditional]: ../resources/server/conditional.md
[special]: #specialrecipebuilder
