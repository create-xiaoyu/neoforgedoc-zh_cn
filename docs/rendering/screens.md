# 屏幕

屏幕通常是 Minecraft 中所有图形用户界面（GUI）的基础：接收用户输入，在服务端验证输入，并把产生的动作同步回客户端。它们可以与[菜单][menus]结合，为类似物品栏的视图创建通信网络；也可以独立存在，由模组作者通过自己的[网络][network]实现来处理。

屏幕由许多部分组成，因此很难完整理解 Minecraft 中的“屏幕”到底是什么。因此，本文会先逐一介绍屏幕的各个组件以及它们如何应用，然后再讨论屏幕本身。

## 渲染 GUI {#rendering-a-gui}

渲染 GUI 分为两个步骤：提交阶段和渲染阶段。

提交阶段负责收集所有要渲染到屏幕上的元素（例如按钮、文本、物品）。每次提交都会存储在 `GuiRenderState` 中，等待处理并在渲染阶段渲染。原版提供四种元素类型：`GuiElementRenderState`、`GuiItemRenderState`、`GuiTextRenderState` 和 `PictureInPictureRenderState`。下面各节讨论的所有内容都发生在提交阶段，其内部会创建上述某种渲染状态。

渲染阶段顾名思义，会把元素渲染到屏幕上。首先，`PictureInPictureRenderState`、`GuiItemRenderState` 和 `GuiTextRenderState` 会被准备并处理成 `GuiElementRenderState`。然后元素会被排序，最后绘制到屏幕上。最后，`GuiRenderState` 会被重置，准备供下一个 GUI 或渲染 tick 使用。

### 相对坐标 {#relative-coordinates}

每当向渲染状态提交任何内容时，都需要一些坐标来指定元素将渲染到哪里。在大量抽象之下，Minecraft 的大多数渲染调用都接收 X 和 Y 坐标。X 值从左到右增加，Y 值从上到下增加。不过，坐标并不固定在某个指定范围内。它们的范围会根据屏幕大小和游戏选项中指定的 GUI 缩放而变化。因此，必须格外小心，确保传给渲染调用的坐标值能正确缩放，也就是正确相对化，以适配可变化的屏幕大小。

关于如何相对化坐标的信息见[屏幕][screen]一节。

:::caution
如果选择使用固定坐标，或错误地缩放屏幕，渲染对象可能看起来很奇怪或位置不对。检查坐标是否正确相对化的一个简单方法，是点击视频设置中的“Gui Scale”按钮。该值会作为显示器宽度和高度的除数，用于确定 GUI 应以什么比例渲染。
:::

### GuiGraphicsExtractor

提交到 `GuiRenderState` 的任何元素通常都通过 `GuiGraphicsExtractor` 处理。`GuiGraphicsExtractor` 是提交阶段几乎每个方法的第一个参数，包含用于提交常用渲染对象的方法。

`GuiGraphicsExtractor` 以 `Matrix3x2fStack` 暴露当前 pose，以便应用任何 XY 变换：

```java
// 对于某个 GuiGraphicsExtractor graphics

// 向栈中压入一个新矩阵
graphics.pose().pushMatrix();

// 应用你希望元素以其渲染的变换

// 接收某个 XY 偏移
graphics.pose().translate(10, 10);
// 接收某个以弧度为单位的旋转角
graphics.pose().rotate((float) Math.PI);
// 接收某个 XY 缩放因子
graphics.pose().scale(2f, 2f);

// 向 `GuiRenderState` 提交元素
graphics.blitSprite(...);

// 弹出矩阵以重置变换
graphics.pose().popMatrix();
```

此外，可以使用 `enableScissor` 和 `disableScissor` 把元素裁剪到特定区域：

```java
// 对于某个 GuiGraphicsExtractor graphics

// 启用 scissor，指定其内部的渲染边界
graphics.enableScissor(
    // 左 X 坐标
    0,
    // 顶部 Y 坐标
    0,
    // 右 X 坐标
    10,
    // 底部 Y 坐标
    10
);

// 向 `GuiRenderState` 提交元素
graphics.blitSprite(...);

// 禁用 scissor 以重置渲染区域
graphics.disableScissor();
```

### 节点树和层级带 {#node-trees-and-strata}

向 `GuiRenderState` 提交元素时，它并不是简单地添加到某个列表中。如果是那样，某些元素可能会根据提交顺序被其他元素完全覆盖。为了解决这个障碍，元素最初会被排序到某个 stratum 中的节点树里。元素如何排序取决于它定义的 `ScreenArea#bounds`；否则，该元素不会被提交用于渲染。

`GuiRenderState` 由作为单向链表的 `GuiRenderState.Node` 组成，使用 `up` 保存对下一个元素的引用。节点会从第一个元素向“上”渲染。每个节点都保存自己的层数据，其中包含渲染状态。当元素最初提交到 `GuiRenderState` 时，它会根据定义的 `ScreenArea#bounds` 决定使用或创建哪个节点。被选中或创建的节点，是所有与其相交元素中最高节点的上一层节点。

