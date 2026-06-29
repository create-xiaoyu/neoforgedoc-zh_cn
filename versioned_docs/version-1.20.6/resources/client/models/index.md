# 模型 {#models}

模型是 JSON 文件，用来决定方块或物品的视觉形状和纹理。一个模型由长方体元素组成，每个元素都有自己的尺寸，然后会给每个面分配纹理。

每个物品都会根据其注册名分配一个物品模型。例如，注册名为 `examplemod:example_item` 的物品会被分配到 `assets/examplemod/models/item/example_item.json` 中的模型。对于方块来说情况稍微复杂一些，因为它们会先被分配一个方块状态文件。更多信息见[下文][bsfile]。

## 规范 {#specification}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Model][mcwikimodel]_

模型是一个 JSON 文件，根标签中可以包含以下可选属性：

- `loader`：NeoForge 添加。设置自定义模型加载器。更多信息见[自定义模型加载器][custommodelloader]。
- `parent`：设置父模型，格式为相对于 `models` 文件夹的[资源位置][rl]。所有父属性都会先被应用，然后被声明模型中设置的属性覆盖。常见父模型包括：
    - `minecraft:block/block`：所有方块模型的通用父模型。
    - `minecraft:block/cube`：所有使用 1x1x1 立方体模型的模型的父模型。
    - `minecraft:block/cube_all`：立方体模型的变体，六个面都使用同一张纹理，例如圆石或木板。
    - `minecraft:block/cube_bottom_top`：立方体模型的变体，四个水平侧面使用同一张纹理，顶部和底部使用单独纹理。常见示例包括砂岩或錾制石英。
    - `minecraft:block/cube_column`：立方体模型的变体，拥有侧面纹理以及底部和顶部纹理。示例包括原木，以及石英柱和紫珀柱。
    - `minecraft:block/cross`：使用两个带有同一纹理的平面，其中一个顺时针旋转 45°，另一个逆时针旋转 45°，从上方看形成 X（因此得名）。示例包括大多数植物，例如草、树苗和花。
    - `minecraft:item/generated`：经典 2D 扁平物品模型的父模型。游戏中大多数物品都使用它。由于其四边形由纹理生成，因此会忽略 `elements` 块。
    - `minecraft:item/handheld`：2D 扁平物品模型的父模型，使其看起来像真的被玩家手持。主要由工具使用。它是 `item/generated` 的子模型，因此也会忽略 `elements` 块。
    - `minecraft:builtin/entity`：除了 `particle` 之外不指定任何纹理。如果这是父模型，[`BakedModel#isCustomRenderer()`][iscustomrenderer] 会返回 `true`，从而允许使用 [`BlockEntityWithoutLevelRenderer`][bewlr]。
    - 方块物品通常（但并非总是）使用对应方块模型作为父模型。例如，圆石物品模型使用父模型 `minecraft:block/cobblestone`。
- `ambientocclusion`：是否启用[环境光遮蔽][ao]。仅对方块模型有效。默认为 `true`。如果你的自定义方块模型有奇怪的阴影，可以尝试把它设为 `false`。
- `render_type`：见[渲染类型][rendertype]。
- `gui_light`：可以是 `"front"` 或 `"side"`。如果为 `"front"`，光照来自前方，适用于扁平 2D 模型。如果为 `"side"`，光照来自侧方，适用于 3D 模型（尤其是方块模型）。默认为 `"side"`。仅对物品模型有效。
- `textures`：一个子对象，将名称（称为纹理变量）映射到[纹理位置][textures]。纹理变量随后可以在[元素][elements]中使用。它们也可以在元素中指定，但留空以便子模型指定。
    - 方块模型还应额外指定一个 `particle` 纹理。该纹理会在落到方块上、跑过方块或破坏方块时使用。
    - 物品模型也可以使用层纹理，命名为 `layer0`、`layer1` 等，索引更高的层会渲染在索引较低的层之上（例如 `layer1` 会渲染在 `layer0` 上方）。这只在父模型为 `item/generated` 时有效，并且最多只支持 5 层（`layer0` 到 `layer4`）。
