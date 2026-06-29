---
sidebar_position: 5
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 护甲

护甲是主要用途为通过各种抗性和效果保护 [`LivingEntity`][livingentity] 免受伤害的[物品][item]。许多模组会添加新的护甲套装（例如铜护甲）。

## 自定义护甲套装 {#custom-armor-sets}

类人实体的护甲套装通常由四件物品组成：头部的头盔、胸部的胸甲、腿部的护腿，以及脚部的靴子。狼、马和羊驼也有护甲，它们会应用到专门用于动物的“body”护甲槽。这些物品通常通过七个[数据组件][datacomponents]实现：

- `DataComponents#MAX_DAMAGE` 和 `#DAMAGE` 用于耐久
- `#MAX_STACK_SIZE` 用于把堆叠大小设为 `1`
- `#REPAIRABLE` 用于在铁砧中修复护甲件
- `#ENCHANTABLE` 用于最大[附魔][enchantment]值
- `#ATTRIBUTE_MODIFIERS` 用于护甲、护甲韧性和击退抗性
- `#EQUIPPABLE` 用于实体如何装备该物品。

通常，每件护甲会使用 `Item.Properties#humanoidArmor`（用于类人实体）、`wolfArmor`（用于狼）、`horseArmor`（用于马）和 `nautilusArmor`（用于鹦鹉螺）设置。它们都使用 `ArmorMaterial`，并为类人护甲结合 `ArmorType` 来设置组件。参考值可以在 `ArmorMaterials` 中找到。此示例使用铜护甲材料，你可以按需调整这些值。

```java
// 用于链接下面讨论的 `EquipmentClientInfo` JSON 的装备资源资源键。
// 指向 assets/examplemod/equipment/copper.json
public static final ResourceKey<EquipmentAsset> COPPER_ASSET = ResourceKey.create(EquipmentAssets.ROOT_ID, Identifier.fromNamespaceAndPath("examplemod", "copper"));

public static final ArmorMaterial COPPER_ARMOR_MATERIAL = new ArmorMaterial(
    // 护甲材料的耐久乘数。
    // ArmorType 有不同的单位耐久，乘数会应用到这些值上：
    // - HELMET: 11
    // - CHESTPLATE: 16
    // - LEGGINGS: 15
    // - BOOTS: 13
    // - BODY: 16
    15,
    // 决定防御值（或护甲栏上的半护甲数量）。
    // 基于 ArmorType。
    Util.make(new EnumMap<>(ArmorType.class), map -> {
        map.put(ArmorItem.Type.BOOTS, 2);
        map.put(ArmorItem.Type.LEGGINGS, 4);
        map.put(ArmorItem.Type.CHESTPLATE, 6);
        map.put(ArmorItem.Type.HELMET, 2);
        map.put(ArmorItem.Type.BODY, 4);
    }),
    // 决定护甲的附魔能力。这表示该护甲上的附魔会有多好。
    // 金使用 25；我们把铜稍微放低一点。
    20,
    // 决定装备此护甲时播放的声音。
    // 它包装在 Holder 中。
    SoundEvents.ARMOR_EQUIP_GENERIC,
     // 返回护甲的韧性值。韧性值是伤害计算中包含的额外值；
    // 更多信息请参阅 Minecraft Wiki 关于护甲机制的文章：
    // https://minecraft.wiki/w/Armor#Armor_toughness
    // 这里只有钻石和下界合金的值大于 0，所以我们只返回 0。
    0,
    // 返回护甲的击退抗性值。穿着此护甲时，玩家会在某种程度上
    // 免疫击退。如果玩家从所有护甲件合计获得的总击退抗性值大于等于 1，
    // 则完全不会受到任何击退。
    // 这里只有下界合金的值大于 0，所以我们只返回 0。
    0,
    // 决定哪些物品可以修复此护甲的标签。
    Tags.Items.INGOTS_COPPER,
    // 下面讨论的 EquipmentClientInfo JSON 的资源键。
    COPPER_ASSET
);
```

现在有了 `ArmorMaterial`，我们可以用它[注册][registering]护甲：

