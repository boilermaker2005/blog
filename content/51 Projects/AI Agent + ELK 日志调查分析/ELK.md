ELK 三个组件的分工是：
- Logstash 接收、处理并输出日志。
- Elasticsearch 存储日志并提供检索与分析能力。
- Kibana 提供查询和可视化界面。

Elasticsearch 是一个专门用于搜索和分析大量数据的分布式引擎。在当前项目里，它负责保存日志。它基于 Apache Lucene，数据以 JSON 文档保存。

数据组织形式例如：

``` json
{
  "@timestamp": "2026-10-16T09:30:00+08:00",
  "service": {
    "name": "order-service"
  },
  "log": {
    "level": "ERROR"
  },
  "message": "Database connection timeout",
  "duration_ms": 1200
}
```

这条 JSON 就是一份 Document。

| 概念       | 含义              | 日志场景示例                   | 类比 MySQL     |
| -------- | --------------- | ------------------------ | ------------ |
| Document | 一条数据记录          | 一条错误日志                   | record       |
| Field    | 文档中的字段          | `message`、`service.name` | column       |
| Index    | 一组文档的逻辑集合（数据集合） | `logs-order-prod`        | table        |
| Mapping  | 字段类型及索引方式的定义    | `@timestamp` 是日期类型       | 数据类型 + index |
| `_id`    | 文档标识            | 用于精确获取某条文档               | select       |
# Mapping

Mapping 决定一个字段如何被解释、处理和索引。

例如创建 `logs-demo` 这个 Index 的 Mapping：

``` http
PUT logs-demo
{
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "service_name": { "type": "keyword" },
      "level": { "type": "keyword" },
      "duration_ms": { "type": "long" },
      "message": {
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "raw": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      }
    }
  }
}
```


于是 Elasticsearch 会明白：

| 字段                     | 处理规则                             |
| ---------------------- | -------------------------------- |
| `@timestamp`           | 按日期解析，支持时间范围查询                   |
| `service_name`、`level` | 将完整字符串作为一个值，适合精确匹配和分组            |
| `duration_ms`          | 按整数处理，支持范围、求和、平均值                |
| `message`              | 使用 `standard` 分析器处理，支持全文检索       |
| `message.raw`          | 对同一个 `message` 建立另一种索引形式，用于完整值匹配 |


因此，Mapping 会影响字段接受什么数据、生成什么检索结构、能执行哪些查询和统计。

假设写入三条文档 D1、D2、D3，它们的 message 字段为：

- D1 -> Database connection timeout
- D2 -> Redis connection refused
- D3 -> Database query failed

standard 分析器会进行分词和小写转换：

- D1 -> database、connection、timeout
- D2 -> redis、connection、refused
- D3 -> database、query、failed

这些结果称为 Token 或 Term。

将这个对应关系反过来，称为倒排索引。

# 倒排索引

| 词项 | 包含它的文档 |
|---|---|
| `database` | D1、D3 |
| `connection` | D1、D2 |
| `timeout` | D1 |
| `redis` | D2 |
| `refused` | D2 |
| `query` | D3 |
| `failed` | D3 |
查询 connection 时，搜索引擎先找到这个 Term，再读取对应的文档列表，而不必逐条读取所有日志并执行字符串包含判断。

多个条件可以组合：

```
database AND connection
→ {D1, D3} ∩ {D1, D2}
→ {D1}

database OR connection
→ {D1, D3} ∪ {D1, D2}
→ {D1, D2, D3}
```

# text 和 keyword

text 和 keyword 的主要区别在于：如何从字段值生成词项。

上面的 message 创建了两类 Mapping：

- `message` -> database、connection、timeout
- `message.raw` -> Database connection timeout

这称为 Multi-fields，多字段映射。写入 JSON 时只需要提供 message，不需要提供 `message.raw`。

# 查询

Elasticsearch 的查询有两种常见目标：

- 检索文档：
	- 返回最近的 20 条错误日志。
- 聚合分析：
	- 计算每个服务的错误数量、平均耗时、每分钟的请求数。
	- Bucket：把数据分组，例如按服务、按分钟分组。
	- Metric：对数据计算数量、平均值、最大值等。