- `elements`：长方体[元素][elements]列表。
- `overrides`：[覆盖模型][overrides]列表。仅对物品模型有效。
- `display`：一个子对象，保存不同[视角][perspectives]下的不同显示选项；可能的键见链接文章。只对物品模型有效，但常常在方块模型中指定，以便物品模型继承显示选项。每个视角都是可选子对象，可包含以下选项，并按此顺序应用：
    - `translation`：模型平移，指定为 `[x, y, z]`。
    - `rotation`：模型旋转，指定为 `[x, y, z]`。
    - `scale`：模型缩放，指定为 `[x, y, z]`。
    - `right_rotation`：NeoForge 添加。缩放后应用的第二次旋转，指定为 `[x, y, z]`。
- `transform`：见[根变换][roottransforms]。

:::tip
如果你很难弄清楚某个内容到底该如何指定，可以看看执行类似操作的原版模型。
:::

### 渲染类型 {#render-types}

使用 NeoForge 添加的可选 `render_type` 字段，可以为模型设置渲染类型。如果未设置该字段（所有原版模型都是如此），游戏会回退到 `ItemBlockRenderTypes` 中硬编码的渲染类型。如果 `ItemBlockRenderTypes` 也不包含该方块的渲染类型，则会回退到 `minecraft:solid`。原版提供以下默认渲染类型：

- `minecraft:solid`：用于完全实心的方块，例如石头。
- `minecraft:cutout`：用于任意像素要么完全不透明、要么完全透明的方块，也就是只有完全透明或完全不透明的情况，例如玻璃。
- `minecraft:cutout_mipped`：`minecraft:cutout` 的变体，会在远距离缩小纹理以避免视觉伪影（[mipmapping]）。它不会把 mipmapping 应用于物品渲染，因为这通常不适合物品并可能导致伪影。树叶等方块会使用它。
- `minecraft:cutout_mipped_all`：`minecraft:cutout_mipped` 的变体，也会把 mipmapping 应用于物品模型。
- `minecraft:translucent`：用于任意像素可能半透明的方块，例如染色玻璃。
- `minecraft:tripwire`：用于有特殊要求、需要渲染到天气目标的方块，也就是绊线。

选择正确的渲染类型在一定程度上是性能问题。实心渲染比 cutout 渲染更快，而 cutout 渲染又比半透明渲染更快。因此，你应指定适用于用例的“最严格”渲染类型，因为它也会是最快的。

如果你愿意，也可以添加自己的渲染类型。为此，订阅[模组总线][modbus]上的 [event] `RegisterNamedRenderTypesEvent`，并用 `#register` 注册你的渲染类型。`#register` 有三个或四个参数：

- 渲染类型的名称。它会加上你的模组 id 作为前缀。例如，如果这里使用 `"my_cutout"`，就会提供 `examplemod:my_cutout` 作为可用的新渲染类型（当然，前提是你的模组 id 是 `examplemod`）。
- 区块渲染类型。可以使用 `RenderType.chunkBufferLayers()` 返回列表中的任意类型。
- 实体渲染类型。必须是使用 `DefaultVertexFormat.NEW_ENTITY` 顶点格式的渲染类型。
- 可选：fabulous 渲染类型。必须是使用 `DefaultVertexFormat.NEW_ENTITY` 顶点格式的渲染类型。如果图形模式设为 _Fabulous!_，则会使用它替代常规实体渲染类型。如果省略，则回退到常规渲染类型。通常建议在渲染类型以某种方式使用透明度时设置它。

### 元素 {#elements}

元素是长方体对象的 JSON 表示。它具有以下属性：

- `from`：长方体起始角坐标，指定为 `[x, y, z]`。单位为 1/16 方块。例如，`[0, 0, 0]` 是“左下”角，`[8, 8, 8]` 是中心，`[16, 16, 16]` 是方块的“右上”角。
- `to`：长方体结束角坐标，指定为 `[x, y, z]`。与 `from` 一样，单位为 1/16 方块。

:::tip
Minecraft 将 `from` 和 `to` 的值限制在 `[-16, 32]` 范围内。不过，强烈不建议超出 `[0, 16]`，因为这会导致光照和/或剔除问题。
:::

