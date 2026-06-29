# 屏幕 {#screens}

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

### GuiGraphics

提交到 `GuiRenderState` 的任何元素通常都通过 `GuiGraphics` 处理。`GuiGraphics` 是提交阶段几乎每个方法的第一个参数，包含用于提交常用渲染对象的方法。

`GuiGraphics` 以 `Matrix3x2fStack` 暴露当前 pose，以便应用任何 XY 变换：

```java
// 对于某个 GuiGraphics graphics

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
// 对于某个 GuiGraphics graphics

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

`GuiRenderState` 由作为双向链表的 `GuiRenderState.Node` 组成，使用“up”和“down”而不是“first”和“last”。节点会从“down”到“up”渲染。每个节点都保存自己的层数据，其中包含渲染状态。当元素最初提交到 `GuiRenderState` 时，它会根据定义的 `ScreenArea#bounds` 决定使用或创建哪个节点。被选中或创建的节点，是所有与其相交元素中最高节点的上一层节点。

:::warning
虽然 `ScreenArea#bounds` 被标记为 nullable，但提交到渲染状态的元素如果未定义 bounds，就不会被添加。该方法之所以 nullable，只是因为渲染阶段提交的元素会被添加到当前节点，而不是根据 bounds 计算其节点。
:::

每个节点列表都称为渲染状态中的一个 stratum。渲染状态可以通过调用 `GuiGraphics#nextStratum` 拥有多个 strata，该调用会创建新的节点列表。新 stratum 会渲染在所有先前 stratum 的元素之上（例如物品 tooltip）。调用 `nextStratum` 后，不能再返回之前的 stratum。

### `GuiElementRenderState`

`GuiElementRenderState` 保存 GUI 元素如何渲染到屏幕上的元数据。元素渲染状态扩展 `ScreenArea`，以定义屏幕上的 `bounds`。bounds 应始终包含被渲染元素的完整范围，以便它在节点列表中正确排序。bounds 计算通常会接收下面的一些参数，包括位置和 pose。

`scissorArea` 会裁剪元素可渲染的区域。如果 `scissorArea` 为 `null`，则整个元素会渲染到屏幕上。类似地，如果 `scissorArea` 矩形不与 `bounds` 相交，则不会渲染任何内容。

剩下三个方法处理元素的实际渲染。`pipeline` 定义元素使用的着色器和元数据。`textureSetup` 可以在片段着色器中指定 `Sampler0`、`Sampler1`、`Sampler2` 或某种组合。最后，`buildVertices` 传递要上传到缓冲区的顶点。它接收用于写入顶点的 `VertexConsumer`，以及要使用的 Z 坐标。

如果 `GuiGraphics` 提供的可用方法不够，NeoForge 添加了 `GuiGraphics#submitGuiElementRenderState` 方法，用于提交自定义元素渲染状态。

```java
// 对于某个 GuiGraphics graphics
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
    public void buildVertices(VertexConsumer consumer, float z) {
        // 使用管线指定的顶点格式构建顶点
        // 对 GUI 而言，使用带位置和颜色的 quad
        // 颜色必须是 ARGB 格式
        consumer.addVertexWith2DPose(this.pose, 0,  0,  z).setUv(0, 0).setColor(0xFFFFFFFF);
        consumer.addVertexWith2DPose(this.pose, 0,  10, z).setUv(0, 1).setColor(0xFFFFFFFF);
        consumer.addVertexWith2DPose(this.pose, 10, 10, z).setUv(1, 1).setColor(0xFFFFFFFF);
        consumer.addVertexWith2DPose(this.pose, 10, 0,  z).setUv(1, 0).setColor(0xFFFFFFFF);
    }
});
```

### 元素排序 {#element-ordering}

到目前为止，上面展示的元素只在 XY 坐标上运作。另一方面，Z 坐标会根据元素的渲染顺序自动计算。从 Z 值 `0` 开始，每个元素都会比前一个元素向前渲染 `0.01`。3D 元素会先绘制到 2D 纹理上，再渲染到屏幕，因此很少会发生 Z-fighting，如果有也非常罕见。

