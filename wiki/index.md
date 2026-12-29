# 名词目录

名词bot 收录的名词。先看这里，再进入词条。

## 词条

| slug | 中文名 | 英文原词 | 所属领域 | 一句话定义 | 链接 |
| --- | --- | --- | --- | --- | --- |
| first-principles | 第一性原理 | first principles | 哲学、逻辑学、数学，以及物理学、工程和商业决策 | 第一性原理是不能再由同一体系里其他命题推出来的基本前提；用第一性原理思考，就是先把问题拆到这些基本事实，再从它们重新推出结论，而不是沿用惯例、类比或现成方案。 | [第一性原理](terms/first-principles.md) |
| occams-razor | 奥卡姆剃刀 | Occam's razor | 哲学、科学方法，以及建模、工程和产品取舍 | 奥卡姆剃刀是一条解题原则：面对解释力相同的竞争假设，优先选择所需假设更少的那个；它不是用来在预测不同的理论之间裁决谁为真。 | [奥卡姆剃刀](terms/occams-razor.md) |
| adversarial-review | 对抗性审查 | adversarial review | 软件评审、决策复核，以及 AI 智能体工作流 | 对抗性审查是让独立于产出方的审查者专门去寻找反证、漏洞和失败情形，而不是复述、润色或附和原来的结论。 | [对抗性审查](terms/adversarial-review.md) |
| ablation-study | 消融实验 | ablation study | 神经科学实验方法，以及机器学习与人工智能系统分析 | 消融实验是有控制地去掉系统中的某个组成部分，再比较去掉前后的结果，用来判断这一部分对整体表现的贡献。 | [消融实验](terms/ablation-study.md) |


## 第二批：来自 X 文章的 24 个名词（2026-12-29）

来源：Vineer 列出的 poteto 常用词清单，以及 shane wei 的中文注释。按领域分组：软件工程 8 个、Agent 工作流 6 个、游戏设计 10 个。软件工程一组涵盖 AI 编程与 Agent 开发中用到的工程和验证方法，统一标为“软件工程”。

### 软件工程

| slug | 中文名 | 英文原词 | 所属领域 | 一句话定义 | 链接 |
| --- | --- | --- | --- | --- | --- |
| implicit-invariant | 隐式不变量 | implicit invariant | 软件工程 | 隐式不变量是代码实际依赖、却没有在代码或文档里明确写出来的恒定条件，例如“账户余额不能为负”“同一件物品不能被复制两份”；它在正常流程里一直成立，但因为没写出来，改代码的人或 AI 很容易在不知情的情况下破坏它。 | [隐式不变量](terms/implicit-invariant.md) |
| deterministic-check | 确定性检查 | deterministic check | 软件工程 | 确定性检查是对同样的代码或输入总是给出同样判定结果的自动检查，例如类型检查、lint 规则和自动化测试；它不依赖人或 AI 的主观判断，因此结果可重复、可放进 CI（持续集成）自动执行。 | [确定性检查](terms/deterministic-check.md) |
| shift-left | 左移 | shift left | 软件工程 | 左移是把发现问题的检查（测试、静态分析、评审等）尽量提前到开发流程更早的阶段，而不是等到开发后期或上线后才发现；在 AI 编程里，它还指每当发现 Agent 犯了某个错误，就要求它把对应的检查前移，让同类错误更早被拦住。 | [左移](terms/shift-left.md) |
| implicit-state-machine | 隐式状态机 | implicit state machine | 软件工程 | 隐式状态机是指一段逻辑其实在不同状态之间切换，但状态和状态转换没有被明确建模，而是散落在多个布尔值、可空字段或标志位里；这些标志位的组合里往往存在本不该出现的非法状态。 | [隐式状态机](terms/implicit-state-machine.md) |
| property-based-testing | 基于属性的测试 | property-based testing | 软件工程 | 基于属性的测试是先写出程序在各种输入下都必须满足的性质（属性），再由测试框架自动生成大量输入去检验这些性质；一旦找到违反性质的输入，框架通常还会把它化简成更小的失败用例。 | [基于属性的测试](terms/property-based-testing.md) |
| formal-verification | 形式化验证 | formal verification | 软件工程 | 形式化验证是用数学和逻辑的方法，证明或推翻一个系统相对于某份形式化规格或性质的正确性；如果性质不成立，验证工具往往能给出一个具体的反例。 | [形式化验证](terms/formal-verification.md) |
| fuzzing | 模糊测试 | fuzzing | 软件工程 | 模糊测试是一种自动化软件测试技术：向程序输入无效、异常或随机的数据，并监视程序是否出现崩溃、断言失败或内存泄漏等异常，从而发现人工测试难以覆盖的边界问题。 | [模糊测试](terms/fuzzing.md) |
| empirical-proof | 实证 | empirical | 软件工程 | 实证是用实际运行、观察或实验得到的结果来证明一个结论，而不是只凭推理或口头说“能用”；在 AI 编程里，它要求 Agent 真正把程序启动起来、跑一遍相关流程，并拿出运行结果作为证据。 | [实证](terms/empirical-proof.md) |

