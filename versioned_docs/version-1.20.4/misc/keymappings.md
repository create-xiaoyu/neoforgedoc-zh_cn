# 按键映射 {#key-mappings}

按键映射（key mapping，也称 key binding）定义了应绑定到某种输入（鼠标点击、按键按下等）的特定动作。每当客户端能够接受输入时，都可以检查某个按键映射定义的动作。此外，每个按键映射都可以通过[控制选项菜单][controls]分配到任意输入。

## 注册 `KeyMapping` {#registering-a-keymapping}

可以只在物理客户端上监听[**模组事件总线**][modbus]上的 `RegisterKeyMappingsEvent`，并调用 `#register` 来注册 `KeyMapping`。

```java
// 位于某个仅物理客户端的类中

// KeyMapping 是惰性初始化的，因此直到注册时才会存在
public static final Lazy<KeyMapping> EXAMPLE_MAPPING = Lazy.of(() -> /*...*/);

@SubscribeEvent // 只在物理客户端的模组事件总线上
public static void registerBindings(RegisterKeyMappingsEvent event) {
  event.register(EXAMPLE_MAPPING.get());
}
```

## 创建 `KeyMapping` {#creating-a-keymapping}

可以使用构造函数创建 `KeyMapping`。`KeyMapping` 接收一个定义映射名称的[翻译键][tk]、映射的默认输入，以及一个定义该映射会被放入[控制选项菜单][controls]中哪个分类的[翻译键][tk]。

:::tip
提供一个原版未提供的分类[翻译键][tk]，即可将 `KeyMapping` 添加到自定义分类中。自定义分类翻译键应包含 mod id（例如 `key.categories.examplemod.examplecategory`）。
:::

### 默认输入 {#default-inputs}

每个按键映射都有一个关联的默认输入。该输入通过 `InputConstants.Key` 提供。每个输入由两部分组成：一个 `InputConstants.Type`，定义提供输入的设备；以及一个整数，定义该设备上关联的输入标识符。

原版提供三种输入类型：`KEYSYM` 通过提供的 `GLFW` key token 定义键盘输入，`SCANCODE` 通过平台特定 scancode 定义键盘输入，`MOUSE` 定义鼠标输入。

:::note
对于键盘，强烈建议使用 `KEYSYM` 而不是 `SCANCODE`，因为 `GLFW` key token 不绑定到任何特定系统。你可以在 [GLFW 文档][keyinput]中了解更多。
:::

整数取决于提供的类型。所有输入代码都定义在 `GLFW` 中：`KEYSYM` token 以 `GLFW_KEY_*` 为前缀，而 `MOUSE` 代码以 `GLFW_MOUSE_*` 为前缀。

```java
new KeyMapping(
  "key.examplemod.example1", // 会使用此翻译键进行本地化
  InputConstants.Type.KEYSYM, // 默认映射在键盘上
  GLFW.GLFW_KEY_P, // 默认按键是 P
  "key.categories.misc" // 映射会位于 misc 分类
)
```

:::note
如果按键映射不应映射到默认输入，则应将输入设置为 `InputConstants#UNKNOWN`。原版构造函数会要求你通过 `InputConstants$Key#getValue` 提取输入代码，而 NeoForge 构造函数可以直接提供原始输入字段。
:::

### `IKeyConflictContext`

并非所有映射都会在每种上下文中使用。有些映射只在 GUI 中使用，另一些只在游戏中使用。为了避免同一个按键在不同上下文中的映射相互冲突，可以分配一个 `IKeyConflictContext`。

每个冲突上下文包含两个方法：`#isActive` 定义该映射是否可在当前游戏状态中使用，`#conflicts` 定义该映射是否与同一或不同冲突上下文中的按键冲突。

目前，NeoForge 通过 `KeyConflictContext` 定义了三个基础上下文：`UNIVERSAL` 是默认值，表示该按键可在任何上下文中使用；`GUI` 表示该映射只能在 `Screen` 打开时使用；`IN_GAME` 表示该映射只能在没有打开 `Screen` 时使用。可以通过实现 `IKeyConflictContext` 创建新的冲突上下文。

```java
new KeyMapping(
  "key.examplemod.example2",
  KeyConflictContext.GUI, // 映射只能在 screen 打开时使用
  InputConstants.Type.MOUSE, // 默认映射在鼠标上
  GLFW.GLFW_MOUSE_BUTTON_LEFT, // 默认鼠标输入是鼠标左键
  "key.categories.examplemod.examplecategory" // 映射会位于新的示例分类
)
```

