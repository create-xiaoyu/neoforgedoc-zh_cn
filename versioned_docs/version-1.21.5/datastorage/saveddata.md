---
sidebar_position: 5
---
# 已保存数据 {#saved-data}

Saved Data（SD）系统可用于在 level 上保存额外数据。

_如果数据专属于某些方块实体、区块或实体，请考虑改用[数据附件](attachments)。_

## `SavedData`

每个 SD 实现都必须是 `SavedData` 类的子类型。它可以像任何其他对象一样实现，包含你自己的字段和方法；但如果你想将数据或更改存储到磁盘，就必须调用 `setDirty`。`setDirty` 会通知游戏存在需要写入的更改。如果不调用它，则数据只会在当前 level（或对于 `MinecraftServer` 来说是当前世界）加载期间持续存在。

```java
// 对于某个 saved data 实现
public class ExampleSavedData extends SavedData {

    public void foo() {
        // 更改 saved data 中的数据
        // 如果数据发生变化，调用 set dirty
        this.setDirty();
    }
}
```

## `SavedDataType`

由于 `SavedData` 本身只是一个对象，因此需要某种关联标识符。此外，我们还需要从磁盘读取数据并写入数据。这就是 `SavedDataType` 发挥作用的地方。它接收 saved data 的标识符、没有数据时使用的默认构造函数，以及用于编码和解码数据的 [codec][codec]。标识符会被视为关联世界文件夹和任何 level 维度内的路径位置，如下所示：

- `./<world_folder>/data/<identifier_namespace>/<identifier_path>.dat` 用于服务器数据
- `./<world_folder>/dimensions/<level_namespace>/<level_path>/data/<identifier_namespace>/<identifier_path>.dat` 用于单独 level 数据

任何缺失目录都会被创建，包括作为标识符一部分使用的目录。

:::note
`DataFixTypes` 还有一个额外的第四参数，但由于 NeoForge 不支持 data fixer，所有原版用例都已被 patch，允许 null 值。
:::

`SavedDataType` 构造函数有两个变体。第一个接收一个简单 `Supplier` 作为构造函数，以及一个常规 `Codec` 用于磁盘处理。不过，如果你想存储当前 `ServerLevel` 或世界种子，NeoForge 添加了一个重载，它为两者接收 `SavedDataType.Factory`，并提供 `ServerLevel`。

```java
// 对于某个 saved data 实现
public class NoContextExampleSavedData extends SavedData {

    public static final SavedDataType<NoContextExampleSavedData> ID = new SavedDataType<>(
        // saved data 的标识符
        // 用作 `data` 文件夹内的路径
        Identifier.fromNamespaceAndPath("examplemod", "example"),
        // 初始构造函数
        NoContextExampleSavedData::new,
        // 用于序列化数据的 codec
        RecordCodecBuilder.create(instance -> instance.group(
            Codec.INT.fieldOf("val1").forGetter(sd -> sd.val1),
            BuiltInRegistries.BLOCK.byNameCodec().fieldOf("val2").forGetter(sd -> sd.val2)
        ).apply(instance, NoContextExampleSavedData::new))
    );

    // 初始构造函数
    public NoContextExampleSavedData() {
        // ...
    }

    // 数据构造函数
    public NoContextExampleSavedData(int val1, Block val2) {
        // ...
    }

    public void foo() {
        // 更改 saved data 中的数据
        // 如果数据发生变化，调用 set dirty
        this.setDirty();
    }
}

// 对于某个 saved data 实现
public class ContextExampleSavedData extends SavedData {

    public static final SavedDataType<ContextExampleSavedData> ID = new SavedDataType<>(
        // saved data 的标识符
        // 用作 `data` 文件夹内的路径
        Identifier.fromNamespaceAndPath("examplemod", "example"),
        // 初始构造函数
        ContextExampleSavedData::new,
        // 用于序列化数据的 codec
        level -> RecordCodecBuilder.create(instance -> instance.group(
            RecordCodecBuilder.point(level),
            Codec.INT.fieldOf("val1").forGetter(sd -> sd.val1),
            BuiltInRegistries.BLOCK.byNameCodec().fieldOf("val2").forGetter(sd -> sd.val2)
        ).apply(instance, ContextExampleSavedData::new))
    );

    // 初始构造函数
    public ContextExampleSavedData(ServerLevel level) {
        // ...
    }

    // 数据构造函数
    public ContextExampleSavedData(ServerLevel level, int val1, Block val2) {
        // ...
    }

    public void foo() {
        // 更改 saved data 中的数据
        // 如果数据发生变化，调用 set dirty
        this.setDirty();
    }
}
```

## 附加到 Level {#attaching-to-a-level}

任何 `SavedData` 都会动态加载和/或附加到 level 或服务器。因此，如果某个 SD 从未在 level 或服务器上创建，它就不会存在。

`SavedData` 由 `SavedDataStorage` 创建并加载，后者可以通过调用 `ServerChunkCache#getDataStorage` 或 `ServerLevel#getDataStorage` 访问。之后，你可以调用 `SavedDataStorage#computeIfAbsent` 并传入 `SavedDataType`，从而获取或创建你的 SD 实例。它会尝试获取当前 SD 实例（如果存在），或创建新实例并加载所有可用数据。

```java
// 位于某个可以访问 SavedDataStorage 的方法中
netherDataStorage.computeIfAbsent(ContextExampleSavedData.ID);
```

如果某个 SD 不专属于某个 level，则应通过 `MinecraftServer#getDataStorage` 将该 SD 附加到 `MinecraftServer`。

[codec]: codecs.md
