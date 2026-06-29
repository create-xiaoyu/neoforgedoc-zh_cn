# 声音

声音虽然不是任何内容的必需项，但可以让 mod 感觉更细腻、更鲜活。Minecraft 提供了多种注册和播放声音的方式，本文将逐一说明。

## 术语

Minecraft 声音引擎使用多种术语来指代不同事物：

- **声音事件**：声音事件是一个代码内触发器，用来告诉声音引擎播放某个声音。`SoundEvent` 也是你向游戏注册的对象。
- **声音类别**或**声音源**：声音类别是声音的大致分组，可以单独开关。声音选项 GUI 中的滑块代表这些类别：`master`、`block`、`player` 等。在代码中，它们位于 `SoundSource` 枚举中。
- **声音定义**：从声音事件到一个或多个声音对象的映射，外加一些可选元数据。声音定义位于某个命名空间的 [`sounds.json` 文件][soundsjson]中。
- **声音对象**：由声音文件位置以及一些可选元数据组成的 JSON 对象。
- **声音文件**：磁盘上的声音文件。Minecraft 只支持 `.ogg` 声音文件。

:::danger
由于 OpenAL（Minecraft 的音频库）的实现方式，如果你希望声音具有衰减，也就是根据玩家距离变远或变近而变小或变大，那么声音文件必须是单声道（single channel）。立体声（多声道）声音文件不会受到衰减影响，并且始终在玩家位置播放，因此很适合环境音和背景音乐。另请参阅 [MC-146721][bug]。
:::

## 创建 `SoundEvent` {#creating-soundevents}

`SoundEvent` 是[已注册对象][registration]，这意味着它们必须通过 `DeferredRegister` 注册到游戏，并且应是单例：

```java
public class MySoundsClass {
    // 假设你的 mod id 是 examplemod
    public static final DeferredRegister<SoundEvent> SOUND_EVENTS =
            DeferredRegister.create(BuiltInRegistries.SOUND_EVENT, "examplemod");
    
    // 所有原版声音都使用 variable range event。
    public static final Holder<SoundEvent> MY_SOUND = SOUND_EVENTS.register(
            "my_sound",
            // 接收注册名
            SoundEvent::createVariableRangeEvent
    );
    
    // 目前还有一个未使用的方法，可用于注册 fixed range（= 不衰减）事件：
    public static final Holder<SoundEvent> MY_FIXED_SOUND = SOUND_EVENTS.register(
            "my_fixed_sound",
            // 16 是声音的默认范围。注意，由于 OpenAL 限制，
            // 大于 16 的值没有效果，并会被限制为 16。
            registryName -> SoundEvent.createFixedRangeEvent(registryName, 16f)
    );
}
```

当然，不要忘记在 [mod 构造函数][modctor]中把你的注册表添加到 [mod 事件总线][modbus]：

```java
public ExampleMod(IEventBus modBus) {
    MySoundsClass.SOUND_EVENTS.register(modBus);
    // 这里放其他内容
}
```

这样，你就有了一个声音事件！

<a id="soundsjson"></a>

## `sounds.json`

_另请参阅：[Minecraft Wiki][mcwiki] 上的 [sounds.json][mcwikisounds]_

现在，为了把你的声音事件连接到实际声音文件，我们需要创建声音定义。某个命名空间的所有声音定义都存储在一个名为 `sounds.json` 的文件中；它也称为声音定义文件，直接位于命名空间根目录。每个声音定义都是从声音事件 id（例如 `my_sound`）到一个 JSON 声音对象的映射。注意，声音事件 id 不指定命名空间，因为命名空间已经由声音定义文件所在的命名空间决定。一个示例 `sounds.json` 大致如下：

