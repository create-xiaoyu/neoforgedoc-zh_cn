# 自定义模型加载器 {#custom-model-loaders}

模型只是一个形状。它可以是一个立方体、一组立方体、一组三角形，或任何其他几何形状（或几何形状集合）。对于大多数上下文来说，模型如何定义并不重要，因为一切最终都会作为 `BakedModel` 存在于内存中。因此，NeoForge 添加了注册自定义模型加载器的能力，它可以把你想要的任何模型转换为游戏使用的 `BakedModel`。

方块模型的入口点仍然是模型 JSON 文件。不过，你可以在 JSON 根部指定 `loader` 字段，用你自己的加载器替换默认加载器。自定义模型加载器可以忽略默认加载器所需的所有字段。

## 内置模型加载器 {#builtin-model-loaders}

除了默认模型加载器之外，NeoForge 还提供了几个内置加载器，每个加载器都有不同用途。

### 复合模型 {#composite-model}

复合模型可用于在父模型中指定不同模型部分，并在子模型中只应用其中一部分。这个概念最好通过示例说明。考虑以下位于 `examplemod:example_composite_model` 的父模型：

```json5
{
    "loader": "neoforge:composite",
    // 指定模型部分。
    "children": {
        "part_1": {
            "parent": "examplemod:some_model_1"
        },
        "part_2": {
            "parent": "examplemod:some_model_2"
        }
    },
    "visibility": {
        // 默认禁用 part 2。
        "part_2": false
    }
}
```

然后，我们可以在 `examplemod:example_composite_model` 的子模型中禁用和启用单独部分：

```json5
{
    "parent": "examplemod:example_composite_model",
    // 覆盖可见性。如果某个部分缺失，会使用父模型的可见性值。
    "visibility": {
        "part_1": false,
        "part_2": true
    }
}
```

若要对该模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `CompositeModelBuilder`。

### 动态流体容器模型 {#dynamic-fluid-container-model}

动态流体容器模型也会按其最常见的用例被称为动态桶模型。它用于表示流体容器（例如桶或储罐）的物品，并希望在模型中显示其中流体的场景。只有在可用流体数量固定（例如只有熔岩和细雪）时才适合使用它；如果流体是任意的，请改用 [`BlockEntityWithoutLevelRenderer`][bewlr]。

```json5
{
    "loader": "neoforge:fluid_container",
    // 必需。必须是有效的流体 id。
    "fluid": "minecraft:water",
    // 加载器通常期望两个纹理：base 和 fluid。
    "textures": {
        // 基础容器纹理，即空桶的等价物。
        "base": "examplemod:item/custom_container",
        // 流体纹理，即桶中水的等价物。
        "fluid": "examplemod:item/custom_container_fluid"
    },
    // 可选，默认为 false。是否为气态流体将模型上下翻转。
    "flip_gas": true,
    // 可选，默认为 true。是否让 cover 作为遮罩。
    "cover_is_mask": false,
    // 可选，默认为 true。是否把流体亮度应用到物品模型。
    "apply_fluid_luminosity": false,
  }
```

动态流体容器模型经常会直接使用桶模型。可以通过指定 `neoforge:item_bucket` 父模型来做到这一点，如下所示：

```json5
{
    "loader": "neoforge:fluid_container",
    "parent": "neoforge:item/bucket",
    // 替换为你自己的流体。
    "fluid": "minecraft:water"
    // 可选属性写在这里。注意纹理由父模型处理。
}
```

若要对该模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `DynamicFluidContainerModelBuilder`。请注意，出于旧版兼容原因，该类也提供了一个用于设置 `apply_tint` 属性的方法，而该属性已不再使用。

### 元素模型 {#elements-model}

元素模型由方块模型[元素][elements]和一个可选[根变换][transform]组成。它主要用于常规模型渲染之外的用途，例如在 [BER][ber] 中使用。

```json5
{
    "loader": "neoforge:elements",
    "elements": [...],
    "transform": {...}
}
```

### 空模型 {#empty-model}

空模型完全不渲染任何内容。

```json5
{
    "loader": "neoforge:empty"
}
```

