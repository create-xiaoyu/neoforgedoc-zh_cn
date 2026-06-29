---
sidebar_position: 2
---
# 菜单

菜单是图形用户界面（Graphical User Interfaces，即 GUI）的一种后端；它们处理与某个被表示的数据持有者交互时涉及的逻辑。菜单本身不是数据持有者。它们是视图，允许用户间接修改内部数据持有者的状态。因此，数据持有者不应直接耦合到任何菜单，而应传入可供调用和修改的数据引用。

## `MenuType` {#menutype}

菜单会动态创建和移除，因此它们不是注册对象。因此，会改为注册另一个工厂对象，以便轻松创建并引用菜单的*类型*。对于菜单而言，这些对象就是 `MenuType`。

`MenuType` 必须被[注册][registered]。

### `MenuSupplier`

`MenuType` 通过向构造器传入 `MenuSupplier` 和 `FeatureFlagSet` 创建。`MenuSupplier` 表示一个函数，它接收容器 id 和查看菜单的玩家物品栏，并返回一个新创建的 [`AbstractContainerMenu`][acm]。

```java
// 对于某个 DeferredRegister<MenuType<?>> REGISTER
public static final Supplier<MenuType<MyMenu>> MY_MENU = REGISTER.register("my_menu", () -> new MenuType<>(MyMenu::new, FeatureFlags.DEFAULT_FLAGS));

// 在 MyMenu 中，它是 AbstractContainerMenu 的子类
public MyMenu(int containerId, Inventory playerInv) {
    super(MY_MENU.get(), containerId);
    // ...
}
```

:::note
容器标识符对于单个玩家是唯一的。这意味着两个不同玩家身上的相同容器 id 会表示两个不同菜单，即使他们正在查看同一个数据持有者。
:::

`MenuSupplier` 通常负责在客户端创建菜单，并使用虚拟数据引用来存储和交互来自服务端数据持有者的同步信息。

### `IContainerFactory` {#icontainerfactory}

如果客户端需要额外信息（例如世界中数据持有者的位置），则可以改用子类 `IContainerFactory`。除了容器 id 和玩家物品栏之外，它还会提供一个 `RegistryFriendlyByteBuf`，可用于存储从服务端发送的额外信息。可以通过 `IMenuTypeExtension#create` 使用 `IContainerFactory` 创建 `MenuType`。

```java
// 对于某个 DeferredRegister<MenuType<?>> REGISTER
public static final Supplier<MenuType<MyMenuExtra>> MY_MENU_EXTRA = REGISTER.register("my_menu_extra", () -> IMenuTypeExtension.create(MyMenu::new));

// 在 MyMenuExtra 中，它是 AbstractContainerMenu 的子类
public MyMenuExtra(int containerId, Inventory playerInv, FriendlyByteBuf extraData) {
    super(MY_MENU_EXTRA.get(), containerId);
    // 从缓冲区存储额外数据
    // ...
}
```

## `AbstractContainerMenu` {#abstractcontainermenu}

所有菜单都扩展自 `AbstractContainerMenu`。菜单接收两个参数：[`MenuType`][mt]，表示菜单自身的类型；以及容器 id，表示当前访问者所对应菜单的唯一标识符。

:::note
菜单标识符会在 0-99 之间循环，每当玩家打开菜单时递增。
:::

每个菜单都应包含两个构造器：一个用于在服务端初始化菜单，另一个用于在客户端初始化菜单。用于在客户端初始化菜单的构造器就是提供给 `MenuType` 的那个。服务端菜单构造器中包含的任何字段，都应在客户端菜单构造器中有某种默认值。

```java
// 客户端菜单构造器
public MyMenu(int containerId, Inventory playerInventory) { // 如果从服务端读取数据，可选 FriendlyByteBuf 参数
    this(containerId, playerInventory, /* 这里放任何默认参数 */);
}

// 服务端菜单构造器
public MyMenu(int containerId, Inventory playerInventory, /* 这里放任何额外参数。 */) {
    // ...
}
```

