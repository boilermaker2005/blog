在 Java 系统中，Entity（实体）并不是语言层面的概念，而是一种软件建模概念。

下文针对 DDD 架构中的 ‘领域 Entity’，而非数据映射对象。在 DDD 中，Entity 是领域模型的一部分。

Entity 的本质是身份，而不是数据。它的核心特征是 ‘身份连续性’，这意味着：

- Entity 具有唯一身份，且状态发生变化不影响身份。在整个实体生命周期保持身份连续性。

例如：

``` java
public class Order {
    private Long orderId;
    private Long userId;
    private BigDecimal amount;
    private OrderStatus status;
}

// 假设有两个订单
Order order1 = new Order(1001L, 1L, 100, PENDING);
Order order2 = new Order(1002L, 1L, 100, PENDING);
```

即使它们的用户、金额、状态完全相同，它们依然是两个不同的 Entity，因为身份不同。

而如果调用一个方法 `order.confirm()`，该方法会改变 Order 的 status。此时订单从待确认变为已确认，其属性发生变化，但仍然是原来的订单，所以也还是原来的 Entity。

# 维护业务约束

‘维护业务约束’ 是 Entity 的基本职责。这主要包括 ‘维护内部状态流转’ 和 ‘维护内部数据正确性’ 两方面。

例如：

传统贫血模型（Anemic Domain Model）可能设计为：

``` java
public class Order {
    private Long id;
    private OrderStatus status;
    private List<OrderItem> items = new ArrayList<>();
    private BigDecimal totalAmount = BigDecimal.ZERO;

    public void setStatus(OrderStatus status) {
        this.status = status;
    }
    
    public List<OrderItem> getItems() {
	    return items;
    }
    
    public BigDecimal getTotalAmount() {
	    return totalAmount;
    }
}

```

此时，对象自身无法保证状态变更与数据操作的合法性。

而 Entity 倾向于使用具有明确业务语义的方法，例如：

``` java
public void confirm() {
	if (status != OrderStatus.PENDING) {
		throw new IllegalStateException("订单状态不允许确认");
	}

	this.status = OrderStatus.CONFIRMED;
}

public void cancel() {
	if (status != OrderStatus.PENDING) {
		throw new IllegalStateException("当前订单不允许取消");
	}

	this.status = OrderStatus.CANCELLED;
}

public void addItem(OrderItem item) {
	if (status != OrderStatus.PENDING) {
		throw new IllegalStateException("当前订单不可修改");
	}

	items.add(item);

	recalculateAmount();
}

private void recalculateAmount() {
	totalAmount = items.stream()
			.map(OrderItem::getSubtotal)
			.reduce(BigDecimal.ZERO, BigDecimal::add);
}
```

这样一来，‘不合法的状态转换’ 与 ‘不合法的数据操作流程’ 可以被很大程度避免。

此时，调用方只表达调用意图，而不直接操作 Entity 内部状态。这实际上是 OOP 设计中的一个基本思想，数据与维护数据正确性的行为，应当尽可能放在一起。

# 能力边界

通常的判断标准是：

- 某个操作能否主要依靠 Entity 自身掌握的领域状态和业务规则完成？

如果可以，那么这个操作通常适合放在 Entity 内部。如果还需要协调外部服务、其他聚合或者基础设施，就通常不适合。

例如：

``` java
public void pay() {
	paymentClient.createPayment(...);

	orderMapper.update(...);

	redisTemplate.delete(...);
}
```

这类方法不应存在于 Entity。Entity 不应该主动与外部系统交互。