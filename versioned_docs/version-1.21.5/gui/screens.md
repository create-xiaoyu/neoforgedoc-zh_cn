# 屏幕 {#screens}

屏幕通常是 Minecraft 中所有图形用户界面（GUI）的基础：接收用户输入，在服务端验证输入，并把产生的动作同步回客户端。它们可以与[菜单][menus]结合，为类似物品栏的视图创建通信网络；也可以独立存在，由模组作者通过自己的[网络][network]实现来处理。

屏幕由许多部分组成，因此很难完整理解 Minecraft 中的“屏幕”到底是什么。因此，本文会先逐一介绍屏幕的各个组件以及它们如何应用，然后再讨论屏幕本身。

## 相对坐标 {#relative-coordinates}

每当渲染任何内容时，都需要某种标识来指定它会出现在哪里。在大量抽象之下，Minecraft 的大多数渲染调用都会在一个坐标平面中接收 x、y 和 z 值。X 值从左到右增加，y 值从上到下增加，z 值从远到近增加。不过，坐标并不固定在某个指定范围内。它们的范围会根据屏幕大小和游戏选项中指定的“GUI scale”而变化。因此，必须格外小心，确保传给渲染调用的坐标值能正确缩放，也就是正确相对化，以适配可变化的屏幕大小。

关于如何相对化坐标的信息见[屏幕][screen]一节。

:::caution
如果选择使用固定坐标，或错误地缩放屏幕，渲染对象可能看起来很奇怪或位置不对。检查坐标是否正确相对化的一个简单方法，是点击视频设置中的“Gui Scale”按钮。该值会作为显示器宽度和高度的除数，用于确定 GUI 应以什么比例渲染。
:::

## GuiGraphics {#gui-graphics}

Minecraft 渲染的任何 GUI 通常都使用 `GuiGraphics` 完成。`GuiGraphics` 是几乎所有渲染方法的第一个参数；它包含用于渲染常用对象的基础方法。这些方法分为五类：彩色矩形、字符串、纹理、物品和 tooltip。它还有用于渲染组件片段的额外方法（`#enableScissor` / `#disableScissor`）。`GuiGraphics` 还暴露 `PoseStack`，用于应用必要变换，使组件正确渲染在目标位置。此外，颜色使用 [ARGB][argb] 格式。

### 彩色矩形 {#colored-rectangles}

彩色矩形通过位置颜色着色器绘制。所有 fill 方法都可以接收可选的 `RenderType`，用于指定矩形应如何渲染。可以绘制三种类型的彩色矩形。

首先，有彩色的水平和垂直单像素宽线，分别是 `#hLine` 和 `#vLine`。`#hLine` 接收两个定义左和右（包含）的 x 坐标、顶部 y 坐标以及颜色。`#vLine` 接收左 x 坐标、两个定义顶部和底部（包含）的 y 坐标以及颜色。

其次，是 `#fill` 方法，它会把矩形绘制到屏幕上。线条方法内部会调用此方法。它接收左 x 坐标、顶部 y 坐标、右 x 坐标、底部 y 坐标以及颜色。`#fillRenderType` 也做同样的事；不过，它会在不校正坐标位置的情况下绘制顶点。

最后，是 `#fillGradient` 方法，它绘制一个带垂直渐变的矩形。它接收右 x 坐标、底部 y 坐标、左 x 坐标、顶部 y 坐标、z 坐标，以及底部和顶部颜色。

### 字符串 {#strings}

字符串通过其 `Font` 绘制，通常由各自用于普通、透视和偏移模式的着色器组成。可以渲染两种对齐方式的字符串，并且都带有背景阴影：左对齐字符串（`#drawString`）和居中字符串（`#drawCenteredString`）。二者都接收要用于渲染字符串的字体、要绘制的字符串、分别表示字符串左侧或中心的 x 坐标、顶部 y 坐标以及颜色。

如果文本应在给定边界内换行，可以改用 `#drawWordWrap`。它默认会渲染左对齐字符串。

:::note
字符串通常应作为 [`Component`][component] 传入，因为它们可以处理各种用例，包括该方法的另外两个重载。
:::

### 纹理 {#textures}

纹理通过 blitting 绘制，因此方法名为 `#blit`；在此用途下，它会复制图片的位并将其直接绘制到屏幕上。这些纹理通过位置纹理着色器绘制。

每个 `#blit` 方法都接收一个 `Function<ResourceLocation, RenderType>`，用于决定如何渲染纹理；还接收一个 `ResourceLocation`，表示纹理的绝对位置：

