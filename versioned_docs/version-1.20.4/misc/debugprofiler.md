# 调试分析器 {#debug-profiler}

Minecraft 提供了一个调试分析器（Debug Profiler），用于提供系统数据、当前游戏设置、JVM 数据、关卡数据以及分端 tick 信息，以查找耗时的代码。考虑到 `TickEvent` 和 ticking `BlockEntity` 之类的内容，这对想找到卡顿来源的模组作者和服务器所有者非常有用。

## 使用调试分析器 {#using-the-debug-profiler}

调试分析器使用起来非常简单。它需要通过调试快捷键 `F3 + L` 启动分析器。10 秒后它会自动停止；不过，也可以再次按下该快捷键提前停止。

:::note
自然地，你只能分析实际被执行到的代码路径。你想分析的 `Entity` 和 `BlockEntity` 必须存在于关卡中，才会显示在结果里。
:::

停止调试器后，它会在运行目录的 `debug/profiling` 子目录中创建一个新的 zip。
文件名会按日期和时间格式化为 `yyyy-mm-dd_hh_mi_ss-WorldName-VersionNumber.zip`。

## 阅读分析结果 {#reading-a-profiling-result}

在每个分端文件夹（`client` 和 `server`）中，你会找到一个包含结果数据的 `profiling.txt` 文件。顶部首先会告诉你它运行了多少毫秒，以及这段时间内运行了多少 tick。

在其下方，你会看到类似下面片段的信息：

```
[00] levels - 96.70%/96.70%
[01] |   Level Name - 99.76%/96.47%
[02] |   |   tick - 99.31%/95.81%
[03] |   |   |   entities - 47.72%/45.72%
[04] |   |   |   |   regular - 98.32%/44.95%
[04] |   |   |   |   blockEntities - 0.90%/0.41%
[05] |   |   |   |   |   unspecified - 64.26%/0.26%
[05] |   |   |   |   |   minecraft:furnace - 33.35%/0.14%
[05] |   |   |   |   |   minecraft:chest - 2.39%/0.01%
```

下面是每个部分含义的简短说明：

| [02] | tick | 99.31% | 95.81% |
| :--- | :--- | :----- | :----- |
| section 的深度 | section 名称 | 相对于父级所占用时间的百分比。对于第 0 层，它是某个 tick 所用时间的百分比。对于第 1 层，它是其父级所用时间的百分比。 | 第二个百分比表示它在整个 tick 中占用了多少时间。 |

## 分析你自己的代码 {#profiling-your-own-code}

调试分析器对 `Entity` 和 `BlockEntity` 有基础支持。如果你想分析其他内容，可能需要像这样手动创建自己的 section：

```java
ProfilerFiller#push(yourSectionName : String);
//你想分析的代码
ProfilerFiller#pop();
```

你可以从 `Level`、`MinecraftServer` 或 `Minecraft` 实例中获取 `ProfilerFiller` 实例。
现在你只需要在结果文件中搜索你的 section 名称。
