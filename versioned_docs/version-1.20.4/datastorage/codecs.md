# Codec 编解码器 {#codecs}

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
`STRING`      | `String`
`BYTE_BUFFER` | `ByteBuffer`
`INT_STREAM`  | `IntStream`
`LONG_STREAM` | `LongStream`
`PASSTHROUGH` | `Dynamic<?>`\*
`EMPTY`       | `Unit`\*\*

\* `Dynamic` 是一个对象，保存以受支持 `DynamicOps` 格式编码的值。它们通常用于将已编码对象格式转换为其他已编码对象格式。

\*\* `Unit` 是用于表示 `null` 对象的对象。

### 原版与 Forge {#vanilla-and-forge}

Minecraft 和 NeoForge 为经常编码和解码的对象定义了许多 codec。一些示例包括用于 `ResourceLocation` 的 `ResourceLocation#CODEC`、用于 `DateTimeFormatter#ISO_INSTANT` 格式中 `Instant` 的 `ExtraCodecs#INSTANT_ISO8601`，以及用于 `CompoundTag` 的 `CompoundTag#CODEC`。

:::caution
`CompoundTag` 无法使用 `JsonOps` 从 JSON 解码数字列表。`JsonOps` 在转换时会把数字设置为最窄的类型。`ListTag` 会强制其数据使用特定类型，因此不同类型的数字（例如 `64` 会是 `byte`，`384` 会是 `short`）会在转换时报错。
:::

原版和 NeoForge 注册表也为注册表所包含的对象类型提供 codec（例如 `Registry#BLOCK` 或 `ForgeRegistries#BLOCKS` 有一个 `Codec<Block>`）。`Registry#byNameCodec` 和 `IForgeRegistry#getCodec` 会将注册表对象编码为其注册名；如果压缩，则编码为整数标识符。原版注册表还拥有 `Registry#holderByNameCodec`，它会编码为注册名，并解码为包装在 `Holder` 中的注册表对象。

## 创建 Codec {#creating-codecs}

可以为任何对象创建用于编码和解码的 codec。为了便于理解，下文会展示等价的编码后 JSON。

### Records {#records}

Codec 可以通过 record 的方式定义对象。每个 record codec 都会定义具有显式命名字段的任意对象。创建 record codec 有许多方式，但最简单的是通过 `RecordCodecBuilder#create`。

`RecordCodecBuilder#create` 接收一个函数，该函数定义一个 `Instance`，并返回该对象的应用（`App`）。可以把它类比为创建一个类的*实例*，以及使用构造器将类*应用*到构造出的对象上。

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

一个 `Instance` 可以使用 `#group` 定义最多 16 个字段。每个字段都必须是一个应用，用于定义正在为哪个实例创建对象，以及对象的类型。满足此要求的最简单方式是获取一个 `Codec`，设置要从中解码的字段名称，并设置用于编码该字段的 getter。

如果字段是必需的，可以使用 `#fieldOf` 从 `Codec` 创建字段；如果字段包装在 `Optional` 中或拥有默认值，则使用 `#optionalFieldOf`。这两种方法都需要一个字符串，用于表示编码对象中的字段名。随后可以使用 `#forGetter` 设置用于编码该字段的 getter；它接收一个函数，该函数给定对象并返回字段数据。

之后，可以通过 `#apply` 应用生成的 product，以定义该实例应如何为该应用构造对象。为方便起见，分组字段应按照它们在构造器中出现的顺序列出，这样函数就可以简单地使用构造器方法引用。

```java
public static final Codec<SomeObject> RECORD_CODEC = RecordCodecBuilder.create(instance -> // 给定一个 instance
  instance.group( // 定义 instance 中的字段
    Codec.STRING.fieldOf("s").forGetter(SomeObject::s), // String
    Codec.INT.optionalFieldOf("i", 0).forGetter(SomeObject::i), // Integer，如果字段不存在则默认为 0
    Codec.BOOL.fieldOf("b").forGetter(SomeObject::b) // Boolean
  ).apply(instance, SomeObject::new) // 定义如何创建对象
);
```

```js
// 编码后的 SomeObject
{
  "s": "value",
  "i": 5,
  "b": false
}

// 另一个编码后的 SomeObject
{
  "s": "value2",
  // 省略 i，默认为 0
  "b": true
}
```

