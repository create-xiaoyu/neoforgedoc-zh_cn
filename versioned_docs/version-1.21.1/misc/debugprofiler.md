# 调试分析器

Minecraft 提供了一个调试分析器（Debug Profiler），用于提供系统数据、当前游戏设置、JVM 数据、关卡数据以及分端 tick 信息，以查找耗时的代码。考虑到 `TickEvent` 和 ticking `BlockEntity` 之类的内容，这对想找到卡顿来源的模组作者和服务器所有者非常有用。

## 使用调试分析器 {#using-the-debug-profiler}

调试分析器使用起来非常简单。它需要通过调试快捷键 `F3 + L` 启动分析器。10 秒后它会自动停止；不过，也可以再次按下该快捷键提前停止。

:::note
自然地，你只能分析实际被执行到的代码路径。你想分析的 [`Entity`][entity] 和 [`BlockEntity`][blockentity] 必须存在于关卡中，才会显示在结果里。
:::

停止调试器后，它会在运行目录的 `debug/profiling` 子目录中创建一个新的 zip。
文件名会按日期和时间格式化为 `yyyy-mm-dd_hh_mi_ss-WorldName-VersionNumber.zip`。

## 阅读分析结果 {#reading-a-profiling-result}

在每个分端文件夹（`client` 和 `server`）中，你会找到一个包含结果数据的 `profiling.txt` 文件。顶部首先会告诉你它运行了多少毫秒，以及这段时间内运行了多少 tick。

在其下方，你会看到类似下面片段的信息：

```
[00] tick(201/1) - 41.46%/41.46%
[01] |   levels(201/1) - 96.62%/40.05%
[02] |   |   ServerLevel[New World] minecraft:overworld(201/1) - 98.80%/39.58%
[03] |   |   |   tick(201/1) - 99.98%/39.57%
[04] |   |   |   |   entities(201/1) - 56.83%/22.49%
[05] |   |   |   |   |   tick(44717/222) - 95.81%/21.54%
[06] |   |   |   |   |   |   minecraft:skeleton(4585/23) - 13.91%/3.00%
[07] |   |   |   |   |   |   |   #tickNonPassenger 4585/22
[07] |   |   |   |   |   |   |   travel(4573/23) - 33.12%/0.99%
[08] |   |   |   |   |   |   |   |   #getChunkCacheMiss 7/0
[08] |   |   |   |   |   |   |   |   #getChunk 47227/234
[08] |   |   |   |   |   |   |   |   move(4573/23) - 40.10%/0.40%
[09] |   |   |   |   |   |   |   |   |   #getEntities 4573/22
[09] |   |   |   |   |   |   |   |   |   #getChunkCacheMiss 1353/6
[09] |   |   |   |   |   |   |   |   |   #getChunk 28482/141
[08] |   |   |   |   |   |   |   |   unspecified(4573/23) - 36.24%/0.36%
[08] |   |   |   |   |   |   |   |   rest(4573/23) - 23.66%/0.23%
[09] |   |   |   |   |   |   |   |   |   #getChunkCacheMiss 59/0
[09] |   |   |   |   |   |   |   |   |   #getChunk 65867/327
[09] |   |   |   |   |   |   |   |   |   #getChunkNow 531/2
```

有些条目像 `[03] tick(201/1) - 99.98%/39.57%`，它们是 `ProfilerFiller#push` 和 `pop` 的结果。这表示：

- `[03]` - 该 section 的深度。
- `tick` - section 名称。
    - 如果某段时间没有关联的子 section，则为 `unspecified`。
- `201` - 分析器运行期间该 section 被调用的次数。
- `1` - 单个 tick 内该 section 被调用的平均次数，向下取整。
- `99.98%` - 相对于父级所占用时间的百分比。
    - 对于第 0 层，它是某个 tick 所用时间的百分比。
    - 对于第 1 层，它是其父级所用时间的百分比。
- `39.57%` - 相对于整个 tick 所占用时间的百分比。

还有一些条目像 `[07] #tickNonPassenger 4585/22`，它们是 `ProfileFiller#incrementCounter` 的结果。这表示：

- `[07]` - 该 section 的深度。
- `#tickNonPassenger` - 被递增的计数器名称。
    - `#` 会自动添加到前面。
- `4585` - 分析器运行期间该计数器被递增的次数。
- `22` - 单个 tick 内该计数器被递增的平均次数，向下取整。

## 分析你自己的代码 {#profiling-your-own-code}

调试分析器对 `Entity` 和 `BlockEntity` 有基础支持。如果你想分析其他内容，可能需要像这样手动创建自己的 section：

```java
Profiler.get().push("yourSectionName");
//你想分析的代码
Profiler.get().pop();
```

现在你只需要在结果文件中搜索你的 section 名称。

[blockentity]: ../blockentities/index.md
[entity]: pathname:///docs/entities
