---
sidebar_position: 1
---
# 注册表

注册是将模组对象（例如[物品][item]、[方块][block]、实体等）加入游戏认知范围的过程。注册非常重要，因为如果没有注册，游戏根本不会知道这些对象，从而导致难以解释的行为和崩溃。

简单来说，注册表是对一个映射的包装，这个映射会将注册名（见下文）映射到已注册对象，后者通常称为注册表条目。注册名在同一个注册表中必须唯一，但同一个注册名可以出现在多个注册表中。最常见的例子是方块（位于 `BLOCKS` 注册表）拥有相同注册名的物品形态（位于 `ITEMS` 注册表）。

每个已注册对象都有一个唯一名称，称为注册名。该名称表示为 [`Identifier`][identifier]。例如，泥土方块的注册名是 `minecraft:dirt`，僵尸的注册名是 `minecraft:zombie`。模组对象当然不会使用 `minecraft` 命名空间；它们会改用自己的模组 ID。

## 原版与模组 {#vanilla-vs-modded}

为了理解 NeoForge 注册表系统中的一些设计决策，我们先看看 Minecraft 是如何做这件事的。这里以方块注册表为例，因为大多数其他注册表都以类似方式工作。

注册表通常注册[单例][singleton]。这意味着所有注册表条目都只存在一次。例如，你在游戏中看到的所有石头方块实际上都是同一个石头方块，只是显示了很多次。如果你需要石头方块，可以通过引用已注册的方块实例来获取它。

Minecraft 在 `Blocks` 类中注册所有方块。通过 `register` 方法调用 `Registry#register()`，其中第一个参数是位于 `BuiltInRegistries.BLOCK` 的方块注册表。所有方块注册完成后，Minecraft 会基于方块列表执行各种检查，例如自检，确认所有方块都加载了模型。

这一切能够工作的主要原因是 `Blocks` 足够早地被 Minecraft 类加载。模组不会被 Minecraft 自动类加载，因此需要变通方案。

## 注册方法 {#methods-for-registering}

NeoForge 提供两种注册对象的方式：`DeferredRegister` 类和 `RegisterEvent`。请注意，前者是对后者的包装，推荐使用前者以避免错误。

### `DeferredRegister` {#deferredregister}

我们先创建自己的 `DeferredRegister`：

```java
public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(
        // 我们想要使用的注册表。
        // Minecraft 的注册表可在 BuiltInRegistries 中找到，NeoForge 的注册表可在 NeoForgeRegistries 中找到。
        // 模组也可以添加自己的注册表；请参考对应模组的文档或源码来查找它们。
        BuiltInRegistries.BLOCK,
        // 我们的模组 id。
        ExampleMod.MOD_ID
);
```

随后，我们可以使用以下方法之一，将注册表条目作为 static final 字段添加进去（有关 `new Block()` 中应添加哪些参数，请参阅[方块一文][block]）：

```java
public static final DeferredHolder<Block, Block> EXAMPLE_BLOCK_1 = BLOCKS.register(
        // 我们的注册名。
        "example_block",
        // 我们想要注册的对象的 supplier。
        () -> new Block(...)
);

public static final DeferredHolder<Block, SlabBlock> EXAMPLE_BLOCK_2 = BLOCKS.register(
        // 我们的注册名。
        "example_block",
        // 一个创建我们想要注册的对象的函数，
        // 其参数是作为 Identifier 的注册名。
        registryName -> new SlabBlock(...)
);
```

`DeferredHolder<R, T extends R>` 类保存我们的对象。类型参数 `R` 是我们要注册到的注册表类型（在本例中是 `Block`）。类型参数 `T` 是 supplier 的类型。由于第一个示例中我们直接注册了一个 `Block`，因此第二个参数提供 `Block`。如果我们要注册 `Block` 的子类对象，例如 `SlabBlock`（如第二个示例所示），则应在这里提供 `SlabBlock`。

`DeferredHolder<R, T extends R>` 是 `Supplier<T>` 的子类。需要已注册对象时，可以调用 `DeferredHolder#get()`。`DeferredHolder` 扩展 `Supplier` 这一事实也允许我们将字段类型写成 `Supplier`。这样，上面的代码块就会变成：

```java
public static final Supplier<Block> EXAMPLE_BLOCK_1 = BLOCKS.register(
        // 我们的注册名。
        "example_block",
        // 我们想要注册的对象的 supplier。
        () -> new Block(...)
);

public static final Supplier<SlabBlock> EXAMPLE_BLOCK_2 = BLOCKS.register(
        // 我们的注册名。
        "example_block",
        // 一个创建我们想要注册的对象的函数，
        // 其参数是作为 Identifier 的注册名。
        registryName -> new SlabBlock(...)
);
```