在渲染阶段，每个 stratum 会按顺序渲染，节点列表中的节点从“down”到“up”渲染。那么，在给定节点内部又如何排序呢？这由 `GuiRenderer#ELEMENT_SORT_COMPARATOR` 处理，它会根据元素的 `GuiElementRenderState#scissorArea`、`pipeline`，然后 `textureSetup` 对元素排序。

:::warning
为文本渲染的 glyph 不会被排序，并且始终会在当前节点中的所有元素之后渲染。
:::

未指定 `scissorArea` 的元素始终最先渲染，随后按顶部 Y、底部 Y、左 X，最后右 X 排序。如果两个元素的 `scissorArea` 相同，则会使用 `pipeline` 的排序键（通过 `RenderPipeline#getSortKey`）。排序键基于 `RenderPipeline` 构建的顺序，在原版中也就是 `RenderPipelines` 中静态常量的类加载顺序。如果排序键相同，则使用 `textureSetup`。未指定 `textureSetup` 的元素排在前面，随后是纹理元素的排序键（通过 `TextureSetup#getSortKey`）。

:::warning
从技术层面看，由于 `RenderPipeline` 和 `TextureSetup`，元素排序不是确定性的。这是因为排序目标不是确定性，而是尽可能以最少的管线和纹理切换渲染元素。
:::

## `GuiGraphics` 中的方法 {#methods-in-guigraphics}

`GuiGraphics` 包含用于提交常用对象进行渲染的方法。这些方法分为六类：彩色矩形、字符串、纹理、物品、tooltip 和画中画。每个方法都会提交一个元素，并根据 `enableScissor` / `disableScissor` 继承来自 `pose` 的当前 pose 和来自 `peekScissorStack` 的 scissor 区域。提供给这些方法的任何颜色都必须是 [ARGB][argb] 格式。

### 彩色矩形 {#colored-rectangles}

彩色矩形使用 `ColoredRectangleRenderState` 提交。所有 fill 方法都可以接收可选的 `RenderPipeline` 和 `TextureSetup`，用于指定矩形应如何渲染。可以提交三种类型的彩色矩形。

首先，有彩色的水平和垂直单像素宽线，分别是 `hLine` 和 `vLine`。`hLine` 接收两个定义左和右（包含）的 X 坐标、顶部 Y 坐标以及颜色。`vLine` 接收左 X 坐标、两个定义顶部和底部（包含）的 Y 坐标以及颜色。

其次，是 `fill` 方法，它提交一个要绘制到屏幕上的矩形。线条方法内部会调用此方法。它接收左 X 坐标、顶部 Y 坐标、右 X 坐标、底部 Y 坐标以及颜色。

第三，是 `renderOutline` 方法，它提交四个一像素宽的矩形作为轮廓。它接收左 X 坐标、顶部 Y 坐标、轮廓宽度、轮廓高度以及颜色。

最后，是 `fillGradient` 方法，它绘制一个带垂直渐变的矩形。它接收左 X 坐标、顶部 Y 坐标、右 X 坐标、底部 Y 坐标以及底部和顶部颜色。

### 字符串 {#strings}

字符串、[`Component`][component] 和 `FormattedCharSequence` 使用 `GuiTextRenderState` 提交。每个字符串都会通过提供的 `Font` 绘制，该 `Font` 会使用指定的 `GlyphRenderTypes#guiPipeline` 创建 `BakedGlyph.GlyphInstance`，并可选创建 `BakedGlyph.Effect`。然后，文本渲染状态会在渲染阶段被转换为 `GlyphRenderState`，并且可能为字符串中的每个字符转换为 `GlyphEffectRenderState`。

字符串可以用两种对齐方式渲染：左对齐字符串（`drawString`）和居中字符串（`drawCenteredString`）。二者都接收要用于渲染字符串的字体、要绘制的字符串、分别表示字符串左侧或中心的 X 坐标、顶部 Y 坐标以及颜色。左对齐字符串还可以接收是否为文本绘制投影。

如果文本应在给定边界内换行，可以改用 `drawWordWrap`。如果文本应拥有某种矩形背景，则可以使用 `drawStringWithBackdrop`。二者默认都会提交左对齐字符串。

:::note
字符串通常应作为 [`Component`][component] 传入，因为它们可以处理各种用例，包括该方法的另外两个重载。
:::

### 纹理 {#textures}