:::warning
虽然 `ScreenArea#bounds` 被标记为 nullable，但提交到渲染状态的元素如果未定义 bounds，就不会被添加。该方法之所以 nullable，只是因为渲染阶段提交的元素会被添加到当前节点，而不是根据 bounds 计算其节点。
:::

每个节点列表都称为渲染状态中的一个 stratum。渲染状态可以通过调用 `GuiGraphicsExtractor#nextStratum` 拥有多个 strata，该调用会创建新的节点列表。新 stratum 会渲染在所有先前 stratum 的元素之上（例如物品 tooltip）。调用 `nextStratum` 后，不能再返回之前的 stratum。

### `GuiElementRenderState`

`GuiElementRenderState` 保存 GUI 元素如何渲染到屏幕上的元数据。元素渲染状态扩展 `ScreenArea`，以定义屏幕上的 `bounds`。bounds 应始终包含被渲染元素的完整范围，以便它在节点列表中正确排序。bounds 计算通常会接收下面的一些参数，包括位置和 pose。

`scissorArea` 会裁剪元素可渲染的区域。如果 `scissorArea` 为 `null`，则整个元素会渲染到屏幕上。类似地，如果 `scissorArea` 矩形不与 `bounds` 相交，则不会渲染任何内容。

剩下三个方法处理元素的实际渲染。`pipeline` 定义元素使用的着色器和元数据。`textureSetup` 可以在片段着色器中指定 `Sampler0`、`Sampler1`、`Sampler2` 或某种组合。最后，`buildVertices` 传递要上传到缓冲区的顶点。它接收 `VertexConsumer`，用于把顶点传给它。

如果 `GuiGraphicsExtractor` 提供的可用方法不够，NeoForge 添加了 `GuiGraphicsExtractor#submitGuiElementRenderState` 方法，用于提交自定义元素渲染状态。

```java
// 对于某个 GuiGraphicsExtractor graphics
graphics.submitGuiElementRenderState(new GuiElementRenderState() {

    // 存储当前栈 pose
    private final Matrix3x2f pose = new Matrix3x2f(graphics.pose());
    // 存储当前 scissor 区域
    @Nullable
    private final ScreenRectangle scissorArea = graphics.peekScissorStack();

    @Override
    public ScreenRectangle bounds() {
        // 假设 bounds 为 0, 0, 10, 10
        
        // 计算初始矩形
        ScreenRectangle rectangle = new ScreenRectangle(
            // XY 位置
            0, 0,
            // 元素宽度和高度
            10, 10
        );

        // 使用 pose 将矩形变换到合适位置
        rectangle = rectangle.transformMaxBounds(this.pose);

        // 如果定义了 scissor 区域，则返回两个矩形的交集
        // 否则返回完整 bounds
        return this.scissorArea != null
            ? this.scissorArea.intersection(rectangle)
            : rectangle;
    }

    @Override
    @Nullable
    public ScreenRectangle scissorArea() {
        return this.scissorArea;
    }

    @Override
    public RenderPipeline pipeline() {
        return RenderPipelines.GUI;
    }

    @Override
    public TextureSetup textureSetup() {
        // 返回片段着色器中 sampler 要使用的纹理
        // 被片段着色器使用时：
        // - Sampler0 通常包含元素纹理
        // - Sampler1 通常提供第二个元素纹理，目前只由末地传送门管线使用
        // - Sampler2 通常包含游戏的 lightmap 纹理

        // 通常应至少在 Sampler0 中指定一个纹理
        return TextureSetup.noTexture();
    }

    @Override
    public void buildVertices(VertexConsumer consumer) {
        // 使用管线指定的顶点格式构建顶点
        // 对 GUI 而言，使用带位置和颜色的 quad
        // 颜色必须是 ARGB 格式
        consumer.addVertexWith2DPose(this.pose, 0,   0).setUv(0, 0).setColor(0xFFFFFFFF);
        consumer.addVertexWith2DPose(this.pose, 0,  10).setUv(0, 1).setColor(0xFFFFFFFF);
        consumer.addVertexWith2DPose(this.pose, 10, 10).setUv(1, 1).setColor(0xFFFFFFFF);
        consumer.addVertexWith2DPose(this.pose, 10,  0).setUv(1, 0).setColor(0xFFFFFFFF);
    }
});
```

### 元素排序 {#element-ordering}

到目前为止，上面展示的元素只在 XY 坐标上运作。Z 坐标在 GUI 渲染中会被忽略，因为所有绘制到屏幕上的元素都使用禁用深度测试的 `RenderPipeline`。即使是具有更高级管线的 3D 元素，默认情况下也会使用 `RenderPipeline#GUI_TEXTURED_PREMULTIPLIED_ALPHA` 绘制到 2D 纹理上，它同样会禁用深度测试，从而在常见用例中防止任何 Z-fighting。

因此，在渲染阶段，每个 stratum 会按顺序渲染，节点列表中的节点从第一个元素向“上”渲染。那么，在给定节点内部又如何排序呢？这由 `GuiRenderer#ELEMENT_SORT_COMPARATOR` 处理，它会根据元素的 `GuiElementRenderState#scissorArea`、`pipeline`，然后 `textureSetup` 对元素排序。

