import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 游戏测试 {#game-test}

游戏测试是一种运行游戏内单元测试的方式。该系统设计为可扩展且可并行运行，以便高效运行大量不同测试。测试对象交互和行为只是此框架众多应用中的一小部分。由于该系统既可以完全在代码中实现，也可以通过[数据包][datapacks]实现，下面会展示两种方式。

## 创建游戏测试 {#creating-a-game-test}

标准游戏测试遵循四个基本步骤：

1. 加载一个结构或模板，其中包含用于测试交互或行为的场景。
1. 提供一个供测试运行的环境。
1. 注册一个用于运行逻辑的函数。如果达到成功状态，则测试成功。否则测试失败，结果会存储在场景旁边的讲台中。
1. 提供一个测试实例，把其他三个对象连接在一起。

## 测试数据 {#the-test-data}

所有测试实例都持有一些 `TestData`，它定义了游戏测试应如何运行，从初始配置到要使用的环境和结构模板。由于 `TestData` 会作为 `MapCodec` 序列化，数据会与所有其他实例特定参数一起存储在文件根级别。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对于某个游戏测试 examplemod:example_test
// 位于 'data/examplemod/test_instance/example_test.json'
{
    // `TestData`

    // 运行测试的环境
    // 指向 'data/examplemod/test_environment/example_environment.json'
    "environment": "examplemod:example_environment",

    // 游戏测试使用的结构
    // 指向 'data/examplemod/structure/example_structure.nbt'
    "structure": "examplemod:example_structure",

    // 游戏测试自动失败前会运行的 tick 数
    "max_ticks": 400,

    // 用于设置游戏测试所需一切内容的 tick 数
    // 这不会计入测试可花费的最大 tick 数
    // 未指定时，默认为 0
    "setup_ticks": 50,

    // 测试是否必须成功，才能把批量运行标记为成功
    // 未指定时，默认为 true
    "required": true,

    // 指定结构和所有后续辅助方法应如何为测试旋转
    // 未指定时，不旋转
    // 可以是 'none'、'clockwise_90'、'180'、'counterclockwise_90'
    "rotation": "clockwise_90",

    // 为 true 时，测试只能通过 `/test` 命令运行
    // 未指定时，默认为 false
    "manual_only": true,

    // 指定测试最多可以重新运行多少次
    // 未指定时，默认为 1
    "max_attempts": 3,

    // 指定测试被标记为成功所需的最少成功次数
    // 它必须小于或等于允许的最大尝试次数
    // 未指定时，默认为 1
    "required_successes": 1,

    // 返回结构边界是否应保持顶部为空
    // 目前只在基于方块的测试实例中使用
    // 未指定时，默认为 false
    "sky_access": false

    // ...
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_INSTANCE, bootstrap -> {
            // 用它获取测试环境
            HolderGetter<TestEnvironmentDefinition<?>> environments = bootstrap.lookup(Registries.TEST_ENVIRONMENT);

            // 注册游戏测试
            // 与测试数据无关的字段已隐藏
            bootstrap.register(..., new FunctionGameTestInstance(...,
                new TestData<>(
                    // 运行测试的环境
                    // 指向 'data/examplemod/test_environment/example_environment.json'
                    environments.getOrThrow(EXAMPLE_ENVIRONMENT),

                    // 游戏测试使用的结构
                    // 指向 'data/examplemod/structure/example_structure.nbt'
                    Identifier.fromNamespaceAndPath("examplemod", "example_structure"),

                    // 游戏测试自动失败前会运行的 tick 数
                    400,

                    // 用于设置游戏测试所需一切内容的 tick 数
                    // 这不会计入测试可花费的最大 tick 数
                    // 未指定时，默认为 0
                    50,

                    // 测试是否必须成功，才能把批量运行标记为成功
                    // 未指定时，默认为 true
                    true,

                    // 指定结构和所有后续辅助方法应如何为测试旋转
                    // 未指定时，不旋转
                    // 可以是 'none'、'clockwise_90'、'180'、'counterclockwise_90'
                    Rotation.CLOCKWISE_90,

                    // 为 true 时，测试只能通过 `/test` 命令运行
                    // 未指定时，默认为 false
                    true,

                    // 指定测试最多可以重新运行多少次
                    // 未指定时，默认为 1
                    3,

                    // 指定测试被标记为成功所需的最少成功次数
                    // 它必须小于或等于允许的最大尝试次数
                    // 未指定时，默认为 1
                    1,

                    // 返回结构边界是否应保持顶部为空
                    // 目前只在基于方块的测试实例中使用
                    // 未指定时，默认为 false
                    false
                )
            ));
        })
    );
}
```

</TabItem>
</Tabs>

## 结构模板 {#structure-templates}

游戏测试在由结构或模板加载的场景中执行。所有模板都定义场景的尺寸，以及会被加载的初始数据（方块和实体）。模板必须作为 `.nbt` 文件存储在 `data/<namespace>/structure` 中。`TestData#structure` 使用相对 `Identifier` 引用 NBT 文件（例如 `examplemod:example_structure` 指向 `data/examplemod/structure/example_structure.nbt`）。