```java
// ITEMS 是 DeferredRegister.Items
public static final DeferredItem<Item> COPPER_HELMET = ITEMS.registerItem(
    "copper_helmet",
    props -> new Item(
        props.humanoidArmor(
            // 要使用的材料。
            COPPER_ARMOR_MATERIAL,
            // 要创建的护甲类型。
            ArmorType.HELMET
        )
    )
);

public static final DeferredItem<Item> COPPER_CHESTPLATE =
    ITEMS.registerItem("copper_chestplate", props -> new Item(props.humanoidArmor(...)));
public static final DeferredItem<Item> COPPER_LEGGINGS =
    ITEMS.registerItem("copper_chestplate", props -> new Item(props.humanoidArmor(...)));
public static final DeferredItem<Item> COPPER_BOOTS =
    ITEMS.registerItem("copper_chestplate", props -> new Item(props.humanoidArmor(...)));

public static final DeferredItem<Item> COPPER_WOLF_ARMOR = ITEMS.registerItem(
    "copper_wolf_armor",
    props -> new Item(
        // 要使用的材料。
        props.wolfArmor(COPPER_ARMOR_MATERIAL)
    )
);

public static final DeferredItem<Item> COPPER_HORSE_ARMOR =
    ITEMS.registerItem("copper_horse_armor", props -> new Item(props.horseArmor(...)));

public static final DeferredItem<Item> COPPER_NAUTILUS_ARMOR =
    ITEMS.registerItem("copper_nautilus_armor", props -> new Item(props.nautilusArmor(...)));
```

如果你想从零创建护甲或类似护甲的物品，可以使用以下部分的组合实现：

- 通过 `Item.Properties#component` 设置 `DataComponents#EQUIPPABLE`，添加带有你自己要求的 `Equippable`。
- 通过 `Item.Properties#attributes` 向物品添加属性（例如护甲、韧性、击退）。
- 通过 `Item.Properties#durability` 添加物品耐久。
- 通过 `Item.Properties#repariable` 允许物品被修复。
- 通过 `Item.Properties#enchantable` 允许物品被附魔。
- 把你的护甲添加到一些 `minecraft:enchantable/*` `ItemTags`，以便该物品可以应用某些附魔。

### `Equippable` {#equippable}

`Equippable` 是一个数据组件，包含实体如何装备此物品，以及游戏中由什么处理渲染。只要该组件可用，任何物品无论是否被视为“护甲”，都可以被装备（例如鞍、羊驼身上的地毯）。带有此组件的每个物品只能装备到单个 `EquipmentSlot`。

`Equippable` 可以通过直接调用 record 构造器创建，也可以通过 `Equippable#builder` 创建；后者会为每个字段设置默认值，完成后调用 `build`：

```java
// 用于链接下面讨论的 `EquipmentClientInfo` JSON 的装备资源资源键。
// 指向 assets/examplemod/equipment/equippable.json
public static final ResourceKey<EquipmentAsset> EXAMPLE_EQUIPABBLE = ResourceKey.create(EquipmentAssets.ROOT_ID, Identifier.fromNamespaceAndPath("examplemod", "equippable"));

// 假设存在某个 DeferredRegister.Items ITEMS
public static final DeferredItem<Item> EQUIPPABLE = ITEMS.registerSimpleItem(
    "equippable",
    props -> props.component(
        DataComponents.EQUIPPABLE,
        // 设置此物品可以装备到的槽位。
        Equippable.builder(EquipmentSlot.HELMET)
            // 决定装备此物品时播放的声音。
            // 它包装在 Holder 中。
            // 默认为 SoundEvents#ARMOR_EQUIP_GENERIC。
            .setEquipSound(SoundEvents.ARMOR_EQUIP_GENERIC)
            // 下面讨论的 EquipmentClientInfo JSON 的资源键。
            // 未设置时，不渲染装备。
            .setAsset(ResourceKey.create(EXAMPLE_EQUIPABBLE))
            // 穿戴时叠加到玩家屏幕上的纹理相对位置（例如南瓜模糊）。
            // 指向 assets/examplemod/textures/equippable.png
            // 未设置时，不渲染叠加层。
            .setCameraOverlay(Identifier.withDefaultNamespace("examplemod", "equippable"))
            // 可以装备此物品的实体类型 HolderSet（直接或标签）。
            // 未设置时，任何实体都可装备此物品。
            .setAllowedEntities(EntityType.ZOMBIE)
            // 物品从发射器发射时是否可以被装备。
            // 默认为 true。
            .setDispensable(true),
            // 玩家快速装备时，该物品是否可以被替换下来。
            // 默认为 true。
            .setSwappable(false),
            // 受攻击时该物品是否应受到损伤（通常用于装备）。
            // 还必须是可损伤物品。
            // 默认为 true。
            .setDamageOnHurt(false)
            // 交互时该物品是否可以装备到另一个实体上（例如右键点击）。
            // 默认为 false。
            .setEquipOnInteract(true)
            // 为 true 时，带有 SHEAR_REMOVE_ARMOR 物品能力的物品可以移除已装备物品。
            // 默认为 false。
            .setCanBeSheared(true)
            // 剪下该已装备物品时播放的声音。
            // 它包装在 holder 中。
            // 默认为 SoundEvents#SHEARS_SNIP。
            .setShearingSound(SoundEvents.SADDLE_UNEQUIP)
            .build()
    )
);
```

