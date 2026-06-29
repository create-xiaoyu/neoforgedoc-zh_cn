---
sidebar_position: 1
---

# 资源元数据

`.mcmeta` 文件扩展名可以为游戏中的任何 assets 或 data 对象保存 JSON 元数据。它们最常用于定义包的信息以及纹理的应用方式；不过，也可以在任意文件名末尾添加 `.mcmeta` 来为其添加元数据（例如，`apple.png` 的资源元数据文件为 `apple.png.mcmeta`）。

:::note
虽然数据包中的 JSON 对象可以拥有资源元数据，但这些元数据不会被使用，因为元数据本身就可以放在 JSON 文件内。
:::

## 元数据段

JSON 元数据对象会被拆分为多个段，其中键表示段类型，值是该段的数据。在代码库中，这称为 `MetadataSectionType`，它接收 `String` 键以及用于序列化该值的 [`Codec`][codec]。

原版和 NeoForge 当前提供以下元数据段：

| 段                               | 类                                                            | 位于                    | 用途                                                         |
|:--------------------------------:|:-------------------------------------------------------------:|:-----------------------:|:-------------------------------------------------------------|
| `pack`                           | `PackMetadataSection`                                         | `pack.mcmeta`           | [包信息][pack]                                               |
| `features`                       | `FeatureFlagsMetadataSection`                                 | `pack.mcmeta`           | [启用实验性功能][features]                                   |
| `filter`                         | `ResourceFilterSection`                                       | `pack.mcmeta`           | 过滤在此包之后应用的包中的文件                               |
| `overlays` / `neoforge:overlays` | `OverlayMetadataSection` / `GeneratingOverlayMetadataSection` | `pack.mcmeta`           | 在给定条件下覆盖到主包上的子包                               |
| `language`                       | `LanguageMetadataSection`                                     | `pack.mcmeta`           | 额外语言，仅用于资源包                                       |
| `animation`                      | `AnimationMetadataSection`                                    | `.png.mcmeta`（纹理）   | [动画图集纹理][animation]                                    |
| `gui`                            | `GuiMetadataSection`                                          | `.png.mcmeta`（纹理）   | [GUI 精灵图纹理][texture]                                    |
| `texture`                        | `TextureMetadataSection`                                      | `.png.mcmeta`（纹理）   | [纹理][texture]                                              |
| `villager`                       | `VillagerMetadataSection`                                     | `.png.mcmeta`（纹理）   | 村民帽子可见性                                               |

:::note
主 mod 的 `pack.mcmeta` 不需要 `PackMetadataSection`，因为 NeoForge 会合成生成它。不过，通过 [`AddPackFindersEvent` mod 总线事件][events]添加的任何捆绑包都需要它。
:::

获取元数据段中的数据需要访问从 `ResourceManager` 得到的文件 `Resource`，调用 `Resource#metadata` 获取 `ResourceMetadata`，随后使用 `MetadataSectionType` 调用 `ResourceMetadata#getSection`。

```java
// 对某个 `ResourceManager` resourceManager

// 获取最上层资源的元数据
Optional<AnimationMetadataSection> waterStillMetadata = resourceManager.getResource(
    // 标识符必须指定到底层资源文件的精确路径。
    Identifier.fromNamespaceAndPath("minecraft", "textures/block/water_still.png")
).flatMap(resource -> {
    try {
        // 如果存在，则获取该资源的元数据；否则返回空 optional。
        return resource.metadata().getSection(AnimationMetadataSection.TYPE);
    } catch (IOException e) {
        // 如果尝试读取元数据文件时抛出异常。
        return Optional.empty();
    }
});

// 获取该标识符下每个资源的元数据
List<AnimationMetadataSection> waterStillsMetadata = resourceManager.getResourceStack(
    // 标识符必须指定到底层资源文件的精确路径。
    Identifier.fromNamespaceAndPath("minecraft", "textures/block/water_still.png")
).map(resource -> {
    try {
        // 如果存在，则获取该资源的元数据；否则返回空 optional。
        return resource.metadata().getSection(AnimationMetadataSection.TYPE);
    } catch (IOException e) {
        // 如果尝试读取元数据文件时抛出异常。
        return Optional.empty();
    }
}).filter(Optional::isPresent).map(Optional::get);
```

客户端的 `ResourceManager` 可以通过 `Minecraft#getResourceManager` 获取。另一方面，服务端不会在 `MinecraftServer#reloadResources` 之外暴露 `ResourceManager`。唯一的使用方式是把它作为 `PreparableReloadListener` 的一部分。

### 自定义段

自定义元数据段只需要创建对象、用于序列化和反序列化该对象的 `Codec`，以及用于从 `mcmeta` 读取的 `MetadataSectionType`。

