# 可扩展枚举

可扩展枚举是对特定原版枚举的增强，允许向其中添加新条目。它通过在运行时修改枚举的已编译字节码来添加元素。

## `IExtensibleEnum`

所有可添加新条目的枚举都会实现 `IExtensibleEnum` 接口。该接口作为标记使用，让 `RuntimeEnumExtender` 启动插件服务知道哪些枚举应被转换。

:::warning
你**不应**在自己的枚举上实现此接口。应根据用例改用 map 或注册表。
未被补丁修改为实现该接口的枚举，无法通过 mixin 或 coremod 添加此接口，因为转换器运行顺序不允许这样做。
:::

### 创建枚举条目 {#creating-an-enum-entry}

要创建新的枚举条目，需要创建一个 JSON 文件，并在 `neoforge.mods.toml` 的某个 `[[mods]]` 块中通过 `enumExtensions` 条目引用它。指定路径必须相对于 `resources` 目录：

```toml
# 在 neoforge.mods.toml 中：
[[mods]]
## 文件路径相对于 resources 的输出目录，或编译后 jar 内的根路径
## 'resources' 目录表示 resources 的根输出目录
enumExtensions="META-INF/enumextensions.json"
```

条目定义由目标枚举的类名、新字段名称（必须以模组 ID 为前缀）、用于构造条目的构造函数描述符，以及要传递给该构造函数的参数组成。

```json5
{
    "entries": [
        {
            // 应向其中添加条目的枚举类
            "enum": "net/minecraft/world/item/ItemDisplayContext",
            // 新条目的字段名，必须以模组 ID 为前缀
            "name": "EXAMPLEMOD_STANDING",
            // 要使用的构造函数
            "constructor": "(ILjava/lang/String;Ljava/lang/String;)V",
            // 直接提供的常量参数。
            "parameters": [ -1, "examplemod:standing", null ]
        },
        {
            "enum": "net/minecraft/world/item/Rarity",
            "name": "EXAMPLEMOD_CUSTOM",
            "constructor": "(ILjava/lang/String;Ljava/util/function/UnaryOperator;)V",
            // 要使用的参数，以给定类中的 EnumProxy<Rarity> 字段引用形式提供
            "parameters": {
                "class": "example/examplemod/MyEnumParams",
                "field": "CUSTOM_RARITY_ENUM_PROXY"
            }
        },
        {
            "enum": "net/minecraft/world/damagesource/DamageEffects",
            "name": "EXAMPLEMOD_TEST",
            "constructor": "(Ljava/lang/String;Ljava/util/function/Supplier;)V",
            // 要使用的参数，以给定类中的方法引用形式提供
            "parameters": {
                "class": "example/examplemod/MyEnumParams",
                "method": "getTestDamageEffectsParameter"
            }
        }
    ]
}
```

```java
public class MyEnumParams {
    public static final EnumProxy<Rarity> CUSTOM_RARITY_ENUM_PROXY = new EnumProxy<>(
            Rarity.class, -1, "examplemod:custom", (UnaryOperator<Style>) style -> style.withItalic(true)
    );

    public static Object getTestDamageEffectsParameter(int idx, Class<?> type) {
        return type.cast(switch (idx) {
            case 0 -> "examplemod:test";
            case 1 -> (Supplier<SoundEvent>) () -> SoundEvents.DONKEY_ANGRY;
            default -> throw new IllegalArgumentException("Unexpected parameter index: " + idx);
        });
    }
}
```

#### 构造函数 {#constructor}

构造函数必须指定为[方法描述符][jvmdescriptors]，并且只能包含源码中可见的参数，省略隐藏的常量名称和 ordinal 参数。
如果某个构造函数标记了 `@ReservedConstructor` 注解，则它不能用于模组添加的枚举常量。

#### 参数 {#parameters}

参数可以通过三种方式指定，不同参数类型会有不同限制：

- 在 JSON 文件中以内联常量数组形式提供（只允许基本类型值、String，以及向任何引用类型传递 null）
- 作为模组中某个类里 `EnumProxy<TheEnum>` 类型字段的引用提供（见上面的 `EnumProxy` 示例）
    - 第一个参数指定目标枚举，后续参数是要传递给枚举构造函数的参数