:::note
如果菜单中不需要显示额外数据，则只需要一个构造器。
:::

每个菜单实现都必须实现两个方法：`#stillValid` 和 [`#quickMoveStack`][qms]。

### `#stillValid` 和 `ContainerLevelAccess` {#stillvalid-and-containerlevelaccess}

`#stillValid` 决定菜单是否应对给定玩家保持打开。它通常会转发到静态 `#stillValid`，后者接收一个 `ContainerLevelAccess`、玩家以及该菜单附着到的 `Block`。客户端菜单必须始终在此方法中返回 `true`，而静态 `#stillValid` 默认就是这样。该实现会检查玩家是否位于数据存储对象所在位置的八格范围内。

`ContainerLevelAccess` 在一个封闭作用域内提供当前关卡和方块位置。在服务端构造菜单时，可以通过调用 `ContainerLevelAccess#create` 创建新的访问对象。客户端菜单构造器可以传入 `ContainerLevelAccess#NULL`，它不会执行任何操作。

```java
// 客户端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory) {
    this(containerId, playerInventory, ContainerLevelAccess.NULL);
}

// 服务端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory, ContainerLevelAccess access) {
    // ...
}

// 假设该菜单附着到 Supplier<Block> MY_BLOCK
@Override
public boolean stillValid(Player player) {
    return AbstractContainerMenu.stillValid(this.access, player, MY_BLOCK.get());
}
```

### 数据同步 {#data-synchronization}

有些数据需要同时存在于服务端和客户端，以便显示给玩家。为此，菜单实现了一层基础数据同步，只要当前数据与最后一次同步到客户端的数据不匹配就会进行同步。对于玩家，该检查每 tick 执行一次。

Minecraft 默认支持两种数据同步形式：通过 `Slot` 同步 [`ItemStack`][itemstack]，以及通过 `DataSlot` 同步整数。`Slot` 和 `DataSlot` 是持有数据存储引用的视图，假设操作有效，玩家可以在屏幕中修改这些数据存储。每种数据同步方法都会向服务端菜单构造器添加一个参数，而客户端会创建一个虚拟实例，用于写入服务端发送的数据。

#### `DataSlot`

`DataSlot` 是一个抽象类，应实现 getter 和 setter，以引用数据存储对象中存储的数据。客户端菜单构造器应始终通过 `DataSlot#standalone` 提供一个新实例。随后可以使用 `#addDataSlot` 将该数据槽添加到菜单中。

它们和槽位一样，应当在每次初始化新菜单时重新创建。

:::note
虽然 `DataSlot` 存储的是整数，但由于它通过网络发送值的方式，它实际上被限制为 **short**（-32768 到 32767）。整数的高 16 位会被忽略。

NeoForge 对数据包打了补丁，以向客户端提供完整整数。
:::

```java
// 假设我们在每次初始化服务端菜单时构造一个 DataSlot

// 客户端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory) {
    this(
        containerId, playerInventory,
        // 传入一个虚拟槽位以持有服务端同步的值
        DataSlot.standalone()
    );
}

// 服务端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory, DataSlot dataSingle) {
    // 为被处理的整数添加数据槽
    this.addDataSlot(dataSingle);

    // ...
}
```

#### `ContainerData`

如果需要向客户端同步多个整数，可以使用 `ContainerData` 来引用这些整数。该接口作为索引查找工作，使每个索引表示一个不同整数。如果 `ContainerData` 通过 `#addDataSlots` 添加到菜单中，也可以在数据对象自身中构造 `ContainerData`。该方法会根据接口指定的数据数量创建新的 `DataSlot`。客户端菜单构造器应始终通过 `SimpleContainerData` 提供一个新实例。

```java
// 假设我们有一个大小为 3 的 ContainerData

// 客户端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory) {
    this(containerId, playerInventory, new SimpleContainerData(3));
}

// 服务端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory, ContainerData dataMultiple) {
    // 检查 ContainerData 大小是否为某个固定值
    checkContainerDataCount(dataMultiple, 3);

    // 为被处理的整数添加数据槽
    this.addDataSlots(dataMultiple);

    // ...
}
```

