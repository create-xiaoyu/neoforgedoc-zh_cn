---
sidebar_position: 1
---
# 特性

渲染特性定义了一组未烘焙进关卡几何体的对象，例如实体、文本和粒子。这些对象通常拥有动态位置，因此下落或手持的方块和物品也属于这一类。特性渲染器的目的，是更好地批处理并排序要渲染到屏幕上的对象。特性渲染器分为两个阶段：提交阶段，收集所有特性；以及渲染阶段，渲染已收集的特性。

## 提交特性 {#submitting-features}

特性提交通常由负责这些对象的底层子系统处理：用于实体的 [`EntityRenderer`][entities]、用于方块实体的 [`BlockEntityRenderer`][blockentities]、用于粒子的 [`ParticleGroupRenderState`][particles] 等。每个系统都提供自己的 `submit` 方法，通常接收对象的一些通用渲染状态。然后，必要元素会通过 `SubmitNodeCollector` 提交，并存储在 `SubmitNodeCollection` 树映射中用于渲染。

以下方法通过 collector 提供，顺序为它们最终被渲染的顺序：

| 方法 | 描述 |
|:----:|:-----|
| `submitShadow` | 针对所需半径、位置和不透明度的一组黑色椭圆。 |
| `submitNameTag` | 文本，按透明度排序。 |
| `submitText` | 文本。 |
| `submitFlame` | 应用于实体的火焰叠加层。 |
| `submitLeash` | 一个 24 段平面。 |
| `submitModel` | 带渲染状态的 `Model`，按透明度排序。 |
| `submitModelPart` | `ModelPart`。 |
| `submitMovingBlock` | 带动态光照的一组 `BlockStateModelPart`。 |
| `submitBlockModel` | 带烘焙光照的 `BlockStateModel`。 |
| `submitBreakingBlockModel` | `BlockStateModel` 顶部的破坏裂纹叠加层。 |
| `submitItem` | 解构后的 `ItemStackRenderState`。 |
| `submitCustomGeometry` | 一个任意方法，定义上传到给定 `RenderType` 缓冲区的顶点。 |
| `submitParticleGroup` | 用于缓存并写入一批粒子四边形的渲染器。 |

NeoForge 还添加了 `submitMultiLayerBlockModel`，用于提交一组 `BlockStateModelPart`，并完整支持每个 quad 的渲染类型，而不是把所有 quad 推入单一类型层。

:::warning
提交给 collector 的每个元素在方法调用后都应被视为不可变。有些元素（例如 `PoseStack`）会在那时被快照，以防止进一步修改。
:::

从技术上说，上面列出的所有方法都是超接口 `OrderedSubmitNodeCollector` 的一部分。这是因为 collector 可以把特性分组成“order”，表示渲染器的一次 pass。默认情况下，所有特性都在 order 0 上渲染，这意味着它们会根据下面定义的渲染顺序绘制。数字更小的 order 会先渲染，而数字更大的 order 会后渲染。可以使用 `SubmitNodeCollector#order` 指定元素绘制的顺序：

```java
// 假设我们有某个 SubmitNodeCollector collector

// 这会在 order 0 上渲染。
collector.submitModel(...);

// 这会在 model 之前渲染。
collector.order(-1).submitBlockModel(...);

// 这会在 model 之后渲染。
collector.order(1).submitParticleGroup(...);
```

## 渲染特性 {#rendering-features}

特性渲染通过 `FeatureRenderDispatcher` 的 `renderAllFeatures` 处理，它会渲染 `SubmitNodeStorage` 中持有 `SubmitNodeCollection` 树映射的已提交对象。dispatcher 包含一组渲染器类，它们负责渲染给定类型的已提交对象。这个顺序分为两个阶段：渲染不透明特性，以及渲染透明几何体。

对于不透明特性，在给定 “order” 内，特性按以下顺序渲染：

- 模型
- 模型部件
- 实体火焰叠加层
- 拴绳
- 物品
- 移动方块
- 方块模型
- NeoForge 的多层方块模型
- 自定义几何体
- 粒子

对于透明特性，在给定 “order” 内，特性按以下顺序渲染：

- 阴影
- 模型
- 模型部件
- 名称标签
- 文本
- 物品
- 移动方块
- 方块模型
- NeoForge 的多层方块模型
- 自定义几何体

透明粒子会在所有透明特性渲染完成后作为单独 pass 渲染。

特性完成渲染后，`SubmitNodeStorage` 会被清空以供下次使用。特性渲染器每帧可能被调用多次，因为它不仅用于关卡，也用于手持物品和[画中画 GUI 渲染器][gui]。注意，在这些情况下，`renderAllFeatures` 之后会跟随 `MultiBufferSource.BufferSource#endBatch`，用于构建 mesh 并将其绘制到缓冲区。

[blockentities]: ../blockentities/ber.md#blockentityrenderer
[entities]: ../entities/renderer.md#entity-renderers
[gui]: screens.md#picture-in-picture
[particles]: particles.md
