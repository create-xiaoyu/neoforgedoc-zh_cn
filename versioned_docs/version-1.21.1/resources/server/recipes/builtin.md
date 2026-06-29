# 内置配方类型 {#built-in-recipe-types}

Minecraft 开箱即用地提供了多种配方类型和序列化器供你使用。本文会说明每种配方类型，以及如何生成它们。

## 合成 {#crafting}

合成配方通常在工作台、合成器，或模组添加的工作台和机器中使用。它们的配方类型是 `minecraft:crafting`。

### 有序合成 {#shaped-crafting}

一些最重要的配方，例如工作台、木棍或大多数工具，都是通过有序配方创建的。这些配方由合成图案或形状定义（因此称为“有序”），物品必须按该图案放入。来看一个示例：

```json5
{
    "type": "minecraft:crafting_shaped",
    "category": "equipment",
    "key": {
        "#": "minecraft:stick",
        "X": "minecraft:iron_ingot"
    },
    "pattern": [
        "XXX",
        " # ",
        " # "
    ],
    "result": {
        "count": 1,
        "id": "minecraft:iron_pickaxe"
    }
}
```

逐行来看：

- `type`：有序配方序列化器的 id，即 `minecraft:crafting_shaped`。
- `category`：此可选字段定义合成书中的 `CraftingBookCategory`。
- `key` 和 `pattern`：二者共同定义物品必须如何放入合成网格。
    - 图案最多定义三行，每行最多三格宽的字符串，用来定义形状。所有行长度必须相同，即图案必须形成矩形。空格可用于表示应保持为空的槽位。
    - 键会把图案中使用的字符关联到[原料][ingredient]。在上面的示例中，图案里的所有 `X` 都必须是铁锭，所有 `#` 都必须是木棍。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。
- 示例中未展示 `group` 键。这个可选字符串属性会在配方书中创建一个分组。同一分组中的配方会在配方书中显示为一个条目。
- 示例中未展示 `show_notification`。这个可选布尔值在为 false 时，会禁用首次使用或解锁时右上角显示的提示弹窗。

然后，看看如何在 `RecipeProvider#buildRecipes` 中生成该配方：

```java
// 我们使用构建器模式，因此不会创建变量。通过调用 ShapedRecipeBuilder#shaped
// 创建新构建器，传入配方分类（可在 RecipeCategory 枚举中找到）
// 以及结果物品、结果物品和数量，或结果物品堆模板。
ShapedRecipeBuilder.shaped(this.registries.lookupOrThrow(Registries.ITEM), RecipeCategory.TOOLS, Items.IRON_PICKAXE)
        // 创建图案的各行。每次调用 #pattern 都会添加新的一行。
        // 图案会被验证，也就是会检查其形状。
        .pattern("XXX")
        .pattern(" # ")
        .pattern(" # ")
        // 创建图案的键。图案中用到的所有非空格字符都必须定义。
        // 这里可以接受 Ingredient、TagKey<Item> 或 ItemLike，即物品或方块。
        .define('X', Items.IRON_INGOT)
        .define('#', Items.STICK)
        // 创建配方进度。虽然消费这些数据的后台系统并不强制要求，
        // 但如果你省略它，配方构建器会崩溃。第一个参数是进度名称，
        // 第二个参数是条件。通常你会想使用 has() 快捷方法作为条件。
        // 可多次调用 #unlockedBy 来添加多个进度要求。
        .unlockedBy("has_iron_ingot", this.has(Items.IRON_INGOT))
        // 将配方存储到传入的 RecipeOutput 中，以写入磁盘。
        // 如果想为配方添加条件，可以在输出对象上设置。
        .save(this.output);
```

另外，你可以分别调用 `#group` 和 `#showNotification` 来设置配方书分组并切换提示弹窗。

### 无序合成 {#shapeless-crafting}

与有序合成配方不同，无序合成配方不关心原料传入的顺序。因此它没有图案和键，只有一个原料列表：

```json5
{
    "type": "minecraft:crafting_shapeless",
    "category": "misc",
    "ingredients": [
        "minecraft:brown_mushroom",
        "minecraft:red_mushroom",
        "minecraft:bowl"
    ],
    "result": {
        "count": 1,
        "id": "minecraft:mushroom_stew"
    }
}
```

和之前一样，逐行来看：