- `neoforge_data`：见[额外面数据][extrafacedata]。
- `faces`：一个对象，包含最多 6 个面的数据，分别命名为 `north`、`south`、`east`、`west`、`up` 和 `down`。每个面具有以下数据：
    - `uv`：面的 uv，指定为 `[u1, v1, u2, v2]`，其中 `u1, v1` 是左上 uv 坐标，`u2, v2` 是右下 uv 坐标。
    - `texture`：该面使用的纹理。必须是以 `#` 为前缀的纹理变量。例如，如果你的模型有一个名为 `wood` 的纹理，就应使用 `#wood` 引用该纹理。技术上可选；缺失时会使用缺失纹理。
    - `rotation`：可选。将纹理顺时针旋转 90、180 或 270 度。
    - `cullface`：可选。告诉渲染引擎在指定方向上有完整方块接触该面时跳过该面的渲染。方向可以是 `north`、`south`、`east`、`west`、`up` 或 `down`。
    - `tintindex`：可选。指定一个可供颜色处理器使用的着色索引，更多信息见[着色][tinting]。默认为 -1，表示不着色。
    - `neoforge_data`：见[额外面数据][extrafacedata]。

此外，它还可以指定以下可选属性：

- `shade`：仅用于方块模型。可选。此元素的面是否应具有依赖方向的阴影。默认为 true。
- `rotation`：对象旋转，指定为一个包含以下数据的子对象：
    - `angle`：旋转角度，单位为度。可以是 -45 到 45 度之间、步长为 22.5 度的值。
    - `axis`：绕其旋转的轴。目前无法让对象同时绕多个轴旋转。
    - `origin`：可选。旋转原点，指定为 `[x, y, z]`。注意这些是绝对值，也就是说它们不相对于立方体的位置。如果未指定，则使用 `[0, 0, 0]`。

#### 额外面数据 {#extra-face-data}

额外面数据（`neoforge_data`）可以应用到元素以及元素的单个面上。它在所有可用上下文中都是可选的。如果同时指定了元素级和面级额外面数据，面级数据会覆盖元素级数据。额外数据可以指定以下内容：

- `color`：用给定颜色给面着色。必须是 ARGB 值。可以指定为字符串或十进制整数（JSON 不支持十六进制字面量）。默认为 `0xFFFFFFFF`。如果颜色值是常量，它可以用作着色的替代方案。
- `block_light`：覆盖此面使用的方块光照值。默认为 0。
- `sky_light`：覆盖此面使用的天空光照值。默认为 0。
- `ambient_occlusion`：为此面禁用或启用环境光遮蔽。默认为模型中设置的值。

使用自定义的 `neoforge:item_layers` 加载器时，也可以指定额外面数据，将其应用到 `item/generated` 模型中的所有几何体。以下示例中，层 1 会被染成红色，并以满亮度发光：

```json5
{
    "loader": "neoforge:item_layers",
    "parent": "minecraft:item/generated",
    "textures": {
        "layer0": "minecraft:item/stick",
        "layer1": "minecraft:item/glowstone_dust"
    },
    "neoforge_data": {
        "layers": {
            "1": {
                "color": "0xFFFF0000",
                "block_light": 15,
                "sky_light": 15,
                "ambient_occlusion": false
            }
        }
    }
}
```

### 覆盖模型 {#overrides}

物品覆盖可以根据一个浮点值（称为覆盖值）为物品分配不同模型。例如，弓和弩使用它根据拉弓时间改变纹理。覆盖模型既有模型侧，也有代码侧。

模型可以指定一个或多个覆盖模型，当覆盖值等于或大于给定阈值时使用这些模型。例如，弓使用两个不同属性 `pulling` 和 `pull`。`pulling` 被视为 boolean 值，1 表示正在拉弓，0 表示未拉弓；`pull` 表示弓当前拉开的程度。随后它使用这些属性，在蓄力低于 65%（`pulling` 为 1，无 `pull` 值）、65%（`pulling` 为 1，`pull` 为 0.65）和 90%（`pulling` 为 1，`pull` 为 0.9）时指定三个替代模型。如果多个模型适用（因为值越来越大），列表中的最后一个元素会匹配，所以请确保顺序正确。覆盖内容如下：

```json5
{
    // 其他内容
    "overrides": [
        {
            // pulling = 1
            "predicate": {
                "pulling": 1
            },
            "model": "item/bow_pulling_0"
        },
        {
            // pulling = 1, pull >= 0.65
            "predicate": {
                "pulling": 1,
                "pull": 0.65
            },
            "model": "item/bow_pulling_1"
        },
        // pulling = 1, pull >= 0.9
        {
            "predicate": {
                "pulling": 1,
                "pull": 0.9
            },
            "model": "item/bow_pulling_2"
        }
    ]
}
```

代码侧非常简单。假设我们想向物品添加一个名为 `examplemod:property` 的属性，可以在[客户端][side][事件处理器][eventhandler]中使用以下代码：

