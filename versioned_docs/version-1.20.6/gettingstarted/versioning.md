# 版本命名 {#versioning}

本文会拆解 Minecraft 和 NeoForge 的版本命名方式，并给出一些模组版本命名建议。

## Minecraft

Minecraft 使用[语义化版本][semver]。语义化版本（简称 “semver”）采用 `major.minor.patch` 格式。例如，Minecraft 1.20.2 的主版本号是 1，次版本号是 20，补丁版本号是 2。

自 2011 年 Minecraft 1.0 引入以来，Minecraft 一直使用 `1` 作为主版本号。在那之前，版本命名方案经常变化，曾有 `a1.1`（Alpha 1.1）、`b1.7.3`（Beta 1.7.3），甚至完全不遵循清晰版本方案的 `infdev` 版本。由于 `1` 这个主版本号已经维持了十多年，再加上 Minecraft 2 这个内部玩笑，人们通常认为它不太可能改变。

### 快照 {#snapshots}

快照偏离了标准 semver 方案。它们标记为 `YYwWWa`，其中 `YY` 表示年份的后两位（例如 `23`），`WW` 表示该年的周数（例如 `01`）。例如，快照 `23w01a` 就是在 2023 年第一周发布的快照。

`a` 后缀用于同一周发布两个快照的情况（第二个快照会命名为类似 `23w01b`）。Mojang 过去偶尔使用过这种形式。替代后缀也曾用于像 `20w14infinite` 这样的快照，它是 [2020 年无限维度愚人节玩笑][infinite]。

### 预发布版和候选发布版 {#pre-releases-and-release-candidates}

当一个快照周期接近完成时，Mojang 会开始发布所谓的预发布版。预发布版被视为某个版本的功能完整版本，只专注于 bug 修复。它们使用目标版本的 semver 记法，并追加 `-preX` 后缀。例如，1.20.2 的第一个预发布版名为 `1.20.2-pre1`。可以有、且通常会有多个预发布版，并相应追加 `-pre2`、`-pre3` 等。

类似地，当预发布周期完成时，Mojang 会发布候选发布版 1（为版本追加 `-rc1`，例如 `1.20.2-rc1`）。Mojang 的目标是拥有一个如果没有更多 bug 就能发布的候选发布版。不过，如果出现意外 bug，也可能会有 `-rc2`、`-rc3` 等版本，类似预发布版。

## NeoForge

NeoForge 使用一种改编过的 semver 系统：主版本号是 Minecraft 的次版本号，次版本号是 Minecraft 的补丁版本号，补丁版本号才是“实际”的 NeoForge 版本。因此，例如 NeoForge 20.2.59 是面向 Minecraft 1.20.2 的第 60 个版本（从 0 开始计数）。开头的 `1` 被省略，因为它极不可能改变；原因见[上文][minecraft]。

NeoForge 中有少数位置也使用 [Maven 版本范围][mvr]，例如 [`neoforge.mods.toml`][neoforgemodstoml] 文件中的 Minecraft 和 NeoForge 版本范围。它们大体上兼容 semver，但并不完全兼容（例如 `pre` 标签不会被它考虑）。

## 模组 {#mods}

并不存在绝对最佳的版本命名系统。不同的开发风格、项目范围等都会影响对版本命名系统的选择。有时也可以组合使用多个版本命名系统。本节尝试通过真实示例概述一些常见版本命名系统。

通常，模组文件名类似 `modid-<version>.jar`。因此，如果我们的模组 ID 是 `examplemod`，版本是 `1.2.3`，模组文件就会命名为 `examplemod-1.2.3.jar`。

:::note
版本命名系统是建议，而不是强制执行的规则。尤其是何时改变（“提升”）版本号、以及如何改变版本号。如果你想使用不同的版本命名系统，没有人会阻止你。
:::

### 语义化版本 {#semantic-versioning}

语义化版本（“semver”）由三部分组成：`major.minor.patch`。当代码库发生重大变化时提升主版本号，这通常与重大新功能和 bug 修复相关。引入次要功能时提升次版本号，而仅包含 bug 修复的更新则提升补丁版本号。

通常认为任何 `0.x.x` 版本都是开发版本；当第一个（完整）发布版推出时，版本应提升到 `1.0.0`。

“次版本用于功能、补丁版本用于 bug 修复”这一规则在实践中经常被忽略。一个很流行的例子就是 Minecraft 本身，它通过次版本号发布大型功能，通过补丁版本号发布小型功能，并在快照中修复 bug（见上文）。

根据模组更新频率不同，这些数字可以更小也可以更大。例如，[Supplementaries][supplementaries] 在撰写时版本为 `2.6.31`。三位数甚至四位数，尤其是在 `patch` 部分，都是完全可能的。

