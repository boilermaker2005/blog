诸如 Codex、Claude Code 这类 Agent，是典型的 CodeAct。

它们的核心工具很少，通常只有：

- Bash：用于执行系统命令与脚本。
- Write：用于创建新文件或覆盖写入。
- Edit：用于对文件内容进行精确修改。
- Read：用于读取文件内容。
- AskUserQuestion：用于实现人机回环（Human-in-the-loop）。
- Glob：用于基于通配符模式匹配查找文件路径。
- Grep：用于在文件内容中进行关键词搜索。
- WebSearch：用于执行联网搜索。
- WebFetch：用于抓取指定网页内容。

其设计思路不再是通过堆砌大量工具或构建复杂工作流来硬性引导模型。而是为模型构建理想的工作环境，即根据模型的需求来封装环境能力。

本质上，其底层是 Loop + Bash，或者说 CodeAct + Bash。

这相当于赋予了 LLM 对计算机的控制权，因为 ‘*Bash is all you need*’。

---

另一个明确的原则是：

- 按需暴露能力，并用代码处理适合程序化完成的步骤。

不要把大量工具定义一次性放进上下文。系统可以连接几百个工具，但先只让模型看到工具搜索入口，需要时才加载相关工具的说明。这就是 Skill 的渐进加载。

不要让每一步数据处理都经过一次模型推理。例如，“查询错误率超过阈值的服务”，如果模型只能调用工具，它可能会调用很多次 `get_metrics(serviceName)`，每一次调用都涉及一次 ReAct 循环。此时可以让模型生成工具编排代码，模型可能生成：

``` python
abnormal = []

for service in list_services():
    metrics = get_metrics(service)
    if metrics["error_rate"] > threshold:
        abnormal.append(service)

print(abnormal)
```

变化在于，循环、比较和汇总由程序完成，LLM 最后只读取筛选结果，不必逐个阅读所有原始返回值。

这实际上是三个维度：

- Agent 拥有什么工具能力？
- Agent 采用什么策略向模型展示这些工具？
- LLM 采用什么策略调用这些工具？

一个系统可以拥有上千个工具，每次只展示少数入口，同时允许 LLM 用代码组合其中一部分。