# 自定义配方 {#custom-recipes}

要添加自定义配方，我们至少需要三样东西：一个 `Recipe`、一个 `RecipeType` 和一个 `RecipeSerializer`。根据你要实现的内容，如果复用现有子类不可行，你可能还需要自定义的 `RecipeInput`、`RecipeDisplay`、`SlotDisplay`、`RecipeBookCategory` 和 `RecipePropertySet`。

为了举例并突出许多不同功能，我们将实现一个由配方驱动的机制：玩家需要在世界中用某个物品右键点击一个 `BlockState`，从而破坏该 `BlockState` 并掉落结果物品。

## 配方输入 {#the-recipe-input}

先定义我们想放进配方的内容。理解这一点很重要：配方输入表示玩家此刻实际使用的输入。因此，我们在这里不使用标签或原料，而是使用手头可用的实际物品堆和方块状态。

```java
// 我们的输入是一个 BlockState 和一个 ItemStack。
public record RightClickBlockInput(BlockState state, ItemStack stack) implements RecipeInput {
    // 从指定槽位获取物品的方法。我们只有一个物品堆，也没有槽位概念，所以假设
    // 槽位 0 保存我们的物品，并在其他槽位上抛出异常。（取自 SingleRecipeInput#getItem。）
    @Override
    public ItemStack getItem(int slot) {
        if (slot != 0) throw new IllegalArgumentException("No item for index " + slot);
        return this.stack();
    }

    // 输入所需的槽位大小。同样，我们并没有真正的槽位概念，所以只返回 1，
    // 因为这里涉及一个物品堆。包含多个物品的输入应在这里返回实际数量。
    @Override
    public int size() {
        return 1;
    }
}
```

配方输入不需要以任何方式注册或序列化，因为它们是按需创建的。并不总是需要创建自己的输入；原版输入（`CraftingInput`、`SingleRecipeInput` 和 `SmithingRecipeInput`）足以满足很多用例。

## 配方类 {#the-recipe-class}

现在我们有了输入，接下来处理配方本身。配方保存配方数据，也负责匹配和返回配方结果。因此，它通常是自定义配方中最长的类。

```java
// Recipe<T> 的泛型参数是上面的 RightClickBlockInput。
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 我们配方数据在代码中的表示。这基本上可以是你想要的任何东西。
    // 这里常见的内容包括某种处理时间整数，或经验奖励。
    // 注意，现在我们对输入使用原料而不是物品堆。
    private final Recipe.CommonInfo commonInfo;
    private final RightClickBlockRecipe.BlockBookInfo bookInfo;
    private final BlockState inputState;
    private final Ingredient inputItem;
    private final ItemStackTemplate result;

    // 添加一个会设置所有属性的构造函数。
    public RightClickBlockRecipe(Recipe.CommonInfo commonInfo, RightClickBlockRecipe.BlockBookInfo bookInfo, BlockState inputState, Ingredient inputItem, ItemStackTemplate result) {
        this.commonInfo = commonInfo;
        this.bookInfo = bookInfo;
        this.inputState = inputState;
        this.inputItem = inputItem;
        this.result = result;
    }

    // 检查给定输入是否匹配此配方。第一个参数与泛型匹配。
    // 我们检查方块状态和物品堆，只有二者都匹配时才返回 true。
    // 如果需要检查输入尺寸，也会在这里完成。
    @Override
    public boolean matches(RightClickBlockInput input, Level level) {
        return this.inputState == input.state() && this.inputItem.test(input.stack());
    }

    // 在这里根据给定输入返回配方结果。参数与泛型匹配。
    // 可以使用 `ItemStackTemplate#create` 创建结果。
    @Override
    public ItemStack assemble(RightClickBlockInput input) {
        return this.result.create();
    }

    // 为 true 时，会阻止该配方在配方书中同步，或在使用/解锁时授予。
    // 只有当配方不应出现在配方书中时才应为 true，例如地图扩展。
    // 虽然此配方接收输入状态，但它仍可以使用下面的方法用于自定义配方书。
    @Override
    public boolean isSpecial() {
        return true;
    }

    // 此示例概述了最重要的方法。还有许多其他方法可供重写。
    // 有些方法会在下方章节中解释，因为它们无法在这里轻易压缩并理解。
    // 查看 Recipe 的类定义即可看到全部方法。
}
```

### 通用信息 {#common-information}

所有配方都有通用信息；虽然实现方式可能不同，但这些信息会从 JSON 解析出来。对于所有配方，原版提供了 `Recipe.CommonInfo`。目前，它允许配方指定解锁时是否显示通知弹窗。`CommonInfo` 还提供了一个 [map codec][codec] 和 [stream codec][streamcodec]，用于与下方的 [`RecipeSerializer`][serializer] 集成。

因此，`CommonInfo` 可以用于指定 `Recipe` 上的一些方法：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    
    private final Recipe.CommonInfo commonInfo;
    // 其他字段

    public RightClickBlockRecipe(Recipe.CommonInfo commonInfo, ...) {
        this.commonInfo = commonInfo;
        // 其他初始化
    }

    @Override
    public boolean showNotification() {
        return this.commonInfo.showNotification();
    }

    // 其他方法
}
```

:::note
你不必使用 `CommonInfo` record，甚至也不必让 JSON 上可用 `show_notification` 字段。是否使用取决于模组作者判断它是否有意义。
:::

## 配方书信息 {#recipe-book-information}

和通用信息类似，也有一些从 JSON 解析的字段与配方书相关：配方书是一个 [GUI][gui]，用于在某种转换菜单（例如工作台、熔炉等）中显示配方。对于这些字段，原版提供了 `Recipe.BookInfo<CategoryType>` 接口，其中 `CategoryType` 定义配方分类（假设它可序列化）或可转换为分类的中间可序列化对象。和 `CommonInfo` 一样，它提供了 [map codec][codec] 和 [stream codec][streamcodec]，用于与下方的 [`RecipeSerializer`][serializer] 集成。

