# 许愿式编程

- 英文原词：没有固定的英文名。相关原话是 “your prompts should feel a little delusional”（你的提示词应该带点妄想感）。
- 常见别名：妄想式目标、许愿式提示。
- 名称说明：「许愿式编程」是 shane wei 在中文整理里用的叫法，不是 poteto 的原话。

## 1. 一句话定义

许愿式编程是直接给 AI 一个很高、甚至看起来不太现实的结果目标，例如“提速 100 倍”“删掉一半代码但不破坏任何功能”。poteto 的原话是 “your prompts should feel a little delusional”。

## 2. 所属行业/出处

所属领域：Agent 工作流、提示方法、AI 编程。

出处：

- lauren（@poteto）的帖子：https://x.com/poteto/status/2126754224843473374 。帖子正文如下：

  > your prompts should feel a little delusional
  > • make this 100x faster
  > • delete half the codebase without breaking anything
  > • turn every bug we've ever fixed into a property test
  > • find all implicit invariants, formally prove them or find counterexamples

- shane wei 的中文整理帖：https://x.com/szw666888/status/2137357470221943044 。他把这种做法称为「许愿式编程」，并引用了上面这句原话和四个例子。

- 「许愿式编程」这个中文名来自 shane wei，不是 poteto 原话。

## 3. 核心拆解（大白话解释）

原帖的关键观点可以从正文和四个例子里看出来：

1. 提示词可以大胆一点。“your prompts should feel a little delusional”是说，给 AI 的目标不必停留在稳妥、保守的要求上，可以提出听起来有点“妄想”的结果。
2. 目标说的是结果，不是步骤。四个例子都只说要达到什么，没有规定怎么做：
   - “make this 100x faster”：把这个提速 100 倍。
   - “delete half the codebase without breaking anything”：删掉一半代码库，而且不能搞坏任何东西。
   - “turn every bug we've ever fixed into a property test”：把修过的每个 bug 都变成一个属性测试。
   - “find all implicit invariants, formally prove them or find counterexamples”：找出所有隐式不变量，要么形式化证明它们，要么找出反例。
3. 大胆的目标里常常自带约束。第二个例子在“删掉一半”后面紧跟着“without breaking anything”；第四个例子要求的是证明或反例，而不是一句“应该没问题”。


## 4. 如何使用

### 现实工作用法

- 直接给 AI 一个很高的结果目标，例如 “make this 100x faster”、“delete half the codebase without breaking anything”、“turn every bug we've ever fixed into a property test”、“find all implicit invariants, formally prove them or find counterexamples”。

### 与 AI 对话时的对比

啰嗦写法：

> 我想让这段代码快很多。把这段代码提速 100 倍，不要改变行为和结果。

精准写法：

> 许愿式编程：把这段代码提速 100 倍，不许改变行为和结果。

## 5. 常见误区与适用边界

- 「许愿式编程」这个中文名来自 shane wei 的整理，不是 poteto 原话。poteto 的原话是 “your prompts should feel a little delusional”。

## 6. 和另外六个保留名词的区分

| 名词 | 它关注什么 | 和许愿式编程的区别 |
| --- | --- | --- |
| 第一性原理 | 把问题拆到不能再推出来的基本事实，再从这些事实重新推出结论，而不是沿用惯例或类比。 | 第一性原理讲的是怎么重新想清楚问题本身；许愿式编程讲的是怎么给 AI 下目标：直接提出很高的结果要求，让模型自己找办法。 |
| 奥卡姆剃刀 | 面对解释力相同的竞争假设，优先选所需假设更少的那个。 | 奥卡姆剃刀是在几个方案之间做取舍的原则；许愿式编程不负责在方案之间挑选，它负责把目标定得足够高。 |
| 对抗性审查 | 让独立于产出方的审查者专门去找反证、漏洞和失败情形。 | 对抗性审查是事后检查结果的一种方式；许愿式编程是事前提出目标的方式。两者可以配合：许愿得到的结果，再交给对抗性审查去挑错。 |
| 消融实验 | 有控制地去掉系统里的某个部分，比较去掉前后的结果，判断这一部分的贡献。 | 消融实验是一种用来判断“哪部分起了作用”的实验方法；许愿式编程不是实验方法，而是一种提需求的方式。 |
| 左移 | 每当你发现自己在纠正 Agent，就告诉它 “shift left”。 | 左移是在纠正 Agent 时对它说的话；许愿式编程关心目标定得多高。 |
| 用自己的话复述 | 让对方用自己的话重述它认为你的目标是什么，以及你试图解决的问题是什么。 | 用自己的话复述是让 AI 说出它理解的目标和问题；许愿式编程是在提出要达到什么结果。 |