:::warning
为文本渲染的 glyph 不会被排序，并且始终会在当前节点中的所有元素之后渲染。
:::

未指定 `scissorArea` 的元素始终最先渲染，随后按顶部 Y、底部 Y、左 X，最后右 X 排序。如果两个元素的 `scissorArea` 相同，则会使用 `pipeline` 的排序键（通过 `RenderPipeline#getSortKey`）。排序键基于 `RenderPipeline` 构建的顺序，在原版中也就是 `RenderPipelines` 中静态常量的类加载顺序。如果排序键相同，则使用 `textureSetup`。未指定 `textureSetup` 的元素排在前面，随后是纹理元素的排序键（通过 `TextureSetup#getSortKey`）。

:::warning
从技术层面看，由于 `RenderPipeline` 和 `TextureSetup`，元素排序不是确定性的。这是因为排序目标不是确定性，而是尽可能以最少的管线和纹理切换渲染元素。
:::

## `GuiGraphicsExtractor` 中的方法 {#methods-in-guigraphicsextractor}

`GuiGraphicsExtractor` 包含用于提交常用对象进行渲染的方法。这些方法分为六类：彩色矩形、字符串、纹理、物品、tooltip 和画中画。每个方法都会提交一个元素，并根据 `enableScissor` / `disableScissor` 继承来自 `pose` 的当前 pose 和来自 `peekScissorStack` 的 scissor 区域。提供给这些方法的任何颜色都必须是 [ARGB][argb] 格式。

### 彩色矩形 {#colored-rectangles}

彩色矩形使用 `ColoredRectangleRenderState` 提交。所有 fill 方法都可以接收可选的 `RenderPipeline` 和 `TextureSetup`，用于指定矩形应如何渲染。可以提交三种类型的彩色矩形。

首先，有彩色的水平和垂直单像素宽线，分别是 `horizontalLine` 和 `verticalLine`。`horizontalLine` 接收两个定义左和右（包含）的 X 坐标、顶部 Y 坐标以及颜色。`verticalLine` 接收左 X 坐标、两个定义顶部和底部（包含）的 Y 坐标以及颜色。

其次，是 `fill` 方法，它提交一个要绘制到屏幕上的矩形。线条方法内部会调用此方法。它接收左 X 坐标、顶部 Y 坐标、右 X 坐标、底部 Y 坐标以及颜色。

第三，是 `outline` 方法，它提交四个一像素宽的矩形作为轮廓。它接收左 X 坐标、顶部 Y 坐标、轮廓宽度、轮廓高度以及颜色。

最后，是 `fillGradient` 方法，它绘制一个带垂直渐变的矩形。它接收左 X 坐标、顶部 Y 坐标、右 X 坐标、底部 Y 坐标以及底部和顶部颜色。

### 字符串 {#strings}

字符串、[`Component`][component] 和 `FormattedCharSequence` 使用 `GuiTextRenderState` 提交。每个字符串都会通过提供的 `Font` 绘制，该 `Font` 会使用指定的 `GlyphRenderTypes#guiPipeline` 创建 `BakedGlyph.GlyphInstance`，并可选创建 `BakedGlyph.Effect`。然后，文本渲染状态会在渲染阶段被转换为 `GlyphRenderState`，并且可能为字符串中的每个字符转换为 `GlyphEffectRenderState`。

字符串可以用两种对齐方式渲染：左对齐字符串（`text`）和居中字符串（`centeredText`）。二者都接收要用于渲染字符串的字体、要绘制的字符串、分别表示字符串左侧或中心的 X 坐标、顶部 Y 坐标以及颜色。左对齐字符串还可以接收是否为文本绘制投影。

如果文本应在给定边界内换行，可以改用 `textWithWordWrap`。如果文本应拥有某种矩形背景，则可以使用 `textWithBackdrop`。二者默认都会提交左对齐字符串。

字符串也可以使用 `ActiveTextCollector` 提交，它提供用于以特定元数据渲染字符串的方法，例如对齐、不透明度和滚动。文本 collector 通过 `GuiGraphicsExtractor#textRenderer` 或 `textRendererForWidget` 创建，也可以继承 `ActiveTextCollector` 本身，通常接收 `$HoveredTextEffects`，用于一些基本选项，例如是否渲染 tooltip 或光标变化。之后，可以使用 `accept` 或 `acceptScrolling` 渲染文本，接收相对于对齐方式的 X 位置、Y 位置、一组来自 `GuiGraphicsExtractor` 的参数、文本本身，以及可选的文本对齐方式。`acceptScrolling` 还会接收最左、最右、最上和最下位置，以表示滚动边界。

:::note
字符串通常应作为 [`Component`][component] 传入，因为它们可以处理各种用例，包括该方法的另外两个重载。
:::

### 纹理 {#textures}

纹理通过 `BlitRenderState` 提交，因此方法名为 `blit`。`BlitRenderState` 会复制图片的位，并通过 `RenderPipeline` 参数将其渲染到屏幕上。每个 `blit` 还接收一个 `Identifier`，表示纹理的绝对位置：

