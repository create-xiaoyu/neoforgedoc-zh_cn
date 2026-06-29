
# 理解模型系统

Minecraft 中的模型本质上只是附带纹理的一组 quad。建模流程中的每个部分都有独立实现，底层模型 JSON 会被反序列化为 `UnbakedModel`。最终，管线中的每一部分都会接收某个 `List<BakedQuad>` 以及自身管线所需的属性。一些[方块实体渲染器][ber]也会使用这些模型。模型的复杂程度没有限制。

模型存储在 `ModelManager` 中，可通过 `Minecraft.getInstance().getModelManager()` 访问。对于物品管线，你可以把 [`Identifier`][rl] 传入 `ModelManager#getItemModel`，以获取关联的 [`ItemModel`][itemmodels]。对于方块状态管线，你可以把 `BlockState` 传入 `ModelManager.getBlockStateModelSet().get()`，以获取关联的 `BlockStateModel`。mod 基本上总是会复用先前已自动加载并烘焙的模型。

## 通用模型与几何体

基础模型 JSON（位于 `assets/<namespace>/models`）会被反序列化为 `UnbakedModel`。`UnbakedModel` 通常距离其烘焙输出只差一步，包含通用属性的某种通用形式。它包含的最重要内容是通过 `UnbakedModel#geometry` 获取的 `UnbakedGeometry`，它表示将变为 `BakedQuad` 的数据。这些 quad 会通过（最终）调用 `UnbakedGeometry#bake` 内联进物品模型和方块状态模型中。这通常会构造一个 `QuadCollection`，其中包含可随时渲染、或只在给定方向未被剔除时渲染的 `BakedQuad` 列表。在建模程序（以及多数其他游戏）中，quad 可类比为三角形；不过，由于 Minecraft 总体上关注方形，开发者选择在 Minecraft 渲染中使用 quad（4 个顶点），而不是三角形（3 个顶点）。

`UnbakedModel` 包含由[方块状态定义][bsd]、[物品模型][itemmodelsection]或两者共同使用的信息。例如，`useAmbientOcclusion` 只由方块状态定义使用，`guiLight` 和 `transforms` 只由物品模型使用，而 `textureSlots` 和 `parent` 两者都会使用。

在烘焙过程中，每个 `UnbakedModel` 都会被包装为 `ResolvedModel`，该对象由用于物品或方块状态的 `ModelBaker` 获取。顾名思义，`ResolvedModel` 是一个已解析所有残留引用的 `UnbakedModel`。随后可以通过 `getTop*` 方法获取关联数据，这些方法会从当前模型及其父模型计算属性和几何体。通常会在这里调用 `ResolvedModel#bakeTopGeometry`，把 `ResolvedModel` 烘焙为其 `QuadCollection`。

## 方块状态定义 {#block-state-definitions}

方块状态定义 JSON（位于 `assets/<namespace>/blockstates`）会为每个 `BlockState` 编译并烘焙为一个 `BlockStateModel`。创建 `BlockStateModel` 的流程如下：

- 加载过程中：
    - 方块状态定义 JSON 会被加载为 `BlockStateModel.UnbakedRoot`。root 是一个通用共享缓存系统，用于把 `BlockState` 链接到某组 `BlockStateModel`。
    - `BlockStateModel.UnbakedRoot` 加载 `BlockStateModel.Unbaked`，并准备把它们链接到对应的 `BlockState`。
    - `BlockStateModel.Unbaked` 加载其 `BlockStateModelPart.Unbaked`，后者用于获取通用 `UnbakedModel`（更具体地说是 `ResolvedModel`）。
- 烘焙过程中：
    - 会为每个 `BlockState` 调用 `BlockStateModel.UnbakedRoot#bake`。
    - 会为给定 `BlockState` 调用 `BlockStateModel.Unbaked#bake`，创建一个 `BlockStateModel`。
    - 会为 `BlockStateModel` 内的模型部分调用 `BlockStateModelPart.Unbaked#bake`，默认情况下会把 `ResolvedModel` 内联为 `QuadCollection`，并获取环境光遮蔽设置、粒子图标和渲染类型。

