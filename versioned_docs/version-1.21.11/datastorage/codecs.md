---
sidebar_position: 2
---
# Codec 编解码器 {#codec}

Codec 是 Mojang [DataFixerUpper] 提供的序列化工具，用于描述对象如何在不同格式之间转换，例如 JSON 的 `JsonElement` 和 NBT 的 `Tag`。

## 使用 Codec {#using-codecs}

Codec 主要用于将 Java 对象编码（或序列化）为某种数据格式类型，并将格式化数据对象解码（或反序列化）回关联的 Java 类型。这通常分别通过 `Codec#encodeStart` 和 `Codec#parse` 完成。

### DynamicOps

为了确定要编码和解码到哪种中间文件格式，`#encodeStart` 和 `#parse` 都需要一个 `DynamicOps` 实例来定义该格式中的数据。

[DataFixerUpper] 库包含 `JsonOps`，用于处理存储在 [`Gson`][gson] 的 `JsonElement` 实例中的 JSON 数据。`JsonOps` 支持两个版本的 `JsonElement` 序列化：`JsonOps#INSTANCE` 定义标准 JSON 文件，`JsonOps#COMPRESSED` 允许将数据压缩为单个字符串。

```java
// 令 exampleCodec 表示 Codec<ExampleJavaObject>
// 令 exampleObject 是 ExampleJavaObject
// 令 exampleJson 是 JsonElement

// 将 Java 对象编码为常规 JsonElement
exampleCodec.encodeStart(JsonOps.INSTANCE, exampleObject);

// 将 Java 对象编码为压缩 JsonElement
exampleCodec.encodeStart(JsonOps.COMPRESSED, exampleObject);

// 将 JsonElement 解码为 Java 对象
// 假设 JsonElement 已正常解析
exampleCodec.parse(JsonOps.INSTANCE, exampleJson);
```

Minecraft 还提供 `NbtOps`，用于处理存储在 `Tag` 实例中的 NBT 数据。可以使用 `NbtOps#INSTANCE` 引用它。

```java
// 令 exampleCodec 表示 Codec<ExampleJavaObject>
// 令 exampleObject 是 ExampleJavaObject
// 令 exampleNbt 是 Tag

// 将 Java 对象编码为 Tag
exampleCodec.encodeStart(NbtOps.INSTANCE, exampleObject);

// 将 Tag 解码为 Java 对象
exampleCodec.parse(NbtOps.INSTANCE, exampleNbt);
```

为了处理注册表条目，Minecraft 提供了 `RegistryOps`，其中包含一个 lookup provider，用于获取可用注册表元素。它们可以通过 `RegistryOps#create` 创建，该方法接收用于存储数据的特定类型 `DynamicOps`，以及包含可用注册表访问权限的 lookup provider。NeoForge 扩展了 `RegistryOps` 以创建 `ConditionalOps`：一种注册表 codec lookup，可处理[加载条目的条件][conditions]。

```java
// 令 lookupProvider 为 HolderLookup.Provider
// 令 exampleCodec 表示 Codec<ExampleJavaObject>
// 令 exampleObject 是 ExampleJavaObject
// 令 exampleJson 是 JsonElement

// 获取用于 JsonElement 的 registry ops
RegistryOps<JsonElement> ops = RegistryOps.create(JsonOps.INSTANCE, lookupProvider);

// 将 Java 对象编码为 JsonElement
exampleCodec.encodeStart(ops, exampleObject);

// 将 JsonElement 解码为 Java 对象
exampleCodec.parse(ops, exampleJson);
```

#### 格式转换 {#format-conversion}

`DynamicOps` 也可以单独用于在两种不同编码格式之间转换。可以使用 `#convertTo` 完成，并提供目标 `DynamicOps` 格式和要转换的已编码对象。

```java
// 将 Tag 转换为 JsonElement
// 令 exampleTag 是 Tag
JsonElement convertedJson = NbtOps.INSTANCE.convertTo(JsonOps.INSTANCE, exampleTag);
```

### DataResult

