# 全局战利品修改器生成 {#global-loot-modifier-generation}

模组可以通过继承 `GlobalLootModifierProvider` 并实现 `#start` 来生成[全局战利品修改器（GLM）][glm]。每个 GLM 都可以通过调用 `#add` 添加并生成，调用时指定修改器名称、要序列化的[修改器实例][instance]，以及一个可选的[条件][conditions]列表，用于决定该 GLM 是否应被加载。实现后，provider 必须被[添加][datagen]到 `DataGenerator`。

```java
@SubscribeEvent // 在模组事件总线上
public static void gatherData(GatherDataEvent event) {
    event.getGenerator().addProvider(
        // 告诉生成器仅在生成服务器数据时运行
        event.includeServer(),
        output -> new MyGlobalLootModifierProvider(output, event.getLookupProvider(), MOD_ID)
    );
}

// 在某个 GlobalLootModifierProvider#start 中
this.add("example_modifier",
    new ExampleModifier(
        new LootItemCondition[] {
            WeatherCheck.weather().setRaining(true).build() // 下雨时执行
        },
        "val1",
        10,
        Items.DIRT
    ),
    // 如果此物品存在且已注册，则会加载该 GLM
    new ItemExistsCondition("other_mod", "other_mod_item")
);
```

[glm]: ../resources/server/glm.md
[conditions]: ../resources/server/conditional.md
[instance]: ../resources/server/glm.md#igloballootmodifier
[datagen]: ../resources/index.md#data-generation
