SSE 全称 Server-Sent Events，服务端发送事件。也就是，客户端发起一次 HTTP 请求，服务端保持响应打开，有消息就继续往这个响应里写。响应类型是：`Content-Type: text/event-stream`。

SSE 协议消息格式：

```
id: 消息编号
event: 消息类型
data: 消息文本，该项目中使用 JSON
空行表示消息结束
```

Reactor 中，Sink 负责发布事件，Flux 负责将事件暴露给订阅者。

| 层次      | 项目使用的组件                    | 负责                       |
| ------- | -------------------------- | ------------------------ |
| Reactor | `Sinks.Many`、Flux          | 发布事件、缓存重放、过滤、合并心跳、结束流    |
| Spring  | ServerSentEvent、Controller | 将事件转换为 SSE 格式，通过 HTTP 输出 |
| 前端      | fetchEventSource           | 接收事件、更新页面、断线重连           |
相关流程为：

``` mermaid
sequenceDiagram
    participant UI as 前端
    participant API as AgentRunController
    participant Run as AgentRunService
    participant SSE as SseService
    participant Sink as SseChannel

    UI->>API: POST /api/agents/{agentId}/runs
    API->>Run: run
    Run->>SSE: open（创建独立 SSE Sink）
	SSE->>Sink: new
	Sink-->>SSE: 实例
	SSE->>SSE: 缓存
    Run-->>API: runId
    API-->>UI: runId

    UI->>API: GET /api/runs/{runId}/events
    API->>SSE: subscribe
    SSE->>Sink: subscribe

    loop 调查过程中
        Run->>SSE: publish
        SSE->>Sink: publish
    end

    Run->>SSE: complete 流
    SSE->>Sink: complete 流
    UI->>API: GET /api/runs/{runId}
    API-->>UI: 最终状态与报告
```

提交调查时，先创建独立事件通道。随后接口立即返回 `202 Accepted` 和 `runId`。

调查任务由 workers 线程池执行，执行进度由 SseChannel 向外发布。由此，任务执行与浏览器连接分离：浏览器断开 SSE，并不会直接取消正在执行的调查。

SseChannel 提供基础的发布订阅能力。

``` java
public final class SseChannel {

    private final Sinks.Many<AgentSseEvent> sink; // 支持多次发布事件
    private volatile long lastId;
    private boolean completed;
    private Instant completedAt;
    
    /**
	 * 初始化
     */
    public SseChannel(int replayLimit) {
        /*
         * 允许多个订阅者，并缓存最近若干条事件，新订阅者先收到缓存，再继续接收实时事件。
         * 因为后台可能在前端建立 SSE 连接前就已经发布了一些事件，
         * 有了 replay()，晚连接的前端仍然可以收到它。
         */
        this.sink = Sinks.many().replay().limit(replayLimit);
    }
    
    /**
	 * 发布
     */
    public synchronized void publish(Instant occurredAt,
                                     AgentSseEvent.Type type,
                                     Map<String, ?> data) {
        if (completed) return;
        long nextId = lastId + 1; // 分配递增的事件 ID
        AgentSseEvent event = new AgentSseEvent( // 封装事件类型、发生时间和业务数据。
                nextId, type, new SseNotification(occurredAt, Map.copyOf(data)));
                
		// 生产者投递消息
        Sinks.EmitResult result = sink.tryEmitNext(event);
        
        if (result.isFailure())
            throw new AppException(CommonErrorCode.CONFLICT, 
		            "SSE event emission failed: " + result);
        lastId = nextId;
    }
    
    /**
	 * 订阅
     */
    public Flux<AgentSseEvent> subscribe(long cursor,
                                        Duration heartbeatInterval,
                                        Duration streamTimeout) {
        if (cursor < 0 || cursor > lastId)
            throw new AppException(CommonErrorCode.INVALID_ARGUMENT, 
		            "Invalid Last-Event-ID");
		            
		/*
         * 把 Sink 暴露为一个 Flux，asFlux() 返回的是原 Sink 所关联的 Flux 视图。
         * filter() 根据客户端提供的 cursor 去除已经处理过的事件。
         * map() 将协议转换为 Spring SSE
         */
        Flux<ServerSentEvent<SseNotification>> events = sink.asFlux()
                .filter(event -> event.id() > cursor)
                .map(event -> ServerSentEvent.builder(event.notification())
                        .id(Long.toString(event.id()))
                        .event(event.type().name())
                        .build());
        /*
	     * 创建一个新的流用于心跳检测。
	     * comment() 会向流写入 SSE 注释，SSE 注释会经过网络发送，但 SSE 解析器
	     * 会忽略注释内容，不将其当作任何消息。服务端通过定时写入注释，减少连接因长期
	     * 没有数据而被代理关闭的情况，这就是心跳检测。
         */                
        Flux<ServerSentEvent<SseNotification>> heartbeats = 
		        Flux.interval(heartbeatInterval)
                .map(ignored -> ServerSentEvent.<SseNotification>builder()
                        .comment("heartbeat")
                        .build());
                
        return events.publish(shared -> Flux.merge(
                shared,
                heartbeats.takeUntilOther(shared.ignoreElements()))
        ).take(streamTimeout);
    }
}
```

heartbeats 和 events 是两条独立的流：

- events：`start ─── 计划生成 ─── 工具完成 ─── complete`
- heartbeats：`heartbeat ─── heartbeat ─── heartbeat ─── heartbeat ─── forever...`

`merge()` 会使其变成：

- `start —— heartbeat —— 计划生成 —— heartbeat —— 工具完成 —— heartbeat —— complete`

但合并后的流要在 events 和 heartbeats 都结束时才会结束。

所以需要让 heartbeats 在 events 结束时也一起结束，否则合并后的流永远无法结束。

`heartbeats.takeUntilOther(shared.ignoreElements())` 表示持续发送心跳，直到观察到业务流结束信号。

当调用 `sink.tryEmitComplete()`，发出业务流结束信号。

Controller 中声明：

``` java
@GetMapping(
		value = "/api/runs/{investigationId}/events",
		produces = MediaType.TEXT_EVENT_STREAM_VALUE
)
```

业务代码不需要手动调用 `subscribe()`，Spring 的响应处理机制会消费这个 Flux，逐条输出事件。