使用 codec 编码或解码的数据会返回 `DataResult`，它会根据转换是否成功，保存转换后的实例或某些错误数据。转换成功时，`#result` 提供的 `Optional` 会包含成功转换的对象。转换失败时，`#error` 提供的 `Optional` 会包含 `PartialResult`，后者保存错误消息，以及根据 codec 可能存在的部分转换对象。

此外，`DataResult` 上有许多方法可用于将结果或错误转换为期望格式。例如，`#resultOrPartial` 会在成功时返回包含结果的 `Optional`，在失败时返回部分转换对象。该方法接收一个字符串 consumer，用于决定如何报告存在的错误消息。

```java
// 令 exampleCodec 表示 Codec<ExampleJavaObject>
// 令 exampleJson 是 JsonElement

// 将 JsonElement 解码为 Java 对象
DataResult<ExampleJavaObject> result = exampleCodec.parse(JsonOps.INSTANCE, exampleJson);

result
    // 获取结果，或在错误时获取 partial，并报告错误消息
    .resultOrPartial(errorMessage -> /* 对错误消息做一些事情 */)
    // 如果结果或 partial 存在，则做一些事情
    .ifPresent(decodedObject -> /* 对解码对象做一些事情 */);
```

## 现有 Codec {#existing-codecs}

### 基本类型 {#primitives}

`Codec` 类包含某些已定义基本类型的 codec 静态实例。

Codec         | Java 类型
:---:         | :---
`BOOL`        | `Boolean`
`BYTE`        | `Byte`
`SHORT`       | `Short`
`INT`         | `Integer`
`LONG`        | `Long`
`FLOAT`       | `Float`
`DOUBLE`      | `Double`
`STRING`      | `String`\*
`BYTE_BUFFER` | `ByteBuffer`
`INT_STREAM`  | `IntStream`
`LONG_STREAM` | `LongStream`
`PASSTHROUGH` | `Dynamic<?>`\*\*
`EMPTY`       | `Unit`\*\*\*

\* `String` 可以通过 `Codec#string` 或 `Codec#sizeLimitedString` 限制为特定数量的字符。

\*\* `Dynamic` 是一个对象，保存以受支持 `DynamicOps` 格式编码的值。它们通常用于将已编码对象格式转换为其他已编码对象格式。

\*\*\* `Unit` 是用于表示 `null` 对象的对象。

### 原版与 NeoForge {#vanilla-and-neoforge}

Minecraft 和 NeoForge 为经常编码和解码的对象定义了许多 codec。示例包括用于 `Identifier` 的 `Identifier#CODEC`、用于 `DateTimeFormatter#ISO_INSTANT` 格式中 `Instant` 的 `ExtraCodecs#INSTANT_ISO8601`，以及用于 `CompoundTag` 的 `CompoundTag#CODEC`。

:::caution
`CompoundTag` 无法使用 `JsonOps` 从 JSON 解码数字列表。`JsonOps` 在转换时会将数字设置为最窄类型。`ListTag` 会强制其数据使用特定类型，因此不同类型的数字（例如 `64` 会是 `byte`，`384` 会是 `short`）会在转换时抛出错误。
:::

原版和 NeoForge 注册表也为注册表包含的对象类型提供 codec（例如 `BuiltInRegistries#BLOCK` 有一个 `Codec<Block>`）。`Registry#byNameCodec` 会将注册表对象编码为其注册名。原版注册表还有一个 `Registry#holderByNameCodec`，它会编码为注册名，并解码为包裹在 `Holder` 中的注册表对象。

## 创建 Codec {#creating-codecs}

可以为任意对象创建用于编码和解码的 codec。为了便于理解，会展示等价的已编码 JSON。

### 记录 {#records}

Codec 可以通过使用记录来定义对象。每个记录 codec 都用显式命名字段定义任意对象。创建记录 codec 有许多方式，但最简单的是通过 `RecordCodecBuilder#create`。

`RecordCodecBuilder#create` 接收一个函数，该函数定义一个 `Instance` 并返回对象的应用（`App`）。可以将它类比为创建类*实例*，以及用于将类*应用*到已构造对象的构造函数。

