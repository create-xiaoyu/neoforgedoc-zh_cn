# 事务

事务是 NeoForge 添加的系统，用于管理不同物品栏在转移内容时的通信。每次转移都通过三个基本概念管理：正在被转移的 `Resource`、表示物品栏的 `ResourceHandler`，以及促进通信的 `Transaction`。

## 资源 {#resources}

`Resource` 表示进行事务操作的底层对象。每个 `Resource` 都应是不可变的，包含所使用对象的种类，而不是正在转移的对象数量。例如，事务“五个苹果换一个绿宝石”包含的 `Resource` 是“苹果”和“绿宝石”，而不是“五个苹果”和“一个绿宝石”。

因此，每个 `Resource` 都有以下三个属性：

* **不可变性**：存储在 `Resource` 对象中的任何内容都不应变化。
* **与数量无关**：`Resource` 不包含某个对象有多少的信息。
* **相等性**：无论 `Resource` 如何构造，如果它们表示同一个对象，就必须相等。

NeoForge 为[物品][items]（通过 `ItemResource`）和流体（通过 `FluidResource`）提供资源，通过表示对象及其唯一[数据组件][datacomponent]来实现。

```java
// 从底层对象创建资源
ItemResource item = ItemResource.of(Items.EMERALD);

ItemStack stack = new ItemStack(Items.APPLE);
stack.set(DataComponents.CUSTOM_NAME, Component.literal("Apple?"));
ItemResource itemWithComponents = ItemResource.of(stack);

FluidResource fluid = FluidResource.of(Fluids.WATER);
```

我们也可以像这样创建自己的 `Resource`：

```java
// 假设我们正在尝试表示以下对象：
public class ExampleObject {
    public static final ExampleObject EMPTY = new ExampleObject(-1, 0, Map.of());

    public static final Codec<ExampleObject> CODEC = RecordCodecBuilder.of(instance ->
        instance.group(
            ExtraCodecs.NON_NEGATIVE_INT.fieldOf("id").forGetter(ExampleObject::id),
            ExtraCodecs.NON_NEGATIVE_INT.optionalFieldOf("count", 1).forGetter(ExampleObject::count),
            Codec.unboundedMap(Codec.STRING, Codec.BOOL).optionalFieldOf("flags", Map::of).forGetter(ExampleObject::flags)
        ).apply(instance, ExampleObject::new)
    );

    private final int id;
    private final Map<String, Boolean> flags;
    private int count;

    public ExampleObject(int id, int count, Map<String, Boolean> flags) {
        // ...
    }

    public int id() {
        return this.id;
    }

    public int count() {
        return this.count;
    }

    public void setCount(int count) {
        this.count = count;
    }

    public Map<String, Boolean> flags() {
        return this.flags;
    }
}

// 创建我们的资源。
public final class ExampleResource implements Resource {

    private final ExampleObject object;

    public ExampleResource(ExampleObject object) {
        // 强制不可变并忽略数量。
        this.object = new ExampleObject(
            object.id(), 1, ImmutableMap.copyOf(object.flags())
        );
    }

    public int id() {
        return this.object.id();
    }

    public Map<String, Boolean> flags() {
        return this.object.flags();
    }

    // 定义底层对象何时被认为是空的。
    // 这是 `Resource` 定义的唯一方法。
    @Override
    public boolean isEmpty() {
        return this.object.id() == -1;
    }

    // 类的相等性通过实现 `hashCode` 和 `equals` 定义。
    // record 已经会为你这样做。
    @Override
    public int hashCode() {
        // 由于我们的底层对象本身并不唯一，我们会
        // 提取让它唯一的组件并构造 hash。
        return Objects.hash(this.object.id(), this.object.flags());
    }

    @Override
    public boolean equals(Object obj) {
        // 检查身份相等。
        if (this == obj) return true;
        // 检查是否为同一个类。
        if (obj == null || this.getClass() != obj.getClass()) return false;
        // 检查资源的各个组件。
        ExampleResource other = (ExampleResource) obj;
        return this.object.id() == other.object.id()
            && this.object.flags().equals(other.object.flags());
    }

    // 只是为了方便，更容易理解该资源表示什么。
    @Override
    public String toString() {
        return Integer.toString(this.object.id()) + "[" 
            + this.object.flags().size() + "]";
    }
}
```