### 转换器 {#transformer-codecs}

Codec 可以通过映射方法转换为等价或部分等价的表示。每个映射方法都接收两个函数：一个用于将当前类型转换为新类型，另一个用于将新类型转换回当前类型。这通过 `#xmap` 函数完成。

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

如果某个类型是部分等价的，也就是说转换期间存在一些限制，则可以使用返回 `DataResult` 的映射函数，在遇到异常或无效状态时返回错误状态。

A 是否完全等价于 B | B 是否完全等价于 A | 转换方法
:---:                      | :---:                      | :---
是                         | 是                         | `#xmap`
是                         | 否                         | `#flatComapMap`
否                         | 是                         | `#comapFlatMap`
否                         | 否                         | `#flatXMap`

```java
// 给定一个字符串 codec，用于转换为整数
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

```js
// 会返回 5
"5"

// 会报错，不是整数
"value"
```

#### 范围 Codec {#range-codecs}

范围 codec 是 `#flatXMap` 的一种实现。如果值不在设置的最小值和最大值之间（含边界），它会返回错误 `DataResult`。如果超出边界，该值仍会作为 partial result 提供。整数、float 和 double 分别有 `#intRange`、`#floatRange` 和 `#doubleRange` 实现。

```java
public static final Codec<Integer> RANGE_CODEC = Codec.intRange(0, 4); 
```

```js
// 有效，位于 [0, 4] 内
4

// 会报错，位于 [0, 4] 外
5
```

### 默认值 {#defaults}

如果编码或解码结果失败，可以通过 `Codec#orElse` 或 `Codec#orElseGet` 提供默认值。

```java
public static final Codec<Integer> DEFAULT_CODEC = Codec.INT.orElse(0); // 也可以通过 #orElseGet 提供值
```

```js
// 不是整数，默认为 0
"value"
```

### Unit

提供代码内值且不编码任何内容的 codec 可以用 `Codec#unit` 表示。如果某个 codec 使用了数据对象中不可编码的条目，这会很有用。

```java
public static final Codec<IForgeRegistry<Block>> UNIT_CODEC = Codec.unit(
  () -> ForgeRegistries.BLOCKS // 也可以是原始值
);
```

```js
// 这里没有内容，会返回方块注册表 codec
```

### List

可以通过 `Codec#listOf` 从对象 codec 生成对象列表的 codec。

```java
// BlockPos#CODEC 是 Codec<BlockPos>
public static final Codec<List<BlockPos>> LIST_CODEC = BlockPos.CODEC.listOf();
```

```js
// 编码后的 List<BlockPos>
[
  [1, 2, 3], // BlockPos(1, 2, 3)
  [4, 5, 6], // BlockPos(4, 5, 6)
  [7, 8, 9]  // BlockPos(7, 8, 9)
]
```

使用 list codec 解码得到的 list 对象会存储在**不可变**列表中。如果需要可变列表，应对该 list codec 应用[转换器][transformer]。

### Map

可以通过 `Codec#unboundedMap` 从两个 codec 生成键和值对象 map 的 codec。无界 map 可以指定任何基于字符串或可转换为字符串的值作为键。

```java
// BlockPos#CODEC 是 Codec<BlockPos>
public static final Codec<Map<String, BlockPos>> MAP_CODEC = Codec.unboundedMap(Codec.STRING, BlockPos.CODEC);
```

```js
// 编码后的 Map<String, BlockPos>
{
  "key1": [1, 2, 3], // key1 -> BlockPos(1, 2, 3)
  "key2": [4, 5, 6], // key2 -> BlockPos(4, 5, 6)
  "key3": [7, 8, 9]  // key3 -> BlockPos(7, 8, 9)
}
```

使用 unbounded map codec 解码得到的 map 对象会存储在**不可变** map 中。如果需要可变 map，应对该 map codec 应用[转换器][transformer]。

:::caution
无界 map 只支持能编码/解码为字符串或从字符串编码/解码的键。可以使用键值[对][pair]列表 codec 绕过此限制。
:::

### Pair {#pair}

可以通过 `Codec#pair` 从两个 codec 生成对象对的 codec。

Pair codec 会先解码 pair 左侧对象，然后获取编码对象的剩余部分，并从中解码右侧对象。因此，这些 codec 要么必须在解码后表达一些关于编码对象的信息（例如 [record][records]），要么必须增强为 `MapCodec` 并通过 `#codec` 转换为常规 codec。这通常可以通过把 codec 作为某个对象的[字段][field]来完成。

