# 战利品表生成 {#loot-table-generation}

模组可以通过构造新的 `LootTableProvider` 并提供 `LootTableProvider.SubProviderEntry` 来生成[战利品表][loottable]。该 provider 必须被[添加][datagen]到 `DataGenerator`。

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(
        // 告诉生成器仅在生成服务器数据时运行
        event.includeServer(),
        output -> new LootTableProvider(
            output,
            // 指定必须生成的表的注册名，也可以留空
            Collections.emptySet(),
            // 生成战利品的子 provider
            List.of(subProvider1, subProvider2, /*...*/),
            event.getLookupProvider()
        )
    );
}
```

## `LootTableSubProvider` {#loottablesubprovider}

每个 `LootTableProvider.SubProviderEntry` 都接收一个提供的 `LootTableSubProvider`，该 provider 会为给定的 `LootContextParamSet` 生成战利品表。`LootTableSubProvider` 包含一个方法，该方法接收 lookup provider 和 writer（`BiConsumer<ResourceKey<LootTable>, LootTable.Builder>`）来生成表。

```java
public class ExampleSubProvider implements LootTableSubProvider {

  // 用于为包装的 Supplier 创建工厂方法
  public ExampleSubProvider() {}

  // 用于生成战利品表的方法
  @Override
  public void generate(HolderLookup.Provider lookupProvider, BiConsumer<ResourceKey<LootTable>, LootTable.Builder> writer) {
    // 在这里通过调用 writer#accept 生成战利品表
  }
}
```

随后可以把该表添加到 `LootTableProvider#getTables`，并用于任何可用的 `LootContextParamSet`：

```java
// 在传给 LootTableProvider 构造器的列表中
new LootTableProvider.SubProviderEntry(
  ExampleSubProvider::new,
  // 'empty' 参数集的战利品表生成器
  LootContextParamSets.EMPTY
)
```

### `BlockLootSubProvider` 与 `EntityLootSubProvider` 子类 {#blocklootsubprovider-and-entitylootsubprovider-subclasses}

对于 `LootContextParamSets#BLOCK` 和 `#ENTITY`，存在特殊类型（分别是 `BlockLootSubProvider` 和 `EntityLootSubProvider`），它们提供额外辅助方法，用于创建并验证战利品表是否存在。

`BlockLootSubProvider` 的构造器接收一个防爆物品列表，用于决定方块被爆炸破坏时是否可以生成战利品表；还接收一个 `FeatureFlagSet`，用于决定该方块是否启用，从而为其生成战利品表。可选地，也可以提供一个包含初始方块战利品表的映射。

```java
// 在某个 BlockLootSubProvider 子类中
public MyBlockLootSubProvider() {
  super(Collections.emptySet(), FeatureFlags.REGISTRY.allFlags());
}
```

`EntityLootSubProvider` 的构造器接收一个 `FeatureFlagSet`，用于决定实体类型是否启用，从而为其生成战利品表。也可以指定一个可选的 `FeatureFlagSet`，用于决定哪些实体类型必须拥有要生成的战利品表。

```java
// 在某个 EntityLootSubProvider 子类中
public MyEntityLootSubProvider() {
  super(FeatureFlags.REGISTRY.allFlags());
}
```

要使用它们，必须分别向 `BlockLootSubProvider#getKnownBlocks` 和 `EntityLootSubProvider#getKnownEntityTypes` 提供所有已注册对象。这些方法用于确保 iterable 中的所有对象都有战利品表。

:::tip
如果使用 `DeferredRegister` 注册模组对象，则可以通过 `DeferredRegister#getEntries` 向 `#getKnown*` 方法提供条目：

```java
// 在某个 DeferredRegister BLOCK_REGISTRAR 对应的 BlockLootSubProvider 子类中
@Override
protected Iterable<Block> getKnownBlocks() {
  return BLOCK_REGISTRAR.getEntries() // 获取所有已注册条目
    .stream() // 流式处理包装对象
    .map(Holder::value) // 如果可用，获取该对象
    .toList(); // 创建 iterable
}
```
:::