:::note
虽然 `Resource` 可以用于原始值，但它们并非严格必需（例如，能量没有 `Resource`，因为它由 `long` 支持）。不过，这确实需要你自己重新实现一些资源行为，因为[下文描述的处理器系统][handler]要求使用 `Resource`。
:::

## 资源处理器 {#resource-handlers}

`ResourceHandler<T>` 表示事务中的底层物品栏，其中 `T` 是支持该对象的 `Resource` 类型。每个处理器使用索引映射到其关联内容（例如，索引 `0` 映射到第一个槽位，索引 `1` 映射到第二个槽位，依此类推）。对于每个索引，你可以检查某个 `Resource` 是否能被包含在该位置（`isValid`），或者那里已经存储了什么 `Resource`（`getResource`）。你还可以检查该位置能存储多少个 `Resource`（`getCapacityAsLong` / `getCapacityAsInt`），以及那里已经存储了多少个某种 `Resource`（`getAmountAsLong` / `getAmountAsInt`）。处理器可访问的索引数量表示其 `size`。

为了修改底层物品栏的内容，`ResourceHandler` 提供了两个方法：`insert` 用于放入 `Resource`，`extract` 用于取出 `Resource`。`insert` 和 `extract` 接收三个参数：正在操作的 `Resource`、要放入/取出的 `int` 数量，以及表示执行该操作的[事务][transaction]的 `TransactionContext`，并返回放入/取出的数量。这两个方法都会查找第一个可用于放入/取出内容的索引。如果处理器应只在一个特定索引上进行事务操作，那么 `insert` 和 `extract` 都提供了接收 `int` 索引的重载，用于将 `Resource` 放入/取出到该索引。

```java
// 对于某个 ResourceHandler<ItemResource> handler

// 获取处理器中存储的资源。
ItemResource item = handler.getResource(0);
int count = handler.getAmountAsInt(0);

// 获取关于处理器本身的信息。
int handlerSize = handler.size();
int indexCapacity = handler.getCapacityAsInt(0);
boolean canAcceptApples = handler.isValid(0, ItemResource.of(Items.APPLE));
```

根据底层物品栏是什么，有许多不同类型的 `ResourceHandler`。有些处理器会包装现有原版物品栏（例如用于 [`Container`][container] 的 `VanillaContainerWrapper`、用于[玩家 `Inventory`][playerinv] 的 `PlayerInventoryWrapper`、用于[生物实体][livingentity]装备槽的 `LivingEntityEquipmentWrapper`）。

```java
// 包装现有容器。
Container container = new SimpleContainer(5);
ResourceHandler<ItemResource> containerWrapper = VanillaContainerWrapper.of(container);

// 包装一个 `Player` 玩家物品栏。
ResourceHandler<ItemResource> playerInv = PlayerInventoryWrapper.of(player);

// 包装某个 LivingEntity 实体的特定装备槽。
ResourceHandler<ItemResource> head = LivingEntityEquipmentWrapper.of(entity, EquipmentSlot.HEAD);
```

其他处理器本身就是物品栏，为想使用该系统但不想实现太多内容的人提供便利（例如用于 [`ItemStack`][itemstack] 列表的 `ItemStacksResourceHandler`，以及用于 `FluidStack` 列表的 `FluidStacksResourceHandler`）。

```java
// 创建 `ItemStack` 存储。
ItemStacksResourceHandler itemStorage = new ItemStacksResourceHandler(5);

// 创建 `FluidStack` 存储。
FluidStacksResourceHandler fluidStorage = new FluidStacksResourceHandler(
    // 处理器大小
    5,
    // 每个索引的最大容量
    1000
);
```

