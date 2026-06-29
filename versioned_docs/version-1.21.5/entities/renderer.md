---
sidebar_position: 5
---
# 实体渲染器 {#entity-renderers}

实体渲染器用于定义实体的渲染行为。它们只存在于[逻辑客户端和物理客户端][sides]。

实体渲染使用一种称为实体渲染状态的东西。简单来说，它是一个持有渲染器所需所有值的对象。每次渲染实体时，都会更新渲染状态，然后 `#submit` 方法会使用该状态提交稍后渲染该实体所需的目标[特性][features]。

## 创建实体渲染器 {#creating-an-entity-renderer}

最简单的实体渲染器是直接扩展 `EntityRenderer` 的渲染器：

```java
// 超类中的泛型类型应设置为你想渲染的实体类型。
// 如果你想为任何实体启用渲染，就会像这里一样使用 Entity。
// 你还会使用适合你用例的 EntityRenderState。下面会对此做更多说明。
public class MyEntityRenderer extends EntityRenderer<Entity, EntityRenderState> {
    // 在构造器中，我们只转发给 super。
    public MyEntityRenderer(EntityRendererProvider.Context context) {
        super(context);
    }

    // 告诉渲染引擎如何创建新的实体渲染状态。
    @Override
    public EntityRenderState createRenderState() {
        return new EntityRenderState();
    }

    // 通过把需要的值从传入实体复制到传入状态，来更新渲染状态。
    // Entity 和 EntityRenderState 都可以替换为更具体的类型，
    // 具体取决于传给超类型的泛型类型。
    @Override
    public void extractRenderState(Entity entity, EntityRenderState state, float partialTick) {
        super.extractRenderState(entity, state, partialTick);
        // 在这里提取并存储状态中的任何额外值。
    }
    
    // 真正提交要渲染的实体特性。
    // 第一个参数匹配渲染状态的泛型类型。
    // 如适用，调用 super 会为你处理拴绳和名称标签的提交。
    @Override
    public void submit(EntityRenderState renderState, PoseStack poseStack, SubmitNodeCollector collector, CameraRenderState cameraState) {
        super.submit(renderState, poseStack, collector, cameraState);
        // 在这里执行你自己的提交
    }
}
```

现在我们有了实体渲染器，还需要注册它并将其连接到所属实体。这可以在 [`EntityRenderersEvent.RegisterRenderers`][events] 中完成，如下所示：

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerEntityRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerEntityRenderer(MY_ENTITY_TYPE.get(), MyEntityRenderer::new);
}
```

## 实体渲染状态 {#entity-render-states}

如前所述，实体渲染状态用于把渲染所用的值与实际实体的值分离。除此之外它们没有更多内容，实际上只是可变的数据存储对象。因此，扩展它非常简单：

```java
public class MyEntityRenderState extends EntityRenderState {
    public ItemStackRenderState stackInHand;
}
```

真的就这样。扩展该类，添加你的字段，把 `EntityRenderer` 中的泛型类型改成你的类，然后继续即可。现在剩下唯一要做的事，是按上文说明在 `EntityRenderer#extractRenderState` 中更新 `stackInHand` 字段。

### 渲染状态修改 {#render-state-modifications}

除了能够定义新的实体渲染状态之外，NeoForge 还引入了一个允许修改现有渲染状态的系统。

为此，可以创建一个 `ContextKey<T>`（其中 `T` 是你想更改的数据类型）并将其存储在静态字段中。然后，你可以在 `RegisterRenderStateModifiersEvent` 的事件处理器中像这样使用它：