```java
// 指向 'assets/examplemod/textures/gui/container/example_container.png'
private static final Identifier TEXTURE = Identifier.fromNamespaceAndPath("examplemod", "textures/gui/container/example_container.png");
```

虽然有许多不同的 `blit` 重载，这里只讨论其中两个。

第一个 `blit` 接收两个整数、接着两个 float，最后再接收四个整数，假设图片位于 PNG 文件中。它接收屏幕上的左 X 和顶部 Y 坐标、PNG 内部的左 X 和顶部 Y 坐标、要渲染图片的宽度和高度，以及 PNG 文件的宽度和高度。

:::tip
必须指定 PNG 文件的大小，才能归一化坐标并获得关联的 UV 值。
:::

第二个 `blit` 会在末尾额外添加一个整数，表示要绘制图片的 tint 颜色。如果未指定，tint 颜色为 `0xFFFFFFFF`。

#### `blitSprite`

`blitSprite` 是 `blit` 的一种特殊实现，纹理会从 GUI 纹理图集中获取。大多数叠加在背景上的纹理都是 sprite，例如熔炉 GUI 中的“燃烧进度”叠加层。所有 sprite 纹理都相对于 `textures/gui/sprites`，并且不需要指定文件扩展名。

```java
// 指向 'assets/examplemod/textures/gui/sprites/container/example_container/example_sprite.png'
private static final Identifier SPRITE = Identifier.fromNamespaceAndPath("examplemod", "container/example_container/example_sprite");
```

一组 `blitSprite` 方法拥有与 `blit` 相同的参数，只是不包含用于处理 PNG 内坐标、宽度和高度的四个整数。

另一组 `blitSprite` 方法会接收更多纹理信息，以允许绘制 sprite 的一部分。这些方法接收 sprite 宽度和高度、sprite 中的 X 和 Y 坐标、屏幕左 X 和顶部 Y 坐标、tint 颜色，以及要渲染图片的宽度和高度。

如果 sprite 大小与纹理大小不匹配，则 sprite 可以通过三种方式之一缩放：`stretch`、`tile` 和 `nine_slice`。`stretch` 会把图片从纹理大小拉伸到屏幕大小。`tile` 会反复渲染纹理，直到达到屏幕大小。`nine_slice` 会把纹理分成一个中心、四条边和四个角，以平铺纹理到所需屏幕大小。

这是通过在与纹理文件同名的 mcmeta 文件中添加 `gui.scaling` JSON 对象设置的。

```json5
// 对于某个纹理文件 example_sprite.png
// 位于 example_sprite.png.mcmeta

// Stretch 示例
{
    "gui": {
        "scaling": {
            "type": "stretch"
        }
    }
}

// Tile 示例
{
    "gui": {
        "scaling": {
            "type": "tile",
            // 开始平铺的大小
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
            // 开始平铺的大小
            // 这通常是纹理大小
            "width": 40,
            "height": 40,
            "border": {
                // 会切成边框纹理的纹理 padding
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

:::note
当 `blitSprite` 使用设置了 tile 或 nine slice 的纹理时，会使用 `TiledBlitRenderState` 提交其元素；除了 `BlitRenderState` 中的其他参数外，它还会指定 tile 宽度和高度。
:::

### 物品 {#items}

物品使用 `GuiItemRenderState` 提交。随后，在渲染阶段，物品渲染状态会根据物品边界和客户端物品属性转换为 `BlitRenderState` 或 `OversizedItemRenderState`。

`item` 接收一个 `ItemStack`，以及屏幕上的左 X 和顶部 Y 坐标。它还可以可选接收持有它的 `LivingEntity`、堆叠所在的当前 `Level`，以及一个 seeded 值。还有一个替代方法 `fakeItem`，它会把 `LivingEntity` 设为 `null`。

物品装饰，例如耐久条、冷却和数量，由 `itemDecorations` 处理。它接收与基础 `item` 相同的参数，此外还接收 `Font` 和一个数量文本覆盖值。

### Tooltip {#tooltips}

Tooltip 通过上面各种渲染状态提交。tooltip 方法分为两类：“下一帧”和“立即”。两类方法都接收用于渲染文本的 `Font`、某个 `Component` 列表、可选的用于特殊渲染的 `TooltipComponent`、左 X 和顶部 Y、用于调整位置的 `ClientTooltipPositioner`，以及背景和边框纹理。

下一帧 tooltip 实际上并不是在下一帧提交 tooltip，而是把 tooltip 提交延迟到 `Screen#render` 调用之后。tooltip 会添加到新的 stratum，这意味着它会渲染在屏幕中的所有元素之上。下一帧方法形如 `set*Tooltip*ForNextFrame`。它们还可以接收额外 boolean，表示如果当前已有延迟 tooltip，是否覆盖它；以及一个渲染 tooltip 应使用的 `ItemStack`。

另一方面，立即 tooltip 会在调用方法时立即提交。立即方法形如 `tooltip`。它们还接收 tooltip 正悬停其上的 `ItemStack`。

### 画中画 {#picture-in-picture}

