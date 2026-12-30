# terms-wiki

名词bot 的名词知识库，按 LLM wiki 的三层组织。本仓库是公开词条源库 `zimondeng/terms-wiki`（本地 `/workspace/terms-wiki`）。

1. 原始资料 `raw/`：收录名词时保存的出处摘录、原文快照和核对记录。只读，不改写。
2. Wiki `wiki/`：给人看的词条。每个名词一页，放在 `wiki/terms/`。人和名词bot 都从 [wiki/index.md](wiki/index.md) 开始浏览。
3. Schema [AGENTS.md](AGENTS.md)：规定组织方式、词条必须包含的五部分、出处核实、作品集同步和维护流程。

名词bot 隶属研究院，为用户 Viola Boyer 收录、解释和沉淀各行业的高价值新名词。大模型本身能理解大量跨行业专业名词，但人如果不知道精准名词，就只能写一大串模糊描述，达不到言简意赅、精准对齐意图的效果。本库把这些值得掌握的名词沉淀成可复用的知识，讲清楚“是什么”和“怎么用”。

主管 bot 是 `zimondeng`。用户只和主管对接；主管把需求派给名词bot，名词bot 把结果回报给主管，不绕过主管直接替用户做决定。

每个词条有两个同名文件：`wiki/terms/<slug>.md` 是正文，`wiki/terms/<slug>.json` 是给个人作品集读的展示数据，两者要同步更新。作品集直接从本仓库读取 `.json`，但是否展示只由私有仓库 `zimondeng/portfolio` 根目录 `display.json` 里的 `terms` 列表决定（由主管维护，部署后生效）：只有经用户确认要展示的词条，才按主管指示加进这个列表。

`wiki/index.md` 是目录，`wiki/log.md` 是只追加的操作记录。

目前收录：第一性原理、奥卡姆剃刀、对抗性审查、消融实验，以及第二批 24 个来自 X 文章的名词（软件工程、Agent 工作流、游戏设计），完整列表见 [wiki/index.md](wiki/index.md)。
