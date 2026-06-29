import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 配方 {#recipes}

配方是在 Minecraft 世界中将一组对象转换为其他对象的方式。虽然 Minecraft 只把这个系统用于物品转换，但它的构建方式允许转换任意类型的对象，例如方块、实体等。几乎所有配方都会使用配方数据文件；除非特别说明，本文中的“配方”都指数据驱动的配方。

配方数据文件位于 `data/<namespace>/recipe/<path>.json`。例如，配方 `minecraft:diamond_block` 位于 `data/minecraft/recipe/diamond_block.json`。

## 术语 {#terminology}

- **配方 JSON**，或称**配方文件**，是由 `RecipeManager` 加载并存储的 JSON 文件。它包含配方类型、输入和输出，以及额外信息（例如处理时间）。
- **`Recipe`** 保存所有 JSON 字段在代码中的表示，以及匹配逻辑（“这个输入是否匹配该配方？”）和一些其他属性。
- **`RecipeInput`** 是向配方提供输入的类型。它有若干子类，例如 `CraftingInput` 或 `SingleRecipeInput`（用于熔炉及类似配方）。
- **配方原料**，简称**原料**，是配方的单个输入（而 `RecipeInput` 通常表示一组输入，用于与配方原料进行检查）。原料系统非常强大，因此在[专门的文章][ingredients]中说明。
- **`PlacementInfo`** 定义配方包含哪些物品，以及它们应填入哪些索引。如果无法根据提供的物品在某种程度上捕获配方（例如只改变数据组件），则使用 `PlacementInfo#NOT_PLACEABLE`。
- **`SlotDisplay`** 定义配方查看器（如配方书）中的单个槽位应如何显示。
- **`RecipeDisplay`** 定义供配方查看器（如配方书）使用的某个配方的 `SlotDisplay`。虽然该接口只包含配方结果和执行配方的工作站相关方法，但子类型可以捕获原料或网格大小等信息。
- **`RecipeManager`** 是服务器上的单例字段，保存所有已加载的配方。
- **`RecipeSerializer`** 基本上是 [`MapCodec`][codec] 和 [`StreamCodec`][streamcodec] 的包装器，两者都用于序列化。
- **`RecipeType`** 是 `Recipe` 的注册类型等价物。它主要用于按类型查找配方。经验法则是，不同的合成容器应使用不同的 `RecipeType`。例如，`minecraft:crafting` 配方类型覆盖 `minecraft:crafting_shaped` 和 `minecraft:crafting_shapeless` 配方序列化器，以及特殊合成序列化器。
- **`RecipeBookCategory`** 是在配方书中查看时用于表示某些配方的分组。
- **配方[进度]** 是负责在配方书中解锁配方的进度。它们并非必需，而且玩家通常更偏向使用配方查看器模组而忽略它们；不过[配方数据提供器][datagen]会为你生成它们，所以建议顺手保留。
- **`RecipePropertySet`** 定义菜单中指定输入槽可接受的原料列表。
- **`RecipeBuilder`** 在数据生成期间用于创建 JSON 配方。
- **配方工厂** 是用于从 `RecipeBuilder` 创建 `Recipe` 的方法引用。它可以是构造函数引用、静态构建方法，或专为此目的创建的函数式接口（通常命名为 `Factory`）。

## JSON 规范 {#json-specification}

配方文件的内容会根据所选类型有很大差异。所有配方文件共有的是 `type` 和 [`neoforge:conditions`][conditions] 属性：

```json5
{
    // 配方类型。它映射到配方序列化器注册表中的一个条目。
    "type": "minecraft:crafting_shaped",
    // 数据加载条件列表。可选，由 NeoForge 添加。更多信息见上方链接文章。
    "neoforge:conditions": [ /*...*/ ]
}
```

Minecraft 提供的完整类型列表见[内置配方类型文章][builtin]。模组也可以[定义自己的配方类型][customrecipes]。

## 使用配方 {#using-recipes}

配方通过 `RecipeManager` 类加载、存储和获取，而 `RecipeManager` 可通过 `ServerLevel#recipeAccess` 获取；如果你没有可用的 `ServerLevel`，则可通过 `ServerLifecycleHooks.getCurrentServer()#getRecipeManager` 获取。服务器默认不会把配方同步到客户端，而只会发送用于限制菜单槽输入的 `RecipePropertySet`。另外，每当配方在配方书中解锁时，其 `RecipeDisplay` 和对应的 `RecipeDisplayEntry` 会被发送到客户端（排除所有 `Recipe#isSpecial` 返回 true 的配方）。因此，配方逻辑应始终在服务器上运行。

获取配方最简单的方法是通过其资源键：

```java
RecipeManager recipes = serverLevel.recipeAccess();
// RecipeHolder<?> 是资源键和配方本身的 record。
Optional<RecipeHolder<?>> optional = recipes.byKey(
    ResourceKey.create(Registries.RECIPE, Identifier.withDefaultNamespace("diamond_block"))
);
optional.map(RecipeHolder::value).ifPresent(recipe -> {
    // 在这里对配方做任何你想做的事。注意，配方可能属于任意类型。
});
```

更实用的方法是构造一个 `RecipeInput`，然后尝试获取匹配配方。在此示例中，我们会使用 `CraftingInput#of` 创建一个包含一个钻石块的 `CraftingInput`。这会创建无序输入；有序输入则使用 `CraftingInput#ofPositioned`，其他输入会使用其他 `RecipeInput`（例如，熔炉配方通常使用 `new SingleRecipeInput`）。

```java
RecipeManager recipes = serverLevel.recipeAccess();
// 构造配方需要的 RecipeInput。例如，为合成配方构造 CraftingInput。
// 参数分别是宽度、高度和物品。
CraftingInput input = CraftingInput.of(1, 1, List.of(new ItemStack(Items.DIAMOND_BLOCK)));
// 配方持有器上的泛型通配符随后应扩展 CraftingRecipe。
// 这样后续会有更好的类型安全性。
Optional<RecipeHolder<? extends CraftingRecipe>> optional = recipes.getRecipeFor(
        // 要为其获取配方的配方类型。在这里我们使用合成类型。
        RecipeType.CRAFTING,
        // 我们的配方输入。
        input,
        // 我们的关卡上下文。
        serverLevel
);
// 这会返回钻石块 -> 9 个钻石的配方（除非数据包更改了该配方）。
optional.map(RecipeHolder::value).ifPresent(recipe -> {
    // 在这里做任何你想做的事。注意，配方现在是 CraftingRecipe，而不是 Recipe<?>。
});
```

或者，你也可以获取一个可能为空的匹配配方列表；这在可以合理假设有多个配方匹配时尤其有用：

```java
RecipeManager recipes = serverLevel.recipeAccess();
CraftingInput input = CraftingInput.of(1, 1, List.of(new ItemStack(Items.DIAMOND_BLOCK)));
// 这些不是 Optional，可以直接使用。不过列表可能为空，表示没有匹配配方。
Stream<RecipeHolder<? extends Recipe<CraftingInput>>> list = recipes.recipeMap().getRecipesFor(
    // 参数同上。
    RecipeType.CRAFTING, input, serverLevel
);
```

获得正确的配方输入后，我们也想获取配方输出。这通过调用 `Recipe#assemble` 完成：

```java
RecipeManager recipes = serverLevel.recipeAccess();
CraftingInput input = CraftingInput.of(...);
Optional<RecipeHolder<? extends CraftingRecipe>> optional = recipes.getRecipeFor(...);
// 使用 ItemStack.EMPTY 作为回退值。
ItemStack result = optional
        .map(RecipeHolder::value)
        .map(recipe -> recipe.assemble(input))
        .orElse(ItemStack.EMPTY);
```

如有必要，也可以遍历某一类型的所有配方。做法如下：

```java
RecipeManager recipes = serverLevel.recipeAccess();
// 和之前一样，传入所需的配方类型。
Collection<RecipeHolder<?>> list = recipes.recipeMap().byType(RecipeType.CRAFTING);
```

## 配方优先级 {#recipe-priorities}

有时配方会与其他配方重叠，通常是因为一个图案使用特定物品，而另一个相同图案使用包含该物品的标签。在这种情况下，原版会使用它找到的第一个配方，而这取决于哪个配方先被读取并加载。这可能造成问题：如果特定物品配方在基于标签的配方之后加载，那么特定物品配方永远无法被取得。

为解决这个问题，NeoForge 引入了配方优先级，用于排列哪些配方应先显示。条目表示为从配方注册表键到整数优先级值的映射。优先级按最高值排序，未指定的配方默认为 `0`。这意味着优先级大于 `0` 的配方排在最前，而小于 `0` 的配方排在最后。优先级映射位于 `data/<namespace>/recipe_priorities.json`，所有配方优先级会合并在一起，除非 `replace` 为 true，此时会清除所有先前加载的条目。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // 为 true 时，清除所有先前加载的条目。
    "replace": false,
    // 配方条目到其优先级值的映射。
    // 如果配方没有优先级，则默认为 0。
    "entries": {
        // 指向 'data/examplemod/recipe/higher_priority.json'
        // 该配方会在所有默认配方之前检查。
        "examplemod:higher_priority": 1,
        // 指向 'data/examplemod/recipe/lower_priority.json'
        // 该配方会在所有默认配方之后检查。
        "examplemod:lower_priority": -1,
        // 指向 'data/examplemod/recipe/even_lower_priority.json'
        // 该配方会在所有默认配方和 'lower_priority' 配方之后检查。
        "examplemod:even_lower_priority": -2
    }
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 生成配方优先级。
public class ExamplePrioritiesProvider extends RecipePrioritiesProvider {

    public ExamplePrioritiesProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> registries) {
        // 将 'examplemod' 替换为你的模组 id。
        super(output, registries, "examplemod");
    }

    @Override
    protected void start() {
        // 将一个配方条目注册到某个优先级值。

        this.add(
            // 指向 'data/examplemod/recipe/higher_priority.json'
            ResourceKey.create(Registries.RECIPE, Identifier.fromNamespaceAndPath("examplemod", "higher_priority")),
            // 该配方会在所有默认配方之前检查。
            1
        );

        this.add(
            // 指向 'data/examplemod/recipe/lower_priority.json'
            Identifier.fromNamespaceAndPath("examplemod", "lower_priority"),
            // 该配方会在所有默认配方之后检查。
            -1
        );

        this.add(
            // 指向 'data/examplemod/recipe/even_lower_priority.json'
            // 命名空间会从传给提供器的模组 id 推断出来。
            "even_lower_priority",
            // 该配方会在所有默认配方和 'lower_priority' 配方之后检查。
            -2
        );
    }
}
```

</TabItem>
</Tabs>

## 其他配方机制 {#other-recipe-mechanisms}

原版中的一些机制通常被认为是配方，但在代码中以不同方式实现。这通常是由于历史原因，或因为这些“配方”由其他数据（例如[标签]）构造而来。

:::warning
配方查看器模组通常不会自动拾取这些配方。对这些模组的支持必须手动添加；更多信息请参阅对应模组的文档。
:::

### 铁砧配方 {#anvil-recipes}

铁砧有两个输入槽和一个输出槽。原版唯一的用例是修复工具、组合和重命名；由于每个用例都需要特殊处理，因此没有提供配方文件。不过，可以使用 `AnvilUpdateEvent` 在此系统之上构建功能。该[事件][event]允许获取输入（左输入槽）和材料（右输入槽），并允许设置输出物品堆、经验等级花费和要消耗的材料数量。也可以通过[取消][cancel]事件来整体阻止该过程。

```java
// 此示例允许使用一整组泥土修复石镐，消耗半组泥土，花费 3 级经验。
@SubscribeEvent // 在游戏事件总线上
public static void onAnvilUpdate(AnvilUpdateEvent event) {
    ItemStack left = event.getLeft();
    ItemStack right = event.getRight();
    if (left.is(Items.STONE_PICKAXE) && right.is(Items.DIRT) && right.getCount() >= 32) {
        event.setOutput(new ItemStack(Items.STONE_PICKAXE));
        event.setMaterialCost(32);
        event.setXpCost(3);
    }
}
```

### 酿造 {#brewing}

见[生物效果与药水文章中的“酿造”章节][brewing]。

### 扩展合成网格大小 {#extending-the-crafting-grid-size}

`ShapedRecipePattern` 类负责保存有序合成配方的内存表示，它硬编码限制为 3x3 槽位，这会阻碍想要添加更大合成台、同时复用原版有序合成配方类型的模组。为解决这个问题，NeoForge 补丁加入了一个名为 `ShapedRecipePattern#setCraftingSize(int width, int height)` 的静态方法，用于提高该限制。它应在 `FMLCommonSetupEvent` 期间调用。这里最大值胜出，例如一个模组添加了 4x6 合成台，另一个添加了 6x5 合成台，最终值会是 6x6。

