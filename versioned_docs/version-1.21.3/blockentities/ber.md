# BlockEntityRenderer {#blockentityrenderer}

`BlockEntityRenderer` 通常缩写为 BER，用于以无法通过[静态烘焙模型][model]（JSON、OBJ 等）表示的方式“渲染”[方块][block]。例如，它可用于动态渲染类似箱子的方块中的容器内容。方块实体渲染器要求该方块拥有 [`BlockEntity`][blockentity]，即使该方块除此之外不存储任何数据。

BER 直接实现 `BlockEntityRenderer`，并提交其[特性][features]用于渲染：

```java
// 上级接口中的泛型类型应设置为你正在尝试渲染的方块实体，
// 以及它提取出的渲染状态。下面会详细说明。
public class MyBlockEntityRenderer implements BlockEntityRenderer<MyBlockEntity, MyBlockEntityRenderState> {

    public MyBlockEntityRenderer(BlockEntityRendererProvider.Context context) {
        // 从 context 获取任何必要内容
    }

    // 告诉渲染器如何创建新的渲染状态。
    @Override
    public MyBlockEntityRenderState createRenderState() {
        return new MyBlockEntityRenderState();
    }

    // 通过从传入方块实体复制所需值到传入渲染状态，
    // 来更新渲染状态。
    // 方块实体和渲染状态是传给渲染器的泛型类型
    @Override
    public void extractRenderState(MyBlockEntity blockEntity, MyBlockEntityRenderState renderState, float partialTick, Vec3 cameraPos, @Nullable ModelFeatureRenderer.CrumblingOverlay crumblingOverlay) {
        // 始终调用 super 或 `BlockEntityRenderState#extractBase`
        super.extractRenderState(blockEntity, renderState, partialTick, cameraPos, crumblingOverlay);

        // 在这里提取任何额外值并存储到状态中。
        renderState.value = blockEntity.getValue();
    }

    // 实际提交方块实体的特性以进行渲染。
    // 第一个参数匹配渲染状态的泛型类型。
    @Override
    public void submit(MyBlockEntityRenderState renderState, PoseStack poseStack, SubmitNodeCollector collector, CameraRenderState cameraState) {
        // 在这里使用 collector 提交。
    }
}
```

现在有了 BER，还需要注册它，并将其连接到所属方块实体。这在 [`EntityRenderersEvent.RegisterRenderers`][event] 中完成，如下所示：

```java
@SubscribeEvent // 仅在物理客户端上的模组事件总线中
public static void registerEntityRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerBlockEntityRenderer(
            // 要为其注册渲染器的方块实体类型。
            MyBlockEntities.MY_BLOCK_ENTITY.get(),
            // 从 BlockEntityRendererProvider.Context 到 BlockEntityRenderer 的函数。
            MyBlockEntityRenderer::new
    );
}
```

:::note

如果你的 BER 不需要 provider context，也可以移除构造函数：

```java
public class MyBlockEntityRenderer implements BlockEntityRenderer<MyBlockEntity, MyBlockEntityRenderState> {

    // ...
}

// 位于某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的模组事件总线中
public static void registerEntityRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerBlockEntityRenderer(MyBlockEntities.MY_BLOCK_ENTITY.get(),
            // 将 context 传递给空（默认）构造函数调用
            context -> new MyBlockEntityRenderer()
    );
}
```

:::

## 方块实体渲染状态 {#block-entity-render-states}

如上例所述，方块实体渲染状态用于从实际方块实体的值中提取用于渲染的值。它们在功能上是从 `BlockEntityRenderState` 扩展出的可变数据存储对象：

```java
public class MyBlockEntityRenderState extends BlockEntityRenderState {
    public boolean value;
}
```

随后，应在 `BlockEntityRenderer#extractRenderState` 中从 `BlockEntity` 子类填充这些值。

## 物品方块渲染 {#item-block-rendering}

由于并非所有带渲染器的方块实体都能用静态物品模型表示，可以创建一个特殊渲染器来更动态地控制该过程。这通过 [`SpecialModelRenderer`][special] 完成。在这些情况下，既需要创建一个特殊模型渲染器来提交所需[特性][features]，也需要注册对应的特殊方块模型渲染器，用于方块本身而不是物品变体被提交渲染的场景（例如末影人搬运方块）。

更多信息请参阅[客户端物品文档][special]。

[block]: ../blocks/index.md
[blockentity]: index.md
[event]: ../concepts/events.md#registering-an-event-handler
[features]: pathname:///docs/rendering/feature
[item]: ../items/index.md
[model]: ../resources/client/models/index.md
[special]: pathname:///docs/resources/client/models/items#special-models
