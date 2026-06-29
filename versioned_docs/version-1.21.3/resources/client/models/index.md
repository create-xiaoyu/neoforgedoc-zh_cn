# 模型

模型是 JSON 文件，用来决定方块或物品的视觉形状和纹理。一个模型由长方体元素组成，每个元素都有自己的尺寸，然后会给每个面分配纹理。

物品使用其[客户端物品][citems]定义的关联模型，而方块使用[方块状态文件][bsfile]中的关联模型。这些位置都相对于 `models` 目录，因此，名称为 `examplemod:item/example_model` 的模型会由 `assets/examplemod/models/item/example_model.json` 中的 JSON 定义。

## 规范

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Model][mcwikimodel]_

模型是一个 JSON 文件，根标签中可以包含以下可选属性：

- `loader`：NeoForge 添加。设置自定义模型加载器。更多信息见[模型加载器][custommodelloader]。
- `parent`：设置父模型，格式为相对于 `models` 文件夹的[资源位置][rl]。所有父属性都会先被应用，然后被声明模型中设置的属性覆盖。常见父模型包括：
    - `minecraft:block/block`：所有方块模型的通用父模型。
    - `minecraft:block/cube`：所有使用 1x1x1 立方体模型的模型的父模型。
    - `minecraft:block/cube_all`：立方体模型的变体，六个面都使用同一张纹理，例如圆石或木板。
    - `minecraft:block/cube_bottom_top`：立方体模型的变体，四个水平侧面使用同一张纹理，顶部和底部使用单独纹理。常见示例包括砂岩或錾制石英。
    - `minecraft:block/cube_column`：立方体模型的变体，拥有侧面纹理以及底部和顶部纹理。示例包括原木，以及石英柱和紫珀柱。
    - `minecraft:block/cross`：使用两个带有同一纹理的平面，其中一个顺时针旋转 45°，另一个逆时针旋转 45°，从上方看形成 X（因此得名）。示例包括大多数植物，例如草、树苗和花。
    - `minecraft:item/generated`：经典 2D 扁平物品模型的父模型。游戏中大多数物品都使用它。由于其四边形由纹理生成，因此会忽略 `elements` 块。
    - `minecraft:item/handheld`：2D 扁平物品模型的父模型，使其看起来像真的被玩家手持。主要由工具使用。它是 `item/generated` 的子模型，因此也会忽略 `elements` 块。
    - 方块物品通常（但并非总是）使用对应方块模型作为其[物品模型][itemmodels]。例如，圆石客户端物品使用 `minecraft:block/cobblestone` 模型。
- `ambientocclusion`：是否启用[环境光遮蔽][ao]。仅对方块模型有效。默认为 `true`。如果你的自定义方块模型有奇怪的阴影，可以尝试把它设为 `false`。
- `gui_light`：可以是 `"front"` 或 `"side"`。如果为 `"front"`，光照来自前方，适用于扁平 2D 模型。如果为 `"side"`，光照来自侧方，适用于 3D 模型（尤其是方块模型）。默认为 `"side"`。仅对物品模型有效。
- `textures`：一个子对象，将名称（称为材质变量）映射到 `Material`。材质变量随后可以在[元素][elements]中使用。它们也可以在元素中指定，但留空以便子模型指定。
    - `sprite`：[纹理位置][textures]。
    - `force_translucent`：为 `true` 时，强制应用此纹理的面在 'translucent' 层渲染。为 `false` 时：
        - 如果纹理只包含不透明像素（alpha `255`），该面会在 'solid' 层渲染。
        - 如果纹理包含不透明像素或完全透明像素（alpha 为 `0` 或 `255`），该面会在 'cutout' 层渲染。
        - 否则，该面会在 'translucent' 层渲染。

:::tip
方块模型还应额外指定一个 `particle` 纹理。该纹理会在落到方块上、跑过方块或破坏方块时使用。

物品模型也可以使用层纹理，命名为 `layer0`、`layer1` 等，索引更高的层会渲染在索引较低的层之上（例如 `layer1` 会渲染在 `layer0` 上方）。这只在父模型为 `item/generated` 时有效，并且最多只支持 5 层（`layer0` 到 `layer4`）。
:::

