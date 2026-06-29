# 流编解码器 {#stream-codec}

Stream codec 是一种序列化工具，用于描述对象应如何存储到流中，以及如何从流（例如缓冲区）中读取。Stream codec 主要由原版的[网络系统][networking]用于同步数据。

:::info
由于 stream codec 与 [codec][codecs] 大致类似，本页采用了相同的格式，以展示它们之间的相似之处。
:::

## 使用 Stream Codec {#using-stream-codecs}

Stream codec 分别使用 `StreamCodec#encode` 和 `StreamCodec#decode` 将对象编码到某个流中，或从流中解码对象。`encode` 接收流和要编码到流中的对象。`decode` 接收流并返回解码后的对象。通常，该流是 `ByteBuf`、`FriendlyByteBuf` 或 `RegistryFriendlyByteBuf`。

```java
// 令 exampleStreamCodec 表示一个 StreamCodec<ExampleJavaObject>
// 令 exampleObject 是一个 ExampleJavaObject
// 令 buffer 是一个 RegistryFriendlyByteBuf

// 将 Java 对象编码进缓冲区流
exampleStreamCodec.encode(buffer, exampleObject);

// 从缓冲区流读取 Java 对象
ExampleJavaObject obj = exampleStreamCodec.decode(buffer);
```

:::note
除非你正在手动处理缓冲区对象，否则通常永远不会直接调用 `encode` 和 `decode`。
:::

## 现有 Stream Codec {#existing-stream-codecs}

### `ByteBufCodecs`

`ByteBufCodecs` 包含某些基本类型和对象的 codec 静态实例。

| Stream Codec   | Java 类型     |
|----------------|---------------|
| `BOOL`         | `Boolean`     |
| `BYTE`         | `Byte`        |
| `SHORT`        | `Short`       |
| `INT`          | `Integer`     |
| `LONG`         | `Long`        |
| `FLOAT`        | `Float`       |
| `DOUBLE`       | `Double`      |
| `BYTE_ARRAY`   | `byte[]`\*    |
| `LONG_ARRAY`   | `long[]`      |
| `STRING_UTF8`  | `String`\*\*  |
| `TAG`          | `Tag`         |
| `COMPOUND_TAG` | `CompoundTag` |
| `VECTOR3F`     | `Vector3fc`   |
| `QUATERNIONF`  | `Quaternionfc`|
| `GAME_PROFILE` | `GameProfile` |

\* `byte[]` 可以通过 `ByteBufCodecs#byteArray` 限制为特定数量的值。

\*\* `String` 可以通过 `ByteBufCodecs#stringUtf8` 限制为特定数量的字符。

此外，还有一些静态实例会使用不同方法编码和解码基本类型与对象。

#### 无符号短整型 {#unsigned-shorts}

`UNSIGNED_SHORT` 是 `SHORT` 的替代项，表示应将其视为无符号数。由于 Java 中的数字是有符号的，无符号 short 会以 `Integer` 形式发送和接收，并屏蔽掉高两字节。

#### 可变大小数字 {#variable-sized-number}

`VAR_INT` 和 `VAR_LONG` 是 stream codec，其中值会尽可能以较小形式编码。它通过一次编码七位，并使用最高位作为是否还有更多此数字数据的标记来实现。对于整数，0 到 2^28-1 之间的数字会以小于或等于一个 integer 字节数的长度发送；对于 long，0 到 2^56-1 之间的数字会以小于或等于一个 long 字节数的长度发送。如果你的数字值通常位于这个范围内，并且通常靠近较低端，则应使用这些可变 stream codec。

:::note
`VAR_INT` 和 `VAR_LONG` 分别是 `INT` 和 `LONG` 的替代项。
:::

#### 可信标签 {#trusted-tags}

`TRUSTED_TAG` 和 `TRUSTED_COMPOUND_TAG` 分别是 `TAG` 和 `COMPOUND_TAG` 的变体。与 `TAG` 和 `COMPOUND_TAG` 的 2MiB 限制相比，它们在解码标签时拥有无限堆预算。可信标签 stream codec 理想情况下只应在发往客户端的数据包中使用，例如原版用于[方块实体数据包][blockentity]和[实体数据序列化器][entity]的做法。

