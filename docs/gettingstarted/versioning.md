# 版本命名

本文会拆解 Minecraft 和 NeoForge 的版本命名方式，并给出一些模组版本命名建议。

## Minecraft

Minecraft 的版本命名方案多年来发生过变化。

从 1.0 到 1.21.11 的版本遵循一种受[语义化版本][semver]启发的格式：`major.minor.<patch>`，其中补丁版本为了简洁有时会省略。这类版本的例子包括 1.21 和 1.21.11。

26.1 及以上版本遵循一种受[日历版本][calver]启发的格式：`year.release.<patch>`，其中补丁版本为了简洁有时会省略。这类版本的例子包括 26.1 和 26.1.1。

### 早期发布时代

在游戏正式发布之前，版本命名方案经常变化，出现过 `a1.1`（Alpha 1.1）、`b1.7.3`（Beta 1.7.3），甚至还有完全没有清晰版本方案的 `infdev` 版本。

### 大型更新时代

当游戏以 Minecraft 1.0 正式发布时，它采用了新的版本命名方案：用 `1` 作为主版本号，第二个数字表示（通常为年度）大型更新，第三个数字表示小版本和补丁。例如，Minecraft 1.20.2 的主版本号是 1，次版本号是 20，补丁版本号是 2。这个格式从 2011 年 Minecraft 1.0 引入开始使用，一直持续到 2026 年初的 26.1 更新。这个格式运行良好，直到 Minecraft 开始发布 drop；由于 drop 属于小型更新，只会递增补丁版本，导致 1.21 更新持续了将近两年。

#### 快照

1.21.11 及以下版本的快照偏离了标准版本命名方案。它们标记为 `YYwWWa`，其中 `YY` 表示年份的后两位（例如 `23`），`WW` 表示该年的周数（例如 `01`）。例如，快照 `23w01a` 就是在 2023 年第一周发布的快照。

`a` 后缀用于同一周发布两个快照的情况（第二个快照会命名为类似 `23w01b` 的形式）。Mojang 过去偶尔使用过这种方式。替代后缀也曾用于 `20w14infinite` 这样的快照，它对应 [2020 年无限维度愚人节玩笑][infinite]。

<a id="release-candidates"></a>

#### 预发布版和候选发布版 {#pre-releases}

当一个快照周期接近完成时，Mojang 会开始发布所谓的预发布版。预发布版被视为该版本的功能完整版本，重点只放在错误修复上。它们使用目标版本的语义化版本记法，并追加 `-preX` 后缀。例如，1.20.2 的第一个预发布版名为 `1.20.2-pre1`。预发布版可以有多个，而且通常确实会有多个，后缀会相应变为 `-pre2`、`-pre3` 等。

类似地，当预发布周期结束后，Mojang 会发布候选发布版 1（在版本后追加 `-rc1`，例如 `1.20.2-rc1`）。Mojang 的目标是准备一个候选发布版，如果不再出现错误，就可以直接发布。不过，如果出现意外错误，也可能会有 `-rc2`、`-rc3` 等版本，和预发布版类似。

### 游戏 Drop 时代

由于 Mojang 决定从“年度大型更新加全年补丁”的模式改为季度游戏 drop，它也决定将 Minecraft 的版本命名改为新的 `year.release.<patch>` 格式。例如，26.1 将是第一个采用这种新版本命名的版本，表示 2026 年的第一个 drop。如果需要发布热修复，它会是 26.1.1；2026 年的第二个 drop 则会是 26.2。

#### 快照、预发布版和候选发布版

在下一个更新开发过程中，Mojang 会发布称为快照的早期版本。快照会快速改变游戏的各个方面，并且相当不稳定，但它们也是观察下一个更新发展方向的好方式。26.1 及以上版本的快照使用目标版本的日历版本记法，并追加 `-snapshot-X` 后缀。例如，26.1-snapshot-1 是即将到来的 26.1 更新的第一个快照，后续快照会标记为 `snapshot-2` 或 `snapshot-3`。

