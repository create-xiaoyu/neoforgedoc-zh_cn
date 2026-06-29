---
sidebar_position: 0
---
# 容器

[方块实体][blockentity]的一个常见用例是存储某种物品。Minecraft 中一些最基础的[方块][block]，例如熔炉或箱子，都会为此使用方块实体。为了在某个对象上存储物品，Minecraft 使用 `Container`。

`Container` 接口定义了 `#getItem`、`#setItem` 和 `#removeItem` 等方法，可用于查询和更新容器。由于它是一个接口，实际上并不包含底层列表或其他数据结构，这由实现它的系统决定。

因此，`Container` 不仅可以在方块实体上实现，也可以在任何其他类上实现。值得注意的例子包括实体物品栏，以及背包等常见模组[物品][item]。

:::warning
NeoForge 在许多地方提供了 `ItemStacksResourceHandler` 类作为 `Container` 的替代品。应尽可能优先使用它而不是 `Container`，因为它允许与其他 `Container`/`ItemStacksResourceHandler` 进行更干净的交互。

本文存在的主要原因，是作为原版代码中的参考，或供你在多个加载器上开发模组时使用。只要可能，在你自己的代码中始终使用 `ItemStacksResourceHandler`！相关文档仍在编写中。
:::

## 基础容器实现 {#basic-container-implementation}

只要满足规定的方法（和 Java 中任何其他接口一样），容器可以按你喜欢的任何方式实现。不过，常见做法是使用固定长度的 `NonNullList<ItemStack>` 作为底层结构。单槽容器也可以简单地改用一个 `ItemStack` 字段。

例如，一个大小为 27 个槽位（一个箱子）的基础 `Container` 实现可以像这样：

```java
public class MyContainer implements Container {
    private final NonNullList<ItemStack> items = NonNullList.withSize(
            // 列表大小，也就是我们容器中的槽位数量。
            27,
            // 用来代替普通列表中 null 的默认值。
            ItemStack.EMPTY
    );

    // 我们容器中的槽位数量。
    @Override
    public int getContainerSize() {
        return 27;
    }

    // 容器是否被认为是空的。
    @Override
    public boolean isEmpty() {
        return this.items.stream().allMatch(ItemStack::isEmpty);
    }

    // 返回指定槽位中的物品堆叠。
    @Override
    public ItemStack getItem(int slot) {
        return this.items.get(slot);
    }

    // 从给定槽位移除指定数量的物品，并返回刚刚移除的堆叠。
    // 这里委托给 ContainerHelper，它会按预期为我们完成此事。
    // 不过，我们必须手动调用 #setChanged。
    @Override
    public ItemStack removeItem(int slot, int amount) {
        ItemStack stack = ContainerHelper.removeItem(this.items, slot, amount);
        this.setChanged();
        return stack;
    }

    // 从指定槽位移除所有物品，并返回刚刚移除的堆叠。
    // 这里同样委托给 ContainerHelper，也同样必须手动调用 #setChanged。
    @Override
    public ItemStack removeItemNoUpdate(int slot) {
        ItemStack stack = ContainerHelper.takeItem(this.items, slot);
        this.setChanged();
        return stack;
    }

    // 在给定槽位设置给定物品堆叠。先限制到容器的最大堆叠大小。
    @Override
    public void setItem(int slot, ItemStack stack) {
        stack.limitSize(this.getMaxStackSize(stack));
        this.items.set(slot, stack);
        this.setChanged();
    }

    // 当容器发生更改时调用，也就是添加、修改或移除物品堆叠时。
    // 例如，你可以在这里调用 BlockEntity#setChanged。
    @Override
    public void setChanged() {

    }

    // 对给定玩家而言，该容器是否仍被认为“有效”。例如，箱子和
    // 类似方块会在这里检查玩家是否仍在方块的给定距离内。
    @Override
    public boolean stillValid(Player player) {
        return true;
    }

    // 清空内部存储，把所有槽位重新设为空。
    @Override
    public void clearContent() {
        items.clear();
        this.setChanged();
    }
}
```