:::note
如果你计划把某个 `StacksResourceHandler` 用作物品栏，强烈建议重写 `onContentsChanged`，以处理任何磁盘写入或网络同步。

```java
// 方块实体示例
public class ExampleBlockEntity extends BlockEntity {

    private final ItemStacksResourceHandler storage = new ItemStacksResourceHandler(5) {
        @Override
        protected void onContentsChanged(int index, ItemStack previousContents) {
            // 安排方块实体保存
            BlockEntity.this.setChanged();
        }
    };

    // ...
}
```

:::

我们也可以像这样创建自己的 `ResourceHandler`：

```java
public class ExampleResourceHandler implements ResourceHandler<ExampleResource> {

    private ExampleObject object;

    public ExampleResourceHandler(ExampleObject object) {
        this.object = object;
    }
    
    @Override
    public int size() {
        // 处理器大小。
        return 1;
    }

    @Override
    public ExampleResource getResource(int index) {
        // 获取所需索引上的资源。

        // 检查边界。
        Objects.checkIndex(index, this.size());
        // 然后获取资源。
        return new ExampleResource(this.object);
    }

    @Override
    public long getAmountAsLong(int index) {
        // 从内容中获取数量。
        Objects.checkIndex(index, this.size());
        return this.object.count();
    }

    @Override
    public long getCapacityAsLong(int index, ExampleResource resource) {
        // 给定索引中已存储资源的容量。
        Objects.checkIndex(index, this.size());
        return Integer.MAX_VALUE;
    }

    @Override
    public boolean isValid(int index, ExampleResource resource) {
        // 无论当前位置的内容如何，资源是否能被设置到该索引。
        Objects.checkIndex(index, this.size());
        // 确保资源不为空。
        TransferPreconditions.checkNonEmpty(resource);
        return true;
    }

    @Override
    public int insert(int index, ExampleResource resource, int amount, TransactionContext transaction) {
        // 将资源插入给定索引，并返回放入的数量。

        // 验证参数。
        Objects.checkIndex(index, size());
        TransferPreconditions.checkNonEmptyNonNegative(resource, amount);

        // 检查是否可以从该位置插入资源。
        ExampleObject current = this.object;
        if (current.count() == 0 || (current.id() == resource.id() && current.flags().equals(resource.flags()) && this.isValid(index, resource))) {
            // 计算要插入的数量。
            int insertedAmount = Math.min(amount, this.getCapacityAsInt(index, resource) - current.count());

            if (insertedAmount > 0) {
                // 更新内容。
                if (current.count() == 0) {
                    this.object = new ExampleObject(
                        resource.id(), insertedAmount, new HashMap<>(resource.flags())
                    );
                } else {
                    this.object.setCount(current.count() + insertedAmount);
                }

                // 返回插入数量。
                return insertedAmount;
            }
        }

        // 如果不匹配，则什么也不插入。
        return 0;
    }

    @Override
    public int extract(int index, ExampleResource resource, int amount, TransactionContext transaction) {
        // 从给定索引提取内容，并返回取出的数量。

        // 验证参数。
        Objects.checkIndex(index, size());
        TransferPreconditions.checkNonEmptyNonNegative(resource, amount);

        // 检查是否可以从该位置提取资源。
        ExampleObject current = this.object;
        if (current.id() == resource.id() && current.flags().equals(resource.flags())) {
            // 计算要提取的数量。
            int extracted = Math.min(current.count(), amount);

            if (extracted > 0) {
                // 更新内容。
                this.object.setCount(current.count() - extracted);

                // 返回提取数量。
                return extracted;
            }
        }

        // 如果不匹配，则什么也不提取。
        return 0;
    }
}
```

或者，对于 `StacksResourceHandler`：