### 物品层模型 {#item-layer-model}

物品层模型是标准 `item/generated` 模型的变体，提供以下额外功能：

- 无限数量的层（而不是默认 5 层）
- 每层单独的[渲染类型][rendertype]

```json5
{
    "loader": "neoforge:item_layers",
    "textures": {
        "layer0": "...",
        "layer1": "...",
        "layer2": "...",
        "layer3": "...",
        "layer4": "...",
        "layer5": "...",
    },
    "render_types": {
        // 将渲染类型映射到层编号。例如，层 0、2 和 4 将使用 cutout。
        "minecraft:cutout": [0, 2, 4],
        "minecraft:cutout_mipped": [1, 3],
        "minecraft:translucent": [5]
    },
    // 其他默认加载器允许的内容写在这里
}
```

若要对该模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `ItemLayerModelBuilder`。

### OBJ 模型 {#obj-model}

OBJ 模型加载器允许你在游戏中使用 Wavefront `.obj` 3D 模型，从而允许模型包含任意形状（包括三角形、圆等）。`.obj` 模型必须放在 `models` 文件夹（或其子文件夹）中，并且必须提供同名 `.mtl` 文件（或手动设置），因此，例如位于 `models/block/example.obj` 的 OBJ 模型必须拥有对应的 MTL 文件 `models/block/example.mtl`。

```json5
{
    "loader": "neoforge:obj",
    // 必需。对模型文件的引用。注意它相对于命名空间根目录，而不是 model 文件夹。
    "model": "examplemod:models/example.obj",
    // 通常，.mtl 文件必须放在与 .obj 文件相同的位置，只是文件结尾不同。
    // 这会让加载器自动拾取它们。不过，如果需要，你也可以手动设置
    // .mtl 文件的位置。
    "mtl_override": "examplemod:models/example_other_name.mtl",
    // 这些纹理可以在 .mtl 文件中作为 #texture0、#particle 等引用。
    // 这通常需要手动编辑 .mtl 文件。
    "textures": {
        "texture0": "minecraft:block/cobblestone",
        "particle": "minecraft:block/stone"
    },
    // 启用或禁用模型的自动剔除。可选，默认为 true。
    "automatic_culling": false,
    // 是否为模型应用阴影。可选，默认为 true。
    "shade_quads": false,
    // 一些建模程序会假设 V=0 是底部而不是顶部。此属性会把 V 上下翻转。
    // 可选，默认为 false。
    "flip_v": true,
    // 是否启用自发光。可选，默认为 true。
    "emissive_ambient": false
}
```

若要对该模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `ObjModelBuilder`。

### 分离变换模型 {#separate-transforms-model}

分离变换模型可用于根据视角在不同模型之间切换。视角与[普通模型][model]中 `display` 块的视角相同。它的工作方式是指定一个基础模型（作为回退），然后按视角指定覆盖模型。注意，如果你愿意，这些模型中的每一个都可以是完整模型；但通常最简单的做法是通过使用某个模型的子模型来引用另一个模型，如下所示：

```json5
{
    "loader": "neoforge:separate_transforms",
    // 通常使用圆石模型。
    "base": {
        "parent": "minecraft:block/cobblestone"
    },
    // 仅在掉落时使用石头模型。
    "perspectives": {
        "ground": {
            "parent": "minecraft:block/stone"
        }
    }
}
```

若要对该模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `SeparateTransformsModelBuilder`。

## 创建自定义模型加载器 {#creating-custom-model-loaders}

要创建你自己的模型加载器，需要三个类和一个事件处理器：

- 几何加载器类
- 几何类
- 动态[已烘焙模型][bakedmodel]类
- 一个面向 `ModelEvent.RegisterGeometryLoaders` 的[客户端][sides][事件处理器][event]，用于注册几何加载器

为了说明这些类之间如何连接，我们将跟随一个模型被加载的流程：

- 在模型加载期间，一个 `loader` 属性设为你的加载器的模型 JSON 会被传给你的几何加载器。几何加载器随后读取模型 JSON，并使用模型 JSON 的属性返回一个几何对象。
- 在模型烘焙期间，几何体会被烘焙，返回一个动态已烘焙模型。
- 在模型渲染期间，动态已烘焙模型用于渲染。

