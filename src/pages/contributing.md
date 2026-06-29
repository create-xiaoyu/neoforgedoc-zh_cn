# 为文档做贡献

这是向 [NeoForged Documentation][docs] 仓库贡献内容的非穷尽指南。你可以 fork 并 clone 仓库，然后通过 [GitHub][docs] 上的 pull request（PR）提交贡献。

你可以使用 [npm] 在本地运行网站。建议使用类似 [nvm]（Mac、Linux）或 [nvs]（Windows）的 Node Version Manager 来设置并安装 npm 和 Node。之后，可以运行以下命令：

```bash
nvm use # Windows 上使用 nvs use
npm install
npm run start
```

## 原则 {#principles}

本文档是一份指南，用于帮助模组作者理解并实现 Minecraft 或 NeoForged 中的某个概念。

本文档**不是**教程，不是为了让模组作者复制粘贴示例。如果你正在寻找教程，网上有很多视频和页面可以跟着学习，本文档不会在这里链接它们。

本文档也**不是**类文档。在编写指南时，提供某个元素的描述是不可避免的；不过，如果你想为类编写文档，应向 [Parchment for Minecraft][parchment] 或 [NeoForge for NeoForged][neo] 贡献。

最后，本文档**不是**用来解释 Java 概念的。本文档面向已经具备扎实 Java 基础的人。如果为了更好理解某个概念而需要解释 Java 概念（例如访问转换器的 JVM 描述符），应提供指向原始资源的链接。否则，如果你不熟悉 Java，网上有很多资源可供学习：

- [JetBrains Academy][jetbrains]
- [Codeacademy][codeacademy]
- [University of Helsinki][helsinki]
- [Oracle][oracle]
- [Introduction to Programming using Java by David J. Eck][eck]

## 概念 {#concepts}

每个页面都应围绕一个特定概念指导模组作者。如果某个概念范围过大，应将其拆分为单独的子概念，每个子概念放在自己的页面中。例如，如果你在写一本菜谱，可以为每道菜各写一个页面，而不是把所有菜谱都放进一个页面。

描述概念时，应先介绍该概念是什么、它在 Minecraft 中用于何处、为什么应使用它，以及如何使用它。概念中的每一节都应有标题。必要时，一节也可以拆分为多个小节。例如，菜谱中的每道菜可以有配料和做法两个小节。

如果需要引用其他概念，应链接相关页面，并附上摘要和/或一些示例，以帮助理解其应用。

## 示例 {#examples}

代码示例通常应是类似伪代码的对象，用于增强模组作者的理解。对本文档而言，类似伪代码是指使用目标语言的结构和语法编写代码块，并用注释作为特定逻辑的占位符，让模组作者可以选择自行实现。代码块不一定需要可编译，但每一行都应具备目标语言的有效语法和结构。

实现方法时，它通常会与模组作者想要达成的目标有关。作为指南，本文档应尽量不绑定模组作者的具体目标，而是覆盖通用用例。

假设我们使用一个名为 `#applyDiscount` 的方法，从当前价格中减去某个值。不是每个人都会在该方法中实现相同逻辑。因此，伪代码可以留下一个注释说明要做什么：

```java
// 位于某个类中

public float applyDiscount(float price) {
    float newPrice = price;
    // 对 newPrice 应用折扣
    // ...
    return newPrice;
}
```

:::tip
如果伪代码不足以解释清楚概念，则可以改用完整代码示例。完整代码示例应提供虚拟值，并解释它们代表什么。
:::

## 小版本和补丁版本变更 {#minor-and-patch-changes}

如果 NeoForge 的小版本或补丁版本之间发生变化，则文档中的相关更改应拆分到单独小节，或放入 tabs 中。这样可以根据模组作者当前面向的版本保持信息准确。

````md
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs defaultValue="latest">
<!-- Value 表示此方法最后支持的版本。 -->
<!-- Label 表示要显示给读者的版本范围。 -->
<TabItem value="latest" label="最新">