```java
public class ExampleStacksResourceHandler extends StacksResourceHandler<ExampleObject, ExampleResource> {

    public ExampleStacksResourceHandler(int size) {
        super(size, ExampleObject.EMPTY, ExampleObject.CODEC);
    }

    public ExampleStacksResourceHandler(NonNullList<ExampleObject> objects) {
        super(objects, ExampleObject.EMPTY, ExampleObject.CODEC);
    }

    @Override
    public ExampleResource getResourceFrom(ExampleObject object) {
        // 从内容构造资源。
        return new ExampleResource(object);
    }

    @Override
    public int getAmountFrom(ExampleObject object) {
        // 从内容中获取数量。
        return object.count();
    }

    @Override
    protected ExampleObject getStackFrom(ExampleResource resource, int amount) {
        // 根据资源创建内容。
        return new ExampleObject(resource.id(), amount, new HashMap<>(resource.flags()));
    }

    @Override
    protected int getCapacity(int index, ExampleResource resource) {
        // 给定索引中已存储资源的容量。
        return Integer.MAX_VALUE;
    }

    @Override
    protected ExampleObject copyOf(ExampleObject object) {
        // 构造内容的副本。
        return new ExampleObject(object.id(), object.count(), new HashMap<>(object.flags()));
    }

    @Override
    public boolean matches(ExampleObject object, ExampleResource resource) {
        // 检查对象是否匹配已存储资源。
        return object.id() == resource.id() && object.flags().equals(resource.flags());
    }
}
```

:::tip
NeoForge 还提供了一个 `ResourceStacksResourceHandler`，使用 `ResourceStack` 作为存储内容，用于那些本身就是物品栏中实际对象的 `Resource` 实现。
:::

### 能量处理器 {#energy-handler}

`EnergyHandler` 是 `ResourceHandler` 的精简版本，只包含一个存储 `long` 的索引。因此，它只检查可存储多少单位（`getCapacityAsLong` / `getCapacityAsInt`），以及已经存储了多少单位（`getAmountAsLong` / `getAmountAsInt`）。此外，`insert` 和 `extract` 不再接收索引，因为只有一个索引；也不再需要 `Resource`，因为底层对象是原始值。

和 `ResourceHandler` 一样，根据你的用例，有不同类型的 `EnergyHandler`。最常见的是 `SimpleEnergyHandler`，它提供基础实现以及插入/提取限制。

```java
// 创建能量处理器。
EnergyHandler energy = new SimpleEnergyHandler(1000);
```

### 物品访问 {#item-access}

`ItemAccess` 也是 `ResourceHandler` 的精简版本，提供对特定存储位置中单个物品的访问。它通常在[物品能力][capabilities]中用于修改该能力附着的物品。因此，它只提供资源（`getResource`）和当前存在的物品数量（`getAmount`）。此外，`insert` 和 `extract` 不再接收索引，因为只有一个索引。不过，由于物品也可以存储数据，`ItemAccess` 通过 `getCapability` 提供了一种借由[能力][capabilities]访问已存储数据的方式，前提是该能力是带有 `ItemAccess` 上下文的 `ItemCapability`。

和 `ResourceHandler` 一样，根据用例不同，也有不同类型的 `ItemAccess`。最常见的两个是 `PlayerItemAccess` 和 `HandlerItemAccess`：前者包装玩家物品栏中的特定槽位，后者包装 `ResourceHandler` 中的特定索引。

```java
// 为某个位置创建物品访问。
// 假设我们有某个 `Player` player。
ItemAccess access = ItemAccess.forPlayerInteraction(player, InteractionHand.MAIN_HAND);

// 获取被引用物品的数据
ItemResource item = access.getResource();
int count = access.getAmount();

// 获取堆叠上的物品能力。
// 例如，如果该物品是流体容器：
ResourceHandler<FluidResource> fluidContainer = access.getCapability(Capabilities.Fluid.ITEM);
```

## 在处理器之间转移 {#transferring-between-handlers}

`Transaction` 促进 `Resource` 在 `ResourceHandler` 之间的转移。在这里，资源会从其 `ResourceHandler` 中被 `insert` 和 `extract`。调用 `Transaction#commit` 后，如果插入和提取已经完成，则一次转移会被认为有效或完成。

`Transaction` 是 `AutoCloseable`，这意味着启动事务的标准方式，是通过 try-with-resources 块使用 `Transaction#openRoot`：