```java
// 要为其创建 codec 的某个对象
public class SomeObject {

    public SomeObject(String s, int i, boolean b) { /* ... */ }

    public String s() { /* ... */ }

    public int i() { /* ... */ }

    public boolean b() { /* ... */ }
}
```

#### 字段 {#fields}

`Instance` 可以使用 `#group` 定义最多 16 个字段。每个字段都必须是一个应用，用于定义正在为其创建对象的实例和对象类型。满足这一要求的最简单方式是拿一个 `Codec`，设置要从中解码的字段名称，并设置用于编码该字段的 getter。

可以使用 `#fieldOf` 从 `Codec` 创建字段（如果字段必需），或使用 `#optionalFieldOf`（如果字段包裹在 `Optional` 中或带默认值）。两种方法都需要一个包含已编码对象中字段名称的字符串。随后可以使用 `#forGetter` 设置用于编码字段的 getter，它接收一个函数，该函数给定对象并返回字段数据。

:::warning
如果存在解析时抛出错误的元素，`#optionalFieldOf` 会抛出错误。如果应吞掉该错误，请改用 `#lenientOptionalFieldOf`。
:::

之后，可以通过 `#apply` 应用结果产物，以定义实例应如何为应用构造对象。为了方便，分组字段应按它们在构造函数中出现的顺序列出，这样该函数就可以简单地是构造函数方法引用。

```java
public static final Codec<SomeObject> RECORD_CODEC = RecordCodecBuilder.create(instance -> // 给定一个 instance
    instance.group( // 定义 instance 内的字段
        Codec.STRING.fieldOf("s").forGetter(SomeObject::s), // String
        Codec.INT.optionalFieldOf("i", 0).forGetter(SomeObject::i), // Integer，如果字段不存在则默认为 0
        Codec.BOOL.fieldOf("b").forGetter(SomeObject::b) // Boolean
    ).apply(instance, SomeObject::new) // 定义如何创建对象
);
```

```json5
// 已编码 SomeObject
{
    "s": "value",
    "i": 5,
    "b": false
}

// 另一个已编码 SomeObject
{
    "s": "value2",
    // i 被省略，默认为 0
    "b": true
}

// 另一个已编码 SomeObject
{
    "s": "value2",
    // 会抛出错误，因为没有使用 lenientOptionalFieldOf
    "i": "bad_value",
    "b": true
}
```

<a id="transformer-codecs"></a>

### 转换器 {#transformers}

Codec 可以通过映射方法转换为等价或部分等价的表示。每个映射方法都接收两个函数：一个将当前类型转换为新类型，另一个将新类型转换回当前类型。这通过 `#xmap` 函数完成。

```java
// 一个类
public class ClassA {

    public ClassB toB() { /* ... */ }
}

// 另一个等价类
public class ClassB {

    public ClassA toA() { /* ... */ }
}

// 假设存在某个 codec A_CODEC
public static final Codec<ClassB> B_CODEC = A_CODEC.xmap(ClassA::toB, ClassB::toA);
```

如果某个类型是部分等价的，也就是转换期间存在某些限制，则可以使用返回 `DataResult` 的映射函数，在出现异常或无效状态时返回错误状态。

A 是否完全等价于 B | B 是否完全等价于 A | 转换方法
:---:                      | :---:                      | :---
是                        | 是                        | `#xmap`
是                        | 否                         | `#flatComapMap`
否                         | 是                        | `#comapFlatMap`
否                         | 否                         | `#flatXMap`

```java
// 给定一个 string codec，用于转换为 integer
// 不是所有字符串都能变成整数（A 不完全等价于 B）
// 所有整数都能变成字符串（B 完全等价于 A）
public static final Codec<Integer> INT_CODEC = Codec.STRING.comapFlatMap(
    s -> { // 失败时返回包含错误的 data result
        try {
            return DataResult.success(Integer.valueOf(s));
        } catch (NumberFormatException e) {
            return DataResult.error(s + " is not an integer.");
        }
    },
    Integer::toString // 常规函数
);
```

