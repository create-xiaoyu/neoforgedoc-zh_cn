# 粒子

粒子是视觉效果，通常使用其关联的粒子类型生成。它们可以在客户端和服务端[侧][side]生成；但由于粒子本质上大多是视觉内容，关键部分只存在于物理（以及逻辑）客户端侧。

本文介绍粒子类型和粒子描述的构建与使用。关于更偏渲染侧的信息，请参阅配套的[客户端粒子][clientparticle]文章。

## 注册 `ParticleType` {#registering-particletypes}

粒子使用 `ParticleType` 注册。它们的工作方式类似 `EntityType` 或 `BlockEntityType`：存在一个 `Particle` 类，每个生成出来的粒子都是该类的一个实例；同时也存在 `ParticleType` 类，它保存一些通用信息，并用于注册。`ParticleType` 是一个[注册表][registry]，这意味着我们想像注册其他所有对象一样使用 `DeferredRegister` 注册它们：

```java
public class MyParticleTypes {
    // 假设你的 mod id 是 examplemod
    public static final DeferredRegister<ParticleType<?>> PARTICLE_TYPES =
        DeferredRegister.create(BuiltInRegistries.PARTICLE_TYPE, "examplemod");

    // 添加新粒子类型最简单的方式是复用原版的 SimpleParticleType。
    // 也可以实现自定义 ParticleType，见下文。
    public static final Supplier<SimpleParticleType> MY_QUAD_PARTICLE = PARTICLE_TYPES.register(
        // 粒子类型名称。
        "my_quad_particle",
        // supplier。boolean 参数表示视频设置中的 Particles 选项设为 Minimal 时
        // 是否会影响此粒子类型；大多数原版粒子为 false，
        // 但爆炸、营火烟雾或鱿鱼墨汁等为 true。
        () -> new SimpleParticleType(false)
    );
}
```

:::info
只有在你需要在服务端侧处理粒子时，`ParticleType` 才是必要的。客户端也可以直接使用 `Particle`。
:::

## 自定义 `ParticleType` {#custom-particletypes}

虽然大多数情况下 `SimpleParticleType` 已经足够，但有时需要在服务端侧给粒子附加额外数据。这时就需要自定义 `ParticleType` 以及关联的自定义 `ParticleOptions`。我们先从 `ParticleOptions` 开始，因为实际存储信息的是它：

```java
public class MyParticleOptions implements ParticleOptions {

    // 定义粒子额外信息的 map codec，例如用于命令。
    // 因为我们的类型中没有信息，所以使用 unit map codec；
    // 这对应于在命令中使用空字符串。
    public static final MapCodec<MyParticleOptions> CODEC = MapCodec.unit(new MyParticleOptions());

    // 向网络缓冲区读取和写入信息。
    public static final StreamCodec<ByteBuf, MyParticleOptions> STREAM_CODEC = StreamCodec.unit(new MyParticleOptions());

    // 不需要任何参数，但可以定义粒子工作所需的任意字段。
    public MyParticleOptions() {}

    @Override
    public ParticleType<?> getType() {
        // 返回已注册的粒子类型
    }
}
```

然后，我们在自定义 `ParticleType` 中使用这个 `ParticleOptions` 实现……

```java
public class MyParticleType extends ParticleType<MyParticleOptions> {
    // boolean 参数同样决定是否在较低粒子设置下限制粒子。
    // 更多信息见本文开头附近 MyParticleTypes 类的实现。
    public MyParticleType(boolean overrideLimiter) {
        // 把反序列化器传给 super。
        super(overrideLimiter);
    }

    @Override
    public MapCodec<MyParticleOptions> codec() {
        return MyParticleOptions.CODEC;
    }

    @Override
    public StreamCodec<? super RegistryFriendlyByteBuf, MyParticleOptions> streamCodec() {
        return MyParticleOptions.STREAM_CODEC;
    }
}
```

……并在[注册][registry]时引用它：

```java
public static final Supplier<MyParticleType> MY_CUSTOM_PARTICLE = PARTICLE_TYPES.register(
    "my_custom_particle",
    () -> new MyParticleType(false)
);
```

然后把已注册粒子传入 `ParticleOptions#getType`：

```java
public class MyParticleOptions implements ParticleOptions {

    // ...

    @Override
    public ParticleType<?> getType() {
        return MY_CUSTOM_PARTICLE.get();
    }
}
```

## 粒子描述

粒子描述是位于 `assets/<namespace>/particles` 目录中的 JSON 文件。粒子描述与其关联的[粒子类型][particletype]同名，并由相对于 `assets/<namespace>/textures/particles` 的纹理列表组成。

粒子描述大致如下：

```json5
{
    // 会按顺序播放的纹理列表。必要时会循环。
    // 纹理位置相对于 textures/particle 文件夹。
    "textures": [
        // 指向 `assets/examplemod/textures/particle/my_particle_0.png`
        "examplemod:my_particle_0",
        "examplemod:my_particle_1",
        "examplemod:my_particle_2",
        "examplemod:my_particle_3"
    ]
}
```