`BlockStateModel` 中最重要的方法是 `collectParts`，它负责追加要渲染的 `BlockStateModelPart` 列表。记住，每个 `BlockStateModelPart` 都通过 `BlockStateModelPart#getQuads` 包含自己的 `BakedQuad` 列表，随后这些 quad 会上传到 vertex consumer 并渲染。`collectParts` 有五个参数：

- 一个 `BlockAndTintGetter`：表示 `BlockState` 被渲染所在的 level。
- 一个 `BlockPos`：被渲染方块的位置。
- 一个 `BlockState`：正在渲染的[方块状态][blockstate]。可以为 null，表示正在渲染物品。
- 一个 `RandomSource`：可用于随机化的客户端侧随机源。
- 一个 `List<BlockStateModelPart>`：应接收要渲染部分的列表。

### 模型数据

有时，`BlockStateModel` 可能依赖 `BlockEntity` 来决定在 `collectParts` 中选择哪些 `BlockStateModelPart`。NeoForge 提供 `ModelData` 系统，用于从 `BlockEntity` 同步并传递数据。为此，`BlockEntity` 必须实现 `getModelData` 并返回它想同步的数据。然后可以通过调用 `BlockEntity#requestModelDataUpdate` 把数据发送到客户端。之后，在 `collectParts` 内，可以在 `BlockAndTintGetter` 上用 `BlockPos` 调用 `getModelData` 获取数据。

## 物品模型 {#item-models}

[客户端物品][clientitem] JSON（位于 `assets/<namespace>/items`）会为给定 `Item` 编译并烘焙为一个供 `ItemStack` 使用的 `ItemModel`。创建 `ItemModel` 的流程如下：

- 加载过程中：
    - 客户端物品 JSON 会被加载为 `ClientItem`。它保存物品模型以及关于应如何渲染的一些通用属性。
    - `ClientItem` 会加载其中的 `ItemModel.Unbaked`。
- 烘焙过程中：
    - 会为每个 `Item` 调用 `ItemModel.Unbaked#bake`，把 `ResolvedModel` 内联为 `List<BakedQuad>`，同时带上一些通用 `ModelRenderProperties`，以及当 `Item` 是 `BlockItem` 时的渲染类型。

关于物品渲染的信息可以在[手动渲染物品][itemmodels]一节找到。

### 视角 {#perspectives}

Minecraft 渲染引擎总共识别 8 种物品渲染视角类型（如果包含代码中的 fallback，则为 9 种）。这些视角用于模型 JSON 的 `display` 块，并在代码中通过 `ItemDisplayContext` 枚举表示。它们通常会从 `UnbakedModel` 传到 `ItemModel` 中的 `ModelRenderProperties`，随后通过 `ModelRenderProperties#applyToLayer` 应用到 `ItemStackRenderState`。

| 枚举值                    | JSON 键                   | 用途                                                                                                               |
|---------------------------|---------------------------|--------------------------------------------------------------------------------------------------------------------|
| `THIRD_PERSON_RIGHT_HAND` | `"thirdperson_righthand"` | 第三人称右手（F5 视角，或其他玩家身上）                                                                            |
| `THIRD_PERSON_LEFT_HAND`  | `"thirdperson_lefthand"`  | 第三人称左手（F5 视角，或其他玩家身上）                                                                            |
| `FIRST_PERSON_RIGHT_HAND` | `"firstperson_righthand"` | 第一人称右手                                                                                                       |
| `FIRST_PERSON_LEFT_HAND`  | `"firstperson_lefthand"`  | 第一人称左手                                                                                                       |
| `HEAD`                    | `"head"`                  | 位于玩家头部盔甲槽时（通常只能通过命令实现）                                                                       |
| `GUI`                     | `"gui"`                   | 物品栏、玩家快捷栏                                                                                                 |
| `GROUND`                  | `"ground"`                | 掉落物；注意掉落物的旋转由掉落物渲染器处理，而不是由模型处理                                                       |
| `FIXED`                   | `"fixed"`                 | 物品展示框                                                                                                         |
| `ON_SHELF`                | `"on_shelf"`              | 位于架子方块上                                                                                                     |
| `NONE`                    | `"none"`                  | 代码中的 fallback 用途，不应在 JSON 中使用                                                                         |

