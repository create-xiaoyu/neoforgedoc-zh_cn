# 组织你的模组结构

结构清晰的模组有利于维护、接受贡献，也能让底层代码库更容易理解。下面列出了一些来自 Java、Minecraft 和 NeoForge 的建议。

:::note
你不必强制遵循下面的建议；你可以按自己认为合适的方式组织模组。不过，仍然强烈建议你这样做。
:::

## 包结构

组织模组结构时，请选择唯一的顶级包结构。许多程序员会为不同的类、接口等使用相同名称。Java 允许类同名，只要它们位于不同包中即可。因此，如果两个类拥有相同的包和相同的名称，通常只会加载其中一个，这很可能导致游戏崩溃。

```
a.jar
    - com.example.ExampleClass
b.jar
    - com.example.ExampleClass // 该类通常不会被加载
```

在加载模块时，这一点更加重要。如果两个独立模块中存在同名包下的类文件，模组加载器会在启动时崩溃，因为模组模块会被导出给游戏和其他模组使用。

```
module A
    - package X
        - class I
        - class J
module B
    - package X // 该包会导致模组加载器崩溃，因为已经有一个导出 package X 的模块
        - class R
        - class S
        - class T
```

因此，你的顶级包应当使用你拥有的内容：域名、邮箱地址、网站（或其子域）等。只要你能保证它在预期目标范围内具有唯一可识别性，也可以使用你的姓名或用户名。此外，顶级包还应与你的 [group id][group] 匹配。

|   类型    |       值       | 顶级包   |
|:---------:|:-----------------:|:--------------------|
|  Domain   |    example.com    | `com.example`       |
| Subdomain | example.github.io | `io.github.example` |
|   Email   | example@gmail.com | `com.gmail.example` |

下一层包应当是你的模组 ID（例如 `com.example.examplemod`，其中 `examplemod` 是模组 ID）。这样可以保证，除非你有两个相同 ID 的模组（这本不应发生），你的包在加载时不会出现问题。

你可以在 [Oracle 教程页面][naming]中找到更多命名约定。

### 子包组织

除了顶级包之外，也强烈建议将模组的类拆分到不同子包中。主要有两种做法：

- **按功能分组**：为具有共同用途的类创建子包。例如，方块可以放在 `block` 下，物品可以放在 `item` 下，实体可以放在 `entity` 下，等等。Minecraft 本身也使用类似结构（存在一些例外）。
- **按逻辑分组**：为具有共同逻辑的类创建子包。例如，如果你正在创建一种新的工作台，可以将它的方块、菜单、物品等都放在 `feature.crafting_table` 下。

#### 客户端、服务器和数据包

一般来说，只适用于某个特定侧或运行时的代码，应与其他类隔离到单独子包中。例如，与[数据生成][datagen]相关的代码应放在 `data` 包中，而仅在专用服务器上运行的代码应放在 `server` 包中。

强烈建议将[仅客户端代码][sides]隔离到 `client` 子包中。这是因为专用服务器无法访问 Minecraft 中任何仅客户端包；如果你的模组尝试访问它们，就会崩溃。因此，拥有一个专用包可以作为不错的健全性检查，帮助确认你的模组没有跨侧访问代码。

## 类命名方案

统一的类命名方案可以让类的用途更容易辨认，也更容易定位特定类。

类名通常会以其类型作为后缀，例如：

- 名为 `PowerRing` 的 `Item` -> `PowerRingItem`。
- 名为 `NotDirt` 的 `Block` -> `NotDirtBlock`。
- `Oven` 的菜单 -> `OvenMenu`。

:::tip
除了实体之外，Mojang 通常会为所有类遵循类似结构。实体只使用它们自己的名称表示（例如 `Pig`、`Zombie` 等）。
:::

## 从多种方法中选择一种

执行某项任务通常有多种方法：注册对象、监听事件等。一般建议保持一致，对同一类任务只使用一种方法。这可以提高可读性，并避免可能出现的奇怪交互或冗余行为（例如事件监听器运行两次）。

[group]: modfiles.md#the-group-id
[naming]: https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html
[datagen]: ../resources/index.md#data-generation
[sides]: ../concepts/sides.md