下面通过一个基础类设置进一步说明。几何加载器类名为 `MyGeometryLoader`，几何类名为 `MyGeometry`，动态已烘焙模型类名为 `MyDynamicModel`：

```java
public class MyGeometryLoader implements IGeometryLoader<MyGeometry> {
    // 强烈建议几何加载器使用单例模式，因为所有模型都可以通过一个加载器加载。
    public static final MyGeometryLoader INSTANCE = new MyGeometryLoader();
    // 我们将用于注册该加载器的 id。也会在加载器 datagen 类中使用。
    public static final ResourceLocation ID = new ResourceLocation("examplemod", "my_custom_loader");
    
    // 按照单例模式，让构造器为 private。
    private MyGeometryLoader() {}
    
    @Override
    public MyGeometry read(JsonObject jsonObject, JsonDeserializationContext context) throws JsonParseException {
        // 使用给定的 JsonObject，并在需要时使用 JsonDeserializationContext，从模型 JSON 获取属性。
        // MyGeometry 构造器可以有构造参数（见下文）。
        return new MyGeometry();
    }
}

public class MyGeometry implements IUnbakedGeometry<MyGeometry> {
    // 构造器可以有任何你需要的参数，并把它们存入字段供下方使用。
    // 如果构造器有参数，MyGeometryLoader#read 中的构造器调用必须与之匹配。
    public MyGeometry() {}

    // 负责模型烘焙的方法，返回我们的动态模型。该方法中的参数包括：
    // - 几何烘焙上下文。包含许多我们会传入模型的属性，例如 light 和 ao 值。
    // - 模型烘焙器。可用于烘焙子模型。
    // - sprite getter。将 material（= 纹理变量）映射到 TextureAtlasSprite。Material 可以从上下文获取。
    //   例如，要获取模型的粒子纹理，调用 spriteGetter.apply(context.getMaterial("particle"));
    // - 模型状态。它持有来自方块状态文件的属性，例如旋转和 uvlock boolean。
    // - 物品覆盖。这是物品模型中 "overrides" 块的代码表示。
    // - 模型的资源位置。
    @Override
    public BakedModel bake(IGeometryBakingContext context, ModelBaker baker, Function<Material, TextureAtlasSprite> spriteGetter, ModelState modelState, ItemOverrides overrides, ResourceLocation modelLocation) {
        // 见下方关于参数的说明。
        return new MyDynamicModel(context.useAmbientOcclusion(), context.isGui3d(), context.useBlockLight(),
            spriteGetter.apply(context.getMaterial("particle")), overrides);
    }

    // 负责正确解析父属性的方法。如果此模型加载任何嵌套模型，或在自身上复用原版加载器（见下文），则需要它。
    @Override
    public void resolveParents(Function<ResourceLocation, UnbakedModel> modelGetter, IGeometryBakingContext context) {
        base.resolveParents(modelGetter);
    }
}

// 也可以使用 BakedModelWrapper 来返回大多数方法的默认值，让你只重写真正需要重写的内容。
public class MyDynamicModel implements IDynamicBakedModel {
    // 缺失纹理的 Material。需要时可以把它的 sprite 作为回退。
    private static final Material MISSING_TEXTURE = 
        new Material(TextureAtlas.LOCATION_BLOCKS, MissingTextureAtlasSprite.getLocation());

    // 在下方方法中使用的属性。可选；如果适用，这些方法也可以使用常量值。
    private final boolean useAmbientOcclusion;
    private final boolean isGui3d;
    private final boolean usesBlockLight;
    private final TextureAtlasSprite particle;
    private final ItemOverrides overrides;

    // 构造器除了实例化 final 字段所需参数外，不需要其他参数。
    // 你可以指定任何额外参数并存入字段，只要你认为模型工作需要它们。
    public MyDynamicModel(boolean useAmbientOcclusion, boolean isGui3d, boolean usesBlockLight, TextureAtlasSprite particle, ItemOverrides overrides) {
        this.useAmbientOcclusion = useAmbientOcclusion;
        this.isGui3d = isGui3d;
        this.usesBlockLight = usesBlockLight;
        this.particle = particle;
        this.overrides = overrides;
    }

    // 使用我们的属性。更多关于该方法效果的信息，请参阅已烘焙模型文章。
    @Override
    public boolean useAmbientOcclusion() {
        return useAmbientOcclusion;
    }

    @Override
    public boolean isGui3d() {
        return isGui3d;
    }

    @Override
    public boolean usesBlockLight() {
        return usesBlockLight;
    }

    @Override
    public TextureAtlasSprite getParticleIcon() {
        // 如果不需要粒子，例如处于物品模型上下文中，可以返回 MISSING_TEXTURE.sprite()。
        return particle;
    }

    @Override
    public ItemOverrides getOverrides() {
        // 在方块模型上下文中返回 ItemOverrides.EMPTY。
        return overrides;
    }

    // 如果你想使用自定义方块实体渲染器而不是默认渲染器，把它重写为 true。
    @Override
    public boolean isCustomRenderer() {
        return false;
    }

    // 魔法发生的地方。在这里返回要渲染的四边形列表。参数包括：
    // - 正在渲染的方块状态。如果渲染物品，可能为 null。
    // - 被剔除方向所针对的面。可能为 null，这意味着应返回无法被遮挡的四边形。
    // - 可用于随机化内容的客户端随机源。
    // - 要使用的额外数据。来源于方块实体（如果存在），或来源于 BakedModel#getModelData()。
    // - 正在请求四边形的渲染类型。
    // 注意：它可能在很短时间内被调用很多次，每个方块可达数次。
    // 这里应尽可能快，并在适用时使用缓存。
    @Override
    public List<BakedQuad> getQuads(@Nullable BlockState state, @Nullable Direction side, RandomSource rand, ModelData extraData, @Nullable RenderType renderType) {
        List<BakedQuad> quads = new ArrayList<>();
        // 按需向 quads 列表添加元素
        return quads;
    }
}
```

