首先要明确，HTTP 本身就支持流式发送：`HTTP/1.1` 有 `Transfer-Encoding: chunked`，`HTTP/2` 有自己的二进制帧（[[HTTP#HTTP/1.1 与 HTTP/2]]）。

你可以直接分块发送普通文本，前端自己持续读取、拼接并显示，就能做出逐字输出的效果。

SSE 的实际价值是采用了现成约定：浏览器原生 `EventSource` 会解析 SSE 格式、分发回调，并在可重连的断开情况下自动重连。还可以携带 `Last-Event-ID`，让服务端据此实现补发。补发逻辑仍需要服务端实现。

如果不用封装好的 `EventSource`，用 fetch 手动读取 SSE，这些客户端行为也需要自己实现。

本质来说，SSE 只是标准事件格式，遵循这套格式的好处是其具有配套的客户端支持。

具体来说：

- 客户端请求服务器的 `/events` 端口。
- 服务器响应报文中声明 `Content-Type: text/event-stream`，然后持续写入符合 SSE 格式的文本。
- 客户端集齐一个完整 SSE 事件后，展示给页面。
- 如果使用 `EventSource`，当服务器响应结束、网络中断，`EventSource` 会自动重新请求 `/events` 端口，也就是重连。除非前端调用 `source.close()` 取消接收。

例如：

```javascript
const source = new EventSource("/events");

// 遇到 SSE 事件结束标识，回调这个函数
source.onmessage = (event) => {
  console.log(event.data);
};

// done 是业务自行约定的事件名
source.addEventListener("done", () => {
  source.close();
});
```

此时，SSE 协议已经被封装在 `EventSource` 下了。

# 协议格式

| 约定           | 含义              |
| ------------ | --------------- |
| `event: ...` | 事件类型，可省略        |
| `id: ...`    | 事件 ID，可用于重连后的恢复 |
| `retry: ...` | 重连等待时间          |
| `data: ...`  | 消息内容            |
| 空行           | 一条事件结束          |