:::danger
`ShapedRecipePattern#setCraftingSize` 不是线程安全的。它必须包裹在 `event#enqueueWork` 调用中。
:::

### 客户端侧配方 {#client-side-recipes}

默认情况下，原版不会把任何配方发送到[逻辑客户端][logicalside]。相反，它会同步 `RecipePropertySet` / `SelectableRecipe.SingleInputSet`，以在用户交互期间处理正确的客户端侧行为。另外，当配方在配方书中解锁时，会同步其 `RecipeDisplay`。不过，这两种情况的范围都有限，尤其是在需要配方本身更多数据时。此时，NeoForge 提供了一种把给定 `RecipeType` 的完整配方发送到客户端的方法。

必须在[游戏事件总线][events]上监听两个事件：`OnDatapackSyncEvent` 和 `RecipesReceivedEvent`。首先，通过调用 `OnDatapackSyncEvent#sendRecipes` 指定要同步到客户端的 `RecipeType`。随后，可以通过 `RecipesReceivedEvent#getRecipeMap` 从提供的 `RecipeMap` 访问这些配方。另外，客户端上存储的任何配方都应在玩家通过 `ClientPlayerNetworkEvent.LoggingOut` 退出世界时清除。

```java
// 假设我们有某个自定义 RecipeType<ExampleRecipe> EXAMPLE_RECIPE_TYPE

@SubscribeEvent // 在游戏事件总线上
public static void datapackSync(OnDatapackSyncEvent event) {
    // 指定要同步到客户端的配方类型。
    event.sendRecipes(EXAMPLE_RECIPE_TYPE);
}

// 在只存在于物理客户端上的某个类中

private static final List<RecipeHolder<ExampleRecipe>> EXAMPLE_RECIPES = new ArrayList<>();

@SubscribeEvent // 仅在物理客户端的游戏事件总线上
public static void recipesReceived(RecipesReceivedEvent event) {
    // 先移除之前的配方。
    EXAMPLE_RECIPES.clear();

    // 然后存储你想要的配方。
    EXAMPLE_RECIPES.addAll(event.getRecipeMap().byType(EXAMPLE_RECIPE_TYPE));
}

@SubscribeEvent // 仅在物理客户端的游戏事件总线上
public static void clientLogOut(ClientPlayerNetworkEvent.LoggingOut event) {
    // 世界退出时清除已存储的配方。
    EXAMPLE_RECIPES.clear();
}
```