例如：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    
    private final RightClickBlockRecipe.BlockBookInfo bookInfo;
    // 其他字段

    public RightClickBlockRecipe(RightClickBlockRecipe.BlockBookInfo bookInfo, ...) {
        this.bookInfo = bookInfo;
        // 其他初始化
    }

    @Override
    public String group() {
        return this.bookInfo.group();
    }

    @Override
    public RecipeBookCategory recipeBookCategory() {
        // 将可序列化条目转换为其配方书分类。
        return switch (this.bookInfo.category()) {
            case BUILDING -> RecipeBookCategories.CRAFTING_BUILDING_BLOCKS;
            case EQUIPMENT -> RecipeBookCategories.CRAFTING_EQUIPMENT;
            case REDSTONE -> RecipeBookCategories.CRAFTING_REDSTONE;
            case MISC -> RecipeBookCategories.CRAFTING_MISC;
        };
    }

    // 其他方法

    public record BlockBookInfo(CraftingBookCategory category, String group) implements Recipe.BookInfo<CraftingBookCategory> {
        public static final MapCodec<BlockBookInfo> MAP_CODEC = Recipe.BookInfo.mapCodec(
            // 接收泛型的 codec、默认泛型值，以及
            // `(category, group) -> bookInfo` 的构造函数。
            CraftingBookCategory.CODEC, CraftingBookCategory.MISC, BlockBookInfo::new
        );
        public static final StreamCodec<RegistryFriendlyByteBuf, BlockBookInfo> STREAM_CODEC = Recipe.BookInfo.streamCodec(
            // 接收泛型的 stream codec，以及
            // `(category, group) -> bookInfo` 的构造函数。
            CraftingBookCategory.STREAM_CODEC, BlockBookInfo::new
        );
    }
}
```

:::note
和 `CommonInfo` 一样，你不必使用 `BookInfo`，甚至也不必让 JSON 上可用相关字段。是否对你的配方有意义，由模组作者决定（也就是说，`Recipe#isSpecial` 返回 true 的配方不会出现在配方书中，因此不应使用 `BookInfo`）。不过，`Recipe#group` 和 `recipeBookCategory` 都必须是非 null 对象。
:::

### 配方分组 {#recipe-groups}

分组充当一个键，用于把多个配方在配方书中组合成单个条目。如果分组设置为空字符串，则它会被视为自己的唯一条目。

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 这里还有其他内容

    @Override
    public String group() {
        return this.bookInfo.group();
    }
}
```

### 书中分类 {#book-categories}

`RecipeBookCategory` 简单地定义了该配方在配方书中显示在哪个分组。例如，铁镐合成配方会显示在 `RecipeBookCategories#CRAFTING_EQUIPMENT` 中，而熟鳕鱼配方会显示在 `#FURNANCE_FOOD` 或 `#SMOKER_FOOD` 中。每个配方都关联一个 `RecipeBookCategory`。原版分类可在 `RecipeBookCategories` 中找到。

:::note
熟鳕鱼有两个配方，一个用于熔炉，另一个用于烟熏炉。熔炉和烟熏炉配方有不同的书中分类。
:::

如果你的配方不适合任何现有分类，通常是因为它不使用现有合成站之一（例如工作台、熔炉），则可以创建新的 `RecipeBookCategory`。每个 `RecipeBookCategory` 都必须[注册][registry]到 `BuiltInRegistries#RECIPE_BOOK_CATEGORY`：

```java
/// 对于某个 DeferredRegister<RecipeBookCategory> RECIPE_BOOK_CATEGORIES
public static final Supplier<RecipeBookCategory> RIGHT_CLICK_BLOCK_CATEGORY = RECIPE_BOOK_CATEGORIES.register(
    "right_click_block", RecipeBookCategory::new
);
```

然后，为了设置分类，我们可以重写 `#recipeBookCategory` 来直接返回自己的分类，或使用书信息（如果实现了）映射到我们的分类，如下所示：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 这里还有其他内容

    @Override
    public RecipeBookCategory recipeBookCategory() {
        return switch (this.bookInfo.category()) {
            case BUILDING -> RecipeBookCategories.CRAFTING_BUILDING_BLOCKS;
            case EQUIPMENT -> RecipeBookCategories.CRAFTING_EQUIPMENT;
            case REDSTONE -> RecipeBookCategories.CRAFTING_REDSTONE;
            case MISC -> RIGHT_CLICK_BLOCK_CATEGORY.get();
        };
    }
}
```

### 搜索分类 {#search-categories}

所有 `RecipeBookCategory` 从技术上讲都是 `ExtendedRecipeBookCategory`。还有另一种 `ExtendedRecipeBookCategory` 叫做 `SearchRecipeBookCategory`，在配方书中查看所有配方时，它用于聚合多个 `RecipeBookCategory`。

NeoForge 允许用户通过模组事件总线上的 `RegisterRecipeBookSearchCategoriesEvent#register` 指定自己的 `ExtendedRecipeBookCategory` 作为搜索分类。`register` 接收代表搜索分类的 `ExtendedRecipeBookCategory`，以及组成该搜索分类的各个 `RecipeBookCategory`。`ExtendedRecipeBookCategory` 搜索分类不需要注册到某个原版静态注册表。

```java
// 在某个位置
public static final ExtendedRecipeBookCategory RIGHT_CLICK_BLOCK_SEARCH_CATEGORY = new ExtendedRecipeBookCategory() {};

@SubscribeEvent // 在模组事件总线上
public static void registerSearchCategories(RegisterRecipeBookSearchCategoriesEvent event) {
    event.register(
        // 搜索分类
        RIGHT_CLICK_BLOCK_SEARCH_CATEGORY,
        // 搜索分类内的所有配方分类，以可变参数传入
        RecipeBookCategories.CRAFTING_BUILDING_BLOCKS,
        RecipeBookCategories.CRAFTING_EQUIPMENT,
        RecipeBookCategories.CRAFTING_REDSTONE,
        RIGHT_CLICK_BLOCK_CATEGORY.get()
    )
}
```