```java
public static final ContextKey<String> EXAMPLE_CONTEXT = new ContextKey<>(
    // 你的上下文键 id。内部用于区分键。
    Identifier.fromNamespaceAndPath("examplemod", "example_context"));

@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerRenderStateModifiers(RegisterRenderStateModifiersEvent event) {
    event.registerEntityModifier(
        // 渲染器的 TypeToken。由于泛型相关问题，它必须实例化为匿名类
        //（即末尾带 {}），并且必须有显式泛型参数。
        new TypeToken<LivingEntityRenderer<LivingEntity, LivingEntityRenderState, ?>>(){},
        // 修饰符本身。这是实体和实体渲染状态的 BiConsumer。
        // 准确的泛型类型会从所用渲染器类中的泛型推断出来。
        (entity, state) -> state.setRenderData(EXAMPLE_CONTEXT, "Hello World!");
    );
    
    // 上面方法的重载，接受一个 Class<?>。
    // 这只应当用于没有任何泛型的渲染器，例如 PigRenderer。
    event.registerEntityModifier(
        PigRenderer.class,
        (entity, state) -> state.setRenderData(EXAMPLE_CONTEXT, "Hello World!");
    );

    // 用于绕过修改 avatar 渲染状态（例如玩家）时相关问题的便利方法。
    event.registerAvatarEntityModifier(new AvatarRenderStateModifier() {
        @Override
        public <T extends Avatar & ClientAvatarEntity> void accept(T avatar, AvatarRenderState state) {
            state.setRenderData(EXAMPLE_CONTEXT, "Hello World!");
        }
    });
}
```

:::tip
通过向 `EntityRenderState#setRenderData` 的第二个参数传入 `null`，可以清除该值。例如：

```java
state.setRenderData(EXAMPLE_CONTEXT, null);
```
:::

随后可以在需要时通过 `EntityRenderState#getRenderData` 取回这些数据。辅助方法 `#getRenderDataOrThrow` 和 `#getRenderDataOrDefault` 也可用。

## 层级 {#hierarchy}

和实体本身一样，实体渲染器也有类层级，不过没有那么多层。层级中最重要的类关系如下（红色类是 `abstract`，蓝色类不是）：

```mermaid
graph LR;
    EntityRenderer-->AbstractBoatRenderer;
    EntityRenderer-->AbstractMinecartRenderer;
    EntityRenderer-->ArrowRenderer;
    EntityRenderer-->LivingEntityRenderer;
    LivingEntityRenderer-->ArmorStandRenderer;
    LivingEntityRenderer-->MobRenderer;
    MobRenderer-->AgeableMobRenderer;
    AgeableMobRenderer-->HumanoidMobRenderer;
    LivingEntityRenderer-->AvatarRenderer;
    
    class EntityRenderer,AbstractBoatRenderer,AbstractMinecartRenderer,ArrowRenderer,LivingEntityRenderer,MobRenderer,AgeableMobRenderer,HumanoidMobRenderer red;
    class ArmorStandRenderer,AvatarRenderer blue;
```

- `EntityRenderer`：抽象基类。许多渲染器，尤其几乎所有非生物实体的渲染器，都会直接扩展该类。
- `ArrowRenderer`、`AbstractBoatRenderer`、`AbstractMinecartRenderer`：这些主要为了方便而存在，并作为更具体渲染器的父类使用。
- `LivingEntityRenderer`：用于[生物实体][livingentity]渲染器的抽象基类。直接子类包括 `ArmorStandRenderer` 和 `AvatarRenderer`。
- `ArmorStandRenderer`：不言自明。
- `AvatarRenderer`：用于渲染 avatar，例如玩家。注意，与大多数其他渲染器不同，该类可能同时存在多个实例，并用于不同上下文。
- `MobRenderer`：用于 `Mob` 渲染器的抽象基类。许多渲染器会直接扩展它。
- `AgeableMobRenderer`：用于带幼年变体的 `Mob` 渲染器的抽象基类。这包括带幼年变体的怪物，例如疣猪兽。
- `HumanoidMobRenderer`：用于类人实体渲染器的抽象基类。例如由僵尸和骷髅使用。

与各种实体类一样，选择最适合你用例的类。请注意，这些类中许多都有对应的泛型类型边界；例如，`LivingEntityRenderer` 对 `LivingEntity` 和 `LivingEntityRenderState` 有类型边界。

## 实体模型、层定义与渲染层 {#entity-models-layer-definitions-and-render-layers}

更复杂的实体渲染器，尤其是 `LivingEntityRenderer`，会使用层系统，其中每个层都表示为一个 `RenderLayer`。一个渲染器可以使用多个 `RenderLayer`，渲染器也可以决定在什么时间提交哪些层。例如，鞘翅使用一个独立层，该层独立于穿戴它的 `LivingEntity` 处理。类似地，玩家披风也是一个独立层。

