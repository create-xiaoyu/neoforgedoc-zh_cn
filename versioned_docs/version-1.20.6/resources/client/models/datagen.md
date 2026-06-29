# 模型数据生成 {#model-datagen}

与大多数 JSON 数据一样，方块和物品模型也可以被[数据生成][datagen]。由于物品模型和方块模型之间有一些共通内容，它们的数据生成代码也有一些共通之处。

## 模型数据生成类 {#model-datagen-classes}

### `ModelBuilder`

每个模型一开始都是某种 `ModelBuilder`，通常是 `BlockModelBuilder` 或 `ItemModelBuilder`，具体取决于你要生成什么。它包含模型的所有属性：父模型、纹理、元素、变换、加载器等。每个属性都可以通过方法设置：

| 方法 | 效果 |
|------|------|
| `#texture(String key, ResourceLocation texture)` | 添加一个具有给定键和给定纹理位置的纹理变量。有一个第二个参数为 `String` 的重载。 |
| `#renderType(ResourceLocation renderType)` | 设置渲染类型。有一个参数为 `String` 的重载。有效值列表见 `RenderType` 类。 |
| `#ao(boolean ao)` | 设置是否使用[环境光遮蔽][ao]。 |
| `#guiLight(GuiLight light)` | 设置 GUI 光照。可以是 `GuiLight.FRONT` 或 `GuiLight.SIDE`。 |
| `#element()` | 添加一个新的 `ElementBuilder`（等价于向模型添加一个新[元素][elements]）。返回该 `ElementBuilder` 以供进一步修改。 |
| `#transforms()` | 返回 builder 的 `TransformVecBuilder`，用于设置模型的 `display`。 |
| `#customLoader(BiFunction customLoaderFactory)` | 使用给定 factory，让该模型使用[自定义加载器][custommodelloader]，从而使用自定义加载器 builder。这会改变 builder 类型，因此根据加载器实现不同，可能会使用不同方法。NeoForge 开箱提供了一些自定义加载器，更多信息（包括数据生成）见链接文章。 |

:::tip
虽然可以通过数据生成创建精细复杂的模型，但更推荐使用 [Blockbench][blockbench] 等建模软件创建更复杂的模型，然后直接使用导出的模型，或将其作为其他模型的父模型。
:::

### `ModelProvider`

方块和物品模型数据生成都使用 `ModelProvider` 的子类，分别名为 `BlockModelProvider` 和 `ItemModelProvider`。物品模型数据生成直接扩展 `ItemModelProvider`，而方块模型数据生成使用 `BlockStateProvider` 基类；该类内部有一个 `BlockModelProvider`，可通过 `BlockStateProvider#models()` 访问。此外，`BlockStateProvider` 也有自己的内部 `ItemModelProvider`，可通过 `BlockStateProvider#itemModels()` 访问。`ModelProvider` 最重要的部分是 `getBuilder(String path)` 方法，它会在给定位置返回一个 `BlockModelBuilder`（或 `ItemModelBuilder`）。

不过，`ModelProvider` 也包含各种辅助方法。最重要的辅助方法大概是 `withExistingParent(String name, ResourceLocation parent)`，它会返回一个新 builder（通过 `getBuilder(name)`），并将给定 `ResourceLocation` 设置为模型父级。另外两个非常常用的 helper 是 `mcLoc(String name)` 和 `modLoc(String name)`：前者返回命名空间为 `minecraft`、路径为给定名称的 `ResourceLocation`；后者做同样的事，但使用 provider 的模组 ID（通常就是你的模组 ID）而不是 `minecraft`。此外，它还提供各种辅助方法，它们是对常见内容（如台阶、楼梯、栅栏、门等）调用 `#withExistingParent` 的快捷方式。

### `ModelFile`

