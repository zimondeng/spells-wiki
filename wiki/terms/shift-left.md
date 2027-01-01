# 左移

- 英文原词：shift left
- 常见别名：左移测试、检查前移、测试左移
- 名称说明：「左移」是 shift left 的中文译名。poteto 这条原帖用的是英文 “shift left”。

## 1. 一句话定义

在 AI 编程里，左移是：每当你发现自己在纠正 Agent，就告诉它 “shift left”。poteto 的原帖只写了这一句，没有解释 “shift left” 具体要 Agent 做什么。她后来转发的 Addy Osmani 帖子把这句话解释为：把能发现这类错误的检查，尽量提前到错误最早可能被发现的环节；先修好这次的错误，再补上让错误漏过去的检查。她自己项目帖里的 “Shift Left” 对照图，也是把事后在评审或生产环境才发现的问题，换成合并前自动拦住的检查。

## 2. 所属行业/出处

所属领域：软件测试与软件工程，以及 AI 编程和 Agent 开发。

出处：

- lauren（@poteto）的帖子：https://x.com/poteto/status/2134680206749352047 ，发布时间 2026-12-20 23:59（北京时间）。这是一条主帖，不是回复，也不是引用。帖子正文如下：

  > whenever you find yourself correcting your agent, tell it to "shift left"

- 中文：每当你发现自己在纠正 Agent，就告诉它 “shift left”。

- poteto 在北京时间 2026-12-27 14:38 转发了 Addy Osmani 的帖子，转发时没有加自己的话：https://x.com/poteto/status/2137075746812371165 。被转发的原文由 Addy Osmani 撰写：https://x.com/addyosmani/status/2137071457217786299 。其中给出的提示词是 “Fix this and shift left. What could have caught this before I did? Add that, and show me that it fails without your fix.”
- poteto 在北京时间 2026-12-29 11:17 的项目帖附有一张标题为 “Shift Left” 的对照图，副标题是 “Catch entire classes of bugs before code ever merges.”：https://x.com/poteto/status/2137749795133354178 。这张图对照的是事后发现的问题和合并前自动拦住的检查，不是对 Agent 的指令。

需要注明的地方：

- 这条原帖已经写在现有词条里，并附有同一句原文。本次按帖子 ID 重新读取，作者是 lauren（@poteto），正文与上面一致。
- 原帖没有解释 “shift left” 的含义，也没有举例说明要把检查放到哪里。
- 现有词条还写了传统软件工程里的左移测试：把测试提前到生命周期更早的阶段。那一处依据的是英文维基百科 [Shift-left testing](https://en.wikipedia.org/wiki/Shift-left_testing)，不是这条原帖。
- 现有词条还写了 shane wei 的注释「发现错误立刻把检查前移」。这是 shane wei 的说法，不是这条原帖的原文。
- 后来核对了 poteto 2026-12-27 的转发。她转发时没有加自己的话，被转发的解释和提示词是 Addy Osmani 写的。

## 3. 核心拆解（大白话解释）

从原文能直接看出的内容：

1. 使用时机是 “whenever you find yourself correcting your agent”：每当你发现自己在纠正 Agent。
2. 这时要做的是 “tell it to "shift left"”：告诉这个 Agent “shift left”。
3. 原帖到此为止。它没有说 “shift left” 之后 Agent 应该改什么、把什么提前。

下面是对这句话的理解，不是原帖写明的内容：

- 在软件工程里，shift left 通常指把检查往开发流程更早的阶段挪。现有词条采用的就是这个理解：你在纠正 Agent，说明现有检查没有拦住这个错误；对它说 “shift left”，是要求它别只改这一次，而是把能发现这类错误的检查放到更早的环节。
- 这个理解来自左移测试的通行含义，以及 shane wei 的注释，不能当成这条原帖已经写明的步骤。

## 4. 如何使用

### 现实工作用法

- 当你发现自己在纠正 Agent 的错误时，可以对它说 “shift left”。这是 poteto 原帖的原话。
- 如果要让 Agent 知道具体做什么，用这句：Fix this and shift left. What could have caught this before I did? Add that, and show me that it fails without your fix.
- 这句提示词来自 Addy Osmani 的帖子。poteto 转发了那条帖子，但没有加上自己的话。不要把这句写成 poteto 原帖的原文。

### 与 AI 对话时的对比

啰嗦写法：

> 这个错误我刚才已经帮你指出来了。请不要只改这一处，想想能不能让发现这类错误的检查更早生效，这样下次出现同样的问题时，不用等我再来纠正。

精准写法：

> Fix this and shift left. What could have caught this before I did? Add that, and show me that it fails without your fix.

这句提示词来自 Addy Osmani 的帖子，不是 poteto 原帖的原文。poteto 原帖的原话是 “shift left”。

## 5. 常见误区与适用边界

- 不要把现有词条里“把检查前移到类型、lint、单元测试或提交前检查”说成这条原帖的原文。原帖没有写这些。
- 原帖说的时机是你发现自己在纠正 Agent，不是泛指开发流程里的每一次测试安排。
- 传统的左移测试泛指把测试提前，不限于出错之后。Agent 语境下的这句原话，把使用时机限定在纠正 Agent 的时候。
- 左移不是取消后期测试。这一点是现有词条对传统左移的说明，原帖没有讨论。

## 6. 和当前保留名词的区分

| 名词 | 它关注什么 | 和左移的区别 |
| --- | --- | --- |
| 第一性原理 | 把问题拆到不能再推出来的基本事实，再从这些事实重新推出结论。 | 第一性原理是重新推理问题的方法；左移在这条原帖里，是纠正 Agent 时对它说的一句话。 |
| 奥卡姆剃刀 | 面对解释力相同的竞争假设，优先选所需假设更少的那个。 | 奥卡姆剃刀是在几个解释之间做取舍的原则；左移不负责挑选解释。 |
| 对抗性审查 | 让独立于产出方的审查者专门去找反证、漏洞和失败情形。 | 对抗性审查是由另一方来挑错；左移是你已经在纠正 Agent 时，再对它说 “shift left”。 |
| 消融实验 | 有控制地去掉系统里的某个部分，比较去掉前后的结果，判断这一部分的贡献。 | 消融实验靠对照实验结果来判断；左移不是实验方法。 |
| 用自己的话复述 | 让对方用自己的话重述它认为你的目标是什么，以及你试图解决的问题是什么。 | 用自己的话复述问的是对方理解的目标和问题；左移是在纠正 Agent 时对它说的话。 |
| 许愿式编程 | 直接给 AI 一个很高的结果目标，让模型自己找实现办法，并要求有验证兜底。 | 许愿式编程是在开始时提出结果目标；左移发生在你发现自己在纠正 Agent 的时候。 |
| 确信度追问 | 在 AI 给出建议或决定之后，追问它对自己的建议有多确定。 | 确信度追问问的是把握有多大；左移不是在追问确信度。 |
