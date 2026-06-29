---
sidebar_position: 2
---

# 数据组件

数据组件是映射中的键值对，用于在注册对象的 `Holder` 上存储数据。每一段数据，例如烟花爆炸或工具，都会作为实际对象存储在 holder 上，使这些值无需动态转换通用编码实例（例如 `CompoundTag`、`JsonElement`）就可以被查看和操作。

## `DataComponentType`

每个数据组件都有一个关联的 `DataComponentType<T>`，其中 `T` 是组件值类型。`DataComponentType` 表示一个键，用于引用存储的组件值，并附带一些 codec，用于按需处理磁盘和网络上的读写。

现有组件列表可以在 `DataComponents` 中找到。

### 创建自定义数据组件 {#creating-custom-data-components}

与 `DataComponentType` 关联的组件值必须实现 `hashCode` 和 `equals`，并且存储时应被视为**不可变**。

:::note
组件值可以很容易地用 record 实现。record 字段是不可变的，并且会实现 `hashCode` 和 `equals`。
:::

```java
// record 示例
public record ExampleRecord(int value1, boolean value2) {}

// class 示例
public class ExampleClass {

    private final int value1;
    // 可以是可变的，但使用时需要小心
    private boolean value2;

    public ExampleClass(int value1, boolean value2) {
        this.value1 = value1;
        this.value2 = value2;
    }

    @Override
    public int hashCode() {
        return Objects.hash(this.value1, this.value2);
    }

    @Override
    public boolean equals(Object obj) {
        if (obj == this) {
            return true;
        } else {
            return obj instanceof ExampleClass ex
                && this.value1 == ex.value1
                && this.value2 == ex.value2;
        }
    }
}
```

标准 `DataComponentType` 可以通过 `DataComponentType#builder` 创建，并使用 `DataComponentType.Builder#build` 构建。构建器包含四个设置：`persistent`、`networkSynchronized`、`cacheEncoding` 和 `ignoreSwapAnimation`。

`persistent` 指定用于将组件值读写到磁盘的 [`Codec`][codec]。`networkSynchronized` 指定用于在网络上读写组件的 `StreamCodec`。如果未指定 `networkSynchronized`，则会包装并使用 `persistent` 中提供的 `Codec` 作为 [`StreamCodec`][streamcodec]。

:::warning
构建器中必须提供 `persistent` 或 `networkSynchronized` 之一；否则会抛出 `NullPointerException`。如果不应通过网络发送任何数据，则把 `networkSynchronized` 设置为 `StreamCodec#unit`，并提供默认组件值。
:::

`cacheEncoding` 会缓存 `Codec` 的编码结果，使得后续编码在组件值未变化时使用缓存值。只有当组件值预计很少变化或永远不变时，才应使用它。

如果物品拥有该组件，`ignoreSwapAnimation` 会取消交换动画。如果未设置，动画仍可能根据客户端物品属性被取消。

`DataComponentType` 是注册对象，必须被[注册][registered]。

```java
// 使用 ExampleRecord(int, boolean)
// 下面只应使用一个 Codec 和/或 StreamCodec
// 为示例提供了多个

// 基础 codec
public static final Codec<ExampleRecord> BASIC_CODEC = RecordCodecBuilder.create(instance ->
    instance.group(
        Codec.INT.fieldOf("value1").forGetter(ExampleRecord::value1),
        Codec.BOOL.fieldOf("value2").forGetter(ExampleRecord::value2)
    ).apply(instance, ExampleRecord::new)
);
public static final StreamCodec<ByteBuf, ExampleRecord> BASIC_STREAM_CODEC = StreamCodec.composite(
    ByteBufCodecs.INT, ExampleRecord::value1,
    ByteBufCodecs.BOOL, ExampleRecord::value2,
    ExampleRecord::new
);

// 如果不应通过网络发送任何内容，则使用 unit stream codec
public static final StreamCodec<ByteBuf, ExampleRecord> UNIT_STREAM_CODEC = StreamCodec.unit(new ExampleRecord(0, false));


// 在另一个类中
// 专用 DeferredRegister.DataComponents 简化数据组件注册，并避免 `DataComponentType.Builder` 位于 `Supplier` 中时的一些泛型推断问题
public static final DeferredRegister.DataComponents REGISTRAR = DeferredRegister.createDataComponents(Registries.DATA_COMPONENT_TYPE, "examplemod");

public static final Supplier<DataComponentType<ExampleRecord>> BASIC_EXAMPLE = REGISTRAR.registerComponentType(
    "basic",
    builder -> builder
        // 用于将数据读写到磁盘的 codec
        .persistent(BASIC_CODEC)
        // 用于通过网络读写数据的 codec
        .networkSynchronized(BASIC_STREAM_CODEC)
);

/// 组件不会保存到磁盘
public static final Supplier<DataComponentType<ExampleRecord>> TRANSIENT_EXAMPLE = REGISTRAR.registerComponentType(
    "transient",
    builder -> builder.networkSynchronized(BASIC_STREAM_CODEC)
);

// 不会通过网络同步任何数据
public static final Supplier<DataComponentType<ExampleRecord>> NO_NETWORK_EXAMPLE = REGISTRAR.registerComponentType(
   "no_network",
   builder -> builder
        .persistent(BASIC_CODEC)
        // 注意这里我们使用 unit stream codec
        .networkSynchronized(UNIT_STREAM_CODEC)
);
```