```java
// 指向 'assets/examplemod/textures/gui/container/example_container.png'
private static final ResourceLocation TEXTURE = ResourceLocation.fromNamespaceAndPath("examplemod", "textures/gui/container/example_container.png");
```

虽然有许多不同的 `#blit` 重载，但我们只讨论其中两个。

第一个 `#blit` 接收两个整数，然后两个浮点数，最后再接收四个整数，并假定图片位于 PNG 文件中。它接收屏幕上的左 x 和顶部 y 坐标、PNG 内部的左 x 和顶部 y 坐标、要渲染图片的宽度和高度，以及 PNG 文件的宽度和高度。

:::tip
必须指定 PNG 文件大小，这样坐标才能被归一化，以获得对应的 UV 值。
:::

第二个 `#blit` 会在末尾额外添加一个整数，表示要绘制图片的 tint 颜色。该颜色会被视为 ARGB 值；如果未指定，则为 `0xFFFFFFFF`。

#### `blitSprite`

`#blitSprite` 是 `#blit` 的特殊实现，其中纹理会写入 GUI 纹理图集。大多数叠加在背景上的纹理，例如熔炉 GUI 中的“燃烧进度”叠加层，都是 sprite。所有 sprite 纹理都相对于 `textures/gui/sprites`，且不需要指定文件扩展名。

```java
// 指向 'assets/examplemod/textures/gui/sprites/container/example_container/example_sprite.png'
private static final ResourceLocation SPRITE = ResourceLocation.fromNamespaceAndPath("examplemod", "container/example_container/example_sprite");
```

一组 `#blitSprite` 方法与 `#blit` 具有相同参数，但不包括用于处理 PNG 坐标、宽度和高度的四个整数。

另一组 `#blitSprite` 方法接收更多纹理信息，以允许渲染 sprite 的一部分。这些方法接收纹理宽度和高度、sprite 中的 x 和 y 坐标、屏幕上的左 x 和顶部 y 坐标、tint 颜色（ARGB 格式），以及要渲染图片的宽度和高度。

如果 sprite 大小与纹理大小不匹配，则可以用三种方式之一缩放 sprite：`stretch`、`tile` 和 `nine_slice`。`stretch` 会把图片从纹理大小拉伸到屏幕大小。`tile` 会反复渲染纹理，直到达到屏幕大小。`nine_slice` 会把纹理分成一个中心、四条边和四个角，以便将纹理平铺到所需的屏幕大小。

这是通过在与纹理文件同名的 mcmeta 文件中添加 `gui.scaling` JSON 对象设置的。

```json5
// 对于某个纹理文件 example_sprite.png
// 在 example_sprite.png.mcmeta 中

// stretch 示例
{
    "gui": {
        "scaling": {
            "type": "stretch"
        }
    }
}

// tile 示例
{
    "gui": {
        "scaling": {
            "type": "tile",
            // 开始平铺时的大小
            // 这通常是纹理大小
            "width": 40,
            "height": 40
        }
    }
}

// 九切片示例
{
    "gui": {
        "scaling": {
            "type": "nine_slice",
            // 开始平铺时的大小
            // 这通常是纹理大小
            "width": 40,
            "height": 40,
            "border": {
                // 会被切分为边框纹理的纹理内边距
                "left": 1,
                "right": 1,
                "top": 1,
                "bottom": 1
            },
            // 为 true 时，纹理中心部分会像 stretch 类型一样应用，
            // 而不是使用 nine slice 平铺。
            "stretch_inner": true
        }
    }
}
```

#### Blit 偏移 {#blit-offset}

渲染纹理时，z 坐标通常会设置为 blit offset。该偏移负责在查看屏幕时正确分层渲染。z 坐标较小的渲染会位于背景中，反之，z 坐标较大的渲染会位于前景中。可以通过 `#translate` 直接在 `PoseStack` 本身上设置 z 偏移。`GuiGraphics` 的某些方法内部会应用一些基础偏移逻辑（例如物品渲染）。

:::caution
设置 blit offset 时，必须在渲染对象后重置它。否则，屏幕中的其他对象可能会渲染在错误层级中，导致图形问题。建议在平移前 push 当前 pose，并在该偏移下完成所有渲染后 pop。
:::

## Renderable

`Renderable` 本质上是会被渲染的对象。这包括屏幕、按钮、聊天框、列表等。`Renderable` 只有一个方法：`#render`。它接收用于把内容渲染到屏幕上的 `GuiGraphics`、缩放到相对屏幕大小后的鼠标 x 和 y 位置，以及 tick delta（自上一帧以来经过了多少 tick）。