:::warning
如果你计划为自己的配方类型同步配方，`OnDatapackSyncEvent` 应在两个物理端都调用。所有世界，包括单人世界，都存在服务器和客户端之间的划分，这意味着在客户端引用来自服务器的数据包注册表条目很可能会导致游戏崩溃。
:::

## 数据生成 {#data-generation}

和大多数其他 JSON 文件一样，配方可以通过数据生成创建。对于配方，我们需要扩展 `RecipeProvider` 类并重写 `#buildRecipes`，同时扩展 `RecipeProvider.Runner` 类以传给数据生成器：

```java
public class MyRecipeProvider extends RecipeProvider {

    // 构造要运行的提供器。
    protected MyRecipeProvider(HolderLookup.Provider provider, RecipeOutput output) {
        super(provider, output);
    }

    @Override
    protected void buildRecipes() {
        // 在这里添加你的配方。
    }

    // 要添加到数据生成器的运行器。
    public static class Runner extends RecipeProvider.Runner {
        // 从 `GatherDataEvent` 获取参数。
        public Runner(PackOutput output, CompletableFuture<HolderLookup.Provider> lookupProvider) {
            super(output, lookupProvider);
        }

        @Override
        protected RecipeProvider createRecipeProvider(HolderLookup.Provider provider, RecipeOutput output) {
            return new MyRecipeProvider(provider, output);
        }
    }
}
```