## 测试环境 {#test-environments}

所有游戏测试都在某个 `TestEnvironmentDefinition` 中运行，它决定当前 `ServerLevel` 应如何设置。随后，一旦测试完成，环境会被拆除，让下一个或下一批实例运行。所有环境都会批处理，这意味着如果多个测试实例拥有相同环境，它们会同时运行。所有测试环境都位于 `data/<namespace>/test_environment/<path>.json`。

原版提供了 `minecraft:default`，它不会修改 `ServerLevel`。不过，还有其他受支持的定义类型可用于构造环境。

### 游戏规则 {#game-rules}

此环境类型会设置测试使用的游戏规则。拆除期间，游戏规则会重置为其默认值。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "minecraft:game_rules",

    // 游戏规则到其设置值的映射
    "rules": {
        "minecraft:fire_damage": false,
        "minecraft:players_sleeping_percentage": 50
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new TestEnvironmentDefinition.SetGameRules(
                    new GameRuleMap.Builder()
                        // 游戏规则到其设置值的映射
                        .set(GameRules.FIRE_DAMAGE, false)
                        .set(GameRules.PLAYERS_SLEEPING_PERCENTAGE, 50)
                        .build()
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

### 时钟时间 {#clock-time}

此环境类型会把指定 `WorldClock` 的时间设置为某个非负整数，类似于使用 `/time of <clock> set <number>` 命令。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "minecraft:clock_time",

    // 要设置时间的时钟
    // 指向 `data/<namespace>/world_clock/<path>.json` 中已注册的时钟
    "clock": "minecraft:overworld",

    // 设置该时钟的时间
    "time": 13000
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {
            // 获取时钟
            HolderGetter<WorldClock> clocks = bootstrap.lookup(Registries.WORLD_CLOCK);

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new TestEnvironmentDefinition.ClockTime(
                    // 要设置时间的时钟
                    clocks.getOrThrow(WorldClocks.OVERWORLD),
                    // 设置该时钟的时间
                    13000
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

### 时间线属性 {#timeline-attributes}

此环境类型会设置应用到关卡中环境属性的时间线。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "minecraft:timeline_attributes",

    // 要应用到关卡的时间线
    "timelines": [
        "minecraft:day",
        "minecraft:moon"
    ]
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {
            // 获取时间线
            HolderGetter<Timeline> timelines = bootstrap.lookup(Registries.TIMELINE);

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new TestEnvironmentDefinition.Timelines(
                    // 要应用到关卡的时间线
                    List.of(
                        timelines.getOrThrow(Timelines.OVERWORLD_DAY),
                        timelines.getOrThrow(Timelines.MOON)
                    )
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

### 天气 {#weather}

此环境类型会设置天气，类似于使用 `/weather` 命令。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "minecraft:weather",

    // 可以是三个值之一：
    // - clear   （无天气）
    // - rain    （下雨）
    // - thunder （下雨和雷暴）
    "weather": "thunder"
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new TestEnvironmentDefinition.Weather(
                    // 可以是三个值之一：
                    // - clear   （无天气）
                    // - rain    （下雨）
                    // - thunder （下雨和雷暴）
                    TestEnvironmentDefinition.Weather.Type.THUNDER
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

### Minecraft 函数 {#minecraft-functions}

此环境类型分别向设置和拆除关卡提供两个指向 `mcfunction` 的 Identifier。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "minecraft:function",

    // 要使用的 setup mcfunction
    // 未指定时，不会运行任何内容
    // 指向 'data/examplemod/function/example/setup.mcfunction'
    "setup": "examplemod:example/setup",

    // 要使用的 teardown mcfunction
    // 未指定时，不会运行任何内容
    // 指向 'data/examplemod/function/example/teardown.mcfunction'
    "teardown": "examplemod:example/teardown"
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new TestEnvironmentDefinition.Functions(
                    // 要使用的 setup mcfunction
                    // 未指定时，不会运行任何内容
                    // 指向 'data/examplemod/function/example/setup.mcfunction'
                    Optional.of(Identifier.fromNamespaceAndPath("examplemod", "example/setup")),

                    // 要使用的 teardown mcfunction
                    // 未指定时，不会运行任何内容
                    // 指向 'data/examplemod/function/example/teardown.mcfunction'
                    Optional.of(Identifier.fromNamespaceAndPath("examplemod", "example/teardown"))
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

### 组合 {#composites}

可以使用组合环境类型合并多个环境。定义列表可以接收对现有定义的引用，也可以接收内联定义。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "minecraft:all_of",

    // 要使用的测试环境列表
    // 可以指定注册名，也可以指定环境本身
    "definitions": [
        // 指向 'data/minecraft/test_environment/default.json'
        "minecraft:default",
        {
            // 原始环境定义
            "type": "..."
        }
        // ...
    ]
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {
            // 获取现有环境
            HolderGetter<TestEnvironmentDefinition<?>> environments = bootstrap.lookup(Registries.TEST_ENVIRONMENT);

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new TestEnvironmentDefinition.AllOf(
                    List.of(
                        // 指向 'data/minecraft/test_environment/default.json'
                        environments.getOrThrow(GameTestEnvironments.DEFAULT_KEY),
                        Holder.direct(
                            // 在这里创建新的 TestEnvironmentDefinition
                            ...
                        )
                        // ...
                    )
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

### 自定义定义类型 {#custom-definition-types}

自定义 `TestEnvironmentDefinition<SavedDataType>` 类型提供三个方法：`setup` 用于修改 `ServerLevel` 并返回先前的 `SavedDataType` 泛型状态，`teardown` 用于使用 `SavedDataType` 重置已修改内容，`codec` 用于提供编码和解码该类型的 `MapCodec`：

```java
public record ExampleEnvironmentType(int value1, boolean value2) implements TestEnvironmentDefinition<Pair<Integer, Boolean>> {

    // 构造要注册的 map codec
    public static final MapCodec<ExampleEnvironmentType> CODEC = RecordCodecBuilder.mapCodec(instance -> instance.group(
            Codec.INT.fieldOf("value1").forGetter(ExampleEnvironmentType::value1),
            Codec.BOOL.fieldOf("value2").forGetter(ExampleEnvironmentType::value2)
        ).apply(instance, ExampleEnvironmentType::new)
    );

    @Override
    public Pair<Integer, Boolean> setup(ServerLevel level) {
        // 在这里设置任何必要内容
        // 返回被修改关卡数据的原始值
    }

    @Override
    public void teardown(ServerLevel level, Pair<Integer, Boolean> originalState) {
        // 撤销 setup 方法中更改的任何内容
        // 这里使用原始状态来重置数据
    }

    @Override
    public MapCodec<ExampleEnvironmentType> codec() {
        return CODEC;
    }
}
```

然后，可以[注册][registered]该 `MapCodec`：


```java
public static final DeferredRegister<MapCodec<? extends TestEnvironmentDefinition>> TEST_ENVIRONMENT_DEFINITION_TYPES = DeferredRegister.create(
        BuiltInRegistries.TEST_ENVIRONMENT_DEFINITION_TYPE,
        "examplemod"
);

public static final Supplier<MapCodec<ExampleEnvironmentType>> EXAMPLE_ENVIRONMENT_CODEC = TEST_ENVIRONMENT_DEFINITION_TYPES.register(
    "example_environment_type",
    () -> ExampleEnvironmentType.CODEC
);
```

最后，该类型就可以在你的环境定义中使用：

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// examplemod:example_environment
// 位于 'data/examplemod/test_environment/example_environment.json'
{
    "type": "examplemod:example_environment_type",

    "value1": 0,
    "value2": true
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_ENVIRONMENT, bootstrap -> {

            // 注册环境
            bootstrap.register(
                EXAMPLE_ENVIRONMENT,
                new ExampleEnvironmentType(
                    0, true
                )
            );
        })
    );
}
```

</TabItem>
</Tabs>

## 测试函数 {#the-test-function}

游戏测试的基本概念围绕运行某个方法展开，该方法接收 `GameTestHelper` 并且不返回任何内容。调用 `GameTestHelper` 中的方法会决定测试成功还是失败。每个测试函数都会被[注册][registered]，允许它在测试实例中被引用：

```java
public class ExampleFunctions {

    // 这是我们的示例函数
    public static void exampleTest(GameTestHelper helper) {
        // 做一些事情
    }
}

// 注册我们的函数以供使用
public static final DeferredRegister<Consumer<GameTestHelper>> TEST_FUNCTION = DeferredRegister.create(
        BuiltInRegistries.TEST_FUNCTION,
        "examplemod"
);

public static final DeferredHolder<Consumer<GameTestHelper>, Consumer<GameTestHelper>> EXAMPLE_FUNCTION = TEST_FUNCTION.register(
    "example_function",
    () -> ExampleFunctions::exampleTest
);
```

### 相对定位 {#relative-positioning}

所有测试函数都会使用结构方块的当前位置，把结构模板场景中的相对坐标转换为其绝对坐标。为了方便在相对定位和绝对定位之间转换，可以分别使用 `GameTestHelper#absolutePos` 和 `GameTestHelper#relativePos`。

结构模板的相对位置可以在游戏中通过[test 命令][test]加载结构、把玩家放到想要的位置，最后运行 `/test pos` 命令获得。该命令会获取玩家相对于玩家 200 方块范围内最近结构的坐标。命令会将相对位置作为聊天中的可复制文本组件导出，以便用作 final 局部变量。

:::tip
`/test pos` 生成的局部变量可以通过把引用名称追加到命令末尾来指定：

```bash
/test pos <var> # 导出 'final BlockPos <var> = new BlockPos(...);'
```
:::

### 成功完成 {#successful-completion}

测试函数负责一件事：在有效完成时将测试标记为成功。如果在超时前没有达到成功状态（由 `TestData#maxTicks` 定义），则测试自动失败。

`GameTestHelper` 中有许多抽象方法可用于定义成功状态；不过，有四个方法尤其重要，需要了解。

| 方法 | 描述 |
|:---:|:---|
| `#succeed` | 测试被标记为成功。 |
| `#succeedIf` | 立即测试提供的 `Runnable`，如果未抛出 `GameTestAssertException` 则成功。如果测试未在当前 tick 成功，则标记为失败。 |
| `#succeedWhen` | 每 tick 测试提供的 `Runnable` 直到超时，并在某个 tick 上检查未抛出 `GameTestAssertException` 时成功。 |
| `#succeedOnTickWhen` | 在指定 tick 测试提供的 `Runnable`，如果未抛出 `GameTestAssertException` 则成功。如果 `Runnable` 在任何其他 tick 成功，则标记为失败。 |

:::caution
游戏测试会每 tick 执行，直到测试被标记为成功。因此，安排在给定 tick 成功的方法必须小心，始终在任何先前 tick 上失败。
:::

### 调度动作 {#scheduling-actions}

并非所有动作都会在测试开始时发生。动作可以安排在特定时间或间隔发生：

| 方法 | 描述 |
|:---:|:---|
| `#runAtTickTime` | 动作在指定 tick 运行。 |
| `#runAfterDelay` | 动作在当前 tick 之后 `x` tick 运行。 |
| `#onEachTick` | 动作每 tick 运行。 |

### 断言 {#assertions}

在游戏测试期间，可以随时进行断言，以检查给定条件是否为 true。`GameTestHelper` 中有许多断言方法；不过，简化来看，就是在适当状态未满足时抛出 `GameTestAssertException`。

## 注册测试实例 {#registering-the-test-instance}

拿到 `TestData`、`TestEnvironmentDefinition` 和测试函数后，我们现在可以通过 `GameTestInstance` 把所有内容连接起来。每个测试实例都表示一个要运行的单个游戏测试。所有测试实例都位于 `data/<namespace>/test_instance/<path>.json`。

### 基于函数的测试 {#function-based-tests}

`FunctionGameTestInstance` 会把 `TestData` 连接到某个已注册测试函数。调用测试实例时，它会运行该测试函数。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对于某个游戏测试 examplemod:example_test
// 位于 'data/examplemod/test_instance/example_test.json'
{
    // `TestData`

    "environment": "examplemod:example_environment",
    "structure": "examplemod:example_structure",
    "max_ticks": 400,
    "setup_ticks": 50,
    "required": true,
    "rotation": "clockwise_90",
    "manual_only": true,
    "max_attempts": 3,
    "required_successes": 1,
    "sky_access": false,

    // `FunctionGameTestInstance`
    "type": "minecraft:function",

    // 指向测试函数注册表中的 'Consumer<GameTestHelper>'
    "function": "examplemod:example_function"
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 测试实例键
public static final ResourceKey<GameTestInstance> EXAMPLE_TEST_INSTANCE = ResourceKey.create(
    Registries.TEST_INSTANCE,
    Identifier.fromNamespaceAndPath("examplemod", "example_test")
);

// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_INSTANCE, bootstrap -> {
            // 用它获取测试环境
            HolderGetter<TestEnvironmentDefinition<?>> environments = bootstrap.lookup(Registries.TEST_ENVIRONMENT);

            // 注册游戏测试
            // 与测试数据无关的字段已隐藏
            bootstrap.register(EXAMPLE_TEST_INSTANCE,
                new FunctionGameTestInstance(
                    // 指向测试函数注册表中的 'Consumer<GameTestHelper>'
                    EXAMPLE_FUNCTION.getKey()
                    new TestData<>(
                        environments.getOrThrow(EXAMPLE_ENVIRONMENT),
                        Identifier.fromNamespaceAndPath("examplemod", "example_structure"),
                        400,
                        50,
                        true,
                        Rotation.CLOCKWISE_90,
                        true,
                        3,
                        1,
                        false
                    )
            ));
        })
    );
}
```

</TabItem>
</Tabs>

### 基于方块的测试 {#block-based-tests}

`BlockBasedTestInstance` 是一种特殊测试实例，它依赖 `Blocks#TEST_BLOCK` 发送和接收的红石信号。为了让此测试工作，结构模板必须包含至少两个测试方块：一个且仅一个设为 `TestBlockMode#START`，另一个设为 `TestBlockMode#ACCEPT`。测试开始时，起始测试方块会被触发，发送一个持续一 tick 的 15 级信号脉冲。预期该信号最终会触发处于 `LOG`、`FAIL` 或 `ACCEPT` 状态的其他测试方块。`LOG` 测试方块被激活时也会发送一个 15 级信号脉冲。`ACCEPT` 和 `FAIL` 测试方块会分别使测试实例成功或失败。在给定 tick 上，`ACCEPT` 始终优先于 `FAIL`。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对于某个游戏测试 examplemod:example_test
// 位于 'data/examplemod/test_instance/example_test.json'
{
    // `TestData`

    "environment": "examplemod:example_environment",
    "structure": "examplemod:example_structure",
    "max_ticks": 400,
    "setup_ticks": 50,
    "required": true,
    "rotation": "clockwise_90",
    "manual_only": true,
    "max_attempts": 3,
    "required_successes": 1,
    "sky_access": false,

    // `BlockBasedTestInstance`
    "type": "minecraft:block_based"
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 测试实例键
public static final ResourceKey<GameTestInstance> EXAMPLE_TEST_INSTANCE = ResourceKey.create(
    Registries.TEST_INSTANCE,
    Identifier.fromNamespaceAndPath("examplemod", "example_test")
);

// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_INSTANCE, bootstrap -> {
            // 用它获取测试环境
            HolderGetter<TestEnvironmentDefinition<?>> environments = bootstrap.lookup(Registries.TEST_ENVIRONMENT);

            // 注册游戏测试
            // 与测试数据无关的字段已隐藏
            bootstrap.register(EXAMPLE_TEST_INSTANCE,
                new BlockBasedTestInstance(
                    new TestData<>(
                        environments.getOrThrow(EXAMPLE_ENVIRONMENT),
                        Identifier.fromNamespaceAndPath("examplemod", "example_structure"),
                        400,
                        50,
                        true,
                        Rotation.CLOCKWISE_90,
                        true,
                        3,
                        1,
                        false
                    )
            ));
        })
    );
}
```

</TabItem>
</Tabs>

### 自定义测试实例 {#custom-test-instances}

如果出于任何原因需要实现自己的测试逻辑，可以扩展 `GameTestInstance`。必须实现两个方法：`run`，表示测试函数；以及 `typeDescription`，提供测试实例的描述。如果测试实例应在数据生成中使用，它必须拥有一个可被[注册][registered]的 `MapCodec`。

```java
public class ExampleTestInstance extends GameTestInstance {

    public ExampleTestInstance(int value1, boolean value2, TestData<Holder<TestEnvironmentDefinition>> info) {
        super(info);
    }

    @Override
    public void run(GameTestHelper helper) {
        // 运行你想要的任何游戏测试命令
        helper.assertBlockPresent(...);

        // 确保你有某种成功方式
        helper.succeedIf(() -> ...);
    }

    @Override
    public MapCodec<ExampleTestInstance> codec() {
        return EXAMPLE_INSTANCE_CODEC.get();
    }

    @Override
    protected MutableComponent typeDescription() {
        // 提供关于此测试预期内容的描述
        // 应使用可翻译 component
        return Component.literal("Example Test Instance");
    }
}

// 注册我们的测试实例以供使用
public static final DeferredRegister<MapCodec<? extends GameTestInstance>> TEST_INSTANCE = DeferredRegister.create(
        BuiltInRegistries.TEST_INSTANCE_TYPE,
        "examplemod"
);

public static final Supplier<MapCodec<? extends GameTestInstance>> EXAMPLE_INSTANCE_CODEC = TEST_INSTANCE.register(
    "example_test_instance",
    () -> RecordCodecBuilder.mapCodec(instance -> instance.group(
            Codec.INT.fieldOf("value1").forGetter(test -> test.value1),
            Codec.BOOL.fieldOf("value2").forGetter(test -> test.value2),
            TestData.CODEC.forGetter(ExampleTestInstance::info)
        ).apply(instance, ExampleTestInstance::new)
    )
);
```

然后，该测试实例可以在数据包中使用：

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对于某个游戏测试 examplemod:example_test
// 位于 'data/examplemod/test_instance/example_test.json'
{
    // `TestData`

    "environment": "examplemod:example_environment",
    "structure": "examplemod:example_structure",
    "max_ticks": 400,
    "setup_ticks": 50,
    "required": true,
    "rotation": "clockwise_90",
    "manual_only": true,
    "max_attempts": 3,
    "required_successes": 1,
    "sky_access": false,

    // `ExampleTestInstance`
    "type": "examplemod:example_test_instance",

    "value1": 0,
    "value2": true
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 测试实例键
public static final ResourceKey<GameTestInstance> EXAMPLE_TEST_INSTANCE = ResourceKey.create(
    Registries.TEST_INSTANCE,
    Identifier.fromNamespaceAndPath("examplemod", "example_test")
);

// 假设我们有某个测试环境
public static final ResourceKey<TestEnvironmentDefinition<?>> EXAMPLE_ENVIRONMENT = ResourceKey.create(
    Registries.TEST_ENVIRONMENT,
    Identifier.fromNamespaceAndPath("examplemod", "example_environment")
);

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(
        new RegistrySetBuilder().add(Registries.TEST_INSTANCE, bootstrap -> {
            // 用它获取测试环境
            HolderGetter<TestEnvironmentDefinition<?>> environments = bootstrap.lookup(Registries.TEST_ENVIRONMENT);

            // 注册游戏测试
            // 与测试数据无关的字段已隐藏
            bootstrap.register(EXAMPLE_TEST_INSTANCE,
                new ExampleTestInstance(
                    0,
                    true,
                    new TestData<>(
                        environments.getOrThrow(EXAMPLE_ENVIRONMENT),
                        Identifier.fromNamespaceAndPath("examplemod", "example_structure"),
                        400,
                        50,
                        true,
                        Rotation.CLOCKWISE_90,
                        true,
                        3,
                        1,
                        false
                    )
            ));
        })
    );
}
```

</TabItem>
</Tabs>

### 跳过数据包 {#skipping-the-datapack}

如果不想使用数据包构造游戏测试，可以改为在[模组事件总线][event]上监听 `RegisterGameTestsEvent`，并分别通过 `registerEnvironment` 和 `registerTest` 注册环境和测试实例。

```java
@SubscribeEvent // 在模组事件总线上
public static void registerTests(RegisterGameTestsEvent event) {
    Holder<TestEnvironmentDefinition<?>> environment = event.registerEnvironment(
        // 测试环境名称
        EXAMPLE_ENVIRONMENT.identifier(),
        // 测试环境定义 varargs
        new ExampleEnvironmentType(
            0, true
        )
    );

    event.registerTest(
        // 测试实例名称
        EXAMPLE_TEST_INSTANCE.identifier(),
        new ExampleTestInstance(
            0,
            true,
            new TestData<>(
                environment,
                Identifier.fromNamespaceAndPath("examplemod", "example_structure"),
                400,
                50,
                true,
                Rotation.CLOCKWISE_90,
                true,
                3,
                1,
                false
            )
        )
    );
}
```

## 运行游戏测试 {#running-game-tests}

游戏测试可以使用 `/test` 命令运行。`test` 命令高度可配置；不过，对于运行测试而言，只有少数几个比较重要：

| 子命令 | 描述 |
|:------:|:-----|
| `run` | 运行指定测试：`run <test_name>`。 |
| `runall` | 运行所有可用测试。 |
| `runclosest` | 运行玩家 15 方块范围内最近的测试。 |
| `runthese` | 运行玩家 200 方块范围内的测试。 |
| `runfailed` | 运行上一次运行中失败的所有测试。 |

:::note
子命令跟在 test 命令之后：`/test <subcommand>`。
:::

## 构建脚本配置 {#buildscript-configurations}

游戏测试在构建脚本（`build.gradle` 文件）中提供额外配置设置，用于在不同设置中运行和集成。

### 游戏测试服务端运行配置 {#game-test-server-run-configuration}

游戏测试服务器 是一种特殊配置，会运行构建服务器。构建服务器返回一个退出码，值为必需且失败的游戏测试数量。所有失败测试，无论必需还是可选，都会被记录。可以使用 `gradlew runGameTestServer` 运行此服务器。

### 在其他运行配置中启用游戏测试 {#enabling-game-tests-in-other-run-configurations}

默认情况下，只有 `client` 和 `gameTestServer` 运行配置启用了游戏测试。如果另一个运行配置也应运行游戏测试，则必须把 `neoforge.enableGameTest` 属性设置为 `true`。

```gradle
// 在运行配置内部
property 'neoforge.enableGameTest', 'true'
```

[datapacks]: ../resources/index.md#data
[registered]: ../concepts/registries.md#methods-for-registering
[test]: #running-game-tests
[event]: ../concepts/events.md#registering-an-event-handler