一些常见的 renderable 包括屏幕和“widget”：通常渲染在屏幕上的可交互元素，例如 `Button`、它的子类型 `ImageButton`，以及用于在屏幕上输入文本的 `EditBox`。

## GuiEventListener

Minecraft 中渲染的任何屏幕都实现 `GuiEventListener`。`GuiEventListener` 负责处理用户与屏幕的交互。这包括鼠标输入（移动、点击、释放、拖拽、滚动、悬停）和键盘输入（按下、释放、键入）。每个方法都会返回相关操作是否成功影响了屏幕。按钮、聊天框、列表等 widget 也实现此接口。

### ContainerEventHandler

与 `GuiEventListener` 几乎同义的是它们的子类型：`ContainerEventHandler`。它们负责处理包含 widget 的屏幕上的用户交互，管理当前聚焦的是哪个元素以及如何应用相关交互。`ContainerEventHandler` 添加了三个额外功能：可交互子元素、拖拽和聚焦。

事件处理器持有子元素，用于确定元素的交互顺序。在鼠标事件处理器中（拖拽除外），列表中第一个被鼠标悬停的子元素会执行其逻辑。

用鼠标拖拽元素通过 `#mouseClicked` 和 `#mouseReleased` 实现，可提供更精确执行的逻辑。

聚焦允许在事件执行期间优先检查并处理某个特定子元素，例如键盘事件或鼠标拖拽期间。焦点通常通过 `#setFocused` 设置。此外，可以使用 `#nextFocusPath` 循环切换可交互子元素，并根据传入的 `FocusNavigationEvent` 选择子元素。

:::note
屏幕通过 `AbstractContainerEventHandler` 实现 `ContainerEventHandler`，后者添加了用于拖拽和聚焦子元素的 setter 与 getter 逻辑。
:::

## NarratableEntry

`NarratableEntry` 是可以通过 Minecraft 无障碍旁白功能朗读的元素。每个元素都可以根据是否悬停或选中提供不同旁白，优先级通常依次为聚焦、悬停，然后是所有其他情况。

`NarratableEntry` 有四个方法：两个用于确定元素被读取时的优先级（`#narrationPriority` 和 `#getTabOrderGroup`），一个用于确定是否朗读旁白（`#isActive`），最后一个用于向其相关输出提供要朗读或读取的旁白（`#updateNarration`）。

:::note
Minecraft 的所有 widget 都是 `NarratableEntry`，因此如果使用可用的子类型，通常不需要手动实现它。
:::

## Screen 子类型 {#the-screen-subtype}

有了以上所有知识，就可以构造一个基础屏幕了。为了更容易理解，下面会按照通常遇到的顺序介绍屏幕的各个组件。

首先，所有屏幕都接收一个 `Component`，表示屏幕标题。该组件通常由某个子类型绘制到屏幕上。它在基础屏幕中只用于旁白消息。

```java
// 在某个 Screen 子类中
public MyScreen(Component title) {
    super(title);
}
```

### 初始化 {#initialization}

屏幕初始化后，会调用 `#init` 方法。`#init` 方法会从 `Minecraft` 实例中设置屏幕内部的初始设置，以及由游戏缩放得到的相对宽度和高度。任何设置工作，例如添加 widget 或预计算相对坐标，都应在此方法中完成。如果游戏窗口大小发生变化，屏幕会通过调用 `#init` 方法重新初始化。

有三种方式可以向屏幕添加 widget，每种都有不同用途：

方法                  | 描述
:---:                 | :---
`#addWidget`           | 添加可交互且可旁白朗读、但不会渲染的 widget。
`#addRenderableOnly`   | 添加只会渲染的 widget；它不可交互，也不会被旁白朗读。
`#addRenderableWidget` | 添加可交互、可旁白朗读且会渲染的 widget。

通常最常使用的是 `#addRenderableWidget`。

```java
// 在某个 Screen 子类中
@Override
protected void init() {
    super.init();

    // 添加 widget 和预计算值
    this.addRenderableWidget(new EditBox(/* ... */));
}
```

### 屏幕 Tick {#ticking-screens}

屏幕也会使用 `#tick` 方法进行 tick，以执行某种程度的客户端渲染逻辑。

```java
// 在某个 Screen 子类中
@Override
public void tick() {
    super.tick();

    // 每帧执行一些逻辑
}
```

### 输入处理 {#input-handling}