## 放置信息 {#placement-info}

`PlacementInfo` 用于定义配方消费者使用的合成要求，以及它能否/如何放入其关联的合成站（例如工作台、熔炉）。`PlacementInfo` 只面向物品原料，因此如果需要其他类型的原料（例如流体、方块），周围逻辑就需要从零实现。在这些情况下，配方可以被标记为不可放置，并通过 `PlacementInfo#NOT_PLACEABLE` 表示。不过，如果你的配方中至少有一个类似物品的对象，就应创建一个 `PlacementInfo`。

可通过 `create` 创建 `PlacementInfo`，它接收一个或一组原料；也可通过 `createFromOptionals` 创建，它接收一个可选原料列表。如果你的配方包含某种空槽位表示，则应使用 `createFromOptionals`，并为空槽位提供空 optional：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 这里还有其他内容
    private PlacementInfo info;

    @Override
    public PlacementInfo placementInfo() {
        // 这个委托用于处理此时原料尚未完全填充的情况。
        // 标签和配方会同时加载，所以可能出现这种情况。
        if (this.info == null) {
            // 使用可选原料，因为方块状态可能有物品表示。
            List<Optional<Ingredient>> ingredients = new ArrayList<>();
            Item stateItem = this.inputState.getBlock().asItem();
            ingredients.add(stateItem != Items.AIR ? Optional.of(Ingredient.of(stateItem)): Optional.empty());
            ingredients.add(Optional.of(this.inputItem));

            // 创建放置信息。
            this.info = PlacementInfo.createFromOptionals(ingredients);
        }

        return this.info;
    }
}
```

## 槽位显示 {#slot-displays}

`SlotDisplay` 表示配方消费者（例如配方书）查看配方时，每个槽位中应渲染什么信息。`SlotDisplay` 有两个方法。首先是 `resolve`，它接收包含可用注册表和燃料值的 `ContextMap`（如 `SlotDisplayContext` 中所示），以及当前 `DisplayContentsFactory`；后者接受此槽位要显示的内容，并返回转换后的内容列表作为输出。其次是 `type`，它保存用于编码/解码显示的 [`MapCodec`][codec] 和 [`StreamCodec`][streamcodec]。

`SlotDisplay` 通常通过 [`Ingredient` 的 `#display`，或模组原料的 `ICustomIngredient#display`][ingredients] 实现；不过在某些情况下，输入可能不是原料，这意味着 `SlotDisplay` 需要使用一个已有显示，或创建一个新的显示。

以下是原版和 NeoForge 提供的可用槽位显示：

- `SlotDisplay.Empty`：表示空内容的槽位。
- `SlotDisplay.ItemSlotDisplay`：表示物品的槽位。
- `SlotDisplay.ItemStackSlotDisplay`：表示物品堆模板的槽位。
- `SlotDisplay.TagSlotDisplay`：表示物品标签的槽位。
- `SlotDisplay.OnlyWithComponent`：过滤另一个显示，只保留带有给定数据组件的物品。
- `SlotDisplay.WithAnyPotion`：表示带有随机 `DataComponents#POTION_CONTENTS` 值的某种输入。
- `SlotDisplay.WithRemainder`：表示带有某种合成剩余物的输入。
- `SlotDisplay.AnyFuel`：表示所有燃料物品的槽位。
- `SlotDisplay.Composite`：表示其他槽位显示组合的槽位。
- `SlotDisplay.DyedSlotDemo`：表示把染料应用到某个目标并设置 `DataComponents#DYED_COLOR` 的槽位。
- `SlotDisplay.SmithingTrimDemoSlotDisplay`：表示用给定材料将随机锻造纹饰应用到某个基础上的槽位。
- `FluidSlotDisplay`：表示流体的槽位。
- `FluidStackSlotDisplay`：表示流体堆的槽位。
- `FluidTagSlotDisplay`：表示流体标签的槽位。

我们的配方中有三个“槽位”：`BlockState` 输入、`Ingredient` 输入和 `ItemStack` 结果。`Ingredient` 输入已经有关联的 `SlotDisplay`，而 `ItemStack` 可由 `SlotDisplay.ItemStackSlotDisplay` 表示。另一方面，`BlockState` 需要自己的自定义 `SlotDisplay` 和 `DisplayContentsFactory`，因为现有实现只接收物品堆；在此示例中，方块状态会以不同方式处理。

从 `DisplayContentsFactory` 开始，它的用途是把某种类型转换为所需的内容显示类型。可用工厂如下：

- `DisplayContentsFactory.ForStacks`：接收 `ItemStack` 的转换器。
- `DisplayContentsFactory.ForRemainders`：接收输入对象和剩余物对象列表的转换器。
- `ForFluidStacks`：接收 `FluidStack` 的转换器。

有了这些，就可以实现 `DisplayContentsFactory` 来把提供的对象转换为所需输出。例如，`SlotDisplay.ItemStackContentsFactory` 接收 `ForStacks` 转换器，并把物品堆转换为 `ItemStack`。

对于我们的 `BlockState`，我们会创建一个接收状态的工厂，并附带一个输出状态本身的基础实现。