`RenderLayer` 定义了一个 `#submit` 方法，它会提交渲染该层所需的[特性][features]。惊喜吧！和大多数其他 submit 方法一样，你基本上可以在这里提交任何你想要的内容。不过，一个非常常见的用例是在这里提交一个单独的模型，例如用于护甲或类似装备部件。

为此，我们首先需要一个可以提交的模型。我们使用 `Model` 类来完成这件事。`Model` 基本上是一组立方体以及供渲染器使用的关联纹理。它们通常会在实体渲染器构造器第一次创建时静态创建。

:::note
由于我们现在操作的是 `LivingEntityRenderer`，下面的代码会假设 `MyEntity extends LivingEntity` 且 `MyEntityRenderState extends LivingEntityRenderState`，以匹配泛型类型边界。
:::

### 创建实体模型类和层定义 {#creating-an-entity-model-class-and-a-layer-definition}

先从创建实体模型类开始：

```java
public class MyEntityModel extends EntityModel<MyEntityRenderState> {}
```

注意，在上面的示例中，我们直接扩展 `EntityModel`；根据你的用例，使用它的某个子类，甚至直接使用 `Model` 或某个与实体无关的 `Model` 子类，可能更合适。创建新模型时，建议看看最接近你用例的现有模型，然后从那里开始。

接下来，我们创建一个 `LayerDefinition`。`LayerDefinition` 基本上是一组立方体，之后可以烘焙为 `EntityModel`。定义 `LayerDefinition` 看起来大致如下：

```java
public class MyEntityModel extends EntityModel<MyEntityRenderState> {
    // 一个静态方法，我们在其中创建层定义。createBodyLayer() 是
    // 大多数原版模型使用的名称。如果你有多个层，就会有多个这样的静态方法。
    public static LayerDefinition createBodyLayer() {
        // 创建我们的 mesh。
        MeshDefinition mesh = new MeshDefinition();
        // mesh 最初除了 root 之外不包含任何对象；root 是不可见的（尺寸为 0x0x0）。
        PartDefinition root = mesh.getRoot();
        // 添加一个 head 部件。
        PartDefinition head = root.addOrReplaceChild(
            // 部件名称。
            "head",
            // 要添加的 CubeListBuilder。
            CubeListBuilder.create()
                // 纹理中要使用的 UV 坐标。纹理绑定本身会在下文解释。
                // 在这个示例中，我们从 U=10, V=20 开始。
                .texOffs(10, 20)
                // 添加我们的立方体。可以多次调用以添加多个立方体。
                // 这是相对于父部件的。对于 root 部件，则相对于实体位置。
                // 注意 y 轴是反向的，也就是“向上”为减小，“向下”为增大。
                .addBox(
                    // 立方体左上后角，相对于父对象的位置。
                    -5, -5, -5,
                    // 立方体尺寸。
                    10, 10, 10
                )
                // 再次调用 texOffs 和 addBox 以添加另一个立方体。
                .texOffs(30, 40)
                .addBox(-1, -1, -1, 1, 1, 1)
                // addBox() 有各种重载，允许额外操作，
                // 例如纹理镜像、纹理缩放、指定要渲染的方向，
                // 以及对所有立方体应用全局缩放（称为 CubeDeformation）。
                // 此示例使用后者；更多示例请查看各个方法的用法。
                .texOffs(50, 60)
                .addBox(5, 5, 5, 4, 4, 4, CubeDeformation.extend(1.2f)),
            // 应用于 CubeListBuilder 中所有元素的初始定位。除了 PartPose#offset，
            // 还可以使用 PartPose#offsetAndRotation。它可以在多个 PartDefinition 之间复用。
            // 并非所有模型都会使用它。例如，制作自定义护甲层会改用关联的
            // 玩家（或其他类人）渲染器的 PartPose，以便让护甲“贴合”玩家模型。
            PartPose.offset(0, 8, 0)
        );
        // 现在我们可以向任何 PartDefinition 添加子部件，从而创建层级。
        PartDefinition part1 = root.addOrReplaceChild(...);
        PartDefinition part2 = head.addOrReplaceChild(...);
        PartDefinition part3 = part1.addOrReplaceChild(...);
        // 最后，我们从 MeshDefinition 创建 LayerDefinition。
        // 两个整数是纹理的预期尺寸；在我们的示例中是 64x32。
        return LayerDefinition.create(mesh, 64, 32);
    }
}
```

