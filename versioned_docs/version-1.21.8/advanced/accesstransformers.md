import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 访问转换器 {#access-transformer}

访问转换器（简称 AT）允许扩大类、方法和字段的可见性，并修改它们的 `final` 标志。它们允许模组作者访问并修改原本无法访问的、位于自己控制范围之外的类成员。

可以在 NeoForged GitHub 上查看[规范文档][specs]。

## 添加 AT {#adding-ats}

向模组项目添加访问转换器，只需要在 `build.gradle` 中添加一行。

访问转换器需要在 `build.gradle` 中声明。AT 文件可以指定在任意位置，只要它们在编译时被复制到 `resources` 输出目录即可。

<Tabs defaultValue="mdg">
<TabItem value="mdg" label="ModDevGradle">

默认情况下这里无需做任何事情！

</TabItem>
<TabItem value="ng" label="NeoGradle">

```gradle
// 在 build.gradle 中：
minecraft {
    accessTransformers {
        file 'src/main/resources/META-INF/accesstransformer.cfg'
    }
}
```

</TabItem>
</Tabs>

默认情况下，NeoForge 会搜索 `META-INF/accesstransformer.cfg`。如果 `build.gradle` 在任何其他位置指定了访问转换器，那么需要在 `neoforge.mods.toml` 中定义它们的位置：

```toml
# 在 neoforge.mods.toml 中：
[[accessTransformers]]
## 文件路径相对于 resources 的输出目录，或编译后 jar 内的根路径
## 'resources' 目录表示 resources 的根输出目录
file="META-INF/accesstransformer.cfg"
```

此外，也可以指定多个 AT 文件，它们会按顺序应用。这对拥有多个包的大型模组很有用。

<Tabs defaultValue="mdg">
<TabItem value="mdg" label="ModDevGradle">

```gradle
// 在 build.gradle 中：
neoForge {
    // ModDevGradle 默认已经会尝试包含 'src/main/resources/META-INF/accesstransformer.cfg'
    accessTransformers.from 'src/additions/resources/accesstransformer_additions.cfg'
}
```

</TabItem>
<TabItem value="ng" label="NeoGradle">

```gradle
// 在 build.gradle 中：
minecraft {
    accessTransformers {
        file 'src/main/resources/META-INF/accesstransformer.cfg'
        file 'src/additions/resources/accesstransformer_additions.cfg'
    }
}
```

</TabItem>
</Tabs>

```toml
# 在 neoforge.mods.toml 中
[[accessTransformers]]
file="accesstransformer.cfg"

[[accessTransformers]]
file="accesstransformer_additions.cfg"
```

添加或修改任何访问转换器后，必须刷新 Gradle 项目，转换才会生效。

## 访问转换器规范 {#the-access-transformer-specification}

### 注释 {#comments}

从 `#` 到行尾的所有文本都会被视为注释，不会被解析。

### 访问修饰符 {#access-modifiers}

访问修饰符指定给定目标将被转换成哪种新的成员可见性。按可见性从高到低排列：

- `public` - 对其包内外的所有类可见
- `protected` - 只对包内类和子类可见
- `default` - 只对包内类可见
- `private` - 只在类内部可见

可以向上述修饰符追加特殊修饰符 `+f` 和 `-f`，分别用于添加或移除 `final` 修饰符。`final` 应用后会阻止子类化、方法重写或字段修改。

:::danger
指令只会修改它直接引用的方法；任何重写方法都不会被 access-transform。建议确保被转换的方法不存在未转换且限制可见性的重写方法，否则 JVM 会抛出错误。

可以安全转换的方法示例包括 `final` 方法（或 `final` 类中的方法）和 `static` 方法。`private` 方法通常也安全；不过，它们可能会在任何子类型中导致非预期重写，因此应额外手动验证。
:::

### 目标和指令 {#targets-and-directives}

#### 类 {#classes}

目标为类时：

```
<access modifier> <fully qualified class name>
```

内部类通过将外部类的完全限定名与内部类名用 `$` 分隔组合来表示。

#### 字段 {#fields}

目标为字段时：

```
<access modifier> <fully qualified class name> <field name>
```

#### 方法 {#methods}

目标为方法时，需要特殊语法来表示方法参数和返回类型：

```
<access modifier> <fully qualified class name> <method name>(<parameter types>)<return type>
```

##### 指定类型 {#specifying-types}

也称为“描述符”：更多技术细节请参阅 [Java Virtual Machine Specification, SE 21, sections 4.3.2 and 4.3.3][jvmdescriptors]。

- `B` - `byte`，有符号字节
- `C` - `char`，UTF-16 中的 Unicode 字符码点
- `D` - `double`，双精度浮点值
- `F` - `float`，单精度浮点值
- `I` - `integer`，32 位整数
- `J` - `long`，64 位整数
- `S` - `short`，有符号短整型
- `Z` - `boolean`，`true` 或 `false` 值
- `[` - 引用数组的一维
    - 示例：`[[S` 表示 `short[][]`
- `L<class name>;` - 引用引用类型
    - 示例：`Ljava/lang/String;` 表示 `java.lang.String` 引用类型_（注意使用斜杠而不是句点）_
- `(` - 引用方法描述符，如果存在参数，应在这里提供；如果没有参数，则留空
    - 示例：`<method>(I)Z` 表示一个需要整数参数并返回布尔值的方法
- `V` - 表示方法不返回值，只能用于方法描述符末尾
    - 示例：`<method>()V` 表示一个没有参数且不返回任何内容的方法

### 示例 {#examples}

```
# 将 Crypt 中的 ByteArrayToKeyFunction 接口设为 public
public net.minecraft.util.Crypt$ByteArrayToKeyFunction

# 将 MinecraftServer 中的 'random' 设为 protected，并移除 final 修饰符
protected-f net.minecraft.server.MinecraftServer random

# 将 Util 中的 'makeExecutor' 方法设为 public，
# 它接受 String 并返回 TracingExecutor
public net.minecraft.Util makeExecutor(Ljava/lang/String;)Lnet/minecraft/TracingExecutor;

# 将 UUIDUtil 中的 'leastMostToIntArray' 方法设为 public，
# 它接受两个 long 并返回 int[]
public net.minecraft.core.UUIDUtil leastMostToIntArray(JJ)[I
```

[specs]: https://github.com/NeoForged/AccessTransformers/blob/main/FMLAT.md
[jvmdescriptors]: https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.3.2
