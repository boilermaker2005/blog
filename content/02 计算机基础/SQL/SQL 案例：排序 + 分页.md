``` SQL
trade_order (
    id           BIGINT PRIMARY KEY,
    buyer_id     BIGINT,
    status       VARCHAR(20),
    deleted      TINYINT,
    created_at   DATETIME(3),
    order_no     VARCHAR(64),
    amount       DECIMAL(12, 2)
)
```

要求：查询某个用户已支付、未删除的订单，在指定时间范围内按创建时间倒序排列，每次获取 20 条，支持游标翻页。订单创建时间可能有重复。

SQL 分析：
- 入度：`buyer_id`、`status`、`deleted`、`created_at`
	- 调用方需提供 buyerId、startTime、endTime 用于基础查询。
	- 还需提供 cursorTime 和 cursorId 用于游标分页，表示上一页最后一条订单的创建时间和主键。
- 出度：`order_no`、`amount`、`id`、`created_at`
	- 其中 `id` 与 `created_at` 用于游标分页。因为题目说 `created_at` 会有重复，`created_at` 相同的订单需根据 `id` 进一步排序。

SQL：

注意，WHERE 条件的书写顺序通常是任意的，MySQL 优化器不是根据顺序去判断，而是根据可用索引、统计信息和成本模型综合选择执行计划。

``` sql
SELECT
    o.id,
    o.order_no,
    o.amount,
    o.created_at
FROM trade_order o
WHERE o.buyer_id = :buyerId
  AND o.status = 'PAID'
  AND o.deleted = 0
  AND o.created_at >= :startTime
  AND o.created_at < :endTime
  AND (
      o.created_at < :cursorTime
      OR (
          o.created_at = :cursorTime
          AND o.id < :cursorId
      )
  )
ORDER BY
	o.created_at DESC,
	o.id DESC
LIMIT 20;
```

索引分析：

1. 分析等值条件：
	- `buyer_id` 毋庸置疑要放在复合索引的最左侧，因为它是该表的最关键字段，可能还会有其他 SQL 使用到它。
	- 由于 `status` 和 `deleted` 的区分度较低，我们可以最后再考虑是否加入复合索引。
2. 分析范围条件和排序条件：
	- 该 SQL 的重点就是 `created_at` 的有序性，我们希望优先满足这点。
	- `id` 作为 `created_at` 相同时的进一步排序，取值不多。

由此分析出一个简洁的索引是：

``` sql
CREATE INDEX idx_order_buyer_time
ON trade_order (
    buyer_id,
    created_at DESC,
);
```

那么进一步分析 `status` 和 `deleted`：

一般在电商系统中，对 `(buyer_id, status, deleted)` 做等值查询的 SQL 是非常多的。

因此也可以考虑：

``` sql
CREATE INDEX idx_order_buyer_page
ON trade_order (
    buyer_id,
    status,
    deleted,
    created_at DESC
);
```

需要注意的是，如果这样建立索引，不能写取多个 status 值的 SQL，因为只有单个 status 值下的 `created_at` 是有序的。






