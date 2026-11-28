
| 逻辑数据结构    | 物理数据结构                                              |
| --------- | --------------------------------------------------- |
| string    | raw：长字符串<br>int：整数<br>embstr：短字符串                   |
| hash      | hashtable：标准字典实现<br>ziplist：压缩列表                    |
| list      | quicklist：由 ziplist 作为节点的双向链表                       |
| set       | hashtable：value 被设为 NULL，只用 key 来表示。<br>intset：整数数组 |
| zset 有序集合 | ziplist<br>skiplist：跳表                              |
