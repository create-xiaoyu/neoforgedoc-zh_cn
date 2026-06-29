# 访问转换器 {#access-transformers}

访问转换器（访问转换器，简称 AT）允许扩大类、方法和字段的可见性，并修改它们的 `final` 标志。它们允许模组作者访问并修改原本无法访问的、位于自己控制范围之外的类成员。

可以在 NeoForged GitHub 上查看[规范文档][specs]。

## 添加 AT {#adding-ats}

向模组项目添加访问转换器，只需要在 `build.gradle` 中添加一行。

访问转换器需要在 `build.gradle` 中声明。AT 文件可以指定在任意位置，只要它们在编译时被复制到 `resources` 输出目录即可。

```groovy
// 在 build.gradle 中：
// 这个块也是指定 mappings 版本的位置
minecraft {
  accessTransformers {
    file('src/main/resources/META-INF/accesstransformer.cfg')
  }
}
```

默认情况下，NeoForge 会搜索 `META-INF/accesstransformer.cfg`。如果 `build.gradle` 在任何其他位置指定了访问转换器，那么需要在 `neoforge.mods.toml` 中定义它们的位置：

```toml
# 在 neoforge.mods.toml 中：
[[accessTransformers]]
## 文件路径相对于 resources 的输出目录，或编译后 jar 内的根路径
## 'resources' 目录表示 resources 的根输出目录
file="META-INF/accesstransformer.cfg"
```

此外，也可以指定多个 AT 文件，它们会按顺序应用。这对拥有多个包的大型模组很有用。

```groovy
// 在 build.gradle 中：
minecraft {
  accessTransformers {
    file('src/main/resources/accesstransformer_main.cfg')
    file('src/additions/resources/accesstransformer_additions.cfg')
  }
}
```

```toml
# 在 neoforge.mods.toml 中
[[accessTransformers]]
file="accesstransformer_main.cfg"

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

可以在上述修饰符后追加特殊修饰符 `+f` 和 `-f`，分别用于添加或移除 `final` 修饰符；`final` 在应用到类、方法或字段时会阻止继承、方法重写或字段修改。

:::danger
指令只会修改它直接引用的方法；任何重写方法都不会被访问转换。建议确保被转换的方法没有未转换且限制可见性的重写方法，否则 JVM 会抛出错误。

可以安全转换的示例包括 `final` 方法（或 `final` 类中的方法）以及 `static` 方法。`private` 方法通常也比较安全；不过，它们可能在任意子类型中导致非预期重写，因此应执行一些额外的手动验证。
:::

### 目标和指令 {#targets-and-directives}

#### 类 {#classes}

要定位类：

```
<access modifier> <fully qualified class name>
```

内部类通过把外部类的完全限定名与内部类名用 `$` 连接来表示。

#### 字段 {#fields}

要定位字段：

```
<access modifier> <fully qualified class name> <field name>
```

#### 方法 {#methods}

定位方法需要一种特殊语法来表示方法参数和返回类型：

```
<access modifier> <fully qualified class name> <method name>(<parameter types>)<return type>
```

##### 指定类型 {#specifying-types}

也称为“描述符”：更多技术细节见 [Java 虚拟机规范，SE 21，第 4.3.2 和 4.3.3 节][jvmdescriptors]。

- `B` - `byte`，有符号字节
- `C` - `char`，UTF-16 中的 Unicode 字符码点
- `D` - `double`，双精度浮点值
- `F` - `float`，单精度浮点值
- `I` - `integer`，32 位整数
- `J` - `long`，64 位整数
- `S` - `short`，有符号短整数
- `Z` - `boolean`，`true` 或 `false` 值
- `[` - 引用一维数组
    - 示例：`[[S` 指 `short[][]`
- `L<class name>;` - 引用一个引用类型
    - 示例：`Ljava/lang/String;` 指 `java.lang.String` 引用类型（注意使用斜杠而不是句点）
- `(` - 引用方法描述符；参数应在这里提供，如果没有参数则不提供任何内容
    - 示例：`<method>(I)Z` 指需要一个整数参数并返回 boolean 的方法
- `V` - 表示方法没有返回值，只能用于方法描述符的末尾
    - 示例：`<method>()V` 指没有参数且不返回任何内容的方法

### 示例 {#examples}

```
# 将 Crypt 中的 ByteArrayToKeyFunction 接口设为 public
public net.minecraft.util.Crypt$ByteArrayToKeyFunction

# 将 MinecraftServer 中的 'random' 设为 protected 并移除 final 修饰符
protected-f net.minecraft.server.MinecraftServer random

# 将 Util 中的 'makeExecutor' 方法设为 public，
# 该方法接受一个 String 并返回 ExecutorService
public net.minecraft.Util makeExecutor(Ljava/lang/String;)Ljava/util/concurrent/ExecutorService;

# 将 UUIDUtil 中的 'leastMostToIntArray' 方法设为 public，
# 该方法接受两个 long 并返回 int[]
public net.minecraft.core.UUIDUtil leastMostToIntArray(JJ)[I
```

[specs]: https://github.com/NeoForged/AccessTransformers/blob/main/FMLAT.md
[jvmdescriptors]: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.3.2
