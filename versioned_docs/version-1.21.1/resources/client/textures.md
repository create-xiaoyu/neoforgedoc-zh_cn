# 纹理

Minecraft 中所有纹理都是 PNG 文件，位于某个命名空间的 `textures` 文件夹内。不支持 JPG、GIF 和其他图像格式。引用纹理的[标识符][identifiers]路径通常相对于 `textures` 文件夹，因此，例如标识符 `examplemod:block/example_block` 指向 `assets/examplemod/textures/block/example_block.png` 中的纹理文件。

纹理的尺寸通常应为 2 的幂，例如 16x16 或 32x32。与旧版本不同，现代 Minecraft 原生支持大于 16x16 的方块和物品纹理尺寸。对于尺寸不是 2 的幂、但反正由你自己渲染的纹理（例如 GUI 背景），请创建一个下一个可用 2 的幂尺寸的空文件（通常是 256x256），并把你的纹理放在该文件左上角，文件其余部分留空。随后可以在使用该纹理的代码中设置实际绘制纹理的尺寸。

## 纹理元数据 {#texture-metadata}

纹理元数据可以在一个与纹理同名、但额外带有 `.mcmeta` 后缀的文件中指定。例如，位于 `textures/block/example.png` 的动画纹理需要一个配套的 `textures/block/example.png.mcmeta` 文件。`.mcmeta` 文件格式如下（全部可选）：

```json5
{
    // 通用纹理的元数据
    "texture": {
        // 是否在需要时模糊纹理。默认为 false。
        // 当前由 codec 指定，但除此之外在文件和代码中都未使用。
        "blur": true,
        // 是否在需要时钳制纹理。默认为 false。
        // 当前由 codec 指定，但除此之外在文件和代码中都未使用。
        "clamp": true,
        // 设置生成 mipmap（远处使用的低分辨率纹理）时使用的策略。
        // 可以是：
        // - `mean`：默认值，取四个像素之间颜色的平均值。
        // - `cutout`：类似 'mean'，但所有级别都从原始纹理生成，
        // 而不是从近一级 mipmap 生成，并使用 0.2 阈值把 alpha 值吸附到 0 或 1。
        // - `strict_cutout`：类似 'cutout'，但 alpha 值使用 0.6 阈值吸附。
        // - `dark_cutout`：类似 'mean'，但周围像素只有在 alpha 不为 0 时
        // 才会被纳入平均。
        "mipmap_strategy": "mean",
        // 在为 mipmap 判断某个像素应变为完全不透明还是透明时，偏移 cutoff alpha。
        // 例如，在 'cutout' 策略下设为 0.3，会把 alpha 值吸附点改为 0.2 + 0.3 = 0.5。
        "alpha_cutoff_bias": 0.3
    },

    // 用作 gui sprite 的纹理元数据
    "gui": {
        // 指定需要时纹理如何缩放。可以是以下三种之一：
        "scaling": {
            "type": "stretch" // 默认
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
            // 也可以是单个 int，作为四条边的值使用。
            "border": {
                "left": 0,
                "top": 0,
                "right": 0,
                "bottom": 0
            },
            // 为 true 时，纹理中心部分会像 stretch 类型一样应用，
            // 而不是使用九宫格平铺。
            "stretch_inner": true
        }
    },

    // 动画纹理的元数据
    // 见下文
    "animation": {}
}
```

## 动画纹理 {#animated-textures}

Minecraft 原生支持方块和物品的动画纹理。动画纹理由一个纹理文件组成，不同动画阶段上下排列在其中（例如，带有 8 个阶段的 16x16 动画纹理会通过一个 16x128 的 PNG 文件表示）。

若要真正成为动画，而不是只显示为扭曲纹理，纹理元数据中必须有一个 `animation` 对象。这个子对象可以为空，但可以包含以下可选条目：

```json5
{
    "animation": {
        // 播放帧的自定义顺序。如果省略，则从上到下播放帧。
        "frames": [1, 0],
        // 一帧在切换到下一个动画阶段前停留多久，以帧为单位。默认为 1。
        "frametime": 5,
        // 是否在动画阶段之间插值。默认为 false。
        "interpolate": true,
        // 一个动画阶段的宽度和高度。如果省略，则两者都使用纹理宽度。
        "width": 12,
        "height": 12
    }
}
```

[identifiers]: pathname:///docs/misc/identifier