```json5
{
    // 声音事件 "examplemod:my_sound" 的声音定义
    "my_sound": {
        // 声音对象列表。如果这里包含多个元素，会随机选择一个元素。
        "sounds": [
            // 只有 name 是必需的，其他所有属性都是可选的。
            {
                // 声音文件位置，相对于该命名空间的 sounds 文件夹。
                // 此示例引用 assets/examplemod/sounds/sound_1.ogg 中的声音。
                "name": "examplemod:sound_1",
                // 可以是 "sound" 或 "event"。"sound" 会让 name 指向声音文件。
                // "event" 会让 name 指向另一个声音事件。默认为 "sound"。
                "type": "sound",
                // 此声音播放时的音量。必须在 0.0 到 1.0（默认值）之间。
                "volume": 0.8,
                // 此声音播放时的音高值。
                // 必须在 0.0 到 2.0 之间。默认为 1.0。
                "pitch": 1.1,
                // 从 sounds 列表中选择声音时此声音的权重。默认为 1。
                "weight": 3,
                // 如果为 true，声音会从文件流式传输，而不是一次性全部加载。
                // 推荐用于长度超过几秒的声音文件。默认为 false。
                "stream": true,
                // 手动覆盖衰减距离。默认为 16。会被 fixed range 声音事件忽略。
                "attenuation_distance": 8,
                // 如果为 true，声音会在包加载时加载到内存，而不是在播放时加载。
                // 原版将其用于水下环境音。默认为 false。
                "preload": true
            },
            // { "name": "examplemod:sound_2" } 的简写
            "examplemod:sound_2"
        ]
    },
    "my_fixed_sound": {
        // 可选。如果为 true，则替换其他资源包中的声音，而不是追加到它们后面。
        // 更多信息见下方“合并”章节。
        "replace": true,
        // 触发此声音事件时显示的字幕的翻译键。
        "subtitle": "examplemod.my_fixed_sound",
        "sounds": [
            "examplemod:sound_1",
            "examplemod:sound_2"
        ]
    }
}
```

### 合并

与大多数其他资源文件不同，`sounds.json` 不会覆盖位于其下方包中的值。相反，它们会合并到一起，然后作为一个组合后的 `sounds.json` 文件来解释。假设 `sound_1`、`sound_2`、`sound_3` 和 `sound_4` 在来自两个不同资源包 RP1 和 RP2 的两个 `sounds.json` 文件中定义，其中 RP2 位于 RP1 下方：

RP1 中的 `sounds.json`：

```json5
{
    "sound_1": {
        "sounds": [
            "sound_1"
        ]
    },
    "sound_2": {
        "replace": true,
        "sounds": [
            "sound_2"
        ]
    },
    "sound_3": {
        "sounds": [
            "sound_3"
        ]
    },
    "sound_4": {
        "replace": true,
        "sounds": [
            "sound_4"
        ]
    }
}
```

RP2 中的 `sounds.json`：

```json5
{
    "sound_1": {
        "sounds": [
            "sound_5"
        ]
    },
    "sound_2": {
        "sounds": [
            "sound_6"
        ]
    },
    "sound_3": {
        "replace": true,
        "sounds": [
            "sound_7"
        ]
    },
    "sound_4": {
        "replace": true,
        "sounds": [
            "sound_8"
        ]
    }
}
```

随后游戏会继续使用合并后的 `sounds.json` 文件来加载声音，它大致如下（只存在于内存中，此文件不会被写入任何位置）：

```json5
{
    "sound_1": {
        // replace false 和 false：先添加下层包，再添加上层包
        "sounds": [
            "sound_5",
            "sound_1"
        ]
    },
    "sound_2": {
        // 上层包 replace true，下层包 false：只添加上层包
        "sounds": [
            "sound_2"
        ]
    },
    "sound_3": {
        // 上层包 replace false，下层包 true：先添加下层包，再添加上层包
        // 仍然会丢弃位于 RP2 下方的第三个资源包中的值
        "sounds": [
            "sound_7",
            "sound_3"
        ]
    },
    "sound_4": {
        // replace true 和 true：只添加上层包
        "sounds": [
            "sound_8"
        ]
    }
}
```

## 播放声音

Minecraft 提供了多种播放声音的方法，有时不太清楚应该使用哪一个。所有方法都接受一个 `SoundEvent`，它既可以是你自己的，也可以是原版的（原版声音事件位于 `SoundEvents` 类中）。在以下方法描述中，客户端和服务端分别指[逻辑客户端和逻辑服务端][sides]。

### `Level`

- `playSeededSound(Entity entity, double x, double y, double z, Holder<SoundEvent> soundEvent, SoundSource soundSource, float volume, float pitch, long seed)`
    - 客户端行为：如果传入的玩家是本地玩家，则在给定位置向该玩家播放声音事件；否则无操作。
    - 服务端行为：向除传入玩家之外的所有玩家发送一个包，指示客户端在给定位置向该玩家播放声音事件。
    - 用法：从客户端发起、会在两侧运行的代码中调用。服务端不向发起玩家播放它，可以避免向该玩家播放两次声音事件。或者，从服务端发起的代码（例如[方块实体][be]）中用 `null` 玩家调用，以向所有人播放声音。
- `playSound(Entity entity, double x, double y, double z, SoundEvent soundEvent, SoundSource soundSource, float volume, float pitch)`
    - 使用随机选择的 seed，并把 `SoundEvent` 包装到 holder 中后转发到 `playSeededSound`。
