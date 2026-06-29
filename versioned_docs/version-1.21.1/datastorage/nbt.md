---
sidebar_position: 1
---
# Named Binary Tag (NBT)

NBT 是 Minecraft 早期由 Notch 本人引入的一种格式。它在整个 Minecraft 代码库中广泛用于数据存储。

## 规范 {#specification}

NBT 规范与 JSON 规范类似，但有一些差异：

- byte、short、long 和 float 拥有不同类型，分别以 `b`、`s`、`l` 和 `f` 为后缀，类似它们在 Java 代码中的表示方式。
    - double 也可以带 `d` 后缀，但不是必需的，类似 Java 代码。Java 中可用于 integer 的可选 `i` 后缀在这里不允许。
    - 后缀不区分大小写。例如，`64b` 与 `64B` 相同，`0.5F` 与 `0.5f` 相同。
- boolean 不存在，而是由 byte 表示。`true` 变为 `1b`，`false` 变为 `0b`。
    - 当前实现会将所有非零值视为 `true`，因此 `2b` 也会被视为 `true`。
- NBT 中没有等同于 `null` 的内容。
- 键周围的引号是可选的。因此 JSON 属性 `"duration": 20` 在 NBT 中既可以写成 `duration: 20`，也可以写成 `"duration": 20`。
- JSON 中所谓的子对象，在 NBT 中称为**复合标签**（compound tag，或简称 compound）。
- 与 JSON 不同，NBT 列表不能混合不同类型。列表类型由第一个元素决定，或在代码中定义。
    - 不过，列表的列表可以混合不同列表类型。因此，一个包含两个列表的列表是允许的，例如第一个列表是字符串列表，第二个列表是 byte 列表。
- 还有特殊的**数组**类型，它们不同于列表，但同样使用方括号包含元素。有三种数组类型：
    - Byte 数组，以数组开头的 `B;` 表示。示例：`[B;0b,30b]`
    - Integer 数组，以数组开头的 `I;` 表示。示例：`[I;0,-300]`
    - Long 数组，以数组开头的 `L;` 表示。示例：`[L;0l,240l]`
- 列表、数组和复合标签中允许尾随逗号。

## NBT 文件 {#nbt-files}

Minecraft 大量使用 `.nbt` 文件，例如[数据包][datapack]中的结构文件。包含一个区域内容（即一组区块）的区域文件（`.mca`），以及游戏在不同位置使用的各种 `.dat` 文件，也都是 NBT 文件。

NBT 文件通常使用 GZip 压缩。因此，它们是二进制文件，不能直接编辑。

## 代码中的 NBT {#nbt-in-code}

与 JSON 一样，所有 NBT 对象都是某个封闭对象的子对象。因此先创建一个：

```java
CompoundTag tag = new CompoundTag();
```

现在可以把数据放入该 tag：

```java
tag.putInt("Color", 0xffffff);
tag.putString("Level", "minecraft:overworld");
tag.putDouble("IAmRunningOutOfIdeasForNamesHere", 1d);
```

这里存在若干辅助方法，例如，`putIntArray` 除了接收 `int[]` 的标准变体之外，还有一个接收 `List<Integer>` 的便利方法。

当然，也可以从该 tag 中获取值：

```java
Optional<Integer> color = tag.getInt("Color");
Optional<String> level = tag.getString("Level");
Optional<Double> d = tag.getDouble("IAmRunningOutOfIdeasForNamesHere");
```

由于不知道 tag 是否存在，返回值会被 Optional 包裹。可以使用基本类型的某个 `*Or*` 方法指定默认值。`ListTag` 可以通过 `getListOrEmpty` 默认为空，而 `CompoundTag` 可以通过 `getCompoundOrEmpty` 默认为空。基本数组类型没有 `*Or*` 等价方法。

```java
int color = tag.getIntOr("Color", 0xffffff);
String level = tag.getStringOr("Level", "minecraft:overworld");
double d = tag.getDoubleOr("IAmRunningOutOfIdeasForNamesHere", 1d);
```

所有 tag 类型都实现 `Tag` 接口。除 `CompoundTag` 外，大多数 tag 类型基本属于内部使用，例如 `ByteTag` 或 `StringTag`；不过如果你碰到它们，直接的 `CompoundTag#get` 和 `#put` 方法也可以与它们配合使用。

不过，有一个明显例外：`ListTag`。使用它们比较特殊，因为它们与某种 tag 类型关联，该类型在内部计算：

```java
ListTag newList = new ListTag();
// 将 tag 添加到列表
newList.add(StringTag.valueOf("Value1"));
newList.add(StringTag.valueOf("Value2"));

// 获取 tag
ListTag getList = tag.getListOrEmpty("SomeListHere");
```

最后，直接在其他 `CompoundTag` 中使用 `CompoundTag` 会利用 `CompoundTag#get` 和 `#put`：

```java
tag.put("Tag", new CompoundTag());

// 如果你想处理 null 情况，也可以使用常规 `get`
tag.getCompoundOrEmpty("Tag");
```

## NBT 的用途 {#usages-of-nbt}

NBT 在 Minecraft 的很多地方使用。[`BlockEntity`][blockentity] 和 [`Entity`][entity] 会将 NBT 用法抽象为[值访问][valueio]。`ItemStack` 会将其用法抽象为[数据组件][datacomponents]。

## 另请参阅 {#see-also}

- [Minecraft Wiki 上的 NBT 格式][nbtwiki]

[blockentity]: ../blockentities/index.md
[datapack]: ../resources/index.md#data
[datacomponents]: ../items/datacomponents.md
[entity]: pathname:///docs/entities
[nbtwiki]: https://minecraft.wiki/w/NBT_format
[valueio]: pathname:///docs/datastorage/valueio
