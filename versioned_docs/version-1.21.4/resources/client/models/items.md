import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 客户端物品

客户端物品是在代码中表示 `ItemStack` 应如何提交给游戏进行渲染的对象，它会指定在给定状态下使用哪些模型。客户端物品位于 [`assets` 文件夹][assets]内的 `items` 子目录中，位置由 `DataComponents#ITEM_MODEL` 中的相对位置指定。默认情况下，这就是对象的注册名（例如，`minecraft:apple` 默认位于 `assets/minecraft/items/apple.json`）。

客户端物品存储在 `ModelManager` 中，可通过 `Minecraft.getInstance().modelManager` 访问。然后，你可以调用 `ModelManager#getItemModel` 或 `getItemProperties`，通过其 [`Identifier`][rl] 获取客户端物品信息。

:::warning
不要把它们与游戏中实际[被烘焙并实际渲染的模型][models]混淆。
:::

## 概览

客户端物品的 JSON 可以分为两部分：由 `model` 定义的模型，以及由 `properties` 定义的属性。`model` 负责定义在给定上下文中提交 `ItemStack` 进行渲染时要使用哪些模型 JSON。另一方面，`properties` 负责渲染器使用的设置。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    // 定义要提交给渲染器的模型
    "model": {
        "type": "minecraft:model",
        // 指向相对于 'models' 目录的模型 JSON
        // 位于 'assets/examplemod/models/item/example_item.json'
        "model": "examplemod:item/example_item"
    },
    // 定义渲染过程中使用的一些设置
    "properties": {
        // 为 false 时，禁用物品切换时向上抬到正常位置的动画
        "hand_animation_on_swap": false,
        // 为 true 时，允许模型在 GUI 中渲染到其定义的槽位边界
        // （定义于 GuiItemRenderState#bounds）之外，
        // 而不是被裁剪
        "oversized_in_gui": false,
        // 对切换时手的高度应用的标量
        "swap_animation_scale": 1.0
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.register(
        EXAMPLE_ITEM.get(),
        // 定义要提交给渲染器的模型
        new CuboidItemModelWrapper.Unbaked(
            // 指向相对于 'models' 目录的模型 JSON
            // 位于 'assets/examplemod/models/item/example_item.json'
            ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
            Optional.empty(),
            Collections.emptyList()
        ),
        // 定义渲染过程中使用的一些设置
        new ClientItem.Properties(
            // 为 false 时，禁用物品切换时向上抬到正常位置的动画
            false,
            // 为 true 时，允许模型在 GUI 中渲染到其定义的槽位边界
            // （定义于 GuiItemRenderState#bounds）之外，
            // 而不是被裁剪
            false,
            // 对切换时手的高度应用的标量
            1.0F
        )
    );
}
```

</TabItem>
</Tabs>

关于物品模型如何提交给渲染器的更多信息可在[下文][itemmodel]找到。

## 基础模型 {#a-basic-model}

`model` 内的 `type` 字段决定如何选择要为物品提交渲染的模型。最简单的类型由 `minecraft:model`（或 `CuboidItemModelWrapper`）处理，它在功能上定义了要提交渲染的模型 JSON，位置相对于 `models` 目录（例如 `assets/<namespace>/models/<path>.json`）。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:model",
        // 指向相对于 'models' 目录的模型 JSON
        // 位于 'assets/examplemod/models/item/example_item.json'
        "model": "examplemod:item/example_item"
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new CuboidItemModelWrapper.Unbaked(
            // 指向相对于 'models' 目录的模型 JSON
            // 位于 'assets/examplemod/models/item/example_item.json'
            ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
            Optional.empty(),
            Collections.emptyList()
        )
    );
}
```

</TabItem>
</Tabs>

### 局部变换