- `playSound(Entity entity, BlockPos pos, SoundEvent soundEvent, SoundSource soundSource, float volume, float pitch)`
    - 转发到上面的方法，其中 `x`、`y` 和 `z` 分别取 `pos.getX() + 0.5`、`pos.getY() + 0.5` 和 `pos.getZ() + 0.5` 的值。
- `playLocalSound(double x, double y, double z, SoundEvent soundEvent, SoundSource soundSource, float volume, float pitch, boolean distanceDelay)`
    - 客户端行为：在给定位置向玩家播放声音。不向服务端发送任何内容。如果 `distanceDelay` 为 `true`，则根据到玩家的距离延迟声音。
    - 服务端行为：无操作。
    - 用法：从服务端发送的自定义包中调用。原版将其用于雷声。
- `playPlayerSound(SoundEvent soundEvent, SoundSource soundSource, float volume, float pitch)`
    - 客户端行为：播放绑定到玩家位置的声音。不向服务端发送任何内容。
    - 服务端行为：无操作。
    - 用法：原版将其用于环境方块声音。

### `ClientLevel`

- `playLocalSound(BlockPos pos, SoundEvent soundEvent, SoundSource soundSource, float volume, float pitch, boolean distanceDelay)`
    - 转发到 `Level#playLocalSound`，其中 `x`、`y` 和 `z` 分别取 `pos.getX() + 0.5`、`pos.getY() + 0.5` 和 `pos.getZ() + 0.5` 的值。

### `Entity`

- `playSound(SoundEvent soundEvent, float volume, float pitch)`
    - 转发到 `Level#playSound`，玩家为 `null`，声音源为 `Entity#getSoundSource`，x/y/z 为实体的位置，并传入其他参数。

### `Player`

- `playSound(SoundEvent soundEvent, float volume, float pitch)`（覆盖 `Entity` 中的方法）
    - 转发到 `Level#playSound`，玩家为 `this`，声音源为 `SoundSource.PLAYER`，x/y/z 为玩家的位置，并传入其他参数。因此，客户端/服务端行为会模拟 `Level#playSound` 的行为：
        - 客户端行为：在给定位置向客户端玩家播放声音事件。
        - 服务端行为：向给定位置附近除调用此方法的玩家之外的所有人播放声音事件。

## 数据生成 {#datagen}

声音文件本身当然不能通过 [datagen][datagen] 生成，但 `sounds.json` 文件可以。为此，我们扩展 `SoundDefinitionsProvider` 并重写 `registerSounds()` 方法：

```java
public class MySoundDefinitionsProvider extends SoundDefinitionsProvider {
    // 参数可从 `GatherDataEvent.Client` 获取。
    public MySoundDefinitionsProvider(PackOutput output) {
        // 使用你实际的 mod id，而不是 "examplemod"。
        super(output, "examplemod");
    }

    @Override
    public void registerSounds() {
        // 第一个参数接受 Holder<SoundEvent>、SoundEvent 或 ResourceLocation。
        add(MySoundsClass.MY_SOUND, SoundDefinition.definition()
            // 向声音定义添加声音对象。参数是 vararg。
            .with(
                // 第一个参数接受字符串或 ResourceLocation。
                // 第二个参数可以是 SOUND 或 EVENT；如果是前者，可以省略。
                sound("examplemod:sound_1", SoundDefinition.SoundType.SOUND)
                    // 设置音量。也有对应的 double 版本。
                    .volume(0.8f)
                    // 设置音高。也有对应的 double 版本。
                    .pitch(1.2f)
                    // 设置权重。
                    .weight(2)
                    // 设置衰减距离。
                    .attenuationDistance(8)
                    // 启用流式传输。
                    // 也有无参数重载，会转发到 stream(true)。
                    .stream(true)
                    // 启用预加载。
                    // 也有无参数重载，会转发到 preload(true)。
                    .preload(true),
                // 最短写法。
                sound("examplemod:sound_2")
            )
            // 设置字幕。
            .subtitle("sound.examplemod.sound_1")
            // 启用替换。
            .replace(true)
        );
    }
}
```

和每个数据提供器一样，不要忘记把提供器注册到事件：

```java
@SubscribeEvent // 位于 mod 事件总线
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(MySoundDefinitionsProvider::new);
}
```

[be]: ../../blockentities/index.md
[bug]: https://bugs.mojang.com/browse/MC-146721
[datagen]: ../index.md#data-generation
[mcwiki]: https://minecraft.wiki
[mcwikisounds]: https://minecraft.wiki/w/Sounds.json
[modbus]: ../../concepts/events.md#event-buses
[modctor]: ../../gettingstarted/modfiles.md#javafml-and-mod
[registration]: ../../concepts/registries.md
[sides]: ../../concepts/sides.md#the-logical-side
[soundsjson]: #soundsjson
