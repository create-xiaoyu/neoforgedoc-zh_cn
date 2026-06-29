---
sidebar_position: 1
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 非 Minecraft 依赖

非 Minecraft 依赖是既不是模组，也不是 Minecraft 或 NeoForge 自身所依赖内容的 artifact。默认情况下，NeoForge 在加载模组时不会加载非 Minecraft 依赖。对于开发环境，必须将它们添加为运行时依赖；而生产环境则应使用 [jar-in-jar 系统][jij]。

## 1.21.9 及以上 {#1219-and-above}

在 1.21.9 及以上版本运行 NeoForge，会在开发环境中加载 classpath 上可用的任何内容，包括非 minecraft 依赖。这意味着添加库就像添加任何其他 gradle 依赖一样简单：

```gradle
// 这会在编译时和运行时添加该库
// 实际上，这应被 'jarJar' 包裹，
// 以便将该库包含进你的 jar
implementation 'com.example:example:1.0'
```

## 1.21.8 及以下 {#1218-and-below}

在 1.21.8 及以下版本运行 NeoForge，还需要将库添加到运行时 classpath：

<Tabs defaultValue="mdg">
<TabItem value="mdg" label="ModDevGradle">

```gradle
dependencies {
    // 这是在编译时添加该库所必需的
    implementation 'com.example:example:1.0'
    // 这会将该库添加到所有 run 中
    additionalRuntimeClasspath 'com.example:example:1.0'
}
```

</TabItem>
<TabItem value="ng" label="NeoGradle">

```gradle
dependencies {
    implementation 'com.example:example:1.0'
}

runs {
    configureEach {
        dependencies {
            // highlight-next-line
            runtime 'com.example:example:1.0'
        }
    }
}
```

或者，你可以使用一个配置：

```gradle
configurations {
    libraries
    // 这会确保你添加到 libraries 配置的所有依赖
    // 也会被添加到 implementation 配置
    // 这样，你只需要为运行时和编译依赖写一条依赖声明
    implementation.extendsFrom libraries
}

dependencies {
    libraries 'com.example:example:1.0'
}

runs {
    configureEach {
        dependencies {
            // highlight-next-line
            runtime project.configurations.libraries
        }
    }
}
```

</TabItem>
</Tabs>

[jij]: jarinjar.md
