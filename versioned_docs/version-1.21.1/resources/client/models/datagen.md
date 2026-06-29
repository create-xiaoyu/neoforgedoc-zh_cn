# 模型数据生成 {#model-datagen}

与大多数 JSON 数据一样，方块和物品模型，以及它们所需的方块状态文件和[客户端物品][citems]，都可以通过 [datagen][datagen] 生成。这全部由原版 `ModelProvider` 处理，NeoForge 通过 `ExtendedModelTemplateBuilder` 提供扩展。由于模型 JSON 本身在方块和物品模型之间很相似，datagen 代码也相对类似。

## 模型模板

每个模型都从一个 `ModelTemplate` 开始。对于原版来说，`ModelTemplate` 充当某个预生成模型文件的父级，定义父模型、所需纹理槽以及要应用的文件后缀。对于 NeoForge，`ExtendedModelTemplate` 通过 `ExtendedModelTemplateBuilder` 构造，允许用户生成模型直到其基础元素和面，并支持任何 NeoForge 添加的功能。

可以使用 `ModelTemplates` 中的方法之一，或调用构造函数来创建 `ModelTemplate`。构造函数接收相对于 `models` 目录的可选父模型 `Identifier`、一个可选字符串（应用到文件路径末尾；例如按下的按钮会附加 `_pressed`），以及一个 `TextureSlot` 可变参数；这些 `TextureSlot` 必须被定义，否则 datagen 会崩溃。`TextureSlot` 只是一个字符串，用于定义 `textures` 映射中某张纹理的“键”。每个键也可以有一个父 `TextureSlot`，如果没有为特定槽指定纹理，就会解析到父槽。例如，`TextureSlot#PARTICLE` 会先查找已定义的 `particle` 纹理，再检查已定义的 `texture` 值，最后检查 `all`。如果该槽或其父槽没有被定义，数据生成期间就会抛出崩溃。

```java
// 假设有一张纹理被引用为 '#base'
// 可通过指定 'base' 或 'all' 来解析
public static final TextureSlot BASE = TextureSlot.create("base", TextureSlot.ALL);

// 假设存在某个模型 'examplemod:block/example_template'
public static final ModelTemplate EXAMPLE_TEMPLATE = new ModelTemplate(
    // 父模型位置
    Optional.of(
        ModelLocationUtils.decorateBlockModelLocation("examplemod:example_template")
    ),
    // 应用到使用此模板的任何模型末尾的后缀
    Optional.of("_example"),
    // 必须定义的所有纹理槽
    // 应根据父模型中未定义的内容尽可能具体
    TextureSlot.PARTICLE,
    BASE
);
```

NeoForge 添加的 `ExtendedModelTemplate` 可以通过 `ExtendedModelTemplateBuilder#builder` 构造，或对现有原版模板使用 `ModelTemplate#extend` 构造。随后可使用 `#build` 将 builder 解析为模板。builder 的方法提供对模型 JSON 构造的完整控制：

| 方法                                             | 效果                                                                                                                                                                                                                                                                                                                                                   |
|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `#parent(Identifier parent)`                     | 设置相对于 `models` 目录的父模型位置。 |
| `#suffix(String suffix)`                         | 把字符串追加到模型文件路径末尾。 |
| `#requiredTextureSlot(TextureSlot slot)`         | 添加一个必须在 `TextureMapping` 中定义才能生成的纹理槽。 |
| `transform(ItemDisplayContext type, Consumer<TransformVecBuilder> action)` | 添加一个通过 consumer 配置的 `TransformVecBuilder`，用于设置模型上的 `display`。 |
| `#ambientOcclusion(boolean ambientOcclusion)`    | 设置是否使用[环境光遮蔽][ao]。 |
| `#guiLight(UnbakedModel.GuiLight light)`         | 设置 GUI 光照。可以是 `GuiLight.FRONT` 或 `GuiLight.SIDE`。 |
| `#element(Consumer<ElementBuilder> action)`      | 添加一个新的 `ElementBuilder`（等价于向模型添加一个新[元素][elements]），并通过 consumer 配置它。 |
| `#customLoader(Supplier customLoaderFactory, Consumer action)` | 使用给定 factory，让此模型使用[自定义加载器][custommodelloader]，从而使用通过 consumer 配置的自定义加载器 builder。这会改变 builder 类型，因此根据加载器实现不同，可能会使用不同方法。NeoForge 开箱提供了一些自定义加载器，更多信息（包括 datagen）见链接文章。 |
| `#rootTransforms(Consumer<RootTransformsBuilder> action)` | 通过 consumer 配置模型的变换，这些变换会在物品显示和方块状态变换之前应用。 |

