# 已保存数据 {#saved-data}

已保存数据（Saved Data，SD）系统可用于在关卡上保存额外数据。

_如果数据专属于某些方块实体、区块或实体，请考虑改用[数据附件](attachments)。_

## 声明 {#declaration}

每个 SD 实现都必须是 `SavedData` 类的子类型。需要注意两个重要方法：

- `save`：允许实现向关卡写入 NBT 数据。
- `setDirty`：在修改数据后必须调用的方法，用于通知游戏有需要写入的变更。如果不调用它，`#save` 就不会被调用，原始数据也会保持不变。

## 附加到关卡 {#attaching-to-a-level}

任何 `SavedData` 都是动态加载和/或附加到关卡的。因此，如果某个关卡上从未创建过它，它就不会存在。

`SavedData` 会从 `DimensionDataStorage` 创建和加载；可以调用 `ServerChunkCache#getDataStorage` 或 `ServerLevel#getDataStorage` 访问它。随后，可以调用 `DimensionDataStorage#computeIfAbsent` 获取或创建你的 SD 实例。它会尝试获取当前已有的 SD 实例；如果不存在，则创建新实例并加载所有可用数据。

`DimensionDataStorage#computeIfAbsent` 接收两个参数。第一个是 `SavedData.Factory` 实例，由用于构造新 SD 实例的 supplier，以及把 NBT 数据加载进 SD 并返回它的函数组成。第二个参数是实现关卡的 `data` 文件夹中存储的 `.dat` 文件名。该名称必须是有效文件名，且不能包含 `/` 或 `\`。

例如，如果某个 SD 在下界中名为 "example"，则会在 `./<level_folder>/DIM-1/data/example.dat` 创建文件，并可像下面这样实现：

```java
// 在某个已保存数据实现中
public class ExampleSavedData extends SavedData {

    // 创建新的已保存数据实例
    public static ExampleSavedData create() {
        return new ExampleSavedData();
    }

    // 加载已有的已保存数据实例
    public static ExampleSavedData load(CompoundTag tag, HolderLookup.Provider lookupProvider) {
        ExampleSavedData data = ExampleSavedData.create();
        // 加载已保存数据
        return data;
    }

    @Override
    public CompoundTag save(CompoundTag tag, HolderLookup.Provider registries) {
        // 向 tag 写入数据
        return tag;
    }

    public void foo() {
        // 修改已保存数据中的数据
        // 如果数据发生变化，调用 setDirty
        this.setDirty();
    }
}

// 在该类中的某个方法内
netherDataStorage.computeIfAbsent(new Factory<>(ExampleSavedData::create, ExampleSavedData::load), "example");
```

如果某个 SD 并不专属于某个关卡，则应将它附加到主世界。主世界可通过 `MinecraftServer#overworld` 获取。主世界是唯一永远不会被完全卸载的维度，因此非常适合存储跨多个关卡的数据。
