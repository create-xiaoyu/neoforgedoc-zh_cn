# 客户端粒子

粒子是用于润色游戏并增加沉浸感的视觉效果。由于它们本质上大多是视觉内容，关键部分只存在于物理（以及逻辑）客户端[端][side]。

本文覆盖粒子的渲染相关方面。有关通常用于生成粒子的粒子类型，以及可指定粒子 sprite 的粒子描述的更多信息，请参阅配套的[粒子类型][particletype]文章。

## `Particle` 类 {#the-particle-class}

`Particle` 定义了世界中生成并显示给玩家的内容在客户端上的表示。大多数属性和基础物理由 `gravity`、`lifetime`、`hasPhysics`、`friction` 等字段控制。通常重写的只有两个方法：`tick` 和 `move`，二者的作用与名称完全一致。因此，大多数自定义粒子通常很短，只包含一个设置所需字段的构造器，并偶尔重写这两个方法。

构造粒子最常见的两种方法，是继承 `SingleQuadParticle` 的某个实现（例如 `SimpleAnimatedParticle`），它会把面向视线的纹理 blit 到屏幕上；或者直接继承 `Particle`，这会给予对提交用于渲染的[特性][features]的完全控制。

## 单个 Quad {#a-single-quad}

扩展 `SingleQuadParticle` 的粒子会把带有某个图集 sprite 的单个 quad 绘制到屏幕上。该类提供了许多辅助功能，从设置粒子大小（通过 `quadSize` 字段或 `scale` 方法）到给纹理染色（通过 `setColor` 和 `setAlpha`）。不过，关于 quad 粒子最重要的两件事，是用作纹理的 `TextureAtlasSprite`，以及该 sprite 从哪里获取并通过 `SingleQuadParticle.Layer` 渲染。

首先，`TextureAtlasSprite` 会传入构造器，可以直接传入它本身，也更可能传入表示其生命周期内纹理的 `SpriteSet`。初始时，sprite 会设置到受保护的 `sprite` 字段上，但可以在 `tick` 期间分别调用 `setSprite` 或 `setSpriteFromAge` 更新。

:::tip
如果在粒子构造器中更新了 `age` 或 `lifetime` 字段，应调用 `setSpriteFromAge` 来显示合适的纹理。
:::

然后，在[特性提交流程][features]期间，`SingleQuadParticle.Layer` 会决定使用哪个图集，以及用于把 quad 绘制到屏幕上的管线。原版默认提供六个层：

| 层 | 纹理图集 | 用途 |
|:--:|:--------:|:-----|
| `OPAQUE_TERRAIN` | 方块 | 使用无透明方块纹理的粒子 |
| `TRANSLUCENT_TERRAIN` | 方块 | 使用带透明方块纹理的粒子 |
| `OPAQUE_ITEMS` | 物品 | 使用无透明物品纹理的粒子 |
| `TRANSLUCENT_ITEMS` | 物品 | 使用带透明物品纹理的粒子 |
| `OPAQUE` | 粒子 | 无透明粒子 |
| `TRANSLUCENT` | 粒子 | 带透明粒子 |

为了方便，如果使用原版层之一，可以调用 `SingleQuadParticle.Layer#bySprite` 并传入纹理，以确定你的粒子应位于哪个层。

自定义层可以通过调用构造器轻松创建。

