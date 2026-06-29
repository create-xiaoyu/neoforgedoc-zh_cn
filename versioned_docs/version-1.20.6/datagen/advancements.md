# 进度生成 {#advancement-generation}

模组可以通过构造新的 `AdvancementProvider` 并提供 `AdvancementSubProvider` 来生成[进度][advancements]。进度既可以手动创建并供应，也可以为了方便而用 `Advancement.Builder` 创建。provider 必须被[添加][datagen]到 `DataGenerator`。

:::note
NeoForge 为 `AdvancementProvider` 提供了一个扩展：`net.neoforged.neoforge.common.data.AdvancementProvider`，它能更好地集成进度生成。因此，本文会使用 `net.neoforged.neoforge.common.data.AdvancementProvider` 以及子 provider 接口 `AdvancementProvider.AdvancementGenerator`。
:::

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(
        // 告诉生成器仅在生成服务器数据时运行
        event.includeServer(),
        output -> new AdvancementProvider(
            output,
            event.getLookupProvider(),
            event.getExistingFileHelper(),
            // 生成进度的子 provider
            List.of(subProvider1, subProvider2, /*...*/)
        )
    );
}
```

## `AdvancementProvider.AdvancementGenerator` {#advancementprovideradvancementgenerator}

`AdvancementProvider.AdvancementGenerator` 负责生成进度，其中包含一个方法，接收注册表 lookup、writer（`Consumer<Advancement>`）以及 existing file helper。

```java
// 在 AdvancementProvider$AdvancementGenerator 的某个子类中，或作为 lambda 引用

@Override
public void generate(HolderLookup.Provider registries, Consumer<Advancement> writer, ExistingFileHelper existingFileHelper) {
    // 在这里构建进度
}
```

## `Advancement.Builder` {#advancementbuilder}

`Advancement.Builder` 是用于创建待生成 `Advancement` 的便捷实现。它允许定义父进度、显示信息、完成进度时的奖励，以及解锁进度的要求。创建 `Advancement` 只需要指定要求。

虽然并非必需，但有一些方法很重要：

方法 | 描述
:---: | :---
`parent` | 设置该进度直接关联的父进度。可以指定进度的 `ResourceLocation`，如果该进度由模组作者生成，也可以指定进度本身。
`display` | 设置显示到聊天、toast 和进度界面的信息。
`rewards` | 设置完成该进度时获得的奖励。
`addCriterion` | 添加解锁该进度的条件。
`requirements` | 指定条件是必须全部返回 true，还是至少一个返回 true。另有一个重载可用于混合搭配这些操作。

当 `Advancement.Builder` 准备好构建时，应调用 `IAdvancementBuilderExtension#save` 方法。该方法接收 writer、进度的注册名，以及用于检查提供的父进度是否存在的 file helper。

```java
// 在某个 AdvancementProvider.AdvancementGenerator#generate(registries, writer, existingFileHelper) 中
Advancement example = Advancement.Builder.advancement()
    .addCriterion("example_criterion", triggerInstance) // 进度如何解锁
    .save(writer, name, existingFileHelper); // 向构建器添加数据
```

[advancements]: ../resources/server/advancements.md
[datagen]: ../resources/index.md#data-generation
[conditional]: ../resources/server/conditional.md