<a id="equipment-models"></a>

## 装备资源 {#equipment-assets}

现在我们已经在游戏中有了一些护甲，但如果尝试穿上它，什么也不会渲染，因为我们从未指定如何渲染装备。为此，需要在 `Equippable#assetId` 指定的位置创建一个 `EquipmentClientInfo` JSON，该位置相对于[资源包][respack]（`assets` 文件夹）的 `equipment` 文件夹。`EquipmentClientInfo` 指定每个要渲染层使用的关联纹理。

`EquipmentClientInfo` 在功能上是从 `EquipmentClientInfo.LayerType` 到一组要应用的 `EquipmentClientInfo.Layer` 列表的映射。

`LayerType` 可以理解为某个实例要渲染的一组纹理。例如，`LayerType#HUMANOID` 由 `HumanoidArmorLayer` 用于在类人实体上渲染头部、胸部和脚部；`LayerType#WOLF_BODY` 由 `WolfArmorLayer` 用于渲染身体护甲。如果它们用于同一种 equippable 类型，例如铜护甲，可以合并到一个装备信息 JSON 中。

`LayerType` 会映射到某个 `Layer` 列表，并按提供顺序应用和渲染纹理。`Layer` 实际上表示要渲染的单个纹理。第一个参数表示纹理位置，相对于 `textures/entity/equipment`。

第二个参数是一个 optional，表示纹理是否可以作为 `EquipmentClientInfo.Dyeable` 被[染色][tinting]。`Dyeable` 对象持有一个整数，如果存在，则表示用于给纹理着色的默认 RGB 颜色。如果该 optional 不存在，则使用纯白色。

:::warning
要向物品应用非未染色颜色的 tint，该物品必须位于 [`ItemTags#DYEABLE`][tag] 中，并且 `DataComponents#DYED_COLOR` 组件必须设置为某个 RGB 值。
:::

第三个参数是一个 boolean，表示渲染期间提供的纹理是否应取代 `Layer` 中定义的纹理。示例包括玩家的自定义披风或自定义鞘翅纹理。