### `SimpleContainer`

`SimpleContainer` 类是容器的一个基础实现，并附带一些额外功能。如果你需要一个没有特殊要求的容器实现，可以使用它。

### `BaseContainerBlockEntity`

`BaseContainerBlockEntity` 类是 Minecraft 中许多重要方块实体的基类，例如箱子和类似箱子的方块、各种熔炉类型、漏斗、发射器、投掷器、酿造台以及其他几个方块实体。

除了 `Container` 之外，它还实现了 `MenuProvider` 和 `Nameable` 接口：

- `Nameable` 定义了一些与设置（自定义）名称相关的方法，除了许多方块实体之外，`Entity` 等类也会实现它。它使用 [`Component` 系统][component]。
- 另一方面，`MenuProvider` 定义了 `#createMenu` 方法，允许从容器构造 [`AbstractContainerMenu`][menu]。这意味着如果你想要一个没有关联 GUI 的容器，例如唱片机，那么使用这个类并不理想。

`BaseContainerBlockEntity` 通过 `#getItems` 和 `#setItems` 两个方法封装了我们通常会对 `NonNullList<ItemStack>` 做的所有调用，大幅减少需要编写的样板代码。`BaseContainerBlockEntity` 的示例实现可以像这样：

```java
public class MyBlockEntity extends BaseContainerBlockEntity {
    // 容器大小。当然这可以是你想要的任何值。
    public static final int SIZE = 9;
    // 我们的物品堆叠列表。由于存在 #setItems，它不能是 final。
    private NonNullList<ItemStack> items = NonNullList.withSize(SIZE, ItemStack.EMPTY);

    // 构造器，和之前一样。
    public MyBlockEntity(BlockPos pos, BlockState blockState) {
        super(MY_BLOCK_ENTITY.get(), pos, blockState);
    }

    // 容器大小，和之前一样。
    @Override
    public int getContainerSize() {
        return SIZE;
    }

    // 我们物品堆叠列表的 getter。
    @Override
    protected NonNullList<ItemStack> getItems() {
        return items;
    }

    // 我们物品堆叠列表的 setter。
    @Override
    protected void setItems(NonNullList<ItemStack> items) {
        this.items = items;
    }

    // 菜单的显示名称。别忘了添加翻译！
    @Override
    protected Component getDefaultName() {
        return Component.translatable("container.examplemod.myblockentity");
    }

    // 要从此容器创建的菜单。这里应返回什么见下文。
    @Override
    protected AbstractContainerMenu createMenu(int containerId, Inventory inventory) {
        return null;
    }
}
```

请记住，该类同时是 `BlockEntity` 和 `Container`。这意味着你可以把它作为方块实体的超类，以获得一个带预实现容器的可用方块实体。

:::note
实现 `Container` 的 `BlockEntity` 默认会处理掉落其内容。如果你选择不实现 `Container`，则需要自行处理[移除逻辑][beremove]。
:::

### `WorldlyContainer`

`WorldlyContainer` 是 `Container` 的子接口，允许按 `Direction` 访问给定 `Container` 的槽位。它主要用于只向特定侧面暴露容器一部分的方块实体。例如，可以用于一个向某一侧输出、从其他所有侧面输入的机器，反之亦然。该接口的简单实现可以像这样：