### Agent 工作流

| slug | 中文名 | 英文原词 | 所属领域 | 一句话定义 | 链接 |
| --- | --- | --- | --- | --- | --- |
| in-your-own-words | 用自己的话复述 | in your own words | Agent 工作流 | 用自己的话复述是在动手之前，让对方（在 AI 编程里是 Agent）不用照抄原文，而是用自己的语言重新说出对目标、需求和约束的理解，以便尽早发现理解偏差。 | [用自己的话复述](terms/in-your-own-words.md) |
| wish-driven-programming | 许愿式编程 | your prompts should feel a little delusional | Agent 工作流 | 许愿式编程是直接给 AI 一个很高、甚至看起来不现实的结果目标，例如“提速 100 倍”“删掉一半代码但不破坏任何功能”，让模型自己寻找实现办法，而不是由人逐步规定做法；前提是必须有测试、类型、形式化验证等验证手段兜底，否则“许愿”得到的结果无法确认是否真的成立。 | [许愿式编程](terms/wish-driven-programming.md) |
| swarm-it | swarm it | swarm it | Agent 工作流 | swarm it 是一条给 AI 的简短指令，意思是同时派出多个 Agent 或自动化机器人，并行地探索方案、执行任务或大规模测试，而不是让一个 Agent 按顺序逐个处理。 | [swarm it](terms/swarm-it.md) |
| max-entropy | 最大熵 | maximum entropy | Agent 工作流 | 在 poteto 的用法里，最大熵是让 AI 先列出某个东西最常见的若干种做法并全部忽略，再做出多个既远离这些常见做法、彼此之间也尽量不同的粗略原型，以便从中发现不寻常但可行的方向；此为 poteto 的特定用法，未找到通行定义。 | [最大熵](terms/max-entropy.md) |
| gardening | gardening | gardening | Agent 工作流 | 在 poteto 的 Agent 语境里，gardening 指定期整理代码库，例如清理死代码、过时文档和不一致的写法，让代码库对 Agent 更确定、更可验证、更省 Token；执行这类定期整理的自动化机器人被称为园丁 bot。 | [gardening](terms/gardening.md) |
| disappearing-plugin | disappearing plugin | disappearing plugin | Agent 工作流 | disappearing plugin 是 poteto 对她开源的 Agent 插件 pstack 的定位：它是一个临时补丁，用来补上模型目前还不会自然做到的工程习惯；随着模型学会这些习惯，插件应当越缩越小，直到不再需要。 | [disappearing plugin](terms/disappearing-plugin.md) |

### 游戏设计

