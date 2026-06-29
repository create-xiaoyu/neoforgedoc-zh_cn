import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Parchment

[Parchment] 是一组由社区提供的映射，包含**参数名称**和 **javadocs**，用于增强 Mojang 发布的官方名称。使用 parchment 后，你可以为大多数 Minecraft 方法获得参数名称，而不是没有描述性的 `p_` 名称。

## 配置 parchment {#configuring-parchment}

最基础的配置是在 `gradle.properties` 中使用以下属性：

<Tabs defaultValue="mdg">
<TabItem value="mdg" label="ModDevGradle">

```properties
# 此 Parchment 版本所对应的 Minecraft 版本
neoForge.parchment.minecraftVersion=1.20.2
# Parchment 映射版本
neoForge.parchment.mappingsVersion=2023.12.10
```

</TabItem>
<TabItem value="ng" label="NeoGradle">

```properties
# 此 Parchment 版本所对应的 Minecraft 版本
neogradle.subsystems.parchment.minecraftVersion=1.20.2
# Parchment 映射版本
neogradle.subsystems.parchment.mappingsVersion=2023.12.10
```

</TabItem>
</Tabs>

该子系统也有 Gradle DSL，并支持更多参数，以下 Gradle 片段会进行说明：

<Tabs defaultValue="mdg">
<TabItem value="mdg" label="ModDevGradle">

```gradle
neoForge {
    parchment {
        // 创建这些 Parchment 映射时所面向的 Minecraft 版本。
        // 它不一定需要与你的模组目标 Minecraft 版本匹配
        // 默认使用 Gradle 属性 neoForge.parchment.minecraftVersion 的值
        minecraftVersion = "1.20.2"
        
        // 要应用的 Parchment 映射版本。
        // 可在 https://parchmentmc.org/docs/getting-started 查看列表。
        // 默认使用 Gradle 属性 neoForge.parchment.mappingsVersion 的值
        mappingsVersion = "2023.12.10"
        
        // 覆盖要使用的 Parchment artifact 的完整 Maven 坐标
        // 默认根据 minecraftVersion 和 mappingsVersion 属性计算。
        // 如果你显式设置此属性，minecraftVersion 和 mappingsVersion 会被忽略。
        // parchmentArtifact = "org.parchmentmc.data:parchment-$minecraftVersion:$mappingsVersion:checked@zip"
        
        // 当参数与方法内其他名称冲突时，参数会附加此前缀。
        // 默认为 `p_`。你可以将此属性设置为空字符串以禁用冲突解决，
        // 例如，当你使用已检查版本的 parchment，而它已经包含前缀时。
        // conflictResolutionPrefix = ''

        // 可用于显式禁用此子系统。默认情况下，只要设置了
        // parchmentArtifact，或 minecraftVersion 和 mappingsVersion，它就会自动启用。
        // enabled = true
    }
}
```

</TabItem>
<TabItem value="ng" label="NeoGradle">

```gradle
subsystems {
    parchment {
        // 创建这些 Parchment 映射时所面向的 Minecraft 版本。
        // 它不一定需要与你的模组目标 Minecraft 版本匹配
        // 默认使用 Gradle 属性 neogradle.subsystems.parchment.minecraftVersion 的值
        minecraftVersion = "1.20.2"
        
        // 要应用的 Parchment 映射版本。
        // 可在 https://parchmentmc.org/docs/getting-started 查看列表。
        // 默认使用 Gradle 属性 neogradle.subsystems.parchment.mappingsVersion 的值
        mappingsVersion = "2023.12.10"
        
        // 覆盖要使用的 Parchment artifact 的完整 Maven 坐标
        // 默认根据 minecraftVersion 和 mappingsVersion 属性计算。
        // 如果你显式设置此属性，minecraftVersion 和 mappingsVersion 会被忽略。
        // 内置默认值也可以通过 Gradle 属性 neogradle.subsystems.parchment.parchmentArtifact 覆盖
        // parchmentArtifact = "org.parchmentmc.data:parchment-$minecraftVersion:$mappingsVersion:checked@zip"
        
        // 覆盖用于应用 Parchment 映射的工具的完整 Maven 坐标
        // 参见 https://github.com/neoforged/JavaSourceTransformer
        // 内置默认值也可以通过 Gradle 属性 neogradle.subsystems.parchment.toolArtifact 覆盖
        // toolArtifact = "net.neoforged.jst:jst-cli-bundle:1.0.30"
        
        // 当参数与方法内其他名称冲突时，参数会附加此前缀。
        // 默认为 `p_`。你可以将此属性设置为空字符串以禁用冲突解决，
        // 例如，当你使用已检查版本的 parchment，而它已经包含前缀时。
        // conflictPrefix = ''

        // 如果你不想在启用应用 Parchment 映射时自动添加
        // https://maven.parchmentmc.org/ 仓库，请将此项设为 false
        // 内置默认值也可以通过 Gradle 属性 neogradle.subsystems.parchment.addRepository 覆盖
        // addRepository = true
        
        // 可用于显式禁用此子系统。默认情况下，只要设置了
        // parchmentArtifact，或 minecraftVersion 和 mappingsVersion，它就会自动启用。
        // 内置默认值也可以通过 Gradle 属性 neogradle.subsystems.parchment.enabled 覆盖
        // enabled = true
    }
}
```

</TabItem>
</Tabs>

:::tip
你可以在 Parchment 的[文档](https://parchmentmc.org/docs/getting-started)中找到最新 Parchment 版本。
:::

[Parchment]: https://parchmentmc.org/