:::note
请注意，有少数地方明确要求 `Holder` 或 `DeferredHolder`，而不会接受任意 `Supplier`。如果你需要这两者之一，最好根据需要将 `Supplier` 的类型改回 `Holder` 或 `DeferredHolder`。
:::

最后，由于整个系统是对注册表事件的包装，我们需要告诉 `DeferredRegister` 按需将自己附加到注册表事件：

```java
// 这是我们的模组构造函数
public ExampleMod(IEventBus modBus) {
    //highlight-next-line
    ExampleBlocksClass.BLOCKS.register(modBus);
    // 这里还有其他内容
}
```

:::info
`DeferredRegister` 为方块、物品、数据组件和实体分别提供了专门变体，并附带辅助方法：[`DeferredRegister.Blocks`][defregblocks]、[`DeferredRegister.Items`][defregitems]、[`DeferredRegister.DataComponents`][defregcomp] 和 [`DeferredRegister.Entities`][defregentity]。
:::

### `RegisterEvent` {#registerevent}

`RegisterEvent` 是注册对象的第二种方式。这个[事件][event]会为每个注册表触发，触发时间在模组构造函数之后（因为 `DeferredRegister` 正是在那里注册内部事件处理器），并在配置加载之前。`RegisterEvent` 在模组事件总线上触发。

```java
@SubscribeEvent // 在模组事件总线上
public static void register(RegisterEvent event) {
    event.register(
            // 这是注册表的注册表键。
            // 对于原版注册表，从 BuiltInRegistries 获取；
            // 对于 NeoForge 注册表，从 NeoForgeRegistries.Keys 获取。
            BuiltInRegistries.BLOCK,
            // 在这里注册你的对象。
            registry -> {
                registry.register(Identifier.fromNamespaceAndPath(MODID, "example_block_1"), new Block(...));
                registry.register(Identifier.fromNamespaceAndPath(MODID, "example_block_2"), new Block(...));
                registry.register(Identifier.fromNamespaceAndPath(MODID, "example_block_3"), new Block(...));
            }
    );
}
```

## 查询注册表 {#querying-registries}

有时，你会遇到想要通过给定 ID 获取已注册对象的情况。或者，你想获取某个已注册对象的 ID。由于注册表基本上是从 ID（`Identifier`）到不同对象的映射，也就是可逆映射，因此这两种操作都可行：

```java
BuiltInRegistries.BLOCK.getValue(Identifier.fromNamespaceAndPath("minecraft", "dirt")); // 返回泥土方块
BuiltInRegistries.BLOCK.getKey(Blocks.DIRT); // 返回资源位置 "minecraft:dirt"

// 假设 ExampleBlocksClass.EXAMPLE_BLOCK.get() 是一个 id 为 "yourmodid:example_block" 的 Supplier<Block>
BuiltInRegistries.BLOCK.getValue(Identifier.fromNamespaceAndPath("yourmodid", "example_block")); // 返回示例方块
BuiltInRegistries.BLOCK.getKey(ExampleBlocksClass.EXAMPLE_BLOCK.get()); // 返回资源位置 "yourmodid:example_block"
```

如果你只是想检查某个对象是否存在，也可以这样做，不过只能通过键检查：

```java
BuiltInRegistries.BLOCK.containsKey(Identifier.fromNamespaceAndPath("minecraft", "dirt")); // true
BuiltInRegistries.BLOCK.containsKey(Identifier.fromNamespaceAndPath("create", "brass_ingot")); // 只有安装 Create 时才为 true
```

如最后一个示例所示，这可用于任意模组 ID，因此是检查另一个模组中的某个物品是否存在的完美方式。

最后，我们也可以遍历注册表中的所有条目，遍历键或遍历条目均可（条目使用 Java 的 `Map.Entry` 类型）：

```java
for (Identifier id : BuiltInRegistries.BLOCK.keySet()) {
    // ...
}
for (Map.Entry<ResourceKey<Block>, Block> entry : BuiltInRegistries.BLOCK.entrySet()) {
    // ...
}
```

:::note
查询操作始终使用原版 `Registry`，而不是 `DeferredRegister`。这是因为 `DeferredRegister` 只是注册辅助工具。
:::

:::danger
查询操作只有在注册完成后使用才是安全的。**注册仍在进行时，绝不要查询注册表！**
:::

## 自定义注册表 {#custom-registries}

自定义注册表允许你指定额外系统，让你的模组的附属模组可以接入。例如，如果你的模组添加了法术，你可以把法术做成注册表，从而允许其他模组向你的模组添加法术，而不需要你再做其他事情。它还允许你自动完成某些事情，例如同步条目。

我们先创建[注册表键][resourcekey]和注册表本身：

