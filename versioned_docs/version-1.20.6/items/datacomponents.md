# 数据组件 {#data-components}

数据组件是映射中的键值对，用于在 `ItemStack` 上存储数据。每一份数据（例如烟花爆炸效果或工具信息）都会作为实际对象存储在堆叠上，使这些值无需动态转换通用编码实例（例如 `CompoundTag`、`JsonElement`）就能被查看和操作。

## `DataComponentType` {#datacomponenttype}

每个数据组件都有一个关联的 `DataComponentType<T>`，其中 `T` 是组件值类型。`DataComponentType` 表示一个键，用于引用存储的组件值；如果需要，它也会附带一些 codec，用于处理对磁盘和网络的读写。

现有组件列表可以在 `DataComponents` 中找到。

### 创建自定义数据组件 {#creating-custom-data-components}

与 `DataComponentType` 关联的组件值必须实现 `hashCode` 和 `equals`，并且在存储后应被视为**不可变**。

:::note
组件值可以非常方便地用 record 实现。Record 字段是不可变的，并会实现 `hashCode` 和 `equals`。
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

标准的 `DataComponentType` 可以通过 `DataComponentType#builder` 创建，并用 `DataComponentType.Builder#build` 构建。构建器包含三个设置：`persistent`、`networkSynchronized`、`cacheEncoding`。

`persistent` 指定用于把组件值读写到磁盘的 [`Codec`][codec]。`networkSynchronized` 指定用于跨网络读写组件的 `StreamCodec`。如果未指定 `networkSynchronized`，则 `persistent` 中提供的 `Codec` 会被包装并用作 [`StreamCodec`][streamcodec]。

:::warning
构建器中必须提供 `persistent` 或 `networkSynchronized` 之一；否则会抛出 `NullPointerException`。如果不应通过网络发送任何数据，则将 `networkSynchronized` 设为 `StreamCodec#unit`，并提供默认组件值。
:::

`cacheEncoding` 会缓存 `Codec` 的编码结果，使之后的任何编码在组件值未变化时使用缓存值。只有在组件值预期很少变化或永不变化时，才应使用它。

`DataComponentType` 是注册表对象，必须被[注册][registered]。

```java
// 使用 ExampleRecord(int, boolean)
// 下方只应使用一个 Codec 和/或 StreamCodec
// 这里提供多个只是为了示例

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

// 如果不应通过网络发送任何内容，可以使用 unit stream codec
public static final StreamCodec<ByteBuf, ExampleRecord> UNIT_STREAM_CODEC = StreamCodec.unit(new ExampleRecord(0, false));


// 在另一个类中
public static final DeferredRegister<DataComponentType<?>> REGISTRAR = DeferredRegister.create(Registries.DATA_COMPONENT_TYPE, "examplemod");

public static final DeferredHolder<DataComponentType<?>, DataComponentType<ExampleRecord>> BASIC_EXAMPLE = REGISTRAR.register("basic",
    () -> DataComponentType.builder()
        // 用于把数据读写到磁盘的 codec
        .persistent(BASIC_CODEC)
        // 用于跨网络读写数据的 codec
        .networkSynchronized(BASIC_STREAM_CODEC)
        .build()
);

/// 该组件不会保存到磁盘
public static final DeferredHolder<DataComponentType<?>, DataComponentType<ExampleRecord>> TRANSIENT_EXAMPLE = REGISTRAR.register("transient",
    () -> DataComponentType.builder()
        .networkSynchronized(BASIC_STREAM_CODEC)
        .build()
);

// 不会通过网络同步任何数据
public static final DeferredHolder<DataComponentType<?>, DataComponentType<ExampleRecord>> NO_NETWORK_EXAMPLE = REGISTRAR.register("no_network",
    () -> DataComponentType.builder()
        .persistent(BASIC_CODEC)
        // 注意这里使用 unit stream codec
        .networkSynchronized(UNIT_STREAM_CODEC)
        .build()
);
```

## 组件映射 {#the-component-map}

所有数据组件都存储在 `DataComponentMap` 中，其中以 `DataComponentType` 作为键、对象作为值。`DataComponentMap` 的行为类似只读 `Map`。因此，它提供了根据 `DataComponentType` `#get` 条目的方法，也可以在条目不存在时提供默认值（通过 `#getOrDefault`）。

```java
// 对于某个 DataComponentMap map

// 如果组件存在，将获取染料颜色
// 否则为 null
@Nullable
DyeColor color = map.get(DataComponents.BASE_COLOR);
```

### `PatchedDataComponentMap` {#patcheddatacomponentmap}

由于默认的 `DataComponentMap` 只提供基于读取的操作，基于写入的操作由子类 `PatchedDataComponentMap` 支持。这包括为组件 `#set` 值，或将其 `#remove` 完全移除。

`PatchedDataComponentMap` 使用原型和补丁映射存储变更。原型是一个 `DataComponentMap`，包含该映射应具有的默认组件及其值。补丁映射是从 `DataComponentType` 到 `Optional` 值的映射，其中包含对默认组件所做的变更。

```java
// 对于某个 PatchedDataComponentMap map

// 将基础颜色设为白色
map.set(DataComponents.BASE_COLOR, DyeColor.WHITE);

// 移除基础颜色：
// - 如果没有提供默认值，则移除补丁
// - 如果存在默认值，则设置为空 optional
map.remove(DataComponents.BASE_COLOR);
```