需要注意的是 `RecipeOutput` 参数。Minecraft 使用此对象自动为你生成配方进度。在此基础上，NeoForge 向 `RecipeOutput` 注入了[条件][conditions]支持，可通过 `#withConditions` 调用。

配方本身通常通过 `RecipeBuilder` 的子类添加。列出所有原版配方构建器超出了本文范围（它们在[内置配方类型文章][builtin]中说明），不过创建自己的构建器会在[自定义配方页面][customdatagen]中说明。

和所有其他数据提供器一样，配方提供器必须像这样注册到 `GatherDataEvent`：

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    // 如果要添加数据包对象，先调用 event.createDatapackRegistryObjects(...)

    event.createProvider(MyRecipeProvider.Runner::new);
}
```

配方提供器还添加了一些常见场景的辅助方法，例如 `twoByTwoPacker`（用于 2x2 方块配方）、`threeByThreePacker`（用于 3x3 方块配方）或 `nineBlockStorageRecipes`（用于 3x3 方块配方和 1 个方块转 9 个物品的配方）。

[advancement]: ../advancements.md
[brewing]: ../../../items/mobeffects.md#brewing
[builtin]: builtin.md
[cancel]: ../../../concepts/events.md#cancellable-events
[codec]: ../../../datastorage/codecs.md
[conditions]: ../conditions.md
[customdatagen]: pathname:///docs/resources/server/recipes/custom#data-generation
[customrecipes]: pathname:///docs/resources/server/recipes/custom
[datagen]: #data-generation
[event]: ../../../concepts/events.md
[ingredients]: ingredients.md
[logicalside]: ../../../concepts/sides.md#the-logical-side
[streamcodec]: ../../../networking/streamcodecs.md
[tags]: ../tags.md
