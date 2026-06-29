# BlockEntityWithoutLevelRenderer {#blockentitywithoutlevelrenderer}

`BlockEntityWithoutLevelRenderer` 是一种用于处理物品动态渲染的方式。这个系统比旧的 `ItemStack` 系统简单得多；旧系统需要 `BlockEntity`，并且无法访问 `ItemStack`。

## 使用 BlockEntityWithoutLevelRenderer {#using-blockentitywithoutlevelrenderer}

`BlockEntityWithoutLevelRenderer` 允许你使用 `public void renderByItem(ItemStack itemStack, ItemDisplayContext ctx, PoseStack poseStack, MultiBufferSource bufferSource, int combinedLight, int combinedOverlay)` 渲染你的物品。

要使用 BEWLR，`Item` 首先必须满足一个条件：它的模型对 `BakedModel#isCustomRenderer` 返回 true。如果物品没有自己的 BEWLR，则会使用默认的 `ItemRenderer#getBlockEntityRenderer`。一旦该方法返回 true，就会访问该物品的 BEWLR 来进行渲染。

:::note
如果 `Block#getRenderShape` 被设置为 `RenderShape#ENTITYBLOCK_ANIMATED`，`Block` 也会使用 BEWLR 渲染。
:::

要为 `Item` 设置 BEWLR，必须在 `Item#initializeClient` 中消费一个匿名的 `IClientItemExtensions` 实例。在该匿名实例中，应重写 `IClientItemExtensions#getCustomRenderer`，返回你的 BEWLR 实例：

```java
// 在你的物品类中
@Override
public void initializeClient(Consumer<IClientItemExtensions> consumer) {
  consumer.accept(new IClientItemExtensions() {

    @Override
    public BlockEntityWithoutLevelRenderer getCustomRenderer() {
      return myBEWLRInstance;
    }
  });
}
```

:::caution
每个模组应当只有一个自定义 BEWLR 实例。
:::

就是这样，使用 BEWLR 不需要额外设置。