:::tip
[Blockbench][blockbench] 建模程序对创建实体模型很有帮助。为此，在 Blockbench 中创建模型时选择 Modded Entity 选项。

Blockbench 也有一个将模型导出为 `LayerDefinition` 创建方法的选项，可在 `File -> Export -> Export Java Entity` 下找到。
:::

### 注册层定义 {#registering-a-layer-definition}

一旦有了实体层定义，就需要在 `EntityRenderersEvent.RegisterLayerDefinitions` 中注册它。为此，我们需要一个 `ModelLayerLocation`，它本质上充当该层的标识符（记住，一个实体可以有多个层）。

```java
// 我们的 ModelLayerLocation。
public static final ModelLayerLocation MY_LAYER = new ModelLayerLocation(
    // 应当是该层所属实体的名称。
    // 如果该层可用于多个实体，也可以更泛化。
    Identifier.fromNamespaceAndPath("examplemod", "example_entity"),
    // 层本身的名称。实体基础模型应使用 main，
    // 更具体的层则应使用更具描述性的名称（例如 "wings"）。
    "main"
);

@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerLayerDefinitions(EntityRenderersEvent.RegisterLayerDefinitions event) {
    // 在这里添加我们的层。
    event.add(MY_LAYER, MyEntityModel::createBodyLayer);
}
```

### 创建渲染层并烘焙层定义 {#creating-a-render-layer-and-baking-a-layer-definition}

下一步是烘焙层定义。为此，我们先回到实体模型类：

```java
public class MyEntityModel extends EntityModel<MyEntityRenderState> {
    // 将特定模型部件作为字段存储，以供下文使用。
    private final ModelPart head;
    
    // 这里传入的 ModelPart 是我们已烘焙模型的 root。
    // 我们马上会讲到实际烘焙。
    public MyEntityModel(ModelPart root) {
        // super 构造器调用可以选择指定一个 RenderType。
        super(root);
        // 存储 head 部件以供下文使用。
        this.head = root.getChild("head");
    }

    public static LayerDefinition createBodyLayer() {...}

    // 使用这个方法根据渲染状态更新模型旋转、可见性等。如果你更改了
    // EntityModel 超类的泛型参数，该参数类型也会随之变化。
    @Override
    public void setupAnim(MyEntityRenderState state) {
        // 调用 super 将所有值重置为默认值。
        super.setupAnim(state);
        // 更改模型部件。
        head.visible = state.myBoolean();
        head.xRot = state.myXRotation();
        head.yRot = state.myYRotation();
        head.zRot = state.myZRotation();
    }
}
```

现在模型已经能正确接收烘焙后的 `ModelPart`，我们可以创建自己的 `RenderLayer` 子类，并用它来烘焙 `LayerDefinition`，如下所示：

```java
// 泛型参数需要使用你到目前为止在其他地方使用的正确类型。
public class MyRenderLayer extends RenderLayer<MyEntityRenderState, MyEntityModel> {
    private final MyEntityModel model;
    
    // 创建渲染层。renderer 参数必须传给 super。
    // 可以按需添加其他参数。例如，我们需要 EntityModelSet 来进行模型烘焙。
    public MyRenderLayer(MyEntityRenderer renderer, EntityModelSet entityModelSet) {
        super(renderer);
        // 烘焙并存储我们的层定义，使用我们当初注册层定义时的 ModelLayerLocation。
        // 如适用，你也可以用这种方式存储多个模型并在下文使用。
        this.model = new MyEntityModel(entityModelSet.bakeLayer(MY_LAYER));
    }

    @Override
    public void submit(PoseStack poseStack, SubmitNodeCollector collector, int lightCoords, MyEntityRenderState renderState, float yRot, float xRot) {
        // 在这里提交该层的特性。我们已经把实体模型存入字段，你很可能会以某种方式使用它。
        collector
            .order(1) // 我们在稍后的迭代中提交该特性，使它渲染在实体之上
            .submitModel(this.model, renderState, poseStack, ...);
    }
}
```

### 向实体渲染器添加渲染层 {#adding-a-render-layer-to-an-entity-renderer}

最后，为了把所有内容连接起来，我们可以把层添加到渲染器中（如果你还记得，它现在需要是一个生物渲染器），如下所示：

