---
sidebar_position: 3
---
# 值 I/O

值 I/O 系统是一种标准化序列化方法，用于操作某个背后对象的数据，例如 [NBT 的 `CompoundTag`][nbt]。

## 输入与输出 {#inputs-and-outputs}

值 I/O 系统由两部分组成：序列化期间写入对象的 `ValueOutput`，以及反序列化期间从对象读取的 `ValueInput`。实现方法通常只接收 `ValueOutput` 或 `ValueInput` 作为唯一参数，并且不返回任何内容。值 I/O 期望背后对象是从字符串键到对象值的字典。使用提供的方法，值 I/O 随后会向背后对象读取或写入信息。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    // 将数据写入 output
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);
    // 从 input 读取数据
}

// 对于某个 Entity 子类
@Override
protected void addAdditionalSaveData(ValueOutput output) {
    super.addAdditionalSaveData(output);
    // 将数据写入 output
}

@Override
protected void readAdditionalSaveData(ValueInput input) {
    super.readAdditionalSaveData(input);
    // 从 input 读取数据
}
```

### 基本类型 {#primitives}

值 I/O 包含用于读取和写入某些基本类型的方法。`ValueOutput` 方法以 `put*` 为前缀，接收键和基本类型值。`ValueInput` 方法命名为 `get*Or`，接收键以及不存在时使用的默认值。

| Java 类型 | `ValueOutput` | `ValueInput`                 |
|:---------:|:-------------:|:----------------------------:|
| `boolean` | `putBoolean`  | `getBooleanOr`               |
| `byte`    | `putByte`     | `getByteOr`                  |
| `short`   | `putShort`    | `getShortOr`                 |
| `int`     | `putInt`      | `getInt`\*, `getIntOr`       |
| `long`    | `putLong`     | `getLong`\*, `getLongOr`     |
| `float`   | `putFloat`    | `getFloatOr`                 |
| `double`  | `putDouble`   | `getDoubleOr`                |
| `String`  | `putString`   | `getString`\*, `getStringOr` |
| `int[]`   | `putIntArray` | `getIntArray`\*              |

\* 这些 `ValueInput` 方法会返回 Optional 包裹的基本类型，而不是接收并返回某个 fallback。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output
    output.putBoolean(
        // 字符串键
        "boolValue",
        // 与此键关联的值
        true
    );
    output.putString("stringValue", "Hello world!");
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);

    // 从 input 读取数据

    // 如果不存在则默认为 false
    boolean boolValue = input.getBooleanOr(
        // 要获取的字符串键
        "boolValue",
        // 如果键不存在要返回的默认值
        false
    );

    // 如果不存在则默认为 'Dummy!'
    String stringValue = input.getStringOr("stringValue", "Dummy!");
    // 返回 Optional 包裹的值
    Optional<String> stringValueOpt = input.getString("stringValue");
}
```

### Codec {#codecs}

[`Codec`][codec] 也可以用于从值 I/O 存储和读取值。原版中，所有 `Codec` 都使用 `RegistryOps` 处理，允许存储数据包条目。`ValueOutput#store` 和 `storeNullable` 接收键、用于写入对象的 codec，以及对象本身。如果对象为 `null`，`storeNullable` 不会写入任何内容。`ValueInput#read` 可以通过接收键和 codec 读取对象，并返回 Optional 包裹的对象。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output
    output.storeNullable("codecValue", Rarity.CODEC, Rarity.EPIC);
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);

    // 从 input 读取数据
    Optional<Rarity> codecValue = input.read("codecValue", Rarity.CODEC);
}
```

`ValueOutput` 和 `ValueInput` 也为 `MapCodec` 提供 `store` / `read` 方法。与 `Codec` 相比，`MapCodec` 变体会将值合并到当前根对象上。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output
    output.store(
        SingleFile.MAP_CODEC,
        new SingleFile(Identifier.fromNamespaceAndPath("examplemod", "example"))
    );
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);

    // 从 input 读取数据

    // 不需要键，因为它们存储在根 value access 上
    Optional<SingleFile> file = input.read(SingleFile.MAP_CODEC);
    // 它会存在，因为 `SingleFile` 会写入 `resource` 参数
    String resource = input.getStringOr("resource", "Not present!");
}
```

:::warning
`MapCodec` 会向 value access 写入任意键，可能覆盖已有数据。请确保 `MapCodec` 中的所有键都与其他键不同。
:::

### 列表 {#lists}

列表可以通过两种方法之一创建和读取：子值 I/O 或 [`Codec`][codec]。

列表通过 `ValueOutput#childrenList` 创建，并接收某个键。它返回一个 `ValueOutput.ValueOutputList`，该对象作为值对象的只写列表。可以通过 `ValueOutputList#addChild` 向列表添加新的值对象。该方法返回一个 `ValueOutput`，用于向值对象写入数据。随后，可以使用 `ValueInput#childrenList` 读取该列表，或使用 `childrenListOrEmpty` 在不存在时默认为空列表。这些方法返回 `ValueInput.ValueInputList`，其行为类似只读 iterable 或 stream（通过 `stream`）。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output

    // 创建列表
    ValueOutput.ValueOutputList listValue = output.childrenList("listValue");
    // 添加元素
    ValueOutput childIdx0 = listValue.addChild();
    childIdx0.putBoolean("boolChild", false);
    ValueOutput childIdx1 = listValue.addChild();
    childIdx1.putInt("boolChild", true);
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);

    // 从 input 读取数据

    // 读取列表中的值
    for (ValueInput childInput : input.childrenListOrEmpty("listValue")) {
        boolean boolChild = childInput.getBooleanOr("boolChild", false);
    }
}
```

`Codec` 通过 `ValueOutput#list` 为数据对象提供列表变体。它接收一个键和某个 `Codec`，并返回 `ValueOutput.TypedOutputList`。`TypedOutputList` 与 `ValueOutputList` 相同，只是它操作数据对象，而不是使用另一个值 I/O。可以通过 `TypedOutputList#add` 向列表添加元素。随后，类似地，可以使用 `ValueInput#list` 或 `listOrEmpty` 读取列表，并返回 `TypedValueInput`。