```java
// 这里使用法术作为注册表示例，不涉及法术实际是什么的任何细节（因为这并不重要）。
// 当然，所有法术相关内容都可以且应该替换成你的注册表实际代表的内容。
public static final ResourceKey<Registry<Spell>> SPELL_REGISTRY_KEY = ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath("yourmodid", "spells"));
public static final Registry<YourRegistryContents> SPELL_REGISTRY = new RegistryBuilder<>(SPELL_REGISTRY_KEY)
        // 如果你想启用整数 id 同步，用于网络。
        // 这些只应在网络上下文中使用，例如数据包或纯网络相关的 NBT 数据。
        .sync(true)
        // 默认键。类似方块中的 minecraft:air。这是可选的。
        .defaultKey(Identifier.fromNamespaceAndPath("yourmodid", "empty"))
        // 实际上会限制最大数量。通常不推荐，但在网络等场景中可能有意义。
        .maxId(256)
        // 构建注册表。
        .create();
```

然后，在 `NewRegistryEvent` 中将它们注册到根注册表，告诉游戏该注册表存在：

```java
@SubscribeEvent // 在模组事件总线上
public static void registerRegistries(NewRegistryEvent event) {
    event.register(SPELL_REGISTRY);
}
```

现在，你可以像使用其他注册表一样，通过 `DeferredRegister` 和 `RegisterEvent` 注册新的注册表内容：

```java
public static final DeferredRegister<Spell> SPELLS = DeferredRegister.create(SPELL_REGISTRY, "yourmodid");
public static final Supplier<Spell> EXAMPLE_SPELL = SPELLS.register("example_spell", () -> new Spell(...));

// 或者：
@SubscribeEvent // 在模组事件总线上
public static void register(RegisterEvent event) {
    event.register(SPELL_REGISTRY_KEY, registry -> {
        registry.register(Identifier.fromNamespaceAndPath("yourmodid", "example_spell"), () -> new Spell(...));
    });
}
```

## 数据包注册表 {#datapack-registries}

数据包注册表（也称为动态注册表，或按其主要用途称为世界生成注册表）是一种特殊注册表，它会在世界加载时从[数据包][datapack] JSON（因此得名）中加载数据，而不是在游戏启动时加载。默认数据包注册表最典型地包括大多数世界生成注册表，以及少数其他注册表。

数据包注册表允许通过 JSON 文件指定其内容。这意味着不需要代码（除了你不想自己编写 JSON 文件时使用的[数据生成][datagen]）。每个数据包注册表都有关联的 [`Codec`][codec]，用于序列化；每个注册表的 ID 决定其数据包路径：

- Minecraft 的数据包注册表使用 `data/yourmodid/registrypath` 格式（例如 `data/yourmodid/worldgen/biome`，其中 `worldgen/biome` 是注册表路径）。
- 所有其他数据包注册表（NeoForge 或模组添加的）使用 `data/yourmodid/registrynamespace/registrypath` 格式（例如 `data/yourmodid/neoforge/biome_modifier`，其中 `neoforge` 是注册表命名空间，`biome_modifier` 是注册表路径）。

可以从 `RegistryAccess` 获取数据包注册表。在服务端，可通过调用 `ServerLevel#registryAccess()` 取得这个 `RegistryAccess`；在客户端，可通过 `Minecraft.getInstance().getConnection()#registryAccess()` 取得（后者只有在你实际连接到世界时才有效，否则 connection 为 null）。这些调用的结果随后可像其他注册表一样用于获取特定元素，或遍历内容。

### 自定义数据包注册表 {#custom-datapack-registries}

自定义数据包注册表不需要构造 `Registry`。相反，它只需要一个注册表键，以及至少一个用于（反）序列化其内容的 [`Codec`][codec]。继续沿用前面的法术示例，将法术注册表注册为数据包注册表大致如下：

```java
public static final ResourceKey<Registry<Spell>> SPELL_REGISTRY_KEY = ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath("yourmodid", "spells"));

@SubscribeEvent // 在模组事件总线上
public static void registerDatapackRegistries(DataPackRegistryEvent.NewRegistry event) {
    event.dataPackRegistry(
            // 注册表键。
            SPELL_REGISTRY_KEY,
            // 注册表内容的 codec。
            Spell.CODEC,
            // 注册表内容的网络 codec。通常与普通 codec 相同。
            // 可以是普通 codec 的缩减变体，省略客户端不需要的数据。
            // 可以为 null。若为 null，注册表条目完全不会同步到客户端。
            // 可以省略，这在功能上等价于传递 null（会调用一个带两个参数的方法重载，
            // 并将 null 传递给普通的三参数方法）。
            Spell.CODEC,
            // 一个 consumer，通过 RegistryBuilder 配置构造出的注册表。
            // 可以省略，这在功能上等价于传递 builder -> {}。
            builder -> builder.maxId(256)
    );
}
```