- `elements`：长方体[元素][elements]列表。
- `display`：一个子对象，保存不同[视角][perspectives]下的不同显示选项；可能的键见链接文章。只对物品模型有效，但常常在方块模型中指定，以便物品模型继承显示选项。每个视角都是可选子对象，可包含以下选项，并按此顺序应用：
    - `translation`：模型平移，指定为 `[x, y, z]`。
    - `rotation`：模型旋转，指定为 `[x, y, z]`。
    - `scale`：模型缩放，指定为 `[x, y, z]`。
    - `right_rotation`：NeoForge 添加。缩放后应用的第二次旋转，指定为 `[x, y, z]`。
- `transform`：见[根变换][roottransforms]。

:::tip
如果你很难弄清楚某个内容到底该如何指定，可以看看执行类似操作的原版模型。
:::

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
    - `angle`：旋转角度，单位为度。
    - `axis`：绕其旋转的轴。目前无法让对象同时绕多个轴旋转。
    - `origin`：可选。旋转原点，指定为 `[x, y, z]`。注意这些是绝对值，也就是说它们不相对于立方体的位置。如果未指定，则使用 `[0, 0, 0]`。

#### 额外面数据 {#extra-face-data}

额外面数据（`neoforge_data`）可以应用到元素，也可以应用到元素的单个面。它在所有可用上下文中都是可选的。如果同时指定了元素级和面级额外面数据，面级数据会覆盖元素级数据。额外数据可以指定以下内容：

- `color`：用给定颜色为该面着色。必须是 ARGB 值。可以指定为字符串或十进制整数（JSON 不支持十六进制字面量）。默认为 `0xFFFFFFFF`。如果颜色值是常量，可以用它替代着色。
- `block_light`：覆盖此面使用的方块光照值。默认为 0。
- `sky_light`：覆盖此面使用的天空光照值。默认为 0。
- `ambient_occlusion`：禁用或启用此面的环境光遮蔽。默认为模型中设置的值。

### 根变换 {#root-transforms}

在模型顶层添加 `transform` 属性会告诉加载器：在[方块状态文件][bsfile]中的旋转（方块模型）或 `display` 块中的变换（物品模型）应用之前，应先对所有几何体应用一个变换。这是 NeoForge 添加的功能。

根变换可以通过两种方式指定。第一种方式是使用名为 `matrix` 的单个属性，其中包含一个变换 3x4 矩阵（行优先顺序，省略最后一行），以嵌套 JSON 数组形式表示。该矩阵是平移、左旋转、缩放、右旋转和变换原点按此顺序组合后的结果。示例如下：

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

第二种方式是指定一个 JSON 对象，其中可以包含以下条目的任意组合，并按此顺序应用：

- `translation`：相对平移。指定为三维向量（`[x, y, z]`），缺失时默认为 `[0, 0, 0]`。
- `rotation` 或 `left_rotation`：绕已平移原点的旋转，会在缩放前应用。默认为无旋转。可通过以下方式之一指定：
    - 一个 JSON 对象，其中包含单个轴到旋转角的映射，例如 `{"x": 90}`。
    - 一个 JSON 对象数组，每个对象都包含单个轴到旋转角的映射，并按指定顺序应用，例如 `[{"x": 90}, {"y": 45}, {"x": -22.5}]`。
    - 一个包含三个值的数组，每个值分别指定绕各轴的旋转，例如 `[90, 45, -22.5]`。
    - 一个包含四个值的数组，直接指定一个四元数，例如 `[0.38268346, 0, 0, 0.9238795]`（= 绕 X 轴旋转 45 度）。
- `scale`：相对于已平移原点的缩放。指定为三维向量（`[x, y, z]`），缺失时默认为 `[1, 1, 1]`。
- `post_rotation` 或 `right_rotation`：绕已平移原点的旋转，会在缩放后应用。默认为无旋转。指定方式与 `rotation` 相同。
- `origin`：用于旋转和缩放的原点。变换也会在最后一步移动到这里。可以指定为三维向量（`[x, y, z]`），也可以使用三个内置值之一：`"corner"`（= `[0, 0, 0]`）、`"center"`（= `[0.5, 0.5, 0.5]`）或 `"opposing-corner"`（= `[1, 1, 1]`，默认值）。