在资源重载期间，`ParticleResources` 会加载所有粒子描述，并把纹理缝合进 `TextureAtlas#LOCATION_PARTICLES` 图集。然后，每个描述都会创建一个 `SpriteSet`，其中包含指定的 `TextureAtlasSprite` 列表。

### 使用描述

若要允许[粒子][particle]使用其描述，必须通过[客户端侧][side] [mod 总线][modbus][事件][event] `RegisterParticleProvidersEvent`，把 `ParticleType` 与一个接收 `SpriteSet` 的 [`ParticleProvider`][provider] 关联：

```java
public class MyParticleProvider implements ParticleProvider<SimpleParticleType> {

    private final SpriteSet spriteSet;

    // 接收 `ParticleResources` 提供的 sprite set。
    public MyParticleProvider(SpriteSet spriteSet) {
        this.spriteSet = spriteSet;
    }

    // ...
}

// 位于某个仅客户端事件处理器中

@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerParticleProviders(RegisterParticleProvidersEvent event) {
    // 处理粒子描述时必须使用 #registerSpriteSet。
    event.registerSpriteSet(MyParticleTypes.MY_PARTICLE.get(), MyParticleProvider::new);
}
```

:::warning
如果为某个粒子类型创建了粒子描述，但没有通过 `RegisterParticleProvidersEvent#registerSpriteSet` 关联 `ParticleProvider`，则会记录一条 'Redundant texture list' 消息。
:::

### 数据生成 {#datagen}

粒子定义文件也可以通过扩展 `ParticleDescriptionProvider` 并重写 `#addDescriptions()` 方法来进行 [datagen][datagen]：

```java
public class MyParticleDescriptionProvider extends ParticleDescriptionProvider {
    // 从 `GatherDataEvent.Client` 获取参数。
    public MyParticleDescriptionProvider(PackOutput output) {
        super(output);
    }

    // 假设引用的所有粒子都实际存在。把 "examplemod" 替换为你的 mod id。
    @Override
    protected void addDescriptions() {
        // 添加一个单精灵图粒子定义，文件位于
        // assets/examplemod/textures/particle/my_single_particle.png。
        spriteSet(MyParticleTypes.MY_SINGLE_PARTICLE.get(), Identifier.fromNamespaceAndPath("examplemod", "my_single_particle"));
        // 添加多精灵图粒子定义，使用 vararg 参数。也可接受 iterable。
        spriteSet(MyParticleTypes.MY_MULTI_PARTICLE.get(),
            Identifier.fromNamespaceAndPath("examplemod", "my_multi_particle_0"),
            Identifier.fromNamespaceAndPath("examplemod", "my_multi_particle_1"),
            Identifier.fromNamespaceAndPath("examplemod", "my_multi_particle_2")
        );
        // 上述写法的替代方案：把 "_<index>" 追加到给定基础名称后，并使用给定数量的纹理。
        spriteSet(MyParticleTypes.MY_ALT_MULTI_PARTICLE.get(),
            // 基础名称。
            Identifier.fromNamespaceAndPath("examplemod", "my_multi_particle"),
            // 纹理数量。
            3,
            // 是否反转列表，即从最后一个元素而不是第一个元素开始。
            false
        );
    }
}
```

不要忘记把提供器添加到 `GatherDataEvent.Client`：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(MyParticleDescriptionProvider::new);
}
```

## 生成粒子

回顾前文，服务端只知道 [`ParticleType`][particletype] 和 [`ParticleOption`][options]，而客户端会直接处理由与 `ParticleType` 关联的 `ParticleProvider` 提供的 `Particle`。因此，根据你所在的侧，生成粒子的方式有很大差异。

- **通用代码**：调用 `Level#addParticle` 或 `Level#addAlwaysVisibleParticle`。这是创建所有人都可见的粒子的推荐方式。
- **客户端代码**：使用通用代码方式。或者，用你选择的粒子类创建一个 `new Particle()`，然后用该粒子调用 `Minecraft.getInstance().particleEngine#add(Particle)`。注意，以这种方式添加的粒子只会显示给该客户端，因此其他玩家不可见。
- **服务端代码**：调用 `ServerLevel#sendParticles`。原版 `/particle` 命令使用这种方式。

[clientparticle]: pathname:///docs/rendering/particles
[datagen]: ../index.md#data-generation
[event]: ../../concepts/events.md
[modbus]: ../../concepts/events.md#event-buses
[options]: #custom-particletypes
[particle]: pathname:///docs/rendering/particles
[particletype]: #registering-particletypes
[provider]: pathname:///docs/rendering/particles#particleprovider
[registry]: ../../concepts/registries.md
[side]: ../../concepts/sides.md
