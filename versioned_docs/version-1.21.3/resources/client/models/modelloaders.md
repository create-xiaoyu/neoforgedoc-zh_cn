# 自定义模型加载器

模型只是一个形状。它可以是一个立方体、一组立方体、一组三角形，或任何其他几何形状（或几何形状集合）。对于大多数上下文来说，模型如何定义并不重要，因为一切最终都会被烘焙为 `QuadCollection`。因此，NeoForge 添加了注册自定义模型加载器的能力，它可以把你想要的任何模型转换为游戏使用的已烘焙格式。

## 模型加载器 {#model-loaders}

方块模型的入口点仍然是模型 JSON 文件。不过，你可以在 JSON 根部指定 `loader` 字段，用你自己的加载器替换默认加载器。自定义模型加载器可以忽略默认加载器所需的所有字段。

除了默认模型加载器之外，NeoForge 还提供了几个内置加载器，每个加载器都有不同用途。

### 复合模型 {#composite-model}

复合模型可用于在父模型中指定不同模型部分，并在子模型中只应用其中一部分。这个概念最好通过示例说明。考虑以下位于 `examplemod:example_composite_model` 的父模型：

```json5
{
    "loader": "neoforge:composite",
    // 指定模型部分。
    "children": {
        // 它们可以是对另一个模型的引用，也可以是模型本身。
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

:::warning
复合模型加载器不应用于[客户端物品][citems]所使用的模型。它们应改用定义本身提供的[复合模型][itemcomposite]。
:::

### 空模型

空模型完全不渲染任何内容。

```json5
{
    "loader": "neoforge:empty"
}
```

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
    // 是否为模型添加阴影。可选，默认为 true。
    "shade_quads": false,
    // 某些建模程序会假设 V=0 是底部而不是顶部。此属性会把 V 上下翻转。
    // 可选，默认为 false。
    "flip_v": true,
    // 是否启用 emissivity。可选，默认为 true。
    "emissive_ambient": false
}
```

若要对该模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `ObjModelBuilder`。

### 创建自定义模型加载器

若要创建你自己的模型加载器，需要四个类，外加一个事件处理器：

- 一个 `UnbakedModelLoader` 类
- 一个 `UnbakedGeometry` 类，通常是 `ExtendedUnbakedGeometry` 实例
- 一个 `UnbakedModel` 类，通常是 `AbstractUnbakedModel` 实例
- 一个用于保存已烘焙 quad 的 `QuadCollection` 类，通常就是该类本身
- 一个用于 `ModelEvent.RegisterLoaders` 的[客户端侧][sides][事件处理器][event]，负责注册未烘焙模型加载器
- 可选：一个用于 `AddClientReloadListenersEvent` 的[客户端侧][sides][事件处理器][event]，用于会缓存所加载数据的模型加载器

为了说明这些类如何连接，我们跟随一个模型被加载的过程：

- 在模型加载期间，带有 `loader` 属性并设为你的加载器的模型 JSON 会传给你的未烘焙模型加载器。加载器随后读取模型 JSON，并使用模型 JSON 的属性以及带有模型未烘焙 quad 的 `UnbakedGeometry` 返回一个 `UnbakedModel` 对象。
- 在模型烘焙期间，会调用 `UnbakedGeometry#bake`，返回一个 `QuadCollection`。
- 在模型渲染期间，`QuadCollection` 以及[客户端物品][citems]或[方块状态定义][blockstatedefinition]所需的任何其他信息会用于渲染。

:::note
如果你正在为物品或方块状态所用的模型创建自定义模型加载器，根据用例，创建新的 `ItemModel` 或 `BlockStateModel` 可能更合适。例如，使用或生成 `QuadCollection` 的模型作为 `ItemModel` 或 `BlockStateModel` 会更合理，而解析不同数据格式（如 `.obj`）的模型则应使用新的模型加载器。
:::

我们通过一个基础类设置进一步说明。加载器类命名为 `MyUnbakedModelLoader`，未烘焙类命名为 `MyUnbakedModel`，未烘焙几何体命名为 `MyUnbakedGeometry`。我们还假设模型加载器需要某种缓存：