```java
public record ExampleMetadataSection(String value) {
    public static final Codec<ExampleMetadataSection> CODEC = Codec.STRING.xmap(ExampleMetadataSection::new, ExampleMetadataSection::value);

    public static final MetadataSectionType<ExampleMetadataSection> TYPE = new MetadataSectionType<>(
        // .mcmeta 中该段的键，应以你的 mod id 为前缀。
        "examplemod:example_section",
        // 用于序列化和反序列化该段数据的 codec。
        CODEC
    );
}
```

有了这些之后，就可以把元数据段添加到某个对象的 `.mcmeta` 中：

```json5
// 位于 'assets/examplemod/textures/block/example_block.png.mcmeta'
{
    "examplemod:example_section": "Hello world!"
}
```

然后就可以像其他任何元数据段一样使用该类型获取它。

## 数据生成

原版通过 `PackMetadataGenerator` 为 `pack.mcmeta` 提供数据生成。任何其他文件的元数据都需要自定义 `DataProvider`。

<a id="packmetadatagenerator"></a>

### `PackMetadataGenerator`

`PackMetadataGenerator` 用于为 mod 或其捆绑的子包生成 `pack.mcmeta`。元数据段通过 `add` 方法添加，该方法接收 `MetadataSectionType` 及其值。`PackMetadataGenerator` 还提供 `forFeaturePack`，用于生成带有 `PackMetadataSection` 以及可选 `FeatureFlagsMetadataSection` 的 `pack.mcmeta`：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(PackMetadataGenerator::new)
        // 可以链式调用多个 `add`。
        .add(
            // 要添加的元数据段。
            LanguageMetadataSection.TYPE,
            // 元数据段的值。
            Map.of(
                "hello_world",
                new LanguageInfo(
                    "Programmer's Land",
                    "Hello world!",
                    false
                )
            )
        );
}
```

### 其他资源元数据

其他文件上的资源元数据需要自定义 `DataProvider`：

```java
public class ResourceMetadataProvider implements DataProvider {

    private final PackOutput output;
    private final Map<Path, ResourceMetadata> metadata;

    public ResourceMetadataProvider(PackOutput output) {
        this.output = output;
        this.metadata = new HashMap<>();
    }

    protected void add() {
        // 在这里添加元数据。
        this.textureMetadata(Identifier.fromNamespaceAndPath(
            "examplemod", "block/example_texture"
        ))
            // 可以链式调用多个 `add`。
            .add(
                // 要添加的元数据段。
                TextureMetadataSection.TYPE
                // 元数据段的值。
                new TextureMetadataSection(
                    true, TextureMetadataSection.DEFAULT_CLAMP, MipmapStrategy.AUTO, TextureMetadataSection.DEFAULT_ALPHA_CUTOFF_BIAS
                )
            ).add(
                ExampleMetadataSection.TYPE,
                new ExampleMetadataSection("Hello world!")
            );
    }

    protected ResourceMetadata textureMetadata(Identifier resource) {
        return this.metadata(
            PackOutput.Target.RESOURCE_PACK,
            "textures",
            resource.withSuffix(".png")
        );
    }

    protected ResourceMetadata metadata(PackOutput.Target type, String directory, Identifier resource) {
        return this.metadata.computeIfAbsent(
            this.output.createPathProvider(type, directory).file(resource, "mcmeta"),
            p -> new ResourceMetadata()
        );
    }

    @Override
    public CompletableFuture<?> run(CachedOutput cache) {
        Executor executor = Util.backgroundExecutor().forName("serializeMetadata");
        return CompletableFuture.allOf(
            this.metadata.entrySet().stream().map(entry -> CompletableFuture.runAsync(() -> {
                    JsonObject result = new JsonObject();
                    entry.getValue().sections().forEach((type, data) -> result.add(type, data.get()));
                    return result;
                }, executor).thenComposeAsync(json -> DataProvider.saveStable(cache, json, entry.getKey()), executor)
            ).toArray(CompletableFuture[]::new)
        );
    }

    @Override
    public final String getName() {
        return "Resource Metadata";
    }

    public record ResourceMetadata(Map<String, Supplier<JsonElement>> sections) {

        public ResourceMetadata() {
            this(new HashMap<>());
        }

        public <T> ResourceMetadata add(MetadataSectionType<T> type, T value) {
            this.sections.put(type.name(), () -> type.codec().encodeStart(JsonOps.INSTANCE, value).getOrThrow(IllegalArgumentException::new).getAsJsonObject());
            return this;
        }
    }
}
```

然后可以把它添加到 `GatherDataEvent`：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(ResourceMetadataProvider::new);
}
```

[animation]: client/textures.md#animated-textures
[codec]: ../datastorage/codecs.md
[events]: ../concepts/events.md
[features]: ../advanced/featureflags.md#feature-packs
[pack]: index.md#packmcmeta
[texture]: client/textures.md#texture-metadata