```java
public static final Codec<Pair<Integer, String>> PAIR_CODEC = Codec.pair(
  Codec.INT.fieldOf("left").codec(),
  Codec.STRING.fieldOf("right").codec()
);
```

```js
// 编码后的 Pair<Integer, String>
{
  "left": 5,       // fieldOf 查找 'left' 键作为左侧对象
  "right": "value" // fieldOf 查找 'right' 键作为右侧对象
}
```

:::tip
带非字符串键的 map codec 可以通过应用[转换器][transformer]的键值对列表进行编码/解码。
:::

### Either

可以通过 `Codec#either` 从两个 codec 生成某些对象数据的两种不同编码/解码方式。

Either codec 会先尝试使用第一个 codec 解码对象。如果失败，它会尝试使用第二个 codec 解码。如果仍然失败，则 `DataResult` 只会包含第二个 codec 失败产生的错误。

```java
public static final Codec<Either<Integer, String>> EITHER_CODEC = Codec.either(
  Codec.INT,
  Codec.STRING
);
```

```js
// 编码后的 Either$Left<Integer, String>
5

// 编码后的 Either$Right<Integer, String>
"value"
```

:::tip
这可以与[转换器][transformer]结合使用，以便从两种不同编码方式中得到特定对象。
:::

### Dispatch

Codec 可以拥有子 codec，后者可以通过 `Codec#dispatch` 基于某个指定类型解码特定对象。这通常用于包含 codec 的注册表，例如 rule test 或 block placer。

Dispatch codec 首先尝试从某个字符串键（通常是 `type`）获取编码类型。随后解码该类型，并调用 getter 获取用于解码实际对象的特定 codec。如果用于解码对象的 `DynamicOps` 会压缩其 map，或对象 codec 本身没有增强为 `MapCodec`（例如 record 或带字段的基本类型），则对象需要存储在 `value` 键中。否则，对象会在与其余数据相同的层级解码。

```java
// 定义我们的对象
public abstract class ExampleObject {

  // 定义用于在编码时指定对象类型的方法
  public abstract Codec<? extends ExampleObject> type();
}

// 创建存储字符串的简单对象
public class StringObject extends ExampleObject {

  public StringObject(String s) { /* ... */ }

  public String s() { /* ... */ }

  public Codec<? extends ExampleObject> type() {
    // 一个已注册的注册表对象
    // "string":
    //   Codec.STRING.xmap(StringObject::new, StringObject::s)
    return STRING_OBJECT_CODEC.get();
  }
}

// 创建存储字符串和整数的复杂对象
public class ComplexObject extends ExampleObject {

  public ComplexObject(String s, int i) { /* ... */ }

  public String s() { /* ... */ }

  public int i() { /* ... */ }

  public Codec<? extends ExampleObject> type() {
    // 一个已注册的注册表对象
    // "complex":
    //   RecordCodecBuilder.create(instance ->
    //     instance.group(
    //       Codec.STRING.fieldOf("s").forGetter(ComplexObject::s),
    //       Codec.INT.fieldOf("i").forGetter(ComplexObject::i)
    //     ).apply(instance, ComplexObject::new)
    //   )
    return COMPLEX_OBJECT_CODEC.get();
  }
}

// 假设存在 IForgeRegistry<Codec<? extends ExampleObject>> DISPATCH
public static final Codec<ExampleObject> = DISPATCH.getCodec() // 获取 Codec<Codec<? extends ExampleObject>>
  .dispatch(
    ExampleObject::type, // 从具体对象获取 codec
    Function.identity() // 从注册表获取 codec
  );
```

```js
// 简单对象
{
  "type": "string", // 对于 StringObject
  "value": "value" // Codec 类型不是从 MapCodec 增强而来，需要字段
}

// 复杂对象
{
  "type": "complex", // 对于 ComplexObject

  // Codec 类型是从 MapCodec 增强而来，可以内联
  "s": "value",
  "i": 0
}
```

[DataFixerUpper]: https://github.com/Mojang/DataFixerUpper
[gson]: https://github.com/google/gson
[transformer]: #transformer-codecs
[pair]: #pair
[records]: #records
[field]: #fields