### `KeyModifier`

模组作者可能不希望在按住修饰键时映射具有相同行为（例如 `G` 与 `CTRL + G`）。为解决此问题，NeoForge 向构造函数添加了一个额外参数，用于接收 `KeyModifier`；它可以将 control（`KeyModifier#CONTROL`）、shift（`KeyModifier#SHIFT`）或 alt（`KeyModifier#ALT`）应用到任意输入。`KeyModifier#NONE` 是默认值，不会应用修饰键。

可以在[控制选项菜单][controls]中通过按住修饰键和关联输入来添加修饰键。

```java
new KeyMapping(
  "key.examplemod.example3",
  KeyConflictContext.UNIVERSAL,
  KeyModifier.SHIFT, // 默认映射要求按住 shift
  InputConstants.Type.KEYSYM, // 默认映射在键盘上
  GLFW.GLFW_KEY_G, // 默认按键是 G
  "key.categories.misc"
)
```

## 检查 `KeyMapping` {#checking-a-keymapping}

可以检查 `KeyMapping` 是否被点击。根据检查时机不同，可以在条件中使用该映射来应用关联逻辑。

### 游戏内 {#within-the-game}

在游戏内，应通过监听 [**Forge 事件总线**][forgebus]上的 `ClientTickEvent`，并在 while 循环中检查 `KeyMapping#consumeClick` 来检查映射。`#consumeClick` 只会按输入被执行且尚未被处理的次数返回 `true`，因此不会无限卡住游戏。

```java
@SubscribeEvent // 只在物理客户端的模组事件总线上
public static void onClientTick(ClientTickEvent event) {
  if (event.phase == TickEvent.Phase.END) { // tick 事件每 tick 调用两次，因此只调用一次代码
    while (EXAMPLE_MAPPING.get().consumeClick()) {
      // 在这里执行点击时要运行的逻辑
    }
  }
}
```

:::caution
不要把 `InputEvent` 当作 `ClientTickEvent` 的替代品。键盘和鼠标输入各自有单独事件，因此它们不会处理任何额外输入。
:::

### GUI 内 {#inside-a-gui}

在 GUI 内，可以在某个 `GuiEventListener` 方法中使用 `IForgeKeyMapping#isActiveAndMatches` 检查映射。最常检查的方法是 `#keyPressed` 和 `#mouseClicked`。

`#keyPressed` 接收 `GLFW` key token、平台特定 scancode，以及一个表示按下修饰键的 bitfield。可以使用 `InputConstants#getKey` 创建输入，从而用按键检查映射。修饰键已经在映射方法本身中检查。

```java
// 位于某个 Screen 子类中
@Override
public boolean keyPressed(int key, int scancode, int mods) {
  if (EXAMPLE_MAPPING.get().isActiveAndMatches(InputConstants.getKey(key, scancode))) {
    // 在这里执行按键按下时要运行的逻辑
    return true;
  }
  return super.keyPressed(x, y, button);
} 
```

:::note
如果你并不拥有要检查**键盘按键**的 screen，可以改为监听 [**Forge 事件总线**][forgebus]上的 `ScreenEvent.KeyPressed` 的 `Pre` 或 `Post` 事件。
:::

`#mouseClicked` 接收鼠标的 x 位置、y 位置以及被点击的按钮。可以使用 `InputConstants$Type#getOrCreate` 和 `MOUSE` 输入创建输入，从而用鼠标按钮检查映射。

```java
// 位于某个 Screen 子类中
@Override
public boolean mouseClicked(double x, double y, int button) {
  if (EXAMPLE_MAPPING.get().isActiveAndMatches(InputConstants.TYPE.MOUSE.getOrCreate(button))) {
    // 在这里执行鼠标点击时要运行的逻辑
    return true;
  }
  return super.mouseClicked(x, y, button);
} 
```

:::note
如果你并不拥有要检查**鼠标**的 screen，可以改为监听 [**Forge 事件总线**][forgebus]上的 `ScreenEvent.MouseButtonPressed` 的 `Pre` 或 `Post` 事件。
:::

[modbus]: ../concepts/events.md#event-buses
[controls]: https://minecraft.wiki/w/Options#Controls
[tk]: ../resources/client/i18n.md#components
[keyinput]: https://www.glfw.org/docs/3.3/input_guide.html#input_key
[forgebus]: ../concepts/events.md#registering-an-event-handler