```java
// 方块状态的基础转换器。
public interface ForBlockStates<T> extends DisplayContentsFactory<T> {

    // 委托方法。
    default forState(Holder<Block> block) {
        return this.forState(block.value());
    }

    default forState(Block block) {
        return this.forState(block.defaultBlockState());
    }

    // 要接收并转换为所需输出的方块状态。
    T forState(BlockState state);
}

// 方块状态输出的实现。
public class BlockStateContentsFactory implements ForBlockStates<BlockState> {
    // 单例实例。
    public static final BlockStateContentsFactory INSTANCE = new BlockStateContentsFactory();

    private BlockStateContentsFactory() {}

    @Override
    public BlockState forState(BlockState state) {
        return state;
    }
}

// 物品堆输出的实现。
public class BlockStateStackContentsFactory implements ForBlockStates<ItemStack> {
    // 单例实例。
    public static final BlockStateStackContentsFactory INSTANCE = new BlockStateStackContentsFactory();

    private BlockStateStackContentsFactory() {}

    @Override
    public ItemStack forState(BlockState state) {
        return new ItemStack(state.getBlock());
    }
}
```

随后，有了它们，我们可以创建新的 `SlotDisplay`。`SlotDisplay.Type` 必须被[注册][registry]：

```java
// 一个简单的槽位显示。
public record BlockStateSlotDisplay(BlockState state) implements SlotDisplay {
    public static final MapCodec<BlockStateSlotDisplay> CODEC = BlockState.CODEC.fieldOf("state")
        .xmap(BlockStateSlotDisplay::new, BlockStateSlotDisplay::state);
    public static final StreamCodec<RegistryFriendlyByteBuf, BlockStateSlotDisplay> STREAM_CODEC =
        StreamCodec.composite(
            ByteBufCodecs.idMapper(Block.BLOCK_STATE_REGISTRY), BlockStateSlotDisplay::state,
            BlockStateSlotDisplay::new
        );
    
    @Override
    public <T> Stream<T> resolve(ContextMap context, DisplayContentsFactory<T> factory) {
        return switch (factory) {
            // 检查我们的内容工厂，并在必要时进行转换。
            case ForBlockStates<T> states -> Stream.of(states.forState(this.state));
            // 如果你希望根据内容显示类型以不同方式处理内容，
            //   则可以像这样对其他显示进行 case。
            case ForStacks<T> stacks -> Stream.of(stacks.forStack(state.getBlock().asItem()));
            // 如果没有工厂匹配，则不在转换后的流中返回任何内容。
            default -> Stream.empty();
        }
    }

    @Override
    public SlotDisplay.Type<? extends SlotDisplay> type() {
        // 返回下面注册的类型。
        return BLOCK_STATE_SLOT_DISPLAY.get();
    }
}

// 在某个注册类中
/// 对于某个 DeferredRegister<SlotDisplay.Type<?>> SLOT_DISPLAY_TYPES
public static final Supplier<SlotDisplay.Type<BlockStateSlotDisplay>> BLOCK_STATE_SLOT_DISPLAY = SLOT_DISPLAY_TYPES.register(
    "block_state",
    () -> new SlotDisplay.Type<>(BlockStateSlotDisplay.CODEC, BlockStateSlotDisplay.STREAM_CODEC)
);
```

## 配方显示 {#recipe-display}

`RecipeDisplay` 与 `SlotDisplay` 类似，只是它表示整个配方。默认接口只跟踪配方的 `result`，以及表示应用该配方工作台的 `craftingStation`。`RecipeDisplay` 也有一个 `type`，保存用于编码/解码显示的 [`MapCodec`][codec] 和 [`StreamCodec`][streamcodec]。不过，目前没有可用的 `RecipeDisplay` 子类型包含在客户端正确渲染我们配方所需的全部信息。因此，我们需要创建自己的 `RecipeDisplay`。

所有槽位和原料都应表示为 `SlotDisplay`。任何限制（例如网格大小）都可以用用户自行决定的方式提供。

```java
// 一个简单的配方显示。
public record RightClickBlockRecipeDisplay(
    SlotDisplay inputState,
    SlotDisplay inputItem,
    SlotDisplay result, // 实现 RecipeDisplay#result
    SlotDisplay craftingStation // 实现 RecipeDisplay#craftingStation
) implements RecipeDisplay {
    public static final MapCodec<RightClickBlockRecipeDisplay> MAP_CODEC = RecordCodecBuilder.mapCodec(
        instance -> instance.group(
                    SlotDisplay.CODEC.fieldOf("input_state").forGetter(RightClickBlockRecipeDisplay::inputState),
                    SlotDisplay.CODEC.fieldOf("input_item").forGetter(RightClickBlockRecipeDisplay::inputItem),
                    SlotDisplay.CODEC.fieldOf("result").forGetter(RightClickBlockRecipeDisplay::result),
                    SlotDisplay.CODEC.fieldOf("crafting_station").forGetter(RightClickBlockRecipeDisplay::craftingStation)
                )
                .apply(instance, RightClickBlockRecipeDisplay::new)
    );
    public static final StreamCodec<RegistryFriendlyByteBuf, RightClickBlockRecipeDisplay> STREAM_CODEC = StreamCodec.composite(
        SlotDisplay.STREAM_CODEC,
        RightClickBlockRecipeDisplay::inputState,
        SlotDisplay.STREAM_CODEC,
        RightClickBlockRecipeDisplay::inputItem,
        SlotDisplay.STREAM_CODEC,
        RightClickBlockRecipeDisplay::result,
        SlotDisplay.STREAM_CODEC,
        RightClickBlockRecipeDisplay::craftingStation,
        RightClickBlockRecipeDisplay::new
    );

    @Override
    public RecipeDisplay.Type<? extends RecipeDisplay> type() {
        // 返回下面注册的类型。
        return RIGHT_CLICK_BLOCK_RECIPE_DISPLAY.get();
    }
}

// 在某个注册类中
/// 对于某个 DeferredRegister<RecipeDisplay.Type<?>> RECIPE_DISPLAY_TYPES
public static final Supplier<RecipeDisplay.Type<RightClickBlockRecipeDisplay>> RIGHT_CLICK_BLOCK_RECIPE_DISPLAY = RECIPE_DISPLAY_TYPES.register(
    "right_click_block",
    () -> new RecipeDisplay.Type<>(RightClickBlockRecipeDisplay.CODEC, RightClickBlockRecipeDisplay.STREAM_CODEC)
);
```

