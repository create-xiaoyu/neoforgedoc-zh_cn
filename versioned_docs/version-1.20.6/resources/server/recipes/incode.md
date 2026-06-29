# 非数据包配方 {#non-datapack-recipes}

并非所有配方都足够简单，也并非都已迁移到数据驱动配方。有些子系统仍需要在代码库中打补丁，才能支持添加新配方。

## 酿造配方 {#brewing-recipes}

酿造是少数仍存在于代码中的配方之一。酿造配方会作为 `PotionBrewing` 中引导流程的一部分添加，用于容器、容器配方和药水混合。为了扩展现有系统，NeoForge 允许通过监听 `RegisterBrewingRecipesEvent` 来添加酿造配方。

原版提供的方法可以接收简单的 `Holder<Potion>` 和 `Item` 来创建另一个 `Holder<Potion>`，也可以接收两个容器 `Item` 来创建新的容器 `Item`。NeoForge 提供了一个接收输入 Ingredient、催化剂 Ingredient 和物品栈输出的实现。也可以提供 `IBrewingRecipe` 实例，以获得更灵活的实现。

### IBrewingRecipe {#ibrewingrecipe}

`IBrewingRecipe` 是一个伪 [`Recipe`][recipe] 接口，用于检查输入和催化剂是否有效，并在有效时提供对应输出。这分别通过 `#isInput`、`#isIngredient` 和 `#getOutput` 提供。输出方法可以访问输入和催化剂物品栈来构建结果。

:::caution
在 `ItemStack` 之间复制数据时，请确保使用各自的 `#copy` 方法创建唯一实例。
:::

## 铁砧配方 {#anvil-recipes}

铁砧负责接收一个受损输入，并在给定某种材料或类似输入时，移除输入结果上的一部分损伤。因此，它的系统并不容易数据驱动。不过，由于铁砧配方本质上是在玩家拥有所需经验等级时，“某个输入加若干材料等于某个输出”，因此可以通过 `AnvilUpdateEvent` 修改它，创建一个伪配方系统。该事件接收输入和材料，并允许模组开发者指定输出、经验等级消耗，以及输出需要使用的材料数量。该事件也可以通过[取消][cancel]来阻止任何输出。

```java
// 检查左侧和右侧物品是否正确
// 为 true 时，设置输出、经验等级消耗和材料数量
@SubscribeEvent // 在游戏事件总线上
public static void updateAnvil(AnvilUpdateEvent event) {
    if (event.getLeft().is(...) && event.getRight().is(...)) {
        event.setOutput(...);
        event.setCost(...);
        event.setMaterialCost(...);
    }
}
```

该更新事件必须[附加][attached]到 NeoForge 事件总线。

## 织布机配方 {#loom-recipes}

织布机负责把染料和图案（来自织布机或来自物品）应用到旗帜上。虽然旗帜和染料必须分别是 `BannerItem` 或 `DyeItem`，但可以创建自定义图案并在织布机中应用。旗帜图案可以通过[注册][registering] `BannerPattern` 创建。

:::caution
位于 `minecraft:no_item_required` 标签中的 `BannerPattern` 会作为织布机中的选项出现。不在该标签中的图案必须拥有配套的 `BannerPatternItem`，并通过关联标签提供。
:::

```java
private static final DeferredRegister<BannerPattern> REGISTER = DeferredRegister.create(Registries.BANNER_PATTERN, "examplemod");

// 接收要通过网络发送的图案名称
public static final BannerPattern EXAMPLE_PATTERN = REGISTER.register("example_pattern", () -> new BannerPattern(
    // 会在 assets/examplemod/textures/entity/banner/example_pattern.png 中查找图案纹理
    new ResourceLocation("examplemod", "example_pattern"),
    // 图案文本的翻译键
    "block.examplemod.banner.example_pattern"
));
```

[recipe]: ./custom.md#recipe
[cancel]: ../../../concepts/events.md#cancellable-events
[attached]: ../../../concepts/events.md#registering-an-event-handler
[registering]: ../../../concepts/registries.md