```json5
// 会返回 5
"5"

// 会出错，不是整数
"value"
```

#### 范围 Codec {#range-codecs}

范围 codec 是 `#flatXMap` 的一种实现，如果值不在设定的最小值和最大值之间（含边界），会返回错误 `DataResult`。如果超出边界，该值仍会作为 partial result 提供。分别可以通过 `#intRange`、`#floatRange` 和 `#doubleRange` 为整数、float 和 double 创建实现。

```java
public static final Codec<Integer> RANGE_CODEC = Codec.intRange(0, 4); 
```

```json5
// 有效，位于 [0, 4] 内
4

// 会出错，位于 [0, 4] 外
5
```

#### 字符串解析器 {#string-resolver}

`Codec#stringResolver` 是 `flatXmap` 的一种实现，会将字符串映射为某种对象。

```java
public record StringResolverObject(String name) { /* ... */ }

// 假设存在某个 Map<String, StringResolverObject> OBJECT_MAP
public static final Codec<StringResolverObject> STRING_RESOLVER_CODEC = Codec.stringResolver(StringResolverObject::name, OBJECT_MAP::get);
```

```json5
// 会将此字符串映射到其关联对象
"example_name"
```

### 默认值 {#defaults}

如果编码或解码结果失败，可以通过 `Codec#orElse` 或 `Codec#orElseGet` 提供默认值。

```java
public static final Codec<Integer> DEFAULT_CODEC = Codec.INT.orElse(
    errorMessage -> /* 对错误消息做一些事情 */,
    0 // 也可以通过 #orElseGet 提供一个 supplied value
); 
```

```json5
// 不是整数，默认为 0
"value"
```

### Unit {#unit}

如果某个 codec 提供代码中的值，并且编码时不写入任何内容，可以使用 `MapCodec#unitCodec` 表示。如果 codec 使用了数据对象中无法编码的条目，这会很有用。

```java
public static final Codec<IEventBus> UNIT_CODEC = MapCodec.unitCodec(
    () -> NeoForge.EVENT_BUS // 也可以是原始值
);
```

```json5
// 这里没有任何内容，会返回 NeoForge 事件总线
```

### 延迟初始化 {#lazy-initialized}

有时，codec 可能依赖在构造它时尚不存在的数据。在这些情况下，可以使用 `Codec#lazyInitialized`，让 codec 在首次编码/解码时构造自身。该方法接收一个提供 codec 的 supplier。

```java
public static final Codec<IEventBus> LAZY_CODEC = Codec.lazyInitialized(
    () -> MapCodec.unitCodec(NeoForge.EVENT_BUS)
);
```

```json5
// 这里没有任何内容，会返回 NeoForge 事件总线
// 编码/解码方式与普通 codec 相同
```

### 列表 {#list}

可以通过 `Codec#listOf` 从对象 codec 生成对象列表的 codec。`listOf` 也可以接收表示列表最小和最大大小的整数。`sizeLimitedListOf` 做同样的事情，但只指定最大边界。

```java
// BlockPos#CODEC 是 Codec<BlockPos>
public static final Codec<List<BlockPos>> LIST_CODEC = BlockPos.CODEC.listOf();
```

```json5
// 已编码 List<BlockPos>
[
    [1, 2, 3], // BlockPos(1, 2, 3)
    [4, 5, 6], // BlockPos(4, 5, 6)
    [7, 8, 9]  // BlockPos(7, 8, 9)
]
```

使用列表 codec 解码的 List 对象会存储在**不可变**列表中。如果需要可变列表，应向列表 codec 应用[转换器][transformer]。

### Map {#map}

可以通过 `Codec#unboundedMap` 使用两个 codec，为键和值对象的 map 生成 codec。无界 map 可以指定任意基于字符串或转换为字符串的值作为键。

```java
// BlockPos#CODEC 是 Codec<BlockPos>
public static final Codec<Map<String, BlockPos>> MAP_CODEC = Codec.unboundedMap(Codec.STRING, BlockPos.CODEC);
```

