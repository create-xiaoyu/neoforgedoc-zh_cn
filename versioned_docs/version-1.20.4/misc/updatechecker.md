# NeoForge 更新检查器 {#neoforge-update-checker}

NeoForge 提供了一个非常轻量、可选择加入的更新检查框架。如果任何模组有可用更新，它会在主菜单和模组列表的“Mods”按钮上显示闪烁图标，并附带相应更新日志。它*不会*自动下载更新。

## 入门 {#getting-started}

你首先要做的是在 `mods.toml` 文件中指定 `updateJSONURL` 参数。该参数的值应是一个有效 URL，指向更新 JSON 文件。只要你的模组所有用户都能可靠访问，该文件可以托管在你自己的 Web 服务器、GitHub 或任何你想放的位置。

## 更新 JSON 格式 {#update-json-format}

JSON 本身的格式相对简单，如下所示：

```js
{
  "homepage": "<homepage/download page for your mod>",
  "<mcversion>": {
    "<modversion>": "<changelog for this version>", 
    // 列出给定 Minecraft 版本下你的模组的所有版本及其更新日志
    // ...
  },
  "promos": {
    "<mcversion>-latest": "<modversion>",
    // 声明给定 Minecraft 版本下你的模组最新的“前沿”版本
    "<mcversion>-recommended": "<modversion>",
    // 声明给定 Minecraft 版本下你的模组最新的“稳定”版本
    // ...
  }
}
```

这基本上不言自明，但有几点说明：

- `homepage` 下的链接是当模组过时时展示给用户的链接。
- NeoForge 使用内部算法判断你的模组某个版本字符串是否比另一个“更新”。大多数版本方案应该兼容，但如果你担心自己的方案是否受支持，请参阅 `ComparableVersion` 类。强烈建议遵循 [Maven 版本规则][mvnver]。
- 更新日志字符串可以使用 `\n` 分成多行。有些人更喜欢包含简短更新日志，然后链接到提供完整变更列表的外部站点。
- 手动输入数据可能很繁琐。你可以配置 `build.gradle`，让它在构建发布版时自动更新此文件，因为 Groovy 原生支持 JSON 解析。如何做到这一点留给读者练习。

- 一些示例可以在 [nocubes]、[Corail Tombstone][corail] 和 [Chisels & Bits 2][chisel] 这里找到。

## 获取更新检查结果 {#retrieving-update-check-results}

可以使用 `VersionChecker#getResult(IModInfo)` 获取 NeoForge 更新检查器的结果。可以通过 `ModContainer#getModInfo` 获取你的 `IModInfo`。可以在构造函数内部使用 `ModLoadingContext.get().getActiveContainer()`，或使用 `ModList.get().getModContainerById(<your modId>)`，或使用 `ModList.get().getModContainerByObject(<your mod instance>)` 获取你的 `ModContainer`。可以使用 `ModList.get().getModContainerById(<modId>)` 获取任何其他模组的 `ModContainer`。返回的对象有一个 `#status` 方法，表示版本检查状态。

| 状态 | 描述 |
|-----:|:-----|
| `FAILED` | 版本检查器无法连接到提供的 URL。 |
| `UP_TO_DATE` | 当前版本等于推荐版本。 |
| `AHEAD` | 如果没有 latest 版本，则当前版本比推荐版本更新。 |
| `OUTDATED` | 存在新的 recommended 或 latest 版本。 |
| `BETA_OUTDATED` | 存在新的 latest 版本。 |
| `BETA` | 当前版本等于或新于 latest 版本。 |
| `PENDING` | 请求的结果尚未完成，因此你应该稍后再试。 |

返回的对象还会包含目标版本，以及 `update.json` 中指定的任何更新日志行。

[mvnver]: ../gettingstarted/versioning.md
[nocubes]: https://cadiboo.github.io/projects/nocubes/update.json
[corail]: https://github.com/Corail31/tombstone_lite/blob/master/update.json
[chisel]: https://github.com/Aeltumn/Chisels-and-Bits-2/blob/master/update.json
