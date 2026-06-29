# 特性标志

特性标志是一套系统，允许开发者将一组功能置于某些必需标志之后。这些功能可以是已注册元素、游戏机制、数据包条目，或你的模组中某个其他独特系统。

一个常见用例是将实验性功能/元素置于实验性标志之后，让用户可以在它们最终确定之前轻松启用并试用。

:::tip
你并不强制需要添加自己的标志。如果你发现某个原版标志适合你的用例，可以随意用该标志标记你的方块/物品/实体等。

例如在 `1.21.3` 中，如果你要向苍白橡木方块集合添加内容，通常只希望这些内容在启用 `WINTER_DROP` 标志时出现。
:::

## 创建特性标志 {#creating-a-feature-flag}

要创建新的特性标志，需要创建一个 JSON 文件，并在你的 `neoforge.mods.toml` 文件中，通过 `[[mods]]` 块内的 `featureFlags` 条目引用它。指定路径必须相对于 `resources` 目录：

```toml
# 在 neoforge.mods.toml 中：
[[mods]]
    # 文件路径相对于 resources 的输出目录，或编译后 jar 内的根路径
    # 'resources' 目录表示 resources 的根输出目录
    featureFlags="META-INF/feature_flags.json"
```

条目定义由特性标志名称列表组成，它们会在游戏初始化期间被加载和注册。

```json5
{
    "flags": [
        // 要注册的特性标志的 Identifier
        "examplemod:experimental"
    ]
}
```

## 获取特性标志 {#retrieving-the-feature-flag}

已注册的特性标志可以通过 `FeatureFlagRegistry.getFlag(Identifier)` 获取。这可以在模组初始化期间的任何时候完成，并建议将其存储在某处以供未来使用，而不是每次需要标志时都查找注册表。

```java
// 查找 'examplemod:experimental' 特性标志
public static final FeatureFlag EXPERIMENTAL = FeatureFlags.REGISTRY.getFlag(Identifier.fromNamespaceAndPath("examplemod", "experimental"));
```

## 特性元素 {#feature-elements}

`FeatureElement` 是可以赋予一组必需标志的注册表值。只有当相应必需标志与 level 中启用的标志匹配时，这些值才会对玩家可用。

当某个特性元素被禁用时，它会完全从玩家视野中隐藏，并且所有交互都会被跳过。请注意，这些被禁用元素仍然存在于注册表中，只是在功能上不可用。

以下是所有直接实现 `FeatureElement` 系统的注册表完整列表：

- Item
- Block
- EntityType
- MenuType
- Potion
- MobEffect
- GameRule

### 标记元素 {#flagging-elements}

要将给定 `FeatureElement` 标记为需要你的特性标志，只需将它和任何其他期望标志传入对应注册方法：

- `Item`: `Item.Properties#requiredFeatures`
- `Block`: `BlockBehaviour.Properties#requiredFeatures`
- `EntityType`: `EntityType.Builder#requiredFeatures`
- `MenuType`: `MenuType#new`
- `Potion`: `Potion#requiredFeatures`
- `MobEffect`: `MobEffect#requiredFeatures`
- `GameRule`: `GameRule#new`