画中画（Picture-in-Picture，PiP）允许把任意对象绘制到屏幕上。PiP 不会直接绘制到输出，而是把对象绘制到一个中间纹理，或称“picture”，然后在渲染阶段（默认情况下）作为 `BlitRenderState` 提交到 `GuiRenderState`。`GuiGraphicsExtractor` 提供了用于地图（`map`）、实体（`entity`）、玩家皮肤（`skin`）、书模型（`book`）、旗帜图案（`bannerPattern`）、告示牌（`sign`）和分析器图表（`profilerChart`）的方法。

:::note
当 `ClientItem.Properties#oversizedInGui` 为 true 时，超过默认 16x16 边界的物品会使用 `OversizedItemRenderer` PiP 作为其渲染机制。
:::

每个 PiP 都会提交一个 `PictureInPictureRenderState`，用于把对象渲染到屏幕上。与 `GuiElementRenderState` 类似，`PictureInPictureRenderState` 也扩展 `ScreenArea`，通过 `bounds` 和 `scissorArea` 定义其边界和 scissor。随后，`PictureInPictureRenderState` 会定义 picture 的渲染位置和大小，指定左 X（`x0`）、右 X（`x1`）、顶部 Y（`y0`）和底部 Y（`y1`）。picture 中的元素还可以通过某个 float 值 `scale` 缩放。最后，可以使用额外的 `pose` 变换 picture 的 XY 坐标。默认情况下，这是 identity pose，因为通常被渲染对象已经在 picture 内部变换过了。为了便于实现，可以使用 `PictureInPictureRenderState#getBounds` 计算 `bounds`，不过如果修改了 `pose`，就需要实现自己的逻辑。

```java
// 可以添加其他参数，但这是实现所有方法所需的最小集合
public record ExampleRenderState(
    int x0, // 左 X
    int x1, // 右 X
    int y0, // 顶部 Y
    int y1, // 底部 Y
    float scale, // 绘制到 picture 时的缩放因子
    @Nullable ScreenRectangle scissorArea, // 渲染区域
    @Nullable ScreenRectangle bounds // 元素边界
) implements PictureInPictureRenderState {

    // 额外构造器
    public ExampleRenderState(int x, int y, int width, int height, @Nullable ScreenRectangle scissorArea) {
        this(
            x, // x0
            x + width, // x1
            y, // y0
            y + height, // y1
            1f, // scale
            scissorArea,
            PictureInPictureRenderState.getBounds(x, y, x + width, y + height, scissorArea)
        );
    }
}
```

为了把 PiP 渲染状态绘制并提交到 picture，每个 PiP 都有自己的 `PictureInPictureRenderer<T>`，其中 `T` 是已实现的 `PictureInPictureRenderState`。有许多可以重写的方法，允许用户几乎完全控制整个管线，但有三个方法必须实现。

首先是 `getRenderStateClass`，它只是返回 `PictureInPictureRenderState` 的类。在原版中，该方法用于注册渲染器使用的渲染状态。NeoForge 仍使用渲染状态类，但通过事件提供注册，将其映射到动态渲染器池，而不是调用 `getRenderStateClass`。

然后是 `getTextureLabel`，它为正在写入的 picture 提供唯一调试标签。最后是 `renderToTexture`，它真正把对象绘制到 picture，类似于其他渲染方法。

```java
public class ExampleRenderer extends PictureInPictureRenderer<ExampleRenderState> {

    // 接收用于把对象写入 picture 的缓冲区
    public ExampleRenderer(MultiBufferSource.BufferSource bufferSource) {
        super(bufferSource);
    }

    @Override
    public Class<ExampleRenderState> getRenderStateClass() {
        // 返回渲染状态类
        return ExampleRenderState.class;
    }

    @Override
    protected String getTextureLabel() {
        // 可以是任何字符串，但应唯一
        // 为了更清楚，建议加上模组 id 前缀
        return "examplemod: example pip";
    }

    @Override
    protected void renderToTexture(ExampleRenderState renderState, PoseStack pose) {
        // 如果需要，修改 pose
        // 如果想要，可以 push/pop，但写入 picture 时会创建新的 `PoseStack`
        pose.translate(...);

        // 把对象渲染到屏幕上
        VertexConsumer consumer = this.bufferSource.getBuffer(RenderType.lines());
        consumer.addVertex(...).setColor(...).setNormal(...);
        consumer.addVertex(...).setColor(...).setNormal(...);
    }

    // 额外方法

    @Override
    protected void blitTexture(ExampleRenderState renderState, GuiRenderState guiState) {
        // 默认把 picture 作为 `BlitRenderState` 提交到 gui 渲染状态
        // 如果你想修改 `BlitRenderState`，请重写此方法
        // 应调用 `GuiRenderState#submitBlitToCurrentLayer`
        // Bounds 可以为 `null`
        super.blitTexture(renderState, guiState);
    }

    @Override
    protected boolean textureIsReadyToBlit(ExampleRenderState renderState) {
        // 为 true 时，会复用已经写入过的 picture，而不是
        // 构造新的 picture 并使用 `renderToTexture` 写入。
        // 只有在能保证两个元素会被渲染得*完全*相同时，
        // 才应为 true。
        return super.textureIsReadyToBlit(renderState);
    }

    @Override
    protected float getTranslateY(int scaledHeight, int guiScale) {
        // 设置 `PoseStack` 在 Y 方向上平移的初始偏移。
        // 常见实现使用 `scaledHeight / 2f`，让 Y 坐标像 X 一样居中。
        return scaledHeight;
    }

    @Override
    public boolean canBeReusedFor(ExampleRenderState state, int textureWidth, int textureHeight) {
        // NeoForge 添加的方法，用于检查该渲染器是否可在后续帧复用。
        // 为 true 时，会复用上一帧构造的状态和渲染器。
        // 为 false 时，会创建新渲染器。
        return super.canBeReusedFor(state, textureWidth, textureHeight);
    }
}
```

要使用 PiP，必须在[模组事件总线][modbus]上的 `RegisterPictureInPictureRenderersEvent` 中注册渲染器。

```java
@SubscribeEvent // 在模组事件总线上
public static void registerPip(RegisterPictureInPictureRenderersEvent event) {
    event.register(
        // PiP 渲染状态类
        ExampleRenderState.class,
        // 一个 factory，接收 `MultiBufferSource.BufferSource` 并返回 PiP 渲染器
        ExampleRenderer::new
    );
}
```

然后可以使用 NeoForge 添加的 `GuiGraphicsExtractor#submitPictureInPictureRenderState` 提交 PiP 渲染状态：

