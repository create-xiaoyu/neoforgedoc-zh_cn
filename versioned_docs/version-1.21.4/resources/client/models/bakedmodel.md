# 烘焙模型 {#baked-models}

`BakedModel` 是带纹理形状在代码中的表示。每个模型 JSON 都会被反序列化为 `UnbakedModel`，再通过某次 `UnbakedModel#bake` 调用解析为这个可渲染条目。一些[方块实体渲染器][ber]也会使用烘焙模型。模型可以有多复杂并没有限制。

模型存储在 `ModelManager` 中，可以通过 `Minecraft.getInstance().modelManager` 访问。随后，可以调用 `ModelManager#getModel`，通过 [`ModelResourceLocation`][mrl] 获取某个模型。模组基本上总是复用先前已自动加载并烘焙好的模型。

:::warning
不要把它们与[物品模型][itemmodels]混淆；物品模型会消费 `BakedModel` 来进行渲染。
:::

## `BakedModel` 的方法 {#methods-of-bakedmodel}

### `getQuads`

烘焙模型最重要的方法是 `getQuads`。此方法负责返回 `BakedQuad` 列表，随后这些 quad 可被发送到 GPU。quad 相当于建模程序（以及大多数其他游戏）中的三角形；不过，由于 Minecraft 总体上更关注方形，开发者选择使用 quad（4 个顶点）而不是三角形（3 个顶点）来在 Minecraft 中渲染。`getQuads` 可以使用五个参数：

- `BlockState`：正在渲染的[方块状态][blockstate]。可以为 null，表示正在渲染物品。
- `Direction`：要据此进行剔除的面的方向。可以为 null，表示应返回不能被遮挡的 quad。
- `RandomSource`：客户端侧随机源，可用于随机化。
- `ModelData`：要用于模型的额外模型数据。它可能包含渲染所需的方块实体额外数据。由 `BakedModel#getModelData` 提供。
- `RenderType`：用于渲染方块的[渲染类型][rendertype]。可以为 null，表示应返回此模型使用的所有渲染类型的 quad。否则，它会是 `BakedModel#getRenderTypes`（见下文）返回的渲染类型之一。

模型应大量缓存。这是因为即使区块只会在其中方块变化时重建，此方法中执行的计算仍然需要尽可能快；考虑到此方法在每个区块 section 中被调用的次数（最多为给定模型使用的每个 RenderType 七次 * 相应模型使用的 RenderType 数量 * 每个区块 section 4096 个方块），理想情况下应大量缓存。此外，[BER][ber] 或[实体渲染器][entityrenderer]实际上也可能每帧调用此方法数次。

### `applyTransform` 和 `getTransforms` {#applytransform-and-gettransforms}

`applyTransform` 允许在对模型应用透视变换时应用自定义逻辑，包括返回一个完全不同的模型。此方法由 NeoForge 添加，用于替代原版 `getTransforms()` 方法；原版方法只能自定义变换本身，而不能自定义它们的应用方式。不过，`applyTransform` 的默认实现会委托给 `getTransforms`，因此如果你只需要自定义变换，也可以只重写 `getTransforms`。`applyTransforms` 提供三个参数：

- `ItemDisplayContext`：模型要变换到的[透视][perspective]。
- `PoseStack`：用于渲染的 pose stack。
- `boolean`：是否为左手渲染使用修改后的值，而不是默认右手渲染值；如果被渲染的手是左手（副手，或在选项中启用左手模式时的主手），则为 `true`。

:::note
`applyTransform` 和 `getTransforms` 只适用于物品模型。
:::

### 其他 {#others}

`BakedModel` 中你可以重写和/或查询的其他方法包括：

| 签名                                                                          | 作用                                                                                                                                                                                                                                                                                                                                                                                               |
|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `TriState useAmbientOcclusion()`                                              | 是否使用[环境光遮蔽][ao]。接收 `BlockState`、`RenderType` 和 `ModelData` 参数，并返回 `TriState`；这不仅允许强制禁用 AO，也允许强制启用 AO。它有两个重载，各自返回 `boolean` 参数，并且只接收 `BlockState` 或不接收参数；这两个重载都已弃用并计划移除，推荐使用第一种变体。 |
| `boolean isGui3d()`                                                           | 此模型在 GUI 槽位中是以 3D 还是平面方式渲染。                                                                                                                                                                                                                                                                                                                                                      |
| `boolean usesBlockLight()`                                                    | 为模型打光时，是使用 3D 光照（`true`）还是来自正面的平面光照（`false`）。                                                                                                                                                                                                                                                                                                                          |
| `ModelData getModelData(BlockAndTintGetter, BlockPos, BlockState, ModelData)` | 返回要用于模型的模型数据。此方法会传入一个现有 `ModelData`，如果方块有关联方块实体，则该值是 `BlockEntity#getModelData()` 的结果；否则为 `ModelData.EMPTY`。此方法可用于需要模型数据但没有方块实体的方块，例如带连接纹理的方块。 |
| `TextureAtlasSprite getParticleIcon(ModelData)`                               | 返回模型要使用的粒子 sprite。可以使用模型数据，根据不同模型数据值使用不同粒子 sprite。这是 NeoForge 添加的方法，用于替代没有参数的原版 `getParticleIcon()` 重载。 |
| `ChunkRenderTypeSet getRenderTypes(BlockState, RandomSource, ModelData)`      | 返回包含用于渲染方块模型的渲染类型的 `ChunkRenderTypeSet`。`ChunkRenderTypeSet` 是一个基于集合、保持顺序的 `Iterable<RenderType>`。默认会回退到[从模型 JSON 获取渲染类型][rendertype]。仅用于方块模型；物品模型使用下面的重载。 |
| `RenderType getRenderType(ItemStack)`                                         | 返回用于渲染物品模型的 `RenderType`。默认会回退到普通的模型绑定渲染类型查找。仅由[物品模型][itemmodels]使用；方块模型使用 `getRenderTypes`。 |