```java
// 这些元素只有在启用 'EXPERIMENTAL' 标志后才会可用

// Item
DeferredRegister.Items ITEMS = DeferredRegister.createItems("examplemod");
DeferredItem<Item> EXPERIMENTAL_ITEM = ITEMS.registerSimpleItem("experimental", props -> props
    .requiredFeatures(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
);

// Block
DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks("examplemod");
// 请注意，BlockBehaviour.Properties#ofFullCopy 和 BlockBehaviour.Properties#ofLegacyCopy 会复制 required features。
// 这意味着在 1.21.3 中，使用 BlockBehaviour.Properties.ofFullCopy(Blocks.PALE_OAK_WOOD) 会让你的方块需要 'WINTER_DROP' 标志。
DeferredBlock<Block> EXPERIMENTAL_BLOCK = BLOCKS.registerSimpleBlock("experimental", BlockBehaviour.Properties.of()
    .requiredFeatures(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
);

// BlockItem 比较特殊，它们的 required features 会从对应 Block 继承。
// 生成蛋及其对应 EntityType 也是如此。
DeferredItem<BlockItem> EXPERIMENTAL_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(EXPERIMENTAL_BLOCK);

// EntityType
DeferredRegister<EntityType<?>> ENTITY_TYPES = DeferredRegister.create(Registries.ENTITY_TYPE, "examplemod");
DeferredHolder<EntityType<?>, EntityType<ExperimentalEntity>> EXPERIMENTAL_ENTITY = ENTITY_TYPES.register("experimental", registryName -> EntityType.Builder.of(ExperimentalEntity::new, MobCategory.AMBIENT)
    .requiredFeatures(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
    .build(ResourceKey.create(Registries.ENTITY_TYPE, registryName))
);

// MenuType
DeferredRegister<MenuType<?>> MENU_TYPES = DeferredRegister.create(Registries.MENU, "examplemod");
DeferredHolder<MenuType<?>, MenuType<ExperimentalMenu>> EXPERIMENTAL_MENU = MENU_TYPES.register("experimental", () -> new MenuType<>(
    // 使用原版的 MenuSupplier：
    // 当你的菜单在 `player.openMenu` 期间不编码复杂数据时使用。示例：
    // (windowId, inventory) -> new ExperimentalMenu(windowId, inventory),

    // 使用 NeoForge 的 IContainerFactory：
    // 当你想读取 `player.openMenu` 期间编码的复杂数据时使用。
    // 这里的转换很重要，因为 `MenuType` 明确期望一个 `MenuSupplier`。
    (IContainerFactory<ExperimentalMenu>) (windowId, inventory, buffer) -> new ExperimentalMenu(windowId, inventory, buffer),

    FeatureFlagSet.of(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
));

// MobEffect
DeferredRegister<MobEffect> MOB_EFFECTS = DeferredRegister.create(Registries.MOB_EFFECT, "examplemod");
DeferredHolder<MobEffect, ExperimentalMobEffect> EXPERIMENTAL_MOB_EEFECT = MOB_EFFECTS.register("experimental", registryName -> new ExperimentalMobEffect(MobEffectCategory.NEUTRAL, CommonColors.WHITE)
    .requiredFeatures(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
);

// Potion
DeferredRegister<Potion> POTIONS = DeferredRegister.create(Registries.POTION, "examplemod");
DeferredHolder<Potion, ExperimentalPotion> EXPERIMENTAL_POTION = POTIONS.register("experimental", registryName -> new ExperimentalPotion(registryName.toString(), new MobEffectInstance(EXPERIMENTAL_MOB_EEFECT))
    .requiredFeatures(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
);

// GameRule
DeferredRegister<GameRule> GAME_RULES = DefeferredRegister.create(Registries.GAME_RULE, "examplemod");
DeferredHolder<GameRule, GameRule> EXPERIMENTAL_GAME_RULE = GAME_RULES.register("experimental", registryName -> new GameRule(
    GameRuleCategory.MISC, GameRuleType.BOOL, BoolArgumentType.bool(), GameRuleTypeVisitor::visitBoolean, Codec.BOOL, bool -> bool ? 1 : 0, false,
    FeatureFlagSet.of(EXPERIMENTAL) // 标记为需要 'EXPERIMENTAL' 标志
));
```

### 验证启用状态 {#validating-enabled-status}

要验证特性是否应启用，必须先获取已启用特性的集合。这可以通过多种方式完成，但常见且推荐的方法是 `LevelReader#enabledFeatures`。

```java
level.enabledFeatures(); // 来自 'LevelReader' 实例
entity.level().enabledFeatures(); // 来自 'Entity' 实例

// 客户端侧
minecraft.getConnection().enabledFeatures();

// 服务器侧
server.getWorldData().enabledFeatures();
```

要验证任意 `FeatureFlagSet` 是否已启用，可以将已启用特性传给 `FeatureFlagSet#isSubsetOf`；要验证特定 `FeatureElement` 是否已启用，可以调用 `FeatureElement#isEnabled`。

:::note
`ItemStack` 有一个特殊的 `isItemEnabled(FeatureFlagSet)` 方法。这是为了让空堆叠即使在背后 `Item` 的必需特性与已启用特性不匹配时，也被视为已启用。建议尽可能优先使用此方法，而不是 `Item#isEnabled`。
:::

```java
requiredFeatures.isSubsetOf(enabledFeatures);
featureElement.isEnabled(enabledFeatures);
itemStack.isItemEnabled(enabledFeatures);
```

## 特性包 {#feature-packs}