纹理通过 `BlitRenderState` 提交，因此方法名为 `blit`。`BlitRenderState` 会复制图片的位，并通过 `RenderPipeline` 参数将其渲染到屏幕上。每个 `blit` 还接收一个 `ResourceLocation`，表示纹理的绝对位置：

```java
// 指向 'assets/examplemod/textures/gui/container/example_container.png'
private static final ResourceLocation TEXTURE = ResourceLocation.fromNamespaceAndPath("examplemod", "textures/gui/container/example_container.png");
```

虽然有许多不同的 `blit` 重载，但我们只讨论其中两个。

第一个 `blit` 接收两个整数，然后两个浮点数，最后再接收四个整数，并假定图片位于 PNG 文件中。它接收屏幕上的左 X 和顶部 Y 坐标、PNG 内部的左 X 和顶部 Y 坐标、要渲染图片的宽度和高度，以及 PNG 文件的宽度和高度。

:::tip
必须指定 PNG 文件大小，这样坐标才能被归一化，以获得对应的 UV 值。
:::

第二个 `blit` 会在末尾额外添加一个整数，表示要绘制图片的 tint 颜色。如果未指定，tint 颜色为 `0xFFFFFFFF`。

#### `blitSprite`

`blitSprite` 是 `blit` 的特殊实现，其中纹理从 GUI 纹理图集中获取。大多数叠加在背景上的纹理，例如熔炉 GUI 中的“燃烧进度”叠加层，都是 sprite。所有 sprite 纹理都相对于 `textures/gui/sprites`，且不需要指定文件扩展名。

```java
// 指向 'assets/examplemod/textures/gui/sprites/container/example_container/example_sprite.png'
private static final ResourceLocation SPRITE = ResourceLocation.fromNamespaceAndPath("examplemod", "container/example_container/example_sprite");
```

一组 `blitSprite` 方法与 `blit` 具有相同参数，但不包括用于处理 PNG 坐标、宽度和高度的四个整数。

另一组 `blitSprite` 方法接收更多纹理信息，以允许绘制 sprite 的一部分。这些方法接收 sprite 的宽度和高度、sprite 中的 X 和 Y 坐标、屏幕上的左 X 和顶部 Y 坐标、tint 颜色，以及要渲染图片的宽度和高度。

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

### 物品 {#items}

物品使用 `GuiItemRenderState` 提交。在渲染阶段，物品渲染状态会根据物品边界和客户端物品属性，转换为 `BlitRenderState` 或 `OversizedItemRenderState`。

`renderItem` 除了屏幕上的左 X 和顶部 Y 坐标外，还接收一个 `ItemStack`。它可以可选接收持有该物品的 `LivingEntity`、该堆叠所在的当前 `Level`，以及一个带种子的值。还有一个替代方法 `renderFakeItem`，它会把 `LivingEntity` 设为 `null`。

物品装饰，例如耐久条、冷却和数量，由 `renderItemDecorations` 处理。它接收与基础 `renderItem` 相同的参数，此外还接收 `Font` 和数量文本覆盖值。

### 工具提示 {#tooltips}

Tooltip 会通过上述多种渲染状态提交。tooltip 方法分为两类：“下一帧”和“立即”。两类方法都会接收用于渲染文本的 `Font`、某个 `Component` 列表、用于特殊渲染的可选 `TooltipComponent`、左 X 和顶部 Y、用于调整位置的 `ClientTooltipPositioner`，以及背景和边框纹理。

下一帧 tooltip 并不会真的在下一帧提交 tooltip，而是把 tooltip 提交推迟到 `Screen#render` 被调用之后。该 tooltip 会被添加到新的 stratum 中，也就会渲染在屏幕中所有元素之上。下一帧方法的形式为 `set*Tooltip*ForNextFrame`。它们还可以额外接收一个布尔值，表示如果当前已有延迟 tooltip，是否覆盖它；以及一个渲染 tooltip 应使用的 `ItemStack`。

另一方面，立即 tooltip 会在方法被调用时立刻提交。立即方法的形式为 `renderTooltip`。它们还接收 tooltip 正悬停其上的 `ItemStack`。

### 画中画 {#picture-in-picture}