```java
// 假设我们有两个 `ResourceHandler<ItemResource>`：apples 和 emeralds。

// 打开事务。
try (Transaction tx = Transaction.openRoot()) {
    // 从资源处理器插入和提取。
    ItemResource appleResource = ItemResource.of(Items.APPLE);
    ItemResource emeraldResource = ItemResource.of(Items.EMERALD);

    int numOfApples = apples.extract(appleResource, 5, tx);
    int numOfEmeralds = emeralds.extract(emeraldResource, 1, tx);

    // 执行任何必要验证。
    if (numOfApples == 5 && numOfEmeralds == 1) {
        numOfEmeralds = apples.insert(emeraldResource, numOfEmeralds, tx);
        numOfApples = emeralds.insert(appleResource, numOfApples, tx);

        if (numOfApples == 5 && numOfEmeralds == 1) {
            // 将事务标记为完成。
            tx.commit();
        }
    }
}
```

:::tip

`ResourceHandlerUtil` 提供了许多有用方法，用于检查 `ResourceHandler` 的当前状态，或在处理器之间进行一般事务操作。例如，上面的绿宝石换苹果交易可以简化为：

```java
// 假设我们有两个 `ResourceHandler<ItemResource>`：apples 和 emeralds。

// 打开事务。
try (Transaction tx = Transaction.openRoot()) {
    // 从资源处理器插入和提取。
    ItemResource appleResource = ItemResource.of(Items.APPLE);
    ItemResource emeraldResource = ItemResource.of(Items.EMERALD);

    int applesMoved = ResourceHandlerUtil.moveStacking(
        // 从 apples -> emeralds 移动。
        apples, emeralds,
        // 检查要移动哪些资源。
        appleResource::equals,
        // 要移动的资源数量。
        5,
        // 事务上下文。
        tx
    );
    int emeraldsMoved = ResourceHandlerUtil.moveStacking(
        emeralds, apples, emeraldResource::equals, 1, tx
    );;

    // 执行任何必要验证。
    if (applesMoved == 5 && emeraldsMoved == 1) {
        // 将事务标记为完成。
        tx.commit();
    }
}
```

:::

如果多个事务同时发生，`Transaction` 也可以通过 `Transaction#open` 在自身内部包含 `Transaction`。

```java
// 打开事务。
try (Transaction tx = Transaction.openRoot()) {
    // 事务 A
    try (Transaction atx = Transaction.open(tx)) {
        // 从资源处理器插入和提取。

        // ...

        // 标记为完成。
        atx.commit();
    }

    // 事务 B
    try (Transaction btx = Transaction.open(tx)) {
        // 从资源处理器插入和提取。

        // ...

        // 也许这个事务无效，所以不要标记为完成。
    }

    // 将根事务标记为成功，以使成功的内部事务完成。
    tx.commit();
}
```

### 获取快照 {#taking-snapshots}

`Transaction#commit` 本身什么也不做。因此，无论转移是否成功，执行过的插入和提取都是永久的。我们想要的是：对于任何 `Transaction`，只有在它被 `commit` 时，转移才会真正发生。否则，转移应被回滚。

这就是 `SnapshotJournal<T>` 的作用。顾名思义，它可以在修改处理器内容之前立即获取当前处理器状态的 `T`“快照”。然后，如果事务成功，它可以释放该快照；如果事务不成功，它可以把处理器恢复到之前的状态。每个 `SnapshotJournal` 至少必须实现两个方法：`createSnapshot` 用于真正创建保存状态，`revertToSnapshot` 用于把处理器恢复到指定状态。如果由于处理器中的更改需要通知或更新任何底层对象，那么 journal 也可以重写 `onRootCommit` 来处理这些更改。

所有 NeoForge `ResourceHandler` 实现都会以某种方式使用 `SnapshotJournal`，要么直接在处理器本身上使用，要么作为其中的字段。只有在创建新的 `ResourceHandler` 时，才需要实现 `SnapshotJournal`。