:::danger
原型和补丁映射都是 `PatchedDataComponentMap` 哈希码的一部分。因此，映射中的任何组件值都应被视为**不可变**。修改某个数据组件的值之后，始终调用 `#set` 或下文讨论的相关方法之一。
:::

## 组件持有者 {#the-component-holder}

所有能够持有数据组件的实例都会实现 `DataComponentHolder`。`DataComponentHolder` 实际上会把操作委托给 `DataComponentMap` 中的只读方法。

```java
// 对于某个 ItemStack stack

// 委托给 'DataComponentMap#get'
@Nullable
DyeColor color = stack.get(DataComponents.BASE_COLOR);
```

### `MutableDataComponentHolder` {#mutabledatacomponentholder}

`MutableDataComponentHolder` 是 NeoForge 提供的接口，用于支持组件映射上的写入方法。原版和 NeoForge 中的所有实现都使用 `PatchedDataComponentMap` 存储数据组件，所以 `#set` 和 `#remove` 方法也有同名委托。

此外，`MutableDataComponentHolder` 还提供 `#update` 方法。它会获取组件值，或在未设置时使用提供的默认值，对该值执行操作，然后再把它设置回映射。该操作器要么是 `UnaryOperator`（接收组件值并返回组件值），要么是 `BiFunction`（接收组件值和另一个对象，并返回组件值）。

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
    // 没有组件值时使用的默认值
    FireworkExplosion.DEFAULT,
    // 返回要设置的新 FireworkExplosion
    explosion -> explosion.withFadeColors(new IntArrayList(new int[] {4, 5, 6}))
);

stack.update(
    DataComponents.FIREWORK_EXPLOSION,
    // 没有组件值时使用的默认值
    FireworkExplosion.DEFAULT,
    // 提供给函数的对象
    new IntArrayList(new int[] {7, 8, 9}),
    // 返回要设置的新 FireworkExplosion
    FireworkExplosion::withFadeColors
);
```

## 向物品添加默认数据组件 {#adding-default-data-components-to-items}

虽然数据组件存储在 `ItemStack` 上，但可以在 `Item` 上设置一份默认组件映射，让构造出的 `ItemStack` 将其作为原型使用。可以通过 `Item.Properties#component` 向 `Item` 添加组件。

```java
// 对于某个 DeferredRegister.Items REGISTRAR
public static final Item COMPONENT_EXAMPLE = REGISTRAR.register("component",
    // 这里使用 register 而不是其他重载，因为 DataComponentType 还未注册
    () -> new Item(
        new Item.Properties()
        .component(BASIC_EXAMPLE.value(), new ExampleRecord(24, true))
    )
);
```

如果应将数据组件添加到原版或另一个模组已有的物品上，则应在[**模组事件总线**][modbus]上监听 `ModifyDefaultComponentsEvent`。该事件提供 `modify` 和 `modifyMatching` 方法，允许为关联物品修改 `DataComponentPatch.Builder`。构建器可以 `#set` 组件，也可以 `#remove` 已有组件。

```java
@SubscribeEvent // 在模组事件总线上
public static void modifyComponents(ModifyDefaultComponentsEvent event) {
    // 在西瓜种子上设置该组件
    event.modify(Items.MELON_SEEDS, builder ->
        builder.set(BASIC_EXAMPLE.value(), new ExampleRecord(10, false))
    );

    // 移除任何拥有合成剩余物的物品上的组件
    event.modifyMatching(
        item -> item.hasCraftingRemainingItem(),
        builder -> builder.remove(DataComponents.BUCKET_ENTITY_DATA)
    );
}
```

## 使用自定义组件持有者 {#using-custom-component-holders}

要创建自定义数据组件持有者，持有者对象只需要实现 `MutableDataComponentHolder` 并实现缺失的方法。持有者对象必须包含一个表示 `PatchedDataComponentMap` 的字段，用于实现相关方法。

```java
public class ExampleHolder implements MutableDataComponentHolder {

    private int data;
    private final PatchedDataComponentMap components;

    // 可以提供重载来直接供应映射本身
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
        this.components.setAll(p_330402_);
    }

    // 其他方法
}
```

### `DataComponentPatch` 和 Codec {#datacomponentpatch-and-codecs}

要将组件持久化到磁盘，或通过网络发送信息，持有者可以发送整个 `DataComponentMap`。不过，这通常会浪费信息，因为任何默认值在数据发送到的地方已经存在。因此，我们改用 `DataComponentPatch` 来发送关联数据。`DataComponentPatch` 只包含组件映射的补丁信息，不包含任何默认值。随后，补丁会应用到接收方位置的原型上。

可以通过 `#patch` 从 `PatchedDataComponentMap` 创建 `DataComponentPatch`。同样，`PatchedDataComponentMap#fromPatch` 可以在给定原型 `DataComponentMap` 和 `DataComponentPatch` 时构造 `PatchedDataComponentMap`。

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
            // 关联补丁
            patch
        );
    }

    // ...
}
```

[通过网络同步持有者数据][network]以及将数据读写到磁盘必须手动完成。

[registered]: ../concepts/registries.md
[codec]: ../datastorage/codecs.md
[modbus]: ../concepts/events.md#event-buses
[network]: ../networking/payload.md
[streamcodec]: ../networking/streamcodecs.md