如果应使用不同限制，可以通过 `ByteBufCodecs#tagCodec` 或 `#compoundTagCodec` 传入具有给定大小的 `NbtAccounter`。也可以使用 `#optionalTagCodec` 获取包裹在 optional 中的 `Tag`。

#### 宽松 JSON {#lenient-json}

`ByteBufCodecs#lenientJson` 处理任意 `JsonElement`，允许多个浮点描述符，例如 `nan` 或 `infinite`，也允许多个顶级对象。它接收 JSON 可拥有的最大大小。

### 原版与 NeoForge {#vanilla-and-neoforge}

Minecraft 和 NeoForge 为经常编码和解码的对象定义了许多 stream codec。示例包括用于 `ResourceLocation` 的 `ResourceLocation#STREAM_CODEC`，或用于 `ChunkPos` 的 `NeoForgeStreamCodecs#CHUNK_POS`。

大多数 stream codec 可以在对象类本身，或在 `StreamCodec`、`ByteBufCodecs`、`NeoForgeStreamCodecs` 中找到。

## 创建 Stream Codec {#creating-stream-codecs}

可以创建 stream codec，以便将任何对象写入流或从流中读取。本说明会将流聚焦为缓冲区，因为这是它的主要用途。

Stream codec 有两个泛型：`B` 表示缓冲区，`V` 表示对象值。`B` 通常是三种类型之一：`ByteBuf`、`FriendlyByteBuf`、`RegistryFriendlyByteBuf`，它们相互继承。`FriendlyByteBuf` 添加了 Minecraft 专用的读写方法，而 `RegistryFriendlyByteBuf` 提供对注册表列表及其对象的访问。

构造 stream codec 时，`B` 应是尽可能不具体的缓冲区类型。例如，`ResourceLocation` 以字符串形式发送。由于普通 `ByteBuf` 支持字符串，其类型应为 `StreamCodec<ByteBuf, ResourceLocation>`。`FriendlyByteBuf` 包含写入 `ChunkPos` 的方法，因此其类型应为 `StreamCodec<FriendlyByteBuf, ChunkPos>`。`Item` 需要访问注册表，因此其类型应为 `StreamCodec<RegistryFriendlyByteBuf, Item>`。

大多数接收 stream codec 的方法会为缓冲区类型查找 `? super B`，这意味着如果缓冲区类型是 `RegistryFriendlyByteBuf`，上述三个示例都可以使用。

### 成员编码器 {#member-encoders}

`StreamMemberEncoder` 是 `StreamEncoder` 的替代项，其中被编码对象在前，缓冲区在后。通常在被编码对象包含将自身写入缓冲区的实例方法时使用。可以通过调用 `StreamCodec#ofMember` 使用 `StreamMemberEncoder` 创建 `StreamCodec`。

```java
// 要为其创建 stream codec 的某个对象
public class ExampleObject {
    
    // 普通构造函数
    public ExampleObject(String arg1, int arg2, boolean arg3) { /* ... */ }

    // stream decoder 引用
    public ExampleObject(ByteBuf buffer) { /* ... */ }

    // stream encoder 引用
    public void encode(ByteBuf buffer) { /* ... */ }
}

// stream codec 会是这样
public static StreamCodec<ByteBuf, ExampleObject> STREAM_CODEC =
    StreamCodec.ofMember(ExampleObject::encode, ExampleObject::new);
```

### 组合 {#composites}

Stream codec 可以通过 `StreamCodec#composite` 读写对象。每个组合 stream codec 都定义一组 stream codec 和 getter，它们会按提供顺序读写。`composite` 最多有十二个参数的重载。

`composite` 中每两个参数表示用于读写字段的 stream codec，以及从对象中获取待编码字段的 getter。最后一个参数是解码时用于创建对象新实例的函数。