## 透视 {#perspectives}

Minecraft 的渲染引擎为物品渲染识别总共 8 种透视类型（如果算上代码中的 fallback，则为 9 种）。它们用于模型 JSON 的 `display` 块，并在代码中由 `ItemDisplayContext` 枚举表示。

| 枚举值                    | JSON 键                   | 用法                                     |
|---------------------------|---------------------------|------------------------------------------|
| `THIRD_PERSON_RIGHT_HAND` | `"thirdperson_righthand"` | 第三人称右手（F5 视角，或其他玩家身上） |
| `THIRD_PERSON_LEFT_HAND`  | `"thirdperson_lefthand"`  | 第三人称左手（F5 视角，或其他玩家身上） |
| `FIRST_PERSON_RIGHT_HAND` | `"firstperson_righthand"` | 第一人称右手                             |
| `FIRST_PERSON_LEFT_HAND`  | `"firstperson_lefthand"`  | 第一人称左手                             |
| `HEAD`                    | `"head"`                  | 位于玩家头部盔甲槽中时（通常只能通过命令实现） |
| `GUI`                     | `"gui"`                   | 物品栏、玩家快捷栏                       |
| `GROUND`                  | `"ground"`                | 掉落物；注意掉落物旋转由掉落物渲染器处理，而不是模型 |
| `FIXED`                   | `"fixed"`                 | 物品展示框                               |
| `NONE`                    | `"none"`                  | 代码中的 fallback 用途，不应在 JSON 中使用 |

## `DelegateBakedModel`

`DelegateBakedModel` 可用于修改已存在的 `BakedModel`。`DelegateBakedModel` 是 `BakedModel` 的子类，其构造器接收另一个 `BakedModel`（“原始”模型），并默认将所有方法重定向到原始模型。你的实现随后可以只重写选定方法，如下所示：

```java
public class MyDelegateBakedModel extends DelegateBakedModel {
    // 将原始模型传给 super。
    public MyDelegateBakedModel(BakedModel originalModel) {
        super(originalModel);
    }
    
    // 在这里重写你想要的方法。如有需要，也可以访问 originalModel。
}
```

写好模型包装类后，必须将包装器应用到它应影响的模型上。请在[客户端侧][sides]、[**模组事件总线**][modbus]上的 `ModelEvent.ModifyBakingResult` [事件处理器][event]中完成：

```java
@SubscribeEvent // 在模组事件总线上，仅限物理客户端
public static void modifyBakingResult(ModelEvent.ModifyBakingResult event) {
    // 对于方块模型
    event.getBakingResult().blockStateModels().computeIfPresent(
        // 要修改模型的模型资源位置。通过
        // BlockModelShaper#stateToModelLocation 获取，并将要受影响的方块状态作为参数。
        BlockModelShaper.stateToModelLocation(MyBlocksClass.EXAMPLE_BLOCK.defaultBlockState()),
        // 一个 BiFunction，参数为位置和原始模型，返回新模型。
        (location, model) -> new MyDelegateBakedModel(model);
    );
}
```

:::warning
通常建议在可行时使用[自定义模型加载器][modelloader]，而不是在 `ModelEvent.ModifyBakingResult` 中包装烘焙模型。如有需要，自定义模型加载器也可以使用 `DelegateBakedModel`。
:::

[ao]: https://en.wikipedia.org/wiki/Ambient_occlusion
[ber]: ../../../blockentities/ber.md
[blockstate]: ../../../blocks/states.md
[entityrenderer]: ../../../entities/renderer.md
[event]: ../../../concepts/events.md
[itemmodels]: items.md#manually-rendering-an-item
[livingentity]: ../../../entities/livingentity.md
[modbus]: ../../../concepts/events.md#event-buses
[modelloader]: modelloaders.md
[mrl]: ../../../misc/resourcelocation.md#modelresourcelocations
[perspective]: #perspectives
[rendertype]: index.md#render-types
[sides]: ../../../concepts/sides.md