```java
// 对于某个 GuiGraphicsExtractor graphics
graphics.submitPictureInPictureRenderState(new ExampleRenderState(
    0, 0,
    10, 10,
    // 从栈获取 scissor 区域
    graphics.peekScissorStack()
));
```

:::note
NeoForge 修复了一个会阻止任意给定帧提交多个 PiP 渲染状态实例的 bug。
:::

## Renderable

`Renderable` 本质上是被渲染的对象。这包括屏幕、按钮、聊天框、列表等。`Renderable` 只有一个方法：`#extractRenderState`。它接收用于向屏幕提交元素的 `GuiGraphicsExtractor`、缩放到相对屏幕大小后的鼠标 x 和 y 位置，以及 tick delta（自上一帧以来经过了多少 tick）。

一些常见 renderable 是屏幕和“widget”：可交互元素，例如 `Button`、其子类型 `ImageButton`，以及用于在屏幕上输入文本的 `EditBox`。

## GuiEventListener

Minecraft 中的任何屏幕都实现 `GuiEventListener`。`GuiEventListener` 负责处理用户与屏幕的交互。这包括来自鼠标的输入（移动、点击、释放、拖拽、滚动、鼠标悬停）和键盘输入（按下、释放、键入）。每个方法都会返回关联动作是否成功影响了屏幕。按钮、聊天框、列表等 widget 也会实现该接口。

### ContainerEventHandler

几乎与 `GuiEventListener` 同义的是它们的子类型：`ContainerEventHandler`。它们负责处理包含 widget 的屏幕上的用户交互，管理当前哪个元素获得焦点，以及关联交互如何应用。`ContainerEventHandler` 添加了三个额外功能：可交互子元素、拖拽和聚焦。

事件处理器持有子元素，用于确定元素的交互顺序。在鼠标事件处理器期间（不包括拖拽），列表中第一个被鼠标悬停的子元素会执行其逻辑。

用鼠标拖拽元素（通过 `#mouseClicked` 和 `#mouseReleased` 实现）会提供更精确执行的逻辑。

聚焦允许在事件执行期间优先检查并处理某个特定子元素，例如键盘事件或拖拽鼠标期间。焦点通常通过 `#setFocused` 设置。此外，可以使用 `#nextFocusPath` 循环可交互子元素，并根据传入的 `FocusNavigationEvent` 选择子元素。

:::note
屏幕通过 `AbstractContainerEventHandler` 实现 `ContainerEventHandler`，后者添加了用于拖拽和聚焦子元素的 setter 和 getter 逻辑。
:::

## NarratableEntry

`NarratableEntry` 是可以通过 Minecraft 辅助功能朗读功能读出的元素。每个元素都可以根据悬停或选中情况提供不同朗读内容，优先级通常为焦点、悬停，然后是其他所有情况。

`NarratableEntry` 有四个方法：两个用于确定元素被读取时的优先级（`#narrationPriority` 和 `#getTabOrderGroup`），一个用于确定是否朗读（`#isActive`），最后一个向其关联输出提供朗读内容，供朗读或读取（`#updateNarration`）。

:::note
Minecraft 中的所有 widget 都是 `NarratableEntry`，因此如果使用可用子类型，通常不需要手动实现它。
:::

## 屏幕子类型 {#the-screen-subtype}

有了上面的所有知识，就可以构造一个基础屏幕。为了更容易理解，下面会按通常遇到的顺序介绍屏幕组件。

首先，所有屏幕都接收一个 `Component`，表示屏幕标题。该 component 通常由某个子类型绘制到屏幕上。它在基础屏幕中只用于朗读消息。屏幕也可以接收 `Minecraft` 实例和用于渲染文本的 `Font`；如果未指定，则使用默认实例和字体。

