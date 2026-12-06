给 Agent 看的文档，其关键设计思路只有一个，就是**渐进式披露**。或者说，一切给 Agent 看的文档，都要按 Skills 的思想去组织。例如一个大型系统，有十几个模块，每个模块又有上百个设计契约文档，那么必须有办法让 Agent 知道：什么时候，该去找哪些文档。因此这些文档必须有索引页，必须有清晰的目录结构，把 Agent 引导到具体领域的详细文档。

- `AGENTS.md`
	- Agent 总入口，路径引导。

- `GLOSSARY.md`
	- 术语表。

- `PRODUCT.md`
	- 产品面向的对象，追求什么。

- `DEVELOP.md`
	- `specs/` 的索引。

- `.agents/skills/`
	- Skills 目录。

- `docs/`
	- `agents/`
		- 解释项目 Skills 的使用（如何组合 Skills 成为标准工作流）。
		- 解释项目的文档维护路径、原则。
	- `adr/`
		- 长期且难回滚的架构取舍及原因。

- `specs/`
	- `capabilities/`
		- 系统某功能点长期遵循的约定。
	- `changes/`
		- 放规约文件 `spec.md`（[[SDD]]）。