<!-- Markdown 写在这里 -->
```java
public void latestMethod() {
    // ...
}
```

</TabItem>
<!-- tab 内 Markdown 文本前后必须各有一个空行。 -->
<TabItem value="20.2.67" label="[20.2.35,20.2.67]"> 

<!-- Markdown 写在这里 -->
```java
public void previousMethod() {
    // ...
}
```

</TabItem>
<TabItem value="20.2.34" label="[20.2.0,20.2.34]">

<!-- Markdown 写在这里 -->
```java
public void firstMethod() {
    // ...
}
```

</TabItem>
</Tabs>
````

输出：

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs defaultValue="latest">
<TabItem value="latest" label="最新">

<!-- Markdown 写在这里 -->
```java
public void latestMethod() {
    // ...
}
```

</TabItem>
<TabItem value="20.2.67" label="[20.2.35,20.2.67]"> 

<!-- Markdown 写在这里 -->
```java
public void previousMethod() {
    // ...
}
```

</TabItem>
<TabItem value="20.2.34" label="[20.2.0,20.2.34]">

<!-- Markdown 写在这里 -->
```java
public void firstMethod() {
    // ...
}
```

</TabItem>
</Tabs>

## 风格指南 {#style-guide}

本文档使用 [Docusaurus][docusaurus] 生成页面，Docusaurus 内部使用 [MDX][mdx]。你可以在它们的页面上找到有关可用功能的更多详细信息。本风格指南更侧重于我们在 Markdown 文件中使用的常见功能和格式。

### Front Matter 元数据 {#front-matter}

Front matter 定义会影响页面渲染方式的元数据字段。它使用 `---` 表示，类似代码块。通常唯一应定义的 front matter 是 `sidebar_position`，它决定页面应在侧边栏中的位置。

还有其他元数据字段，例如 `title` 和 `description`，但它们通常从页面本身解析。

```md
<!-- 侧边栏中的第二页 -->
---
sidebar_position: 2
---
```

:::note
如果另一个页面定义了新页面应放置的侧边栏位置，请使用浮点数。位置会在格式化 PR 中转换为整数。

```md
<!-- sidebar_position 1 和 2 已定义，但此页面应放在它们之间 -->
---
sidebar_position: 1.5
---
```
:::

#### 分类 {#categories}

分类是文档中的文件夹。它们从 `index.md` 继承标题和位置数据。如果子文件夹中没有 `index.md`，应创建 `_category_.json` 文件，指定表示该节名称的 `label`，以及表示它应在侧边栏中放置位置的 `position`。

```json5
{
    // 要显示的分类名称
    "label": "示例标题",

    // 这会渲染为当前层级侧边栏中的第三个元素。
    "position": 3
}
```

### 标题 {#titles}

标题使用最多六个井号（`#`）定义各节。标题应简短清晰。若确实使用英文标题，应将所有重要词首字母大写。

```md
<!-- 只能有一个使用单个 '#' 的标题。 -->
# 本文档贡献指南

### 构建并测试你的模组
```

### 措辞 {#diction}

拼写、语法和句法应遵循美式英语。避免在句子中使用缩写形式；使用两个独立单词（例如使用 'is not'，而不是 'isn't'）。此外，除非需要直接指代读者，否则尽量避免使用代词（例如 I、me、you）。指示词（例如 this、that、its）应谨慎使用，以避免让读者困惑。优先使用实际指代的对象或名词。

### 段落 {#paragraphs}

段落应是连续文本块，并以换行分隔。段落中**不应**每句话单独一行。

```md
这是我的第一段。注意下一句话仍在同一行上。你可以在编辑器中使用自动换行，防止这一行超出屏幕。

这是我的下一段。它通过空行与上一段分隔。
```

### 缩进 {#indentation}

缩进行时，使用四个空格而不是 tab。大多数 markdown 功能需要四个空格才能识别缩进，因此这样可以保持整个文档一致。

```md
- 你好，世界
    - 缩进四个空格
```