_另请参阅：[资源包](../resources/index.md#assets)、[数据包](../resources/index.md#data) 和 [Pack.mcmeta](../resources/index.md#packmcmeta)_

特性包是一种 pack，它不仅加载资源和/或数据，还能够启用给定的一组特性标志。这些标志定义在该 pack 根目录的 `pack.mcmeta` JSON 文件中，格式如下：

:::note
此文件不同于你的模组 `resources/` 目录中的文件。此文件定义一个全新的特性包，因此必须位于自己的文件夹中。
:::

```json5
{
    "features": {
        "enabled": [
            // 要启用的特性标志的 Identifier
            // 必须是有效的已注册标志
            "examplemod:experimental"
        ]
    },
    "pack": { /*...*/ }
}
```

用户有几种方式可以获得特性包，即从外部来源以数据包形式安装，或下载包含内置特性包的模组。两者随后都需要根据[物理侧](../concepts/sides.md)以不同方式安装。

### 内置 {#built-in}

内置 pack 会与你的模组一起打包，并通过 `AddPackFindersEvent` 事件提供给游戏。

```java
@SubscribeEvent // 在模组事件总线上
public static void addFeaturePacks(final AddPackFindersEvent event) {
    event.addPackFinders(
            // 相对于你的模组 'resources' 的路径，指向此 pack
            // 注意，这也会使用以下格式定义你的 pack id：
            // mod/<namespace>:<path>，例如 `mod/examplemod:data/examplemod/datapacks/experimental`
            Identifier.fromNamespaceAndPath("examplemod", "data/examplemod/datapacks/experimental"),

            // 此 pack 中包含哪类资源
            // 对于带有客户端 assets 的 pack（资源包）使用 'CLIENT_RESOURCES'
            // 对于带有服务器数据的 pack（数据包）使用 'SERVER_DATA'
            PackType.SERVER_DATA,

            // 实验界面中显示的名称
            Component.literal("ExampleMod: Experiments"),

            // 为了让此 pack 加载并启用特性标志，这里必须是 'FEATURE'，
            // 其他任何 PackSource 类型在这里都无效
            PackSource.FEATURE,

            // 如果为 true，pack 将始终处于活动状态且无法禁用；对于特性包应始终为 false
            false,

            // 从此 pack 加载资源的优先级
            // 'TOP' 表示此 pack 优先于其他 pack
            // 'BOTTOM' 表示其他 pack 优先于此 pack
            Pack.Position.TOP
    );
}
```

#### 在单人游戏中启用 {#enabling-in-singleplayer}

1. 创建新世界。
2. 导航到 Experiments 界面。
3. 启用想要的 pack。
4. 点击 `Done` 确认更改。

#### 在多人游戏中启用 {#enabling-in-multiplayer}

1. 打开服务器的 `server.properties` 文件。
2. 将特性包 id 添加到 `initial-enabled-packs`，各 pack 之间用 `,` 分隔。pack id 在注册 pack finder 时定义，如上所示。

### 外部 {#external}

外部 pack 会以数据包形式提供给用户。

#### 在单人游戏中安装 {#installation-in-singleplayer}

1. 创建新世界。
2. 导航到数据包选择界面。
3. 将数据包 zip 文件拖放到游戏窗口中。
4. 将新出现的数据包移动到 `Selected` pack 列表。
5. 点击 `Done` 确认更改。

游戏现在会警告你任何新选中的实验性特性、潜在 bug、问题和崩溃。你可以点击 `Proceed` 确认这些更改，或点击 `Details` 查看所有已选 pack 以及它们会启用哪些特性的详细列表。

:::note
外部特性包不会显示在 Experiments 界面中。Experiments 界面只会显示内置特性包。

启用外部特性包后若要禁用它们，请返回数据包界面，并将外部 pack 从 `Selected` 移回 `Available`。
:::

#### 在多人游戏中安装 {#installation-in-multiplayer}

特性包只能在初始创建世界期间启用，一旦启用就无法禁用。

1. 创建目录 `./world/datapacks`
2. 将数据包 zip 文件上传到新创建的目录中
3. 打开服务器的 `server.properties` 文件
4. 将数据包 zip 文件名（不含 `.zip`）添加到 `initial-enabled-packs`（各 pack 之间用 `,` 分隔）
   - 示例：zip `examplemod-experimental.zip` 会像这样添加：`initial-enabled-packs=vanilla,examplemod-experimental`

### 数据生成 {#data-generation}

_另请参阅：[数据生成](../resources/index.md#data-generation)_

特性包可以在常规模组数据生成期间生成。它最适合与内置 pack 结合使用，但也可以将生成结果压缩并作为外部 pack 分享。只选择其中一种即可，也就是说，不要既把它作为外部 pack 提供，又把它作为内置 pack 打包。

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(final GatherDataEvent.Client event) {
    DataGenerator generator = event.getGenerator();

    // 要生成特性包，必须先为目标 pack 获取一个 pack generator 实例。
    // generator.getBuiltinDatapack(<shouldGenerate>, <namespace>, <path>);
    // 这会将特性包生成到以下路径：
    // ./data/<namespace>/datapacks/<path>
    PackGenerator featurePack = generator.getBuiltinDatapack(true, "examplemod", "experimental");

    // 注册一个 provider，用于生成 `pack.mcmeta` 文件。
    featurePack.addProvider(output -> PackMetadataGenerator.forFeaturePack(
            output,

            // 实验界面中显示的描述
            Component.literal("Enabled experimental features for ExampleMod"),

            // 此 pack 应启用的一组特性标志
            FeatureFlagSet.of(EXPERIMENTAL)
    ));

    // 注册额外 provider（配方、战利品表）到 `featurePack`，以便将任何生成资源写入此 pack，而不是根 pack。
}
```