```java
// 要为其创建 stream codec 的对象
public record SimpleExample(String arg1, int arg2, boolean arg3) {}
public record RegistryExample(double arg1, Holder<Item> arg2) {}

// stream codec
public static final StreamCodec<ByteBuf, SimpleExample> SIMPLE_STREAM_CODEC =
    StreamCodec.composite(
        // stream codec 和 getter 对
        ByteBufCodecs.STRING_UTF8, SimpleExample::arg1,
        ByteBufCodecs.VAR_INT, SimpleExample::arg2,
        ByteBufCodecs.BOOL, SimpleExample::arg3,
        SimpleExample::new
    );

// 由于这里有 holder，所以使用 RegistryFriendlyByteBuf
public static final StreamCodec<RegistryFriendlyByteBuf, RegistryExample> REGISTRY_STREAM_CODEC =
    StreamCodec.composite(
        // 注意这里可以使用 ByteBuf stream codec
        ByteBufCodecs.DOUBLE, RegistryExample::arg1,
        ByteBufCodecs.holderRegistry(Registries.ITEM), RegistryExample::arg2,
        RegistryExample::new
    );
```

### 转换器 {#transformers}

可以使用映射方法，将 stream codec 转换为等价或部分等价的表示。两个映射方法作用于值，一个映射方法作用于缓冲区。

`map` 方法使用两个函数转换值：一个函数将当前类型转换为新类型，另一个函数将新类型转换回当前类型。这类似于 [codec 转换器][transformers]。

```java
public static final StreamCodec<ByteBuf, ResourceLocation> STREAM_CODEC = 
    ByteBufCodecs.STRING_UTF8.map(
        // String -> ResourceLocation
        ResourceLocation::new,
        // ResourceLocation -> String
        ResourceLocation::toString
    );
```

`apply` 方法使用 `StreamCodec.CodecOperation` 转换值。`StreamCodec.CodecOperation` 接收当前类型的 stream codec，并返回新类型的 stream codec。它们通常会包装 `map`，或接收辅助方法。

```java
public static final StreamCodec<ByteBuf, List<ResourceLocation>> STREAM_CODEC =
    ResourceLocation.STREAM_CODEC.apply(ByteBufCodecs.list());
```

`mapStream` 方法使用一个函数转换缓冲区，该函数接收新缓冲区类型并返回当前缓冲区类型。这个方法应很少使用，因为大多数使用 stream codec 的方法都不需要改变缓冲区类型。

```java
public static final StreamCodec<RegistryFriendlyByteBuf, Integer> STREAM_CODEC =
    ByteBufCodecs.VAR_INT.mapStream(buffer -> (ByteBuf) buffer);
```

### Unit {#unit}

如果某个 stream codec 提供代码中的值，并且编码时不写入任何内容，可以使用 `StreamCodec#unit` 表示。如果不应跨网络同步任何信息，这会很有用。

:::warning
Unit stream codec 要求任何被编码对象都必须匹配指定的 unit；否则会抛出错误。因此，所有对象都必须具有某种 `equals` 实现，使其对 unit 对象返回 true，或者编码时始终提供传给该 stream codec 的实例。
:::

```java
public static final StreamCodec<ByteBuf, Item> UNIT_STREAM_CODEC =
    StreamCodec.unit(Items.AIR);
```

### 延迟初始化 {#lazy-initialized}

有时，stream codec 可能依赖在构造它时尚不存在的数据。在这些情况下，可以使用 `NeoForgeStreamCodecs#lazy`，让 stream codec 在首次读写时构造自身。该方法接收一个提供 stream codec 的 supplier。

```java
public static final StreamCodec<ByteBuf, Item> LAZY_STREAM_CODEC = 
    NeoForgeStreamCodecs.lazy(
        () -> StreamCodec.unit(Items.AIR)
    );
```

### 集合 {#collections}

可以通过 `collection` 从对象 stream codec 生成集合的 stream codec。`collection` 接收一个构造空集合的 `IntFunction`、对象的 stream codec，以及可选最大大小。

