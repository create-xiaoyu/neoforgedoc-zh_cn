# 配置

配置定义可应用到某个模组实例上的设置和用户偏好。NeoForge 使用基于 [TOML][toml] 文件的配置系统，并用 [NightConfig][nightconfig] 读取。

## 创建配置 {#creating-a-configuration}

可以使用 `IConfigSpec` 的子类型创建配置。NeoForge 通过 `ModConfigSpec` 实现该类型，并通过 `ModConfigSpec.Builder` 启用构造。构建器可以通过 `Builder#push` 创建分节、通过 `Builder#pop` 离开分节，从而把配置值分隔到多个部分中。之后，可以使用以下两种方法之一构建配置：

| 方法 | 描述 |
| :--- | :--- |
| `build` | 创建 `ModConfigSpec`。 |
| `configure` | 创建一个 pair，包含持有配置值的类和 `ModConfigSpec`。 |

:::note
`ModConfigSpec.Builder#configure` 通常与 `static` 块和一个把 `ModConfigSpec.Builder` 作为构造器参数的类一起使用，用于附加并持有这些值：

```java
//定义一个字段，保留 config 和 spec 供之后使用
public static final ExampleConfig CONFIG;
public static final ModConfigSpec CONFIG_SPEC;

private ExampleConfig(ModConfigSpec.Builder builder) {
    // 定义配置使用的属性
    // ...
}

//CONFIG 和 CONFIG_SPEC 都由同一个 builder 构建，因此我们使用 static 块分离属性
static {
    Pair<ExampleConfig, ModConfigSpec> pair =
            new ModConfigSpec.Builder().configure(ExampleConfig::new);
        
    //存储结果值
    CONFIG = pair.getLeft();
    CONFIG_SPEC = pair.getRight();
}
```
:::

每个配置值都可以提供额外上下文，以提供额外行为。上下文必须在配置值完全构建之前定义：

| 方法 | 描述 |
|:-----|:-----|
| `comment` | 提供该配置值作用的描述。可以提供多个字符串以生成多行注释。 |
| `translation` | 提供配置值名称的翻译键。 |
| `worldRestart` | 必须重启世界后配置值才能更改。 |
| `gameRestart` | 必须重启游戏后配置值才能更改。 |

### ConfigValue

可以使用任何 `#define` 方法，通过提供的上下文（如果已定义）构建配置值。

所有配置值方法至少接收两个组成部分：

- 表示变量名称的路径：一个以 `.` 分隔的字符串，表示配置值所在的分节
- 没有有效配置时使用的默认值

`ConfigValue` 特定方法还接收两个额外组成部分：

- 用于确保反序列化对象有效的验证器
- 表示配置值数据类型的类

```java
//把配置属性存储为 public final
public final ModConfigSpec.ConfigValue<String> welcomeMessage;

private ExampleConfig(ModConfigSpec.Builder builder) {
    //定义每个属性
    //一个属性可以是在游戏初始化时记录到控制台的消息
    welcomeMessage = builder.define("welcome_message", "Hello from the config!");
}
```

值本身可以通过 `ConfigValue#get` 获取。这些值还会被缓存，以防止多次从文件读取。

#### 额外配置值类型 {#additional-config-value-types}

- **范围值**
    - 描述：值必须位于定义的边界之间
    - 类类型：`Comparable<T>`
    - 方法名称：`#defineInRange`
    - 额外组成部分：
        - 配置值允许的最小值和最大值
        - 表示配置值数据类型的类

:::note
`DoubleValue`、`IntValue` 和 `LongValue` 都是范围值，分别把类指定为 `Double`、`Integer` 和 `Long`。
:::

- **白名单值**
    - 描述：值必须位于提供的集合中
    - 类类型：`T`
    - 方法名称：`#defineInList`
    - 额外组成部分：
        - 配置允许使用的值集合

- **列表值**
    - 描述：值是一组条目的列表
    - 类类型：`List<T>`
    - 方法名称：`#defineList`，如果列表可以为空则使用 `#defineListAllowEmpty`
    - 额外组成部分：
        - 一个 supplier，在配置界面添加新条目时返回要使用的默认值。
        - 用于确保列表中反序列化元素有效的验证器
        - （可选）用于确保列表条目不会太少或太多的验证器

- **枚举值**
    - 描述：提供集合中的某个枚举值
    - 类类型：`Enum<T>`
    - 方法名称：`#defineEnum`
    - 额外组成部分：
        - 一个 getter，用于把字符串或整数转换为枚举
        - 配置允许使用的值集合

- **布尔值**
    - 描述：一个 `boolean` 值
    - 类类型：`Boolean`
    - 方法名称：`#define`

## 注册配置 {#registering-a-configuration}

构建 `ModConfigSpec` 后，必须注册它，以允许 NeoForge 按需加载、跟踪和同步配置设置。配置应在模组构造器中通过 `ModContainer#registerConfig` 注册。可以用表示配置所属端的[给定类型][configtype]、`ModConfigSpec`，以及可选的配置特定文件名来注册配置。