画中画（Picture-in-Picture，PiP）允许任意对象被绘制到屏幕上。PiP 不直接绘制到输出，而是把对象绘制到一个中间纹理，也就是一张“picture”上，然后在渲染阶段把它作为 `BlitRenderState` 提交到 `GuiRenderState`。`GuiGraphics` 通过 `submit*RenderState` 为地图、实体、玩家皮肤、书本模型、旗帜图案、告示牌和性能分析图表提供方法。

:::note
当 `ClientItem.Properties#oversizedInGui` 为 true 时，超过默认 16x16 边界的物品会使用 `OversizedItemRenderer` PiP 作为其渲染机制。
:::

每个 PiP 都会提交一个 `PictureInPictureRenderState`，用于把对象渲染到屏幕上。类似于 `GuiElementRenderState`，`PictureInPictureRenderState` 也扩展 `ScreenArea`，用 `bounds` 定义边界，并用 `scissorArea` 定义 scissor。随后，`PictureInPictureRenderState` 会定义 picture 的渲染位置和大小，指定左 X（`x0`）、右 X（`x1`）、顶部 Y（`y0`）和底部 Y（`y1`）。picture 内的元素也可以通过某个 float 值进行 `scale`。最后，还可以使用额外的 `pose` 来变换 picture 的 XY 坐标。默认情况下这是单位 pose，因为通常被渲染对象已经在 picture 内部完成了变换。为了便于实现，可以使用 `PictureInPictureRenderState#getBounds` 计算 `bounds`；但如果修改了 `pose`，就需要实现自己的逻辑。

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

为了把 PiP 渲染状态绘制并提交到 picture，每个 PiP 都有自己的 `PictureInPictureRenderer<T>`，其中 `T` 是实现的 `PictureInPictureRenderState`。有许多方法可以被重写，让用户几乎完全控制整个管线，但有三个方法必须实现。

第一个是 `getRenderStateClass`，它只返回 `PictureInPictureRenderState` 的类。在原版中，该方法用于注册此渲染器对应的渲染状态。NeoForge 仍然使用渲染状态类，但会通过事件提供注册，将其映射到一个动态渲染器池，而不是调用 `getRenderStateClass`。

然后是 `getTextureLabel`，它为正在写入的 picture 提供唯一调试标签。最后是 `renderToTexture`，它会真正把对象绘制到 picture 上，类似于其他渲染方法。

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
        // 可以是任何字符串，但应保持唯一
        // 为了更清晰，建议加上 mod id 前缀
        return "examplemod: example pip";
    }

    @Override
    protected void renderToTexture(ExampleRenderState renderState, PoseStack pose) {
        // 如有需要，修改 pose
        // 可以根据需要 push/pop，但写入 picture 时会创建新的 `PoseStack`
        pose.translate(...);

        // 把对象渲染到屏幕
        VertexConsumer consumer = this.bufferSource.getBuffer(RenderType.lines());
        consumer.addVertex(...).setColor(...).setNormal(...);
        consumer.addVertex(...).setColor(...).setNormal(...);
    }

    // 额外方法

    @Override
    protected void blitTexture(ExampleRenderState renderState, GuiRenderState guiState) {
        // 默认把 picture 作为 `BlitRenderState` 提交到 gui 渲染状态
        // 如果想修改 `BlitRenderState`，请重写此方法
        // 应调用 `GuiRenderState#submitBlitToCurrentLayer`
        // Bounds 可以为 `null`
        super.blitTexture(renderState, guiState);
    }

    @Override
    protected boolean textureIsReadyToBlit(ExampleRenderState renderState) {
        // 为 true 时，会复用已经写入过的 picture，而不是
        // 构造新的 picture 并使用 `renderToTexture` 写入它。
        // 只有在能够保证两个元素会被渲染得*完全*相同时，
        // 才应返回 true。
        return super.textureIsReadyToBlit(renderState);
    }

    @Override
    protected float getTranslateY(int scaledHeight, int guiScale) {
        // 设置 `PoseStack` 在 Y 方向上被平移的初始偏移量。
        // 常见实现会使用 `scaledHeight / 2f`，以像 X 一样居中 Y 坐标。
        return scaledHeight;
    }

    @Override
    public boolean canBeReusedFor(ExampleRenderState state, int textureWidth, int textureHeight) {
        // NeoForge 添加的方法，用于检查此渲染器能否在后续帧复用。
        // 为 true 时，会复用上一帧构造的状态和渲染器。
        // 为 false 时，会创建新的渲染器。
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
        // 接收 `MultiBufferSource.BufferSource` 并返回 PiP 渲染器的工厂
        ExampleRenderer::new
    );
}
```

随后可以使用 NeoForge 添加的 `GuiGraphics#submitPictureInPictureRenderState` 提交 PiP 渲染状态：

