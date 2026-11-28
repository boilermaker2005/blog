整体思路是在 Spring 容器外构建新对象并原子切换引用。

项目的 LLM API、MCP、LLM、Agent Node、Agent 都可以在数据库进行配置。

配置发生变动，热更新发生时：

`AgentRuntimeFactory#loadSnapshot(agentId)` 该方法会在一个 MySQL 事务中加载配置数据，并构造一个运行时快照，Runtime 加载只依赖这个快照。

具体来说，加载依赖两个组件：

- AgentRuntimeFactory 负责具体对象的创建。例如，构造 McpSyncClient、发现 `List<ToolCallback>`、创建系统工具注册中心、以及构造 `Map<AgentNodeRole, ChatModel>`。

- AgentRuntimeBuilder 负责组装上述对象，以及在 AgentRuntime 构造好之前临时持有连接资源。

现在已经构造出了 AgentRuntime，需要在系统的 AgentRuntime 注册中心进行版本原子替换。

``` java
public CompletionStage<Void> publish(AgentRuntime newRuntime) {
    AgentRuntime previous;

    registryLock.writeLock().lock();
    try {
        ensureOpen();

        previous = runtimes.get(newRuntime.agentId());
        if (previous != null && newRuntime.version() <= previous.version()) {
            throw new Exception("AgentRuntime 版本必须递增...");
        }

        runtimes.put(newRuntime.agentId(), newRuntime);

    } finally {
        registryLock.writeLock().unlock();
    }

    return previous == null
            ? CompletableFuture.completedFuture(null)
            : retireAndClose(previous);
}
```

这个方法首先在哈希表中替换旧版本，此时新版本已经对外可见，并开始接收新请求。同时异步地使旧版本退役，退役状态的 AgentRuntime 需要等待旧请求消耗完毕。最后 AgentRuntime 会释放资源，完全关闭。

旧版本退役是异步的，不会同步等待旧请求排空导致配置更新线程被阻塞。

调用流程为：

``` java
// AgentRuntimeRegistry#retireAndClose
private CompletionStage<Void> retireAndClose(AgentRuntime runtime) {
	return runtime.retire().thenRunAsync(
			() -> {
				try {
					runtime.close();
				} catch (Exception e) {
					throw new AppException(AgentErrorCode.INVALID_STATE, 
							"关闭 AgentRuntime 失败", e);
				}
			}, retirementExecutor);
}

// AgentRuntime#retire
CompletionStage<Void> retire() {
	lifecycleLock.lock();
	try {
		if (state == State.ACTIVE) state = State.RETIRING;
		if (activeLeases == 0) drainedFuture.complete(null);
		return drainedFuture;
	} finally {
		lifecycleLock.unlock();
	}
}

// AgentRuntime#close
@Override
public void close() {
	lifecycleLock.lock();
	try {
		state = State.CLOSED;
		drainedFuture.complete(null);
	} finally {
		lifecycleLock.unlock();
	}

	releaseOwnedResources();
}
```

这里使用 CompletableFuture 进行异步任务的组合。并将异步事件返回，使调用方可以继续组合事件。

drainedFuture 是如下所示的一个异步事件。

```java
private final CompletableFuture<Void> drainedFuture = new CompletableFuture<>();	
```

该事件在 `RETIRING && activeLeases == 0` 时完成。

连接 AgentRuntime 的线程会拿到该 AgentRuntime 的 Lease，这个 Lease 有两个作用：
- 让 AgentRuntime 明确有多少线程连接自己。
- 连接者通过这个对象访问 AgentRuntime 持有的资源。