```java
public static final StreamCodec<ByteBuf, Set<BlockPos>> COLLECTION_STREAM_CODEC =
    ByteBufCodecs.collection(
        HashSet::new, // 构造具有指定容量的 set
        BlockPos.STREAM_CODEC,
        256 // 该 set 最多只能有 256 个元素
    );
```

也可以通过 `StreamCodec#apply` 指定 `collection` 的另一个重载。

```java
public static final StreamCodec<ByteBuf, Set<BlockPos>> COLLECTION_STREAM_CODEC =
    BlockPos.STREAM_CODEC.apply(
        ByteBufCodecs.collection(HashSet::new)
    );
```

基于 List 的集合也可以通过 `StreamCodec#apply` 指定，方式是调用带可选最大大小的 `ByteBufCodecs#list`。

```java
public static final StreamCodec<ByteBuf, List<BlockPos>> LIST_STREAM_CODEC =
    BlockPos.STREAM_CODEC.apply(
        // 该 list 最多只能有 256 个元素
        ByteBufCodecs.list(256)
    );
```

### Map {#map}

可以通过 `ByteBufCodecs#map` 使用两个 stream codec，为键和值对象的 map 生成 stream codec。该函数还接收一个构造空 map 的 `IntFunction`，以及可选最大大小。

```java
public static final StreamCodec<ByteBuf, Map<String, BlockPos>> MAP_STREAM_CODEC =
    ByteBufCodecs.map(
        HashMap::new, // 构造具有指定容量的 map
        ByteBufCodecs.STRING_UTF8,
        BlockPos.STREAM_CODEC,
        256 // 该 map 最多只能有 256 个元素
    );
```

### Either {#either}

可以通过 `ByteBufCodecs#either` 从两个 stream codec 生成用于两种不同读写方式的 stream codec，以读写某个对象数据。该方法会先读写一个布尔值，分别表示是否读写第一个或第二个 stream codec。

```java
public static final StreamCodec<ByteBuf, Either<Integer, String>> EITHER_STREAM_CODEC = 
    ByteBufCodecs.either(
        ByteBufCodecs.VAR_INT,
        ByteBufCodecs.STRING_UTF8
    );
```

### ID 映射器 {#id-mapper}

大多数情况下，当跨网络发送双方都存在的对象信息时，会发送一个表示 ID 的整数。用 ID 表示对象可以减少需要跨网络同步的信息量。枚举和注册表都会使用这种方式。

`ByteBufCodecs#idMapper` 提供了发送对象 ID 的便利方式。它可以接收两个函数，分别将对象转换为 int 以及反向转换；也可以接收一个 `IdMap`。

```java
// 对于某个枚举
public enum ExampleIdObject {
    ;

    // 获取 Id -> Enum
    public static final IntFunction<ExampleIdObject> BY_ID = 
        ByIdMap.continuous(
            ExampleIdObject::getId,
            ExampleIdObject.values(),
            ByIdMap.OutOfBoundsStrategy.ZERO
    );
    
    ExampleIdObject(int id) { /* ... */ }
}

// stream codec 会是这样
public static final StreamCodec<ByteBuf, ExampleIdObject> ID_STREAM_CODEC =
    ByteBufCodecs.idMapper(ExampleIdObject.BY_ID, ExampleIdObject::getId);
```

### Optional {#optional}

可以通过向 `ByteBufCodecs#optional` 提供 stream codec，生成用于发送 `Optional` 包裹值的 stream codec。该方法会先读写一个布尔值，表示是否读写该对象。

```java
public static final StreamCodec<RegistryFriendlyByteBuf, Optional<DataComponentType<?>>> OPTIONAL_STREAM_CODEC =
    DataComponentType.STREAM_CODEC.apply(ByteBufCodecs::optional);
```

### 注册表对象 {#registry-objects}

注册表对象可以使用三种方法之一跨网络发送：`registry`、`holderRegistry` 或 `holder`。每种方法都接收一个表示注册表对象所在注册表的 `ResourceKey`。

:::warning
自定义注册表必须通过调用 `RegistryBuilder#sync` 并将值设为 `true` 来使其可同步。否则，编码器会抛出异常。
:::

