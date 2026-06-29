# 粒子 {#particles}

粒子是用于润色游戏并增加沉浸感的 2D 效果。它们可以在客户端和服务器[侧][side]生成，但由于本质上主要是视觉效果，关键部分只存在于物理（以及逻辑）客户端侧。

## 注册粒子 {#registering-particles}

### `ParticleType`

粒子使用 `ParticleType` 注册。它们的工作方式类似 `EntityType` 或 `BlockEntityType`：存在一个 `Particle` 类，每个生成的粒子都是该类的实例；同时存在一个 `ParticleType` 类，它保存一些通用信息并用于注册。`ParticleType` 是一个[注册表][registry]，这意味着我们会像其他已注册对象一样使用 `DeferredRegister` 注册它们：

```java
public class MyParticleTypes {
    // 假设你的 mod id 是 examplemod
    public static final DeferredRegister<ParticleType<?>> PARTICLE_TYPES =
            DeferredRegister.create(BuiltInRegistries.PARTICLE_TYPE, "examplemod");
    
    // 添加新粒子类型最简单的方式是复用原版的 SimpleParticleType。
    // 也可以实现自定义 ParticleType，见下文。
    public static final Supplier<SimpleParticleType> MY_PARTICLE = PARTICLE_TYPES.register(
            // 粒子类型的名称。
            "my_particle",
            // supplier。boolean 参数表示视频设置中的 Particles 选项被设为 Minimal 时，
            // 是否会影响该粒子类型；大多数原版粒子为 false，
            // 但例如爆炸、营火烟雾或鱿鱼墨汁为 true。
            () -> new SimpleParticleType(false)
    );
}
```

:::info
只有当你需要在服务器侧处理粒子时，`ParticleType` 才是必要的。客户端也可以直接使用 `Particle`。
:::

### `Particle`

`Particle` 是随后被生成到世界中并显示给玩家的对象。虽然你可以扩展 `Particle` 并自行实现内容，但很多情况下扩展 `TextureSheetParticle` 会更好，因为该类提供了动画、缩放等 helper，并且会替你完成实际渲染（如果直接扩展 `Particle`，这些都需要你自己实现）。

`Particle` 的大多数属性由 `gravity`、`lifetime`、`hasPhysics`、`friction` 等字段控制。真正适合自己实现的方法只有两个：`tick` 和 `move`，二者的作用都与名称一致。因此，自定义粒子类通常很短，例如只包含一个设置若干字段、其余交给超类处理的构造函数。一个基础实现大致如下：

```java
public class MyParticle extends TextureSheetParticle {
    private final SpriteSet spriteSet;
    
    // 前四个参数含义很直接。SpriteSet 参数由 ParticleProvider 提供，见下文。
    // 你也可以按需添加额外参数，例如 xSpeed/ySpeed/zSpeed。
    public MyParticle(ClientLevel level, double x, double y, double z, SpriteSet spriteSet) {
        super(level, x, y, z);
        this.spriteSet = spriteSet;
        this.gravity = 0; // 我们的粒子现在会悬浮在半空中，因为为什么不呢。
    }
    
    @Override
    public void tick() {
        // 为当前粒子年龄设置 sprite，即推进动画。
        setSpriteFromAge(spriteSet);
        // 让 super 处理后续移动。需要时可以替换为你自己的移动逻辑。
        // 如果你只想修改内置移动，也可以重写 move()。
        super.tick();
    }
}
```

### `ParticleProvider`

接下来，粒子类型必须注册一个 `ParticleProvider`。`ParticleProvider` 是一个仅客户端类，负责通过 `createParticle` 方法实际创建我们的 `Particle`。虽然这里可以包含更复杂的代码，但许多粒子 provider 都像下面这样简单：

```java
// ParticleProvider 的泛型类型必须匹配该 provider 对应的粒子类型。
public class MyParticleProvider implements ParticleProvider<SimpleParticleType> {
    // 一组粒子 sprite。
    private final SpriteSet spriteSet;
    
    // 注册函数会传入 SpriteSet，因此我们接收并保存它以供后续使用。
    public MyParticleProvider(SpriteSet spriteSet) {
        this.spriteSet = spriteSet;
    }
    
    // 魔法就在这里发生。每次调用此方法时，我们都会返回一个新粒子！
    // 第一个参数的类型匹配传给父接口的泛型类型。
    @Override
    public Particle createParticle(SimpleParticleType type, ClientLevel level,
            double x, double y, double z, double xSpeed, double ySpeed, double zSpeed) {
        // 我们不使用 type 和速度，并把其他内容全部传入。你当然可以按需使用它们。
        return new MyParticle(level, x, y, z, spriteSet);
    }
}
```