然后，我们可以通过像这样重写 `#display` 来为配方创建配方显示：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 这里还有其他内容

    @Override
    public List<RecipeDisplay> display() {
        // 同一个配方可以有许多不同显示。
        // 但此示例会像其他配方一样只使用一个显示。
        return List.of(
            // 使用指定槽位添加我们的配方显示。
            new RightClickBlockRecipeDisplay(
                new BlockStateSlotDisplay(this.inputState),
                this.inputItem.display(),
                new SlotDisplay.ItemStackSlotDisplay(this.result),
                new SlotDisplay.ItemSlotDisplay(Items.GRASS_BLOCK)
            )
        )
    }
}
```

## 配方类型 {#the-recipe-type}

接下来是我们的配方类型。它相当直接，因为除了与配方类型关联的名称外没有其他数据。它是配方系统中两个[注册][registry]部分之一，所以和所有其他注册表一样，我们创建一个 `DeferredRegister` 并向其注册：

```java
public static final DeferredRegister<RecipeType<?>> RECIPE_TYPES =
        DeferredRegister.create(Registries.RECIPE_TYPE, ExampleMod.MOD_ID);

public static final Supplier<RecipeType<RightClickBlockRecipe>> RIGHT_CLICK_BLOCK_TYPE =
        RECIPE_TYPES.register(
                "right_click_block",
                // 创建配方类型，并将 `toString` 设置为该类型的注册表名称。
                RecipeType::simple
        );
```

注册配方类型后，我们必须在配方中重写 `#getType`，如下：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 这里还有其他内容

    @Override
    public RecipeType<? extends Recipe<RightClickBlockInput>> getType() {
        return RIGHT_CLICK_BLOCK_TYPE.get();
    }
}
```

## 配方序列化器 {#the-recipe-serializer}

配方序列化器提供两个 codec：一个 map codec 和一个 stream codec，分别用于从/到 JSON 的序列化，以及从/到网络的序列化。本节不会深入讲解 codec 的工作方式，更多信息请参阅 [Map Codecs][codec] 和 [Stream Codecs][streamcodec]。

我们会在配方类中创建 map codec 和 stream codec。

```java
public static final MapCodec<RightClickBlockRecipe> CODEC = RecordCodecBuilder.mapCodec(inst -> inst.group(
        Recipe.CommonInfo.MAP_CODEC.forGetter(recipe -> recipe.commonInfo),
        RightClickBlockRecipe.BlockBookInfo.MAP_CODEC.forGetter(recipe -> recipe.bookInfo),
        BlockState.CODEC.fieldOf("state").forGetter(RightClickBlockRecipe::getInputState),
        Ingredient.CODEC.fieldOf("ingredient").forGetter(RightClickBlockRecipe::getInputItem),
        ItemStack.CODEC.fieldOf("result").forGetter(RightClickBlockRecipe::getResult)
).apply(inst, RightClickBlockRecipe::new));

public static final StreamCodec<RegistryFriendlyByteBuf, RightClickBlockRecipe> STREAM_CODEC = StreamCodec.composite(
        Recipe.CommonInfo.STREAM_CODEC, recipe -> recipe.commonInfo,
        RightClickBlockRecipe.BlockBookInfo.STREAM_CODEC, recipe -> recipe.bookInfo,
        ByteBufCodecs.idMapper(Block.BLOCK_STATE_REGISTRY), RightClickBlockRecipe::getInputState,
        Ingredient.CONTENTS_STREAM_CODEC, RightClickBlockRecipe::getInputItem,
        ItemStack.STREAM_CODEC, RightClickBlockRecipe::getResult,
        RightClickBlockRecipe::new
);
```

和类型一样，我们会创建并注册序列化器：

```java
public static final DeferredRegister<RecipeType<?>> RECIPE_SERIALIZERS =
        DeferredRegister.create(Registries.RECIPE_SERIALIZER, ExampleMod.MOD_ID);

public static final Supplier<RecipeSerializer<RightClickBlockRecipe>> RIGHT_CLICK_BLOCK =
        RECIPE_SERIALIZERS.register("right_click_block", ()-> new RecipeSerializer<>(RightClickBlockRecipe.CODEC, RightClickBlockRecipe.STREAM_CODEC));
```

类似地，我们还必须在配方中重写 `#getSerializer`，如下：

```java
public class RightClickBlockRecipe implements Recipe<RightClickBlockInput> {
    // 这里还有其他内容

    @Override
    public RecipeSerializer<? extends Recipe<RightClickBlockInput>> getSerializer() {
        return RIGHT_CLICK_BLOCK.get();
    }
}
```

## 合成机制 {#the-crafting-mechanic}

现在配方的所有部分都已完成，你可以制作一些配方 JSON（见 [datagen] 章节），然后像上面那样查询配方管理器获取配方。接下来如何处理配方取决于你。常见用例是让某台机器处理你的配方，并把活动配方存为字段。

不过在我们的例子中，我们希望当物品右键点击方块时应用该配方。我们会使用一个[事件处理器][event]来实现。请记住，这是一个示例实现，你可以按任何喜欢的方式修改它（只要确保在服务器上运行）。由于我们希望客户端和服务器上的交互状态匹配，还需要[通过网络同步任何相关输入状态][networking]。

我们可以像这样设置一个简单的网络实现来同步配方输入：