让我们为铜护甲材料创建一个装备信息。我们还假设每个层都有两个纹理：一个用于实际护甲，另一个会叠加并染色。对于动物护甲，我们假设有某种可传入的动态纹理可用。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// 位于 assets/examplemod/equipment/copper.json
{
    // 层映射
    "layers": {
        // 要应用的 EquipmentClientInfo.LayerType 的序列化名称。
        // 用于类人头部、胸部和脚部
        "humanoid": [
            // 按提供顺序渲染的层列表
            {
                // 护甲的相对纹理
                // 指向 assets/examplemod/textures/entity/equipment/humanoid/copper/outer.png
                "texture": "examplemod:copper/outer"
            },
            {
                // 叠加纹理
                // 指向 assets/examplemod/textures/entity/equipment/humanoid/copper/outer_overlay.png
                "texture": "examplemod:copper/outer_overlay",
                // 指定时，允许纹理染成 DataComponents#DYED_COLOR 中的颜色
                // 否则，不能染色
                "dyeable": {
                    // RGB 值（始终为不透明颜色）
                    // 0x7683DE 的十进制值
                    // 未指定时，设为 0（表示透明或不可见）
                    "color_when_undyed": 7767006
                }
            }
        ],
        // 用于类人腿部
        "humanoid_leggings": [
            {
                // 指向 assets/examplemod/textures/entity/equipment/humanoid_leggings/copper/inner.png
                "texture": "examplemod:copper/inner"
            },
            {
                // 指向 assets/examplemod/textures/entity/equipment/humanoid_leggings/copper/inner_overlay.png
                "texture": "examplemod:copper/inner_overlay",
                "dyeable": {
                    "color_when_undyed": 7767006
                }
            }
        ],
        // 用于狼护甲
        "wolf_body": [
            {
                // 指向 assets/examplemod/textures/entity/equipment/wolf_body/copper/wolf.png
                "texture": "examplemod:copper/wolf",
                // 为 true 时，改用传入层渲染器的纹理
                "use_player_texture": true
            }
        ],
        // 用于马护甲
        "horse_body": [
            {
                // 指向 assets/examplemod/textures/entity/equipment/horse_body/copper/horse.png
                "texture": "examplemod:copper/horse",
                "use_player_texture": true
            }
        ],
        // 用于鹦鹉螺护甲
        "nautilus_body": [
            {
                // 指向 assets/examplemod/textures/entity/equipment/nautilus_body/copper/nautilus.png
                "texture": "examplemod:copper/nautilus",
                "use_player_texture": true
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="数据生成">

```java
public class MyEquipmentInfoProvider extends EquipmentAssetProvider {

    public MyEquipmentInfoProvider(PackOutput output) {
        super(output);
    }

    @Override
    protected void registerModels(BiConsumer<ResourceKey<EquipmentAsset>, EquipmentClientInfo> output) {
        output.accept(
            // 必须匹配 Equippable#assetId
            COPPER_ASSET,
            EquipmentClientInfo.builder()
                // 用于类人头部、胸部和脚部
                .addLayers(
                    EquipmentClientInfo.LayerType.HUMANOID,
                    // 基础纹理
                    new EquipmentClientInfo.Layer(
                        // 护甲的相对纹理
                        // 指向 assets/examplemod/textures/entity/equipment/humanoid/copper/outer.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/outer"),
                        Optional.empty(),
                        false
                    ),
                    // 叠加纹理
                    new EquipmentClientInfo.Layer(
                        // 叠加纹理
                        // 指向 assets/examplemod/textures/entity/equipment/humanoid/copper/outer_overlay.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/outer_overlay"),
                        // RGB 值（始终为不透明颜色）
                        // 未指定时，设为 0（表示透明或不可见）
                        Optional.of(new EquipmentClientInfo.Dyeable(Optional.of(0x7683DE))),
                        false
                    )
                )
                // 用于类人腿部
                .addLayers(
                    EquipmentClientInfo.LayerType.HUMANOID_LEGGINGS,
                    new EquipmentClientInfo.Layer(
                        // 指向 assets/examplemod/textures/entity/equipment/humanoid_leggings/copper/inner.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/inner"),
                        Optional.empty(),
                        false
                    ),
                    new EquipmentClientInfo.Layer(
                        // 指向 assets/examplemod/textures/entity/equipment/humanoid_leggings/copper/inner_overlay.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/inner_overlay"),
                        Optional.of(new EquipmentClientInfo.Dyeable(Optional.of(0x7683DE))),
                        false
                    )
                )
                // 用于狼护甲
                .addLayers(
                    EquipmentClientInfo.LayerType.WOLF_BODY,
                    // 基础纹理
                    new EquipmentClientInfo.Layer(
                        // 指向 assets/examplemod/textures/entity/equipment/wolf_body/copper/wolf.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/wolf"),
                        Optional.empty(),
                        // 为 true 时，改用传入层渲染器的纹理
                        true
                    )
                )
                // 用于马护甲
                .addLayers(
                    EquipmentClientInfo.LayerType.HORSE_BODY,
                    // 基础纹理
                    new EquipmentClientInfo.Layer(
                        // 指向 assets/examplemod/textures/entity/equipment/horse_body/copper/horse.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/horse"),
                        Optional.empty(),
                        true
                    )
                )
                // 用于鹦鹉螺护甲
                .addLayers(
                    EquipmentClientInfo.LayerType.NAUTILUS_BODY,
                    // 基础纹理
                    new EquipmentClientInfo.Layer(
                        // 指向 assets/examplemod/textures/entity/equipment/nautilus_body/copper/nautilus.png
                        Identifier.fromNamespaceAndPath("examplemod", "copper/nautilus"),
                        Optional.empty(),
                        true
                    )
                )
                .build()
        );
    }
}

@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(MyEquipmentInfoProvider::new);
}
```

</TabItem>
</Tabs>

## 装备渲染 {#equipment-rendering}

装备信息会通过 `EquipmentLayerRenderer` 在 `EntityRenderer` 或某个 `RenderLayer` 的渲染函数中渲染。`EquipmentLayerRenderer` 作为渲染上下文的一部分，通过 `EntityRendererProvider.Context#getEquipmentRenderer` 获取。如果需要 `EquipmentClientInfo`，也可以通过 `EntityRendererProvider.Context#getEquipmentAssets` 获取。

默认情况下，以下层会渲染关联的 `EquipmentClientInfo.LayerType`：

| `LayerType` | `RenderLayer` | 使用者 |
|:-----------:|:-------------:|:-------|
| `HUMANOID` | `HumanoidArmorLayer` | 玩家、类人生物（例如僵尸、骷髅）、盔甲架 |
| `HUMANOID_LEGGINGS` | `HumanoidArmorLayer` | 玩家、类人生物（例如僵尸、骷髅）、盔甲架 |
| `HUMANOID_BABY` | `HumanoidArmorLayer` | 玩家、幼年类人生物（例如幼年僵尸） |
| `WINGS` | `WingsLayer` | 玩家、类人生物（例如僵尸、骷髅）、盔甲架 |
| `WOLF_BODY` | `WolfArmorLayer` | 狼 |
| `HORSE_BODY` | `HorseArmorLayer` | 马 |
| `LLAMA_BODY` | `LlamaDecorLayer` | 羊驼、行商羊驼 |
| `PIG_SADDLE` | `SimpleEquipmentLayer` | 猪 |
| `STRIDER_SADDLE` | `SimpleEquipmentLayer` | 炽足兽 |
| `CAMEL_SADDLE` | `SimpleEquipmentLayer` | 骆驼 |
| `CAMEL_HUSK_SADDLE` | `SimpleEquipmentLayer` | Camel husk |
| `HORSE_SADDLE` | `SimpleEquipmentLayer` | 马 |
| `DONKEY_SADDLE` | `SimpleEquipmentLayer` | 驴 |
| `MULE_SADDLE` | `SimpleEquipmentLayer` | 骡 |
| `ZOMBIE_HORSE_SADDLE` | `SimpleEquipmentLayer` | 僵尸马 |
| `SKELETON_HORSE_SADDLE` | `SimpleEquipmentLayer` | 骷髅马 |
| `HAPPY_GHAST_BODY` | `SimpleEquipmentLayer` | 快乐恶魂 |
| `NAUTILUS_SADDLE` | `SimpleEquipmentLayer` | 鹦鹉螺 |
| `NAUTILUS_BODY` | `SimpleEquipmentLayer` | 鹦鹉螺 |

`EquipmentLayerRenderer` 只有一个用于提交装备层进行渲染的方法：`renderLayers`。

```java
// 位于某个可用 EquipmentLayerRenderer equipmentLayerRenderer 的渲染方法中
this.equipmentLayerRenderer.renderLayers(
    // 要渲染的层类型
    EquipmentClientInfo.LayerType.HUMANOID,
    // 表示 EquipmentClientInfo JSON 的资源键
    // 它会通过 `assetId` 设置在 `EQUIPPABLE` 数据组件中
    stack.get(DataComponents.EQUIPPABLE).assetId().orElseThrow(),
    // 要应用装备信息的模型
    // 这些通常是与实体模型分开的模型
    // 并且是连接到 LayerDefinition 的独立 ModelLayer
    model,
    // 表示作为模型渲染的物品的物品堆叠
    // 它只用于获取 dyeable、foil 和护甲纹饰信息
    stack,
    // 用于在正确位置渲染模型的 pose stack
    poseStack,
    // 用于提交模型数据的 collector
    collector,
    // 打包光照坐标
    lightCoords,
    // 当某个层的 use_player_texture 为 true 且该值不为 null 时，要渲染的纹理绝对路径
    // 表示 assets 文件夹内的绝对位置
    Identifier.fromNamespaceAndPath("examplemod", "textures/other_texture.png"),
    // 模型描边颜色
    // 仅当描边颜色不是 0 且 `RenderType` 拥有或属于描边类型时使用
    outlineColor,
    // 用于提交层和纹饰的起始顺序优先级，每提交一个模型就递增
    // 默认情况下为 1
    order
);
```

[item]: index.md
[datacomponents]: datacomponents.md
[enchantment]: ../resources/server/enchantments/index.md#enchantment-costs-and-levels
[livingentity]: pathname:///docs/entities/livingentity
[registering]: ../concepts/registries.md#methods-for-registering
[rendering]: #equipment-rendering
[respack]: ../resources/index.md#assets
[tag]: ../resources/server/tags.md
[tinting]: ../resources/client/models/index.md#tinting