- `type`：无序配方序列化器的 id，即 `minecraft:crafting_shapeless`。
- `category`：此可选字段定义合成书中的分类。
- `ingredients`：[原料][ingredient]列表。列表顺序会在代码中保留，用于配方查看用途，但配方本身接受任意顺序的原料。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。
- 示例中未展示 `group` 键。这个可选字符串属性会在配方书中创建一个分组。同一分组中的配方会在配方书中显示为一个条目。

然后，看看如何在 `RecipeProvider#buildRecipes` 中生成该配方：

```java
// 我们使用构建器模式，因此不会创建变量。通过调用 ShapelessRecipeBuilder#shapeless
// 创建新构建器，传入配方分类（可在 RecipeCategory 枚举中找到）
// 以及结果物品、结果物品和数量，或结果物品堆模板。
ShapelessRecipeBuilder.shapeless(this.registries.lookupOrThrow(Registries.ITEM), RecipeCategory.MISC, Items.MUSHROOM_STEW)
        // 添加配方原料。这里可以接受 Ingredient、TagKey<Item> 或 ItemLike。
        // 也存在额外接受数量的重载，会把同一原料添加多次。
        .requires(Blocks.BROWN_MUSHROOM)
        .requires(Blocks.RED_MUSHROOM)
        .requires(Items.BOWL)
        // 创建配方进度。虽然消费这些数据的后台系统并不强制要求，
        // 但如果你省略它，配方构建器会崩溃。第一个参数是进度名称，
        // 第二个参数是条件。通常你会想使用 has() 快捷方法作为条件。
        // 可多次调用 #unlockedBy 来添加多个进度要求。
        .unlockedBy("has_mushroom_stew", this.has(Items.MUSHROOM_STEW))
        .unlockedBy("has_bowl", this.has(Items.BOWL))
        .unlockedBy("has_brown_mushroom", this.has(Blocks.BROWN_MUSHROOM))
        .unlockedBy("has_red_mushroom", this.has(Blocks.RED_MUSHROOM))
        // 将配方存储到传入的 RecipeOutput 中，以写入磁盘。
        // 如果想为配方添加条件，可以在输出对象上设置。
        .save(this.output);
```

另外，你可以调用 `#group` 来设置配方书分组。

:::info
单物品配方（例如储存方块拆包）应使用无序配方，以遵循原版标准。
:::

### 灌注物品 {#imbuing-items}

灌注配方是一种特殊的单物品合成配方，会把材料堆中的药水内容复制到结果堆。例如：

```json5
{
    "type": "minecraft:crafting_imbue",
    "category": "misc",
    "material": "minecraft:arrow",
    "result": {
        "count": 8,
        "id": "minecraft:tipped_arrow"
    },
    "source": "minecraft:lingering_potion"
}
```

和之前一样，逐行来看：

- `type`：配方序列化器的 id，即 `minecraft:crafting_imbue`。
- `category`：此可选字段定义合成书中的分类。
- `group`：这个可选字符串属性会在配方书中创建一个分组。同一分组中的配方会在配方书中显示为一个条目，这通常适合转化类配方。
- `source`：包含要灌注药水内容的[原料][ingredient]。
- `material`：用于灌注 source 的[原料][ingredient]。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。

然后，看看如何在 `RecipeProvider#buildRecipes` 中生成该配方：

```java
// 我们使用构建器模式，因此不会创建变量。通过调用 CustomCraftingRecipeBuilder#customCrafting
// 创建新构建器，传入配方分类（可在 RecipeCategory 枚举中找到）
// 以及一个工厂函数；该函数接收 `Recipe.CommonInfo` 和 `CraftingRecipe.CraftingBookInfo`
// 并返回 `Recipe` 实例。
CustomCraftingRecipeBuilder.customCrafting(
    RecipeCategory.MISC,
    // 用于构造配方实例的函数。
    (commonInfo, bookInfo) -> new ImbueRecipe(
        commonInfo, bookInfo,
        // 包含药水内容的 source。
        Ingredient.of(Items.LINGERING_POTION),
        // 用于灌注 source 的材料。
        Ingredient.of(Items.ARROW),
        // 带有药水内容的结果模板。
        new ItemStackTemplate(Items.TIPPED_ARROW, 8)
    )
)
    // 创建配方进度。虽然消费这些数据的后台系统并不强制要求，
    // 但如果你省略它，配方构建器会崩溃。第一个参数是进度名称，
    // 第二个参数是条件。通常你会想使用 has() 快捷方法作为条件。
    // 可多次调用 #unlockedBy 来添加多个进度要求。
    .unlockedBy("has_lingering_potion", this.has(Items.LINGERING_POTION))
    // 将配方存储到传入的 RecipeOutput 中，以写入磁盘。
    // 如果想为配方添加条件，可以在输出对象上设置。
    .save(this.output, "tipped_arrow");
```

