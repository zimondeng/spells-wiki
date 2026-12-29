# X 原帖摘录：poteto 的 43 个词与「许愿式编程」

收录日期：2026-12-29（America/Los_Angeles）。以下为通过 X API 读取的帖子正文摘录，只保存与本次收录有关的原文片段，供词条核对出处。时间为 UTC。

## A. Vineer（@vineerpasam），2026-12-27T12:04:05Z

链接：https://x.com/vineerpasam/status/2137157569718468858

> i've collected all the words @poteto (Lauren Tan) uses with her ai agents
>
> shift left
> empirical
> restate in your own words
> implicit invariants
> implicit state machines
> lint rule
> deterministic checks
> formal verification
> property based testing
> fuzzing
> gardening
> swarm it
> maximum entropy
> effort max
> megacook
> make no mistakes
> favor the shooter
> bullet magnetism
> hit confirmation
> sound occlusion
> audio prioritization
> silhouette readability
> air strafing
> momentum preservation
> input buffering
> the 40 second rule
> visual weenies
> sightlines
> weight transfer
> drift forgiveness
> active ragdolls
> systemic interactions
> diegetic ui
> audio ducking
> loot gradient
> variable ratio rewards
> pity timer
> economy sink
> encumbrance
> rubber banding
> oneshot protection
> ai director
> invisible tutorial

说明：A 只列词，没有解释。A 自称收集了 poteto 用的「全部」词，但 poteto 2026-12-12 的帖子里还有 coyote time，A 没有收。

## B. shane wei（@szw666888），2026-12-28T01:18:25Z，引用 A

链接：https://x.com/szw666888/status/2137357470221943044

与本次收录有关的原文：

> shift left（发现错误立刻把检查前移）
> empirical（必须实证验证，不能嘴上说 it works）
> empirically prove / boot and verify（实证跑通并启动验证）
> restate in your own words（让 Agent 先用自己的话复述目标和问题）
> implicit invariants（隐式不变量）
> implicit state machines（隐式状态机）
> lint rule（Lint 规则）
> deterministic checks（确定性检查）
> formal verification（形式化验证）
> property based testing（基于属性的测试）
> fuzzing（模糊测试）
> gardening（定期整理代码库，让它对 Agent 更友好、更省 Token）
> swarm it（集群并发上）
> maximum entropy（最大熵）

> 2. “许愿式编程”：
>
> 她原话叫 your prompts should feel a little delusional（你的提示词应该带点妄想感），直接给模型甩极端目标：
>
> make this 100x faster（把这玩意提速 100 倍）
> delete half the codebase without breaking anything（删掉一半代码库，还不准搞坏任何功能）
> turn every bug we've ever fixed into a property test（把我们修过的每个 Bug 都变成属性测试）
> find all implicit invariants, formally prove them or find counterexamples（找出所有隐式不变量，要么形式化证明，要么找出反例）
>
> 只要你品味够好，甚至可以直接提结果要求，让模型自己想办法搞定：
>
> make it really fast（把它搞得非常快）
> this shit keeps breaking（这破玩意老是崩）
> needs to support 1,000 concurrent players（必须扛住 1000 个玩家并发）

> favor the shooter（优先判定开枪者）
> silhouette readability（剪影可读性）
> input buffering（输入缓冲）
> systemic interactions（系统性交互）
> diegetic ui（沉浸式 UI）
> variable ratio rewards（变比率奖励）
> pity timer（保底机制）
> economy sink（经济回收池）
> ai director（AI 导演系统）
> invisible tutorial（无形新手引导）

> 土豆姐在她的 7 层工程清单里讲得很明白，提示词和文字规则排在最底层。前面那些实证验证，还有类型、测试、形式化证明这些确定性约束，才是能把“许愿”兜住的真东西。

> - 干活前先让它 restate in your own words 对齐理解。能写成 lint、单测和形式化检查的，尽量别只写在 AGENTS.md 里靠文字约束。
> - 平时用 /correct 把反复踩的坑沉淀成仓库级的硬约束，再挂个像 samwise 这样的园丁 bot 定期清理代码库。
> - 她管 pstack 叫“正在消失的插件（disappearing plugin）”，终极目标是等模型自己学会这些工程习惯后，插件越变越小，最后彻底不需要了。

## C. poteto（Lauren Tan）本人的帖子

### C1. 2026-11-28T19:04:55Z — https://x.com/poteto/status/2126754224843473374

> your prompts should feel a little delusional
>
> • make this 100x faster
> • delete half the codebase without breaking anything
> • turn every bug we've ever fixed into a property test
> • find all implicit invariants, formally prove them or find counterexamples