```java
// 对于某个 GuiGraphics graphics
graphics.submitPictureInPictureRenderState(new ExampleRenderState(
    0, 0,
    10, 10,
    // 从栈中获取 scissor 区域
    graphics.peekScissorStack()
));
```

:::note
NeoForge 修复了一个会阻止在任何给定帧提交多个 PiP 渲染状态实例的 bug。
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

屏幕初始化后，会调用 `#init` 方法。`init` 方法会从 `Minecraft` 实例中设置屏幕内部的初始设置，以及由游戏缩放得到的相对宽度和高度。任何设置工作，例如添加 widget 或预计算相对坐标，都应在此方法中完成。如果游戏窗口大小发生变化，屏幕会通过调用 `init` 方法重新初始化。

有三种方式可以向屏幕添加 widget，每种都有不同用途：

| 方法                 | 描述                                               |
|:--------------------:|:---------------------------------------------------|
|`addWidget`           | 添加可交互且可旁白朗读、但不会渲染的 widget。     |
|`addRenderableOnly`   | 添加只会渲染的 widget；它不可交互，也不会被旁白朗读。 |
|`addRenderableWidget` | 添加可交互、可旁白朗读且会渲染的 widget。         |

通常最常使用的是 `addRenderableWidget`。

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

屏幕会通过 `#renderWithTooltip` 在三个不同的 strata 中提交元素：背景 stratum、渲染 stratum，以及可选的 tooltip stratum。

背景 stratum 元素会首先通过 `#renderBackground` 提交，通常包含任何模糊或背景纹理。

:::warning
通过 `GuiGraphics#blurBeforeThisStratum` 处理的模糊，在任何给定帧中只能调用一次。尝试渲染第二个模糊会导致抛出异常。
:::

接下来，渲染 stratum 元素会通过 `#render` 方法提交，该方法来自作为 `Renderable` 子类型的身份。这主要会提交 widget 和标签，并设置要在下一个 stratum 中渲染的 tooltip。

最后，tooltip stratum 会提交设置好的 tooltip。tooltip 会在渲染 stratum 中通过 `GuiGraphics#setTooltipForNextFrame` 或 `GuiGraphics#setComponentTooltipFromElementsForNextFrame` 提交，这些方法可以接收要提交的文本或 tooltip 组件，以及 tooltip 应在屏幕上渲染位置的 XY 相对坐标。

```java
// 在某个 Screen 子类中

// mouseX 和 mouseY 表示光标在屏幕上的缩放坐标
@Override
public void renderBackground(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
    // 在背景 stratum 上提交内容
    this.renderTransparentBackground(graphics);
}

@Override
public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
    // 在 widget 之前提交内容

    // 如果这是 Screen 的直接子类，则随后渲染 widget
    super.render(graphics, mouseX, mouseY, partialTick);

    // 在 widget 之后提交内容

    // 设置 tooltip，让它被添加到此方法中所有内容之上
    graphics.setTooltipForNextFrame(...);
}
```

### 关闭屏幕 {#closing-the-screen}

屏幕关闭时，有两个方法负责清理：`#onClose` 和 `#removed`。

`onClose` 会在用户输入导致当前屏幕关闭时调用。该方法通常用作回调，用于销毁并保存屏幕自身的任何内部流程。这包括向服务端发送数据包。

`removed` 会在屏幕即将切换并被交给垃圾回收器前调用。它会处理屏幕打开前的初始状态尚未被重置的任何内容。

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

如果某个屏幕直接附着到[菜单][menus]，则应改为继承 `AbstractContainerScreen`。`AbstractContainerScreen` 充当菜单的屏幕和输入处理器，并包含同步和交互槽位的逻辑。因此，通常只需要重写或实现两个方法，就能得到一个可工作的容器屏幕。再次说明，为了更容易理解，下面会按照通常遇到的顺序介绍容器屏幕的各个组件。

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