| slug | 中文名 | 英文原词 | 所属领域 | 一句话定义 | 链接 |
| --- | --- | --- | --- | --- | --- |
| input-buffering | 输入缓冲 | input buffering | 游戏设计 | 输入缓冲是一种操作手感机制：玩家在某个动作还不能执行时提前按下了按键，游戏先把这次输入记下来，等到条件满足时立刻执行，从而减少因为按早了一点而导致操作无效的情况。 | [输入缓冲](terms/input-buffering.md) |
| invisible-tutorial | 无形新手引导 | invisible tutorial | 游戏设计 | 无形新手引导是把教学无缝融入游戏过程的设计方法：不依赖弹窗和文字说明，而是通过关卡布局、视觉暗示和操作反馈，让玩家在游玩中自然学会操作和规则，同时不打断游戏节奏。 | [无形新手引导](terms/invisible-tutorial.md) |
| systemic-interactions | 系统性交互 | systemic interactions | 游戏设计 | 系统性交互是指游戏中多个系统按照各自的规则相互作用，从而产生设计者没有逐条预先写死的玩法和结果，例如火能点燃草地、水能灭火、冰能冻住水面。 | [系统性交互](terms/systemic-interactions.md) |
| ai-director | AI 导演 | AI director | 游戏设计 | AI 导演是一种根据玩家当前状态动态安排敌人、资源和事件节奏的游戏系统，目标是维持合适的紧张感和难度，并让每次游玩的体验有所不同；典型例子是 Valve 的《求生之路》（Left 4 Dead）。 | [AI 导演](terms/ai-director.md) |
| pity-system | 保底机制 | pity system | 游戏设计 | 保底机制是一种随机奖励的兜底规则：玩家连续多次没有获得稀有奖励后，系统会逐步提高获得概率（软保底），或者在达到固定次数时直接给予（硬保底），从而限制玩家最坏情况下的投入。 | [保底机制](terms/pity-system.md) |
| variable-ratio-reinforcement | 变比率奖励 | variable ratio reinforcement | 游戏设计 | 变比率奖励是行为心理学中的一种强化安排：某种行为在发生了不确定次数之后才得到奖励，平均次数相对固定，但具体哪一次会得到奖励无法预测；这种安排通常会让行为以较高且持久的频率重复出现。 | [变比率奖励](terms/variable-ratio-reinforcement.md) |
| economy-sink | 经济回收机制 | economy sink | 游戏设计 | 经济回收机制是持续消耗或移除玩家货币、资源的游戏机制，例如修理费、强化费用、交易税，用来抵消不断产出的货币，防止游戏内通货膨胀。 | [经济回收机制](terms/economy-sink.md) |
| favor-the-shooter | 优先判定开枪者 | favor the shooter | 游戏设计 | 优先判定开枪者是联网射击游戏中的一种命中判定原则：由于网络延迟，开枪者和被击中者看到的画面并不一致，服务器在判定是否命中时倾向于按开枪者当时看到的画面来判断，通常通过把其他玩家的位置回溯到开枪者发出射击时的状态来实现。 | [优先判定开枪者](terms/favor-the-shooter.md) |
| diegetic-ui | 叙事内界面 | diegetic UI | 游戏设计 | 叙事内界面是存在于游戏世界之中、游戏角色自己也能看到或感知到的界面，例如角色手腕上的全息显示、枪身上显示的弹药数；它与只给玩家看、角色并不知道的屏幕角落血条、菜单等叙事外界面相对。 | [叙事内界面](terms/diegetic-ui.md) |
| silhouette-readability | 剪影可读性 | silhouette readability | 游戏设计 | 剪影可读性是指角色、敌人或物体在只剩轮廓、看不到颜色和细节时，仍然能被认出是谁、是什么、处于什么状态的程度；剪影越清晰、特征越鲜明，玩家在远处、小尺寸或混乱场景中就越容易辨认。 | [剪影可读性](terms/silhouette-readability.md) |

## 其他

- [操作记录](log.md)