另外，你可以调用 `#group` 来设置配方书分组。

### 转化合成 {#transmute-crafting}

转化配方是一种特殊的单物品合成配方，会把输入堆的数据组件完整复制到结果堆。转化通常发生在两个不同物品之间，其中一个是另一个的染色版本。例如：

```json5
{
    "type": "minecraft:crafting_transmute",
    "category": "misc",
    "group": "shulker_box_dye",
    "input": "#minecraft:shulker_boxes",
    "material": "minecraft:blue_dye",
    "material_count": 1,
    "add_material_count_to_result": false,
    "result": {
        "id": "minecraft:blue_shulker_box"
    }
}
```

和之前一样，逐行来看：

- `type`：配方序列化器的 id，即 `minecraft:crafting_transmute`。
- `category`：此可选字段定义合成书中的分类。
- `group`：这个可选字符串属性会在配方书中创建一个分组。同一分组中的配方会在配方书中显示为一个条目，这通常适合转化配方。
- `input`：要转化的[原料][ingredient]。
- `material`：把物品堆转换为结果的[原料][ingredient]。
- `material_count`：将物品堆转换为结果所需的 `material` 数量。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。
- `add_material_count_to_result`：是否应将使用的材料数量加入结果返回的物品数量中。这通常用于克隆物品数据，例如地图。

然后，看看如何在 `RecipeProvider#buildRecipes` 中生成该配方：

```java
// 我们使用构建器模式，因此不会创建变量。通过调用 TransmuteRecipeBuilder#transmute
// 创建新构建器，传入配方分类（可在 RecipeCategory 枚举中找到）、
// 原料输入、原料材料，以及结果物品。
TransmuteRecipeBuilder.transmute(RecipeCategory.MISC, this.tag(ItemTags.SHULKER_BOXES),
    Ingredient.of(DyeItem.byColor(DyeColor.BLUE)), ShulkerBoxBlock.getBlockByColor(DyeColor.BLUE).asItem())
        // 设置配方在配方书中显示的分组。
        .group("shulker_box_dye")
        // 设置转化物品堆所需的材料数量。
        .setMaterialCount(TransmuteRecipe.DEFAULT_MATERIAL_COUNT)
        // 创建配方进度。虽然消费这些数据的后台系统并不强制要求，
        // 但如果你省略它，配方构建器会崩溃。第一个参数是进度名称，
        // 第二个参数是条件。通常你会想使用 has() 快捷方法作为条件。
        // 可多次调用 #unlockedBy 来添加多个进度要求。
        .unlockedBy("has_shulker_box", this.has(ItemTags.SHULKER_BOXES))
        // 将配方存储到传入的 RecipeOutput 中，以写入磁盘。
        // 如果想为配方添加条件，可以在输出对象上设置。
        .save(this.output);
```

另外，`#addMaterialCountToOutput` 可用于将使用的材料数量加入结果数量。

### 染色物品 {#dying-items}

染色配方是一种特殊的单物品合成配方，会把染料堆的 `DataComponents#DYE` 合并为一个 `DataComponents#DYED_COLOR`，并应用到目标堆以构造结果堆。目标堆中的所有其他组件都会复制到结果堆，类似于[转化合成][transmute]。例如：

```json5
{
    "type": "minecraft:crafting_dye",
    "category": "misc",
    "dye": "#minecraft:dyes",
    "group": "dyed_armor",
    "result": {
        "id": "minecraft:leather_boots"
    },
    "target": "minecraft:leather_boots"
}
```

和之前一样，逐行来看：