## 组件映射 {#the-component-map}

所有数据组件都存储在 `DataComponentMap` 中，使用 `DataComponentType` 作为键，对象作为值。`DataComponentMap` 的功能类似只读 `Map`。因此，它提供了通过给定 `DataComponentType` `#get` 条目的方法，或在不存在时提供默认值的方法（通过 `#getOrDefault`）。

对于注册对象，可以通过 `Holder#components` 获取 `DataComponentMap`。

```java
// 对于某个 Item item

// 如果组件存在，则获取染料颜色
// 否则为 null
@Nullable
DyeColor color = item.builtInRegistryHolder().components().get(DataComponents.BASE_COLOR);
```

### `PatchedDataComponentMap`

由于默认 `DataComponentMap` 只提供基于读取的操作方法，基于写入的操作由子类 `PatchedDataComponentMap` 支持。这包括 `#set` 某个组件的值，或 `#remove` 完全移除它。

`PatchedDataComponentMap` 使用原型和 patch 映射存储更改。原型是一个 `DataComponentMap`，包含该映射应拥有的默认组件及其值。patch 映射是从 `DataComponentType` 到 `Optional` 值的映射，包含对默认组件所做的更改。

```java
// 对于某个 PatchedDataComponentMap map

// 将基础颜色设置为白色
map.set(DataComponents.BASE_COLOR, DyeColor.WHITE);

// 移除基础颜色：
// - 如果没有提供默认值，则移除 patch
// - 如果有默认值，则设置一个空 optional
map.remove(DataComponents.BASE_COLOR);
```

:::danger
原型和 patch 映射都是 `PatchedDataComponentMap` hash code 的一部分。因此，映射内的任何组件值都应被视为**不可变**。修改数据组件的值后，始终调用 `#set` 或下文讨论的某个相关方法。
:::

## 组件 Getter {#the-component-getter}

所有能够提供数据组件的实例通常都会实现 `DataComponentGetter`。`DataComponentGetter` 实际上会为某种数据类型获取组件值，要么通过底层映射，要么即时创建该值。

## 组件 Holder {#the-component-holder}

所有引用底层数据组件映射的实例都会实现 `DataComponentHolder`，它扩展 `DataComponentGetter`。`DataComponentHolder` 实际上是对 `DataComponentMap` 中只读方法的委托。

```java
// 对于某个 DataComponentHolder holder

// 委托给 'DataComponentMap#get'
@Nullable
DyeColor color = holder.get(DataComponents.BASE_COLOR);
```

### `MutableDataComponentHolder`

`MutableDataComponentHolder` 是 NeoForge 提供的接口，用于支持对组件映射的写入方法。原版和 NeoForge 中的所有实现都使用 `PatchedDataComponentMap` 存储数据组件，因此 `#set` 和 `#remove` 方法也有同名委托。

此外，`MutableDataComponentHolder` 还提供了 `#update` 方法，它会获取组件值（如果未设置则使用提供的默认值）、对该值执行操作，然后将其设置回映射。该运算符可以是 `UnaryOperator`，接收组件值并返回组件值；也可以是 `BiFunction`，接收组件值和另一个对象并返回组件值。

```java
// 对于某个 ItemStack stack

FireworkExplosion explosion = stack.get(DataComponents.FIREWORK_EXPLOSION);

// 修改组件值
explosion = explosion.withFadeColors(new IntArrayList(new int[] {1, 2, 3}));

// 由于我们修改了组件值，之后应调用 'set'
stack.set(DataComponents.FIREWORK_EXPLOSION, explosion);

// 更新组件值（内部会调用 'set'）
stack.update(
    DataComponents.FIREWORK_EXPLOSION,
    // 如果不存在组件值，则使用默认值
    FireworkExplosion.DEFAULT,
    // 返回要设置的新 FireworkExplosion
    explosion -> explosion.withFadeColors(new IntArrayList(new int[] {4, 5, 6}))
);

stack.update(
    DataComponents.FIREWORK_EXPLOSION,
    // 如果不存在组件值，则使用默认值
    FireworkExplosion.DEFAULT,
    // 提供给函数的对象
    new IntArrayList(new int[] {7, 8, 9}),
    // 返回要设置的新 FireworkExplosion
    FireworkExplosion::withFadeColors
);
```

## 向物品添加默认数据组件 {#adding-default-data-components-to-items}

虽然可变数据组件存储在 `ItemStack` 上，但可以通过 `Item` 设置默认组件映射，存储在 `Holder<Item>` 上，并最终在构造 `ItemStack` 时作为原型传给它。可以通过 `Item.Properties#component` 向 `Item` 添加组件。对于依赖动态生成数据的组件，例如[数据包注册表对象][datapackregistry]，应改用 `Item.Properties#delayedComponent`，根据注册表的 `HolderLookup.Provider` 构造值。