```java
// 将我们的自定义渲染状态类插入为泛型类型。
// 此外，我们需要实现 RenderLayerParent。一些现有渲染器，例如 LivingEntityRenderer，会为你这样做。
public class MyEntityRenderer extends LivingEntityRenderer<MyEntity, MyEntityRenderState, MyEntityModel> {
    public MyEntityRenderer(EntityRendererProvider.Context context) {
        // 对 LivingEntityRenderer 而言，super 构造器需要提供一个“基础”模型和阴影半径。
        super(context, new MyEntityModel(context.bakeLayer(MY_LAYER)), 0.5f);
        // 添加层。从 context 获取 EntityModelSet。出于示例目的，
        // 我们忽略渲染层提交的是“基础”模型这一点；实践中它会是另一个模型。
        this.addLayer(new MyRenderLayer(this, context.getModelSet()));
    }

    @Override
    public MyEntityRenderState createRenderState() {
        return new MyEntityRenderState();
    }

    @Override
    public void extractRenderState(MyEntity entity, MyEntityRenderState state, float partialTick) {
        super.extractRenderState(entity, state, partialTick);
        // 在这里提取你自己的东西，见本文开头。
    }

    @Override
    public void submit(MyEntityRenderState renderState, PoseStack poseStack, SubmitNodeCollector collector, CameraRenderState cameraState) {
        // 调用 super 会自动为你提交该层的特性。
        super.submit(renderState, poseStack, collector, cameraState);
        // 然后，如适用，在这里进行自定义提交。
    }

    // getTextureLocation 是 LivingEntityRenderer 中的抽象方法，我们需要重写它。
    // 纹理路径相对于命名空间，因此必须指定 assets 目录中该命名空间内的确切路径。
    // 在这个示例中，纹理应位于 `assets/examplemod/textures/entity/example_entity.png`。
    // 然后该纹理会被提供给模型并由模型使用。
    @Override
    public Identifier getTextureLocation(MyEntityRenderState state) {
        return Identifier.fromNamespaceAndPath("examplemod", "textures/entity/example_entity.png");
    }
}
```

### 汇总示例 {#all-at-once}

有点多？由于这个系统相当复杂，下面再次列出所有组件，并（几乎）去掉解释：

```java
public class MyEntity extends LivingEntity {...}
```

```java
public class MyEntityRenderState extends LivingEntityRenderState {...}
```

```java
public class MyEntityModel extends EntityModel<MyEntityRenderState> {
    public static final ModelLayerLocation MY_LAYER = new ModelLayerLocation(
            Identifier.fromNamespaceAndPath("examplemod", "example_entity"),
            "main"
    );
    private final ModelPart head;
    
    public MyEntityModel(ModelPart root) {
        super(root);
        this.head = root.getChild("head");
        // ...
    }

    public static LayerDefinition createBodyLayer() {
        MeshDefinition mesh = new MeshDefinition();
        PartDefinition root = mesh.getRoot();
        PartDefinition head = root.addOrReplaceChild(
            "head",
            CubeListBuilder.create().texOffs(10, 20).addBox(-5, -5, -5, 10, 10, 10),
            PartPose.offset(0, 8, 0)
        );
        // ...
        return LayerDefinition.create(mesh, 64, 32);
    }

    @Override
    public void setupAnim(MyEntityRenderState state) {
        super.setupAnim(state);
        // ...
    }
}
```

```java
public class MyRenderLayer extends RenderLayer<MyEntityRenderState, MyEntityModel> {
    private final MyEntityModel model;
    
    public MyRenderLayer(MyEntityRenderer renderer, EntityModelSet entityModelSet) {
        super(renderer);
        this.model = new MyEntityModel(entityModelSet.bakeLayer(MY_LAYER));
    }

    @Override
    public void submit(PoseStack poseStack, SubmitNodeCollector collector, int lightCoords, MyEntityRenderState renderState, float yRot, float xRot) {
        // ...
    }
}
```

