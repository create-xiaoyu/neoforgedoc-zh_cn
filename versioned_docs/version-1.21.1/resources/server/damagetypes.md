# 伤害类型与伤害源

伤害类型表示正在对[实体][entity]施加哪一种伤害：物理伤害、火焰伤害、溺水伤害、魔法伤害、虚空伤害等。伤害类型的区分用于各种免疫（例如烈焰人不会受到火焰伤害）、附魔（例如爆炸保护只会防护爆炸伤害），以及更多用例。

可以说，伤害类型是伤害源的模板。换句话说，伤害源可以看作伤害类型的实例。伤害类型在代码中以 [`ResourceKey`][rk] 存在，但它们的所有属性都在数据包中定义。另一方面，伤害源会由游戏按需创建，基于数据包文件中的值。它们可以保存额外上下文，例如攻击实体。

## 创建伤害类型

首先，你需要创建自己的 `DamageType`。`DamageType` 是[数据包注册表][dr]，因此新的 `DamageType` 不是在代码中注册，而是在添加对应文件时自动注册。不过，我们仍然需要提供一个让代码获取伤害源的入口。我们通过指定[资源键][rk]做到这一点：

```java
public static final ResourceKey<DamageType> EXAMPLE_DAMAGE =
        ResourceKey.create(Registries.DAMAGE_TYPE, Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "example"));
```

现在我们可以从代码引用它了，接下来在数据文件中指定一些属性。我们的数据文件位于 `data/examplemod/damage_type/example.json`（把 `examplemod` 和 `example` 替换为 mod id 和资源位置名称），并包含以下内容：

```json5
{
    // 伤害类型的死亡消息 id。完整死亡消息翻译键会是
    // "death.attack.examplemod.example"（其中 mod id 和名称替换为你的值）。
    "message_id": "examplemod.example",
    // 此伤害类型的伤害数值是否随难度缩放。有效原版值为：
    // - "never"：任意难度下伤害值保持不变。常用于玩家造成的伤害类型。
    // - "when_caused_by_living_non_player"：如果伤害由某种生物实体造成，
    //   包括间接造成（例如骷髅射出的箭），且该实体不是玩家，则伤害值会缩放。
    // - "always"：伤害值始终缩放。常用于类似爆炸的伤害。
    "scaling": "when_caused_by_living_non_player",
    // 受到此类伤害时造成的饥饿消耗量。
    "exhaustion": 0.1,
    // 受到此类伤害时应用的伤害效果（目前只有音效）。可选。
    // 有效原版值为 "hurt"（默认）、"thorns"、"drowning"、"burning"、"poking" 和 "freezing"。
    "effects": "hurt",
    // 死亡消息类型。决定死亡消息如何构建。可选。
    // 有效原版值为 "default"（默认）、"fall_variants" 和 "intentional_game_design"。
    "death_message_type": "default"
}
```

:::tip
`scaling`、`effects` 和 `death_message_type` 字段分别由枚举 `DamageScaling`、`DamageEffects` 和 `DeathMessageType` 在内部控制。如有需要，可以[扩展][extenum]这些枚举以添加自定义值。
:::

原版伤害类型也使用同一格式，包开发者可以在需要时修改这些值。
 
## 创建并使用伤害源 {#creating-and-using-damage-sources}

`DamageSource` 通常会在调用 [`Entity#hurt`][entityhurt] 时即时创建。注意，由于伤害类型是[数据包注册表][dr]，你需要 `RegistryAccess` 来查询它们，可通过 `Level#registryAccess` 获取。若要创建 `DamageSource`，用最多四个参数调用 `DamageSource` 构造函数：