```java
// 基础数据包类，必须注册。
public record ClientboundRightClickBlockRecipesPayload(
    Set<BlockState> inputStates, Set<Holder<Item>> inputItems
) implements CustomPacketPayload {

    // ...
}

// 数据包把数据存储在实例类中。
// 同时存在于服务器和客户端，用于进行初始匹配。
public interface RightClickBlockRecipeInputs {

    Set<BlockState> inputStates();
    Set<Holder<Item>> inputItems();

    default boolean test(BlockState state, ItemStack stack) {
        return this.inputStates().contains(state) && this.inputItems().contains(stack.getItemHolder());
    }
}

// 服务器资源监听器，以便在配方重载时也能重载。
public class ServerRightClickBlockRecipeInputs implements ResourceManagerReloadListener, RightClickBlockRecipeInputs {

    public static final Identifier ID = Identifier.fromNamespaceAndPath("examplemod", "block_recipe_inputs");

    private final RecipeManager recipeManager;

    private Set<BlockState> inputStates;
    private Set<Holder<Item>> inputItems;

    public RightClickBlockRecipeInputs(RecipeManager recipeManager) {
        this.recipeManager = recipeManager;
    }

    // 在这里设置输入，因为 #apply 会根据监听器注册顺序同步触发。
    // 配方始终会先应用。
    @Override
    public void onResourceManagerReload(ResourceManager manager) {
        MinecraftServer server = ServerLifecycleHooks.getCurrentServer();
        if (server == null) return; // 理论上永远不会为 null

        // 填充输入。
        Set<BlockState> inputStates = new HashSet<>();
        Set<Holder<Item>> inputItems = new HashSet<>();

        this.recipeManager.recipeMap().byType(RIGHT_CLICK_BLOCK_TYPE.get())
            .forEach(holder -> {
                var recipe = holder.value();
                inputStates.add(recipe.getInputState());
                inputItems.addAll(recipe.getInputItem().items());
            });
        
        this.inputStates = Set.copyOf(inputStates);
        this.inputItems = Set.copyOf(inputItems);
    }

    public void syncToClient(Stream<ServerPlayer> players) {
        ClientboundRightClickBlockRecipesPayload payload =
            new ClientboundRightClickBlockRecipesPayload(this.inputStates, this.inputItems);
        players.forEach(player -> PacketDistributor.sendToPlayer(player, payload));
    }

    @Override
    public Set<BlockState> inputStates() {
        return this.inputStates;
    }

    @Override
    public Set<Holder<Item>> inputItems() {
        return this.inputItems;
    }
}

// 用于保存输入的客户端实现。
public record ClientRightClickBlockRecipeInputs(
    Set<BlockState> inputStates, Set<Holder<Item>> inputItems
) implements RightClickBlockRecipeInputs {

    public ClientRightClickBlockRecipeInputs(Set<BlockState> inputStates, Set<Holder<Item>> inputItems) {
        this.inputStates = Set.copyOf(inputStates);
        this.inputItems = Set.copyOf(inputItems);
    }
}

// 根据所在端处理配方实例。
public class ServerRightClickBlockRecipes {

    private static ServerRightClickBlockRecipeInputs inputs;

    public static RightClickBlockRecipeInputs inputs() {
        return ServerRightClickBlockRecipes.inputs;
    }

    @SubscribeEvent // 在游戏事件总线上
    public static void addListener(AddServerReloadListenersEvent event) {
        // 注册服务器重载监听器。
        ServerRightClickBlockRecipes.inputs = new ServerRightClickBlockRecipeInputs(
            event.getServerResources().getRecipeManager()
        );
        event.addListener(ServerRightClickBlockRecipeInputs.ID, ServerRightClickBlockRecipes.inputs);
        // 确保它在配方之后运行。
        event.addDependency(VanillaServerListeners.RECIPES, ServerRightClickBlockRecipeInputs.ID);
    }

    @SubscribeEvent // 在游戏事件总线上
    public static void datapackSync(OnDatapackSyncEvent event) {
        // 发送到客户端。
        ServerRightClickBlockRecipes.inputs.syncToClient(event.getRelevantPlayers());
    }
}

public class ClientRightClickBlockRecipes {

    private static ClientRightClickBlockRecipeInputs inputs;

    public static RightClickBlockRecipeInputs inputs() {
        return ClientRightClickBlockRecipes.inputs;
    }

    // 处理发送来的数据包。
    public static void handle(final ClientboundRightClickBlockRecipesPayload data, final IPayloadContext context) {
        // 在主线程上对数据执行操作。
        ClientRightClickBlockRecipes.inputs = new ClientRightClickBlockRecipeInputs(
            data.inputStates(), data.inputItems()
        );
    }

    @SubscribeEvent // 仅在物理客户端的游戏事件总线上
    public static void clientLogOut(ClientPlayerNetworkEvent.LoggingOut event) {
        // 世界退出时清除已存储的输入。
        ClientRightClickBlockRecipes.inputs = null;
    }
}

public class RightClickBlockRecipes {
    // 创建代理方法以正确访问。
    public static RightClickBlockRecipeInputs inputs(Level level) {
        return level.isClientSide()
            ? ClientRightClickBlockRecipes.inputs()
            : ServerRightClickBlockRecipes.inputs();
    }
}
```

或者，你也可以改为[把完整配方同步到客户端][clientrecipes]：