随后，你的粒子 provider 必须通过[客户端侧][side][模组总线][modbus][事件][event] `RegisterParticleProvidersEvent` 与粒子类型关联：

```java
@SubscribeEvent // 只在物理客户端的模组事件总线上
public static void registerParticleProviders(RegisterParticleProvidersEvent event) {
    // 注册 provider 有多种方式，区别在于第二个参数提供的函数式类型不同。
    // 例如，#registerSpriteSet 表示 Function<SpriteSet, ParticleProvider<?>>：
    event.registerSpriteSet(MyParticleTypes.MY_PARTICLE.get(), MyParticleProvider::new);
    // 其他方法包括 #registerSprite，它本质上是 Supplier<TextureSheetParticle>，
    // 以及 #registerSpecial，它映射到 Supplier<Particle>。更多信息见该事件的源码。
}
```

### 粒子定义 {#particle-definitions}

最后，我们必须将粒子类型与纹理关联起来。类似于物品与物品模型关联的方式，我们会把粒子类型与所谓的粒子定义（或粒子描述）关联起来。粒子定义是位于 `assets/<namespace>/particles` 目录中的 JSON 文件，文件名与粒子类型相同（因此对于上面的示例就是 `my_particle.json`）。粒子定义 JSON 格式如下：

```json5
{
  // 按顺序播放的纹理列表。必要时会循环。
  // 纹理位置相对于 textures/particle 文件夹。
  "textures": [
    "examplemod:my_particle_0",
    "examplemod:my_particle_1",
    "examplemod:my_particle_2",
    "examplemod:my_particle_3"
  ]
}
```

请注意，只有在使用 sprite set 粒子时才需要粒子定义文件。单 sprite 粒子会直接映射到 `assets/<namespace>/textures/particle/<particle_name>.png` 的纹理文件，而 special particle provider 无论如何都可以做你想做的任何事。

:::danger
如果 sprite set 粒子工厂列表和粒子定义文件不匹配，也就是存在没有对应粒子工厂的粒子描述，或反过来存在没有对应粒子描述的粒子工厂，就会抛出异常！
:::

### 数据生成 {#datagen}

粒子定义文件也可以通过扩展 `ParticleDescriptionProvider` 并重写 `#addDescriptions()` 方法来[数据生成][datagen]：

```java
public class MyParticleDescriptionProvider extends ParticleDescriptionProvider {
    // 从 GatherDataEvent 获取参数。
    public AMParticleDefinitionsProvider(PackOutput output, ExistingFileHelper existingFileHelper) {
        super(output, existingFileHelper);
    }

    // 假设所有引用的粒子实际存在。将 "examplemod" 替换为你的 mod id。
    @Override
    protected void addDescriptions() {
        // 添加一个单 sprite 粒子定义，文件位于
        // assets/examplemod/textures/particle/my_single_particle.png。
        sprite(MyParticleTypes.MY_SINGLE_PARTICLE.get(), new ResourceLocation("examplemod", "my_single_particle"));
        // 添加一个多 sprite 粒子定义，使用可变参数。也可接受列表。
        spriteSet(MyParticleTypes.MY_MULTI_PARTICLE.get(),
                new ResourceLocation("examplemod", "my_multi_particle_0"),
                new ResourceLocation("examplemod", "my_multi_particle_1"),
                new ResourceLocation("examplemod", "my_multi_particle_2")
        );
        // 上述内容的替代写法：把 "_<index>" 追加到给定基础名称后，生成给定数量的纹理。
        spriteSet(MyParticleTypes.MY_ALT_MULTI_PARTICLE.get(),
                // 基础名称。
                new ResourceLocation("examplemod", "my_multi_particle"),
                // 纹理数量。
                3,
                // 是否反转列表，即从最后一个元素而不是第一个元素开始。
                false
        );
    }
}
```