```java
// 这是用于把模型加载为未烘焙格式的类
public class MyUnbakedModelLoader implements UnbakedModelLoader<MyUnbakedModel>, ResourceManagerReloadListener {
    // 强烈建议未烘焙模型加载器使用单例模式，因为所有模型都可以通过一个加载器加载。
    public static final MyUnbakedModelLoader INSTANCE = new MyUnbakedModelLoader();
    // 我们用于注册此加载器的 id。也用于加载器 datagen 类。
    public static final Identifier ID = Identifier.fromNamespaceAndPath("examplemod", "my_custom_loader");

    // 按照单例模式，让构造函数私有。
    private MyUnbakedModelLoader() {}

    @Override
    public void onResourceManagerReload(ResourceManager resourceManager) {
        // 处理任何缓存清理逻辑
    }

    @Override
    public MyUnbakedModel read(JsonObject obj, JsonDeserializationContext context) throws JsonParseException {
        // 使用给定 JsonObject，以及需要时使用 JsonDeserializationContext，
        // 从模型 JSON 获取属性。MyUnbakedModel 构造函数可以有构造参数（见下文）。

        // 读取用于创建 quad 的数据
        MyUnbakedGeometry geometry;

        // 对于原版和 NeoForge 提供的基础参数，可以使用 StandardModelParameters
        StandardModelParameters params = StandardModelParameters.parse(obj, context);

        return new MyUnbakedModel(params, geometry);
    }
}

// 保存要渲染的未烘焙 quad
// 存储在未烘焙模型中的其他信息应传给 context map
public class MyUnbakedGeometry implements ExtendedUnbakedGeometry {

    public MyUnbakedGeometry(...) {
        // 存储要烘焙的未烘焙 quad
    }

    // 负责模型烘焙的方法，返回 quad collection。此方法的参数为：
    // - 纹理名称到其关联材质的映射。
    // - 模型 baker。可用于获取要烘焙的子模型，以及从纹理槽获取 sprite。
    // - 模型状态。它保存来自方块状态文件的变换，通常来自旋转和 uvlock。
    // - 模型名称。
    // - 由 NeoForge 和你的未烘焙模型提供的设置 ContextMap。所有可用属性见 'NeoForgeModelProperties' 类。
    @Override
    public QuadCollection bake(TextureSlots textureSlots, ModelBaker baker, ModelState state, ModelDebugName debugName, ContextMap additionalProperties) {
        // 用于创建 collection 的 builder
        var builder = new QuadCollection.Builder();
        // 构建用于烘焙的 quad
        builder.addUnculledFace(...); // 或 addCulledFace(Direction, BakedQuad)
        // 创建 quad collection
        return builder.build();
    }
}

// 未烘焙模型包含从 JSON 读取的所有信息。
// 它提供基础设置和几何体。
// 使用 AbstractUnbakedModel 会设置 Vanilla 和 NeoForge 的属性方法
public class MyUnbakedModel extends AbstractUnbakedModel {

    private final MyUnbakedGeometry geometry;

    public MyUnbakedModel(StandardModelParameters params, MyUnbakedGeometry geometry) {
        super(params);
        this.geometry = geometry;
    }

    @Override
    public UnbakedGeometry geometry() {
        // 用于构造已烘焙 quad 的几何体
        return this.geometry;
    }

    @Override
    public void fillAdditionalProperties(ContextMap.Builder propertiesBuilder) {
        super.fillAdditionalProperties(propertiesBuilder);
        // 在下方通过调用 withParameter(ContextKey<T>, T) 添加额外属性
        // 随后可在提供给 UnbakedGeometry#bake 的 ContextMap 中访问它们
    }
}
```

完成所有工作后，不要忘记实际注册你的加载器：

```java
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerLoaders(ModelEvent.RegisterLoaders event) {
    event.register(MyUnbakedModelLoader.ID, MyUnbakedModelLoader.INSTANCE);
}

// 如果你在模型加载器中缓存数据：
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void addClientResourceListeners(AddClientReloadListenersEvent event) {
    // 使用我们的 id 注册监听器
    event.addListener(MyUnbakedModelLoader.ID, MyUnbakedModelLoader.INSTANCE);
    // 为我们的模型加载器添加依赖，使其在模型加载前运行
    // 允许在填充新数据前清空缓存
    event.addDependency(MyUnbakedModelLoader.ID, VanillaClientListeners.MODELS);
}
```

