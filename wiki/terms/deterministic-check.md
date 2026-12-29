# 确定性检查

- 英文原词：deterministic check；复数 deterministic checks
- 常见别名：确定性约束、确定性校验。相关内容：lint 规则（lint rule）、类型检查（type checking）、自动化测试

## 1. 一句话定义

确定性检查是对同样的代码或输入总是给出同样判定结果的自动检查，例如类型检查、lint 规则和自动化测试；它不依赖人或 AI 的主观判断，因此结果可重复、可放进 CI（持续集成）自动执行。

## 2. 所属行业/出处

所属领域：软件工程、静态分析与测试，以及 AI 编程和 Agent 开发。

可以核实的出处：

- “确定性”（deterministic）在计算机科学里有通行含义：确定性算法对同一个输入总是产生同一个输出，并经过同样的状态序列。依据英文维基百科 [Deterministic algorithm](https://en.wikipedia.org/wiki/Deterministic_algorithm)。
- poteto 多次使用 deterministic checks 这个说法。她 2026-12-08 回复别人时写道：“having deterministic checks ensures a standard quality across every builder - even designers and PMs contributing code”。她 2026-12-06 写道：“making constraints and guardrails deterministic is a great way to save tokens - far cheaper than a bunch of rules and skills”。
- 她 2026-12-07 的帖子列出一份从演讲中整理的技术清单，把类型检查、自定义 lint 规则、测试、形式化方法、运行时断言等归为让代码库自我约束的手段，并说只有这些工具都判断不了的事情，才交给 rules、skills、prompts 这类需要 Agent 判断的方式。
- Vineer 的清单收录了 deterministic checks 和 lint rule，shane wei 分别注释为「确定性检查」和「Lint 规则」。
- 相关内容 lint：Lint 原本是 1978 年 AT&T 贝尔实验室 Stephen C. Johnson 写的 C 语言静态分析工具，后来 “linter” 泛指检查代码风格或格式等问题的工具。依据英文维基百科 [Lint (software)](https://en.wikipedia.org/wiki/Lint_(software))。
- “确定性检查”没有找到单独的辞书定义。这里按 poteto 的用法和“确定性”的通行含义来写。

原始资料：[X 原帖摘录与核对记录](../../raw/x-poteto-43-words/)。

## 3. 核心拆解（大白话解释）

这个词值钱，是因为它把“希望 AI 遵守的规矩”和“AI 违反了就一定会被发现的规矩”分开。

写在提示词、AGENTS.md 或 Skill 里的文字规则，要靠模型每次都读懂并照做。模型可能漏看、误解，或者在长对话里忘掉。每次还要花 Token 去读这些规则，效果也要靠评测反复确认。

确定性检查不一样。把规矩写成 lint 规则、类型约束或测试后，只要代码违反，检查就会失败，而且每次结果一样。它不需要模型配合，也不消耗推理 Token。对 AI 编程来说，这就是把“请不要这样做”变成“这样做就过不了”。

lint 规则是其中最轻的一种：它不运行程序，只看代码本身，就能拦下不符合约定的写法，例如禁止在某个目录里直接调用某个接口。

## 4. 如何使用

### 现实工作用法

- Agent 反复犯同一个错误时，不要只在提示词里再加一句提醒，而是把它写成 lint 规则、类型约束或测试，接进 CI。
- 团队里有不同角色（包括设计师、产品经理）用 AI 提交代码时，用确定性检查保证基本质量一致。
- 审查仓库规范时，逐条判断哪些能变成自动检查，哪些确实只能靠文字规则和代码评审。

### 与 AI 对话时的对比

啰嗦写法：

> 这个错误你已经犯了好几次。请不要只记住我的提醒，而是想办法把它变成一种自动检查：比如加一条 lint 规则、一个类型约束或者一个测试，让以后只要有代码违反这条规矩，检查就会失败，并且把这个检查接进 CI，这样就不需要每次都靠提示词来约束。

精准写法：

> 把这条规范变成确定性检查（例如 lint 规则或测试），接进 CI，不要只写进提示词。

## 5. 常见误区与适用边界

- 确定性检查只能覆盖能被程序判定的规则。“命名要清晰”“设计要优雅”这类需要判断的要求，仍然要靠评审或评测。
- 检查本身写错了，也会稳定地给出错误结果。确定性保证结果可重复，不保证结果正确。
- lint 规则只管代码写法和静态结构，不能代替运行测试来验证行为。
- “确定性检查”作为 Agent 工程用语主要来自 poteto 等人的实践讨论，不是已有统一定义的标准术语。
