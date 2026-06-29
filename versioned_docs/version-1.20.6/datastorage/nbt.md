# 命名二进制标签（NBT） {#named-binary-tag-nbt}

NBT 是 Minecraft 最早期引入的一种格式，由 Notch 本人编写。它在整个 Minecraft 代码库中广泛用于数据存储。

## 规范 {#specification}

NBT 规范类似 JSON 规范，但有一些区别：

- byte、short、long 和 float 各自有不同类型，分别以后缀 `b`、`s`、`l` 和 `f` 表示，类似它们在 Java 代码中的表示方式。
    - double 也可以带有 `d` 后缀，但这不是必需的，类似 Java 代码。Java 中 integer 可用的可选 `i` 后缀在 NBT 中不允许。
    - 后缀不区分大小写。因此，例如 `64b` 与 `64B` 相同，`0.5F` 与 `0.5f` 相同。
- NBT 中没有 boolean，而是用 byte 表示。`true` 变为 `1b`，`false` 变为 `0b`。
    - 当前实现会把所有非零值都视为 `true`，因此 `2b` 也会被视为 `true`。
- NBT 中没有等价于 `null` 的值。
- 键周围的引号是可选的。因此，JSON 属性 `"duration": 20` 在 NBT 中既可以写作 `duration: 20`，也可以写作 `"duration": 20`。
- JSON 中称为子对象的内容，在 NBT 中称为**复合标签**（compound tag，或简称 compound）。
- 与 JSON 不同，NBT 列表不能混合搭配类型。列表类型由第一个元素决定，或在代码中定义。
    - 不过，列表的列表可以混合搭配不同的列表类型。因此，一个包含两个列表的列表是允许的，即使第一个列表是字符串列表，第二个列表是 byte 列表。
- 有一些特殊的**数组**类型，它们不同于列表，但同样使用方括号包含元素。有三种数组类型：
    - byte 数组，在数组开头用 `B;` 表示。示例：`[B;0b,30b]`
    - integer 数组，在数组开头用 `I;` 表示。示例：`[I;0,-300]`
    - long 数组，在数组开头用 `L;` 表示。示例：`[L;0l,240l]`
- 列表、数组和复合标签中允许尾随逗号。

## NBT 文件 {#nbt-files}

Minecraft 大量使用 `.nbt` 文件，例如[数据包][datapack]中的结构文件。包含某个区域内容（即一组区块）的区域文件（`.mca`），以及游戏在不同位置使用的各种 `.dat` 文件，也都是 NBT 文件。

NBT 文件通常使用 GZip 压缩。因此，它们是二进制文件，无法直接编辑。

## 代码中的 NBT {#nbt-in-code}

和 JSON 一样，所有 NBT 对象都是某个外层对象的子对象。所以我们先创建一个：

```java
CompoundTag tag = new CompoundTag();
```

现在可以把数据放入该标签：

```java
tag.putInt("Color", 0xffffff);
tag.putString("Level", "minecraft:overworld");
tag.putDouble("IAmRunningOutOfIdeasForNamesHere", 1d);
```

这里存在一些辅助方法，例如，除了接收 `int[]` 的标准变体外，`putIntArray` 也有一个接收 `List<Integer>` 的便利方法。

当然，我们也可以从该标签中获取值：

```java
int color = tag.getInt("Color");
String level = tag.getString("Level");
double d = tag.getDouble("IAmRunningOutOfIdeasForNamesHere");
```

数字类型在缺失时会返回 0。字符串在缺失时会返回 `""`。更复杂的类型（列表、数组、复合标签）在缺失时会抛出异常。

因此，我们需要通过检查标签元素是否存在来做保护：

```java
boolean hasColor = tag.contains("Color");
boolean hasColorMoreExplicitly = tag.contains("Color", Tag.TAG_INT);
```

`TAG_INT` 常量定义在 `Tag` 中，而 `Tag` 是所有标签类型的父接口。除 `CompoundTag` 外，大多数标签类型基本都是内部使用的，例如 `ByteTag` 或 `StringTag`；不过，如果你偶然遇到它们，直接的 `CompoundTag#get` 和 `#put` 方法也可以与它们配合使用。

不过有一个明显的例外：`ListTag`。使用它们比较特殊，因为通过 `CompoundTag#getList` 获取列表标签时，还必须指定列表类型。因此，例如获取字符串列表可以这样做：

```java
ListTag list = tag.getList("SomeListHere", Tag.TAG_STRING);
```

类似地，创建 `ListTag` 时也必须在创建期间指定列表类型：

```java
ListTag list = new ListTag(List.of("Value1", "Value2"), Tag.TAG_STRING);
```

最后，处理嵌套在其他 `CompoundTag` 内的 `CompoundTag` 时，会直接使用 `CompoundTag#get` 和 `#put`：

```java
tag.put("Tag", new CompoundTag());
tag.get("Tag");
```

## NBT 的用途 {#usages-of-nbt}

NBT 在 Minecraft 的许多地方使用。一些最常见的例子包括 [`BlockEntity`][blockentity] 和 `Entity`。

:::note
`ItemStack` 将 NBT 的使用抽象为了[数据组件][datacomponents]。
:::

## 另请参阅 {#see-also}

- [Minecraft Wiki 上的 NBT 格式][nbtwiki]

[blockentity]: ../blockentities/index.md
[datapack]: ../resources/server/index.md
[datacomponents]: ../items/datacomponents.md
[nbtwiki]: https://minecraft.wiki/w/NBT_format