image 值是静态且不变化的，因为它们表示背景纹理大小。为了在渲染时更方便，两个额外值（`leftPos` 和 `topPos`）会在 `init` 方法中预计算，标记背景将被渲染位置的左上角。标签坐标相对于这些值。

`leftPos` 和 `topPos` 也可作为渲染背景的便捷方式，因为它们已经表示了传给 `GuiGraphics#blit` 的位置。
:::

```java
// 在某个 AbstractContainerScreen 子类中
public MyContainerScreen(MyMenu menu, Inventory playerInventory, Component title) {
    super(menu, playerInventory, title);

    this.titleLabelX = 10;
    this.inventoryLabelX = 10;

    // 如果更改了 'imageHeight'，也必须更改 'inventoryLabelY'，
    // 因为该值依赖 'imageHeight' 的值。
}
```

### 菜单访问 {#menu-access}

由于菜单会传入屏幕，因此现在可以通过 `menu` 字段访问菜单中存在并已同步的任何值（无论是通过槽位、数据槽，还是自定义系统同步）。

### 容器 Tick {#container-tick}

当玩家存活且正在查看屏幕时，容器屏幕会在 `#tick` 方法中通过 `#containerTick` 执行 tick。这本质上取代了容器屏幕中的 `tick`，其最常见用途是 tick 配方书。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
protected void containerTick() {
    super.containerTick();

    // 在这里 tick 内容
}
```

### 渲染容器屏幕 {#rendering-the-container-screen}

容器屏幕会使用全部三个 strata 提交元素。首先，背景 stratum 通过 `#renderBg` 提交背景纹理。然后，渲染 stratum 像之前一样通过 `#render` 提交 widget，随后通过 `#renderLabels` 提交任何文本。最后，`AbstractContainerScreen` 也提供了辅助方法 `renderTooltip`，用于把 tooltip 提交到 tooltip stratum。

从 `render` 开始，最常见的重写（通常也是唯一情况）会调用 super 来提交容器屏幕元素，然后调用 `renderTooltip`。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
    // 提交要渲染的 widget 和标签
    super.render(graphics, mouseX, mouseY, partialTick);

    // 此方法由容器屏幕添加，用于在 tooltip stratum 中
    // 提交被悬停槽位的 tooltip。
    this.renderTooltip(graphics, mouseX, mouseY);
}
```

`renderBg` 会被调用，用于向背景 stratum 提交屏幕的背景元素。

```java
// 在某个 AbstractContainerScreen 子类中

// 背景纹理的位置（assets/<namespace>/<path>）
private static final ResourceLocation BACKGROUND_LOCATION = ResourceLocation.fromNamespaceAndPath(MOD_ID, "textures/gui/container/my_container_screen.png");

@Override
protected void renderBg(GuiGraphics graphics, float partialTick, int mouseX, int mouseY) {
    // 提交背景纹理。'leftPos' 和 'topPos' 应已表示
    // 纹理将被渲染位置的左上角，因为它们已经根据
    // 'imageWidth' 和 'imageHeight' 预计算。两个 0 表示
    // PNG 文件内部的整数 u/v 坐标，其大小由最后两个
    // 整数表示（通常为 256 x 256）。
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

`renderLabels` 会在渲染 stratum 中的 widget 之后被调用，用于提交任何文本。它会使用屏幕字体调用 `drawString`，以提交相关组件。

```java
// 在某个 AbstractContainerScreen 子类中
@Override
protected void renderLabels(GuiGraphics graphics, int mouseX, int mouseY) {
    super.renderLabels(graphics, mouseX, mouseY);

    // 假设我们有某个 Component 'label'
    // 'label' 会绘制在 'labelX' 和 'labelY'
    // 颜色是 ARGB 值
    // 最后的布尔值为 true 时会渲染投影
    graphics.drawString(this.font, this.label, this.labelX, this.labelY, 0xFF404040, false);
}
```

:::note
提交标签时，**不**需要指定 `leftPos` 和 `topPos` 偏移。它们已经在 `Matrix3x2fStack` 内被平移，因此此方法中的所有内容都会相对于这些坐标提交。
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