<a id="datagen"></a>

#### 模型加载器数据生成 {#model-loader-datagen}

当然，我们也可以对模型进行 [datagen][datagen]。为此，需要一个扩展 `CustomLoaderBuilder` 的类：

```java
public class MyLoaderBuilder extends CustomLoaderBuilder {
    public MyLoaderBuilder() {
        super(
            // 你的模型加载器 id。
            MyUnbakedModelLoader.ID,
            // 如果加载器不存在，是否允许内联原版元素作为 fallback。
            false
        );
    }

    // 在这里添加字段以及字段的 setter。之后这些字段可以在下方使用。

    @Override
    protected CustomLoaderBuilder copyInternal() {
        // 创建你的加载器 builder 的新实例，并把此 builder 的属性
        // 复制到新实例。
        MyLoaderBuilder builder = new MyLoaderBuilder();
        // builder.<field> = this.<field>;
        return builder;
    }

    // 把模型序列化为 JSON。
    @Override
    public JsonObject toJson(JsonObject json) {
        // 把你的字段添加到给定 JsonObject。
        // 然后调用 super，它会添加 loader 属性和一些其他内容。
        return super.toJson(json);
    }
}
```

若要使用此加载器 builder，请在方块（或物品）[模型 datagen][modeldatagen]期间执行以下操作：

```java
// 这里假设扩展了 ModelProvider，并且有一个 DeferredBlock<Block> EXAMPLE_BLOCK。
// customLoader() 的参数是用于构造 builder 的 Supplier，以及用于设置关联属性的 Consumer。
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    blockModels.createTrivialBlock(
        // 要为其生成模型的方块
        EXAMPLE_BLOCK.get(),
        TexturedModel.createDefault(
            // 用于获取纹理的映射
            block -> new TextureMapping().put(
                TextureSlot.ALL, TextureMapping.getBlockTexture(block)
            ),
            // 用于创建 JSON 的模型模板 builder
            ExtendedModelTemplateBuilder.builder()
                // 假设我们正在使用自定义模型加载器
                .customLoader(MyLoaderBuilder::new, loader -> {
                    // 在这里设置任何必需字段
                })
                // 模型所需纹理
                .requiredTextureSlot(TextureSlot.ALL)
                // 完成后调用 build
                .build()
        )
    );
}
```

#### 可见性

`CustomLoaderBuilder` 的默认实现包含用于应用可见性的方法。你可以选择在模型加载器中使用或忽略 `visibility` 属性。目前只有[复合模型加载器][composite]和 [OBJ 加载器][obj]使用此属性。

## 方块状态模型加载器 {#block-state-model-loaders}

由于方块状态模型被视为独立于模型 JSON 文件，也存在自定义 NeoForge 加载器，它们通过在 variant 或 multipart 中指定 `type` 处理。自定义方块状态模型加载器可以忽略加载器所需的所有字段。

### 复合方块状态模型

复合方块状态模型可用于把多个 `BlockStateModel` 一起渲染。

```json5
{
    "variants": {
        "": {
            "type": "neoforge:composite",
            // 指定模型部分。
            "models": [
                // 这些必须是内联方块状态模型
                {
                    "variants": {
                        // ...
                    }
                },
                {
                    "multipart": [
                        // ...
                    ]
                }
                // ...
            ]
        }
    }
}
```

若要对该方块状态模型进行 [datagen][modeldatagen]，请使用自定义加载器类 `CompositeBlockStateModelBuilder`。

### 复用默认模型加载器

在某些上下文中，复用原版模型加载器并在其基础上构建你的模型逻辑，比直接替换它更合理。我们可以用一个漂亮的小技巧做到这一点：在模型加载器中，我们只需移除 `loader` 属性并把它送回模型反序列化器，让反序列化器以为它现在是一个普通未烘焙模型。然后，我们可以在烘焙过程前修改模型或其几何体，并按自己想要的方式处理。