最后一个重要类是 `ModelFile`。`ModelFile` 是磁盘上模型 JSON 的代码内表示。`ModelFile` 是抽象类，有两个内部子类：`ExistingModelFile` 和 `UncheckedModelFile`。`ExistingModelFile` 的存在性会用 `ExistingFileHelper` 验证，而 `UncheckedModelFile` 会在不进一步检查的情况下被假定存在。此外，`ModelBuilder` 本身也被视为一个 `ModelFile`。

## 方块模型数据生成 {#block-model-datagen}

现在，为了实际生成方块状态和方块模型文件，需要扩展 `BlockStateProvider` 并重写 `registerStatesAndModels()` 方法。请注意，方块模型始终会放在 `models/block` 子文件夹中，但引用是相对于 `models` 的（即它们必须始终以 `block/` 为前缀）。在大多数情况下，从许多预定义辅助方法中选择一个会比较合理：

```java
public class MyBlockStateProvider extends BlockStateProvider {
    // 参数值由 GatherDataEvent 提供。
    public MyBlockStateProvider(PackOutput output, ExistingFileHelper existingFileHelper) {
        // 将 "examplemod" 替换为你自己的模组 ID。
        super(output, "examplemod", existingFileHelper);
    }
    
    @Override
    protected void registerStatesAndModels() {
        // 占位符，其用法应替换为真实值。如何使用 model builder 见上文，
        // model builder 提供的 helper 见下文。
        ModelFile exampleModel = models().withExistingParent("example_model", this.mcLoc("block/cobblestone"));
        Block block = MyBlocksClass.EXAMPLE_BLOCK.get();
        ResourceLocation exampleTexture = modLoc("block/example_texture");
        ResourceLocation bottomTexture = modLoc("block/example_texture_bottom");
        ResourceLocation topTexture = modLoc("block/example_texture_top");
        ResourceLocation sideTexture = modLoc("block/example_texture_front");
        ResourceLocation frontTexture = modLoc("block/example_texture_front");

        // 创建一个每一面使用同一纹理的简单方块模型。
        // 纹理必须位于 assets/<namespace>/textures/block/<path>.png，
        // 其中 <namespace> 和 <path> 分别是方块注册名的命名空间和路径。
        // 用于大多数（完整）方块，例如木板、圆石或砖块。
        simpleBlock(block);
        // 接受要使用的 model file 的重载。
        simpleBlock(block, exampleModel);
        // 接受一个或多个（可变参数）ConfiguredModel 对象的重载。
        // 关于 ConfiguredModel 的更多信息见下文。
        simpleBlock(block, ConfiguredModel.builder().build());
        // 添加一个与方块同名的物品模型文件，并将给定 model file 作为父级，用于方块物品。
        simpleBlockItem(block, exampleModel);
        // 调用 #simpleBlock()（model file 重载）和 #simpleBlockItem 的快捷方式。
        simpleBlockWithItem(block, exampleModel);
        
        // 添加原木方块模型。需要两张纹理：
        // assets/<namespace>/textures/block/<path>.png 和
        // assets/<namespace>/textures/block/<path>_top.png，分别引用侧面和顶部纹理。
        // 注意这里的 block 输入被限制为 RotatedPillarBlock，也就是原版原木使用的类。
        logBlock(block);
        // 类似 #logBlock，但纹理名为 <path>_side.png 和 <path>_end.png，
        // 而不是 <path>.png 和 <path>_top.png。用于石英柱和类似方块。
        // 有一个重载允许你指定不同的纹理基名，然后按需追加 _side 和 _end；
        // 还有一个重载允许你为侧面和端面纹理指定两个资源位置，
        // 以及一个重载允许指定侧面和端面的 model file。
        axisBlock(block);
        // #logBlock 和 #axisBlock 的变体，还允许指定渲染类型。
        // 渲染类型有字符串和资源位置两种变体，
        // 并与 #logBlock 和 #axisBlock 的所有变体形成各种组合。
        logBlockWithRenderType(block, "minecraft:cutout");
        axisBlockWithRenderType(block, mcLoc("cutout_mipped"));
        
        // 指定一个可水平旋转的方块模型，包含侧面纹理、正面纹理和顶部纹理。
        // 底部也会使用侧面纹理。如果你不需要正面或顶部纹理，
        // 可以直接传入两次侧面纹理。例如熔炉和类似方块会使用它。
        horizontalBlock(block, sideTexture, frontTexture, topTexture);
        // 指定一个可水平旋转的方块模型，使用会按需旋转的 model file。
        // 有一个重载不接受 model file，而是接受 Function<BlockState, ModelFile>，
        // 从而允许不同旋转使用不同模型。例如切石机会使用它。
        horizontalBlock(block, exampleModel);
        // 指定一个附着在某个面的可水平旋转方块模型，例如按钮或拉杆。
        // 会处理方块被放在地面和天花板上的情况，并相应旋转。
        // 与 #horizontalBlock 类似，有一个接受 Function<BlockState, ModelFile> 的重载。
        horizontalFaceBlock(block, exampleModel);
        // 类似 #horizontalBlock，但用于可向所有方向旋转（包括上下）的方块。
        // 同样有一个接受 Function<BlockState, ModelFile> 的重载。
        directionalBlock(block, exampleModel);
    }
}
```