当一个快照周期接近完成时，Mojang 会开始发布所谓的预发布版。预发布版被视为该版本的功能完整版本，重点只放在错误修复上。类似地，这些版本会追加 `-pre-X` 后缀。例如，26.1 的第一个预发布版名为 `26.1-pre-1`。预发布版可以有多个，而且通常确实会有多个，后缀会相应变为 `-pre-2`、`-pre-3` 等。

类似地，当预发布周期结束后，Mojang 会发布候选发布版 1（在版本后追加 `-rc1`，例如 `26.1-rc-1`）。Mojang 的目标是准备一个候选发布版，如果不再出现错误，就可以直接发布。不过，如果出现意外错误，也可能会有 `-rc-2`、`-rc-3` 等版本，和预发布版类似。

## NeoForge

NeoForge 使用一种经过调整的语义化版本系统：主版本号是 Minecraft 的次版本号，次版本号是 Minecraft 的补丁版本号，补丁版本号才是“实际”的 NeoForge 版本。例如，NeoForge 20.2.59 是 Minecraft 1.20.2 的第 60 个版本（从 0 开始计数）。以 `1` 开头的版本曾经省略了这个 `1`，因为当时认为它不会改变。当事实证明并非如此时，NeoForge 的版本命名改为包含完整的 Minecraft 版本号，并在需要时用 `0` 占据补丁版本号的位置。例如，NeoForge 26.1.0.5-beta 是 Minecraft 26.1 的第 6 个版本。

NeoForge 中还有一些地方使用 [Maven 版本范围][mvr]，例如 [`neoforge.mods.toml`][neoforgemodstoml] 文件中的 Minecraft 和 NeoForge 版本范围。它们大体上与语义化版本兼容，但并不完全兼容（例如它不会考虑 `pre` 标签）。

## 模组

不存在绝对最好的版本命名系统。不同的开发风格、项目范围等都会影响版本命名系统的选择。有时也可以组合使用多种版本命名系统。本节会概述一些常见的版本命名系统，并配合真实示例说明。

通常，模组文件名类似 `modid-<version>.jar`。因此，如果我们的模组 ID 是 `examplemod`，版本是 `1.2.3`，模组文件就会命名为 `examplemod-1.2.3.jar`。

:::note
版本命名系统是建议，而不是强制执行的规则。尤其是在何时更改（“递增”）版本、以及如何更改版本方面更是如此。如果你想使用不同的版本命名系统，没有人会阻止你。
:::

### 语义化版本

语义化版本（“semver”）由三部分组成：`major.minor.patch`。当代码库发生重大变化时，通常会递增主版本号，这通常与重大新功能和错误修复相关。引入小功能时会递增次版本号，而仅包含错误修复的更新会递增补丁版本号。

人们通常认为任何 `0.x.x` 版本都是开发版本；当首次（完整）发布时，版本应递增到 `1.0.0`。

“次版本用于功能、补丁版本用于错误修复”这条规则在实践中经常被忽略。一个常见例子就是 Minecraft 本身，它通过次版本号发布大型功能，通过补丁版本号发布小功能，并在快照中修复错误（见上文）。

根据模组更新频率不同，这些数字可以更小，也可以更大。例如，[Supplementaries][supplementaries] 在撰写本文时的版本是 `2.6.31`。三位数甚至四位数，尤其是在 `patch` 部分，都是完全可能的。

### “精简版”和“扩展版”语义化版本

有时会看到只有两个数字的语义化版本。这是一种“精简版”语义化版本，或者说“两段式”语义化版本。它们的版本号只有 `major.minor` 结构。这常用于只添加少量简单对象的小型模组，因此除 Minecraft 版本更新外很少需要更新，常常会永远停留在 `1.0`。

“扩展版”语义化版本，或者说“四段式”语义化版本，拥有四个数字（例如 `1.0.0.0`）。根据模组不同，其格式可以是 `major.api.minor.patch`，也可以是 `major.minor.patch.hotfix`，或完全不同的形式；这里没有标准做法。

对于 `major.api.minor.patch`，`major` 版本与 `api` 版本是解耦的。这意味着 `major`（功能）部分和 `api` 部分可以独立递增。这常用于向其他模组作者暴露 API 的模组。例如，[Mekanism][mekanism] 在撰写本文时的版本是 10.4.5.19。