```java
public class MyUnbakedModelLoader implements UnbakedModelLoader<MyUnbakedModel> {
    public static final MyUnbakedModelLoader INSTANCE = new MyUnbakedModelLoader();
    public static final Identifier ID = Identifier.fromNamespaceAndPath("examplemod", "my_custom_loader");

    private MyUnbakedModelLoader() {}

    @Override
    public MyUnbakedModel read(JsonObject jsonObject, JsonDeserializationContext context) throws JsonParseException {
        // 通过移除 loader 字段，让反序列化器以为这是普通模型
        // 然后把它传给反序列化器。
        jsonObject.remove("loader");
        UnbakedModel model = context.deserialize(jsonObject, UnbakedModel.class);
        return new MyUnbakedModel(model, /* 这里放其他参数 */);
    }
}

// 我们扩展 delegate 类，因为它会存储被包装的模型
public class MyUnbakedModel extends DelegateUnbakedModel {

    // 存储模型以供下方使用
    public MyUnbakedModel(UnbakedModel model, /* 这里放其他参数 */) {
       super(model);
    }
}
```

### 创建自定义方块状态模型加载器

若要创建你自己的方块状态模型加载器，需要五个类，外加一个事件处理器：

- 一个用于加载方块状态模型的 `CustomUnbakedBlockStateModel` 类
- 一个用于烘焙模型的 `BlockStateModel` 类，通常是 `DynamicBlockStateModel` 实例
- 一个用于加载模型 JSON 的 `BlockStateModelPart.Unbaked`
- 一个用于把任何变换应用到给定面或模型的 `ModelState`
- 一个用于保存 quad、环境光遮蔽和粒子纹理的 `BlockStateModelPart`，通常是 `SimpleModelWrapper`
- 一个用于 `RegisterBlockStateModels` 的[客户端侧][sides][事件处理器][event]，负责注册未烘焙方块状态模型加载器的 codec

为了说明这些类如何连接，我们跟随一个方块状态模型被加载的过程：

- 在定义加载期间，variant、multipart 或[自定义定义][customdefinition]中带有 `type` 属性并设为你的加载器的方块状态模型，会被解码为你的 `CustomUnbakedBlockStateModel`。
- 在模型烘焙期间，会调用 `CustomUnbakedBlockStateModel#bake`，返回一个包含某个 `BlockStateModelPart` 列表的 `BlockStateModel`。
- 在模型渲染期间，`BlockStateModel#collectParts` 会收集要渲染的 `BlockStateModelPart` 列表。

我们通过一个基础类设置进一步说明。已烘焙模型命名为 `MyBlockStateModel`，未烘焙类是内部 record `MyBlockStateModel.Unbaked`，模型部分命名为 `MyBlockStateModelPart`，未烘焙部分类是内部 record `MyBlockStateModelPart.Unbaked`，`ModelState` 命名为 `MyModelState`：

