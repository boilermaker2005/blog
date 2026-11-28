整体思路为：注解配置规则，Spring AOP 拦截请求，Redis + Lua 原子计数。请求超过频率限制就拒绝，短时间内超限次数过多就暂时封禁。

算法采用固定窗口限流器。

[[51 Projects/抽奖平台/Redis 数据结构#限流相关|限流相关 Redis 数据结构]]

例如：

``` java
@RateLimit(
        key = "#request.activityId + ':' + #request.userId",
        permits = 1,
        window = 1,
        banPermits = 100,
        banWindow = 10,
        banDuration = 600
)
```

| 参数                         | 含义                              |
| -------------------------- | ------------------------------- |
| `key`                      | 同一用户在同一活动下共享限流额度                |
| `permits` + `window`       | 1 秒内最多放行 1 次请求（决定当前请求能不能进入业务方法） |
| `banPermits` + `banWindow` | 10 秒内最多出现 100 次超限（决定需不需要进一步封禁）  |
| `banDuration`              | 超过上述次数后封禁 600 秒                 |
Spring AOP 切面会拦截带有 `@RateLimit` 的方法，然后进行下面的逻辑：

1. 从 `ProceedingJoinPoint` 中解析出类名、方法名、活动名、用户名，这作为 Redis Key 的限流维度，构造出三个 Redis Key。

2. 如果 ban key 已存在，直接返回 HTTP 429。

3. 未被封禁，则执行 lua 增加窗口次数，如果超限 lua 会返回 0，否则返回 1。

4. 若未超限，放行执行原业务方法。

5. 若超限，再次执行 lua 增加超限窗口计数，如果超限次数过多则返回 0，否则返回 1。

6. 若超限次数过多则写入 ban key，返回 HTTP 429。

7. 若超限次数未达封禁标准，返回 HTTP 429。

lua 脚本如下：

``` lua
-- KEYS[1]：计数器
-- ARGV[1]：窗口长度
-- ARGV[2]：窗口内允许的次数

-- key 不存在时，Redis 先按 0 处理，因此第一次执行得到 1。
local current = redis.call('INCR', KEYS[1])

-- 只有第一次计数时设置过期时间。
if current == 1 then
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[1]))
end

if current > tonumber(ARGV[2]) then
    return 0
end

return 1
```