```java
// 同时存在于服务器和客户端，用于进行初始匹配。
public interface RightClickBlockRecipeInputs {

    Set<BlockState> inputStates();
    Set<Holder<Item>> inputItems();

    default boolean test(BlockState state, ItemStack stack) {
        return this.inputStates().contains(state) && this.inputItems().contains(stack.getItemHolder());
    }
}

// 服务器资源监听器，以便在配方重载时也能重载。
public class ServerRightClickBlockRecipeInputs implements ResourceManagerReloadListener, RightClickBlockRecipeInputs {

    public static final Identifier ID = Identifier.fromNamespaceAndPath("examplemod", "block_recipe_inputs");

    private final RecipeManager recipeManager;

    private Set<BlockState> inputStates;
    private Set<Holder<Item>> inputItems;

    public RightClickBlockRecipeInputs(RecipeManager recipeManager) {
        this.recipeManager = recipeManager;
    }

    // 在这里设置输入，因为 #apply 会根据监听器注册顺序同步触发。
    // 配方始终会先应用。
    @Override
    public void onResourceManagerReload(ResourceManager manager) {
        MinecraftServer server = ServerLifecycleHooks.getCurrentServer();
        if (server != null) { // 理论上永远不会为 null
            // 填充输入。
            Set<BlockState> inputStates = new HashSet<>();
            Set<Holder<Item>> inputItems = new HashSet<>();

            this.recipeManager.recipeMap().byType(RIGHT_CLICK_BLOCK_TYPE.get())
                .forEach(holder -> {
                    var recipe = holder.value();
                    inputStates.add(recipe.getInputState());
                    inputItems.addAll(recipe.getInputItem().items());
                });
            
            this.inputStates = Set.copyOf(inputStates);
            this.inputItems = Set.copyOf(inputItems);
        }
    }

    @Override
    public Set<BlockState> inputStates() {
        return this.inputStates;
    }

    @Override
    public Set<Holder<Item>> inputItems() {
        return this.inputItems;
    }
}

// 用于保存输入的客户端实现。
public record ClientRightClickBlockRecipeInputs(
    Set<BlockState> inputStates, Set<Holder<Item>> inputItems
) implements RightClickBlockRecipeInputs {

    public ClientRightClickBlockRecipeInputs(Set<BlockState> inputStates, Set<Holder<Item>> inputItems) {
        this.inputStates = Set.copyOf(inputStates);
        this.inputItems = Set.copyOf(inputItems);
    }
}

// 根据所在端处理配方实例。
public class ServerRightClickBlockRecipes {

    private static ServerRightClickBlockRecipeInputs inputs;

    public static RightClickBlockRecipeInputs inputs() {
        return ServerRightClickBlockRecipes.inputs;
    }

    @SubscribeEvent // 在游戏事件总线上
    public static void addListener(AddServerReloadListenersEvent event) {
        // 注册服务器重载监听器。
        ServerRightClickBlockRecipes.inputs = new ServerRightClickBlockRecipeInputs(
            event.getServerResources().getRecipeManager()
        );
        event.addListener(ServerRightClickBlockRecipeInputs.ID, ServerRightClickBlockRecipes.inputs);
        // 确保它在配方之后运行。
        event.addDependency(VanillaServerListeners.RECIPES, ServerRightClickBlockRecipeInputs.ID);
    }

    @SubscribeEvent // 在游戏事件总线上
    public static void datapackSync(OnDatapackSyncEvent event) {
        // 指定要同步到客户端的配方类型。
        event.sendRecipes(RIGHT_CLICK_BLOCK_TYPE.get());
    }
}

public class ClientRightClickBlockRecipes {

    private static ClientRightClickBlockRecipeInputs inputs;

    public static RightClickBlockRecipeInputs inputs() {
        return ClientRightClickBlockRecipes.inputs;
    }

    @SubscribeEvent // 仅在物理客户端的游戏事件总线上
    public static void recipesReceived(RecipesReceivedEvent event) {
        // 存储配方。
        Set<BlockState> inputStates = new HashSet<>();
        Set<Holder<Item>> inputItems = new HashSet<>();

        event.getRecipeMap().byType(RIGHT_CLICK_BLOCK_TYPE.get())
            .forEach(holder -> {
                var recipe = holder.value();
                inputStates.add(recipe.getInputState());
                inputItems.addAll(recipe.getInputItem().items());
            });
        
        ClientRightClickBlockRecipes.inputs = new ClientRightClickBlockRecipeInputs(
            inputStates, inputItems
        );
    }

    @SubscribeEvent // 仅在物理客户端的游戏事件总线上
    public static void clientLogOut(ClientPlayerNetworkEvent.LoggingOut event) {
        // 世界退出时清除已存储的输入。
        ClientRightClickBlockRecipes.inputs = null;
    }
}

public class RightClickBlockRecipes {
    // 创建代理方法以正确访问。
    public static RightClickBlockRecipeInputs inputs(Level level) {
        return level.isClientSide()
            ? ClientRightClickBlockRecipes.inputs()
            : ServerRightClickBlockRecipes.inputs();
    }
}
```

然后，使用同步后的输入，我们可以在游戏中检查被使用的输入：

```java
@SubscribeEvent // 在游戏事件总线上
public static void useItemOnBlock(UseItemOnBlockEvent event) {
    // 如果我们不在事件的方块指定阶段，则跳过。详情见该事件的 javadocs。
    if (event.getUsePhase() != UseItemOnBlockEvent.UsePhase.BLOCK) return;
    // 获取参数，以便先检查输入。
    Level level = event.getLevel();
    BlockPos pos = event.getPos();
    BlockState blockState = level.getBlockState(pos);
    ItemStack itemStack = event.getItemStack();

    // 在两端检查输入是否可能产生配方。
    if (!RightClickBlockRecipes.inputs(level).test(blockState, itemStack)) return;

    // 如果可以，则在检查配方前确保位于服务器。
    if (!level.isClientSide() && level instanceof ServerLevel serverLevel) {
        // 创建输入并查询配方。
        RightClickBlockInput input = new RightClickBlockInput(blockState, itemStack);
        Optional<RecipeHolder<? extends Recipe<CraftingInput>>> optional = serverLevel.recipeAccess().getRecipeFor(
            // 配方类型。
            RIGHT_CLICK_BLOCK_TYPE.get(),
            input,
            level
        );
        ItemStack result = optional
            .map(RecipeHolder::value)
            .map(e -> e.assemble(input))
            .orElse(ItemStack.EMPTY);
        
        // 如果有结果，则破坏方块并把结果掉落到世界中。
        if (!result.isEmpty()) {
            level.removeBlock(pos, false);
            ItemEntity entity = new ItemEntity(level,
                    // pos 的中心。
                    pos.getX() + 0.5, pos.getY() + 0.5, pos.getZ() + 0.5,
                    result);
            level.addFreshEntity(entity);
        }
    }

    // 取消事件以在任意端停止交互流程。
    // 前面已经确保可能存在结果。
    event.cancelWithResult(InteractionResult.SUCCESS_SERVER);
}
```