`registry` 和 `holderRegistry` 分别返回注册表对象，或 holder 包裹的注册表对象。这些方法会发送表示注册表对象的 ID。

```java
// 注册表对象
public static final StreamCodec<RegistryFriendlyByteBuf, Item> VALUE_STREAM_CODEC =
    ByteBufCodecs.registry(Registries.ITEM);

// 注册表对象的 Holder
public static final StreamCodec<RegistryFriendlyByteBuf, Holder<Item>> HOLDER_STREAM_CODEC =
    ByteBufCodecs.holderRegistry(Registries.ITEM);
```

`holder` 返回 holder 包裹的注册表对象。该方法会发送表示注册表对象的 ID；如果提供的 `Holder` 是直接引用，则会发送注册表对象本身。为此，`holder` 还接收注册表对象的 stream codec。

```java
public static final StreamCodec<RegistryFriendlyByteBuf, Holder<SoundEvent>> STREAM_CODEC =
    ByteBufCodecs.holder(
        Registries.SOUND_EVENT, SoundEvent.DIRECT_STREAM_CODEC
    );
```

:::note
对于未同步的自定义注册表，只有当 holder 不是 direct 时，`holder` 才会抛出异常。
:::

### Holder 集合 {#holder-sets}

可以使用 `holderSet` 发送标签或 holder 包裹注册表对象的集合。它接收一个表示注册表对象所在注册表的 `ResourceKey`。

```java
public static final StreamCodec<RegistryFriendlyByteBuf, HolderSet<Item>> HOLDER_SET_STREAM_CODEC =
    ByteBufCodecs.holderSet(Registries.ITEM);
```

### 递归 {#recursive}

有时，对象可能会将同类型对象作为字段引用。例如，如果存在隐藏效果，`MobEffectInstance` 会接收一个可选的 `MobEffectInstance`。在这种情况下，可以使用 `StreamCodec#recursive`，将 stream codec 作为创建 stream codec 的函数的一部分提供。

```java
// 定义我们的递归对象
public record RecursiveObject(Optional<RecursiveObject> inner) { /* ... */ }

public static final StreamCodec<ByteBuf, RecursiveObject> RECURSIVE_CODEC = StreamCodec.recursive(
    recursedStreamCodec -> StreamCodec.composite(
        recursedStreamCodec.apply(ByteBufCodecs::optional),
        RecursiveObject::inner,
        RecursiveObject::new
    )
);
```

### 分派 {#dispatch}

Stream codec 可以拥有子 stream codec，根据某个指定类型来解码特定对象。这通常与表示类型的注册表对象一起使用，例如用于 `ParticleOptions` 的 `ParticleType`，或用于 `Stat` 的 `StatType`。

分派 stream codec 会先尝试读写类型对象。之后，当前对象会使用该方法中提供的某个函数进行读写。第一个 `Function` 接收当前对象并获取类型，用于写入该值。第二个 `Function` 接收类型对象并获取当前对象的 `StreamCodec`，用于读取该值。

```java
// 定义我们的对象
public abstract class ExampleObject {

    // 定义用于指定编码对象类型的方法
    public abstract StreamCodec<? super RegistryFriendlyByteBuf, ? extends ExampleObject> streamCodec();
}

// 假设存在一个 ResourceKey<StreamCodec<? super RegistryFriendlyByteBuf, ? extends ExampleObject>> DISPATCH
public static final StreamCodec<RegistryFriendlyByteBuf, ExampleObject> DISPATCH_STREAM_CODEC =
    ByteBufCodecs.registry(DISPATCH).dispatch(
        // 从具体对象获取 stream codec
        ExampleObject::streamCodec,
        // 从注册表对象获取 stream codec
        Function.identity()
    );
```

[networking]: payload.md
[codecs]: ../datastorage/codecs.md
[blockentity]: ../blockentities/index.md#syncing-on-block-update
[entity]: pathname:///docs/entities/data
[transformers]: ../datastorage/codecs.md#transformers