对于 `major.minor.patch.hotfix`，补丁层级被拆成了两部分。[Create][create] 模组采用了这种做法，它在撰写本文时的版本是 0.5.1f。请注意，为了保持与常规语义化版本兼容，Create 使用字母而不是第四个数字来表示热修复。

:::info
精简版语义化版本、扩展版语义化版本、两段式语义化版本和四段式语义化版本都不是官方术语，也不是任何形式的标准化格式。
:::

### Alpha、Beta、Release

和 Minecraft 本身一样，模组开发通常也会采用软件工程中经典的 `alpha`/`beta`/`release` 阶段：`alpha` 表示不稳定/实验性版本（有时也称为 `experimental` 或 `snapshot`），`beta` 表示半稳定版本，`release` 表示稳定版本（有时也用 `stable` 代替 `release`）。

有些模组会使用主版本号来表示 Minecraft 版本升级。一个例子是 [JEI][jei]，它为 Minecraft 1.19.2 使用 `13.x.x.x`，为 1.19.4 使用 `14.x.x.x`，为 1.20.1 使用 `15.x.x.x`（没有 1.19.3 和 1.20.0 的版本）。其他模组会将标签追加到模组名称中，例如 [Minecolonies][minecolonies] 模组在撰写本文时的版本是 `1.1.328-BETA`。

### 包含 Minecraft 版本

在文件名中包含模组对应的 Minecraft 版本很常见。这样终端用户可以更容易看出模组适用于哪个 Minecraft 版本。常见位置是在模组版本之前或之后，其中前者更普遍。例如，面向 1.20.2 的 JEI 版本 `16.0.0.28`（撰写本文时的最新版本）会变成 `jei-1.20.2-16.0.0.28` 或 `jei-16.0.0.28-1.20.2`。

### 包含模组加载器

你可能已经知道，NeoForge 并不是唯一的模组加载器，而且许多模组开发者会在多个平台上开发。因此，需要一种方式来区分同一模组、同一版本、但面向不同模组加载器的两个文件。

通常，这会通过在名称中的某处包含模组加载器来实现。`jei-neoforge-1.20.2-16.0.0.28`、`jei-1.20.2-neoforge-16.0.0.28` 或 `jei-1.20.2-16.0.0.28-neoforge` 都是有效做法。对于其他模组加载器，`neoforge` 部分会替换为 `forge`、`fabric`、`quilt`，或你在 NeoForge 之外同时开发所面向的其他模组加载器。

### 关于 Maven 的说明

Maven 是用于依赖托管的系统，它使用的版本命名系统在一些细节上不同于语义化版本（尽管总体的 `major.minor.patch` 模式保持不变）。相关的 [Maven 版本范围（MVR）][mvr]系统会在 NeoForge 的一些地方使用（见[上文][neoforge]）。选择你的版本命名方案时，应确保它与 MVR 兼容，否则其他模组将无法依赖你的模组的特定版本！

[create]: https://www.curseforge.com/minecraft/mc-mods/create
[infinite]: https://minecraft.wiki/w/Java_Edition_20w14∞
[jei]: https://www.curseforge.com/minecraft/mc-mods/jei
[mekanism]: https://www.curseforge.com/minecraft/mc-mods/mekanism
[minecolonies]: https://www.curseforge.com/minecraft/mc-mods/minecolonies
[minecraft]: #minecraft
[neoforgemodstoml]: modfiles.md#neoforgemodstoml
[mvr]: https://maven.apache.org/enforcer/enforcer-rules/versionRanges.html
[mvr]: https://maven.apache.org/ref/3.9.9/maven-artifact/apidocs/org/apache/maven/artifact/versioning/ComparableVersion.html
[neoforge]: #neoforge
[pre]: #pre-releases
[rc]: #release-candidates
[semver]: https://semver.org/
[calver]: https://calver.org/
[supplementaries]: https://www.curseforge.com/minecraft/mc-mods/supplementaries