```json5
// 已编码 Map<String, BlockPos>
{
    "key1": [1, 2, 3], // key1 -> BlockPos(1, 2, 3)
    "key2": [4, 5, 6], // key2 -> BlockPos(4, 5, 6)
    "key3": [7, 8, 9]  // key3 -> BlockPos(7, 8, 9)
}
```

使用无界 map codec 解码的 Map 对象会存储在**不可变** map 中。如果需要可变 map，应向 map codec 应用[转换器][transformer]。

:::caution
无界 map 只支持可编码/解码为字符串或从字符串编码/解码的键。可以使用键值[对][pair]列表 codec 绕过此限制。
:::

### Pair {#pair}

可以通过 `Codec#pair` 从两个 codec 生成对象对的 codec。

pair codec 解码对象时，会先解码 pair 中的左侧对象，然后取已编码对象的剩余部分并从中解码右侧对象。因此，codec 必须在解码后表达有关已编码对象的信息（例如[记录][records]），或者增强为 `MapCodec`，再通过 `#codec` 转换为常规 codec。这通常可以通过让 codec 成为某个对象的[字段][field]来完成。

```java
public static final Codec<Pair<Integer, String>> PAIR_CODEC = Codec.pair(
    Codec.INT.fieldOf("left").codec(),
    Codec.STRING.fieldOf("right").codec()
);
```

```json5
// 已编码 Pair<Integer, String>
{
    "left": 5,       // fieldOf 查找左侧对象的 'left' 键
    "right": "value" // fieldOf 查找右侧对象的 'right' 键
}
```

:::tip
带非字符串键的 map codec 可以使用键值对列表进行编码/解码，并应用[转换器][transformer]。
:::

### Either {#either}

可以通过 `Codec#either` 从两个 codec 生成用于以两种不同方式编码/解码某个对象数据的 codec。

either codec 会先尝试使用第一个 codec 解码对象。如果失败，则尝试使用第二个 codec 解码。如果也失败，则 `DataResult` 只会包含第二个 codec 失败产生的错误。

```java
public static final Codec<Either<Integer, String>> EITHER_CODEC = Codec.either(
    Codec.INT,
    Codec.STRING
);
```

```json5
// 已编码 Either.Left<Integer, String>
5

// 已编码 Either.Right<Integer, String>
"value"
```

:::tip
这可以与[转换器][transformer]结合使用，从两种不同编码方式中获得特定对象。
:::

#### Xor {#xor}

`Codec#xor` 是 [either][either] codec 的特殊情况，只有当两种方法中正好一种成功处理时，结果才成功。如果两个 codec 都能处理，则会改为抛出错误。

```java
public static final Codec<Either<Integer, String>> XOR_CODEC = Codec.xor(
    Codec.INT.fieldOf("number").codec(),
    Codec.STRING.fieldOf("text").codec()
);
```

```json5
// 已编码 Either.Left<Integer, String>
{
    "number": 4
}

// 已编码 Either.Right<Integer, String>
{
    "text": "value"
}

// 会抛出错误，因为两者都能解码
{
    "number": 4,
    "text": "value"
}
```

#### 替代 {#alternative}

`Codec#withAlternative` 是 [either][either] codec 的特殊情况，其中两个 codec 都尝试解码同一个对象，但对象以不同格式存储。第一个或主要 codec 会尝试解码对象。失败时，改用第二个 codec。编码始终使用主要 codec。

```java
public static final Codec<BlockPos> ALTERNATIVE_CODEC = Codec.withAlternative(
    BlockPos.CODEC,
    RecordCodecBuilder.create(instance -> instance.group(
        Codec.INT.fieldOf("x").forGetter(BlockPos::getX),
        Codec.INT.fieldOf("y").forGetter(BlockPos::getY),
        Codec.INT.fieldOf("z").forGetter(BlockPos::getZ)
    ), BlockPos::new)
);
```

