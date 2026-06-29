# 全局战利品修改器 {#global-loot-modifiers}

全局战利品修改器（Global Loot Modifier，GLM）是一种数据驱动的方法，用于处理对采集掉落物的修改，而不必覆盖几十到几百个原版战利品表；它也能处理需要与其他 mod 的战利品表交互、但又不知道哪些 mod 可能已加载的效果。全局战利品修改器还会像标签一样叠加，而不是“最后加载者获胜”。

## 注册全局战利品修改器 {#registering-a-global-loot-modifier}

你需要 4 样东西：

1. 创建一个 `global_loot_modifiers.json`。
    - 它会告知 NeoForge 你的修改器，并且工作方式类似[标签][tags]。
2. 一个表示你的修改器的序列化 JSON。
    - 它会包含修改相关的全部数据，并允许数据包调整你的效果。
3. 一个扩展 `IGlobalLootModifier` 的类。
    - 让修改器实际工作的操作代码。大多数模组开发者可以扩展 `LootModifier`，因为它提供了基础功能。
4. 最后，一个用于编码和解码你的操作类的 map codec。
    - 它需要被[注册][registered]。

## `global_loot_modifiers.json` 文件 {#the-global-loot-modifiers-json}

`global_loot_modifiers.json` 表示所有要加载到游戏中的战利品修改器。此文件**必须**放在 `data/neoforge/loot_modifiers/global_loot_modifiers.json` 内。

:::danger
`global_loot_modifiers.json` 只会在 `neoforge` 命名空间中读取。如果该文件位于 mod 自己的命名空间下，它会被忽略。
:::

`entries` 是将被加载的修改器的*有序列表*。指定的 [ResourceLocation][resloc] 指向其位于 `data/<namespace>/loot_modifiers/<path>.json` 中的关联条目。这主要与数据包作者有关，用于解决来自不同 mod 的修改器之间的冲突。

当 `replace` 为 `true` 时，行为会从把战利品修改器追加到全局列表，改为完全替换全局列表条目。为了兼容其他 mod 实现，模组开发者通常应使用 `false`。数据包作者可能会用 `true` 指定自己的覆盖。

```json5
{
    "replace": false, // 必须存在
    "entries": [
        // 表示 'data/examplemod/loot_modifiers/example_glm.json' 中的战利品修改器
        "examplemod:example_glm",
        "examplemod:example_glm2"
        // ...
    ]
}
```

## 序列化 JSON {#the-serialized-json}

此文件包含与你的修改器相关的所有潜在变量，包括在修改任何战利品之前必须满足的条件。尽量避免硬编码值，以便数据包作者可以按需调整平衡。

`type` 表示用于读取关联 JSON 文件的 [codec][codec] 的注册名。它必须始终存在。

`conditions` 应表示此修改器激活所需的战利品表条件。条件应避免硬编码，以便数据包创建者尽可能灵活地调整判定标准。它也必须始终存在。

:::caution
虽然 `conditions` 应表示修改器激活所需的内容，但这只在使用 NeoForge 捆绑类时成立。如果使用 `LootModifier` 作为子类，所有条件都会一起执行 **AND**，并据此检查是否应应用修改器。
:::

还可以指定序列化器读取并由修改器定义的任何其他属性。

```json5
// 位于 data/examplemod/loot_modifiers/example_glm.json 中
{
    "type": "examplemod:example_loot_modifier",
    "conditions": [
        // 普通战利品表条件
        // ...
    ],
    "prop1": "val1",
    "prop2": 10,
    "prop3": "minecraft:dirt"
}
```

## `IGlobalLootModifier` {#igloballootmodifier}

若要提供全局战利品修改器指定的功能，必须指定一个 `IGlobalLootModifier` 实现。每次序列化器从 JSON 解码信息并将其提供给该对象时，都会生成这些实例。

创建新修改器需要定义两个方法：`#apply` 和 `#codec`。`#apply` 接收将要生成的当前战利品，以及上下文信息，例如当前关卡或额外定义的参数。它返回要生成的掉落物列表。

:::info
任意一个修改器返回的掉落物列表都会按注册顺序传入其他修改器。因此，被修改后的战利品还可以再次被另一个战利品修改器修改。
:::

`#codec` 返回已注册的 [map codec][codec]，用于将修改器编码到 JSON 或从 JSON 解码。

### `LootModifier` 子类 {#the-lootmodifier-subclass}

`LootModifier` 是 `IGlobalLootModifier` 的一个抽象实现，提供了大多数模组开发者可以轻松扩展和实现的基础功能。它通过定义 `#apply` 方法来检查条件并决定是否修改生成的战利品，从而扩展了现有接口。

子类实现中有两点需要注意：构造器必须接收一个 `LootItemCondition` 数组，以及 `#doApply` 方法。

`LootItemCondition` 数组定义了在战利品可被修改前必须为 true 的条件列表。提供的条件会一起执行 **AND**，也就是说所有条件都必须为 true。

`#doApply` 方法的工作方式与 `#apply` 相同，只是它只会在所有条件都返回 true 后执行。

```java
public class ExampleModifier extends LootModifier {

    public ExampleModifier(LootItemCondition[] conditionsIn, String prop1, int prop2, Item prop3) {
        super(conditionsIn);
        // 存储其余参数
    }

    @NotNull
    @Override
    protected ObjectArrayList<ItemStack> doApply(ObjectArrayList<ItemStack> generatedLoot, LootContext context) {
        // 修改战利品并返回新的掉落物
    }

    @Override
    public MapCodec<? extends IGlobalLootModifier> codec() {
        // 返回用于编码和解码此修改器的 codec
        return EXAMPLE_MODIFIER_MAP_CODEC.get();
    }
}
```

## 战利品修改器 Map Codec {#the-loot-modifier-map-codec}

JSON 与 `IGlobalLootModifier` 实例之间的连接器是 [`MapCodec<T>`][codecdef]，其中 `T` 表示要使用的 `IGlobalLootModifier` 类型。

为了方便使用，NeoForge 提供了一个战利品条件 codec，可以通过 `LootModifier#codecStart` 轻松添加到类似 record 的 codec 中。它用于关联战利品修改器的[数据生成][datagen]。

```java
// 对于某个 DeferredRegister<MapCodec<? extends IGlobalLootModifier>> REGISTRAR
public static final Supplier<MapCodec<ExampleModifier>> EXAMPLE_MODIFIER_MAP_CODEC = REGISTRAR.register("example_codec", () ->
    RecordCodecBuilder.mapCodec(
        inst -> LootModifier.codecStart(inst).and(
            inst.group(
                Codec.STRING.fieldOf("prop1").forGetter(m -> m.prop1),
                Codec.INT.fieldOf("prop2").forGetter(m -> m.prop2),
                BuiltInRegistries.ITEM.byNameCodec().fieldOf("prop3").forGetter(m -> m.prop3)
            )
        ).apply(inst, ExampleModifier::new)
    )
);
```

可以在 NeoForge Git 仓库中找到[示例][examples]，其中包括精准采集和烧炼效果。

[tags]: ./tags.md
[resloc]: ../../misc/resourcelocation.md
[codec]: #the-loot-modifier-map-codec
[registered]: ../../concepts/registries.md#methods-for-registering
[codecdef]: ../../datastorage/codecs.md
[datagen]: ../../datagen/glm.md
[examples]: https://github.com/neoforged/NeoForge/blob/1.20.x/tests/src/main/java/net/neoforged/neoforge/debug/loot/GlobalLootModifiersTest.java