```java
public class MyEntityRenderer extends LivingEntityRenderer<MyEntity, MyEntityRenderState, MyEntityModel> {
    public MyEntityRenderer(EntityRendererProvider.Context context) {
        super(context, new MyEntityModel(context.bakeLayer(MY_LAYER)), 0.5f);
        this.addLayer(new MyRenderLayer(this, context.getModelSet()));
    }

    @Override
    public MyEntityRenderState createRenderState() {
        return new MyEntityRenderState();
    }

    @Override
    public void extractRenderState(MyEntity entity, MyEntityRenderState state, float partialTick) {
        super.extractRenderState(entity, state, partialTick);
        // ...
    }

    @Override
    public void submit(MyEntityRenderState renderState, PoseStack poseStack, SubmitNodeCollector collector, CameraRenderState cameraState) {
        super.submit(renderState, poseStack, collector, cameraState);
        // ...
    }

    @Override
    public Identifier getTextureLocation(MyEntityRenderState state) {
        return Identifier.fromNamespaceAndPath("examplemod", "textures/entity/example_entity.png");
    }
}
```

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerLayerDefinitions(EntityRenderersEvent.RegisterLayerDefinitions event) {
    event.add(MyEntityModel.MY_LAYER, MyEntityModel::createBodyLayer);
}

@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerEntityRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerEntityRenderer(MY_ENTITY_TYPE.get(), MyEntityRenderer::new);
}
```

## 修改现有实体渲染器 {#modifying-existing-entity-renderers}

在某些场景中，向现有实体渲染器添加内容是有用的，例如为现有实体渲染额外效果。大多数时候，这会影响生物实体，也就是拥有 `LivingEntityRenderer` 的实体。这使我们可以像这样向实体添加[渲染层][renderlayer]：

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void addLayers(EntityRenderersEvent.AddLayers event) {
    // 向每一种实体类型添加一个层。
    for (EntityType<?> entityType : event.getEntityTypes()) {
        // 获取我们的渲染器。
        EntityRenderer<?, ?> renderer = event.getRenderer(entityType);
        // 检查我们的渲染层是否受该渲染器支持。
        // 如果你想要一个更通用的渲染层，需要使用通配符泛型。
        if (renderer instanceof MyEntityRenderer myEntityRenderer) {
            // 向渲染器添加层。和上面一样，构造一个新的 MyRenderLayer。
            // EntityModelSet 可以通过 #getEntityModels 从事件中获取。
            myEntityRenderer.addLayer(new MyRenderLayer(renderer, event.getEntityModels()));
        }
    }
}
```

对于玩家，需要一些特殊处理，因为实际上可能存在多个玩家渲染器。这些渲染器由事件单独管理。我们可以像这样与它们交互：

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void addPlayerLayers(EntityRenderersEvent.AddLayers event) {
    // 遍历所有可能的玩家模型。
    for (PlayerModelType type : event.getSkins()) {
        // 获取关联的 AvatarRenderer。
        AvatarRenderer<AbstractClientPlayer> playerRenderer = event.getPlayerRenderer(type);
        if (playerRenderer != null) {
            // 向渲染器添加层。这里假设该渲染层
            // 具有合适的泛型以支持玩家和玩家渲染器。
            playerRenderer.addLayer(new MyRenderLayer(playerRenderer, event.getEntityModels()));
        }
    }
}
```

## 动画 {#animations}

Minecraft 通过 `AnimationDefinition` 类为实体模型提供动画系统。NeoForge 添加了一个系统，允许这些实体动画在 JSON 文件中定义，类似于 [GeckoLib][geckolib] 等第三方库。

动画定义在位于 `assets/<namespace>/neoforge/animations/entity/<path>.json` 的 JSON 文件中（因此对于[资源位置][rl] `examplemod:example`，文件会位于 `assets/examplemod/neoforge/animations/entity/example.json`）。动画文件的格式如下：

```json5
{
    // 动画持续时间，以秒为单位。
    "length": 1.5,
    // 动画结束时是否应循环（true）或停止（false）。
    // 可选，默认为 false。
    "loop": true,
    // 要动画化的部件及其动画数据列表。
    "animations": [
        {
            // 要动画化的部件名称。必须匹配你的 LayerDefinition 中定义的某个部件名称（见上文）。
            // 如果有多个匹配项，会选择所执行深度优先搜索中的第一个匹配项。
            "bone": "head",
            // 要更改的值。可用目标见下文。
            "target": "minecraft:rotation",
            // 该部件的关键帧列表。
            "keyframes": [
                {
                    // 关键帧时间戳，以秒为单位。
                    // 应位于 0 和动画长度之间。
                    "timestamp": 0.5,
                    // 关键帧的实际“值”。
                    "target": [22.5, 0, 0],
                    // 要使用的插值方法。可用方法见下文。
                    "interpolation": "minecraft:linear"
                }
            ]
        }
    ]
}
```

:::tip
强烈建议将该系统与 [Blockbench][blockbench] 建模软件结合使用，Blockbench 提供了一个[动画转 JSON 插件][bbplugin]。
:::

然后你可以在模型中像这样使用动画：

```java
public class MyEntityModel extends EntityModel<MyEntityRenderState> {
    // 创建并存储对动画 holder 的引用。
    public static final AnimationHolder EXAMPLE_ANIMATION =
            Model.getAnimation(Identifier.fromNamespaceAndPath("examplemod", "example"));