由于屏幕是 `GuiEventListener` 的子类型，因此也可以重写输入处理器，例如处理特定[按键][keymapping]上的逻辑。

### 渲染屏幕 {#rendering-the-screen}

最后，屏幕会通过作为 `Renderable` 子类型而提供的 `#render` 方法渲染。如前所述，`#render` 方法会每帧绘制屏幕需要渲染的所有内容，例如背景、widget、tooltip 等。默认情况下，`#render` 方法只会把 widget 渲染到屏幕上。

在屏幕中渲染、且通常不由某个子类型处理的两个最常见内容，是背景和 tooltip。

背景可以使用 `#renderBackground` 渲染；其中一个方法接收 v offset，用于在背后关卡无法渲染时显示选项背景。

Tooltip 通过 `GuiGraphics#renderTooltip` 或 `GuiGraphics#renderComponentTooltip` 渲染，它们可以接收要渲染的文本组件、可选的自定义 tooltip 组件，以及 tooltip 应在屏幕上渲染位置的 x / y 相对坐标。

```java
// 在某个 Screen 子类中

// mouseX 和 mouseY 表示光标在屏幕上的缩放坐标
@Override
public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
    // 背景通常最先渲染
    this.renderBackground(graphics, mouseX, mouseY, partialTick);

    // 在 widget 之前渲染内容（背景纹理）

    // 如果这是 Screen 的直接子类，则随后渲染 widget
    super.render(graphics, mouseX, mouseY, partialTick);

    // 在 widget 之后渲染内容（tooltip）
}
```

### 关闭屏幕 {#closing-the-screen}

屏幕关闭时，有两个方法负责清理：`#onClose` 和 `#removed`。

`#onClose` 会在用户输入导致当前屏幕关闭时调用。该方法通常用作回调，用于销毁并保存屏幕自身的任何内部流程。这包括向服务端发送数据包。

`#removed` 会在屏幕即将切换并被交给垃圾回收器前调用。它会处理屏幕打开前的初始状态尚未被重置的任何内容。

```java
// 在某个 Screen 子类中

@Override
public void onClose() {
    // 在这里停止任何处理器

    // 最后调用，以免它干扰重写逻辑
    super.onClose();
}

@Override
public void removed() {
    // 在这里重置初始状态

    // 最后调用，以免它干扰重写逻辑
    super.removed()
;}
```

## `AbstractContainerScreen`

如果某个屏幕直接附着到[菜单][menus]，则应改为继承 `AbstractContainerScreen`。`AbstractContainerScreen` 充当菜单的渲染器和输入处理器，并包含同步和交互槽位的逻辑。因此，通常只需要重写或实现两个方法，就能得到一个可工作的容器屏幕。再次说明，为了更容易理解，下面会按照通常遇到的顺序介绍容器屏幕的各个组件。

`AbstractContainerScreen` 通常需要三个参数：正在打开的容器菜单（由泛型 `T` 表示）、玩家物品栏（仅用于显示名称），以及屏幕本身的标题。在这里可以设置若干定位字段：

字段              | 描述
:---:             | :---
`imageWidth`      | 背景所用纹理的宽度。它通常位于 256 x 256 的 PNG 中，默认值为 176。
`imageHeight`     | 背景所用纹理的高度。它通常位于 256 x 256 的 PNG 中，默认值为 166。
`titleLabelX`     | 屏幕标题渲染位置的相对 x 坐标。
`titleLabelY`     | 屏幕标题渲染位置的相对 y 坐标。
`inventoryLabelX` | 玩家物品栏名称渲染位置的相对 x 坐标。
`inventoryLabelY` | 玩家物品栏名称渲染位置的相对 y 坐标。

:::caution
在前面一节中提到过，预计算的相对坐标应在 `#init` 方法中设置。这一点仍然成立，因为这里提到的值不是预计算坐标，而是静态值和相对化坐标。

image 值是静态且不变化的，因为它们表示背景纹理大小。为了在渲染时更方便，两个额外值（`leftPos` 和 `topPos`）会在 `#init` 方法中预计算，标记背景将被渲染位置的左上角。标签坐标相对于这些值。

`leftPos` 和 `topPos` 也可作为渲染背景的便捷方式，因为它们已经表示了传给 `#blit` 方法的位置。
:::

