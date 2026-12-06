Agent 至少需要具备读取（Read）与执行（Act）的基础能力，由此其必须支持两个核心工具：

- Read 工具用于读取任意文件内容。
- Bash 工具用于执行系统命令，包括遍历目录、运行脚本、创建文件等。

运行流程：

![[Pasted image 20261015133353.png]]

初始化阶段，Agent 遍历预设存放 Skills 的目录（如 Claude Code 预设的目录为 `.claude/skill/`），读取每个 Skill 文件夹中 `SKILL.md` 的标签，并将这些标签注入系统提示词。LLM 由此获知当前可用的 Skills 集合。

任务处理阶段：
- 当 LLM 判断某任务可能匹配某个 Skill 时，触发 Read 工具，读取该 Skill 的完整 `SKILL.md`。
- 若文档指示需执行脚本或查阅资料，则进一步调用 Bash 执行代码脚本或 Read 工具获取所需资源。

整个流程天然适配 ReAct 架构，LLM 负责推理与决策，工具负责感知与行动。

