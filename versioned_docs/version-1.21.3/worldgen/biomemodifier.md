import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 生物群系修改器 {#biome-modifiers}

生物群系修改器是一套数据驱动系统，可用于改变生物群系的许多方面，包括注入或移除 `PlacedFeature`、添加或移除生物生成、改变气候，以及调整植被和水的颜色。NeoForge 提供了若干默认生物群系修改器，覆盖玩家和模组作者的大多数用例。

### 推荐阅读章节： {#recommended-section-to-read}

- 玩家或整合包开发者：
    - [应用生物群系修改器](#applying-biome-modifiers)
    - [内置 NeoForge 生物群系修改器](#built-in-biome-modifiers)


- 做简单添加或移除生物群系修改的模组作者：
    - [应用生物群系修改器](#applying-biome-modifiers)
    - [内置 NeoForge 生物群系修改器](#built-in-biome-modifiers)
    - [数据生成生物群系修改器](#datagenning-biome-modifiers)
    - [面向可能不存在的生物群系](#targeting-biomes-that-may-not-exist)


- 想做自定义或复杂生物群系修改的模组作者：
    - [应用生物群系修改器](#applying-biome-modifiers)
    - [创建自定义生物群系修改器](#creating-custom-biome-modifiers)
    - [数据生成生物群系修改器](#datagenning-biome-modifiers)
    - [面向可能不存在的生物群系](#targeting-biomes-that-may-not-exist)


## 应用生物群系修改器 {#applying-biome-modifiers}

要让 NeoForge 将某个生物群系修改器 JSON 文件加载进游戏，该文件需要位于模组资源中的 `data/<modid>/neoforge/biome_modifier/<path>.json` 文件夹下，或位于[数据包][datapacks]中。随后，当 NeoForge 加载该生物群系修改器时，它会读取其中的指令，并在世界加载时把所描述的修改应用到所有目标生物群系。来自模组的既有生物群系修改器可以被数据包覆盖，只要数据包在完全相同的位置和名称下提供新的 JSON 文件。

JSON 文件可以根据“[内置 NeoForge 生物群系修改器](#built-in-biome-modifiers)”章节中的示例手动创建，也可以按“[数据生成生物群系修改器](#datagenning-biome-modifiers)”章节所示通过数据生成创建。

## 内置生物群系修改器 {#built-in-biome-modifiers}

这些生物群系修改器由 NeoForge 注册，供任何人使用。

### 无操作 {#none}

该生物群系修改器不执行任何操作，也不会做任何修改。整合包制作者和玩家可以在数据包中使用它，通过用下面的 JSON 覆盖模组的生物群系修改器 JSON 来禁用它们。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:none"
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> NO_OP_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "no_op_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 注册生物群系修改器。
    bootstrap.register(NO_OP_EXAMPLE, NoneBiomeModifier.INSTANCE);
});
```

</TabItem>
</Tabs>

### 添加特性 {#add-features}

此生物群系修改器类型会向生物群系添加 `PlacedFeature`（例如树或矿石），使其能够在世界生成期间生成。该修改器接收要向其中添加特性的生物群系 id 或标签、要添加到所选生物群系的 `PlacedFeature` id 或标签，以及特性将在哪个 [`GenerationStep.Decoration`](#available-values-for-decoration-steps) 中生成。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:add_features",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "#namespace:your_biome_tag",
    // 可以是 placed feature id，例如 "examplemod:add_features_example"，
    // 或 placed feature id 列表，例如 ["examplemod:add_features_example", minecraft:ice_spike", ...]，
    // 或 placed feature 标签，例如 "#examplemod:placed_feature_tag"。
    "features": "namespace:your_feature",
    // 有效枚举名列表见代码中的 GenerationStep.Decoration 枚举。
    // 下方的 decoration step 章节也列出了这些值以供参考。
    "step": "underground_ores"
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个名为 EXAMPLE_PLACED_FEATURE 的 PlacedFeature。
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> ADD_FEATURES_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "add_features_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<PlacedFeature> placedFeatures = bootstrap.lookup(Registries.PLACED_FEATURE);

    // 注册生物群系修改器。
    bootstrap.register(ADD_FEATURES_EXAMPLE,
        new AddFeaturesBiomeModifier(
            // 要在其中生成的生物群系
            HolderSet.direct(biomes.getOrThrow(Biomes.PLAINS)),
            // 要在生物群系中生成的特性
            HolderSet.direct(placedFeatures.getOrThrow(EXAMPLE_PLACED_FEATURE)),
            // 生成步骤
            GenerationStep.Decoration.LOCAL_MODIFICATIONS
        )
    );
})
```

</TabItem>
</Tabs>


:::warning
向生物群系添加原版 `PlacedFeature` 时应格外小心，因为这样做可能导致所谓的 feature cycle violation（两个生物群系在其特性列表中拥有相同的两个特性，但在同一个 `GenerationStep` 中顺序不同），从而导致崩溃。出于类似原因，你不应在多个生物群系修改器中使用同一个 `PlacedFeature`。

原版 `PlacedFeature` 可以在生物群系 JSON 中引用，也可以通过生物群系修改器添加，但不应两者都用。如果你仍然需要这样添加它们，最简单的解决方案是在你自己的命名空间下复制一份原版 `PlacedFeature`，以避免这些问题。
:::

### 移除特性 {#remove-features}

此生物群系修改器类型会从生物群系中移除特性（例如树或矿石），使其不再在世界生成期间生成。该修改器接收要从其中移除特性的生物群系 id 或标签、要从所选生物群系移除的 `PlacedFeature` id 或标签，以及要从哪些 [`GenerationStep.Decoration`](#available-values-for-decoration-steps) 中移除这些特性。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:remove_features",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "#namespace:your_biome_tag",
    // 可以是 placed feature id，例如 "examplemod:add_features_example"，
    // 或 placed feature id 列表，例如 ["examplemod:add_features_example", "minecraft:ice_spike", ...]，
    // 或 placed feature 标签，例如 "#examplemod:placed_feature_tag"。
    "features": "namespace:problematic_feature",
    // 可选字段，指定要从中移除特性的 GenerationStep 或 GenerationStep 列表。
    // 如果省略，则默认为所有 GenerationStep。
    // 有效枚举名列表见代码中的 GenerationStep.Decoration 枚举。
    // 下方的 decoration step 章节也列出了这些值以供参考。
    "steps": ["underground_ores", "underground_decoration"]
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> REMOVE_FEATURES_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "remove_features_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<PlacedFeature> placedFeatures = bootstrap.lookup(Registries.PLACED_FEATURE);

    // 注册生物群系修改器。
    bootstrap.register(REMOVE_FEATURES_EXAMPLE,
        new RemoveFeaturesBiomeModifier(
            // 要从其中移除的生物群系
            biomes.getOrThrow(Tags.Biomes.IS_OVERWORLD),
            // 要从生物群系中移除的特性
            HolderSet.direct(placedFeatures.getOrThrow(OrePlacements.ORE_DIAMOND)),
            // 要从中移除的生成步骤
            Set.of(
                GenerationStep.Decoration.LOCAL_MODIFICATIONS,
                GenerationStep.Decoration.UNDERGROUND_ORES
            )
        )
    );
});
```

</TabItem>
</Tabs>


### 添加生成 {#add-spawns}

_另见[生物实体/自然生成][spawning]。_

此生物群系修改器类型会向生物群系添加实体生成。该修改器接收要向其中添加实体生成的生物群系 id 或标签，以及要添加的实体的 `SpawnerData`。每个 `SpawnerData` 包含实体 id、生成权重，以及一次生成的实体最小/最大数量。

:::note
如果你是添加新实体的模组作者，请确保该实体已向 `RegisterSpawnPlacementsEvent` 注册生成限制。生成限制用于让实体安全地生成在表面或水中。如果不注册生成限制，你的实体可能会在半空中生成、坠落并死亡。
:::

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:add_spawns",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "#namespace:biome_tag",
    // 可以是单个对象，也可以是对象列表。
    "spawners": [
        {
            "type": "namespace:entity_type", // 要生成的实体类型 id
            "weight": 100, // 非负 int，生成权重
            "minCount": 1, // 正 int，最小群组大小
            "maxCount": 4 // 正 int，最大群组大小
        },
        {
            "type": "minecraft:ghast",
            "weight": 1,
            "minCount": 5,
            "maxCount": 10
        }
    ]
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个名为 EXAMPLE_ENTITY 的 EntityType<?>。
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> ADD_SPAWNS_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "add_spawns_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);

    // 注册生物群系修改器。
    bootstrap.register(ADD_SPAWNS_EXAMPLE,
        new AddSpawnsBiomeModifier(
            // 要在其中生成生物的生物群系
            HolderSet.direct(biomes.getOrThrow(Biomes.PLAINS)),
            // 要添加的实体生成器
            List.of(
                new SpawnerData(EXAMPLE_ENTITY, 100, 1, 4),
                new SpawnerData(EntityType.GHAST, 1, 5, 10)
            )
        )
    );
});
```

</TabItem>
</Tabs>


### 移除生成 {#remove-spawns}

此生物群系修改器类型会从生物群系中移除实体生成。该修改器接收要从其中移除实体生成的生物群系 id 或标签，以及要移除的实体的 `EntityType` id 或标签。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:remove_spawns",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "#namespace:biome_tag",
    // 可以是实体类型 id，例如 "minecraft:ghast"，
    // 或实体类型 id 列表，例如 ["minecraft:ghast", "minecraft:skeleton", ...]，
    // 或实体类型标签，例如 "#minecraft:skeletons"。
    "entity_types": "#namespace:entitytype_tag"
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> REMOVE_SPAWNS_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "remove_spawns_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<EntityType<?>> entities = bootstrap.lookup(Registries.ENTITY_TYPE);

    // 注册生物群系修改器。
    bootstrap.register(REMOVE_SPAWNS_EXAMPLE,
        new RemoveSpawnsBiomeModifier(
            // 要从其中移除生成的生物群系
            biomes.getOrThrow(Tags.Biomes.IS_OVERWORLD),
            // 要移除生成的实体
            entities.getOrThrow(EntityTypeTags.SKELETONS)
        )
    );
});
```

</TabItem>
</Tabs>


### 添加生成消耗 {#add-spawn-costs}

允许向生物群系添加新的生成消耗。生成消耗是一种较新的机制，用于让生物在生物群系中分散生成，以减少聚集。它的工作方式是让实体散发围绕自身的 `charge`，并与其他实体的 `charge` 相加。当生成新实体时，生成算法会寻找一个位置，使该位置总 `charge` 场乘以待生成实体的 `charge` 值后，小于该待生成实体的 `energy_budget`。这是一种高级的生物生成方式，因此建议参考灵魂沙峡谷生物群系（该系统最突出的使用者）以借用现有值。

该修改器接收要向其中添加生成消耗的生物群系 id 或标签、要为其添加生成消耗的实体类型的 `EntityType` id 或标签，以及该实体的 `MobSpawnSettings.MobSpawnCost`。`MobSpawnCost` 包含能量预算，用于表示根据每个已生成实体提供的 charge，某个位置可生成实体的最大数量。

:::note
如果你是添加新实体的模组作者，请确保该实体已向 `RegisterSpawnPlacementsEvent` 注册生成限制。
:::

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:add_spawn_costs",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "#namespace:biome_tag",
    // 可以是实体类型 id，例如 "minecraft:ghast"，
    // 或实体类型 id 列表，例如 ["minecraft:ghast", "minecraft:skeleton", ...]，
    // 或实体类型标签，例如 "#minecraft:skeletons"。
    "entity_types": "#minecraft:skeletons",
    "spawn_cost": {
        // 能量预算
        "energy_budget": 1.0,
        // 每个实体从预算中占用的 charge 数量
        "charge": 0.1
    }
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> ADD_SPAWN_COSTS_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "add_spawn_costs_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<EntityType<?>> entities = bootstrap.lookup(Registries.ENTITY_TYPE);

    // 注册生物群系修改器。
    bootstrap.register(ADD_SPAWN_COSTS_EXAMPLE,
        new AddSpawnCostsBiomeModifier(
            // 要向其中添加生成消耗的生物群系
            biomes.getOrThrow(Tags.Biomes.IS_OVERWORLD),
            // 要为其添加生成消耗的实体
            entities.getOrThrow(EntityTypeTags.SKELETONS),
            new MobSpawnSettings.MobSpawnCost(
                1.0, // 能量预算
                0.1  // 每个实体从预算中占用的 charge 数量
            )
        )
    );
});
```

</TabItem>
</Tabs>


### 移除生成消耗 {#remove-spawn-costs}

允许从生物群系中移除生成消耗。生成消耗是一种较新的机制，用于让生物在生物群系中分散生成，以减少聚集。该修改器接收要从其中移除生成消耗的生物群系 id 或标签，以及要移除生成消耗的实体的 `EntityType` id 或标签。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:remove_spawn_costs",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "#namespace:biome_tag",
    // 可以是实体类型 id，例如 "minecraft:ghast"，
    // 或实体类型 id 列表，例如 ["minecraft:ghast", "minecraft:skeleton", ...]，
    // 或实体类型标签，例如 "#minecraft:skeletons"。
    "entity_types": "#minecraft:skeletons"
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> REMOVE_SPAWN_COSTS_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "remove_spawn_costs_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<EntityType<?>> entities = bootstrap.lookup(Registries.ENTITY_TYPE);

    // 注册生物群系修改器。
    bootstrap.register(REMOVE_SPAWN_COSTS_EXAMPLE,
        new RemoveSpawnCostsBiomeModifier(
            // 要从其中移除生成消耗的生物群系
            biomes.getOrThrow(Tags.Biomes.IS_OVERWORLD),
            // 要为其移除生成消耗的实体
            entities.getOrThrow(EntityTypeTags.SKELETONS)
        )
    );
});
```

</TabItem>
</Tabs>


### 添加旧式雕刻器 {#add-legacy-carvers}

此生物群系修改器类型允许向生物群系添加雕刻器洞穴和峡谷。这些是洞穴与山崖更新之前用于洞穴生成的东西。它不能向生物群系添加噪声洞穴，因为噪声洞穴属于某些基于噪声的区块生成器系统，并不实际绑定到生物群系。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
    {
    "type": "neoforge:add_carvers",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "minecraft:plains",
    // 可以是 carver id，例如 "examplemod:add_carvers_example"，
    // 或 carver id 列表，例如 ["examplemod:add_carvers_example", "minecraft:canyon", ...]，
    // 或 carver 标签，例如 "#examplemod:configured_carver_tag"。
    "carvers": "examplemod:add_carvers_example"
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 假设我们有某个名为 EXAMPLE_CARVER 的 ConfiguredWorldCarver。
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> ADD_CARVERS_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "add_carvers_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<ConfiguredWorldCarver<?>> carvers = bootstrap.lookup(Registries.CONFIGURED_CARVER);

    // 注册生物群系修改器。
    bootstrap.register(ADD_CARVERS_EXAMPLE,
        new AddCarversBiomeModifier(
            // 要在其中生成的生物群系
            HolderSet.direct(biomes.getOrThrow(Biomes.PLAINS)),
            // 要在生物群系中生成的雕刻器
            HolderSet.direct(carvers.getOrThrow(EXAMPLE_CARVER))
        )
    );
});
```

</TabItem>
</Tabs>

### 移除旧式雕刻器 {#removing-legacy-carvers}

此生物群系修改器类型允许从生物群系中移除雕刻器洞穴和峡谷。这些是洞穴与山崖更新之前用于洞穴生成的东西。它不能从生物群系中移除噪声洞穴，因为噪声洞穴被烘焙进维度的噪声设置系统，并不实际绑定到生物群系。

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "type": "neoforge:remove_carvers",
    // 可以是生物群系 id，例如 "minecraft:plains"，
    // 或生物群系 id 列表，例如 ["minecraft:plains", "minecraft:badlands", ...]，
    // 或生物群系标签，例如 "#c:is_overworld"。
    "biomes": "minecraft:plains",
    // 可以是 carver id，例如 "examplemod:add_carvers_example"，
    // 或 carver id 列表，例如 ["examplemod:add_carvers_example", "minecraft:canyon", ...]，
    // 或 carver 标签，例如 "#examplemod:configured_carver_tag"。
    "carvers": "examplemod:add_carvers_example"
}
```

</TabItem>
<TabItem value="datagen" label="数据生成">

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> REMOVE_CARVERS_EXAMPLE = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "remove_carvers_example") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);
    HolderGetter<ConfiguredWorldCarver<?>> carvers = bootstrap.lookup(Registries.CONFIGURED_CARVER);

    // 注册生物群系修改器。
    bootstrap.register(REMOVE_CARVERS_EXAMPLE,
        new AddFeaturesBiomeModifier(
            // 要从其中移除的生物群系
            biomes.getOrThrow(Tags.Biomes.IS_OVERWORLD),
            // 要从生物群系中移除的雕刻器
            HolderSet.direct(carvers.getOrThrow(Carvers.CAVE))
        )
    );
});
```

</TabItem>
</Tabs>

### Decoration Step 可用值 {#available-values-for-decoration-steps}

上述许多 JSON 中的 `step` 或 `steps` 字段指的是 `GenerationStep.Decoration` 枚举。该枚举按以下顺序列出步骤，这也是游戏在世界生成期间使用的生成顺序。请尽量把特性放在最符合其含义的步骤中。

|           Step           | 描述                                                                                     |
|:------------------------:|:----------------------------------------------------------------------------------------|
|     `raw_generation`     | 最先运行。用于类似特殊地形的特性，例如小型末地岛屿。                                   |
|         `lakes`          | 专门用于生成类似池塘的特性，例如熔岩湖。                                                 |
|  `local_modifications`   | 用于对地形进行修改，例如晶洞、冰山、巨石或滴水石。                                       |
| `underground_structures` | 用于类似小型地下结构的特性，例如地牢或化石。                                             |
|   `surface_structures`   | 用于仅在地表出现的小型结构类特性，例如沙漠水井。                                         |
|      `strongholds`       | 专用于要塞结构。未修改的 Minecraft 不会在这里添加任何特性。                              |
|    `underground_ores`    | 添加所有矿石和矿脉的步骤。这包括金、泥土、花岗岩等。                                     |
| `underground_decoration` | 通常用于装饰洞穴。滴水石簇和幽匿脉络位于这里。                                           |
|     `fluid_springs`      | 小型熔岩瀑布和水瀑布来自此阶段的特性。                                                   |
|   `vegetal_decoration`   | 几乎所有植物（花、树、藤蔓等）都会添加到此阶段。                                         |
| `top_layer_modification` | 最后运行。用于在寒冷生物群系的表面放置雪和冰。                                           |


## 创建自定义生物群系修改器 {#creating-custom-biome-modifiers}

### `BiomeModifier` 实现 {#the-biomemodifier-implementation}

在底层，生物群系修改器由三部分组成：

- 用于修改生物群系构建器的[数据包注册][datareg] `BiomeModifier`。
- 用于编码和解码修改器的[静态注册][staticreg] `MapCodec`。
- 构造 `BiomeModifier` 的 JSON，它使用已注册 `MapCodec` 的 id 作为可索引类型。

`BiomeModifier` 包含两个方法：`#modify` 和 `#codec`。`modify` 接收当前 `Biome` 的 `Holder`、当前 `BiomeModifier.Phase`，以及要修改的生物群系构建器。每个 `BiomeModifier` 都会为每个 `Phase` 调用一次，以组织对生物群系的某些修改应在何时发生：

| Phase               | 描述                                                                 |
|:-------------------:|:---------------------------------------------------------------------|
| `BEFORE_EVERYTHING` | 万用阶段，用于所有需要在标准阶段之前运行的内容。                     |
| `ADD`               | 添加特性、生物生成等。                                               |
| `REMOVE`            | 移除特性、生物生成等。                                               |
| `MODIFY`            | 修改单个值（例如气候、颜色）。                                       |
| `AFTER_EVERYTHING`  | 万用阶段，用于所有需要在标准阶段之后运行的内容。                     |

所有 `BiomeModifier` 都包含一个 `type` 键，它引用用于该 `BiomeModifier` 的 `MapCodec` 的 id。`codec` 接收用于编码和解码修改器的 `MapCodec`。该 `MapCodec` 会被[静态注册][staticreg]，其 id 会用作 `BiomeModifier` 的 `type`。

```java
public record ExampleBiomeModifier(HolderSet<Biome> biomes, int value) implements BiomeModifier {
    
    @Override
    public void modify(Holder<Biome> biome, Phase phase, ModifiableBiomeInfo.BiomeInfo.Builder builder) {
        if (phase == /* 选择最符合你想修改内容的阶段 */) {
            // 修改 'builder'，并检查关于生物群系本身的任何信息。
        }
    }

    @Override
    public MapCodec<? extends BiomeModifier> codec() {
        return EXAMPLE_BIOME_MODIFIER.get();
    }
}

// 在某个注册类中
private static final DeferredRegister<MapCodec<? extends BiomeModifier>> BIOME_MODIFIERS =
    DeferredRegister.create(NeoForgeRegistries.Keys.BIOME_MODIFIER_SERIALIZERS, MOD_ID);

public static final Supplier<MapCodec<ExampleBiomeModifier>> EXAMPLE_BIOME_MODIFIER =
    BIOME_MODIFIERS.register("example_biome_modifier", () -> RecordCodecBuilder.mapCodec(instance ->
        instance.group(
            Biome.LIST_CODEC.fieldOf("biomes").forGetter(ExampleBiomeModifier::biomes),
            Codec.INT.fieldOf("value").forGetter(ExampleBiomeModifier::value)
        ).apply(instance, ExampleBiomeModifier::new)
    ));
```


## 数据生成生物群系修改器 {#datagenning-biome-modifiers}

可通过[数据生成][datagen]创建 `BiomeModifier` JSON，做法是将 `RegistrySetBuilder` 传给 `DatapackBuiltinEntriesProvider`。JSON 会放在 `data/<modid>/neoforge/biome_modifier/<path>.json`。

关于 `RegistrySetBuilder` 和 `DatapackBuiltinEntriesProvider` 的工作方式，更多信息请参阅[数据包注册表的数据生成][datapackdatagen]一文。

```java
// 为我们的 BiomeModifier 定义 ResourceKey。
public static final ResourceKey<BiomeModifier> EXAMPLE_MODIFIER = ResourceKey.create(
    NeoForgeRegistries.Keys.BIOME_MODIFIERS, // 该键所属的注册表
    Identifier.fromNamespaceAndPath(MOD_ID, "example_modifier") // 注册表名称
);

// BUILDER 是传给 DatapackBuiltinEntriesProvider 的 RegistrySetBuilder，
// 位于 `GatherDataEvent` 的监听器中。
BUILDER.add(NeoForgeRegistries.Keys.BIOME_MODIFIERS, bootstrap -> {
    // 查找任何必要的注册表。
    // 静态注册表只有在需要获取标签数据时才需要查找。
    HolderGetter<Biome> biomes = bootstrap.lookup(Registries.BIOME);

    // 注册生物群系修改器。
    bootstrap.register(EXAMPLE_MODIFIER,
        new ExampleBiomeModifier(
            biomes.getOrThrow(Tags.Biomes.IS_OVERWORLD),
            20
        )
    );
});
```

这将生成以下 JSON：

```json5
// 位于 data/examplemod/neoforge/biome_modifier/example_modifier.json
{
    // 修改器 MapCodec 的注册表键
    "type": "examplemod:example_biome_modifier",
    // 所有额外设置都会应用到根对象上
    "biomes": "#c:is_overworld",
    "value": 20
}
```

## 面向可能不存在的生物群系 {#targeting-biomes-that-may-not-exist}

有时，生物群系修改器需要面向并不总是存在于游戏中的生物群系。如果生物群系修改器直接面向未注册的生物群系，世界加载时会崩溃。解决方式是创建一个生物群系标签，并通过把条目的 required 设置为 false，将目标生物群系作为可选标签条目加入。示例如下：

```json5
{
    "replace": false,
    "values": [
        {
            "id": "minecraft:pale_garden",
            "required": false
        }
    ]
}
```

在生物群系修改器中使用该生物群系标签后，如果该生物群系未注册，就不会崩溃。一个这样的用例是 Pale Garden 生物群系，它只会在 1.21.3 中启用 Winter Drop 数据包时创建。否则，该生物群系完全不存在于生物群系注册表中。另一个用例是面向模组添加的生物群系，同时在添加这些生物群系的模组不存在时仍能正常工作。

要为生物群系标签数据生成可选条目，数据生成代码大致如下：

```java
// 在 KeyTagProvider<Biome> 子类中
// 假设我们有某个示例 TagKey<Biome> OPTIONAL_BIOMES_TAG
@Override
protected void addTags(HolderLookup.Provider registries) {
    this.tag(OPTIONAL_BIOMES_TAG)
        // 必须是 ResourceKey<Biome>
        .addOptional(Biomes.PALE_GARDEN);
}
```

[datagen]: ../resources/index.md#data-generation
[datapackdatagen]: ../concepts/registries#data-generation-for-datapack-registries
[datapacks]: ../resources/index.md#data
[datareg]: ../concepts/registries.md#datapack-registries
[spawning]: pathname:///docs/entities/livingentity#natural-spawning
[staticreg]: ../concepts/registries.md#methods-for-registering