```java
// 我们可以使用已存储对象作为快照值，因为我们只需要
// 跟踪一个索引。
public class ExampleResourceHandler extends SnapshotJournal<ExampleObject> implements ResourceHandler<ExampleResource> {

    private ExampleObject object;

    public ExampleResourceHandler(ExampleObject object) {
        // ...
    }
    
    // ...

    @Override
    protected ExampleObject createSnapshot() {
        // 创建对象快照。
        // 这应当是不可变的。
        ExampleObject original = this.object;
        this.object = new ExampleObject(
            original.id(), original.count(), ImmutableMap.copyOf(original.flags())
        );
        return original;
    }

    @Override
    protected void revertToSnapshot(ExampleObject snapshot) {
        // 将处理器状态恢复到快照。
        this.object = snapshot;
    }

    // 我们需要更新 insert 和 extract 方法，以便在每次修改前创建快照。

    @Override
    public int insert(int index, ExampleResource resource, int amount, TransactionContext transaction) {
        // 将资源插入给定索引，并返回放入的数量。

        // 验证参数。
        Objects.checkIndex(index, size());
        TransferPreconditions.checkNonEmptyNonNegative(resource, amount);

        // 检查是否可以从该位置插入资源。
        ExampleObject current = this.object;
        if (current.count() == 0 || (current.id() == resource.id() && current.flags().equals(resource.flags()) && this.isValid(index, resource))) {
            // 计算要插入的数量。
            int insertedAmount = Math.min(amount, this.getCapacityAsInt(index, resource) - current.count());

            if (insertedAmount > 0) {
                // 在修改内容之前为处理器创建快照。
                this.updateSnapshots(transaction);

                // 更新内容。
                if (current.count() == 0) {
                    this.object = new ExampleObject(
                        resource.id(), insertedAmount, new HashMap<>(resource.flags())
                    );
                } else {
                    this.object.setCount(current.count() + insertedAmount);
                }

                // 返回插入数量。
                return insertedAmount;
            }
        }

        // 如果不匹配，则什么也不插入。
        return 0;
    }

    @Override
    public int extract(int index, ExampleResource resource, int amount, TransactionContext transaction) {
        // 从给定索引提取内容，并返回取出的数量。

        // 验证参数。
        Objects.checkIndex(index, size());
        TransferPreconditions.checkNonEmptyNonNegative(resource, amount);

        // 检查是否可以从该位置提取资源。
        ExampleObject current = this.object;
        if (current.id() == resource.id() && current.flags().equals(resource.flags())) {
            // 计算要提取的数量。
            int extracted = Math.min(current.count(), amount);

            if (extracted > 0) {
                // 在修改内容之前为处理器创建快照。
                this.updateSnapshots(transaction);

                // 更新内容。
                this.object.setCount(current.count() - extracted);

                // 返回提取数量。
                return extracted;
            }
        }

        // 如果不匹配，则什么也不提取。
        return 0;
    }
}
```

这样，我们的事务现在也会正确处理物品栏状态：

```java
// 假设我们有两个 `ResourceHandler<ExampleResource>`：exampleA 和 exampleB。

// 打开事务。
try (Transaction tx = Transaction.openRoot()) {
    // 从资源处理器插入和提取
    ExampleResource resource = new ExampleResource(new ExampleObject(0, 1, Map.of()));

    // 尝试提取并插入所需资源
    if (exampleA.extract(resource, 1, tx) == 1 && exampleB.insert(resource, 1, tx) == 1) {
        // 如果成功，提交事务以使更改永久生效。
        tx.commit();
    }

    // 否则，事务会中止，两个处理器都会把其内容恢复到
    // 事务发生之前。
}
```

[capabilities]: capabilities.md
[container]: container.md
[datacomponent]: ../items/datacomponents.md
[handler]: #resource-handlers
[items]: ../items/index.md
[itemstack]: ../items/index.md#itemstacks
[livingentity]: ../entities/livingentity.md
[playerinv]: container.md#containers-on-players-player-inventory
[transaction]: #transferring-between-handlers