核对结果：B 引用的这句话和前 4 个极端目标例子，与 poteto 原帖一致。B 后面 3 个例子（make it really fast 等）和「只要你品味够好」这句，本次没有在 poteto 的帖子里找到，未核实。

### C2. 2026-12-12T16:08:04Z — https://x.com/poteto/status/2131783153215766591

> • mass swarm 10,000 headless bots to grief the map until they clip through walls, dupe loot, or crash the server. save every crash as a replay seed and don't stop until all 10,000 pass
> • swarm it hard: have bots play 1,000 matches like the most disgusting rats imaginable. find every degenerate strategy and patch out the boring ones
> • effort max. find every implicit invariant in the loot and extraction loop (no dupes, no softlocks, no clipping out of bounds). prove them or hand me a counterexample. make no mistakes
> • turn every scuffed bug into a permanent property test so the next swarm can never reintroduce it
> • stop telling me "it works." i buy tokens for you to know what the problem is. boot the game, verify it empirically, and get everybody back to work before i get really mad
>
> some words to yell at the swarm:
>
> • favor the shooter
> • silhouette readability
> • input buffering
> • coyote time
> • systemic interactions
> • diegetic UI
> • variable ratio rewards
> • pity timer
> • economy sink
> • AI director
> • invisible tutorial

说明：这是游戏开发语境下的帖子，列出了游戏设计词，但没有解释。

### C3. 2026-12-05T19:51:50Z — https://x.com/poteto/status/2129302748898484386

> it's a good day to do some gardening of your code! introducing my new @bot samwise
>
> he'll set you up with a regular routine to make your codebase more deterministic, verifiable, and token efficient for agents, and uses pstack under the hood

同日回复 2026-12-05T19:59:19Z — https://x.com/poteto/status/2129304633516724588

> @Waffleophagus @bot lol thank u for noticing (also samwise is a gardener!!)

### C4. 2026-12-06T17:04:27Z — https://x.com/poteto/status/2129623012693725272

> @shreyas1009 @0x7FFE0000 i have said that pstack is a disappearing plugin
>
> it will shrink more and more until there are none left
>
> you can think of it as a temporary patch until the models naturally do these things on their on

### C5. 2026-12-07T21:08:43Z — https://x.com/poteto/status/2130046873268334977

> most of these techniques push agent judgment into determinism, leading to more predictable results, and much more token efficiency as your codebase governs itself.
>
> there is a tiny sliver of things that require agent judgment in the form of rules or skills. these need to be eval-ed ...
>
> 2. Static analysis (catches problems before anything runs)
> • Type checking, custom lint rules, formatters
> ...
> 3. Testing (checks behavior on examples)
> • Property-based testing, fuzzing
> ...
> 4. Formal methods (proves behavior on all inputs)
> • Model checking with TLA+
> • Proof assistants like Lean or Coq
> • SMT solvers like Z3, design by contract
>
> 5. Runtime (checks what actually happens in production)
> • Runtime verification, assertions, invariants
> ...
> 7. Agent judgment
> • Rules, skills, prompts, and code review, only for things no tool above can decide

说明：B 所说的「7 层工程清单」与这份列表的层数和内容相符：第 7 层是 rules、skills、prompts。

### C6. 2026-12-06T08:48:43Z — https://x.com/poteto/status/2129498256610832769

> @shivprakash i mention this in my talk, but making constraints and guardrails deterministic is a great way to save tokens - far cheaper than a bunch of rules and skills

### C7. 2026-12-08T00:44:24Z — https://x.com/poteto/status/2130101150418346219

> @giorgiopiatti your codebase is the shared memory for your team, you can prompt your agent in anyway you like and use whatever workflows or skills you want but having deterministic checks ensures a standard quality across every builder - even designers and PMs contributing code

### C8. 2026-12-20T15:59:56Z — https://x.com/poteto/status/2134680206749352047

> whenever you find yourself correcting your agent, tell it to "shift left"

### C9. 2026-12-16T00:10:10Z — https://x.com/poteto/status/2132991639727849748

> it's one of my favorite ways to use agents too. ask them to swarm on a few prototypes and variations for whatever you're making: architecture, character designs, UI layouts, etc
>
> if you want maximum entropy you can try
>
> "list the 10 most common ways people design [X] and ignore all of them. Build 5 rough throwaway prototypes as far from those defaults and from each other as possible, behind one switcher, so I can mine the weird ones and refine what works."

### C10. 2026-12-15T07:44:07Z — https://x.com/poteto/status/2132743491524726917

> @alexmichael swarm it

## 未在 poteto 帖子中直接找到的词

- restate in your own words：用 `from:poteto "own words"` 搜索没有结果。B 的注释是目前的依据。
- implicit state machines：用 `from:poteto "implicit state"` 搜索没有结果。