完成所有内容后，别忘了真正注册你的加载器，否则所有工作都会白费：

```java
@SubscribeEvent // 仅在物理客户端上的模组事件总线上
public static void registerGeometryLoaders(ModelEvent.RegisterGeometryLoaders event) {
    event.register(MyGeometryLoader.ID, MyGeometryLoader.INSTANCE);
}
```

### Datagen {#datagen}

当然，我们也可以对模型进行 [datagen]。为此，需要一个扩展 `CustomLoaderBuilder` 的类：

```java
// 这里假设是方块模型。如果你在制作自定义物品模型，
// 则使用 ItemModelBuilder 作为泛型参数。
public class MyLoaderBuilder extends CustomLoaderBuilder<BlockModelBuilder> {
    public MyLoaderBuilder(BlockModelBuilder parent, ExistingFileHelper existingFileHelper) {
        super(
            // 你的模型加载器 id。
            MyGeometryLoader.ID,
            // 我们使用的父构建器。这始终是第一个构造器参数。
            parent,
            // 我们使用的 existing file helper。这始终是第二个构造器参数。
            existingFileHelper,
            // 如果加载器不存在，是否允许把内联原版元素作为回退。
            false
        );
    }
    
    // 在这里添加字段以及这些字段的 setter。随后这些字段可以在下方使用。
    
    // 将模型序列化为 JSON。
    @Override
    public JsonObject toJson(JsonObject json) {
        // 把你的字段添加到给定 JsonObject 中。
        // 然后调用 super，它会添加 loader 属性和其他一些内容。
        return super.toJson(json);
    }
}
```

要使用该加载器构建器，请在方块（或物品）[模型 datagen][modeldatagen]期间执行以下操作：

```java
// 这里假设是 BlockStateProvider。在 ItemModelProvider 中可直接使用 getBuilder("my_cool_block")。
// customLoader() 的参数是一个 BiFunction。该 BiFunction 的参数
// 是 getBuilder() 调用的结果和 provider 的 ExistingFileHelper。
MyLoaderBuilder loaderBuilder = models().getBuilder("my_cool_block").customLoader(MyLoaderBuilder::new);
```