```json5
// 解码 BlockPos 的常规方法
[ 1, 2, 3 ]

// 解码 BlockPos 的替代方法
{
    "x": 1,
    "y": 2,
    "z": 3
}
```

### 递归 {#recursive}

有时，对象可能将同类型对象作为字段引用。例如，`EntityPredicate` 会为载具、乘客和目标实体接收 `EntityPredicate`。在这种情况下，可以使用 `Codec#recursive`，将 codec 作为创建 codec 的函数的一部分提供。

```java
// 定义我们的递归对象
public record RecursiveObject(Optional<RecursiveObject> inner) { /* ... */ }

public static final Codec<RecursiveObject> RECURSIVE_CODEC = Codec.recursive(
    RecursiveObject.class.getSimpleName(), // 用于 toString 方法
    recursedCodec -> RecordCodecBuilder.create(instance -> instance.group(
        recursedCodec.optionalFieldOf("inner").forGetter(RecursiveObject::inner)
    ).apply(instance, RecursiveObject::new))
);
```

```json5
// 一个已编码递归对象
{
    "inner": {
        "inner": {}
    }
}
```

### 分派 {#dispatch}

Codec 可以拥有子 codec，根据某个指定类型解码特定对象，这通过 `Codec#dispatch` 完成。这通常用于包含 codec 的注册表，例如规则测试或方块放置器。

分派 codec 会先尝试从某个字符串键（通常是 `type`）获取已编码类型。随后，类型会被解码，并调用 getter 获取用于解码实际对象的特定 codec。如果用于解码对象的 `DynamicOps` 会压缩其 map，或对象 codec 本身未增强为 `MapCodec`（例如记录或字段化基本类型），则对象需要存储在 `value` 键中。否则，对象会与其余数据在同一层级解码。

```java
// 定义我们的对象
public abstract class ExampleObject {

    // 定义用于指定编码对象类型的方法
    public abstract MapCodec<? extends ExampleObject> type();
}

// 创建保存字符串的简单对象
public class StringObject extends ExampleObject {

    public StringObject(String s) { /* ... */ }

    public String s() { /* ... */ }

    public MapCodec<? extends ExampleObject> type() {
        // 一个已注册注册表对象
        // "string":
        //   Codec.STRING.xmap(StringObject::new, StringObject::s).fieldOf("string")
        return STRING_OBJECT_CODEC.get();
    }
}

// 创建保存字符串和整数的复杂对象
public class ComplexObject extends ExampleObject {

    public ComplexObject(String s, int i) { /* ... */ }

    public String s() { /* ... */ }

    public int i() { /* ... */ }

    public MapCodec<? extends ExampleObject> type() {
        // 一个已注册注册表对象
        // "complex":
        //   RecordCodecBuilder.mapCodec(instance ->
        //     instance.group(
        //       Codec.STRING.fieldOf("s").forGetter(ComplexObject::s),
        //       Codec.INT.fieldOf("i").forGetter(ComplexObject::i)
        //     ).apply(instance, ComplexObject::new)
        //   )
        return COMPLEX_OBJECT_CODEC.get();
    }
}

// 假设存在 Registry<MapCodec<? extends ExampleObject>> DISPATCH
public static final Codec<ExampleObject> = DISPATCH.byNameCodec() // 获取 Codec<MapCodec<? extends ExampleObject>>
    .dispatch(
        ExampleObject::type, // 从具体对象获取 codec
        Function.identity() // 从注册表获取 codec
    );
```

```json5
// 简单对象
{
    "type": "string", // 对应 StringObject
    "value": "value" // Codec 类型未从 MapCodec 增强，需要字段
}

// 复杂对象
{
    "type": "complex", // 对应 ComplexObject

    // Codec 类型从 MapCodec 增强，可以内联
    "s": "value",
    "i": 0
}
```

[DataFixerUpper]: https://github.com/Mojang/DataFixerUpper
[gson]: https://github.com/google/gson
[conditions]: ../resources/server/conditions.md
[transformer]: #transformer-codecs
[pair]: #pair
[records]: #records
[field]: #fields
[either]: #either