不要忘记把 provider 添加到 `GatherDataEvent`：

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    DataGenerator generator = event.getGenerator();
    PackOutput output = generator.getPackOutput();
    ExistingFileHelper existingFileHelper = event.getExistingFileHelper();

    // 这里还有其他 provider
    generator.addProvider(
            event.includeClient(),
            new MyParticleDescriptionProvider(output, existingFileHelper)
    );
}
```

### 自定义 `ParticleType` {#custom-particletypes}

虽然大多数情况下 `SimpleParticleType` 足够使用，但有时需要在服务器侧为粒子附加额外数据。这时就需要自定义 `ParticleType` 以及关联的自定义 `ParticleOptions`。我们先从 `ParticleOptions` 开始，因为信息实际存储在这里：

```java
public class MyParticleOptions implements ParticleOptions {
    // 不需要任何参数，但可以定义粒子工作所需的任何字段。
    public MyParticleOptions() {}
    
    @Override
    public void writeToNetwork(FriendlyByteBuf buf) {
        // 将你的自定义信息写入给定缓冲区。
    }

    @Override
    public String writeToString() {
        // 返回自定义信息的字符串化版本，供命令使用。
        // 此类型中没有任何信息，因此返回空字符串。
        return "";
    }
    
    // 要使用的反序列化器对象。稍后会讨论如何使用它。
    public static final ParticleOptions.Deserializer<MyParticleOptions> DESERIALIZER =
        new ParticleOptions.Deserializer<MyParticleOptions>() {
            public MyParticleOptions fromCommand(ParticleType<MyParticleOptions> type, StringReader reader)
                    throws CommandSyntaxException {
                // 你可以使用给定 StringReader 反序列化内容，
                // 并在需要时把它们传给你的 particle options 对象。
                return new MyParticleOptions();
            }
            
            public MyParticleOptions fromNetwork(ParticleType<MyParticleOptions> type, FriendlyByteBuf buf) {
                // 与上面类似，从给定缓冲区反序列化任何所需信息。
                return new MyParticleOptions();
            }
        };
}
```

然后，我们在自定义 `ParticleType` 中使用这个 `ParticleOptions` 实现……

```java
public class MyParticleType extends ParticleType<MyParticleOptions> {
    // boolean 参数同样决定是否在较低粒子设置下限制粒子。
    // 更多信息见本文开头附近 MyParticleTypes 类的实现。
    public MyParticleType(boolean overrideLimiter) {
        // 将反序列化器传给 super。
        super(overrideLimiter, MyParticleOptions.DESERIALIZER);
    }
    
    // Mojang 正在让粒子类型向 codec 迁移，因此旧反序列化器方式预计很快会消失。
    // 我们定义自己的 codec，然后在 codec() 方法中返回它。由于示例没有用于序列化的参数，
    // 因此使用空的 unit codec。更多信息请参阅 Codecs 文章。
    public static final Codec<MyParticleOptions> CODEC = Codec.unit(new MyParticleOptions());
    
    @Override
    public Codec<MyParticleOptions> codec() {
        return CODEC;
    }
}
```

……并在注册期间引用它：

```java
public static final Supplier<MyParticleType> MY_CUSTOM_PARTICLE = PARTICLE_TYPES.register(
        "my_custom_particle",
        () -> new MyParticleType(false));
```

## 生成粒子 {#spawning-particles}

回顾一下前文，服务器只知道 `ParticleType` 和 `ParticleOption`，而客户端会直接使用由关联到 `ParticleType` 的 `ParticleProvider` 提供的 `Particle`。因此，根据你所在的侧不同，生成粒子的方式差别很大。

- **通用代码**：调用 `Level#addParticle` 或 `Level#addAlwaysVisibleParticle`。这是创建所有人都能看到的粒子的首选方式。
- **客户端代码**：使用通用代码方式。或者，使用你选择的粒子类创建 `new Particle()`，并调用 `Minecraft.getInstance().particleEngine#add(Particle)` 添加该粒子。请注意，以这种方式添加的粒子只会显示给该客户端，因此其他玩家不可见。
- **服务器代码**：调用 `ServerLevel#sendParticles`。原版的 `/particle` 命令会使用它。

[datagen]: ../index.md#data-generation
[event]: ../../concepts/events.md
[modbus]: ../../concepts/events.md#event-buses
[registry]: ../../concepts/registries.md
[side]: ../../concepts/sides.md