然后，在 `loaderBuilder` 上调用你的字段 setter。

#### 可见性 {#visibility}

`CustomLoaderBuilder` 的默认实现持有用于应用可见性的方法。你可以选择在模型加载器中使用或忽略 `visibility` 属性。目前，只有[复合模型加载器][composite]会使用该属性。

### 复用默认模型加载器 {#reusing-the-default-model-loader}

在某些上下文中，复用原版模型加载器并把你的模型逻辑构建在它之上，比直接替换它更合理。我们可以用一个小技巧做到这一点：在模型加载器中，简单移除 `loader` 属性，然后把它传回模型反序列化器，让它以为这是一个普通模型。随后我们把它传给几何体，在那里烘焙模型几何体（就像默认几何处理器会做的那样），并把它交给动态模型；接着我们就可以按需要使用该模型的四边形：

```java
public class MyGeometryLoader implements IGeometryLoader<MyGeometry> {
    public static final MyGeometryLoader INSTANCE = new MyGeometryLoader();
    public static final ResourceLocation ID = new ResourceLocation(...);
    
    private MyGeometryLoader() {}
    
    @Override
    public MyGeometry read(JsonObject jsonObject, JsonDeserializationContext context) throws JsonParseException {
        // 通过移除 loader 字段并把它传回反序列化器，诱导反序列化器认为这是一个普通模型。
        jsonObject.remove("loader");
        BlockModel base = context.deserialize(jsonObject, BlockModel.class);
        // 如果需要，其他内容写在这里
        return new MyGeometry(base);
    }
}

public class MyGeometry implements IUnbakedGeometry<MyGeometry> {
    private final BlockModel base;

    // 存储方块模型，供下方使用。
    public MyGeometry(BlockModel base) {
        this.base = base;
    }

    @Override
    public BakedModel bake(IGeometryBakingContext context, ModelBaker baker, Function<Material, TextureAtlasSprite> spriteGetter, ModelState modelState, ItemOverrides overrides, ResourceLocation modelLocation) {
        BakedModel bakedBase = new ElementsModel(base.getElements()).bake(context, baker, spriteGetter, modelState, overrides, modelLocation);
        return new MyDynamicModel(bakedBase, /* 其他参数写在这里 */);
    }

    @Override
    public void resolveParents(Function<ResourceLocation, UnbakedModel> modelGetter, IGeometryBakingContext context) {
        base.resolveParents(modelGetter);
    }
}

public class MyDynamicModel implements IDynamicBakedModel {
    private final BakedModel base;
    // 其他字段写在这里

    public MyDynamicModel(BakedModel base, /* 其他参数写在这里 */) {
        this.base = base;
        // 在这里设置其他字段
    }

    // 其他重写方法写在这里

    @Override
    public List<BakedQuad> getQuads(@Nullable BlockState state, @Nullable Direction side, RandomSource rand, ModelData extraData, @Nullable RenderType renderType) {
        List<BakedQuad> quads = new ArrayList<>();
        // 添加基础模型的四边形。也可以按你的需要在这里用其他方式处理这些四边形。
        quads.add(base.getQuads(state, side, rand, extraData, renderType));
        // 按需向 quads 列表添加其他元素
        return quads;
    }
    
    // 也把基础模型的变换应用到我们的模型上。
    @Override
    public BakedModel applyTransform(ItemDisplayContext transformType, PoseStack poseStack, boolean applyLeftHandTransform) {
        return base.applyTransform(transformType, poseStack, applyLeftHandTransform);
    }
}
```

[bakedmodel]: bakedmodel.md
[ber]: ../../../blockentities/ber.md
[bewlr]: ../../../items/bewlr.md
[composite]: #composite-model
[datagen]: ../../index.md#data-generation
[elements]: index.md#elements
[event]: ../../../concepts/events.md#registering-an-event-handler
[model]: index.md#specification
[modeldatagen]: datagen.md
[rendertype]: index.md#render-types
[sides]: ../../../concepts/sides.md
[transform]: index.md#root-transforms