```java
// 在某个 Screen 子类中
public MyScreen(Component title) {
    super(Minecraft.getInstance(), Minecraft.getInstance().font, title);
}
```

### 初始化 {#initialization}

屏幕初始化后，会调用 `#init` 方法。`init` 方法会根据 `Minecraft` 实例以及游戏缩放后的相对宽度和高度，设置屏幕内部的初始设置。任何设置工作，例如添加 widget 或预计算相对坐标，都应在此方法中完成。如果游戏窗口调整大小，屏幕会通过调用 `init` 方法重新初始化。

向屏幕添加 widget 有三种方式，每种方式服务于不同目的：

| 方法 | 描述 |
|:----:|:-----|
|`addWidget` | 添加可交互且可朗读，但不渲染的 widget。 |
|`addRenderableOnly` | 添加只会被渲染的 widget；它不可交互，也不可朗读。 |
|`addRenderableWidget` | 添加可交互、可朗读且会渲染的 widget。 |

通常最常使用 `addRenderableWidget`。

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

屏幕也会使用 `#tick` 方法进行 tick，以执行某种程度的客户端逻辑用于渲染目的。

```java
// 在某个 Screen 子类中
@Override
public void tick() {
    super.tick();

    // 每帧执行一些逻辑
}
```

### 输入处理 {#input-handling}

由于屏幕是 `GuiEventListener` 的子类型，也可以重写输入处理器，例如用于处理特定[按键按下][keymapping]时的逻辑。

### 渲染屏幕 {#rendering-the-screen}

屏幕通过 `#extractRenderStateWithTooltipAndSubtitles` 在三个不同 strata 中提交其元素：背景 stratum、元素 stratum，以及可选的可悬停 strata。

背景 stratum 的元素首先通过 `#extractBackground` 提交，通常包含任何模糊或背景纹理。

:::warning
由 `GuiGraphicsExtractor#blurBeforeThisStratum` 处理的模糊，在任意给定帧上只能调用一次。尝试提交第二次模糊会导致抛出异常。
:::

元素 stratum 的元素随后通过 `#extractRenderState` 方法提交，该方法来自 `Renderable` 子类型。这主要会提交 widget 和标签，并设置要提交的可悬停元素。

最后，可悬停 strata 会提交悬浮在先前元素上方的元素，例如 tooltip。

```java
// 在某个 Screen 子类中

// mouseX 和 mouseY 表示光标在屏幕上的缩放坐标
@Override
public void extractBackground(GuiGraphicsExtractor graphics, int mouseX, int mouseY, float partialTick) {
    // 在背景 stratum 上提交内容
    this.extractTransparentBackground(graphics);
}

@Override
public void extractRenderState(GuiGraphicsExtractor graphics, int mouseX, int mouseY, float partialTick) {
    // 在 widget 前提交内容

    // 如果这是 Screen 的直接子元素，则随后提交 widget
    super.extractRenderState(graphics, mouseX, mouseY, partialTick);

    // 在 widget 后提交内容

    // 设置 tooltip，使其添加到此方法中所有内容之上
    graphics.setTooltipForNextFrame(...);
}
```

### 关闭屏幕 {#closing-the-screen}

屏幕关闭时，有两个方法处理拆除：`#onClose` 和 `#removed`。

`onClose` 会在用户进行关闭当前屏幕的输入时调用。该方法通常用作回调，用于销毁和保存屏幕自身中的任何内部过程。这包括向服务端发送数据包。

`removed` 会在屏幕切换并被释放给垃圾回收器之前调用。它处理屏幕打开前尚未重置回初始状态的任何内容。

```java
// 在某个 Screen 子类中

@Override
public void onClose() {
    // 在这里停止任何 handler

    // 最后调用，以防它干扰 override
    super.onClose();
}

@Override
public void removed() {
    // 在这里重置初始状态

    // 最后调用，以防它干扰 override
    super.removed()
;}
```

## `AbstractContainerScreen`

如果屏幕直接附加到[菜单][menus]，则应改为继承 `AbstractContainerScreen`。`AbstractContainerScreen` 充当菜单的屏幕和输入处理器，并包含用于同步和交互槽位的逻辑。因此，通常只需要重写或实现两个方法，就可以拥有可工作的容器屏幕。再次，为了更容易理解，下面会按通常遇到的顺序介绍容器屏幕组件。

`AbstractContainerScreen` 通常需要五个参数：正在打开的容器菜单（由泛型 `T` 表示）、玩家物品栏（仅用于显示名称）、屏幕本身的标题，以及背景纹理的宽度和高度。

:::note
如果背景纹理宽度和高度是 176 x 166，可以从 super 构造器中省略它们。这并不是指图片大小（通常是 256 x 256 的 PNG），而是其中的具体纹理边界。
:::

这里可以设置若干定位字段：

