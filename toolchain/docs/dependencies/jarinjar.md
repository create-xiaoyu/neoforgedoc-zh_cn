# Jar-in-Jar

Jar-in-Jar 是一种从模组自身 jar 内部加载模组依赖的方式。为实现这一点，Jar-in-Jar 会在构建时于 `META-INF/jarjar/metadata.json` 中生成一个元数据 json，其中包含要从 jar 内部加载的 artifact。

Jar-in-Jar 是完全可选的系统。它会将 `jarJar` 配置中的所有依赖包含进 `jarJar` 任务。

## 添加依赖 {#adding-dependencies}

你可以使用 `jarJar` 配置添加要包含在你的 jar 内部的依赖。Jar-in-Jar 是一个协商系统，默认会从 `prefer` 版本创建并包含最高版本。

```gradle
// 在 build.gradle 中
dependencies {
    // 针对 examplelib 的受支持版本编译并包含它
    //   从 2.0（含）开始
    jarJar(implementation(group: 'com.example', name: 'examplelib')) {
        version {
            // 在你的工作区中使用并打包进模组 jar 的版本
            prefer '2.0'
        }
    }
}
```

如果你的库只应在精确版本范围内工作，而不是从首选版本到可用最高版本之间都工作，可以将 `strictly` 配置为你的模组兼容的范围：

```gradle
// 在 build.gradle 中
dependencies {
    // 针对 examplelib 的最高受支持版本编译
    //   范围为 2.0（含）到 3.0（不含）
    jarJar(implementation(group: 'com.example', name: 'examplelib') {
        version {
            // 设置 examplelib 的受支持版本
            //   范围为 2.0（含）到 3.0（不含）
            strictly '[2.0,3.0)'
            // 在你的工作区中使用并打包进模组 jar 的版本
            prefer '2.8.0'
        }
    }
}
```
