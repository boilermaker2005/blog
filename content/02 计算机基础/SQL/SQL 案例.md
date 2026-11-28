某电商系统数据库中包含以下两张表：

| 客户表 customer 字段 | 含义      |
| --------------- | ------- |
| `custid`        | 客户编号，主键 |
| `custname`      | 客户姓名    |
| `idtype`        | 证件类型    |
| `idno`          | 证件号码    |

| 订单表 order 字段  | 含义                    |
| ------------- | --------------------- |
| `orderid`     | 订单编号，主键               |
| `custid`      | 客户编号，关联客户表的 `custid`  |
| `orderdate`   | 订单发生时间，类型为 `DATETIME` |
| `orderamt`    | 订单原价金额                |
| `discountamt` | 订单优惠后的实际成交金额，非优惠减免金额  |

已知：
- 两个金额字段均采用 `DECIMAL(12,2)`，单位为元，且不为 NULL。
- `0 <= discountamt <= orderamt`，因此每笔订单的优惠金额为 `orderamt - discountamt`。
- 订单表中的记录均为有效订单，不考虑取消、退款等情况。

编写 SQL，查询 2023 年内累计优惠金额不少于 5000 元的所有客户，返回客户编号、姓名、证件类型、证件号码及该年度累计优惠金额。

``` sql
SELECT
    c.custid,
    c.custname,
    c.idtype,
    c.idno,
    t.total_discount
FROM customer AS c
JOIN (
    SELECT
        custid,
        SUM(orderamt - discountamt) AS total_discount
    FROM `order`
    WHERE orderdate >= '2023-01-01 00:00:00'
      AND orderdate <  '2024-01-01 00:00:00'
    GROUP BY custid
    HAVING SUM(orderamt - discountamt) >= 5000
) AS t ON c.custid = t.custid;
```