```java
// 参阅上面的 BaseContainerBlockEntity 方法。当然，如有需要，你也可以直接扩展 BlockEntity
// 并自己实现 Container。
public class MyBlockEntity extends BaseContainerBlockEntity implements WorldlyContainer {
    // 其他内容写在这里
    
    // 假设槽位 0 是输出，槽位 1-8 是输入。
    // 再假设我们从顶部输出，从所有其他侧面输入。
    private static final int[] OUTPUTS = new int[]{0};
    private static final int[] INPUTS = new int[]{1, 2, 3, 4, 5, 6, 7, 8};

    // 根据传入的 Direction 返回暴露槽位索引数组。
    @Override
    public int[] getSlotsForFace(Direction side) {
        return side == Direction.UP ? OUTPUTS : INPUTS;
    }

    // 物品是否可以通过给定侧面放入给定槽位。
    // 在我们的示例中，仅当不是从上方输入且索引位于 [1, 8] 范围内时返回 true。
    @Override
    public boolean canPlaceItemThroughFace(int index, ItemStack itemStack, @Nullable Direction direction) {
        return direction != Direction.UP && index > 0 && index < 9;
    }

    // 物品是否可以从给定侧面和给定槽位取出。
    // 在我们的示例中，仅当从上方抽取且槽位索引为 0 时返回 true。
    @Override
    public boolean canTakeItemThroughFace(int index, ItemStack stack, Direction direction) {
        return direction == Direction.UP && index == 0;
    }
}
```

## 使用容器 {#using-containers}

现在我们已经创建了容器，让我们使用它们！

由于 `Container` 和 `BlockEntity` 之间存在相当大的重叠，最好在可能时通过把方块实体转换为 `Container` 来获取容器：

```java
if (blockEntity instanceof Container container) {
    // 对容器执行某些操作
}
```

随后容器可以使用前面提到的方法，例如：

```java
// 获取容器中的第一个物品。
ItemStack stack = container.getItem(0);

// 把容器中的第一个物品设置为泥土。
container.setItem(0, new ItemStack(Items.DIRT));

// 从第三个槽位移除最多 16 个物品。
container.removeItem(2, 16);
```

:::warning
如果尝试访问超出容器大小的槽位，容器可能会抛出异常。或者，它们也可能返回 `ItemStack.EMPTY`，例如 `SimpleContainer` 就是这样。
:::

### `ContainerUser`

能够访问容器的生物实体会实现 `ContainerUser`。每个用户都会定义它是否打开了容器，以及该实体能与容器交互的最大方块距离。当与容器对象交互时（例如右键点击箱子），`Container` 会用 `ContainerUser` 调用 `startOpen`；一旦容器对象关闭（例如离开箱子菜单），则调用 `stopOpen`。

这些方法通常用于通过 `ContainerOpenersCounter` 跟踪有多少生物实体打开了容器，而该计数器会用于某些实体 AI 和渲染。

## `ItemStack` 上的 `Container` {#containers-on-itemstacks}

到目前为止，我们主要讨论了 `BlockEntity` 上的 `Container`。不过，它们也可以使用 `minecraft:container` [数据组件][datacomponent]应用到 [`ItemStack`][itemstack] 上：

```java
// 这里我们使用 SimpleContainer 作为超类，这样就不必自己重新实现物品处理逻辑。
// 由于 SimpleContainer 的实现细节，如果多个参与方能同时访问容器，可能导致竞态条件，
// 所以这里我们假设自己的模组不允许那样做。
// 如有需要，你当然可以使用不同的 Container 实现（或自己实现 Container）。
public class MyBackpackContainer extends SimpleContainer {
    // 此容器对应的物品堆叠。在构造器中传入并设置。
    private final ItemStack stack;
    
    public MyBackpackContainer(ItemStack stack) {
        // 用我们想要的容器大小调用 super。
        super(27);
        // 设置 stack 字段。
        this.stack = stack;
        // 从数据组件加载容器内容（如果存在），该内容由
        // ItemContainerContents 类表示。如果不存在，则使用 ItemContainerContents.EMPTY。
        ItemContainerContents contents = stack.getOrDefault(DataComponents.CONTAINER, ItemContainerContents.EMPTY);
        // 将数据组件内容复制到我们的物品堆叠列表中。
        contents.copyInto(this.getItems());
    }

    // 当内容更改时，我们把数据组件保存到堆叠上。
    @Override
    public void setChanged() {
        super.setChanged();
        this.stack.set(DataComponents.CONTAINER, ItemContainerContents.fromItems(this.getItems()));
    }
}
```

