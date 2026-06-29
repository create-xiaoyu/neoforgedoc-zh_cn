# 配置 {#configuration}

配置定义了可应用于模组实例的设置和用户偏好。NeoForge 使用基于 [TOML][toml] 文件的配置系统，并通过 [NightConfig][nightconfig] 读取。

## 创建配置 {#creating-a-configuration}

可以使用 `IConfigSpec` 的子类型创建配置。NeoForge 通过 `ModConfigSpec` 实现该类型，并通过 `ModConfigSpec.Builder` 构造它。builder 可以通过 `Builder#push` 创建一个区段、通过 `Builder#pop` 离开一个区段，从而将配置值分隔到不同区段中。之后，可以使用以下两种方法之一构建配置：

| 方法 | 描述 |
|:-----|:-----|
| `build` | 创建 `ModConfigSpec`。 |
| `configure` | 创建一个由保存配置值的类和 `ModConfigSpec` 组成的 pair。 |

:::note
`ModConfigSpec.Builder#configure` 通常与 `static` 块，以及一个在构造函数中接收 `ModConfigSpec.Builder` 的类一起使用，用于附加并保存这些值：

```java
// 位于某个 config 类中
ExampleConfig(ModConfigSpec.Builder builder) {
  // 在 final 字段中定义值
}

// 位于构造函数可访问的位置
static {
  Pair<ExampleConfig, ModConfigSpec> pair = new ModConfigSpec.Builder()
    .configure(ExampleConfig::new);
  // 将 pair 的值存储到某个常量字段中
}
```
:::

每个配置值都可以附加额外上下文，以提供额外行为。上下文必须在配置值完全构建之前定义：

| 方法 | 描述 |
|:-----|:-----|
| `comment` | 提供该配置值作用的描述。可以提供多个字符串作为多行注释。 |
| `translation` | 提供配置值名称的翻译键。 |
| `worldRestart` | 修改该配置值前必须重启世界。 |

### ConfigValue

配置值可以使用任意 `#define` 方法，配合已提供的上下文（如果已定义）构建。

所有配置值方法都至少接收两个部分：

- 一个表示变量名称的路径：用 `.` 分隔的字符串，表示该配置值所在的区段
- 没有有效配置时使用的默认值

`ConfigValue` 专用方法还接收两个额外部分：

- 一个验证器，用于确保反序列化后的对象有效
- 一个表示配置值数据类型的类

```java
// 对于某个 ModConfigSpec.Builder builder
ConfigValue<T> value = builder.comment("Comment")
  .define("config_value_name", defaultValue);
```

值本身可以通过 `ConfigValue#get` 获取。值还会被缓存，以避免多次从文件读取。

#### 其他配置值类型 {#additional-config-value-types}

- **范围值**
    - 描述：值必须位于定义的边界之间
    - 类类型：`Comparable<T>`
    - 方法名：`#defineInRange`
    - 额外部分：
      - 配置值可取的最小值和最大值
      - 一个表示配置值数据类型的类

:::note
`DoubleValue`、`IntValue` 和 `LongValue` 都是范围值，它们分别将类指定为 `Double`、`Integer` 和 `Long`。
:::

- **白名单值**
    - 描述：值必须位于提供的集合中
    - 类类型：`T`
    - 方法名：`#defineInList`
    - 额外部分：
      - 配置可取值的允许集合

- **列表值**
    - 描述：值是条目列表
    - 类类型：`List<T>`
    - 方法名：`#defineList`；如果列表可为空，则为 `#defineListAllowEmpty`
    - 额外部分：
      - 一个验证器，用于确保列表中反序列化出来的元素有效

- **枚举值**
    - 描述：提供集合中的某个枚举值
    - 类类型：`Enum<T>`
    - 方法名：`#defineEnum`
    - 额外部分：
      - 一个 getter，用于把字符串或整数转换为枚举
      - 配置可取值的允许集合

- **布尔值**
    - 描述：一个 `boolean` 值
    - 类类型：`Boolean`
    - 方法名：`#define`

## 注册配置 {#registering-a-configuration}

构建出 `ModConfigSpec` 后，必须注册它，让 NeoForge 能够按需加载、跟踪和同步配置设置。配置应在模组构造函数中通过 `ModLoadingContext#registerConfig` 注册。注册配置时可以提供一个表示该配置所属侧的类型、`ModConfigSpec`，以及可选的特定配置文件名。

```java
// 位于带有 ModConfigSpec CONFIG_SPEC 的模组构造函数中
ModLoadingContext.get().registerConfig(Type.COMMON, CONFIG_SPEC);
```

以下是可用配置类型列表：

| 类型 | 加载位置 | 同步到客户端 | 客户端位置 | 服务端位置 | 默认文件后缀 |
|:----:|:--------:|:------------:|:----------:|:----------:|:------------|
| CLIENT | 仅客户端侧 | 否 | `.minecraft/config` | N/A | `-client` |
| COMMON | 两侧 | 否 | `.minecraft/config` | `<server_folder>/config` | `-common` |
| SERVER | 仅服务端侧 | 是 | `.minecraft/saves/<level_name>/serverconfig` | `<server_folder>/world/serverconfig` | `-server` |

:::tip
NeoForge 在其代码库中记录了[配置类型][type]。
:::

## 配置事件 {#configuration-events}

每当配置被加载或重新加载时要执行的操作，可以通过 `ModConfigEvent.Loading` 和 `ModConfigEvent.Reloading` 事件完成。这些事件必须[注册][events]到模组事件总线。

:::caution
这些事件会针对该模组的所有配置调用；应使用提供的 `ModConfig` 对象来表示正在加载或重新加载的是哪个配置。
:::

[toml]: https://toml.io/
[nightconfig]: https://github.com/TheElectronWill/night-config
[type]: https://github.com/neoforged/FancyModLoader/blob/19d6326b810233e683f1beb3d28e41372e1e89d1/core/src/main/java/net/neoforged/fml/config/ModConfig.java#L83-L111
[events]: ../concepts/events.md#registering-an-event-handler