#### `Slot`

`Slot` 表示对某个物品栏中某个 [`ItemStack`][itemstack] 的引用。每个 `Slot` 至少有四个参数：堆叠所在的物品栏、该槽位具体表示的堆叠索引，以及槽位左上角相对于 `AbstractContainerScreen#leftPos` 和 `#topPos` 在屏幕上渲染位置的 x 和 y 坐标。任何额外参数通常为槽位处理独特行为提供上下文，例如只接收被视为燃料的物品，或阻止物品被取出。

服务端菜单构造器应接收物品栏实例或视图。同时，客户端菜单构造器应始终提供一个相同大小的空物品栏实例，以写入服务端数据。随后可以使用 `#addSlot` 将所需槽位或其某个子类型添加到菜单中。

对于 [`Container`][container]，客户端菜单通常会传入一个 `SimpleContainer`，并使用普通 `Slot` 添加。对于 [`ResourceHandler<ItemResource>` 能力][cap]，客户端菜单通常会传入一个 `ItemStacksResourceHandler`，并使用 `ResourceHandlerSlot` 添加。

大多数情况下，菜单包含的所有槽位会先被添加，随后添加玩家物品栏，最后添加玩家快捷栏。要从菜单访问任何单个 `Slot`，必须根据槽位添加顺序计算索引。

```java
// 假设我们有一个来自数据对象、大小为 10 的物品栏

// 客户端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory) {
    this(containerId, playerInventory, new ItemStacksResourceHandler(10));
}

// 服务端菜单构造器
public MyMenuAccess(int containerId, Inventory playerInventory, StacksResourceHandler<ItemStack, ItemResource> dataInventory) {
    // 检查数据物品栏大小是否为某个固定值
    int dataSize = dataInventory.getSlots();
    if (dataSize < 10) {
        throw new IllegalArgumentException("Container size " + dataSize + " is smaller than expected " + 5);
    }

    // 然后，为数据物品栏添加槽位
    // 如果你使用槽位子类型，请确保服务端使用的任何数据
    // 在客户端上也可用。

    // 通过遍历位置并添加槽位来创建物品栏。

    // 两行
    for (int j = 0; j < 2; j++) {
        // 五列
        for (int i = 0; i < 5; i++) {
            // 为数据物品栏中的每个槽位添加
            this.addSlot(new ResourceHandlerSlot(
                // 物品栏
                dataInventory,
                // 用于改变已存储资源的索引修改器
                dataInventory::set,
                // 该槽位表示的数据物品栏索引：
                // rowIndex * columnCount + columnIndex
                j * 5 + i,
                // 相对于 leftPos 的 x 位置
                // 原版槽位默认是 18 个单位
                // startX + columnIndex * slotRenderWidth
                44 + i * 18,
                // 相对于 topPos 的 y 位置
                // 原版槽位默认是 18 个单位
                // startY + rowIndex * slotRenderHeight
                20 + j * 18
            ))
        }
    }

    // 添加玩家物品栏槽位（全部 27 个 + 9 个快捷栏槽位）
    // 如果你想把 9x3 + 9 网格自定义为其他样式，
    // 可以像上面一样遍历
    this.addStandardInventorySlots(
        playerInventory,
        // 相对于 leftPos 的起始 x 位置
        8,
        // 相对于 topPos 的起始 y 位置
        84
    );

    // ...
}
```

#### `#quickMoveStack` {#quickmovestack}

`#quickMoveStack` 是任何菜单都必须实现的第二个方法。每当某个堆叠被 shift 点击，或从当前槽位快速移动时，都会调用该方法，直到该堆叠已完全移出原槽位，或没有其他地方可供它移动为止。该方法返回被快速移动槽位中堆叠的副本。