```java
// 用于应用必要变换的模型状态
// 如果你使用中间对象保存模型状态，它必须能转换为 ModelState
public class MyModelState implements ModelState {

    // 用于未烘焙方块模型部分
    public static final Codec<MyModelState> CODEC = Codec.unit(new MyModelState());

    public MyModelState() {}

    @Override
    public Transformation transformation() {
        // 返回要应用到烘焙顶点上的模型旋转
        return Transformation.identity();
    }

    @Override
    public Matrix4fc faceTransformation(Direction direction) {
        // 返回在变换后应用到模型给定面上的矩阵
        // 当前在原版中未使用
        return NO_TRANSFORM;
    }

    @Override
    public Matrix4fc inverseFaceTransformation(Direction direction) {
        // 返回应用到模型给定面上的 faceTransformation 的逆
        // 这会传给 FaceBakery
        return NO_TRANSFORM;
    }
}

// 表示已烘焙模型的模型部分
// useAmbientOcclusion 和 particleMaterial 作为 record 的一部分实现
public record MyBlockStateModelPart(QuadCollection quads, boolean useAmbientOcclusion, Material.Baked particleMaterial) implements BlockStateModelPart {

    // 获取要渲染的已烘焙 quad
    @Override
    List<BakedQuad> getQuads(@Nullable Direction direction) {
        return this.quads.getQuads(direction);
    }

    // 支持 quad 的材质标记。
    @Override
    public int materialFlags() {
        return this.quads.materialFlags();
    }

    // 从方块状态 json 读取的未烘焙模型
    public record Unbaked(Identifier modelLocation, MyModelState modelState) implements BlockStateModelPart.Unbaked {

        // 用于未烘焙方块状态模型
        public static final MapCodec<MyBlockStateModelPart.Unbaked> CODEC = RecordCodecBuilder.mapCodec(
            instance -> instance.group(
                Identifier.CODEC.fieldOf("model").forGetter(MyBlockStateModelPart.Unbaked::modelLocation),
                MyModelState.CODEC.fieldOf("state").forGetter(MyBlockStateModelPart.Unbaked::modelState)
            ).apply(instance, MyBlockStateModelPart.Unbaked::new)
        );

        @Override
        public void resolveDependencies(ResolvableModel.Resolver resolver) {
            // 标记模型部分使用的任何模型
            resolver.markDependency(this.modelLocation);
        }

        @Override
        public BlockStateModelPart bake(ModelBaker baker) {
            // 获取要烘焙的模型
            ResolvedModel resolvedModel = baker.getModel(this.modelLocation);

            // 获取模型部分所需设置
            TextureSlots slots = resolvedModel.getTopTextureSlots();
            boolean ao = resolvedModel.getTopAmbientOcclusion();
            Material.Baked particle = resolvedModel.resolveParticleMaterial(slots, baker);
            QuadCollection quads = resolvedModel.bakeTopGeometry(slots, baker, this.modelState);

            // 返回已烘焙部分
            return new MyBlockStateModelPart(quads, ao, particle);
        }
    }
}

// 表示已烘焙方块状态的状态模型
public record MyBlockStateModel(MyBlockStateModelPart model) implements DynamicBlockStateModel {

    // 设置粒子材质
    // 虽然它需要实现，但任何实际逻辑都应委托给 level-aware 版本
    @Override
    public Material.Baked particleMaterial() {
        return this.model.particleMaterial();
    }

    // 支持 quad 的材质标记。
    // 虽然它需要实现，但任何实际逻辑都应委托给 level-aware 版本
    @Override
    public int materialFlags() {
        return this.quads.materialFlags();
    }

    // 这实际上充当一个键，用于复用先前生成的几何体。通常应尽可能确定性。
    @Override
    public Object createGeometryKey(BlockAndTintGetter level, BlockPos pos, BlockState state, RandomSource random) {
        return this;
    }

    // 负责收集要渲染部分的方法。此方法的参数为：
    // - 方块和着色的 getter，通常是 level。
    // - 要渲染方块的位置。
    // - 方块状态。
    // - 一个随机实例。
    // - 要渲染的模型部分列表。把你的模型部分添加到这里。
    @Override
    public void collectParts(BlockAndTintGetter level, BlockPos pos, BlockState state, RandomSource random, List<BlockStateModelPart> parts) {
        // 如果你想让被渲染的方块依赖方块实体（例如你的方块实体实现 `BlockEntity#getModelData`）
        // 可以用方块位置调用 `BlockAndTintGetter#getModelData`
        // 可以使用 `get` 和 `ModelProperty` 键读取属性
        // 记住，你的方块实体应调用 `BlockEntity#requestModelDataUpdate` 来把模型数据同步到客户端
        ModelData data = level.getModelData(pos);

        // 添加要渲染的模型
        parts.add(this.model);
    }

    @Override
    public Material.Baked particleMaterial(BlockAndTintGetter level, BlockPos pos, BlockState state) {
        // 如果你想使用 level 决定渲染什么粒子，请重写此方法
        return self().particleMaterial();
    }

    @Override
    public int materialFlags(BlockAndTintGetter level, BlockPos pos, BlockState state) {
        // 如果你想使用 level 决定模型具有什么材质标记，请重写此方法
        return self().materialFlags();
    }

    // 从方块状态 json 读取的未烘焙模型
    public record Unbaked(MyBlockStateModelPart.Unbaked model) implements CustomUnbakedBlockStateModel {

        // 要注册的 codec
        public static final MapCodec<MyBlockStateModel.Unbaked> CODEC = MyBlockStateModelPart.Unbaked.CODEC.xmap(
            MyBlockStateModel.Unbaked::new, MyBlockStateModel.Unbaked::model
        );
        public static final Identifier ID = Identifier.fromNamespaceAndPath("examplemod", "my_custom_model_loader");

        @Override
        public void resolveDependencies(ResolvableModel.Resolver resolver) {
            // 标记状态模型使用的任何模型
            this.model.resolveDependencies(resolver);
        }

        @Override
        public BlockStateModel bake(ModelBaker baker) {
            // 烘焙模型部分并传入方块状态模型
            return new MyBlockStateModel(this.model.bake(baker));
        }
    }
}
```

完成所有工作后，不要忘记实际注册你的加载器：

```java
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerDefinitions(RegisterBlockStateModels event) {
    event.registerModel(MyBlockStateModel.Unbaked.ID, MyBlockStateModel.Unbaked.CODEC);
}
```

#### 状态模型加载器数据生成 {#block-state-model-loader-datagen}

当然，我们也可以对模型进行 [datagen][datagen]。为此，需要一个扩展 `CustomBlockStateModelBuilder` 的类：

```java
// 用于构造方块状态 JSON 的 builder
public class MyBlockStateModelBuilder extends CustomBlockStateModelBuilder {