这样，你就创建了一个由物品支持的容器！调用 `new MyBackpackContainer(stack)` 即可为菜单或其他用例创建容器。

:::warning
注意，直接与 `Container` 交互的菜单在修改其中的 `ItemStack` 时必须对其执行 `#copy()`，否则会破坏数据组件的不变性契约。为此，NeoForge 为你提供了 `StackCopySlot` 类。
:::

## `Entity` 上的 `Container` {#containers-on-entitys}

[`Entity`][entity] 上的 `Container` 很麻烦：无法普遍判断一个实体是否拥有容器。这完全取决于你正在处理的实体，因此可能需要大量特殊处理。

如果你自己创建实体，完全可以直接在它上面实现 `Container`，不过请注意，你将无法使用 `SimpleContainer` 等超类（因为 `Entity` 已经是超类）。

### `Mob` 上的 `Container` {#containers-on-mobs}

`Mob` 不实现 `Container`，但它们会实现 `EquipmentUser` 接口（以及其他接口）。该接口定义了 `#setItemSlot(EquipmentSlot, ItemStack)`、`#getItemBySlot(EquipmentSlot)` 和 `#setDropChance(EquipmentSlot, float)` 方法。虽然从代码上说它与 `Container` 无关，但功能相当类似：我们把槽位（这里是装备槽）与 `ItemStack` 关联起来。

与 `Container` 最显著的区别是没有类似列表的顺序（尽管 `Mob` 在后台使用 `NonNullList<ItemStack>`）。访问不是通过槽位索引进行，而是通过七个 `EquipmentSlot` 枚举值：`MAINHAND`、`OFFHAND`、`FEET`、`LEGS`、`CHEST`、`HEAD` 和 `BODY`（其中 `BODY` 用于马和狗的护甲）。

与生物“槽位”交互的示例大致如下：

```java
// 获取 HEAD（头盔）槽中的物品堆叠。
ItemStack helmet = mob.getItemBySlot(EquipmentSlot.HEAD);

// 把基岩放入生物的 FEET（靴子）槽。
mob.setItemSlot(EquipmentSlot.FEET, new ItemStack(Items.BEDROCK));

// 让该基岩在生物被杀死时总是掉落。
mob.setDropChance(EquipmentSlot.FEET, 1f);
```

### `InventoryCarrier`

`InventoryCarrier` 是一些生物实体（例如村民）实现的接口。它声明了 `#getInventory` 方法，该方法返回一个 `SimpleContainer`。该接口由需要实际物品栏而不仅是 `EquipmentUser` 提供的装备槽的非玩家实体使用。

### `Player` 上的 `Container`（玩家物品栏） {#containers-on-players-player-inventory}

玩家物品栏通过 `Inventory` 类实现，该类既实现了 `Container`，也实现了前面提到的 `Nameable` 接口。该 `Inventory` 的实例随后作为名为 `inventory` 的字段存储在 `Player` 上，可通过 `Player#getInventory` 访问。物品栏可以像任何其他容器一样交互。

物品栏内容存储在两个地方：

- `NonNullList<ItemStack> items` 列表覆盖 36 个主物品栏槽位，包括九个快捷栏槽位（索引 0-8）。
- `EntityEquipment equipment` 映射存储 `EquipmentSlot` 堆叠：护甲槽（`FEET`、`LEGS`、`CHEST`、`HEAD`）、`OFFHAND`、`BODY` 和 `SADDLE`，按此顺序。

迭代物品栏内容时，建议先迭代 `items`，然后使用 `Inventory#EQUIPMENT_SLOT_MAPPING` 作为索引来迭代 `equipment`。

[beremove]: ../blockentities/index.md#removing-block-entities
[block]: ../blocks/index.md
[blockentity]: ../blockentities/index.md
[component]: ../resources/client/i18n.md#components
[datacomponent]: ../items/datacomponents.md
[entity]: pathname:///docs/entities
[item]: ../items/index.md
[itemstack]: ../items/index.md#itemstacks
[menu]: pathname:///docs/inventories/menus