堆叠通常使用 `#moveItemStackTo` 在槽位之间移动，该方法会把堆叠移动到第一个可用槽位。它接收要移动的堆叠、尝试移动到的第一个槽位索引（包含）、最后一个槽位索引（不包含），以及是从第一个到最后一个检查槽位（`false`）还是从最后一个到第一个检查槽位（`true`）。

在各个 Minecraft 实现中，该方法的逻辑相当一致：

```java
// 假设我们有一个大小为 5 的数据物品栏
// 该物品栏有 4 个输入（索引 1 - 4），输出到结果槽（索引 0）
// 我们还有 27 个玩家物品栏槽位和 9 个快捷栏槽位
// 因此，实际槽位索引如下：
//   - 数据物品栏：结果（0），输入（1 - 4）
//   - 玩家物品栏（5 - 31）
//   - 玩家快捷栏（32 - 40）
@Override
public ItemStack quickMoveStack(Player player, int quickMovedSlotIndex) {
    // 被快速移动的槽位堆叠
    ItemStack quickMovedStack = ItemStack.EMPTY;
    // 被快速移动的槽位
    Slot quickMovedSlot = this.slots.get(quickMovedSlotIndex);
  
    // 如果槽位位于有效范围内且槽位不为空
    if (quickMovedSlot != null && quickMovedSlot.hasItem()) {
        // 获取要移动的原始堆叠
        ItemStack rawStack = quickMovedSlot.getItem(); 
        // 将槽位堆叠设置为原始堆叠的副本
        quickMovedStack = rawStack.copy();

        /*
        对于不能转换数据的容器（例如箱子），下面的快速移动逻辑
        可以简化为：如果在数据物品栏中，则尝试移动到玩家物品栏/快捷栏；
        反之亦然。
        */

        // 如果快速移动发生在数据物品栏的结果槽上
        if (quickMovedSlotIndex == 0) {
            // 尝试把结果槽移动到玩家物品栏/快捷栏
            if (!this.moveItemStackTo(rawStack, 5, 41, true)) {
                // 如果不能移动，则不再快速移动
                return ItemStack.EMPTY;
            }

            // 对结果槽快速移动执行逻辑
            quickMovedSlot.onQuickCraft(rawStack, quickMovedStack);
        }
        // 否则，如果快速移动发生在玩家物品栏或快捷栏槽位上
        else if (quickMovedSlotIndex >= 5 && quickMovedSlotIndex < 41) {
            // 尝试把物品栏/快捷栏槽位移动到数据物品栏输入槽
            if (!this.moveItemStackTo(rawStack, 1, 5, false)) {
                // 如果不能移动且位于玩家物品栏槽位，则尝试移动到快捷栏
                if (quickMovedSlotIndex < 32) {
                    if (!this.moveItemStackTo(rawStack, 32, 41, false)) {
                        // 如果不能移动，则不再快速移动
                        return ItemStack.EMPTY;
                    }
                }
                // 否则尝试把快捷栏移动到玩家物品栏槽位
                else if (!this.moveItemStackTo(rawStack, 5, 32, false)) {
                    // 如果不能移动，则不再快速移动
                    return ItemStack.EMPTY;
                }
            }
        }
        // 否则，如果快速移动发生在数据物品栏输入槽上，则尝试移动到玩家物品栏/快捷栏
        else if (!this.moveItemStackTo(rawStack, 5, 41, false)) {
            // 如果不能移动，则不再快速移动
            return ItemStack.EMPTY;
        }

        if (rawStack.isEmpty()) {
            // 如果原始堆叠已完全移出该槽位，则把该槽位设置为空堆叠
            quickMovedSlot.setByPlayer(ItemStack.EMPTY);
        } else {
            // 否则，通知槽位堆叠数量已发生变化
            quickMovedSlot.setChanged();
        }

        // 执行移动后对剩余堆叠要做什么的逻辑
        // 如果没有重写 `onTake` 的 `Slot` 子类型，可以移除这段
        quickMovedSlot.onTake(player, rawStack);
    }

    return quickMovedStack; // 返回槽位堆叠
}
```

## 打开菜单 {#opening-a-menu}

