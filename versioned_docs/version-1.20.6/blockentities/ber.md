# BlockEntityRenderer {#blockentityrenderer}

`BlockEntityRenderer` 或 `BER` 用于以静态烘焙模型（JSON、OBJ、B3D 等）无法表示的方式渲染方块。方块实体渲染器要求该方块拥有 `BlockEntity`。

## 创建 BER {#creating-a-ber}

若要创建 BER，请创建一个继承 `BlockEntityRenderer` 的类。它接收一个泛型参数，用于指定该方块的 `BlockEntity` 类。这个泛型参数会在 BER 的 `render` 方法中使用。

对于给定的 `BlockEntityType`，只存在一个 BER。因此，关卡中某个单独实例专属的值应存储在传给渲染器的方块实体中，而不是存储在 BER 本身。例如，如果一个每帧递增的整数存储在 BER 中，那么关卡中该类型的每个方块实体都会让它每帧递增。

### `render`

该方法每帧调用一次，用于渲染方块实体。

#### 参数 {#parameters}

- `blockEntity`：正在渲染的方块实体实例。
- `partialTick`：自上一个完整 tick 以来经过的时间，以 tick 的小数表示。
- `poseStack`：保存四维矩阵条目的栈，偏移到方块实体当前所在位置。
- `bufferSource`：能够访问 vertex consumer 的渲染缓冲区。
- `combinedLight`：方块实体当前光照值的整数。
- `combinedOverlay`：设置为方块实体当前 overlay 的整数，通常是 `OverlayTexture#NO_OVERLAY` 或 655,360。

## 注册 BER {#registering-a-ber}

若要注册 BER，必须订阅 `EntityRenderersEvent.RegisterRenderers`（[mod 事件总线上的事件][event]）并调用 `#registerBlockEntityRenderer`。

```java
public class MyBlockEntityRenderer implements BlockEntityRenderer {

    public MyBlockEntityRenderer(BlockEntityRendererProvider.Context ctx) {
        // 在这里执行操作
    }

    // 在这里实现 #render 方法以及任何其他逻辑
}

// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端的 mod 事件总线上
public static void registerRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerBlockEntityRenderer(MyBlockEntityTypes.MYBE.get(), MyBlockEntityRenderer::new);
}
```

[event]: ../concepts/events.md#registering-an-event-handler