```java
@SubscribeEvent // 仅在物理客户端上的模组事件总线上
public static void onClientSetup(FMLClientSetupEvent event) {
    event.enqueueWork(() -> { // ItemProperties#register 不是线程安全的，所以需要在主线程调用
        ItemProperties.register(
            // 要应用该属性的物品。
            ExampleItems.EXAMPLE_ITEM,
            // 属性的 id。
            new ResourceLocation("examplemod", "property"),
            // 对计算覆盖值的方法的引用。
            // 参数分别是使用的物品堆叠、关卡上下文、正在使用物品的玩家，
            // 以及可供使用的随机种子。
            (stack, level, player, seed) -> someMethodThatReturnsAFloat()
        );
    });
}
```

:::info
原版 Minecraft 只允许 0 到 1 之间的浮点值。NeoForge 对此打了补丁，允许任意浮点值。
:::

### 根变换 {#root-transforms}

在模型顶层添加 `transform` 属性会告诉加载器：在应用[方块状态文件][bsfile]中的旋转（对方块模型）或 `display` 块中的变换（对物品模型）之前，应对所有几何体应用一个变换。这由 NeoForge 添加。

根变换可以用两种方式指定。第一种方式是使用名为 `matrix` 的单个属性，包含一个 3x4 变换矩阵（行主序，省略最后一行），形式为嵌套 JSON 数组。该矩阵是平移、左旋转、缩放、右旋转和变换原点按该顺序组合后的结果。示例如下：

```json5
{
    // ...
    "transform": {
        "matrix": [
            [0, 0, 0, 0],
            [0, 0, 0, 0],
            [0, 0, 0, 0]
        ]
    }
}
```

第二种方式是指定一个 JSON 对象，包含以下任意条目组合，并按该顺序应用：

- `translation`：相对平移。指定为三维向量（`[x, y, z]`），缺失时默认为 `[0, 0, 0]`。
- `rotation` 或 `left_rotation`：绕平移后的原点旋转，在缩放前应用。默认为不旋转。可用以下方式之一指定：
    - 一个包含单个轴到旋转映射的 JSON 对象，例如 `{"x": 90}`
    - 一个 JSON 对象数组，每个对象都包含单个轴到旋转的映射，并按指定顺序应用，例如 `[{"x": 90}, {"y": 45}, {"x": -22.5}]`
    - 一个包含三个值的数组，每个值指定绕对应轴的旋转，例如 `[90, 45, -22.5]`
    - 一个包含四个值的数组，直接指定四元数，例如 `[0.38268346, 0, 0, 0.9238795]`（= 绕 X 轴旋转 45 度）
- `scale`：相对于平移后原点的缩放。指定为三维向量（`[x, y, z]`），缺失时默认为 `[1, 1, 1]`。
- `post_rotation` 或 `right_rotation`：绕平移后的原点旋转，在缩放后应用。默认为不旋转。指定方式与 `rotation` 相同。
- `origin`：用于旋转和缩放的原点。该变换也会在最后一步移动到这里。可以指定为三维向量（`[x, y, z]`），也可以使用三个内置值之一：`"corner"`（= `[0, 0, 0]`）、`"center"`（= `[0.5, 0.5, 0.5]`）或 `"opposing-corner"`（= `[1, 1, 1]`，默认）。

## 方块状态文件 {#blockstate-files}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Blockstate files][mcwikiblockstate]_

游戏使用方块状态文件为不同[方块状态][blockstates]分配不同模型。游戏中每个已注册方块都必须恰好有一个方块状态文件。为方块状态指定方块模型有两种互斥方式：variants 或 multipart。

在 `variants` 块中，每个方块状态都有一个元素。这是将方块状态关联到模型的主要方式，绝大多数方块都使用它。
- 键是没有方块名称的方块状态字符串表示，例如非含水顶部台阶的 `"type=top,waterlogged=false"`，或没有属性的方块的 `""`。值得注意的是，可以省略未使用的属性。例如，如果 `waterlogged` 属性对所选模型没有影响，`type=top,waterlogged=false` 和 `type=top,waterlogged=true` 两个对象可以合并为一个 `type=top` 对象。这也意味着空字符串对每个方块都是有效的。
- 值可以是单个模型对象，也可以是模型对象数组。如果使用模型对象数组，会从中随机选择一个模型。模型对象由以下数据组成：
    - `model`：模型文件位置路径，相对于命名空间的 `models` 文件夹，例如 `minecraft:block/cobblestone`。
    - `x` 和 `y`：模型在 x 轴/y 轴上的旋转。限制为 90 度步进。各自可选，默认为 0。
    - `uvlock`：旋转模型时是否锁定 UV。可选，默认为 false。
    - `weight`：仅在使用模型对象数组时有用。赋予对象权重，用于选择随机模型对象。可选，默认为 1。