此外，`BlockStateProvider` 中还存在以下常见方块模型的 helper：

- 楼梯
- 台阶
- 按钮
- 压力板
- 告示牌
- 栅栏
- 栅栏门
- 墙
- 玻璃板
- 门
- 活板门

在某些情况下，方块状态不需要特殊处理，但模型需要。对于这种情况，可通过 `BlockStateProvider#models()` 访问的 `BlockModelProvider` 提供了一些额外 helper，它们都接受名称作为第一个参数，并且大多数都以某种方式与完整立方体相关。它们通常会作为 model file 参数用于例如 `simpleBlock`。这些 helper 包括对 `BlockStateProvider` 中 helper 的支持方法，以及：

- `withExistingParent`：前文已经提到过，此方法会返回一个以给定父级为父模型的新 model builder。父级必须已经存在，或在该模型之前被创建。
- `getExistingFile`：在 model provider 的 `ExistingFileHelper` 中执行查找；如果存在则返回对应 `ModelFile`，否则抛出 `IllegalStateException`。
- `singleTexture`：接受一个父级和一个单独纹理位置，返回一个拥有给定父级、并将纹理变量 `texture` 设置为给定纹理位置的模型。
- `sideBottomTop`：接受一个父级和三个纹理位置，返回一个拥有给定父级、并将侧面、底部和顶部纹理设置为这三个纹理位置的模型。
- `cube`：接受六个面的六个纹理资源位置，返回一个将六面设置为这六张纹理的完整立方体模型。
- `cubeAll`：接受一个纹理位置，返回一个将给定纹理应用到全部六个面的完整立方体模型。可以说它是 `singleTexture` 和 `cube` 的混合。
- `cubeTop`：接受两个纹理位置，返回一个完整立方体模型，其中第一张纹理应用到侧面和底部，第二张纹理应用到顶部。
- `cubeBottomTop`：接受三个纹理位置，返回一个将侧面、底部和顶部纹理设置为这三个纹理位置的完整立方体模型。可以说它是 `cube` 和 `sideBottomTop` 的混合。
- `cubeColumn` 和 `cubeColumnHorizontal`：接受两个纹理位置，返回一个“竖立”或“横放”的柱状立方体模型，其中侧面和端面纹理设置为这两个纹理位置。由 `BlockStateProvider#logBlock`、`BlockStateProvider#axisBlock` 及其变体使用。
- `orientable`：接受三个纹理位置，返回一个带“正面”纹理的立方体。这三个纹理位置分别是侧面、正面和顶部纹理。
- `orientableVertical`：`orientable` 的变体，省略顶部参数，改为同样使用侧面参数。
- `orientableWithBottom`：`orientable` 的变体，在正面和顶部参数之间额外有第四个底部纹理参数。
- `crop`：接受一个纹理位置，返回一个使用给定纹理的作物式模型，用于四种原版作物。
- `cross`：接受一个纹理位置，返回一个使用给定纹理的十字模型，用于花、树苗和许多其他植被方块。
- `torch`：接受一个纹理位置，返回一个使用给定纹理的火把模型。
- `wall_torch`：接受一个纹理位置，返回一个使用给定纹理的墙上火把模型（墙上火把与立式火把是不同方块）。
- `carpet`：接受一个纹理位置，返回一个使用给定纹理的地毯模型。