### 数据包注册表的数据生成 {#data-generation-for-datapack-registries}

由于手写所有 JSON 文件既繁琐又容易出错，NeoForge 提供了一个[数据提供器][datagenindex]来为你生成 JSON 文件。这既适用于内置数据包注册表，也适用于你自己的数据包注册表。

首先，我们创建一个 `RegistrySetBuilder` 并向其中添加条目（一个 `RegistrySetBuilder` 可以保存多个注册表的条目）：

```java
new RegistrySetBuilder()
    .add(Registries.CONFIGURED_FEATURE, bootstrap -> {
        // 通过 bootstrap 上下文注册配置特性（见下文）
    })
    .add(Registries.PLACED_FEATURE, bootstrap -> {
        // 通过 bootstrap 上下文注册放置特性（见下文）
    });
```

`bootstrap` lambda 参数才是我们实际用于注册对象的内容。它的类型是 `BootstrapContext`。要注册对象，我们调用它的 `#register`，如下所示：

```java
// 我们对象的资源键。
public static final ResourceKey<ConfiguredFeature<?, ?>> EXAMPLE_CONFIGURED_FEATURE = ResourceKey.create(
    Registries.CONFIGURED_FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_configured_feature")
);

new RegistrySetBuilder()
    .add(Registries.CONFIGURED_FEATURE, bootstrap -> {
        bootstrap.register(
            // 我们的配置特性的资源键。
            EXAMPLE_CONFIGURED_FEATURE,
            // 实际的配置特性。
            new ConfiguredFeature<>(Feature.ORE, new OreConfiguration(...))
        );
    })
    .add(Registries.PLACED_FEATURE, bootstrap -> {
        // ...
    });
```

如果需要，`BootstrapContext` 也可用于从另一个注册表中查找条目：

```java
public static final ResourceKey<ConfiguredFeature<?, ?>> EXAMPLE_CONFIGURED_FEATURE = ResourceKey.create(
    Registries.CONFIGURED_FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_configured_feature")
);
public static final ResourceKey<PlacedFeature> EXAMPLE_PLACED_FEATURE = ResourceKey.create(
    Registries.PLACED_FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_placed_feature")
);

new RegistrySetBuilder()
    .add(Registries.CONFIGURED_FEATURE, bootstrap -> {
        bootstrap.register(EXAMPLE_CONFIGURED_FEATURE, ...);
    })
    .add(Registries.PLACED_FEATURE, bootstrap -> {
        HolderGetter<ConfiguredFeature<?, ?>> otherRegistry = bootstrap.lookup(Registries.CONFIGURED_FEATURE);
        bootstrap.register(EXAMPLE_PLACED_FEATURE, new PlacedFeature(
            otherRegistry.getOrThrow(EXAMPLE_CONFIGURED_FEATURE), // 获取配置特性
            List.of() // 放置发生时无操作 - 替换为你自己的放置参数
        ));
    });
```

最后，我们在实际的数据提供器中使用 `RegistrySetBuilder`，并将该数据提供器注册到事件：

```java
@SubscribeEvent // 在模组事件总线上
public static void onGatherData(GatherDataEvent.Client event) {
    // 将生成的注册表对象添加到当前 lookup provider，以供
    // 其他数据生成使用。
    event.createDatapackRegistryObjects(
        // 用于生成数据的注册表集合构建器。
        new RegistrySetBuilder().add(...),
        // （可选）一个 biconsumer，接收加载对象所需的任何条件，
        // 这些对象与资源键关联
        conditions -> {
            conditions.accept(resourceKey, condition);
        },
        // （可选）我们正在为其生成条目的模组 id 集合
        // 默认提供当前模组容器的模组 id。
        Set.of("yourmodid")
    );

    // 你可以通过调用某个 `#create*` 方法，或通过 `#getLookupProvider`
    // 获取实际 lookup，来使用包含生成条目的 lookup provider
    // ...
}
```

[block]: ../blocks/index.md
[blockentity]: ../blockentities/index.md
[codec]: ../datastorage/codecs.md
[datagen]: #data-generation-for-datapack-registries
[datagenindex]: ../resources/index.md#data-generation
[datapack]: ../resources/index.md#data
[defregblocks]: ../blocks/index.md#deferredregisterblocks-helpers
[defregcomp]: ../items/datacomponents.md#creating-custom-data-components
[defregentity]: pathname:///docs/entities#entitytype
[defregitems]: ../items/index.md#deferredregisteritems
[event]: events.md
[item]: ../items/index.md
[identifier]: pathname:///docs/misc/identifier
[resourcekey]: pathname:///docs/misc/identifier#resourcekeys
[singleton]: https://en.wikipedia.org/wiki/Singleton_pattern