战利品表本身可以通过实现 `#generate` 方法添加。

```java
// 在某个 BlockLootSubProvider 子类中
@Override
public void generate() {
  // 在这里添加战利品表
}
```

## 战利品表构建器 {#loot-table-builders}

要生成战利品表，它们会作为 `LootTable.Builder` 被 `LootTableSubProvider` 接收。之后，指定的 `LootContextParamSet` 会在 `LootTableProvider.SubProviderEntry` 中设置，并通过 `#build` 构建。在构建之前，构建器可以指定条目、条件和修改器，它们会影响战利品表的工作方式。

:::note
战利品表的功能非常广泛，本文档不会完整覆盖它。这里会改为简要说明每个组件。每个组件的具体子类型可以使用 IDE 查找。它们的实现留给读者练习。
:::

### LootTable

战利品表是基础对象，可以使用 `LootTable#lootTable` 转换为所需的 `LootTable.Builder`。战利品表可以使用按指定顺序应用的池列表（通过 `#withPool`）构建，也可以通过函数（通过 `#apply`）修改这些池的结果物品。还可以指定特定的随机序列实例（通过 `#setRandomSequence`）。

### LootPool

战利品池表示要执行操作的组，并可以使用 `LootPool#lootPool` 生成 `LootPool.Builder`。每个战利品池可以指定条目（通过 `#add`）来定义池中的操作，指定条件（通过 `#when`）来定义池中的操作是否应执行，并指定函数（通过 `#apply`）来修改条目的结果物品。每个池可以按指定次数执行（通过 `#setRolls`）。此外，也可以指定额外执行次数（通过 `#setBonusRolls`），该次数会受执行者的幸运影响。

### LootPoolEntryContainer

战利品条目定义被选中时发生的操作，通常用于生成物品。每个条目都有一个关联的、已[注册][registered]的 `LootPoolEntryType`。它们也有各自关联的构建器，这些构建器是 `LootPoolEntryContainer.Builder` 的子类型。多个条目可以同时执行（通过 `#append`），也可以按顺序执行直到其中一个失败（通过 `#then`）。此外，条目还可以在失败时默认使用另一个条目（通过 `#otherwise`）。

### LootItemCondition

战利品条件定义执行某些操作所需满足的要求。每个条件都有一个关联的、已[注册][registered]的 `LootItemConditionType`。它们也有各自关联的构建器，这些构建器是 `LootItemCondition.Builder` 的子类型。战利品条件可以指定为所有条件都必须返回 true（通过 `#and`，这是默认行为），或至少一个条件必须返回 true（通过 `#or`）。此外，也可以反转条件的输出结果（通过 `#invert`）。

### LootItemFunction

战利品函数会在把结果传递给输出之前修改一次执行的结果。每个函数都有一个关联的、已[注册][registered]的 `LootItemFunctionType`。它们也有各自关联的构建器，这些构建器是 `LootItemFunction.Builder` 的子类型。

#### NbtProvider

NBT provider 是由 `CopyCustomDataFunction` 定义的一种特殊函数。它们定义从哪里拉取标签信息。每个 provider 都有一个关联的、已[注册][registered]的 `LootNbtProviderType`。

### NumberProvider

数字 provider 决定战利品池执行多少次。每个 provider 都有一个关联的、已[注册][registered]的 `LootNumberProviderType`。

#### ScoreboardNameProvider

计分板 provider 是由 `ScoreboardValue` 定义的一种特殊数字 provider。它们定义要从哪个计分板名称拉取要执行的抽取次数。每个 provider 都有一个关联的、已[注册][registered]的 `LootScoreProviderType`。

[loottable]: ../resources/server/loottables.md
[datagen]: ../resources/index.md#data-generation
[registered]: ../concepts/registries.md