## 数据生成 {#data-generation}

要为你自己的配方序列化器创建配方构建器，需要实现 `RecipeBuilder` 及其方法。一个常见实现（部分复制自原版）如下：

```java
// 该类是抽象的，因为存在大量按配方序列化器变化的逻辑。
// 它用于展示所有（原版）配方构建器的公共部分。
public abstract class SimpleRecipeBuilder implements RecipeBuilder {
    // 将字段设为 protected，以便子类可以使用。
    protected final ItemStackTemplate result;
    protected String group = "";
    protected boolean showNotification = true;

    // 提供构建配方解锁进度的通用方式。
    // 如果使用它，构建器还必须指定 `RecipeCategory`，
    // 用于确定输出文件夹。
    protected final RecipeUnlockAdvancementBuilder advancementBuilder;
    protected final RecipeCategory category;

    // 构造函数通常会接受结果物品堆模板。
    // 也可以改用静态构建器方法。
    public SimpleRecipeBuilder(ItemStackTemplate result, RecipeCategory category) {
        this.result = result;
        this.category = category;
        this.advancementBuilder = new RecipeUnlockAdvancementBuilder();
    }

    // 此方法为配方进度添加一个准则。
    @Override
    public SimpleRecipeBuilder unlockedBy(String name, Criterion<?> criterion) {
        this.criteria.put(name, criterion);
        return this;
    }

    // 此方法添加配方书分组。如果你不想使用配方书分组，
    // 可以移除 this.group 字段，并让此方法成为无操作方法（即返回 this）。
    @Override
    public SimpleRecipeBuilder group(@Nullable String group) {
        this.group = Objects.requireNonNullElse(group, "");
        return this;
    }

    // 此方法设置解锁时是否显示通知弹窗。如果你希望
    // 该值硬编码，则移除 this.showNotification 字段和此方法。
    public SimpleRecipeBuilder showNotification(boolean showNotification) {
        this.showNotification = showNotification;
        return this;
    }

    // 使用 `#save(RecipeOutput)` 时返回配方 id。
    @Override
    public ResourceKey<Recipe<?>> defaultId() {
        // 如果结果不是 `ItemStackTemplate`，则需要使用结果
        // 手动构造 `ResourceKey`。
        return RecipeBuilder.getDefaultRecipeId(this.result);
    }
}
```

这样，我们就有了配方构建器的基础。现在，在继续处理依赖配方序列化器的部分之前，应先考虑配方工厂要做成什么。在我们的例子中，直接使用构造函数是合理的。在其他情况下，使用静态辅助方法或小型函数式接口会更合适。如果你用一个构建器服务多个配方类，这一点尤其重要。

使用 `RightClickBlockRecipe::new` 作为配方工厂，并复用上面的 `SimpleRecipeBuilder` 类，我们可以为 `RightClickBlockRecipe` 创建如下配方构建器：

```java
public class RightClickBlockRecipeBuilder extends SimpleRecipeBuilder {
    private final BlockState inputState;
    private final Ingredient inputItem;

    // 因为我们恰好各有一个输入，所以把它们传给构造函数。
    // 对于拥有某种原料列表的配方序列化器，其构建器通常会
    // 初始化一个空列表，并改用 #addIngredient 或类似方法。
    public RightClickBlockRecipeBuilder(ItemStackTemplate result, RecipeCategory category, BlockState inputState, Ingredient inputItem) {
        super(result, category);
        this.inputState = inputState;
        this.inputItem = inputItem;
    }

    // 使用给定 RecipeOutput 和键保存配方。此方法定义在 RecipeBuilder 接口中。
    @Override
    public void save(RecipeOutput output, ResourceKey<Recipe<?>> key) {
        // 创建配方。
        RightClickBlockRecipe recipe = new RightClickBlockRecipe(
            RecipeBuilder.createCraftingCommonInfo(this.showNotification),
            new RightClickBlockRecipe.BlockBookInfo(
                RecipeBuilder.determineCraftingBookCategory(this.category),
                this.group
            ),
            this.inputState,
            this.inputItem,
            this.result
        );

        // 将 id、配方和配方进度传入 RecipeOutput。
        output.accept(key, recipe, this.advancementBuilder.build(output, key, this.category));
    }
}
```

现在，在[数据生成][recipedatagen]期间，你可以像调用其他配方构建器一样调用自己的配方构建器：

```java
@Override
protected void buildRecipes(RecipeOutput output) {
    new RightClickRecipeBuilder(
            // 我们的构造函数参数。此示例添加了经典的泥土 -> 钻石转换。
            new ItemStackTemplate(Items.DIAMOND),
            RecipeCategory.MISC,
            Blocks.DIRT.defaultBlockState(),
            Ingredient.of(Items.APPLE)
    )
            .unlockedBy("has_apple", this.has(Items.APPLE))
            .save(output);
    // 这里还有其他配方构建器。
}
```

:::note
也可以把 `SimpleRecipeBuilder` 合并进 `RightClickBlockRecipeBuilder`（或你自己的配方构建器），尤其是在你只有一两个配方构建器时。这里的抽象用于展示构建器中哪些部分依赖配方，哪些部分不依赖。
:::

[clientrecipes]: index.md#client-side-recipes
[codec]: ../../../datastorage/codecs.md
[datagen]: #data-generation
[event]: ../../../concepts/events.md
[gui]: ../../../rendering/screens.md
[ingredients]: ingredients.md
[networking]: ../../../networking/payload.md
[recipedatagen]: index.md#data-generation
[registry]: ../../../concepts/registries.md#methods-for-registering
[serializer]: #the-recipe-serializer
[streamcodec]: ../../../networking/streamcodecs.md