:::tip
虽然可以通过 datagen 创建精细复杂的模型，但更推荐使用 [Blockbench][blockbench] 等建模软件创建更复杂的模型，然后直接使用导出的模型，或将它们作为其他模型的父模型。
:::

### 创建模型实例

现在我们有了 `ModelTemplate`，可以通过调用 `ModelTemplate#create*` 方法之一来生成模型本身。虽然每个 create 方法接收的参数不同，但核心上它们都接收代表文件名的 `Identifier`、一个把 `TextureSlot` 映射到相对于 `textures` 目录的某个 `Identifier` 的 `TextureMapping`，以及作为 `BiConsumer<Identifier, ModelInstance>` 的模型输出。然后，该方法本质上会创建用于生成模型的 `JsonObject`，如果提供了重复项就会抛出错误。

:::note
调用基础 `create` 方法不会应用已存储的后缀。只有接收方块或物品的 `create*` 方法会这样做。
:::

```java
// 给定某个 BiConsumer<Identifier, ModelInstance> modelOutput
// 假设有一个 DeferredBlock<Block> EXAMPLE_BLOCK
EXAMPLE_TEMPLATE.create(
    // 在 'assets/minecraft/models/block/example_block_example.json' 创建模型
    EXAMPLE_BLOCK.get(),
    // 定义槽中的纹理
    new TextureMapping()
        // "particle": "examplemod:item/example_block"
        .put(TextureSlot.PARTICLE, TextureMapping.getBlockTexture(EXAMPLE_BLOCK.get()))
        // "base": "examplemod:item/example_block_base"
        .put(TextureSlot.BASE, TextureMapping.getBlockTexture(EXAMPLE_BLOCK.get(), "_base")),
    // 生成模型 json 的 consumer
    modelOutput
);
```

有时，生成的模型会为纹理使用相似的模型模板和命名模式（例如，普通方块的纹理就是方块名称）。在这些情况下，可以创建 `TexturedModel.Provider` 来帮助去除冗余。该提供器本质上是一个函数式接口，接收某个 `Block` 并返回一个用于生成模型的 `TexturedModel`（`ModelTemplate`/`TextureMapping` 对）。这个接口通过 `TexturedModel#createDefault` 构造，它接收一个把 `Block` 映射到其 `TextureMapping` 的函数，以及要使用的 `ModelTemplate`。然后可以用要生成的 `Block` 调用 `TexturedModel.Provider#create` 来生成模型。

```java
public static final TexturedModel.Provider EXAMPLE_TEMPLATE_PROVIDER = TexturedModel.createDefault(
    // 方块到纹理的映射
    block -> new TextureMapping()
        .put(TextureSlot.PARTICLE, TextureMapping.getBlockTexture(block))
        .put(TextureSlot.BASE, TextureMapping.getBlockTexture(block, "_base")),
    // 用于生成的模板
    EXAMPLE_TEMPLATE
);

// 给定某个 BiConsumer<Identifier, ModelInstance> modelOutput
// 假设有一个 DeferredBlock<Block> EXAMPLE_BLOCK
EXAMPLE_TEMPLATE_PROVIDER.create(
    // 在 'assets/minecraft/models/block/example_block_example.json' 创建模型
    EXAMPLE_BLOCK.get(),
    // 生成模型 json 的 consumer
    modelOutput
);
```

## `ModelProvider`

方块和物品模型 datagen 都使用由 `registerModels` 提供的生成器，分别名为 `BlockModelGenerators` 和 `ItemModelGenerators`。每个生成器都会生成模型 JSON 以及任何额外所需文件（方块状态、客户端物品）。每个生成器都包含各种辅助方法，它们会把所有文件的构造批量合并为一个易用方法，例如使用 `ModelTemplates#FLAT_ITEM` 的 `ItemModelGenerators#generateFlatItem` 可创建基础 `item/generated` 模型，或者 `BlockModelGenerators#createTrivialCube` 可创建基础 `block/cube_all` 模型。

```java
public class ExampleModelProvider extends ModelProvider {

    public ExampleModelProvider(PackOutput output) {
        // 将 "examplemod" 替换为你自己的 mod id。
        super(output, "examplemod");
    }

    @Override
    protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
        // 在这里生成模型和关联文件
    }
}
```

和所有数据提供器一样，不要忘记把你的提供器注册到事件：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(ExampleModelProvider::new);
}
```

### 方块模型数据生成 {#block-model-datagen}

现在，若要实际生成方块状态和方块模型文件，你既可以在 `ModelProvider#registerModels` 中调用 `BlockModelGenerators` 的许多 public 方法之一，也可以自己把生成文件传给用于方块状态文件的 `blockStateOutput`、用于非平凡客户端物品的 `itemModelOutput`，以及用于模型 JSON 的 `modelOutput`。