- `type`：配方序列化器的 id，即 `minecraft:crafting_transmute`。
- `category`：此可选字段定义合成书中的分类。
- `group`：这个可选字符串属性会在配方书中创建一个分组。同一分组中的配方会在配方书中显示为一个条目，这通常适合染色配方。
- `target`：要应用染料的[原料][ingredient]。
- `dye`：用于给物品堆染色的[原料][ingredient]染料。它们必须都有 `DataComponents#DYE` [数据组件][datacomponent]。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。

然后，看看如何在 `RecipeProvider#buildRecipes` 中生成该配方：

```java
// 我们使用构建器模式，因此不会创建变量。通过调用 CustomCraftingRecipeBuilder#customCrafting
// 创建新构建器，传入配方分类（可在 RecipeCategory 枚举中找到）
// 以及一个工厂函数；该函数接收 `Recipe.CommonInfo` 和 `CraftingRecipe.CraftingBookInfo`
// 并返回 `Recipe` 实例。
CustomCraftingRecipeBuilder.customCrafting(
    RecipeCategory.MISC,
    // 用于构造配方实例的函数。
    (commonInfo, bookInfo) -> new DyeRecipe(
        commonInfo, bookInfo,
        // 要应用染料的目标。
        Ingredient.of(Items.LEATHER_BOOTS),
        // 可以应用到目标的染料。
        this.tag(ItemTags.DYES),
        // 带有已应用染色颜色的结果模板。
        new ItemStackTemplate(Items.LEATHER_BOOTS)
    )
)
    // 设置配方在配方书中显示的分组。
    .group("dyed_armor")
    // 创建配方进度。虽然消费这些数据的后台系统并不强制要求，
    // 但如果你省略它，配方构建器会崩溃。第一个参数是进度名称，
    // 第二个参数是条件。通常你会想使用 has() 快捷方法作为条件。
    // 可多次调用 #unlockedBy 来添加多个进度要求。
    .unlockedBy("has_leather_boots", this.has(Items.LEATHER_BOOTS))
    // 将配方存储到传入的 RecipeOutput 中，以写入磁盘。
    // 如果想为配方添加条件，可以在输出对象上设置。
    .save(this.output, "dyed_leather_boots");
```

### 特殊配方 {#special-recipes}

还有许多专门为单一用途制作的合成配方（例如复制书本、制作烟花），而不是以通用方式应用。大多数情况下，这是为了通过输入堆计算输出的数据组件值，并把它们设置到输出上。这些配方仍然可配置，通常接收输入原料和模板结果。例如：

```json5
{
    "type": "minecraft:crafting_special_firework_rocket",
    "fuel": "minecraft:gunpowder",
    "result": {
        "count": 3,
        "id": "minecraft:firework_rocket"
    },
    "shell": "minecraft:paper",
    "star": "minecraft:firework_star"
}
```

这个用于创建烟花火箭的配方指定了用于创建结果的燃料、外壳和火药星原料。不过，它假设火药星原料拥有 `DataComponents#FIREWORK_EXPLOSION` 组件，否则不会添加爆炸效果。

Minecraft 会给大多数特殊合成配方加上 `crafting_special_` 前缀，不过并不必须遵循这种做法。

在 `RecipeProvider#buildRecipes` 中生成该配方如下：

```java
// #special 的参数是 Supplier<Recipe<?>>。
SpecialRecipeBuilder.special(
    () -> new FireworkRocketRecipe(
        Ingredient.of(Items.PAPER),
        Ingredient.of(Items.GUNPOWDER),
        Ingredient.of(Items.FIREWORK_STAR),
        new ItemStackTemplate(Items.FIREWORK_ROCKET, 3)
    )
)
    // 这个 #save 重载允许我们指定名称。它也可用于其他配方构建器。
    .save(this.output, "firework_rocket");
```

原版提供以下特殊合成序列化器（模组可能添加更多）：

- `minecraft:crafting_special_bannerduplicate`：用于复制旗帜。
- `minecraft:crafting_special_bookcloning`：用于复制成书。这会让结果书的 generation 属性增加一。
- `minecraft:crafting_special_firework_rocket`：用于合成烟花火箭。
- `minecraft:crafting_special_firework_star`：用于合成火药星。
- `minecraft:crafting_special_firework_star_fade`：用于给火药星应用淡化颜色。
- `minecraft:crafting_special_mapextending`：用于扩展已填充地图。
- `minecraft:crafting_special_repairitem`：用于把两个损坏物品修复为一个。
- `minecraft:crafting_special_shielddecoration`：用于把旗帜应用到盾牌。
- `minecraft:crafting_decorated_pot`：用于用陶片合成饰纹陶罐。

