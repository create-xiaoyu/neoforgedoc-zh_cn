# 按键映射

按键映射（或按键绑定）定义了应绑定到某种输入的特定动作：鼠标点击、按键按下等。只要客户端可以接收输入，就可以检查由按键映射定义的每个动作。此外，每个按键映射都可以通过[控制选项菜单][controls]分配到任意输入。

## 注册 `KeyMapping` {#registering-a-keymapping}

可以通过只在物理客户端监听[模组事件总线][eventbus]上的 `RegisterKeyMappingsEvent` 并调用 `#register` 来注册 `KeyMapping`。

```java
// 在某个仅物理客户端类中

// 按键映射会延迟初始化，因此在注册前它并不存在
public static final Lazy<KeyMapping> EXAMPLE_MAPPING = Lazy.of(() -> /*...*/);

@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerBindings(RegisterKeyMappingsEvent event) {
    event.register(EXAMPLE_MAPPING.get());
}
```

## 创建 `KeyMapping` {#creating-a-keymapping}

可以使用 `KeyMapping` 的构造器创建它。`KeyMapping` 接收一个定义映射名称的[翻译键][tk]、该映射的默认输入，以及一个 `KeyMapping.Category`，用于定义该映射在[控制选项菜单][controls]中所属的类别。

:::tip
可以通过创建带有 `Identifier` 的新 `KeyMapping.Category`，并只在[物理客户端][sides]通过[模组事件总线][eventbus]上的 `RegisterKeyMappingsEvent#registerCategory` 注册它，将 `KeyMapping` 添加到自定义类别。该类别的关联[翻译键][tk]为 `key.category.<namespace>.<path>`。

```java
public static final KeyMapping.Category EXAMPLE_CATEGORY = new KeyMapping.Category(Identifier.fromNamespaceAndPath("examplemod", "category"));

@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerBindings(RegisterKeyMappingsEvent event) {
    // 注册类别
    event.registerCategory(EXAMPLE_CATEGORY);

    // 注册使用该类别的绑定
    event.register(EXAMPLE_MAPPING.get());
}
```

:::

### 默认输入 {#default-inputs}

每个按键映射都有一个关联的默认输入。它通过 `InputConstants.Key` 提供。每个输入都由一个 `InputConstants.Type` 和一个整数组成，前者定义提供输入的设备，后者定义该设备上关联输入的标识符。

原版提供三种输入类型：`KEYSYM`，通过提供的 `GLFW` 按键 token 定义键盘；`SCANCODE`，通过平台特定扫描码定义键盘；以及 `MOUSE`，定义鼠标。

:::note
对于键盘，强烈建议使用 `KEYSYM` 而不是 `SCANCODE`，因为 `GLFW` 按键 token 不绑定到任何特定系统。你可以在 [GLFW 文档][keyinput]中阅读更多内容。
:::

整数取决于提供的类型。所有输入码都定义在 `GLFW` 中：`KEYSYM` token 以 `GLFW_KEY_*` 为前缀，而 `MOUSE` 代码以 `GLFW_MOUSE_*` 为前缀。

```java
new KeyMapping(
    "key.examplemod.example1", // 会使用此翻译键本地化
    InputConstants.Type.KEYSYM, // 默认映射在键盘上
    GLFW.GLFW_KEY_P, // 默认按键是 P
    KeyMapping.Category.MISC // 映射会在 misc 类别中
)
```

:::note
如果按键映射不应映射到默认输入，则输入应设为 `InputConstants#UNKNOWN`。原版构造器会要求你通过 `InputConstants$Key#getValue` 提取输入码，而 NeoForge 构造器可以直接提供原始输入字段。
:::

### `IKeyConflictContext`

并非所有映射都在每个上下文中使用。有些映射只在 GUI 中使用，而其他映射只在游戏中使用。为了避免在不同上下文中使用相同按键的映射彼此冲突，可以分配一个 `IKeyConflictContext`。

每个冲突上下文都包含两个方法：`#isActive`，定义映射是否能在当前游戏状态下使用；以及 `#conflicts`，定义该映射是否与同一或不同冲突上下文中的某个按键冲突。

目前，NeoForge 通过 `KeyConflictContext` 定义了三个基础上下文：`UNIVERSAL`，默认值，表示按键可在每个上下文中使用；`GUI`，表示映射只能在 `Screen` 打开时使用；以及 `IN_GAME`，表示映射只能在没有打开 `Screen` 时使用。可以通过实现 `IKeyConflictContext` 创建新的冲突上下文。