```java
// 对于某个 DeferredRegister.Items REGISTRAR
public static final Item COMPONENT_EXAMPLE = REGISTRAR.register("component",
    // 这里使用 register 而不是其他重载，因为 DataComponentType 尚未注册
    registryName -> new Item(
        new Item.Properties()
        .setId(ResourceKey.create(Registries.ITEM, registryName))
        // 传入直接组件值。
        .component(BASIC_EXAMPLE.get(), new ExampleRecord(24, true))
        // 传入组件工厂，接收注册表上下文并返回值。
        .delayedComponent(DataComponents.DAMAGE_RESISTANT, context -> new DamageResistant(context.getOrThrow(DamageTypeTags.IS_EXPLOSION)))
    )
);
```

如果应把数据组件添加到属于原版或其他模组的现有物品，则应在[**模组事件总线**][modbus]上监听 `ModifyDefaultComponentsEvent`。该事件提供 `modify` 和 `modifyMatching` 方法，允许修改关联物品的 `DataComponentPatch.Builder`。构建器可以 `#set` 现有组件，包括把它们 `#set` 为 null，这实际上会移除它们。

```java
@SubscribeEvent // 在模组事件总线上
public static void modifyComponents(ModifyDefaultComponentsEvent event) {
    // 在西瓜种子上设置组件
    event.modify(Items.MELON_SEEDS, builder ->
        builder.set(BASIC_EXAMPLE.get(), new ExampleRecord(10, false))
    );

    // 移除任何带合成剩余物物品的组件
    event.modifyMatching(
        (item, components) -> item.getCraftingRemainder() != null,
        builder -> builder.set(DataComponents.BUCKET_ENTITY_DATA, null)
    );
}
```

## 使用自定义组件 Holder {#using-custom-component-holders}

要创建自定义数据组件 holder，holder 对象只需要实现 `MutableDataComponentHolder` 并实现缺失的方法。holder 对象必须包含一个表示 `PatchedDataComponentMap` 的字段，以实现关联方法。

```java
public class ExampleHolder implements MutableDataComponentHolder {

    private int data;
    private final PatchedDataComponentMap components;

    // 可以提供重载以提供映射本身
    public ExampleHolder() {
        this.data = 0;
        this.components = new PatchedDataComponentMap(DataComponentMap.EMPTY);
    }

    @Override
    public DataComponentMap getComponents() {
        return this.components;
    }

    @Nullable
    @Override
    public <T> T set(DataComponentType<? super T> componentType, @Nullable T value) {
        return this.components.set(componentType, value);
    }

    @Nullable
    @Override
    public <T> T remove(DataComponentType<? extends T> componentType) {
        return this.components.remove(componentType);
    }

    @Override
    public void applyComponents(DataComponentPatch patch) {
        this.components.applyPatch(patch);
    }

    @Override
    public void applyComponents(DataComponentMap components) {
        this.components.setAll(components);
    }

    // 其他方法
}
```

### `DataComponentPatch` 和 Codec {#datacomponentpatch-and-codecs}

为了将组件持久化到磁盘，或通过网络发送信息，holder 可以发送整个 `DataComponentMap`。不过，这通常是在浪费信息，因为数据被发送到的任何位置都已经存在默认值。因此，我们改用 `DataComponentPatch` 发送关联数据。`DataComponentPatch` 只包含组件映射的 patch 信息，不包含任何默认值。随后 patch 会应用到接收方位置的原型上。

可以通过 `#patch` 从 `PatchedDataComponentMap` 创建 `DataComponentPatch`。同样，给定原型 `DataComponentMap` 和 `DataComponentPatch`，`PatchedDataComponentMap#fromPatch` 可以构造 `PatchedDataComponentMap`。

```java
public class ExampleHolder implements MutableDataComponentHolder {

    public static final Codec<ExampleHolder> CODEC = RecordCodecBuilder.create(instance ->
        instance.group(
            Codec.INT.fieldOf("data").forGetter(ExampleHolder::getData),
            DataCopmonentPatch.CODEC.optionalFieldOf("components", DataComponentPatch.EMPTY).forGetter(holder -> holder.components.asPatch())
        ).apply(instance, ExampleHolder::new)
    );

    public static final StreamCodec<RegistryFriendlyByteBuf, ExampleHolder> STREAM_CODEC = StreamCodec.composite(
        ByteBufCodecs.INT, ExampleHolder::getData,
        DataComponentPatch.STREAM_CODEC, holder -> holder.components.asPatch(),
        ExampleHolder::new
    );

    // ...

    public ExampleHolder(int data, DataComponentPatch patch) {
        this.data = data;
        this.components = PatchedDataComponentMap.fromPatch(
            // 要应用到的原型映射
            DataComponentMap.EMPTY,
            // 关联 patch
            patch
        );
    }

    // ...
}
```

[通过网络同步 holder 数据][network]以及向磁盘读写数据都必须手动完成。

[datapackregistry]: ../concepts/registries.md#datapack-registries
[registered]: ../concepts/registries.md
[codec]: ../datastorage/codecs.md
[modbus]: ../concepts/events.md#event-buses
[network]: ../networking/payload.md
[streamcodec]: ../networking/streamcodecs.md