NeoForge 允许扩展 `ItemDisplayContext`，以用于自定义渲染调用。Mod 添加的 `ItemDisplayContext` 可以指定一个 fallback 变换，在模型中未指定时使用。除此之外，其行为与原版相同。

## 修改烘焙结果

在代码中修改现有方块状态模型或物品堆叠模型通常可以通过把模型包装进某种 delegate 来完成。方块状态模型有 `DelegateBlockStateModel`，而物品堆叠模型没有现成实现。你的实现随后可以只重写选定方法，如下所示：

```java
// 对于方块状态
public class MyDelegateBlockStateModel extends DelegateBlockStateModel {
    // 把原始模型传给 super。
    public MyDelegateBlockStateModel(BlockStateModel originalModel) {
        super(originalModel);
    }
    
    // 在这里重写你想要的方法。如果需要，也可以访问 originalModel。
}

// 对于物品模型
public class MyDelegateItemModel implements ItemModel {

    private final ItemModel originalModel;

    public MyDelegateItemModel(ItemModel originalModel) {
        this.originalModel = originalModel;
    }

    // 在这里重写你想要的方法。如果需要，也可以访问 originalModel。
    @Override
    public void update(ItemStackRenderState renderState, ItemStack stack, ItemModelResolver resolver, ItemDisplayContext displayContext, @Nullable ClientLevel level, @Nullable ItemOwner owner, int seed
    ) {
        this.originalModel.update(renderState, stack, resolver, displayContext, level, owner, seed);
    }
}
```

写好模型包装类后，必须把包装器应用到应受影响的模型上。请在[客户端侧][sides]、[**mod 事件总线**][modbus]上的 `ModelEvent.ModifyBakingResult` [事件处理器][event]中执行：

```java
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void modifyBakingResult(ModelEvent.ModifyBakingResult event) {
    // 对于方块状态模型
    event.getBakingResult().blockStateModels().computeIfPresent(
        // 要修改模型的方块状态。
        MyBlocksClass.EXAMPLE_BLOCK.get().defaultBlockState(),
        // 一个 BiFunction，参数为位置和原始模型，返回新模型。
        (location, model) -> new MyDelegateBakedModel(model);
    );

    // 对于物品模型
    event.getBakingResult().itemStackModels().computeIfPresent(
        // 要修改模型的资源位置。
        // 通常是物品注册名；不过，由于 ITEM_MODEL 数据组件，也可以是任何内容
        MyItemsClass.EXAMPLE_ITEM.getKey().identifier(),
        // 一个 BiFunction，参数为位置和原始模型，返回新模型。
        (location, model) -> new MyDelegateItemModel(model);
    );
}
```

:::warning
通常建议在可能时使用[自定义模型加载器][modelloader]，而不是在 `ModelEvent.ModifyBakingResult` 中包装已烘焙模型。自定义模型加载器在需要时也可以使用 delegate 模型。
:::

[ao]: https://en.wikipedia.org/wiki/Ambient_occlusion
[ber]: ../../../blockentities/ber.md
[blockstate]: ../../../blocks/states.md
[bsd]: #block-state-definitions
[clientitem]: items.md
[event]: ../../../concepts/events.md
[extended]: ../../../advanced/extensibleenums.md#creating-an-enum-entry
[itemmodels]: items.md#manually-rendering-an-item
[itemmodelsection]: #item-models
[livingentity]: ../../../entities/livingentity.md
[modbus]: ../../../concepts/events.md#event-buses
[modelloader]: modelloaders.md
[rl]: pathname:///docs/misc/identifier
[perspective]: #perspectives
[rendertype]: index.md#render-types
[sides]: ../../../concepts/sides.md