    // 一个用于持有已烘焙动画的字段
    private final KeyframeAnimation example;

    public MyEntityModel(ModelPart root) {
        // 为模型烘焙动画
        // 传入动画应用到的任何 'ModelPart'
        // 它应覆盖所有被引用的骨骼
        this.example = EXAMPLE_ANIMATION.get().bake(root);
    }
    
    // 其他内容写在这里。
    
    @Override
    public void setupAnim(MyEntityRenderState state) {
        super.setupAnim(state);
        // 其他内容写在这里。
        
        this.example.apply(
            // 从你的 EntityRenderState 获取要使用的动画状态。
            state.myAnimationState,
            // 你的实体年龄，以 tick 为单位。
            state.ageInTicks
        );
        // apply() 的专用版本，为行走动画设计。
        this.example.applyWalk(state.walkAnimationPos, state.walkAnimationSpeed, 1, 1);
        // apply() 的一个版本，只应用动画的第一帧。
        this.example.applyStatic();
    }
}
```

### 关键帧目标 {#keyframe-targets}

NeoForge 开箱即用地添加了以下关键帧目标：

- `minecraft:position`：目标值会被设置为部件的位置值。
- `minecraft:rotation`：目标值会被设置为部件的旋转值。
- `minecraft:scale`：目标值会被设置为部件的缩放值。

可以通过创建新的 `AnimationTarget` 并在 `RegisterJsonAnimationTypesEvent` 中注册它来添加自定义值，如下所示：

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerJsonAnimationTypes(RegisterJsonAnimationTypesEvent event) {
    event.registerTarget(
        // 新目标的名称，用于 JSON 和其他位置。
        Identifier.fromNamespaceAndPath("examplemod", "example"),
        // 要注册的 AnimationTarget。
        new AnimationTarget(...)
    );
}
```

### 关键帧插值 {#keyframe-interpolations}

NeoForge 开箱即用地添加了以下关键帧插值：

- `minecraft:linear`：线性插值。
- `minecraft:catmullrom`：沿 [Catmull-Rom 样条][catmullrom]插值。

可以通过创建新的 `AnimationChannel.Interpolation`（这是一个函数式接口）并在 `RegisterJsonAnimationTypesEvent` 中注册它来添加自定义插值，如下所示：

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerJsonAnimationTypes(RegisterJsonAnimationTypesEvent event) {
    event.registerInterpolation(
        // 新插值的名称，用于 JSON 和其他位置。
        Identifier.fromNamespaceAndPath("examplemod", "example"),
        // 要注册的 AnimationChannel.Interpolation。
        (vector, keyframeDelta, keyframes, currentKeyframe, nextKeyframe, scale) -> {...}
    );
}
```

[bbplugin]: https://www.blockbench.net/plugins/animation_to_json
[blockbench]: https://www.blockbench.net/
[catmullrom]: https://en.wikipedia.org/wiki/Cubic_Hermite_spline#Catmull%E2%80%93Rom_spline
[events]: ../concepts/events.md
[features]: pathname:///docs/rendering/feature
[geckolib]: https://github.com/bernie-g/geckolib
[livingentity]: livingentity.md
[renderlayer]: #creating-a-render-layer-and-baking-a-layer-definition
[rl]: pathname:///docs/misc/identifier
[sides]: ../concepts/sides.md