大多数客户端物品模型都可以为物品模型指定一个 `Transformation`，类似模型 JSON。这些 `Transformation` 会在关联显示上下文的模型 JSON 变换之后应用。它通过 `minecraft:model` 类型的 `transformation` 字段设置。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:model",
        // 指向 'assets/examplemod/models/item/example_item.json'
        "model": "examplemod:item/example_item",
        // 在模型 JSON 变换之后应用的变换。
        "transformation": {
            // 客户端物品的平移，指定为 `[x, y, z]`。
            "translation": [
                0.5,
                0.0,
                0.5
            ],
            // 客户端物品的初始旋转，指定为：
            // - `[x, y, z, w]`
            // - { angle, [x, y, z] rotation axis }
            "left_rotation": [
                1.0,
                0.0,
                0.0,
                0.0
            ],
            // 客户端物品的缩放，指定为 `[x, y, z]`。
            "scale": [
                1.0,
                1.0,
                1.0
            ],
            // 客户端物品在缩放后的旋转，指定为：
            // - `[x, y, z, w]`
            // - { angle, [x, y, z] rotation axis }
            "right_rotation": {
                "angle": 0,
                "axis": [
                    0.0,
                    0.0,
                    0.0
                ]
            }
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new CuboidItemModelWrapper.Unbaked(
            // 指向 'assets/examplemod/models/item/example_item.json'
            ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
            // 在模型 JSON 变换之后应用的变换。
            Optional.of(new Transformation(
                // 客户端物品的平移。
                new Vector3f(0.5f, 0f, 0.5f),
                // 客户端物品的初始旋转。
                new Quaternionf(1f, 0f, 0f, 0f),
                // 客户端物品的缩放。
                new Vector3f(1f, 1f, 1f),
                // 客户端物品在缩放后的旋转。
                new Quaternionf(new AxisAngle4f(0f, 0f, 0f, 0f))
            )),
            Collections.emptyList()
        )
    );
}
```

</TabItem>
</Tabs>

### 着色 {#tinting}

与大多数模型一样，客户端物品可以根据堆叠属性改变指定纹理的颜色。因此，`minecraft:model` 类型拥有 `tints` 字段，用来定义要应用的不透明颜色。这些称为 `ItemTintSource`，定义于 `ItemTintSources`。它们也拥有一个 `type` 字段，用来定义要使用哪个来源。它们应用到的 `tintindex` 由它们在列表中的索引指定。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:model",
        // 指向 'assets/examplemod/models/item/example_item.json'
        "model": "examplemod:item/example_item",
        // 要应用的着色列表
        "tints": [
            {
                // 当 tintindex: 0 时
                "type": "minecraft:constant",
                // 0x00FF00（或纯绿色）
                "value": 65280
            },
            {
                // 当 tintindex: 1 时
                "type": "minecraft:dye",
                // 0x0000FF（或纯蓝色）
                // 仅在未设置 `DataComponents#DYED_COLOR` 时调用
                "default": 255
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new CuboidItemModelWrapper.Unbaked(
            // 指向 'assets/examplemod/models/item/example_item.json'
            ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
            Optional.empty(),
            // 要应用的着色列表
            List.of(
                // 当 tintindex: 0 时
                new Constant(
                    // 纯绿色
                    0x00FF00
                ),
                // 当 tintindex: 1 时
                new Dye(
                    // 纯蓝色
                    // 仅在未设置 `DataComponents#DYED_COLOR` 时调用
                    0x0000FF
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

创建你自己的 `ItemTintSource` 与其他基于 codec 的注册表对象类似。创建一个实现 `ItemTintSource` 的类，创建用于编码和解码对象的 `MapCodec`，然后在 [mod 事件总线][modbus]上通过 `RegisterColorHandlersEvent.ItemTintSources` 将 codec 注册到其注册表。`ItemTintSource` 只包含一个方法 `calculate`，它接收当前 `ItemStack`、堆叠所在的 level、持有该堆叠的实体，并返回 ARGB 格式的不透明颜色，其中高 8 位为 0xFF。

```java
public record DamageBar(int defaultColor) implements ItemTintSource {

    // 要注册的 map codec
    public static final MapCodec<DamageBar> MAP_CODEC = ExtraCodecs.RGB_COLOR_CODEC.fieldOf("default")
        .xmap(DamageBar::new, DamageBar::defaultColor);

    public DamageBar(int defaultColor) {
        // 确保传入颜色是不透明的
        this.defaultColor = ARGB.opaque(defaultColor);
    }

    @Override
    public int calculate(ItemStack stack, @Nullable ClientLevel level, @Nullable LivingEntity entity) {
        return stack.isDamaged() ? ARGB.opaque(stack.getBarColor()) : defaultColor;
    }

    @Override
    public MapCodec<DamageBar> type() {
        return MAP_CODEC;
    }
}

// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerItemTintSources(RegisterColorHandlersEvent.ItemTintSources event) {
    event.register(
        // 作为 type 引用的名称
        Identifier.fromNamespaceAndPath("examplemod", "damage_bar"),
        // map codec
        DamageBar.MAP_CODEC
    )
}
```

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:model",
        // 指向 'assets/examplemod/models/item/example_item.json'
        "model": "examplemod:item/example_item",
        // 要应用的着色列表
        "tints": [
            {
                // 当 tintindex: 0 时
                "type": "examplemod:damage_bar",
                // 0x00FF00（或纯绿色）
                "default": 65280
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new CuboidItemModelWrapper.Unbaked(
            // 指向 'assets/examplemod/models/item/example_item.json'
            ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
            Optional.empty(),
            // 要应用的着色列表
            List.of(
                // 当 tintindex: 0 时
                new DamageBar(
                    // 纯绿色
                    0x00FF00
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

## 复合模型 {#composite-models}

有时，你可能想为单个物品注册多个模型。虽然这可以直接用[复合模型加载器][composite]完成，但对于物品模型来说，有一个自定义的 `minecraft:composite` 类型，它接收要提交渲染的模型列表。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:composite",

        // 要提交给渲染器的模型
        // 会按列表中的出现顺序绘制
        "models": [
            {
                "type": "minecraft:model",
                // 指向 'assets/examplemod/models/item/example_item_1.json'
                "model": "examplemod:item/example_item_1"
            },
            {
                "type": "minecraft:model",
                // 指向 'assets/examplemod/models/item/example_item_2.json'
                "model": "examplemod:item/example_item_2"
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new CompositeModel.Unbaked(
            // 要提交给渲染器的模型
            // 会按列表中的出现顺序绘制
            List.of(
                new CuboidItemModelWrapper.Unbaked(
                    // 指向 'assets/examplemod/models/item/example_item_1.json'
                    Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                    Optional.empty(),
                    Collections.emptyList()
                ),
                new CuboidItemModelWrapper.Unbaked(
                    // 指向 'assets/examplemod/models/item/example_item_2.json'
                    Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                    Optional.empty(),
                    Collections.emptyList()
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

## 属性模型

一些物品会根据堆叠中存储的数据改变状态（例如拉弓、鞘翅损坏、时钟在给定维度中等）。为了让模型能基于状态变化，物品模型可以指定一个要跟踪的属性，并根据该条件选择模型。属性模型有三种不同类型：range dispatch、select 和 conditional。它们分别表现为某个 float 的表达式、switch case，以及 boolean。

### 范围分派模型 {#range-dispatch-models}

范围分派模型会让 type 定义某个 `RangeSelectItemModelProperty`，以获取用于切换模型的 float。每个条目随后都有一个阈值，只有该 float 大于该阈值时才会提交对应模型进行渲染。所选模型是阈值最接近但不超过属性值的模型（例如，如果属性值为 `4`，阈值为 `3` 和 `5`，则会绘制与 `3` 关联的模型；如果值为 `6`，则会绘制与 `5` 关联的模型）。可用的 `RangeSelectItemModelProperty` 可在 `RangeSelectItemModelProperties` 中找到。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:range_dispatch",

        // 要使用的 `RangeSelectItemModelProperty`
        "property": "minecraft:count",
        // 乘到计算属性值上的标量
        // 如果 count 为 0.3 且 scale 为 0.2，那么检查的阈值为 0.3*0.2=0.06
        "scale": 1,
        "fallback": {
            // 没有阈值匹配时要使用的后备模型
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            // 指向 'assets/examplemod/models/item/example_item.json'
            "model": "examplemod:item/example_item"
        },

        // 由 `Count` 定义的属性
        // 为 true 时，使用其最大堆叠大小归一化 count
        "normalize": true,

        // 带阈值信息的条目
        "entries": [
            {
                // 当 count 为当前最大堆叠大小的三分之一时
                "threshold": 0.33,
                "model": {
                    // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_1.json'
                    "model": "examplemod:item/example_item_1"
                }
            },
            {
                // 当 count 为当前最大堆叠大小的三分之二时
                "threshold": 0.66,
                "model": {
                    // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_2.json'
                    "model": "examplemod:item/example_item_2"
                }
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new RangeSelectItemModel.Unbaked(
            new Count(
                // 为 true 时，使用其最大堆叠大小归一化 count
                true
            ),
            // 乘到计算属性值上的标量
            // 如果 count 为 0.3 且 scale 为 0.2，那么检查的阈值为 0.3*0.2=0.06
            1,
            // 带阈值信息的条目
            List.of(
                new RangeSelectItemModel.Entry(
                    // 当 count 为当前最大堆叠大小的三分之一时
                    0.33,
                    // 可以是任意未烘焙模型类型
                    new CuboidItemModelWrapper.Unbaked(
                        // 指向 'assets/examplemod/models/item/example_item_1.json'
                        Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                        Optional.empty(),
                        Collections.emptyList()
                    )
                ),
                new RangeSelectItemModel.Entry(
                    // 当 count 为当前最大堆叠大小的三分之二时
                    0.66,
                    // 可以是任意未烘焙模型类型
                    new CuboidItemModelWrapper.Unbaked(
                        // 指向 'assets/examplemod/models/item/example_item_2.json'
                        Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                        Optional.empty(),
                        Collections.emptyList()
                    )
                )
            ),
            // 没有阈值匹配时要使用的后备模型
            Optional.of(
                new CuboidItemModelWrapper.Unbaked(
                    // 指向 'assets/examplemod/models/item/example_item.json'
                    ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
                    Optional.empty(),
                    Collections.emptyList()
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

创建你自己的 `RangeSelectItemModelProperty` 与其他基于 codec 的注册表对象类似。创建一个实现 `RangeSelectItemModelProperty` 的类，创建用于编码和解码对象的 `MapCodec`，然后在 [mod 事件总线][modbus]上通过 `RegisterRangeSelectItemModelPropertyEvent` 将 codec 注册到其注册表。`RangeSelectItemModelProperty` 只包含一个方法 `get`，它接收当前 `ItemStack`、堆叠所在的 level、持有该堆叠的实体，以及某个 seed 值，并返回任意 float，供 range dispatch 模型解释。

```java
public record AppliedEnchantments() implements RangeSelectItemModelProperty {

    public static final MapCodec<AppliedEnchantments> MAP_CODEC = MapCodec.unit(new AppliedEnchantments());

    @Override
    public float get(ItemStack stack, @Nullable ClientLevel level, @Nullable ItemOwner owner, int seed) {
        return (float) stack.getTagEnchantments().size();
    }

    @Override
    public MapCodec<AppliedEnchantments> type() {
        return MAP_CODEC;
    }
}

// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerRangeProperties(RegisterRangeSelectItemModelPropertyEvent event) {
    event.register(
        // 作为 type 引用的名称
        Identifier.fromNamespaceAndPath("examplemod", "applied_enchantments"),
        // map codec
        AppliedEnchantments.MAP_CODEC
    )
}
```

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:range_dispatch",

        // 要使用的 `RangeSelectItemModelProperty`
        "property": "examplemod:applied_enchantments",
        // 乘到计算属性值上的标量
        // 如果 count 为 0.3 且 scale 为 0.2，那么检查的阈值为 0.3*0.2=0.06
        "scale": 0.5,
        "fallback": {
            // 没有阈值匹配时要使用的后备模型
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            // 指向 'assets/examplemod/models/item/example_item.json'
            "model": "examplemod:item/example_item"
        },

        // 带阈值信息的条目
        "entries": [
            {
                // 当至少存在一个附魔时
                // 因为 1 * scale 0.5 = 0.5
                "threshold": 0.5,
                "model": {
                    // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_1.json'
                    "model": "examplemod:item/example_item_1"
                }
            },
            {
                // 当至少存在两个附魔时
                // 因为 2 * scale 0.5 = 1
                "threshold": 1,
                "model": {
                    // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_2.json'
                    "model": "examplemod:item/example_item_2"
                }
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new RangeSelectItemModel.Unbaked(
            new AppliedEnchantments(),
            // 乘到计算属性值上的标量
            // 如果 count 为 0.3 且 scale 为 0.2，那么检查的阈值为 0.3*0.2=0.06
            0.5,
            // 带阈值信息的条目
            List.of(
                new RangeSelectItemModel.Entry(
                    // 当至少存在一个附魔时
                    0.5,
                    // 可以是任意未烘焙模型类型
                    new CuboidItemModelWrapper.Unbaked(
                        // 指向 'assets/examplemod/models/item/example_item_1.json'
                        Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                        Optional.empty(),
                        Collections.emptyList()
                    )
                ),
                new RangeSelectItemModel.Entry(
                    // 当至少存在两个附魔时
                    1,
                    // 可以是任意未烘焙模型类型
                    new CuboidItemModelWrapper.Unbaked(
                        // 指向 'assets/examplemod/models/item/example_item_2.json'
                        Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                        Optional.empty(),
                        Collections.emptyList()
                    )
                )
            ),
            // 没有阈值匹配时要使用的后备模型
            Optional.of(
                new CuboidItemModelWrapper.Unbaked(
                    // 指向 'assets/examplemod/models/item/example_item.json'
                    ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
                    Optional.empty(),
                    Collections.emptyList()
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

### 选择模型 {#select-models}

选择模型类似范围分派模型，但它们会基于由 `SelectItemModelProperty` 定义的某个值进行 switch，就像枚举的 switch 语句。被选择的模型是其属性值与 switch case 中的值完全匹配的模型。可用的 `SelectItemModelProperty` 可在 `SelectItemModelProperties` 中找到。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:select",

        // 要使用的 `SelectItemModelProperty`
        "property": "minecraft:display_context",
        "fallback": {
            // 没有 case 匹配时要使用的后备模型
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            "model": "examplemod:item/example_item"
        },

        // 基于 Selectable Property 的 switch case
        "cases": [
            {
                // 当显示上下文为 `ItemDisplayContext#GUI` 时
                "when": "gui",
                "model": {
                    // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_1.json'
                    "model": "examplemod:item/example_item_1"
                }
            },
            {
                // 当显示上下文为 `ItemDisplayContext#FIRST_PERSON_RIGHT_HAND` 时
                "when": "firstperson_righthand",
                "model": {
                     // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_2.json'
                    "model": "examplemod:item/example_item_2"
                }
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new SelectItemModel.Unbaked(
            new SelectItemModel.UnbakedSwitch(
                // 要使用的 `SelectItemModelProperty`
                new DisplayContext(),
                // 基于 selectable property 的 switch case
                List.of(
                    new SelectItemModel.SwitchCase(
                        // 此模型要匹配的 case 列表
                        List.of(ItemDisplayContext.GUI),
                        // 可以是任意未烘焙模型类型
                        new CuboidItemModelWrapper.Unbaked(
                            // 指向 'assets/examplemod/models/item/example_item_1.json'
                            Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                            Optional.empty(),
                            Collections.emptyList()
                        )
                    ),
                    new SelectItemModel.SwitchCase(
                        // 此模型要匹配的 case 列表
                        List.of(ItemDisplayContext.FIRST_PERSON_RIGHT_HAND),
                        // 可以是任意未烘焙模型类型
                        new CuboidItemModelWrapper.Unbaked(
                            // 指向 'assets/examplemod/models/item/example_item_2.json'
                            Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                            Optional.empty(),
                            Collections.emptyList()
                        )
                    )
                )
            ),
            // 没有 case 匹配时要使用的后备模型
            Optional.of(
                new CuboidItemModelWrapper.Unbaked(
                    // 指向 'assets/examplemod/models/item/example_item.json'
                    ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
                    Optional.empty(),
                    Collections.emptyList()
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

创建你自己的 `SelectItemModelProperty` 类似于创建基于 codec 的注册表对象。创建一个实现 `SelectItemModelProperty<T>` 的类，创建用于序列化和反序列化属性值的 `Codec`，创建用于编码和解码对象的 `MapCodec`，然后在 [mod 事件总线][modbus]上通过 `RegisterSelectItemModelPropertyEvent` 将 codec 注册到其注册表。`SelectItemModelProperty` 有一个泛型 `T`，表示要 switch 的值。它只包含一个方法 `get`，该方法接收当前 `ItemStack`、堆叠所在的 level、持有该堆叠的实体、某个 seed 值，以及物品的显示上下文，并返回任意 `T`，供 select 模型解释。

```java
// select property 类
public record StackRarity() implements SelectItemModelProperty<Rarity> {

    // 要注册的对象，其中包含相关 codec
    public static final SelectItemModelProperty.Type<StackRarity, Rarity> TYPE = SelectItemModelProperty.Type.create(
        // 此 property 的 map codec
        MapCodec.unit(new StackRarity()),
        // 被选择对象的 codec
        // 用于序列化 case 条目（"when": <property value>）
        Rarity.CODEC
    );

    @Nullable
    @Override
    public Rarity get(ItemStack stack, @Nullable ClientLevel level, @Nullable LivingEntity entity, int seed, ItemDisplayContext displayContext) {
        // 为 null 时，使用后备模型
        return stack.get(DataComponents.RARITY);
    }

    @Override
    public SelectItemModelProperty.Type<StackRarity, Rarity> type() {
        return TYPE;
    }
}

// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerSelectProperties(RegisterSelectItemModelPropertyEvent event) {
    event.register(
        // 作为 type 引用的名称
        Identifier.fromNamespaceAndPath("examplemod", "rarity"),
        // 属性类型
        StackRarity.TYPE
    )
}
```

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:select",

        // 要使用的 `SelectItemModelProperty`
        "property": "examplemod:rarity",
        "fallback": {
            // 没有 case 匹配时要使用的后备模型
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            "model": "examplemod:item/example_item"
        },

        // 基于 Selectable Property 的 switch case
        "cases": [
            {
                // 当稀有度为 `Rarity#UNCOMMON` 时
                "when": "uncommon",
                "model": {
                    // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_1.json'
                    "model": "examplemod:item/example_item_1"
                }
            },
            {
                // 当稀有度为 `Rarity#RARE` 时
                "when": "rare",
                "model": {
                     // 可以是任意未烘焙模型类型
                    "type": "minecraft:model",
                    // 指向 'assets/examplemod/models/item/example_item_2.json'
                    "model": "examplemod:item/example_item_2"
                }
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new SelectItemModel.Unbaked(
            new SelectItemModel.UnbakedSwitch(
                // 要使用的 `SelectItemModelProperty`
                new StackRarity(),
                // 基于 selectable property 的 switch case
                List.of(
                    new SelectItemModel.SwitchCase(
                        // 此模型要匹配的 case 列表
                        List.of(Rarity.UNCOMMON),
                        // 可以是任意未烘焙模型类型
                        new CuboidItemModelWrapper.Unbaked(
                            // 指向 'assets/examplemod/models/item/example_item_1.json'
                            Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                            Optional.empty(),
                            Collections.emptyList()
                        )
                    ),
                    new SelectItemModel.SwitchCase(
                        // 此模型要匹配的 case 列表
                        List.of(Rarity.RARE),
                        // 可以是任意未烘焙模型类型
                        new CuboidItemModelWrapper.Unbaked(
                            // 指向 'assets/examplemod/models/item/example_item_2.json'
                            Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                            Optional.empty(),
                            Collections.emptyList()
                        )
                    )
                )
            ),
            // 没有 case 匹配时要使用的后备模型
            Optional.of(
                new CuboidItemModelWrapper.Unbaked(
                    // 指向 'assets/examplemod/models/item/example_item.json'
                    ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
                    Optional.empty(),
                    Collections.emptyList()
                )
            )
        )
    );
}
```

</TabItem>
</Tabs>

### 条件模型 {#conditional-models}

条件模型是这三者中最简单的。该类型定义某个 `ConditionalItemModelProperty`，以获取用于切换模型的 boolean。所选模型基于返回的 boolean 是 true 还是 false。可用的 `ConditionalItemModelProperty` 可在 `ConditionalItemModelProperties` 中找到。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:condition",

        // 要使用的 `ConditionalItemModelProperty`
        "property": "minecraft:damaged",

        // boolean 结果对应什么
        "on_true": {
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            // 指向 'assets/examplemod/models/item/example_item_1.json'
            "model": "examplemod:item/example_item_1"
            
        },
        "on_false": {
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            // 指向 'assets/examplemod/models/item/example_item_2.json'
            "model": "examplemod:item/example_item_2"
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new ConditionalItemModel.Unbaked(
            // 要检查的 property
            new Damaged(),
            // boolean 为 true 时
            new CuboidItemModelWrapper.Unbaked(
                // 指向 'assets/examplemod/models/item/example_item_1.json'
                Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                Optional.empty(),
                Collections.emptyList()
            ),
            // boolean 为 false 时
            new CuboidItemModelWrapper.Unbaked(
                // 指向 'assets/examplemod/models/item/example_item_2.json'
                Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                Optional.empty(),
                Collections.emptyList()
            )
        )
    );
}
```

</TabItem>
</Tabs>

创建你自己的 `ConditionalItemModelProperty` 与其他基于 codec 的注册表对象类似。创建一个实现 `ConditionalItemModelProperty` 的类，创建用于编码和解码对象的 `MapCodec`，然后在 [mod 事件总线][modbus]上通过 `RegisterConditionalItemModelPropertyEvent` 将 codec 注册到其注册表。`RangeSelectItemModelProperty` 只包含一个方法 `get`，它接收当前 `ItemStack`、堆叠所在的 level、持有该堆叠的实体、某个 seed 值，以及物品的显示上下文，并返回任意 boolean，供 conditional 模型（`on_true` 或 `on_false`）解释。

```java
public record BarVisible() implements ConditionalItemModelProperty {

    public static final MapCodec<BarVisible> MAP_CODEC =  MapCodec.unit(new BarVisible());

    @Override
    public boolean get(ItemStack stack, @Nullable ClientLevel level, @Nullable LivingEntity entity, int seed, ItemDisplayContext context) {
        return stack.isBarVisible();
    }

    @Override
    public MapCodec<BarVisible> type() {
        return MAP_CODEC;
    }
}

// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerConditionalProperties(RegisterConditionalItemModelPropertyEvent event) {
    event.register(
        // 作为 type 引用的名称
        Identifier.fromNamespaceAndPath("examplemod", "bar_visible"),
        // map codec
        BarVisible.MAP_CODEC
    )
}
```

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:condition",

        // 要使用的 `ConditionalItemModelProperty`
        "property": "examplemod:bar_visible",

        // boolean 结果对应什么
        "on_true": {
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            // 指向 'assets/examplemod/models/item/example_item_1.json'
            "model": "examplemod:item/example_item_1"
            
        },
        "on_false": {
            // 可以是任意未烘焙模型类型
            "type": "minecraft:model",
            // 指向 'assets/examplemod/models/item/example_item_2.json'
            "model": "examplemod:item/example_item_2"
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new ConditionalItemModel.Unbaked(
            // 要检查的 property
            new BarVisible(),
            // boolean 为 true 时
            new CuboidItemModelWrapper.Unbaked(
                // 指向 'assets/examplemod/models/item/example_item_1.json'
                Identifier.fromNamespaceAndPath("examplemod", "item/example_item_1"),
                Optional.empty(),
                Collections.emptyList()
            ),
            // boolean 为 false 时
            new CuboidItemModelWrapper.Unbaked(
                // 指向 'assets/examplemod/models/item/example_item_2.json'
                Identifier.fromNamespaceAndPath("examplemod", "item/example_item_2"),
                Optional.empty(),
                Collections.emptyList()
            )
        )
    );
}
```

</TabItem>
</Tabs>

## 特殊模型 {#special-models}

并非所有模型都能使用基础模型 JSON 表示。有些模型可以具有动态组件，或使用为 [`BlockEntityRenderer`][ber] 创建的现有 `Model`。在这些情况下，有一种特殊模型类型，允许用户指定要提交给渲染器的[特性][features]。这些称为 `SpecialModelRenderer`，定义于 `SpecialModelRenderers` 中。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:special",

        // 要从中读取粒子纹理和显示变换的父模型
        // 指向 'assets/minecraft/models/item/template_skull.json'
        "base": "minecraft:item/template_skull",
        "model": {
            // 要使用的特殊模型渲染器
            "type": "minecraft:head",

            // 由 `SkullSpecialRenderer.Unbaked` 定义的属性
            // skull 方块类型
            "kind": "wither_skeleton",
            // 渲染头部时使用的纹理
            // 指向 'assets/examplemod/textures/entity/heads/skeleton_override.png'
            "texture": "examplemod:heads/skeleton_override",
            // 用于驱动头部模型动画的 float
            "animation": 0.5
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new SpecialModelWrapper.Unbaked(
            // 要从中读取粒子纹理和显示变换的父模型
            // 指向 'assets/minecraft/models/item/template_skull.json'
            Identifier.fromNamespaceAndPath("minecraft", "item/template_skull"),
            // 要使用的特殊模型渲染器
            new SkullSpecialRenderer.Unbaked(
                // skull 方块类型
                SkullBlock.Types.WITHER_SKELETON,
                // 渲染头部时使用的纹理
                // 指向 'assets/examplemod/textures/entity/heads/skeleton_override.png'
                Optional.of(
                    Identifier.fromNamespaceAndPath("examplemod", "heads/skeleton_override")
                ),
                // 用于驱动头部模型动画的 float
                0.5f
            )
        )
    );
}
```

</TabItem>
</Tabs>

创建你自己的 `SpecialModelRenderer` 可分为三部分：用于提交渲染物品所需[特性][features]的 `SpecialModelRenderer` 实例、用于读写 JSON 的 `SpecialModelRenderer.Unbaked` 实例，以及让渲染器作为物品使用、必要时也作为方块使用的注册。

首先是 `SpecialModelRenderer`。它的工作方式类似任何其他渲染器类（例如方块实体渲染器、实体渲染器）。它应接收提交过程中使用的静态数据（例如 `Model` 子类、纹理的 `SpriteId` 等）。需要注意两个方法。首先是 `extractArgument`。它用于限制 `submit` 方法可用的数据量，只从 `ItemStack` 中提供必要内容。

:::note
如果你不知道可能需要什么数据，可以直接让它返回相关的 `ItemStack`。如果你不需要堆叠中的任何数据，则可以改用 `NoDataSpecialModelRenderer`，它会为你实现此方法。
:::

接下来是 `submit` 方法。它接收从 `extractArgument` 返回的值、pose stack、用于提交所需特性的 collector、packed light、overlay texture、堆叠是否带有 foil（例如已附魔），以及轮廓颜色。所有特性提交都应发生在此方法中。

```java
public record ExampleSpecialRenderer(SpriteGetter spriteGetter, Model.Simple model, SpriteId sprite) implements SpecialModelRenderer<Boolean> {

    @Nullable
    public Boolean extractArgument(ItemStack stack) {
        // 提取要使用的数据
        return stack.isBarVisible();
    }

    // 提交模型的特性
    @Override
    public void submit(Boolean argument, PoseStack poseStack, SubmitNodeCollector collector, int lightCoords, int overlayCoords, boolean hasFoil, int outlineColor) {
        collector.submitModel(
            this.model, Unit.INSTANCE,
            poseStack, this.sprite.renderType(barVisible ? RenderType::entityCutout : RenderType::entitySolid),
            lightCoords, overlayCoords, -1, this.spriteGetter.get(this.sprite), outlineColor, null
        );
    }
}
```

接下来是 `SpecialModelRenderer.Unbaked` 实例。它应包含可从文件读取的数据，用来决定传给特殊渲染器什么内容。它也包含两个方法：`bake`，用于构造特殊渲染器实例；以及 `type`，用于定义编码/解码到文件所使用的 `MapCodec`。

```java
public record ExampleSpecialRenderer(SpriteGetter spriteGetter, Model.Simple model, SpriteId sprite) implements SpecialModelRenderer<Boolean> {

    // ...

    public record Unbaked(Identifier texture) implements SpecialModelRenderer.Unbaked {

        public static final MapCodec<ExampleSpecialRenderer.Unbaked> MAP_CODEC = Identifier.CODEC.fieldOf("texture")
            .xmap(ExampleSpecialRenderer.Unbaked::new, ExampleSpecialRenderer.Unbaked::texture);

        @Override
        public MapCodec<ExampleSpecialRenderer.Unbaked> type() {
            return MAP_CODEC;
        }

        @Override
        public SpecialModelRenderer<?> bake(SpecialModelRenderer.BakingContext ctx) {
            // 将资源位置解析为绝对路径
            Identifier textureLoc = this.texture.withPath(path -> "textures/entity/" + path + ".png");

            // 获取要渲染的模型和 sprite
            return new ExampleSpecialRenderer(ctx.sprites(), ...);
        }
    }
}
```

最后，我们把对象注册到必要位置。对于客户端物品，这通过 [mod 事件总线][modbus]上的 `RegisterSpecialModelRendererEvent` 完成。如果特殊渲染器也应作为 `BlockEntityRenderer` 的一部分使用，例如在某些类似物品的上下文中渲染（例如末影人持有方块），则应通过 [mod 事件总线][modbus]上的 `RegisterBlockModelsEvent` 为方块注册一个 `Unbaked` 版本。

```java
// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerSpecialRenderers(RegisterSpecialModelRendererEvent event) {
    event.register(
        // 作为 type 引用的名称
        Identifier.fromNamespaceAndPath("examplemod", "example_special"),
        // map codec
        ExampleSpecialRenderer.Unbaked.MAP_CODEC
    );
}

// 用于在类似物品的上下文中渲染方块
// 假设存在某个 DeferredBlock<ExampleBlock> EXAMPLE_BLOCK
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerSpecialBlockRenderers(RegisterBlockModelsEvent event) {
    event.register(
        // 要使用的 unbaked 实例
        new SpecialBlockModelWrapper.Unbaked(
            new ExampleSpecialRenderer.Unbaked(Identifier.fromNamespaceAndPath("examplemod", "entity/example_special")),
            Optional.empty()
        ),
        // 要为其渲染的方块
        EXAMPLE_BLOCK.get()
    );
}
```

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "minecraft:special",

        // 要从中读取粒子纹理和显示变换的父模型
        // 指向 'assets/minecraft/models/item/template_skull.json'
        "base": "minecraft:item/template_skull",
        "model": {
            // 要使用的特殊模型渲染器
            "type": "examplemod:example_special",

            // 由 `ExampleSpecialRenderer.Unbaked` 定义的属性
            // 要使用的纹理
            // 指向 'assets/examplemod/textures/entity/example/example_texture.png'
            "texture": "examplemod:example/example_texture"
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new SpecialModelWrapper.Unbaked(
            // 要从中读取粒子纹理和显示变换的父模型
            // 指向 'assets/minecraft/models/item/template_skull.json'
            Identifier.fromNamespaceAndPath("minecraft", "item/template_skull"),
            // 要使用的特殊模型渲染器
            new ExampleSpecialRenderer.Unbaked(
                // 要使用的纹理
                // 指向 'assets/examplemod/textures/entity/example/example_texture.png'
                Identifier.fromNamespaceAndPath("examplemod", "example/example_texture")
            )
        )
    );
}
```

</TabItem>
</Tabs>

## 动态流体容器

NeoForge 添加了一个物品模型，用于构造动态流体容器，它能在运行时重新给自身贴图，以匹配所包含的流体。

:::note
若要让流体着色应用到流体纹理，相关物品必须附加 `Capabilities.FluidHandler.ITEM`。如果你的物品没有直接使用 `BucketItem`（也不是其子类型），则需要[为你的物品注册该 capability][capability]。
:::

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "neoforge:fluid_container",

        // 用于构造容器的纹理
        // 这些引用的是方块图集，因此它们相对于 `textures` 目录
        "textures": {
            // 设置模型粒子 sprite
            // 如果未设置，则使用第一个不为 null 的纹理：
            // - 流体静态纹理
            // - 容器基础纹理
            // - 容器 cover 纹理，如果未作为 mask 使用
            // 指向 'assets/minecraft/textures/item/bucket.png'
            "particle": "minecraft:item/bucket",
            // 设置第一层要使用的纹理，通常是流体的容器
            // 如果未设置，则不会添加该层
            // 指向 'assets/minecraft/textures/item/bucket.png'
            "base": "minecraft:item/bucket",
            // 设置要作为静态流体纹理 mask 使用的纹理
            // 显示流体的区域应为纯白色
            // 如果未设置或流体为空，则不会绘制该层
            // 指向 'assets/neoforge/textures/item/mask/bucket_fluid.png'
            "fluid": "neoforge:item/mask/bucket_fluid",
            // 设置要作为以下用途之一的纹理：
            // - 当 'cover_is_mask' 为 false 时作为 overlay 纹理
            // - 当 'cover_is_mask' 为 true 时，作为应用到基础纹理的 mask（应为纯白色才可见）
            // 如果未设置，或当 'cover_is_mask' 为 true 时未设置 base 纹理，则不会绘制该层
            // 指向 'assets/neoforge/textures/item/mask/bucket_fluid_cover.png'
            "cover": "neoforge:item/mask/bucket_fluid_cover",
        },

        // 为 true 时，对密度为负或零的流体将模型旋转 180 度
        // 默认为 false
        "flip_gas": true,
        // 为 true 时，使用 cover 纹理作为基础纹理的 mask
        // 默认为 true
        "cover_is_mask": true,
        // 为 true 时，对于光照等级大于零的流体，
        // 将流体纹理层的 lightmap 设置为最大值
        // 默认为 true
        "apply_fluid_luminosity": false
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<ExampleFluidContainerItem> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new DynamicFluidContainerModel.Unbaked(
            // 用于构造容器的纹理
            // 这些引用的是方块图集，因此它们相对于 `textures` 目录
            new DynamicFluidContainerModel.Textures(
                // 设置模型粒子 sprite
                // 如果未设置，则使用第一个不为 null 的纹理：
                // - 流体静态纹理
                // - 容器基础纹理
                // - 容器 cover 纹理，如果未作为 mask 使用
                // 指向 'assets/minecraft/textures/item/bucket.png'
                Optional.of(Identifier.withDefaultNamespace("item/bucket")),
                // 设置第一层要使用的纹理，通常是流体的容器
                // 如果未设置，则不会添加该层
                // 指向 'assets/minecraft/textures/item/bucket.png'
                Optional.of(Identifier.withDefaultNamespace("item/bucket")),
                // 设置要作为静态流体纹理 mask 使用的纹理
                // 显示流体的区域应为纯白色
                // 如果未设置或流体为空，则不会渲染该层
                // 指向 'assets/neoforge/textures/item/mask/bucket_fluid.png'
                Optional.of(Identifier.fromNamespaceAndPath("neoforge", "item/mask/bucket_fluid")),
                // 设置要作为以下用途之一的纹理：
                // - 当 'cover_is_mask' 为 false 时作为 overlay 纹理
                // - 当 'cover_is_mask' 为 true 时，作为应用到基础纹理的 mask（应为纯白色才可见）
                // 如果未设置，或当 'cover_is_mask' 为 true 时未设置 base 纹理，则不会渲染该层
                // 指向 'assets/neoforge/textures/item/mask/bucket_fluid_cover.png'
                Optional.of(Identifier.fromNamespaceAndPath("neoforge", "item/mask/bucket_fluid_cover"))
            ),
            // 为 true 时，将模型旋转 180 度
            // 默认为 false
            true,
            // 为 true 时，使用 cover 纹理作为基础纹理的 mask
            // 默认为 true
            true,
            // 为 true 时，将流体纹理层的 lightmap 设置为最大值
            // 默认为 true
            false
        )
    );
}
```

</TabItem>
</Tabs>

<a id="manually-rendering-an-item"></a>

## 手动提交物品进行渲染

如果你需要提交物品[特性][features]，例如在某个 `BlockEntityRenderer` 或 `EntityRenderer` 中，可以通过三个步骤实现。首先，相关渲染器创建一个 `ItemStackRenderState` 来保存堆叠状态。然后，`ItemModelResolver` 使用自身方法之一更新 `ItemStackRenderState`，使状态对应当前正在提交的物品。最后，通过 `ItemStackRenderState#submit` 提交物品。

`ItemStackRenderState` 会跟踪用于绘制的数据。每个“模型”都有自己的 `ItemStackRenderState.LayerRenderState`，其中包含要渲染的 `BakedQuad`，以及其渲染类型、foil 状态、着色信息、动画标记、范围，以及所使用的任何特殊渲染器。层使用 `newLayer` 方法创建，并使用 `clear` 方法清空以便渲染。如果使用预定义数量的层，则使用 `ensureCapacity` 来确保有必要数量的 `LayerRenderState` 可正确渲染。

:::note
[屏幕][screens]使用子类 `TrackingItemStackRenderState` 来保存模型标识元素，以便跨帧缓存已渲染状态。
:::

`ItemModelResolver` 负责更新 `ItemStackRenderState`。这通过以下方法之一完成：用于生物实体持有物品的 `updateForLiving`、用于其他种类实体持有物品的 `updateForNonLiving`，以及用于所有其他情况的 `updateForTopItem`。这些方法接收渲染状态、要渲染的堆叠，以及当前显示上下文。其他参数会更新关于持有手、level、物品所有者和 seed 值的信息。每个方法都会先调用 `ItemStackRenderState#clear`，然后对从 `DataComponents#ITEM_MODEL` 获取的 `ItemModel` 调用 `update`。如果你不在某个渲染器上下文中（例如 `BlockEntityRenderer`、`EntityRenderer`），始终可以通过 `Minecraft#getItemModelResolver` 获取 `ItemModelResolver`。

## 自定义物品模型定义

创建你自己的 `ItemModel` 可分为三部分：用于更新渲染状态的 `ItemModel` 实例、用于读写 JSON 的 `ItemModel.Unbaked` 实例，以及使用该 `ItemModel` 的注册。

:::warning
请确保检查你所需的物品模型无法通过上面的现有系统创建。在大多数情况下，不需要创建自定义 `ItemModel`。
:::

首先是 `ItemModel`。它负责更新 `ItemStackRenderState`，使物品能正确绘制。它应接收提交过程中使用的静态数据（例如 `BakedQuad` 列表、属性信息等）。唯一的方法是 `update`，它接收渲染状态、堆叠、模型解析器、显示上下文、level、物品所有者和某个 seed 值，用于更新 `ItemStackRenderState`。`ItemStackRenderState` 应是唯一被修改的参数，其余参数应视为只读数据。

```java
public record ExampleModelWrapper(QuadCollection quads, List<ItemTintSource> tints, ModelRenderProperties properties, Matrix4fc transformation) implements ItemModel {

    // 更新渲染状态
    @Override
    public void update(ItemStackRenderState state, ItemStack stack, ItemModelResolver resolver, ItemDisplayContext displayContext, @Nullable ClientLevel level, @Nullable ItemOwner owner, int seed) {
        // 设置模型使用的 identity
        state.appendModelIdentityElement(this);

        // 创建新层
        ItemStackRenderState.LayerRenderState layerState = state.newLayer();

        // 设置要使用的 foil
        if (stack.hasFoil()) {
            layerState.setFoilType(ItemStackRenderState.FoilType.STANDARD);
            state.appendModelIdentityElement(ItemStackRenderState.FoilType.STANDARD);
        }


        // 应用着色源
        int tintSize = this.tints.size();
        int[] tintLayers = layerState.prepareTintLayers(tintSize);

        for (int idx = 0; idx < tintSize; idx++) {
            int tintColor = this.tints.get(idx).calculate(stack, level, owner.asLivingEntity());
            tintLayers[idx] = tintColor;
            state.appendModelIdentityElement(tintColor);
        }

        // 计算模型边界
        // 用于 GUI 渲染边界（oversized 时）和物品实体上下浮动
        layerState.setExtents(CuboidItemModelWrapper.computeExtents(this.quads.getAll()));

        // 设置要为客户端物品应用的局部变换
        layerState.setLocalTransform(this.transformation);

        // 设置其他通用模型属性
        this.properties.applyToLayer(layerState, displayContext);

        // 添加要提交的 quad
        layerState.prepareQuadList().addAll(this.quads.getAll());

        // 如果带有关联材质标记，则设置为 animated
        if (this.quads.hasMaterialFlag(BakedQuad.FLAG_ANIMATED)) {
            layerState.setAnimated();
        }
    }
}
```

接下来是 `ItemModel.Unbaked` 实例。它应包含可从文件读取的数据，用来决定传给物品模型什么内容。它也包含两个方法：`bake`，用于构造 `ItemModel` 实例；以及 `type`，用于定义编码/解码到文件所使用的 `MapCodec`。

```java
public record ExampleModelWrapper(QuadCollection quads, List<ItemTintSource> tints, ModelRenderProperties properties, Matrix4fc transformation) implements ItemModel {

    // ...

     public record Unbaked(Identifier model, List<ItemTintSource> tints, Optional<Transformation> transformation) implements ItemModel.Unbaked {
        // 要注册的 map codec
        public static final MapCodec<ExampleModelWrapper.Unbaked> MAP_CODEC = RecordCodecBuilder.mapCodec(instance ->
            instance.group(
                Identifier.CODEC.fieldOf("model").forGetter(ExampleModelWrapper.Unbaked::model),
                ItemTintSources.CODEC.listOf().optionalFieldOf("tints", List.of()).forGetter(ExampleModelWrapper.Unbaked::tints)
                Transformation.EXTENDED_CODEC.optionalFieldOf("transformation").forGetter(ExampleModelWrapper.Unbaked::transformation)
            )
            .apply(instance, ExampleModelWrapper.Unbaked::new)
        );

        @Override
        public void resolveDependencies(ResolvableModel.Resolver resolver) {
            // 标记此物品模型的所有依赖
            resolver.markDependency(this.model);
        }

        @Override
        public ItemModel bake(ItemModel.BakingContext context, Matrix4fc parentTransform) {
            // 获取已烘焙 quad 并返回
            ModelBaker baker = context.blockModelBaker();
            ResolvedModel resolvedModel = baker.getModel(this.model);
            TextureSlots slots = resolvedModel.getTopTextureSlots();

            return new ExampleModelWrapper(
                resolvedModel.bakeTopGeometry(slots, baker, BlockModelRotation.IDENTITY),
                this.tints,
                ModelRenderProperties.fromResolvedModel(baker, resolvedModel, slots),
                Transformation.compose(parentTransform, this.transformation)
            );
        }

        @Override
        public MapCodec<ExampleModelWrapper.Unbaked> type() {
            return MAP_CODEC;
        }
    }
}
```

然后，我们在 [mod 事件总线][modbus]上通过 `RegisterItemModelsEvent` 注册 map codec。

```java
// 在某个事件处理器类中
@SubscribeEvent // 仅在物理客户端上的 mod 事件总线
public static void registerItemModels(RegisterItemModelsEvent event) {
    event.register(
        // 作为 type 引用的名称
        Identifier.fromNamespaceAndPath("examplemod", "render_type"),
        // map codec
        ExampleModelWrapper.Unbaked.MAP_CODEC
    )
}
```

最后，我们可以在 JSON 中使用 `ItemModel`，也可以把它作为数据生成流程的一部分使用。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 对某个物品 'examplemod:example_item'
// JSON 位于 'assets/examplemod/items/example_item.json'
{
    "model": {
        "type": "examplemod:render_type",
        // 指向 'assets/examplemod/models/item/example_item.json'
        "model": "examplemod:item/example_item",
        // 要应用到模型纹理上的任何着色
        "tints": []
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
// 假设存在某个 DeferredItem<Item> EXAMPLE_ITEM
// 位于扩展后的 ModelProvider 中
@Override
protected void registerModels(BlockModelGenerators blockModels, ItemModelGenerators itemModels) {
    itemModels.itemModelOutput.accept(
        EXAMPLE_ITEM.get(),
        new ExampleModelWrapper.Unbaked(
            // 指向 'assets/examplemod/models/item/example_item.json'
            ModelLocationUtils.getModelLocation(EXAMPLE_ITEM.get()),
            // 要应用到模型纹理上的任何着色
            List.of(),
            // 在模型 JSON 变换之后应用的变换
            Optional.empty()
        )
    );
}
```

</TabItem>
</Tabs>

[assets]: ../../index.md#assets
[ber]: ../../../blockentities/ber.md
[capability]: ../../../inventories/capabilities.md#registering-capabilities
[composite]: modelloaders.md#composite-model
[features]: pathname:///docs/rendering/feature
[itemmodel]: #manually-rendering-an-item
[modbus]: ../../../concepts/events.md#event-buses
[models]: pathname:///docs/resources/client/models/modelsystem
[rl]: pathname:///docs/misc/identifier
[screens]: pathname:///docs/rendering/screens#items
