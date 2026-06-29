# 可扩展枚举 {#extensible-enums}

可扩展枚举是对特定原版枚举的增强，允许添加新条目。这是通过在运行时修改枚举的已编译字节码来添加元素实现的。

## `IExtensibleEnum`

所有可以添加新条目的枚举都会实现 `IExtensibleEnum` 接口。该接口充当标记，让 `RuntimeEnumExtender` 启动插件服务知道哪些枚举应该被转换。

:::warning
你**不应该**在自己的枚举上实现此接口。请根据用例改用 map 或注册表。
:::

### 创建枚举条目 {#creating-an-enum-entry}

要创建新的枚举条目，应调用静态 `create` 方法。该静态方法会被添加到所有可扩展枚举中，并在运行时被转换，以允许添加新的枚举。

:::note
如果需要引用该值，应在 static final 字段中调用 `create` 方法；如果不需要引用，则可以在主模组构造函数中调用。
:::

`create` 方法包含一个 name 参数，随后是某个支持构造函数的参数。name 参数表示枚举常量的名称，也就是 `#name` 返回的值。枚举常量名称应以你的模组 ID 加下划线（`_`）作为前缀，以避免与决定添加相同枚举常量的其他模组冲突（例如，模组 ID 为 `examplemod`，要添加名为 `test` 的枚举常量，则应为 `EXAMPLEMOD_TEST`）。

:::note
由于可扩展枚举是在运行时添加的，从技术上说，name 参数可以使用任何 UTF-8 字符。不过，建议只使用有效的 Java 标识符。
:::

```java
// 位于你的主模组类中
public static final FireworkExplosion.Shape DUMMY =
        FireworkExplosion.Shape.create("EXAMPLEMOD_DUMMY", 294, "examplemod_dummy");
```

## 向 NeoForge 贡献 {#contributing-to-neoforge}

要向 NeoForge 添加新的可扩展枚举，至少需要做两件事。

首先，让枚举实现 `IExtensibleEnum`，以标记该枚举应通过 `RuntimeEnumExtender` 转换。其次，为枚举中的每个构造函数添加一个 `create` 方法。所有 create 方法都应以一个 `String` 参数开头，该参数表示枚举常量的名称。`create` 方法应抛出 `IllegalStateException`。

:::note
`create` 方法会在运行时被转换，因此除非该枚举未被检测到，否则 `create` 方法会创建新的枚举条目。
:::

```java
// 这是一个示例，不是原版中的实际枚举
public enum ExampleEnum implements net.neoforged.neoforge.common.IExtensibleEnum {
    // VALUE_1 在这里代表 name 参数
    VALUE_1(0, "value_1", false),
    VALUE_2(1, "value_2", true),
    VALUE_3(2, "value_3");

    ExampleEnum(int arg1, String arg2, boolean arg3) {
        // ...
    }

    ExampleEnum(int arg1, String arg2) {
        this(arg1, arg2, false);
    }

    // 匹配第一个构造函数
    public static ExampleEnum create(String name, int arg1, String arg2, boolean arg3) {
        throw new IllegalStateException("Enum not extended");
    }

    // 匹配第二个构造函数
    public static ExampleEnum create(String name, int arg1, String arg2) {
        throw new IllegalStateException("Enum not extended");
    }

    // ...
}
```

### `init` 方法 {#the-init-method}

有时，枚举会在注册后对其常量或值执行某些操作。然而，由于这些实例会静态调用关联条目，通过 `create` 添加的值可能不会被引用。为了解决这个问题，可扩展枚举可以重写 `init` 方法，以执行特定枚举常量所需的任何构造后设置。

```java
// 作为示例
public enum ExampleEnumInit {
    VALUE_1(0, "value_1", false),
    VALUE_2(1, "value_2", true);

    private static final Map<String, boolean> ARG2_TO_ARG3 =
        Arrays.stream(ExampleEnumInit.values())
        .collect(
            Collectors.toMap(
                e -> e.arg2,
                e -> e.arg3
            )
        );

    ExampleEnumInit(int arg1, String arg2, boolean arg3) {
        // ...
    }
}

// 最终扩展后的枚举可能类似这样
public enum ExampleEnumInit implements net.neoforged.neoforge.common.IExtensibleEnum {
    VALUE_1(0, "value_1", false),
    VALUE_2(1, "value_2", true);

    private static final Map<String, boolean> ARG2_TO_ARG3 =
        Arrays.stream(ExampleEnumInit.values())
        .collect(
            Collectors.toMap(
                e -> e.arg2,
                e -> e.arg3
            )
        );

    ExampleEnumInit(int arg1, String arg2, boolean arg3) {
        // ...
    }

    // 匹配构造函数
    public static ExampleEnumInit create(String name, int arg1, String arg2, boolean arg3) {
        throw new IllegalStateException("Enum not extended");
    }

    @Override
    public void init() {
        // 会为每个新枚举调用
        ARG2_TO_ARG3.put(this.arg2, this.arg3);
    }
}
```