```java
public class MyQuadParticle extends SingleQuadParticle {

    public static final SingleQuadParticle.Layer EXAMPLE_LAYER = new SingleQuadParticle.Layer(
        // 粒子是否会拥有不完全不透明的纹理。
        true,
        // 用于获取 sprite 的纹理图集。
        // 这应匹配 `TextureAtlasSprite#atlasLocation`。
        TextureAtlas.LOCATION_PARTICLES,
        // 用于绘制粒子的渲染管线。
        // 自定义渲染管线应基于 `RenderPipelines#PARTICLE_SNIPPET`，
        // 以指定可用 uniform 和 sampler。
        RenderPipelines.WEATHER_DEPTH_WRITE
    );

    private final SpriteSet spriteSet;

    // 前四个参数不言自明。
    // sprite set 或 atlas sprite 通常通过 provider 提供，见下文。
    // 可以按需添加额外参数，例如 xSpeed/ySpeed/zSpeed。
    public MyQuadParticle(ClientLevel level, double x, double y, double z, SpriteSet spriteSet) {
        // 在构造器中设置初始 sprite
        super(level, x, y, z, spriteSet.first());
        this.spriteSet = spriteSet;
        this.gravity = 0; // 我们的粒子现在漂浮在半空中，因为为什么不呢。
    }

    @Override
    public void tick() {
        // 让 super 处理移动。
        // 如有需要，可以替换为你自己的移动逻辑。
        // 如果只想修改内置移动，也可以重写 move()。
        super.tick();

        // 为当前粒子年龄设置 sprite，也就是推进动画。
        this.setSpriteFromAge(this.spriteSet);
    }

    @Override
    protected abstract SingleQuadParticle.Layer getLayer() {
        // 设置用于获取和提交纹理的层。
        return EXAMPLE_LAYER;
    }
}
```

:::warning
其 `SingleQuadParticle.Layer` 使用 `TextureAtlas#LOCATION_PARTICLES` 的粒子必须有关联的[粒子描述][description]。否则，粒子所需纹理不会添加到图集中。
:::

## 粒子组和渲染状态 {#particle-groups-and-render-states}

如果粒子需要比 quad 更复杂的东西，那么它需要自己的 `ParticleGroup<P>`，其中 `P` 是 `Particle` 的类型。`ParticleGroup` 负责 ticking 一组已定义的 `Particle` 子集，并在 `Particle#isAlive` 返回 false 后移除它们。每个组最多可排队 16,384 个粒子，满时会驱逐最旧的粒子。

```java
// 假设我们有以下粒子类
public class ComplexParticle extends Particle {

    // 你不需要使用这些字段或存储这些值。
    // 要渲染什么以及获取哪些合适数据，
    // 都由你决定。
    private final Model.Simple model;
    private final SpriteId sprite;

    public ComplexParticle(ClientLevel level, double x, double y, double z) {
        super(level, x, y, z);
        this.model = StandingSignRenderer.createSignModel(
            Minecraft.getInstance().getEntityModels(), WoodType.OAK, PlainSignBlock.Attachment.GROUND
        );
        this.sprite = Sheets.getSignSprite(WoodType.OAK);
    }

    public Model.Simple model() {
        return this.model;
    }

    public SpriteId sprite() {
        return this.sprite;
    }
}

// 可以像这样创建基础粒子组
public class ComplexParticleGroup extends ParticleGroup<ComplexParticle> {

    public ComplexParticleGroup(ParticleEngine engine) {
        super(engine);
    }

    // ...
}
```

一旦 `Particle` 已添加到 `ParticleGroup`，它会在[特性提交][features]期间通过 `ParticleGroup#extractRenderState` 被提取到 `ParticleGroupRenderState`。`ParticleGroupRenderState` 是一种混合体，既是包含已提取粒子的渲染状态，也是提交粒子元素进行渲染的处理器（通过 `#submit`）。

```java
// 粒子组渲染状态
public record ComplexParticleRenderState(List<ComplexParticleRenderState.Entry> entries) implements ParticleGroupRenderState {

    // 每个 entry 表示组中的一个粒子
    public record Entry(Model.Simple model, SpriteId sprite, PoseStack pose) {}

    @Override
    public void submit(SubmitNodeCollector collector, CameraRenderState camera) {
        // 提交要渲染的粒子元素
        for (ComplexParticleRenderState.Entry entry : this.entries) {
            collector.submitModel(...);
        }
    }
}

// 在组中...
public class ComplexParticleGroup extends ParticleGroup<ComplexParticle> {

    // ...

    @Override
    public ParticleGroupRenderState extractRenderState(Frustum frustum, Camera camera, float partialTickTime) {
        // 从粒子提取渲染状态
        List<ComplexParticleRenderState.Entry> entries = new ArrayList<>();

        for (ComplexParticle particle : this.particles) {
            PoseStack pose = new PoseStack();
            pose.pushPose();
            pose.mulPose(camera.rotation());
            entries.add(new ComplexParticleRenderState.Entry(particle.model(), particle.sprite(), pose));
        }

        return new ComplexParticleRenderState(entries);
    }
}
```

