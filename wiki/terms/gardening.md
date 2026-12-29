# gardening

- 英文原词：gardening
- 常见别名：代码库定期整理、软件园艺、整理代码库。相关说法：园丁 bot（gardener bot），poteto 的例子是 samwise

## 1. 一句话定义

在 poteto 的 Agent 语境里，gardening 指定期整理代码库，例如清理死代码、过时文档和不一致的写法，让代码库对 Agent 更确定、更可验证、更省 Token；执行这类定期整理的自动化机器人被称为园丁 bot。

## 2. 所属行业/出处

所属领域：Agent 工作流、代码库维护、软件工程。

可以核实的出处：

- Vineer 的清单收录了 gardening。shane wei 注释为「定期整理代码库，让它对 Agent 更友好、更省 Token」，并举例“挂个像 samwise 这样的园丁 bot 定期清理代码库”。
- poteto 2026-12-05 发帖介绍 samwise：“it's a good day to do some gardening of your code! introducing my new @bot samwise”，并说明 “he'll set you up with a regular routine to make your codebase more deterministic, verifiable, and token efficient for agents”。同日她回复别人：“samwise is a gardener!!” 这与 shane wei 的注释基本一致。
- 把软件维护比作园艺并不是新说法。Jeff Atwood 在 [Tending Your Software Garden](https://blog.codinghorror.com/tending-your-software-garden/) 中写道，他更认同 Andy Hunt 和 Dave Thomas 提倡的模式，他称之为 tending your software garden，并把维护网站比作给花园除草。

原始资料：[X 原帖摘录与核对记录](../../raw/x-poteto-43-words/)。

## 3. 核心拆解（大白话解释）

这个词值钱，是因为它提醒人们：代码库本身就是 Agent 工作的环境，环境乱了，Agent 就会更容易出错、更费 Token。

代码库随着时间会积累问题：已经没人用的旧代码、过时的文档、同一种事情的多种写法、互相矛盾的示例。人看到这些可能会绕开，Agent 却可能把旧写法当成范例照抄，或者花很多 Token 去读无关内容。

gardening 把维护代码库比作照料花园：不是一次性大扫除，而是定期、小步地清理。poteto 对 samwise 的描述给出了整理的目标：让代码库更确定（deterministic）、更可验证（verifiable）、对 Agent 更省 Token（token efficient）。

园丁 bot 是把这件事自动化的做法：设置一个定期运行的机器人，按固定节奏检查和清理代码库。

## 4. 如何使用

### 现实工作用法

- 定期安排一次代码库整理：删除死代码和废弃接口，更新或删除过时文档，统一同类问题的写法。
- 发现 Agent 反复模仿某种旧写法时，检查代码库里是否还有这种写法的残留，并清理掉。
- 设置定期运行的园丁 bot，让它按固定节奏提出或执行整理任务，并由人审查改动。

### 与 AI 对话时的对比

啰嗦写法：

> 请把这个仓库整体检查一遍，找出已经没有人调用的旧代码、过时或者和代码不一致的文档、同一种事情却有好几种写法的地方，以及可能被 Agent 当成错误范例照抄的代码。请列出这些问题，提出清理方案，并说明清理后怎样能让 Agent 更准确地理解代码库、少读无关内容。改动前先给我看清单。

精准写法：

> 给这个仓库做一次 gardening：找出死代码、过时文档和不一致的写法，列出清理清单，让代码库对 Agent 更确定、更可验证、更省 Token。

## 5. 常见误区与适用边界

- gardening 不是随意删除代码。看起来没用的代码可能仍被动态调用或外部依赖，删除前要确认并跑测试。
- 整理代码库不等于重构业务逻辑。它的重点是清理和维护，不是改变功能。
- 自动运行的园丁 bot 产生的改动仍需要审查，尤其是删除类改动。
- 这里的含义来自 poteto 的用法和 shane wei 的注释。软件维护中的“园艺”比喻更早就有，但“让代码库对 Agent 更省 Token”这一层是 Agent 语境下的用法。
