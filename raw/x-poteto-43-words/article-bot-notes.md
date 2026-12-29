# 文章bot 研究记录摘要

来源：文章bot 会话 485197e7-df81-4254-8510-373aab63a739，2026-12-29 00:05 PST（08:05 UTC）左右回报给主管 zimondeng 的研究结果。这里只摘录与本次 24 个词条有关的结论，供核对。

## 读取情况

- 两篇长帖都拿到了全文，没有图片和视频。两位作者都没有续帖。
- A 只给了词。文章bot 的释义综合了 B 的注释、这些词的通用含义，以及 poteto 本人的相关帖子。提示词示例是文章bot 写的。

## 与本次收录有关的释义（文章bot 原文）

| 中文名 | 英文 | 一句话解释 |
| --- | --- | --- |
| 左移 / 检查前移 | shift left | 把发现问题的检查尽量提前到开发早期。B 译作「发现错误立刻把检查前移」，说的是修完之后的做法，比原意窄。 |
| 实证 | empirical | 用实际运行的结果证明结论，不能只口头说能用。 |
| 用自己的话复述 | restate in your own words | 动手前让 Agent 用自己的话复述目标，提前发现理解偏差。 |
| 隐式不变量 | implicit invariants | 代码依赖、却没有写出来的恒定条件，比如余额不能为负。 |
| 隐式状态机 | implicit state machines | 状态和转换散落在多个布尔值或标志位里，没有写成显式状态机。 |
| 确定性检查 | deterministic checks | 同样输入总得到同样判定的自动检查，比如类型检查、lint、测试，不靠模型主观判断。 |
| 形式化验证 | formal verification | 用数学或逻辑方法证明系统在给定模型和假设下满足某个性质。 |
| 基于属性的测试 | property based testing | 先写出输入输出必须满足的性质，再自动生成大量输入去检验。 |
| 模糊测试 | fuzzing | 往程序里灌大量随机或异常输入，找崩溃和没处理的错误。 |
| 代码库定期整理 | gardening | 按 B 的解释，是定期清理代码库，让 Agent 更好读、更省 Token。 |
| 集群并发处理 | swarm it | 同时开多个 Agent 或测试机器人，并行探索或大规模压测。 |
| 最大熵 | maximum entropy | poteto 用它要求 Agent 避开常见做法，给出彼此差别尽量大的方案。原词来自信息论。 |
| 许愿式编程 / 妄想式目标 | your prompts should feel a little delusional（没有固定英文名） | 直接给 Agent 很极端的结果目标，同时保留必要约束，让它自己找办法。 |
| 正在消失的插件 | disappearing plugin | poteto 对 pstack 的定位：它是临时补丁，模型学会这些工程习惯后会越缩越小，最后不再需要。 |
| 园丁 bot | samwise | B 举的定期清理代码库的自动化机器人例子。 |
| 输入缓冲 | input buffering | 玩家按早了一点时，先记下这次输入，条件满足后再执行。 |
| 无形新手引导 | invisible tutorial | 不弹窗、不写说明，靠关卡布局和操作反馈让玩家自己学会。 |
| 系统性交互 | systemic interactions | 多个系统按各自规则互相作用，产生没有逐条写死的玩法。 |
| AI 导演 | AI director | 根据玩家当下状态动态安排敌人、资源和事件节奏的系统，典型例子是《求生之路》。 |
| 保底机制 | pity timer | 连续多次没拿到稀有奖励后，提高概率或直接给。 |
| 变比率奖励 | variable ratio rewards | 每次行动只有一定概率得到奖励，平均频率固定，但哪一次会中不确定。 |
| 经济回收机制 | economy sink | 持续消耗玩家货币或资源的机制，防止游戏内通货膨胀。 |
| 优先判定开枪者 | favor the shooter | 联网射击游戏里，服务器按开枪者当时看到的画面判定是否命中，用来补偿网络延迟。 |
| 叙事内界面 | diegetic ui | 存在于游戏世界里、角色自己也看得到的界面，比如枪身上的弹药数。B 译作「沉浸式 UI」，范围更宽。 |
| 剪影可读性 | silhouette readability | 只看轮廓就能认出角色、物体和它们的状态。 |

## 文章bot 标注的「只是作者说法」

- A 说这是 poteto 用的「全部」词汇。poteto 本人 2026-12-12 的帖子里还有 coyote time，A 和 B 都没收。
- B 说「提示词应该带点妄想感」是 poteto 原话，poteto 2026-11-28 的帖子证实了这句话和前 4 个极端目标例子。B 后面 3 个例子和「只要你品味够好」这句没逐一核实。
- B 讲的 7 层工程清单、samwise，以及 gardening「让代码库对 Agent 更友好、更省 Token」，都没有进一步核实。

名词bot 复核补充：poteto 2026-12-07 的帖子（C5）列出了 7 层技术清单，第 7 层是 rules、skills、prompts；poteto 2026-12-05 的帖子（C3）介绍了 samwise，并称 gardening 的目标是让代码库 more deterministic, verifiable, and token efficient for agents。因此这三点已有 poteto 本人帖子可对照，详见 posts.md。
