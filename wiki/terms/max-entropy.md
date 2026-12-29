# 最大熵

- 英文原词：maximum entropy；清单中写作 maximum entropy
- 常见别名：最大化熵、最大熵原则（principle of maximum entropy，信息论和统计学中的概念，与这里的用法不同）

## 1. 一句话定义

在 poteto 的用法里，最大熵是让 AI 先列出某个东西最常见的若干种做法并全部忽略，再做出多个既远离这些常见做法、彼此之间也尽量不同的粗略原型，以便从中发现不寻常但可行的方向；此为 poteto 的特定用法，未找到通行定义。

## 2. 所属行业/出处

所属领域：Agent 工作流、创意探索、AI 辅助设计与编程。

可以核实的出处：

- Vineer 的清单收录了 maximum entropy，shane wei 只注释为「最大熵」，没有进一步解释。
- poteto 2026-12-16 的帖子 “embrace the slop” 给出了她的用法。她先用速写绘画作比：画家有时在画布上随意落笔，“in order to create entropy and find some interesting shapes that emerge from that chaos”，再把这些形状发展成作品。然后她写道：“if you want maximum entropy you can try”，并给出提示词：“list the 10 most common ways people design [X] and ignore all of them. Build 5 rough throwaway prototypes as far from those defaults and from each other as possible, behind one switcher, so I can mine the weird ones and refine what works.”
- “最大熵”在信息论和统计学里有通行含义：最大熵原理是在满足给定约束的所有概率分布中，选择熵最大的那个。依据英文维基百科 [Principle of maximum entropy](https://en.wikipedia.org/wiki/Principle_of_maximum_entropy)。poteto 的用法借用了“熵”代表多样、混乱的意味，但不是这个统计学概念。

原始资料：[X 原帖摘录与核对记录](../../raw/x-poteto-43-words/)。

## 3. 核心拆解（大白话解释）

这个词值钱，是因为它针对 AI 生成内容容易“千篇一律”的问题。

让 AI 设计一个首页、一个架构或一个角色，它往往会给出最常见、最安全的方案。多要几个版本，结果也可能大同小异。如果你想找新方向，这种输出帮助不大。

poteto 的做法分两步。第一步，让 AI 明确说出最常见的做法，然后要求它避开这些做法。第二步，让它做多个粗糙的、可以丢弃的原型，并且要求这些原型彼此之间也尽量不同。最后把这些原型放在一个可以切换查看的界面里，由人从中挑出有意思的部分，再细化。

这里的“熵”指的是多样性和差异程度，不是要求随机乱做。目标是扩大候选方案的范围，而不是直接得到最终答案。

## 4. 如何使用

### 现实工作用法

- 设计探索阶段，需要跳出常见方案时，用最大熵的方式让 AI 生成多个差异很大的原型。
- 架构选型时，让 AI 列出常见架构并避开它们，提出几种非常规但可行的替代方案，再逐个评估。
- 生成结果后，由人筛选和组合，而不是直接采用某一个原型。

### 与 AI 对话时的对比

啰嗦写法：

> 请不要给我最常见、最稳妥的设计方案。先列出大家通常会怎么设计这个页面的十种方式，然后全部不要用。接着做五个粗糙的、可以随时丢掉的原型，让它们尽量远离这些常见做法，而且五个原型之间也要尽量不一样。把它们放在一个可以切换查看的页面里，我来挑出有意思的部分再细化。

精准写法：

> maximum entropy：列出这个页面最常见的 10 种设计并全部避开，做 5 个彼此差异尽量大的粗略原型，放在一个切换器里供我挑选。

## 5. 常见误区与适用边界

- 此为 poteto 的特定用法，未找到通行定义。对外使用时，最好附上具体要求，避免对方按统计学里的最大熵原理理解。
- 差异大不等于质量好。最大熵适合探索阶段，产出的是粗略原型，后续仍需要筛选、细化和验证。
- 不是所有任务都需要多样性。需求明确、已有成熟方案的任务，直接采用常规做法更高效。
- 避开常见做法可能导致方案不实用。要保留必要的约束，例如可用性、性能和业务要求。