:::note
如果你为方块注册了关联的 `BlockItem`，但没有生成客户端物品，`ModelProvider` 会自动生成一个客户端物品，并使用默认方块模型位置 `assets/<namespace>/models/block/<path>.json` 作为其模型。
:::

```java
public class ExampleModelProvider extends ModelProvider {

    public ExampleModelProvider(PackOutput output) {
        // 将 "examplemod" 替换为你自己的 mod id。
        super(output, "examplemod");
    }

    @Override
    protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
        // 占位值，应把它们的用法替换为真实值。模型 builder 的用法见上文，
        // 模型 builder 提供的辅助方法见下文。
        Block block = MyBlocksClass.EXAMPLE_BLOCK.get();

        // 创建一个每一面都使用同一纹理的简单方块模型。
        // 纹理必须位于 assets/<namespace>/textures/block/<path>.png，其中
        // <namespace> 和 <path> 分别是方块注册名的命名空间和路径。
        // 大多数（完整）方块都使用它，例如木板、圆石或砖块。
        blockModels.createTrivialCube(block);

        // 接受要使用的 `TexturedModel.Provider` 的重载。
        blockModels.createTrivialBlock(block, EXAMPLE_TEMPLATE_PROVIDER);

        // 方块物品会自动生成模型
        // 但假设你想生成不同的物品，例如扁平物品
        blockModels.registerSimpleFlatItemModel(block);

        // 添加原木方块模型。需要 assets/<namespace>/textures/block/<path>.png 和
        // assets/<namespace>/textures/block/<path>_top.png 两张纹理，分别引用侧面和顶部纹理。
        // 注意这里输入的方块限制为 RotatedPillarBlock，这是原版原木使用的类。
        blockModels.woodProvider(block).log(block);

        // 类似 WoodProvider#logWithHorizontal。由石英柱和类似方块使用。
        blockModels.createRotatedPillarWithHorizontalVariant(block, TexturedModel.COLUMN_ALT, TexturedModel.COLUMN_HORIZONTAL_ALT);

        // 使用 `ExtendedModelTemplate` 指定要使用的渲染类型。
        blockModels.createRotatedPillarWithHorizontalVariant(block,
            TexturedModel.COLUMN_ALT.updateTemplate(template ->
                template.extend().renderType("minecraft:cutout").build()
            ),
            TexturedModel.COLUMN_HORIZONTAL_ALT.updateTemplate(template ->
                template.extend().renderType(this.mcLocation("cutout_mipped")).build()
            )
        );

        // 指定一个可水平旋转的方块模型，带有侧面纹理、正面纹理和顶部纹理。
        // 底部也会使用侧面纹理。如果你不需要正面或顶部纹理，
        // 只需把侧面纹理传入两次。由熔炉和类似方块使用。
        blockModels.createHorizontallyRotatedBlock(
            block,
            TexturedModel.Provider.ORIENTABLE_ONLY_TOP.updateTexture(mapping ->
                mapping.put(TextureSlot.SIDE, this.modLocation("block/example_texture_side"))
                .put(TextureSlot.FRONT, this.modLocation("block/example_texture_front"))
                .put(TextureSlot.TOP, this.modLocation("block/example_texture_top"))
            )
        );

        // 指定一个附着在某个面的可水平旋转方块模型，例如按钮。
        // 会考虑方块放在地面和天花板上的情况，并相应旋转它们。
        blockModels.familyWithExistingFullBlock(block).button(block);

        // 创建用于方块状态文件的模型
        Identifier modelLoc = TexturedModel.CUBE.create(block, blockModels.modelOutput);

        // 创建一个用于变换的通用 variant
        Variant variant = new Variant(modelLoc);

        // 基础单 variant 模型
        blockModels.blockStateOutput.accept(
            MultiVariantGenerator.dispatch(
                block,
                new MultiVariant(
                    WeightedList.of(
                        new Weighted<>(
                            // 设置模型
                            variant
                                // 设置绕 x 和 y 轴的旋转
                                .with(VariantMutator.X_ROT.withValue(Quadrant.R90))
                                .with(VariantMutator.Y_ROT.withValue(Quadrant.R180))
                                // 设置 uvlock
                                .with(VariantMutator.UV_LOCK.withValue(true)),
                            // 设置权重
                            5
                        )
                    )
                )
            )
        );

        // 基于方块状态属性添加一个或多个模型
        blockModels.blockStateOutput.accept(
            MultiVariantGenerator.dispatch(
                block,
                // 创建基础 multi-variant
                BlockModelGenerators.variant(variant)
            ).with(
                // 应用属性 dispatch
                // 会基于提供的 mutator 改变 variant
                PropertyDispatch.modify(BlockStateProperties.AXIS)
                    .select(Direction.Axis.Y, BlockModelGenerators.NOP)
                    .select(Direction.Axis.Z, BlockModelGenerators.X_ROT_90)
                    .select(Direction.Axis.X, BlockModelGenerators.X_ROT_90.then(BlockModelGenerators.Y_ROT_90))
            )
        );

        // 生成 multipart
        blockModels.blockStateOutput.accept(
            MultiPartGenerator.multiPart(block)
                // 提供基础模型
                .with(BlockModelGenerators.variant(variant))
                // 添加 variant 出现的条件
                .with(
                    // 添加要应用的条件
                    new CombinedCondition(
                        CombinedCondition.Operation.OR,
                        List.of(
                            // 至少一个条件为 true 时
                            BlockModelGenerators.condition().term(BlockStateProperties.FACING, Direction.NORTH, Direction.SOUTH)
                            // 可以嵌套任意数量的条件或分组
                            new CombinedCondition(
                                CombinedCondition.Operation.AND,
                                List.of(
                                    BlockModelGenerators.condition().term(BlockStateProperties.FACING, Direction.NORTH)
                                )
                            )
                        )
                    ),
                    // 提供要改变的 variant
                    BlockModelGenerators.variant(variant)
                )
        );
    }
}
```