最后，不要忘记把你的方块状态 provider 注册到事件：

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    DataGenerator generator = event.getGenerator();
    PackOutput output = generator.getPackOutput();
    ExistingFileHelper existingFileHelper = event.getExistingFileHelper();

    // 这里还有其他 provider
    generator.addProvider(
        event.includeClient(),
        new MyBlockStateProvider(output, existingFileHelper)
    );
}
```

### `ConfiguredModel.Builder`

如果默认 helper 不能满足你的需求，也可以直接使用 `ConfiguredModel.Builder` 构建模型对象，然后在 `VariantBlockStateBuilder` 中使用它们来构建 `variants` 方块状态文件，或在 `MultiPartBlockStateBuilder` 中使用它们来构建 `multipart` 方块状态文件：

```java
// 创建 ConfiguredModel.Builder。或者，你也可以在适用场景中使用下面演示的方式之一
//（VariantBlockStateBuilder.PartialBlockstate#modelForState 或 MultiPartBlockStateBuilder#part）。
ConfiguredModel.Builder<?> builder = ConfiguredModel.builder()
// 使用 model file。如前所述，可以是 ExistingModelFile、UncheckedModelFile，
// 或某种 ModelBuilder。如何使用 ModelBuilder 见上文。
        .modelFile(models().withExistingParent("example_model", this.mcLoc("block/cobblestone")))
        // 设置围绕 x 和 y 轴的旋转。
        .rotationX(90)
        .rotationY(180)
        // 设置 uvlock。
        .uvlock(true)
        // 设置权重。
        .weight(5);
// 构建 configured model。返回类型是数组，
// 以适配同一方块状态中可能存在多个模型的情况。
ConfiguredModel[] model = builder.build();

// 获取 variant 方块状态 builder。
VariantBlockStateBuilder variantBuilder = getVariantBuilder(MyBlocksClass.EXAMPLE_BLOCK.get());
// 创建 partial state 并在其上设置属性。
VariantBlockStateBuilder.PartialBlockstate partialState = variantBuilder.partialState();
// 为 partial blockstate 添加一个或多个模型。模型是可变参数。
variantBuilder.addModels(partialState,
    // 至少指定一个 ConfiguredModel.Builder，如上所示。通过 #modelForState() 创建。
    partialState.modelForState()
        .modelFile(models().withExistingParent("example_variant_model", this.mcLoc("block/cobblestone")))
        .uvlock(true)
);
// 或者，forAllStates(Function<BlockState, ConfiguredModel[]>) 会为每个状态创建一个模型。
// 传入的函数会对每个可能状态调用一次。
variantBuilder.forAllStates(state -> {
    // 根据状态属性返回 ConfiguredModel。
    // 例如，以下代码会根据方块的水平旋转来旋转模型。
    return ConfiguredModel.builder()
        .modelFile(models().withExistingParent("example_variant_model", this.mcLoc("block/cobblestone")))
        .rotationY((int) state.getValue(BlockStateProperties.HORIZONTAL_FACING).toYRot())
        .build();
});