## 类熔炉配方 {#furnace-like-recipes}

第二重要的一组配方是通过烧炼或类似过程制作的配方。所有在熔炉（类型 `minecraft:smelting`）、烟熏炉（`minecraft:smoking`）、高炉（`minecraft:blasting`）和营火（`minecraft:campfire_cooking`）中制作的配方都使用相同格式：

```json5
{
    "type": "minecraft:smelting",
    "category": "food",
    "cookingtime": 200,
    "experience": 0.1,
    "ingredient": {
        "item": "minecraft:kelp"
    },
    "result": {
        "id": "minecraft:dried_kelp"
    }
}
```

逐行来看：

- `type`：配方序列化器的 id，即 `minecraft:smelting`。这可能会根据你制作的类熔炉配方类型而不同。
- `category`：此可选字段定义烹饪配方书中的分类。
- `cookingtime`：此字段决定配方需要处理多长时间，单位为刻。所有原版熔炉配方使用 200，烟熏炉和高炉使用 100，营火使用 600。不过，你可以使用任何想要的值。
- `experience`：决定制作该配方时奖励的经验量。此字段可选；如果省略，则不会奖励经验。
- `ingredient`：配方的输入[原料][ingredient]。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。

这些配方在 `RecipeProvider#buildRecipes` 中的数据生成如下：

```java
// 对烟熏配方使用 #smoking，对高炉配方使用 #blasting，对营火配方使用 #campfireCooking。
// 除此之外，这些构建器的工作方式都相同。
SimpleCookingRecipeBuilder.smelting(
        // 我们的输入原料。
        Ingredient.of(Items.KELP),
        // 我们的配方分类。
        RecipeCategory.FOOD,
        CookingBookCategory.FOOD
        // 我们的结果物品。也可以是 ItemStackTemplate。
        Items.DRIED_KELP,
        // 我们的经验奖励。
        0.1f,
        // 我们的烹饪时间。
        200
)
        // 配方进度，类似上面的合成配方。
        .unlockedBy("has_kelp", this.has(Blocks.KELP))
        // 这个 #save 重载允许我们指定名称。
        .save(this.output, "dried_kelp_smelting");
```

:::info
这些配方的配方类型与其配方序列化器相同，即熔炉使用 `minecraft:smelting`，烟熏炉使用 `minecraft:smoking`，依此类推。
:::

## 切石 {#stonecutting}

切石机配方使用 `minecraft:stonecutting` 配方类型。它们简单到不能再简单，只有类型、输入和输出：

```json5
{
    "type": "minecraft:stonecutting",
    "ingredient": "minecraft:andesite",
    "result": {
        "count": 2,
        "id": "minecraft:andesite_slab"
    }
}
```

`type` 定义配方序列化器（`minecraft:stonecutting`）。原料是一个[原料][ingredient]，结果是基础的[物品堆模板 JSON][itemjson]。和合成配方一样，它们也可以可选指定一个 `group`，用于在配方书中分组。

数据生成在 `RecipeProvider#buildRecipes` 中也很简单：

```java
SingleItemRecipeBuilder.stonecutting(Ingredient.of(Items.ANDESITE), RecipeCategory.BUILDING_BLOCKS, Items.ANDESITE_SLAB, 2)
        .unlockedBy("has_andesite", this.has(Items.ANDESITE))
        .save(this.output, "andesite_slab_from_andesite_stonecutting");
```

注意，单物品配方构建器不支持真正的 ItemStack 结果，因此也不支持带数据组件的结果。不过，配方 codec 支持它们，所以如果需要此功能，就要实现自定义构建器。

## 锻造 {#smithing}

锻造台支持两种不同的配方序列化器。一个用于把输入转换为输出，并复制输入的组件（例如附魔）；另一个用于把组件应用到输入。两者都使用 `minecraft:smithing` 配方类型，并需要三个输入，分别称为 base、template 和 addition 物品。

### 转换锻造 {#transform-smithing}

此配方序列化器用于把两个输入物品转换为一个，并保留第一个输入的数据组件。原版主要把它用于下界合金装备，不过这里可以使用任意物品：