- 作为返回 `Object` 的方法引用提供，其中返回值就是要使用的参数值。该方法必须正好有两个参数，类型分别为 `int`（参数索引）和 `Class<?>`（参数的预期类型）
    - 应使用 `Class<?>` 对象转换（`Class#cast()`）返回值，以便将 `ClassCastException` 保留在模组代码中。

:::warning
用作参数值来源的字段和/或方法应放在单独类中，以避免过早意外加载模组类。
:::

某些参数有额外规则：

- 如果参数是与枚举上 `@IndexedEnum` 注解相关的 int ID 参数，则会被忽略，并由条目的 ordinal 替代。如果该参数在 JSON 中以内联形式指定，则必须指定为 `-1`，否则会抛出异常。
- 如果参数是与枚举上 `@NamedEnum` 注解相关的 String 名称参数，则必须使用 `Identifier` 中熟悉的 `namespace:path` 格式，并以模组 ID 为前缀，否则会抛出异常。

#### 获取生成的常量 {#retrieving-the-generated-constant}

可以通过 `TheEnum.valueOf(String)` 获取生成的枚举常量。如果使用字段引用提供参数，也可以通过 `EnumProxy#getValue()` 从 `EnumProxy` 对象获取该常量。

## 向 NeoForge 贡献 {#contributing-to-neoforge}

要向 NeoForge 添加新的可扩展枚举，至少需要完成两件事：

- 让枚举实现 `IExtensibleEnum`，以标记该枚举应通过 `RuntimeEnumExtender` 转换。
- 添加一个 `getExtensionInfo` 方法，并返回 `ExtensionInfo.nonExtended(TheEnum.class)`。

根据枚举的具体细节，还需要执行进一步操作：

- 如果枚举有一个应与条目 ordinal 匹配的 int ID 参数，则枚举应添加 `@IndexedEnum` 注解；如果该 ID 不是第一个参数，则将 ID 的参数索引作为注解值
- 如果枚举有一个用于序列化、因而应带命名空间的 String 名称参数，则枚举应添加 `@NamedEnum` 注解；如果该名称不是第一个参数，则将名称的参数索引作为注解值
- 如果枚举会通过网络发送，则应添加 `@NetworkedEnum` 注解，并通过注解参数指定值可发送的方向（发往客户端、发往服务器或双向）
- 如果枚举有无法供模组使用的构造函数（例如，因为它们需要注册表对象，而该枚举可能在模组注册运行之前初始化），则应为这些构造函数添加 `@ReservedConstructor` 注解

:::note
如果枚举确实有条目被添加，`getExtensionInfo` 方法会在运行时被转换为提供动态生成的 `ExtensionInfo`。
:::

```java
// 这是一个示例，不是原版中的实际枚举

// 第一个参数必须匹配枚举常量的 ordinal
@net.neoforged.fml.common.asm.enumextension.IndexedEnum
// 第二个参数是一个必须以模组 id 为前缀的字符串
@net.neoforged.fml.common.asm.enumextension.NamedEnum(1)
// 此枚举用于网络，并且必须检查客户端和服务器之间是否不匹配
@net.neoforged.fml.common.asm.enumextension.NetworkedEnum(net.neoforged.fml.common.asm.enumextension.NetworkedEnum.NetworkCheck.BIDIRECTIONAL)
public enum ExampleEnum implements net.neoforged.fml.common.asm.enumextension.IExtensibleEnum {
    // VALUE_1 在这里表示名称参数
    VALUE_1(0, "value_1", false),
    VALUE_2(1, "value_2", true),
    VALUE_3(2, "value_3");

    ExampleEnum(int arg1, String arg2, boolean arg3) {
        // ...
    }

    ExampleEnum(int arg1, String arg2) {
        this(arg1, arg2, false);
    }

    public static net.neoforged.fml.common.asm.enumextension.ExtensionInfo getExtensionInfo() {
        return net.neoforged.fml.common.asm.enumextension.ExtensionInfo.nonExtended(ExampleEnum.class);
    }
}
```

[jvmdescriptors]: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.3.2