## 物品模型数据生成 {#item-model-datagen}

生成物品模型要简单得多，主要原因是 `ItemModelGenerators` 和 `ItemModelUtils` 中有大量用于属性信息的辅助方法。与上文类似，你既可以在 `ModelProvider#registerModels` 中调用 `ItemModelGenerators` 的许多 public 方法之一，也可以自己把生成文件传给用于非平凡客户端物品的 `itemModelOutput` 和用于模型 JSON 的 `modelOutput`。

```java
public class ExampleModelProvider extends ModelProvider {

    public ExampleModelProvider(PackOutput output) {
        // 将 "examplemod" 替换为你自己的 mod id。
        super(output, "examplemod");
    }

    @Override
    protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
        // 最常见的物品
        // item/generated，layer0 纹理为物品名称
        itemModels.generateFlatItem(MyItemsClass.EXAMPLE_ITEM.get(), ModelTemplates.FLAT_ITEM);

        // 类似弓的物品
        ItemModel.Unbaked bow = ItemModelUtils.plainModel(ModelLocationUtils.getModelLocation(MyItemsClass.EXAMPLE_ITEM.get()));
        ItemModel.Unbaked pullingBow0 = ItemModelUtils.plainModel(this.createFlatItemModel(MyItemsClass.EXAMPLE_ITEM.get(), "_pulling_0", ModelTemplates.BOW));
        ItemModel.Unbaked pullingBow1 = ItemModelUtils.plainModel(this.createFlatItemModel(MyItemsClass.EXAMPLE_ITEM.get(), "_pulling_1", ModelTemplates.BOW));
        ItemModel.Unbaked pullingBow2 = ItemModelUtils.plainModel(this.createFlatItemModel(MyItemsClass.EXAMPLE_ITEM.get(), "_pulling_2", ModelTemplates.BOW));
        this.itemModelOutput.accept(
            MyItemsClass.EXAMPLE_ITEM.get(),
            // 物品的条件模型
            ItemModelUtils.conditional(
                // 检查物品是否正在被使用
                ItemModelUtils.isUsingItem(),
                // 为 true 时，根据使用持续时间选择模型
                ItemModelUtils.rangeSelect(
                    new UseDuration(false),
                    // 应用到阈值上的缩放因子
                    0.05F,
                    pullingBow0,
                    // 阈值为 0.65 时
                    ItemModelUtils.override(pullingBow1, 0.65F),
                    // 阈值为 0.9 时
                    ItemModelUtils.override(pullingBow2, 0.9F)
                ),
                // 为 false 时，使用基础弓模型
                bow
            ),
            // 渲染过程中使用的一些设置
            new ClientItem.Properties(
                // 为 false 时，禁用物品在切换时向上抬到正常位置的动画
                false,
                // 为 true 时，允许模型在 GUI 中渲染到其定义的槽位边界
                // （定义于 GuiItemRenderState#bounds）之外，
                // 而不是被裁剪
                false,
                // 对切换时手的高度应用的标量
                1.0F
            )
        );
    }
}
```

[ao]: https://en.wikipedia.org/wiki/Ambient_occlusion
[blockbench]: https://www.blockbench.net
[citems]: pathname:///docs/resources/client/models/items
[custommodelloader]: modelloaders.md#datagen
[datagen]: ../../index.md#data-generation
[elements]: index.md#elements