单独来看，`Particle` 不知道自己属于哪个 `ParticleGroup`，`ParticleEngine` 也不知道该组存在。这些都通过 `ParticleRenderType` 连接在一起：它是组的唯一标识符。`ParticleRenderType` 通过[客户端][side][模组总线][modbus][事件][event] `RegisterParticleGroupsEvent` 连接到 `ParticleGroup`。然后，`Particle` 可以通过把 `Particle#getGroup` 设置为创建的类型来使用该组。

```java
// 创建渲染类型
// 传入的字符串应为字符串化的 `Identifier`
public static final ParticleRenderType COMPLEX = new ParticleRenderType("examplemod:complex");

@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerParticleProviders(RegisterParticleGroupsEvent event) {
    // 将渲染类型连接到粒子组
    event.register(COMPLEX, ComplexParticleGroup::new);
}

public class ComplexParticle extends Particle {

    // ...

    @Override
    public ParticleRenderType getGroup() {
        // 告诉粒子使用粒子组渲染
        return COMPLEX;
    }
}
```

## `ParticleProvider` {#particleprovider}

为某个粒子类型创建粒子后，必须通过 `ParticleProvider` 链接粒子类型。`ParticleProvider` 是仅客户端类，负责通过 `createParticle` 从 `ParticleEngine` 真正创建我们的 `Particle`。虽然这里可以包含更复杂的代码，但许多粒子 provider 都像这样简单：

```java
// ParticleProvider 的泛型类型必须匹配该 provider 所对应的粒子类型。
public class MyQuadParticleProvider implements ParticleProvider<SimpleParticleType> {

    // 一组粒子 sprite。
    private final SpriteSet spriteSet;

    // 注册函数会传入 SpriteSet，因此我们接收它并存储以供后续使用。
    // 如果你的粒子不需要 SpriteSet，可以省略此构造器。
    public MyParticleProvider(SpriteSet spriteSet) {
        this.spriteSet = spriteSet;
    }

    // 这里就是魔法发生的地方。每次调用此方法时，我们都会返回一个新粒子！
    // 第一个参数的类型匹配传给 super interface 的泛型类型。
    @Override
    @Nullable
    public Particle createParticle(SimpleParticleType particleType, ClientLevel level, double x, double y, double z, double xd, double yd, double zd, RandomSource random
    ) {
        // 我们不使用类型、速度增量或引擎 random。
        return new MyQuadParticle(level, x, y, z, this.spriteSet);
    }
}
```

随后，必须在[客户端][side][模组总线][modbus][事件][event] `RegisterParticleProvidersEvent` 中，把你的粒子 provider 与粒子类型关联：

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerParticleProviders(RegisterParticleProvidersEvent event) {
    // 注册 provider 有多种方式，它们的区别在于第二个参数提供的函数类型。
    // 例如，#registerSpriteSet 表示 Function<SpriteSet, ParticleProvider<?>>：
    event.registerSpriteSet(MyParticleTypes.MY_QUAD_PARTICLE.get(), MyQuadParticleProvider::new);

    // 另一方面，#registerSpecial 映射到 ParticleProvider<?>。
    // 如果 sprite 不是从粒子描述获得的，应使用它。
}
```

:::warning
如果使用 `registerSpriteSet`，则粒子类型也必须有关联的[粒子描述][description]。否则，会抛出异常并提示它“Failed to load description”。
:::

[description]: ../resources/client/particles.md
[event]: ../concepts/events.md
[features]: feature.md
[modbus]: ../concepts/events.md#event-buses
[particletype]: ../resources/client/particles.md
[registry]: ../concepts/registries.md#methods-for-registering
[side]: ../concepts/sides.md