```java
DamageSource damageSource = new DamageSource(
        // 要使用的伤害类型 holder。从注册表查询。这是唯一必需参数。
        registryAccess.lookupOrThrow(Registries.DAMAGE_TYPE).getOrThrow(EXAMPLE_DAMAGE),
        // 直接实体。例如，如果骷髅射中了你，骷髅是造成实体
        // （= 上面的参数），箭则是直接实体（= 此参数）。与造成实体类似，
        // 它并不总是适用，因此可为 null。可选，默认为 null。
        null,
        // 造成伤害的实体。它并不总是适用（例如掉出世界时），
        // 因此也可能为 null。可选，默认为 null。
        null,
        // 伤害源位置。很少使用，一个示例是 intentional game design
        //（= 下界床爆炸）。可为 null 且可选，默认为 null。
        null
);
```

:::warning
`DamageSources#source` 是 `new DamageSource` 的包装器，但它会交换第二和第三参数（直接实体和造成实体）。请确保把正确的值传给正确的参数。
:::

如果 `DamageSource` 完全没有实体或位置上下文，把它们缓存在字段中是合理的。对于确实有实体或位置上下文的 `DamageSource`，通常会添加辅助方法，如下：

```java
public static DamageSource exampleDamage(Entity causer) {
    return new DamageSource(
            causer.level().registryAccess().lookupOrThrow(Registries.DAMAGE_TYPE).getOrThrow(EXAMPLE_DAMAGE),
            causer);
}
```

:::tip
原版的 `DamageSource` 工厂可在 `DamageSources` 中找到，原版的 `DamageType` 资源键可在 `DamageTypes` 中找到。实体还拥有 `Entity#damageSources` 方法，它是获取 `DamageSources` 实例的便捷 getter。
:::

伤害源最首要的用例是 `Entity#hurt`。每当实体受到伤害时，都会调用此方法。若要用我们自己的伤害类型伤害实体，只需自己调用 `Entity#hurt`：

```java
// 第二个参数是伤害量，单位为半颗心。
entity.hurt(exampleDamage(player), 10);
```

其他伤害类型特定行为，例如无敌检查，通常通过伤害类型[标签][tags]运行。这些标签由 Minecraft 和 NeoForge 添加，分别位于 `DamageTypeTags` 和 `Tags.DamageTypes` 下。

## 数据生成 {#datagen}

_更多信息见[数据包注册表的数据生成][drdatagen]。_

伤害类型 JSON 文件可以通过 [datagen][datagen] 生成。由于伤害类型是数据包注册表，我们通过 `GatherDataEvent#createDatapackRegistryObjects` 添加一个 `DatapackBuiltinEntriesProvider`，并把我们的伤害类型放入 `RegistrySetBuilder`：

```java
// 在你的 datagen 类中
@SubscribeEvent // 位于 mod 事件总线
public static void onGatherData(GatherDataEvent.Client event) {
    event.createDatapackRegistryObjects(new RegistrySetBuilder()
        // 为伤害类型添加数据包内置条目提供器。如果这个 lambda 变长，
        // 出于可读性考虑，可能应该提取到单独方法中。
        .add(Registries.DAMAGE_TYPE, bootstrap -> {
            // 使用 new DamageType() 创建伤害类型的代码内表示。
            // 参数会按上文所示顺序映射到 JSON 文件的值。
            // 除 message id 和 exhaustion 值外，所有参数都是可选的。
            bootstrap.register(EXAMPLE_DAMAGE, new DamageType(EXAMPLE_DAMAGE.identifier(),
                DamageScaling.WHEN_CAUSED_BY_LIVING_NON_PLAYER,
                0.1f,
                DamageEffects.HURT,
                DeathMessageType.DEFAULT)
            )
        })
        // 如适用，为其他数据包条目添加数据包提供器。
        .add(...)
    );

    // ...
}
```

[datagen]: ../index.md#data-generation
[dr]: ../../concepts/registries.md#datapack-registries
[drdatagen]: ../../concepts/registries.md#data-generation-for-datapack-registries
[entity]: pathname:///docs/entities
[entityhurt]: pathname:///docs/entities#damaging-entities
[extenum]: ../../advanced/extensibleenums.md
[rk]: pathname:///docs/misc/identifier#resourcekeys
[tags]: tags.md