### 强调 {#importance}

强调词语应使用**粗体**或_斜体_。请使用两个星号（`**`）表示粗体，使用下划线（`_`）表示斜体，以便在 Markdown 中更清晰地区分。

```md
这是一个**粗体**词语。

这是一个_斜体_词语。
```

### 列表 {#lists}

无序列表的每一层都应始终使用 `-`，有序列表应始终从 `1.` 开始。

```md
- 这是一个无序列表项。
- 这是第二个元素。
    - 这是一个子元素。

1. 这是一个有序列表项。
1. 这是第二个元素。
    1. 这是一个子元素。
```

### 代码引用 {#code-references}

在代码块之外引用元素时，应使用反引号（`` ` ``）包围。类应使用简单名称。方法和字段应指定类名，后跟 `#`。如果类名已隐含，方法或字段可以只用 `#` 作为前缀。内部类应指定外部类名称，后跟 `.`。

```md
<!-- 类 -->
`MyClass`
`MyClass.InnerClass`

<!-- 方法和字段 -->
`MyClass#foo`
`MyClass.InnerClass#bar`
`#SOME_CONSTANT`
```

代码块应在三个反引号（`` ``` ``）后指定语言。编写 JSON 块时，应使用 JSON5（`json5`）语法高亮，以允许注释。

````md
<!-- Java 代码块 -->
```java
public void run() {
    //...
}
```

<!-- JSON 代码块 -->
```json5
{
    // 这里允许注释
    "text": "Hiya"
}
```
````

#### 事件 {#events}

代码块中的事件应使用 `EventBusSubscriber` 格式：带有 `SubscribeEvent` 注解的 public static 方法。注解后必须跟随注释，说明事件将注册到哪条总线。注释还应说明事件处理器是否应在给定侧注册。

```java
@SubscribeEvent // 在 <bus name> 事件总线上 [仅在物理 <side name> 上]
public static void methodName(EventName event) {
    // 代码写在这里
}
```

:::note
事件页面例外，因为它描述了事件处理器注册的不同方法。
:::

### 链接 {#links}

所有链接都应使用方括号（`[]`）引用 markdown 页面底部指定的链接。如果第一对方括号中的名称被使用，可以省略第二对方括号。

```md
<!-- 页面中的某处 -->
有[两种]不同类型的[链接引用][linkref]。

<!-- 页面底部 -->
[two]: https://linkrefwithoutref.donotclick
[linkref]: https://linkref.donotclick
```

### 告示块 {#admonitions}

可以在页面中使用三个冒号（`:::`）并指定类型来创建告示块。告示块格式可在 [Docusaurus wiki][admonition] 中找到。

```md
:::note
我在告示块中！
:::
```

### 图表 {#diagrams}

可以使用 [Mermaid 库][mermaid]创建图表。

创建图表时，约定是将 `abstract` 类标红，将非 `abstract` 类标蓝。

````md
<!-- Class1 是 abstract，Class2 不是 -->
```mermaid
graph LR;
    Class1-->Class2;
    
    class Class1 red;
    class Class2 blue;
```
````

[docs]: https://github.com/neoforged/Documentation

[npm]: https://www.npmjs.com/
[nvm]: https://github.com/nvm-sh/nvm
[nvs]: https://github.com/jasongin/nvs

[parchment]: https://github.com/ParchmentMC/Parchment
[neo]: https://github.com/neoforged/NeoForge/

[jetbrains]: https://www.jetbrains.com/academy/
[codeacademy]: https://www.codecademy.com/learn/learn-java
[helsinki]: https://java-programming.mooc.fi/
[oracle]: https://docs.oracle.com/javase/tutorial/
[eck]: http://math.hws.edu/javanotes/

[docusaurus]: https://docusaurus.io/docs/markdown-features
[mermaid]: https://mermaid.js.org/intro/
[mdx]: https://mdxjs.com/guides/

[admonition]: https://docusaurus.io/docs/markdown-features/admonitions