```java
// 在带有 ModConfigSpec CONFIG_SPEC 的主模组文件中
public ExampleMod(ModContainer container) {
    ...
    //注册配置
    container.registerConfig(ModConfig.Type.COMMON, ExampleConfig.CONFIG_SPEC);
    ...
}
```

### 配置类型 {#configuration-types}

配置类型决定配置文件位于何处、何时加载，以及文件是否通过网络同步。默认情况下，所有配置都会从物理客户端上的 `.minecraft/config` 或物理服务端上的 `<server_folder>/config` 加载。每种配置类型之间的一些细微差异见下面小节。

:::tip
NeoForge 在其代码库中记录了[配置类型][type]。
:::

- `STARTUP`
    - 从配置文件夹在物理客户端和物理服务端上加载
    - 注册后立即读取
    - **不会**通过网络同步
    - 默认后缀为 `-startup`

:::warning
注册在 `STARTUP` 类型下的配置可能导致客户端和服务端不同步，例如该配置被用于禁用内容注册。因此，强烈建议不要使用 `STARTUP` 中的任何配置来启用或禁用可能改变模组内容的功能。
:::

- `CLIENT`
    - **仅**从配置文件夹在物理客户端上加载
        - 此配置类型没有服务端位置
    - 在 `FMLCommonSetupEvent` 触发前立即读取
    - **不会**通过网络同步
    - 默认后缀为 `-client`
- `COMMON`
    - 从配置文件夹在物理客户端和物理服务端上加载
    - 在 `FMLCommonSetupEvent` 触发前立即读取
    - **不会**通过网络同步
    - 默认后缀为 `-common`
- `SERVER`
    - 从配置文件夹在物理客户端和物理服务端上加载
        - 可通过向以下位置添加配置，为每个世界覆盖：
            - 客户端：`.minecraft/saves/<world_name>/serverconfig`
            - 服务端：`<server_folder>/world/serverconfig`
    - 在 `ServerAboutToStartEvent` 触发前立即读取
    - 通过网络同步到客户端
    - 默认后缀为 `-server`

## 配置事件 {#configuration-events}

可以使用 `ModConfigEvent.Loading`、`ModConfigEvent.Reloading` 和 `ModConfigEvent.Unloading` 事件执行配置加载、重新加载或卸载时发生的操作。这些事件必须[注册][events]到模组事件总线。

:::caution
这些事件会为该模组的所有配置调用；应使用提供的 `ModConfig` 对象来表示正在加载或重新加载的是哪个配置。
:::

## 配置界面 {#configuration-screen}

配置界面允许用户在游戏内编辑模组的配置值，而不需要打开任何文件。该界面会自动解析你注册的配置文件并填充界面。

模组可以使用 NeoForge 提供的内置配置界面。模组可以扩展 `ConfigurationScreen` 来改变默认界面的行为，或制作自己的配置界面。模组也可以从零创建自己的界面，并通过下面的扩展点把该自定义界面提供给 NeoForge。

可以在[客户端][client]的模组构造期间，通过注册 `IConfigScreenFactory` 扩展点为模组注册配置界面：

```java
// 在主客户端模组文件中
public ExampleModClient(ModContainer container) {
    ...
    // 这会使用 NeoForge 的 ConfigurationScreen 显示该模组的配置
    container.registerExtensionPoint(IConfigScreenFactory.class, ConfigurationScreen::new);
    ...
}
```

可在游戏中进入“Mods”页面，从侧边栏选择模组，然后点击“Config”按钮来访问配置界面。Startup、Common 和 Client 配置选项始终可在任何时候编辑。Server 配置只在本地游玩某个世界时可在界面中编辑。如果连接到服务器或其他人的局域网世界，Server 配置选项会在界面中禁用。模组配置界面的第一页会显示所有已注册配置文件，供玩家选择要编辑的文件。

:::warning
如果你要制作界面，应为所有配置条目添加翻译键，并在 lang JSON 中定义文本。

可以使用 `ModConfigSpec$Builder#translation` 方法为配置指定翻译键，因此可以把前面的代码扩展为：
```java
ConfigValue<T> value = builder.comment("This value is called 'config_value_name', and is set to defaultValue if no existing config is present")
    .translation("modid.config.config_value_name")
    .define("config_value_name", defaultValue);
```

为了让翻译更容易，打开配置界面并访问所有配置及其子节。然后返回模组列表界面。此时，遇到的所有未翻译配置条目都会打印到控制台。这使你更容易知道要翻译什么，以及翻译键是什么。
:::

[toml]: https://toml.io/
[nightconfig]: https://github.com/TheElectronWill/night-config
[configtype]: #configuration-types
[type]: https://github.com/neoforged/FancyModLoader/blob/aafe4660ae6eff2702ec786dba8e83c69c0d9e91/loader/src/main/java/net/neoforged/fml/config/ModConfig.java#L88-L121
[events]: ../concepts/events.md#registering-an-event-handler
[client]: ../concepts/sides.md#mod