## 方块状态文件 {#blockstate-files}

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [Blockstate files][mcwikiblockstate]_

游戏使用方块状态文件为不同[方块状态][blockstates]分配不同模型。注册到游戏的每个方块必须恰好有一个方块状态文件。为方块状态指定方块模型有三种互斥方式：通过 variants、multipart，或 NeoForge 添加的 definition type。

在 `variants` 块内，每个方块状态都有一个元素。这是把方块状态与模型关联的主要方式，绝大多数方块都使用它。
- 键是方块状态去掉方块名后的字符串表示，例如非含水上半台阶为 `"type=top,waterlogged=false"`，没有属性的方块为 `""`。值得注意的是，未使用的属性可以省略。例如，如果 `waterlogged` 属性对所选模型没有影响，那么 `type=top,waterlogged=false` 和 `type=top,waterlogged=true` 两个对象可以合并为一个 `type=top` 对象。这也意味着空字符串对每个方块都是有效的。
- 值可以是单个模型对象，也可以是模型对象数组。如果使用模型对象数组，会从中随机选择一个模型。模型对象由以下数据组成：
    - `type`：NeoForge 添加。设置自定义方块状态模型加载器。更多信息见[方块状态模型加载器][bsmmodelloader]。
    - `model`：指向模型文件位置的路径，相对于命名空间的 `models` 文件夹，例如 `minecraft:block/cobblestone`。
    - `x` 和 `y`：模型在 x 轴/y 轴上的旋转。限制为 90 度步进。各自可选，默认为 0。
    - `uvlock`：旋转时是否锁定模型的 UV。可选，默认为 false。
    - `weight`：仅在模型对象数组中有用。为对象提供权重，用于随机选择模型对象。可选，默认为 1。

相比之下，在 `multipart` 块内，元素会根据方块状态的属性组合。这种方法主要由栅栏和墙使用，它们会根据布尔属性启用四个方向的部分。multipart 元素由两部分组成：`when` 块和 `apply` 块。

- `when` 块指定方块状态的字符串表示，或指定元素应用时必须满足的属性列表。列表可以命名为 `"OR"` 或 `"AND"`，分别对其内容执行相应逻辑运算。单个方块状态和值列表还可以用 `|` 分隔来指定多个实际值（例如 `facing=east|facing=west`）。
- `apply` 块指定要使用的模型对象或模型对象数组。它的工作方式与 `variants` 块完全相同。

最后，`neoforge:definition_type` 可以指定一个自定义模型加载器来注册方块状态文件。更多信息见[方块状态定义加载器][bsdmodelloader]。

## 客户端物品

[客户端物品][citems]由游戏用来为 `ItemStack` 的状态分配一个或多个模型。虽然模型 JSON 中有一些物品专用字段，但客户端物品会根据上下文消费模型以进行渲染，因此它们的大部分信息已经移到自己的独立[章节][citems]中。

## 着色 {#tinting}

一些方块，例如草或树叶，会根据自身位置和/或属性改变纹理颜色。[模型元素][elements]可以在面上指定着色索引，这会允许颜色处理器处理相应面。代码侧通过三个事件工作：一个用于方块着色源，一个用于基于生物群系的方块着色（与方块着色源一起使用），一个用于物品着色源。那么我们先看看方块着色源：