    private MyBlockStateModelPart.Unbaked model;

    public MyBlockStateModelBuilder() {}

    // 在这里添加字段以及字段的 setter。之后这些字段可以在下方使用。

    @Override
    public MyBlockStateModelBuilder with(VariantMutator variantMutator) {
        // 如果你想应用任何假设你的未烘焙模型部分是 `Variant` 的 mutator
        // 如果不需要，此方法应什么都不做
        return this;
    }

    // 这是用于通用未烘焙方块状态模型的
    @Override
    public MyBlockStateModelBuilder with(UnbakedMutator unbakedMutator) {
        var result = new MyBlockStateModelBuilder();

        if (this.model != null) {
            result.model = unbakedMutator.apply(this.model);
        }

        return result;
    }

    // 把 builder 转换为其未烘焙 variant 以便编码
    @Override
    public CustomUnbakedBlockStateModel toUnbaked() {
        return new MyBlockStateModel.Unbaked(this.model);
    }
}
```

若要使用此状态定义加载器 builder，请在方块（或物品）[模型 datagen][modeldatagen]期间执行以下操作：

```java
// 这里假设扩展了 ModelProvider，并且有一个 DeferredBlock<Block> EXAMPLE_BLOCK。
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    blockModels.blockStateOutput.accept(
        MultiVariantGenerator.dispatch(
            // 要为其生成模型的方块
            EXAMPLE_BLOCK.get(),
            // 我们的自定义方块状态 builder
            MultiVariant.of(new CustomBlockStateModelBuilder().with(...))
        )
    );
}
```

这会生成如下模型：

```json5
{
  "variants": {
    "": {
        "type": "examplemod:my_custom_model_loader"
        // 其他字段
    }
  }
}
```

## 方块状态定义加载器 {#block-state-definition-loaders}

单个方块状态模型负责加载单个方块状态，而方块状态定义加载器负责加载整个方块状态文件，它通过指定 `neoforge:definition_type` 处理。自定义方块状态定义加载器可以忽略加载器所需的所有字段。

### 创建自定义方块状态定义加载器

若要创建你自己的方块状态定义加载器，需要两个类，外加一个事件处理器：

- 一个用于加载方块状态定义的 `CustomBlockModelDefinition` 类
- 一个用于把方块状态烘焙为其 `BlockStateModel` 的 `BlockStateModel.UnbakedRoot` 类
- 一个用于 `RegisterBlockStateModels` 的[客户端侧][sides][事件处理器][event]，负责注册未烘焙方块状态模型加载器的 codec

为了说明这些类如何连接，我们跟随一个方块状态模型被加载的过程：

- 在定义加载期间，带有 `neoforge:definition_type` 属性并设为你的加载器的方块状态定义，会被解码为 `CustomBlockModelDefinition`。
- 然后，会调用 `CustomBlockModelDefinition#instantiate`，把所有可能方块状态映射到其 `BlockStateModel.UnbakedRoot`。对于简单情况，可通过 `BlockStateModel.Unbaked#asRoot` 构造。复杂实例会创建自己的 `BlockStateModel.UnbakedRoot`。
- 在模型烘焙期间，会调用 `BlockStateModel.UnbakedRoot#bake`，为某个 `BlockState` 返回 `BlockStateModel`。