### Codec {#codecs}

[枚举 codec][codec] 通常会接收 `values` 数组并立即解析 codec。由于该数组会在任何模组条目添加前求值，因此不支持任何模组条目。这个问题有两种解决方案，选择哪一种取决于该枚举是否实现了 `StringRepresentable` 接口。

对于普通的非 `StringRepresentable` 枚举，可以通过 `Codec#lazyInitialized` 或 [`NeoForgeStreamCodecs#lazy`][streamcodec] 包装 codec。这会阻止 codec 在首次使用前被解析，而首次使用始终发生在所有模组条目添加之后。

```java
// 对于某个带 codec 的枚举
public enum ExampleEnumCodec {
    // ...
    ;

    public static final Codec<ExampleEnumCodec> CODEC = Codec.of(/* ... */);
    public static final StreamCodec<ByteBuf, ExampleEnumCodec> CODEC = StreamCodec.of(/* ... */);

    // ...
}

// 最终扩展后的枚举可能类似这样
public enum ExampleEnumCodec implements net.neoforged.neoforge.common.IExtensibleEnum {
    // ...
    ;

    public static final Codec<ExampleEnumCodec> CODEC = Codec.lazyInitialized(
        () -> Codec.of(/* ... */)
    );
    public static final StreamCodec<ByteBuf, ExampleEnumCodec> CODEC = 
        net.neoforged.neoforge.common.util.NeoForgeStreamCodecs.lazy(
            () -> StreamCodec.of(/* ... */)
        );

    // ...
}
```

对于 `StringRepresentable` 枚举，`IExtensibleEnum` 提供了 `createCodecForExtensibleEnum` 和 `createStreamCodecForExtensibleEnum`，它们完全不会缓存值，这意味着它们总是会获取在任意时间点添加的最新枚举。

```java
// 对于某个带 codec 的枚举
public enum ExampleEnumStringCodec implements StringRepresentable {
    // ...
    ;

    private static final IntFunction<ExampleEnumStringCodec> BY_ID = ByIdMap.continuous(
        ExampleEnumStringCodec::getId, values(), ByIdMap.OutOfBoundsStrategy.ZERO
    );

    public static final Codec<ExampleEnumStringCodec> CODEC = StringRepresentable.fromEnum(ExampleEnumStringCodec::values);
    public static final StreamCodec<ByteBuf, ExampleEnumStringCodec> CODEC = ByteBufCodecs.idMapper(BY_ID, ExampleEnumStringCodec::getId);

    ExampleEnumStringCodec(int id, String serializedName) {
        // ...
    }

    // ...
}

// 最终扩展后的枚举可能类似这样
public enum ExampleEnumStringCodec implements StringRepresentable, net.neoforged.neoforge.common.IExtensibleEnum {
    // ...
    ;

    private static final java.util.Map<String, ExampleEnumStringCodec> BY_NAME = 
        java.util.Arrays.stream(ExampleEnumStringCodec.values())
        .collect(java.util.stream.Collectors.toMap(
            e -> e.serializedName, e -> e
        ));


    public static final Codec<ExampleEnumStringCodec> CODEC =
        net.neoforged.neoforge.common.IExtensibleEnum.createCodecForExtensibleEnum(
            ExampleEnumStringCodec::values, ExampleEnumStringCodec::byName
        );
    public static final StreamCodec<ByteBuf, ExampleEnumStringCodec> CODEC =
        net.neoforged.neoforge.common.IExtensibleEnum.createStreamCodecForExtensibleEnum(ExampleEnumStringCodec::values);

    ExampleEnumStringCodec(int id, String serializedName) {
        // ...
    }

    @Override
    public void init() {
        BY_NAME.put(this.serializedName, this);
    }

    public static ExampleEnumStringCodec byName(String name) {
        return BY_NAME.get(name);
    }

    // ...
}
```

[codec]: ../datastorage/codecs.md
[streamcodec]: ../networking/streamcodecs.md#vanilla-and-neoforge