| 字段 | 描述 |
|:----:|:-----|
| `titleLabelX` | 屏幕标题将渲染到的相对 x 坐标。 |
| `titleLabelY` | 屏幕标题将渲染到的相对 y 坐标。 |
| `inventoryLabelX` | 玩家物品栏名称将渲染到的相对 x 坐标。 |
| `inventoryLabelY` | 玩家物品栏名称将渲染到的相对 y 坐标。 |

:::caution
在前一节中提到，预计算相对坐标应在 `#init` 方法中设置。这一点仍然成立，因为这里提到的值不是预计算坐标，而是静态值和已相对化坐标。

图片值是静态且不变化的，因为它们表示背景纹理大小。为了让渲染更容易，两个额外值（`leftPos` 和 `topPos`）会在 `init` 方法中预计算，标记背景将渲染位置的左上角。标签坐标相对于这些值。

`leftPos` 和 `topPos` 也会作为渲染背景的便捷方式使用，因为它们已经表示要传入 `GuiGraphicsExtractor#blit` 的位置。
:::

```java
// 在某个 AbstractContainerScreen 子类中
public MyContainerScreen(MyMenu menu, Inventory playerInventory, Component title) {
    super(menu, playerInventory, title, 176, 166);

    this.titleLabelX = 10;
    this.inventoryLabelX = 10;
}
```

### 菜单访问 {#menu-access}

由于菜单会传入屏幕，因此菜单中任何已同步的值（无论通过槽位、数据槽还是自定义系统）现在都可以通过 `menu` 字段访问。

### 容器 Tick {#container-tick}

当玩家存活并正在查看屏幕时，容器屏幕会在 `#tick` 方法中通过 `#containerTick` 进行 tick。它本质上取代了容器屏幕中的 `tick`，最常见用途是 tick 配方书。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
protected void containerTick() {
    super.containerTick();

    // 在这里 tick 内容
}
```

### 渲染容器屏幕 {#rendering-the-container-screen}

容器屏幕使用全部三个 strata 来提交其元素。首先，背景 stratum 通过重写 `#extractBackground` 提交背景纹理。然后，元素 stratum 像之前一样在 `#extractContents` 中提交 widget，随后在 `#extractLabels` 中提交标签。最后，`AbstractContainerScreen` 通过 `extractTooltip` 设置要在可悬停 strata 期间提交的 tooltip。

从背景开始，`extractBackground` 会被调用，以向背景 stratum 提交屏幕背景元素。

```java
// 在某个 AbstractContainerScreen 子类中

// 背景纹理位置（assets/<namespace>/<path>）
private static final Identifier BACKGROUND_LOCATION = Identifier.fromNamespaceAndPath(MOD_ID, "textures/gui/container/my_container_screen.png");

@Override
protected void extractBackground(GuiGraphicsExtractor graphics, int mouseX, int mouseY, float partialTick) {
    super.extractBackground(graphics, mouseX, mouseY, a);

    // 提交背景纹理。'leftPos' 和 'topPos' 应已经表示
    // 纹理应渲染位置的左上角，因为它们是从 'imageWidth'
    // 和 'imageHeight' 预计算得出的。两个零表示 PNG 文件中的整数 u/v
    // 坐标，其大小由最后两个整数表示（通常为 256 x 256）。
    graphics.blit(
        RenderPipelines.GUI_TEXTURED,
        BACKGROUND_LOCATION,
        this.leftPos, this.topPos,
        0, 0,
        this.imageWidth, this.imageHeight,
        256, 256
    );
}
```

`extractLabels` 会被调用，以在渲染 stratum 中 widget 之后提交任何文本。它会使用屏幕字体调用 `text` 来提交关联 component。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
protected void extractLabels(GuiGraphicsExtractor graphics, int mouseX, int mouseY) {
    super.extractLabels(graphics, mouseX, mouseY);

    // 假设我们有某个 Component 'label'
    // 'label' 绘制在 'labelX' 和 'labelY'
    // 颜色是 ARGB 值
    // 最后的 boolean 为 true 时渲染投影
    graphics.text(this.font, this.label, this.labelX, this.labelY, 0xFF404040, false);
}
```

:::note
提交标签时，你**不**需要指定 `leftPos` 和 `topPos` 偏移。它们已经在 `Matrix3x2fStack` 中被平移过，因此此方法内的所有内容都会相对于这些坐标提交。
:::

## 注册 AbstractContainerScreen {#registering-an-abstractcontainerscreen}

要将 `AbstractContainerScreen` 与菜单一起使用，需要注册它。这可以通过在 [**模组事件总线**][modbus]上的 `RegisterMenuScreensEvent` 中调用 `register` 完成。

```java
@SubscribeEvent // 在模组事件总线上，且仅在物理客户端
public static void registerScreens(RegisterMenuScreensEvent event) {
    event.register(MY_MENU.get(), MyContainerScreen::new);
}
```

[menus]: ../inventories/menus.md
[network]: ../networking/index.md
[screen]: #the-screen-subtype
[argb]: https://en.wikipedia.org/wiki/RGBA_color_model#ARGB32
[component]: ../resources/client/i18n.md#components
[keymapping]: ../misc/keymappings.md#inside-a-gui
[modbus]: ../concepts/events.md#event-buses