我们通过一个基础类设置进一步说明。方块模型定义命名为 `MyBlockModelDefinition`，并且我们会复用 `BlockStateModel.Unbaked#asRoot` 来构造 `BlockStateModel.UnbakedRoot`：

```java
public record MyBlockModelDefinition(MyBlockStateModel.Unbaked model) implements CustomBlockModelDefinition {

    // 要注册的 codec
    public static final MapCodec<MyBlockModelDefinition> CODEC = MyBlockStateModel.Unbaked.CODEC.xmap(
        MyBlockModelDefinition::new, MyBlockModelDefinition::model
    );
    public static final Identifier ID = Identifier.fromNamespaceAndPath("examplemod", "my_custom_definition_loader");

    // 此方法把所有可能状态映射到某个未烘焙 root
    // 由于 root 通常会共享方块状态模型，它们通常使用 `ModelBaker.SharedOperationKey` 操作，以缓存正在加载的模型
    @Override
    public Map<BlockState, BlockStateModel.UnbakedRoot> instantiate(StateDefinition<Block, BlockState> states, Supplier<String> sourceSupplier) {
        Map<BlockState, BlockStateModel.UnbakedRoot> result = new HashMap<>();

        // 处理所有可能状态
        var unbakedRoot = this.model.asRoot();
        states.getPossibleStates().forEach(state -> result.put(state, unbakedRoot));

        return result;
    }

    @Override
    public MapCodec<? extends CustomBlockModelDefinition> codec() {
        return CODEC;
    }
}
```

完成所有工作后，不要忘记实际注册你的加载器：

```java
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerDefinitions(RegisterBlockStateModels event) {
    event.registerDefinition(MyBlockModelDefinition.ID, MyBlockModelDefinition.CODEC);
}
```

#### 状态定义加载器数据生成 {#block-state-definition-loader-datagen}

当然，我们也可以对定义进行 [datagen][datagen]。为此，需要一个扩展 `BlockModelDefinitionGenerator` 的类：

```java
public class MyBlockModelDefinitionGenerator implements BlockModelDefinitionGenerator {

    private final Block block;
    private final MyBlockStateModelBuilder builder;

    private MyBlockModelDefinitionGenerator(Block block, MyBlockStateModelBuilder builder) {
        this.block = block;
        this.builder = builder;
    }

    public static MyBlockModelDefinitionGenerator dispatch(Block block, MyBlockStateModelBuilder builder) {
        return new MyBlockModelDefinitionGenerator(block, builder);
    }

    @Override
    public Block block() {
        // 返回你正在为其生成定义文件的方块
        return this.block;
    }

    @Override
    public BlockModelDefinition create() {
        // 创建用于编码和解码文件的方块模型定义
        return new MyBlockModelDefinition(this.builder.toUnbaked());
    }
}
```

若要使用此状态定义加载器 builder，请在方块（或物品）[模型 datagen][modeldatagen]期间执行以下操作：

```java
// 这里假设有一个 DeferredBlock<Block> EXAMPLE_BLOCK。
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    blockModels.blockStateOutput.accept(
        MyBlockModelDefinitionGenerator.dispatch(
            // 要为其生成模型的方块
            EXAMPLE_BLOCK.get(),
            new CustomBlockStateModelBuilder(...)
        )
    );
}
```

这会生成如下模型：

```json5
{
    "neoforge:definition_type": "examplemod:my_custom_definition_loader"
    // 其他字段
}
```

[blockstatedefinition]: index.md#blockstate-files
[citems]: pathname:///docs/resources/client/models/items
[composite]: #composite-model
[customdefinition]: #block-state-definition-loaders
[datagen]: ../../index.md#data-generation
[event]: ../../../concepts/events.md#registering-an-event-handler
[itemcomposite]: pathname:///docs/resources/client/models/items#composite-models
[modeldatagen]: datagen.md
[obj]: #obj-model
[sides]: ../../../concepts/sides.md