```java
// 在某个 AbstractContainerScreen 子类中
public MyContainerScreen(MyMenu menu, Inventory playerInventory, Component title) {
    super(menu, playerInventory, title);

    this.titleLabelX = 10;
    this.inventoryLabelX = 10;

    /*
     * 如果更改了 'imageHeight'，也必须更改 'inventoryLabelY'，
     * 因为该值依赖 'imageHeight' 的值。
     */
}
```

### 菜单访问 {#menu-access}

由于菜单会传入屏幕，因此现在可以通过 `menu` 字段访问菜单中存在并已同步的任何值（无论是通过槽位、数据槽，还是自定义系统同步）。

### 容器 Tick {#container-tick}

当玩家存活且正在查看屏幕时，容器屏幕会在 `#tick` 方法中通过 `#containerTick` 执行 tick。这本质上取代了容器屏幕中的 `#tick`，其最常见用途是 tick 配方书。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
protected void containerTick() {
    super.containerTick();

    // 在这里 tick 内容
}
```

### 渲染容器屏幕 {#rendering-the-container-screen}

容器屏幕会通过三个方法渲染：`#renderBg` 渲染背景纹理；`#renderLabels` 在背景上方渲染任何文本；`#render` 则包含前两个方法，并额外提供灰色背景和 tooltip。

从 `#render` 开始，最常见的重写（通常也是唯一情况）会添加背景，调用 super 来渲染容器屏幕，最后在其上方渲染 tooltip。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
    this.renderBackground(graphics);
    super.render(graphics, mouseX, mouseY, partialTick);

    /*
     * 此方法由容器屏幕添加，用于渲染
     * 被悬停槽位的 tooltip。
     */
    this.renderTooltip(graphics, mouseX, mouseY);
}
```

在 super 内部，`#renderBg` 会被调用以渲染屏幕背景。最标准的表示方式使用三个方法调用：两个用于设置，一个用于绘制背景纹理。

```java
// 在某个 AbstractContainerScreen 子类中

// 背景纹理的位置（assets/<namespace>/<path>）
private static final ResourceLocation BACKGROUND_LOCATION = ResourceLocation.fromNamespaceAndPath(MOD_ID, "textures/gui/container/my_container_screen.png");

@Override
protected void renderBg(GuiGraphics graphics, float partialTick, int mouseX, int mouseY) {
    /*
     * 将背景纹理渲染到屏幕上。'leftPos' 和 'topPos'
     * 应已表示纹理将被渲染位置的左上角，因为它们已经
     * 根据 'imageWidth' 和 'imageHeight' 预计算。两个 0
     * 表示 PNG 文件内部的整数 u/v 坐标，其大小由最后
     * 两个整数表示（通常为 256 x 256）。
     */
    graphics.blit(
        RenderType::guiTextured,
        BACKGROUND_LOCATION,
        this.leftPos, this.topPos,
        0, 0,
        this.imageWidth, this.imageHeight,
        256, 256
    );
}
```

最后，`#renderLabels` 会被调用，用于在背景上方、tooltip 下方渲染任何文本。它只是使用字体绘制相关组件。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
protected void renderLabels(GuiGraphics graphics, int mouseX, int mouseY) {
    super.renderLabels(graphics, mouseX, mouseY);

    // 假设我们有某个 Component 'label'
    // 'label' 会绘制在 'labelX' 和 'labelY'
    // 颜色是 ARGB 值；如果 alpha 小于 4，则 alpha 会设为 255
    // 最后的布尔值为 true 时会渲染投影
    graphics.drawString(this.font, this.label, this.labelX, this.labelY, 0x404040, false);
}
```

:::note
渲染标签时，**不**需要指定 `leftPos` 和 `topPos` 偏移。它们已经在 `PoseStack` 内被平移，因此此方法中的所有内容都会相对于这些坐标绘制。
:::

## 注册 AbstractContainerScreen {#registering-an-abstractcontainerscreen}

要将 `AbstractContainerScreen` 与菜单一起使用，需要注册它。这可以通过在[**模组事件总线**][modbus]上的 `RegisterMenuScreensEvent` 中调用 `register` 完成。

```java
@SubscribeEvent // 在模组事件总线上，仅限物理客户端
public static void registerScreens(RegisterMenuScreensEvent event) {
    event.register(MY_MENU.get(), MyContainerScreen::new);
}
```

[menus]: menus.md
[network]: ../networking/index.md
[screen]: #the-screen-subtype
[argb]: https://en.wikipedia.org/wiki/RGBA_color_model#ARGB32
[component]: ../resources/client/i18n.md#components
[keymapping]: ../misc/keymappings.md#inside-a-gui
[modbus]: ../concepts/events.md#event-buses