相比之下，`multipart` 块中的元素会根据方块状态属性组合起来。此方法主要由栅栏和墙使用，它们会基于 boolean 属性启用四个方向上的部件。multipart 元素由两部分组成：`when` 块和 `apply` 块。

- `when` 块指定方块状态的字符串表示，或必须满足的属性列表。列表可以命名为 `"OR"` 或 `"AND"`，对其内容执行对应逻辑运算。单个方块状态和值列表也可以通过 `|` 分隔来指定多个实际值（例如 `facing=east|facing=west`）。
- `apply` 块指定要使用的模型对象或模型对象数组。其工作方式与 `variants` 块完全相同。

## 着色 {#tinting}

一些方块（例如草或树叶）会根据其位置和/或属性改变纹理颜色。[模型元素][elements]可以在其面上指定着色索引，这会允许颜色处理器处理相应面。代码侧通过两个事件工作，一个用于方块颜色处理器，一个用于物品颜色处理器。它们的工作方式非常相似，所以我们先看看方块处理器：

```java
@SubscribeEvent // 仅在物理客户端上的模组事件总线上
public static void registerBlockColorHandlers(RegisterColorHandlersEvent.Block event) {
    // 参数分别是方块状态、方块所在的关卡、方块位置和着色索引。
    // 关卡和位置可能为 null。
    event.register((state, level, pos, tintIndex) -> {
        // 替换为你自己的计算。原版参考请查看 BlockColors 类。
        // 颜色采用 ARGB 格式。通常，如果着色索引为 -1，就表示不应执行着色，
        // 而应改用默认值。
        return 0xFFFFFFFF;
    });
}
```

物品处理器的工作方式几乎相同，只是命名和 lambda 参数略有差异：

```java
@SubscribeEvent // 仅在物理客户端上的模组事件总线上
public static void registerItemColorHandlers(RegisterColorHandlersEvent.Item event) {
    // 参数分别是物品堆叠和着色索引。
    event.register((stack, tintIndex) -> {
        // 与上文一样，替换为你自己的计算。原版值在 ItemColors 类中。
        // 同样，着色索引 -1 表示不着色，应改用默认值。
        return 0xFFFFFFFF;
    });
}
```

请注意，`item/generated` 模型会为其各个层指定着色索引：`layer0` 的着色索引为 0，`layer1` 的着色索引为 1，依此类推。另外请记住，方块物品是物品而不是方块，需要物品颜色处理器才能被染色。

## 注册额外模型 {#registering-additional-models}

未以某种方式关联到方块或物品、但在其他上下文中仍然需要的模型（例如[方块实体渲染器][ber]中的模型），可以通过 `ModelEvent.RegisterAdditional` 注册：

```java
@SubscribeEvent // 仅在物理客户端上的模组事件总线上
public static void registerAdditional(ModelEvent.RegisterAdditional event) {
    event.register(new ResourceLocation("examplemod", "block/example_unused_model"));
}
```

[ao]: https://en.wikipedia.org/wiki/Ambient_occlusion
[ber]: ../../../blockentities/ber.md
[bewlr]: ../../../items/bewlr.md
[bsfile]: #blockstate-files
[custommodelloader]: modelloaders.md
[elements]: #elements
[event]: ../../../concepts/events.md
[eventhandler]: ../../../concepts/events.md#registering-an-event-handler
[extrafacedata]: #extra-face-data
[iscustomrenderer]: bakedmodel.md#others
[mcwiki]: https://minecraft.wiki
[mcwikiblockstate]: https://minecraft.wiki/w/Tutorials/Models#Block_states
[mcwikimodel]: https://minecraft.wiki/w/Model
[mipmapping]: https://en.wikipedia.org/wiki/Mipmap
[modbus]: ../../../concepts/events.md#event-buses
[overrides]: #overrides
[perspectives]: bakedmodel.md#perspectives
[rendertype]: #render-types
[roottransforms]: #root-transforms
[rl]: ../../../misc/resourcelocation.md
[side]: ../../../concepts/sides.md
[textures]: ../textures.md
[tinting]: #tinting