```json5
{
    "type": "minecraft:smithing_transform",
    "addition": "#minecraft:netherite_tool_materials",
    "base": "minecraft:diamond_axe",
    "result": {
        "id": "minecraft:netherite_axe"
    },
    "template": "minecraft:netherite_upgrade_smithing_template"
}
```

逐行拆解：

- `type`：配方序列化器的 id，即 `minecraft:smithing_transform`。
- `base`：配方的基础[原料][ingredient]。通常是某件装备。
- `template`：配方的模板[原料][ingredient]。通常是锻造模板。
- `addition`：配方的追加[原料][ingredient]。通常是某种材料，例如下界合金锭。
- `result`：配方结果。这是[物品堆模板的 JSON 表示][itemjson]。

数据生成期间，在 `RecipeProvider#buildRecipes` 中调用 `SmithingTransformRecipeBuilder#smithing` 来添加配方：

```java
SmithingTransformRecipeBuilder.smithing(
        // 模板原料。
        Ingredient.of(Items.NETHERITE_UPGRADE_SMITHING_TEMPLATE),
        // 基础原料。
        Ingredient.of(Items.DIAMOND_AXE),
        // 追加原料。
        this.tag(ItemTags.NETHERITE_TOOL_MATERIALS),
        // 配方书分类。
        RecipeCategory.TOOLS,
        // 结果物品。注意，虽然配方 codec 在这里接受物品堆模板，但构建器不接受。
        // 如果你需要物品堆模板输出，则需要使用自己的构建器。
        Items.NETHERITE_AXE
)
        // 配方进度，类似上面的其他配方。
        .unlocks("has_netherite_ingot", this.has(ItemTags.NETHERITE_TOOL_MATERIALS))
        // 这个 #save 重载允许我们指定名称。
        .save(this.output, "netherite_axe_smithing");
```

### 纹饰锻造 {#trim-smithing}

纹饰锻造是把盔甲纹饰应用到盔甲上的过程：

```json5
{
    "type": "minecraft:smithing_trim",
    "addition": "#minecraft:trim_materials",
    "base": "#minecraft:trimmable_armor",
    "pattern": "minecraft:spire",
    "template": "minecraft:bolt_armor_trim_smithing_template"
}
```

再次逐项拆解：

- `type`：配方序列化器的 id，即 `minecraft:smithing_trim`。
- `base`：配方的基础[原料][ingredient]。所有原版用例都在这里使用 `minecraft:trimmable_armor` 标签。
- `template`：配方的模板[原料][ingredient]。所有原版用例都在这里使用锻造纹饰模板。
- `addition`：配方的追加[原料][ingredient]。所有原版用例都在这里使用 `minecraft:trim_materials` 标签。
- `pattern`：应用到基础原料上的纹饰图案。

这个配方序列化器明显缺少结果字段。这是因为它使用基础输入，并把模板和追加物品“应用”到其上，也就是根据其他输入设置基础物品的组件，并将该操作结果用作配方结果。

数据生成期间，在 `RecipeProvider#buildRecipes` 中调用 `SmithingTrimRecipeBuilder#smithingTrim` 来添加配方：

```java
SmithingTrimRecipeBuilder.smithingTrim(
        // 模板原料。
        Ingredient.of(Items.BOLT_ARMOR_TRIM_SMITHING_TEMPLATE),
        // 基础原料。
        this.tag(ItemTags.TRIMMABLE_ARMOR),
        // 追加原料。
        this.tag(ItemTags.TRIM_MATERIALS),
        // 要应用到基础上的纹饰图案。
        this.registries.lookupOrThrow(Registries.TRIM_PATTERN).getOrThrow(TrimPatterns.SPIRE),
        // 配方书分类。
        RecipeCategory.MISC
)
        // 配方进度，类似上面的其他配方。
        .unlocks("has_smithing_trim_template", this.has(Items.BOLT_ARMOR_TRIM_SMITHING_TEMPLATE))
        // 这个 #save 重载允许我们指定名称。是的，这个名称是从原版复制来的。
        .save(this.output, "bolt_armor_trim_smithing_template_smithing_trim");
```

[datacomponent]: ../../../items/datacomponents.md
[ingredient]: ingredients.md
[itemjson]: ../../../items/index.md#json-representation
[transmute]: #transmute-crafting