### “缩减”和“扩展” semver {#reduced-and-expanded-semver}

有时可以看到只有两个数字的 semver。这是一种“缩减”的 semver，或“两段式” semver。它们的版本号只有 `major.minor` 方案。这常见于只添加少量简单对象、因此很少需要更新（除 Minecraft 版本更新外）的小型模组，往往永远停留在 `1.0`。

“扩展” semver，或“四段式” semver，包含四个数字（例如 `1.0.0.0`）。根据模组不同，格式可以是 `major.api.minor.patch`，或 `major.minor.patch.hotfix`，也可以完全不同，没有标准做法。

对于 `major.api.minor.patch`，`major` 版本与 `api` 版本解耦。这意味着 `major`（功能）部分和 `api` 部分可以独立提升。这常见于公开 API 供其他模组作者使用的模组。例如，[Mekanism][mekanism] 在撰写时版本为 10.4.5.19。

对于 `major.minor.patch.hotfix`，补丁级别被拆成两部分。这是 [Create][create] 模组使用的方案，它在撰写时版本为 0.5.1f。请注意，Create 使用字母表示热修复，而不是第四个数字，以便保持与常规 semver 兼容。

:::info
缩减 semver、扩展 semver、两段式 semver 和四段式 semver 都不是任何官方术语或标准化格式。
:::

### Alpha、Beta、Release

与 Minecraft 本身类似，模组开发通常会采用软件工程中经典的 `alpha`/`beta`/`release` 阶段，其中 `alpha` 表示不稳定/实验性版本（有时也称为 `experimental` 或 `snapshot`），`beta` 表示半稳定版本，`release` 表示稳定版本（有时也称为 `stable`）。

一些模组使用主版本号表示 Minecraft 版本提升。一个例子是 [JEI][jei]，它对 Minecraft 1.19.2 使用 `13.x.x.x`，对 1.19.4 使用 `14.x.x.x`，对 1.20.1 使用 `15.x.x.x`（没有 1.19.3 和 1.20.0 的版本）。其他模组会把标签追加到模组名称上，例如 [Minecolonies][minecolonies] 模组在撰写时为 `1.1.328-BETA`。

### 包含 Minecraft 版本 {#including-the-minecraft-version}

在文件名中包含模组面向的 Minecraft 版本很常见。这让最终用户更容易看出某个模组适用于哪个 Minecraft 版本。常见位置是在模组版本之前或之后，前者比后者更常见。例如，面向 1.20.2 的 JEI 版本 `16.0.0.28`（撰写时最新）可以变成 `jei-1.20.2-16.0.0.28` 或 `jei-16.0.0.28-1.20.2`。

### 包含模组加载器 {#including-the-mod-loader}

你大概知道，NeoForge 不是唯一的模组加载器，许多模组开发者会同时在多个平台开发。因此，需要一种方式区分同一个模组、同一版本、但面向不同模组加载器的两个文件。

通常做法是在名称中的某处包含模组加载器。`jei-neoforge-1.20.2-16.0.0.28`、`jei-1.20.2-neoforge-16.0.0.28` 或 `jei-1.20.2-16.0.0.28-neoforge` 都是有效写法。对于其他模组加载器，`neoforge` 部分会替换为 `forge`、`fabric`、`quilt`，或你可能与 NeoForge 一起开发的任何其他模组加载器。

### 关于 Maven 的说明 {#a-note-on-maven}

Maven 是用于托管依赖的系统，它使用的版本命名系统在一些细节上不同于 semver（尽管总体 `major.minor.patch` 模式保持相同）。相关的 [Maven 版本范围（MVR）][mvr]系统在 NeoForge 的一些位置使用（见[上文][neoforge]）。选择版本命名方案时，应确保它与 MVR 兼容，否则模组将无法依赖你的模组的特定版本！

[create]: https://www.curseforge.com/minecraft/mc-mods/create
[infinite]: https://minecraft.wiki/w/Java_Edition_20w14∞
[jei]: https://www.curseforge.com/minecraft/mc-mods/jei
[mekanism]: https://www.curseforge.com/minecraft/mc-mods/mekanism
[minecolonies]: https://www.curseforge.com/minecraft/mc-mods/minecolonies
[minecraft]: #minecraft
[neoforgemodstoml]: modfiles.md#neoforgemodstoml
[mvr]: https://maven.apache.org/enforcer/enforcer-rules/versionRanges.html
[mvr]: https://maven.apache.org/ref/3.5.2/maven-artifact/apidocs/org/apache/maven/artifact/versioning/ComparableVersion.html
[neoforge]: #neoforge
[pre]: #pre-releases
[rc]: #release-candidates
[semver]: https://semver.org/
[supplementaries]: https://www.curseforge.com/minecraft/mc-mods/supplementaries