```java
new KeyMapping(
    "key.examplemod.example2",
    KeyConflictContext.GUI, // 映射只能在屏幕打开时使用
    InputConstants.Type.MOUSE, // 默认映射在鼠标上
    GLFW.GLFW_MOUSE_BUTTON_LEFT, // 默认鼠标输入是左键
    EXAMPLE_CATEGORY // 映射会在新的 example 类别中
)
```

### `KeyModifier`

模组作者可能不希望在按住修饰键时映射具有相同行为（例如 `G` 与 `CTRL + G`）。为解决这一点，NeoForge 向构造器添加了额外参数，接收一个 `KeyModifier`，它可以对任何输入应用 control（`KeyModifier#CONTROL`）、shift（`KeyModifier#SHIFT`）或 alt（`KeyModifier#ALT`）。`KeyModifier#NONE` 是默认值，不会应用任何修饰键。

可以在[控制选项菜单][controls]中按住修饰键和关联输入来添加修饰符。

```java
new KeyMapping(
    "key.examplemod.example3",
    KeyConflictContext.UNIVERSAL,
    KeyModifier.SHIFT, // 默认映射要求按住 shift
    InputConstants.Type.KEYSYM, // 默认映射在键盘上
    GLFW.GLFW_KEY_G, // 默认按键是 G
    KeyMapping.Category.MISC
)
```

## 检查 `KeyMapping` {#checking-a-keymapping}

可以检查 `KeyMapping` 是否已被点击。根据检查时机，可以在条件中使用该映射以应用关联逻辑。

### 游戏内 {#within-the-game}

在游戏内，应通过监听[事件总线][eventbus]上的 `ClientTickEvent.Post`，并在 while 循环中检查 `KeyMapping#consumeClick` 来检查映射。`#consumeClick` 只会按输入被执行且尚未被处理的次数返回 `true`，因此不会无限卡住游戏。

```java
@SubscribeEvent // 在游戏事件总线上，且仅在物理客户端
public static void onClientTick(ClientTickEvent.Post event) {
    while (EXAMPLE_MAPPING.get().consumeClick()) {
        // 在这里执行点击时要执行的逻辑
    }
}
```

:::caution
不要使用 `InputEvent` 作为 `ClientTickEvent.Post` 的替代。键盘和鼠标输入有各自独立事件，因此它们不会处理任何额外输入。
:::

### GUI 内 {#inside-a-gui}

在 GUI 内，可以在某个 `GuiEventListener` 方法中使用 `IKeyMappingExtension#isActiveAndMatches` 检查映射。最常检查的方法是 `#keyPressed` 和 `#mouseClicked`。

`#keyPressed` 接收一个 `KeyEvent`，其中包含 `GLFW` 按键 token、平台特定扫描码，以及按住的修饰键 bitfield。可以使用 `InputConstants#getKey` 创建输入，并用它对映射进行检查。修饰键已经在映射方法本身内部检查。

```java
// 在某个 Screen 子类中
@Override
public boolean keyPressed(KeyEvent event) {
    if (EXAMPLE_MAPPING.get().isActiveAndMatches(InputConstants.getKey(event))) {
        // 在这里执行按键按下时要执行的逻辑
        return true;
    }
    return super.keyPressed(event);
} 
```

:::note
如果你并不拥有想检查**按键**的屏幕，可以改为在[游戏事件总线][eventbus]上监听 `ScreenEvent.KeyPressed` 的 `Pre` 或 `Post` 事件。
:::

`#mouseClicked` 接收一个 `MouseButtonEvent`，其中包含鼠标 x 位置、y 位置，以及被点击的 `MouseButtonInfo`；还包含一个表示用户是否进行了双击的 `boolean`。可以使用 `InputConstants.Type#getOrCreate` 和 `MOUSE` 输入创建输入，并用它对映射进行鼠标按钮检查。

```java
// 在某个 Screen 子类中
@Override
public boolean mouseClicked(MouseButtonEvent event, boolean doubleClick) {
    if (EXAMPLE_MAPPING.get().isActiveAndMatches(InputConstants.Type.MOUSE.getOrCreate(event.button()))) {
        // 在这里执行鼠标点击时要执行的逻辑
        return true;
    }
    return super.mouseClicked(event, doubleClick);
} 
```

:::note
如果你并不拥有想检查**鼠标**的屏幕，可以改为在[游戏事件总线][eventbus]上监听 `ScreenEvent.MouseButtonPressed` 的 `Pre` 或 `Post` 事件。
:::

[eventbus]: ../concepts/events.md#registering-an-event-handler
[controls]: https://minecraft.wiki/w/Options#Controls
[tk]: ../resources/client/i18n.md#components
[keyinput]: https://www.glfw.org/docs/3.3/input_guide.html#input_key
[sides]: ../concepts/sides.md#the-physical-side
