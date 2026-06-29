# 纹理 {#textures}

Minecraft 中的所有纹理都是位于某个命名空间的 `textures` 文件夹内的 PNG 文件。不支持 JPG、GIF 和其他图像格式。引用纹理的[资源位置][rl]路径通常相对于 `textures` 文件夹，因此，例如资源位置 `examplemod:block/example_block` 指向的纹理文件是 `assets/examplemod/textures/block/example_block.png`。

纹理尺寸通常应为 2 的幂，例如 16x16 或 32x32。与旧版本不同，现代 Minecraft 原生支持大于 16x16 的方块和物品纹理尺寸。对于不是 2 的幂、但你无论如何都会自己渲染的纹理（例如 GUI 背景），请创建一个大小为下一个可用 2 的幂的空文件（通常为 256x256），并把纹理放在该文件左上角，其余部分保持为空。实际绘制纹理的尺寸随后可以在使用该纹理的代码中设置。

## 纹理元数据 {#texture-metadata}

纹理元数据可以在一个与纹理同名、但额外带有 `.mcmeta` 后缀的文件中指定。例如，位于 `textures/block/example.png` 的动画纹理需要一个配套的 `textures/block/example.png.mcmeta` 文件。`.mcmeta` 文件格式如下（全部可选）：

```json5
{
    // 如果需要，纹理是否会被模糊处理。默认为 false。
    // 目前由 codec 指定，但除此之外在文件和代码中都未使用。
    "blur": true,
    // 如果需要，纹理是否会被钳制。默认为 false。
    // 目前由 codec 指定，但除此之外在文件和代码中都未使用。
    "clamp": true,
    "gui": {
        // 指定需要时纹理如何缩放。可以是以下三者之一：
        "scaling": {
            "type": "stretch" // 默认值
        },
        "scaling": {
            "type": "tile",
            "width": 16,
            "height": 16
        },
        "scaling": {
            // 类似 "tile"，但允许指定边框偏移。
            "type": "nine_slice",
            "width": 16,
            "height": 16,
            // 也可以是单个 int，此时会作为四个边的值。
            "border": {
                "left": 0,
                "top": 0,
                "right": 0,
                "bottom": 0
            }
        }
    },
    // 见下文。
    "animation": {}
}
```

## 动画纹理 {#animated-textures}

Minecraft 原生支持方块和物品的动画纹理。动画纹理由一个纹理文件组成，其中不同动画阶段按上下排列。例如，一个带 8 个阶段的 16x16 动画纹理会表示为一个 16x128 的 PNG 文件。

若要真正进行动画播放，而不是仅作为扭曲的纹理显示，纹理元数据中必须存在一个 `animation` 对象。该子对象可以为空，但也可以包含以下可选条目：

```json5
{
    "animation": {
        // 帧播放的自定义顺序。如果省略，则从上到下播放。
        "frames": [1, 0],
        // 一帧在切换到下一个动画阶段前停留多久，单位为帧。默认为 1。
        "frametime": 5,
        // 是否在动画阶段之间插值。默认为 false。
        "interpolate": true,
        // 一个动画阶段的宽度和高度。如果省略，两者都使用纹理宽度。
        "width": 12,
        "height": 12
    }
}
```

[rl]: ../../misc/resourcelocation.md
