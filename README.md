# NeoForged 文档

此仓库用于存放 NeoForge（Minecraft 模组开发 API）的文档。它还包含 NeoGradle 的文档；NeoGradle 是一个 Gradle 插件，用于开发 NeoForge 以及使用 NeoForge 的模组。

本文档使用 [Docusaurus 3](https://docusaurus.io) 构建。

## 贡献

你可以阅读[文档中的贡献指南](https://docs.neoforged.net/contributing/)。

如果你想为文档做贡献，请 fork 并 clone 此仓库。

本文档使用 Node.js 18。你可以手动安装它，也可以使用支持 `.node-version` 或 `.nvmrc` 的版本管理器。对于大多数版本管理器，可以使用 `install` 和/或 `use` 命令来设置正确的 Node.js 版本。

例如：

```bash
nvm install # 或 'nvs use'
```

如果你想通过实时开发服务器在本地预览文档网站，可以运行以下命令。大多数更改都会实时反映，无需重启服务器。

```bash
npm install
npm run start
```

### 构建 {#building}

如果你想构建可部署的静态文档版本，可以运行以下命令：

```bash
npm run build
```

此命令会在 `build` 目录中生成静态内容，并可由任何静态内容托管服务提供访问。