注册菜单类型、完成菜单本身并附加[屏幕][screen]后，玩家就可以打开菜单。可以在逻辑服务端调用 `IPlayerExtension#openMenu` 来打开菜单。该方法接收服务端菜单的 `MenuProvider`，并在需要向客户端同步额外数据时可选接收一个 `Consumer<RegistryFriendlyByteBuf>`。

:::note
带有 `Consumer<RegistryFriendlyByteBuf>` 参数的 `IPlayerExtension#openMenu` 只应在菜单类型使用 [`IContainerFactory`][icf] 创建时使用。
:::

#### `MenuProvider`

`MenuProvider` 是一个包含两个方法的接口：`#createMenu` 创建菜单的服务端实例；`#getDisplayName` 返回一个包含菜单标题的 component，用于传递给[屏幕][screen]。`#createMenu` 方法包含三个参数：菜单的容器 id、打开菜单的玩家物品栏，以及打开菜单的玩家。

可以使用 `SimpleMenuProvider` 轻松创建 `MenuProvider`，它接收用于创建服务端菜单的方法引用，以及菜单标题。

```java
// 在某个可访问逻辑服务端 Player 的实现中（例如 ServerPlayer 实例）
// 假设我们有 ServerPlayer serverPlayer
serverPlayer.openMenu(new SimpleMenuProvider(
    (containerId, playerInventory, player) -> new MyMenu(containerId, playerInventory, /* server parameters */),
    Component.translatable("menu.title.examplemod.mymenu")
));
```

### 常见实现 {#common-implementations}

菜单通常会在某种玩家交互时打开（例如右键点击方块或实体时）。

#### 方块实现 {#block-implementation}

方块通常通过重写 `BlockBehaviour#useWithoutItem` 并为[交互][interaction]返回 `InteractionResult#SUCCESS` 来实现菜单。

`MenuProvider` 应通过重写 `BlockBehaviour#getMenuProvider` 实现。原版方法使用它在旁观模式下查看菜单。

```java
// 在某个 Block 子类中
@Override
public MenuProvider getMenuProvider(BlockState state, Level level, BlockPos pos) {
    return new SimpleMenuProvider(/* ... */);
}

@Override
public InteractionResult useWithoutItem(BlockState state, Level level, BlockPos pos, Player player, BlockHitResult result) {
    if (!level.isClientSide() && player instanceof ServerPlayer serverPlayer) {
        serverPlayer.openMenu(state.getMenuProvider(level, pos));
    }

    return InteractionResult.SUCCESS;
}
```

:::note
这是实现该逻辑最简单的方式，但不是唯一方式。如果你希望方块只在某些条件下打开菜单，那么需要提前向客户端同步一些数据，以便在条件不满足时返回 `InteractionResult#PASS` 或 `#FAIL`。
:::

#### 生物实现 {#mob-implementation}

生物通常通过重写 `Mob#mobInteract` 来实现菜单。它与方块实现类似，唯一区别是 `Mob` 本身应实现 `MenuProvider`，以支持旁观模式查看。

```java
public class MyMob extends Mob implements MenuProvider {
    // ...

    @Override
    public InteractionResult mobInteract(Player player, InteractionHand hand) {
        if (!this.level.isClientSide() && player instanceof ServerPlayer serverPlayer) {
            serverPlayer.openMenu(this);
        }

        return InteractionResult.SUCCESS;
    }
}
```

:::note
同样，这只是实现该逻辑最简单的方式，不是唯一方式。
:::

[registered]: ../concepts/registries.md#methods-for-registering
[acm]: #abstractcontainermenu
[mt]: #menutype
[qms]: #quickmovestack
[cap]: capabilities.md#neoforge-provided-capabilities
[container]: container.md
[screen]: ../rendering/screens.md
[icf]: #icontainerfactory
[side]: ../concepts/sides.md#the-logical-side
[interaction]: ../items/interactions.md#right-clicking-an-item
[itemstack]: ../items/index.md#itemstacks