```java
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerBlockColorHandlers(RegisterColorHandlersEvent.BlockTintSources event) {
    // 参数为方块状态、方块所在 level、方块位置和着色索引。
    // level 和位置可以为 null。
    event.register(
        // 要应用到方块的着色源列表。模型中定义的 'tintindex'
        // 会索引到该列表。
        List.of(
            // 对应 'tintindex: 0'。
            // 接收方块状态。
            state -> {
                // 替换为你自己的计算。原版参考见 BlockColors 类。
                // 颜色采用 ARGB 格式。
                return 0xFFFFFFFF;
            },
            // 对应 'tintindex: 1'，
            new BlockTintSource() {

                @Override
                public int color(BlockState state) {
                    // 要应用的默认着色。
                    return 0xFFFFFFFF;
                }

                @Override
                public int colorInWorld(BlockState state, BlockAndTintGetter level, BlockPos pos) {
                    // 方块在世界中时要应用的着色。
                    // 若未重写，则默认为 `color`。
                    return 0xFFFFFFFF;
                }

                @Override
                public int colorAsTerrainParticle(BlockState state, BlockAndTintGetter level, BlockPos pos) {
                    // 生成 `TerrainParticle` 时要应用的着色。
                    // 若未重写，则默认为 `colorInWorld`。
                    return 0xFFFFFFFF;
                }
            }
        ),
        // 要应用着色的方块 varargs
        EXAMPLE_BLOCK.get(), ...
    );
}
```

下面是颜色解析器的示例：

```java
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerColorResolvers(RegisterColorHandlersEvent.ColorResolvers event) {
    // 参数为当前生物群系、方块 X 位置和方块 Z 位置。
    event.register((biome, x, z) -> {
        // 替换为你自己的计算。原版参考见 BiomeColors 类。
        // 颜色采用 ARGB 格式。
        return 0xFFFFFFFF;
    });
}
```

物品着色请参阅[客户端物品文章中的相关章节][itemtints]。

## 注册独立模型

未以某种方式关联到方块或物品、但仍在其他上下文中需要的模型（例如[方块实体渲染器][ber]），可以通过 `ModelEvent.RegisterStandalone` 注册：

```java
// 只要可以从 ResolvedModel 和 ModelBaker 获取，就可以是任意类型
// 泛型类型应为 UnbakedStandaloneModel<T> 的泛型类型
public static final StandaloneModelKey<QuadCollection> EXAMPLE_KEY = new StandaloneModelKey<>(
    new ModelDebugName() {
        @Override
        public String debugName() {
            // 独立模型的名称
            // 可以是任何字符串，但应包含 mod id
            return "examplemod: Example Model";
        }
    }
);



@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerAdditional(ModelEvent.RegisterStandalone event) {
    event.register(
        // 要获取的模型
        EXAMPLE_KEY,
        // 我们关心的 UnbakedStandaloneModel<T>，这里返回 QuadCollection
        // 为了简洁，可以使用 SimpleUnbakedStandaloneModel<T> 的静态方法
        SimpleUnbakedStandaloneModel.quadCollection(
            // 模型 id，相对于 `assets/<namespace>/models/<path>.json`
            Identifier.fromNamespaceAndPath("examplemod", "block/example_unused_model")
        )
    );
}
```

[ao]: https://en.wikipedia.org/wiki/Ambient_occlusion
[ber]: ../../../blockentities/ber.md
[blockstates]: ../../../blocks/states.md
[bsfile]: #blockstate-files
[bsdmodelloader]: modelloaders.md#block-state-definition-loaders
[bsmmodelloader]: modelloaders.md#block-state-model-loaders
[custommodelloader]: modelloaders.md#model-loaders
[elements]: #elements
[event]: ../../../concepts/events.md
[extrafacedata]: #extra-face-data
[citems]: pathname:///docs/resources/client/models/items
[itemmodels]: pathname:///docs/resources/client/models/items#a-basic-model
[itemtints]: pathname:///docs/resources/client/models/items#tinting
[mcwiki]: https://minecraft.wiki
[mcwikiblockstate]: https://minecraft.wiki/w/Tutorials/Models#Block_states
[mcwikimodel]: https://minecraft.wiki/w/Model
[mipmapping]: https://en.wikipedia.org/wiki/Mipmap
[modbus]: ../../../concepts/events.md#event-buses
[perspectives]: pathname:///docs/resources/client/models/modelsystem#perspectives
[rendertype]: #render-types
[roottransforms]: #root-transforms
[rl]: pathname:///docs/misc/identifier
[textures]: ../textures.md
[tinting]: #tinting