:::note
`TypedValueOutput` / `TypedValueInput` 与 `Codec#listOf` 的主要区别在于错误处理方式。对于 `Codec#listOf`，某个条目失败会导致整个对象被标记为错误 `DataResult`。同时，typed value I/O 通常通过 `ProblemReporter` 处理错误。原版中，`Codec#listOf` 提供更多灵活性，因为 `ProblemReporter` 是在创建值 I/O 时指定的。不过，自定义值 I/O 用法可以根据用例实现任意一种方式。
:::

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output

    // 创建列表
    ValueOutput.TypedInputList<Rarity> listValue = output.list("listValue", Rarity.CODEC);
    // 添加元素
    listValue.add(Rarity.COMMON);
    listValue.add(Rarity.EPIC);
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);

    // 从 input 读取数据

    // 读取列表中的值
    for (Rarity rarity : input.listOrEmpty("listValue", Rarity.CODEC)) {
        // ...
    }
}
```

:::warning
即使列表为空，列表仍会写入 `ValueOutput`。如果你不想写入列表，那么 `TypedOutputList` 或 `ValueOutputList` 应检查其是否 `isEmpty`，然后用列表键调用 `discard`。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output

    // 创建列表
    ValueOutput.TypedInputList<Rarity> listValue = output.list("listValue", Rarity.CODEC);
    
    // 检查列表是否为空
    if (listValue.isEmpty()) {
        // 从 output 丢弃
        output.discard("listValue");
    }
}
```
:::

### 对象 {#objects}

对象可以通过 children 创建和读取。`ValueOutput#child` 会根据给定键创建新的 `ValueObject`。随后，可以使用 `ValueInput#child` 读取对象；如果应默认为带空背后值的 `ValueInput`，则使用 `childOrEmpty`。

```java
// 对于某个 BlockEntity 子类
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    
    // 将数据写入 output

    // 创建对象
    ValueOutput objectValue = output.child("objectValue");
    // 向对象添加数据
    objectValue.putBoolean("boolChild", true);
    objectValue.putInt("intChild", 20);
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);

    // 从 input 读取数据

    // 读取对象
    ValueInput objectValue = input.childOrEmpty("objectValue");
    // 从对象获取数据
    boolean boolChild = objectValue.getBooleanOr("boolChild", false);
    int intChild = objectValue.getIntOr("intChild", 0);
}
```

## ValueIOSerializable {#valueioserializable}

`ValueIOSerializable` 是 NeoForge 添加的接口，用于表示可使用值 I/O 序列化和反序列化的对象。NeoForge 使用此 API 处理[数据附件][attachments]。该接口提供两个方法：`serialize` 用于将对象写入 `ValueOutput`，`deserialize` 用于从 `ValueInput` 读取对象。

```java
public class ExampleObject implements ValueIOSerializable {
    
    @Override
    public void serialize(ValueOutput output) {
        // 在这里写入对象数据
    }

    @Override
    public void deserialize(ValueInput input) {
        // 在这里读取对象数据
    }
}
```

`ValueIOSerializable` 也可以通过 NeoForge 添加的方法 `ValueOutputExtension#putChild` 和 `ValueInputExtension#readChild` 写入和读取。

## 实现 {#implementations}

### NBT

[NBT][nbt] 的值 I/O 通过 `TagValueOutput` 和 `TagValueInput` 处理。

`TagValueOutput` 可以通过 `createWithContext` 或 `createWithoutContext` 创建；`createWithContext` 表示 output 可以访问 `HolderLookup.Provider`，后者提供所有注册表条目（静态和数据包），而 `createWithoutContext` 不提供任何数据包访问。原版只使用 `createWithContext`。使用完 `ValueOutput` 后，可以通过 `TagValueOutput#buildResult` 获取 `CompoundTag`。另一方面，`TagValueInput` 可以通过 `create` 创建，接收 `HolderLookup.Provider` 和 input 正在访问的 `CompoundTag`。

两个值 I/O 也都会接收一个 `ProblemReporter`。`ProblemReporter` 用于收集读写过程中的所有内部错误。目前它只跟踪 `Codec` 错误。如何处理这些错误取决于模组作者。原版实现会在 `ProblemReporter` 不为空时抛出异常。

```java
// 假设我们可以访问 HolderLookup.Provider lookupProvider

TagValueOutput output = TagValueOutput.createWithContext(
    ProblemReporter.DISCARDING, // 选择丢弃所有错误
    lookupProvider
);

// 写入 output...

CompoundTag tag = output.buildResult();

// 收集错误
ProblemReporter.Collector reporter = new ProblemReporter.Collector(
    // 可选地接收根路径元素
    // 某些对象（例如方块实体、实体）有可提供的 #problemPath() 方法
    new RootFieldPathElement("example_object")
);

TagValueInput input = TagValueInput.create(
    reporter,
    lookupProvider,
    tag
);

// 从 input 读取...
```

[attachments]: attachments.md
[codec]: codecs.md
[nbt]: nbt.md