// 获取 multipart 方块状态 builder。
MultiPartBlockStateBuilder multipartBuilder = getMultipartBuilder(MyBlocksClass.EXAMPLE_BLOCK.get());
// 添加一个新 part。以 .part() 开始，以 .end() 结束。
multipartBuilder.part()
    // 第一步：构建模型。multipartBuilder.part() 返回 ConfiguredModel.Builder，
    // 意味着上文看到的所有方法也都可在这里使用。
    .modelFile(models().withExistingParent("example_multipart_model", this.mcLoc("block/cobblestone")))
    // 调用 .addModel()。现在模型已构建，可以进入第二步：添加 part 数据。
    .addModel()
    // 为该 part 添加条件。需要一个属性，
    // 以及至少一个属性值；属性值是可变参数。
    .condition(BlockStateProperties.FACING, Direction.NORTH, Direction.SOUTH)
    // 将 multipart 条件设置为 OR，而不是默认的 AND。
    .useOr()
    // 创建一个嵌套条件组。
    .nestedGroup()
    // 向嵌套组添加条件。
    .condition(BlockStateProperties.FACING, Direction.NORTH)
    // 只将这个条件组设置为 OR，而不是 AND。
    .useOr()
    // 再创建一个嵌套条件组。嵌套组数量没有限制。
    .nestedGroup()
    // 结束嵌套条件组，返回拥有它的 part builder 或条件组层级。
    // 这里调用两次，因为我们当前有两个嵌套组。
    .endNestedGroup()
    .endNestedGroup()
    // 结束 part builder，并把生成的 part 添加到 multipart builder。
    .end();
```

## 物品模型数据生成 {#item-model-datagen}

生成物品模型要简单得多，主要原因是我们直接在 `ItemModelProvider` 上操作，而不是像 `BlockStateProvider` 那样使用中间类；这当然是因为物品模型没有等价的方块状态文件，而是直接使用。

类似上文，我们创建一个类并让它扩展基础 provider，在这里就是 `ItemModelProvider`。由于我们直接位于 `ModelProvider` 子类中，所有 `models()` 调用都会变成 `this`（或被省略）。

```java
public class MyItemModelProvider extends ItemModelProvider {
    public MyItemModelProvider(PackOutput output, ExistingFileHelper existingFileHelper) {
        super(output, "examplemod", existingFileHelper);
    }
    
    // 假设 EXAMPLE_BLOCK_ITEM 和 EXAMPLE_ITEM 都是 DeferredItems
    @Override
    protected void registerModels() {
        // 方块物品通常使用其对应方块模型作为父级。
        withExistingParent(MyItemsClass.EXAMPLE_BLOCK_ITEM.getId().toString(), modLoc("block/example_block"));
        // 物品通常使用一个简单父级和一张纹理。最常见的父级是 item/generated 和 item/handheld。
        // 在此示例中，物品纹理会位于 assets/examplemod/textures/item/example_item.png。
        // 如果你想要更复杂的模型，可以使用 getBuilder()，然后像处理方块模型那样继续操作。
        withExistingParent(MyItemsClass.EXAMPLE_ITEM.getId().toString(), mcLoc("item/generated")).texture("layer0", "item/example_item");
        // 上面这一行非常常见，因此有一个快捷方式。请注意，物品注册名和
        // 相对于 textures/item 的纹理路径必须匹配。
        basicItem(MyItemsClass.EXAMPLE_ITEM.get());
    }
}
```

和所有数据 provider 一样，不要忘记把你的 provider 注册到事件：

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    DataGenerator generator = event.getGenerator();
    PackOutput output = generator.getPackOutput();
    ExistingFileHelper existingFileHelper = event.getExistingFileHelper();

    // 这里还有其他 provider
    generator.addProvider(
        event.includeClient(),
        new MyItemModelProvider(output, existingFileHelper)
    );
}
```

[ao]: https://en.wikipedia.org/wiki/Ambient_occlusion
[blockbench]: https://www.blockbench.net
[custommodelloader]: modelloaders.md#datagen
[datagen]: ../../index.md#data-generation
[elements]: index.md#elements
