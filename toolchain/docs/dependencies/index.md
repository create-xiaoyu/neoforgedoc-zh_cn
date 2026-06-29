# 依赖

依赖不仅用于在模组之间开发互操作性，或向游戏添加额外库，它还决定了要面向哪个 Minecraft 版本进行开发。本文将快速概述如何修改 `repositories` 和 `dependencies` 块，以向开发环境添加依赖。

:::note

本文不会深入解释 Gradle 概念。强烈建议在继续之前阅读 [Gradle 依赖管理指南][guide]。

:::

## 模组依赖 {#mod-dependencies}

所有模组依赖都像其他 artifact 一样添加。

```gradle
dependencies {
    // 假设我们有一个 artifact 'examplemod'，可以从指定仓库获取
    implementation 'com.example:examplemod:1.0'
}
```

### 本地模组依赖 {#local-mod-dependencies}

如果你想依赖的模组无法在 maven 仓库（例如 [Maven Central][central]、[CurseMaven]、[Modrinth]）中找到，可以改用[平面目录][flat]添加模组依赖：

```gradle
repositories {
    // 将项目目录中的 'libs' 文件夹添加为平面目录
    flatDir {
        dir 'libs'
    }
}

dependencies {
    // ...

    // 给定某个 <group>:<name>:<version>:<classifier（默认为 None）>
    //   以及扩展名 <ext（默认为 jar）>
    // 平面目录中的 artifact 会按以下顺序解析：
    // - <name>-<version>.<ext>
    // - <name>-<version>-<classifier>.<ext>
    // - <name>.<ext>
    // - <name>-<classifier>.<ext>

    // 如果显式指定了 classifier，
    //  带有该 classifier 的 artifact 会优先：
    // - examplemod-1.0-api.jar
    // - examplemod-api.jar
    // - examplemod-1.0.jar
    // - examplemod.jar
    implementation 'com.example:examplemod:1.0:api'
}
```

:::note
group 名称可以是任何内容，但对于平面目录条目来说不能为空，因为解析 artifact 文件时不会检查它们。
:::

[guide]: https://docs.gradle.org/8.14.3/userguide/dependency_management.html

[central]: https://central.sonatype.com/
[CurseMaven]: https://cursemaven.com/
[Modrinth]: https://docs.modrinth.com/docs/tutorials/maven/

[flat]: https://docs.gradle.org/8.14.3/userguide/supported_repository_types.html#sec:flat-dir-resolver
