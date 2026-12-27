# 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

**只测最后一轮会漏掉什么**

- 论文 Paper: [arXiv 2612.41291](https://arxiv.org/abs/2612.41291)
- 单位 Affiliation: 香港中文大学等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-27
- 视频 Videos: [YouTube 中文](https://youtu.be/QVTqUk515CI) · [YouTube English](https://youtu.be/n6um58mMqCE) · [B站](https://www.bilibili.com/video/BV1MZ2jzhEDs)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇香港中文大学牵头，联合耶鲁大学、南京大学等多家机构的论文，名字叫 3DGameAgentBench。

它研究一个很实际的问题，用编程 Agent 多轮对话做 3D 游戏，用户中途加需求、改需求、撤需求，Agent 跟不跟得上，又该怎么测。

### 问题

现在的编程 Agent，已经能把一段自然语言描述变成能玩的 3D 游戏。但真实的开发不是一句话的事，用户会在很多轮对话里不断加新要求，也会修改甚至撤回以前的要求。

这给评测出了一道难题。只测最新这一轮的请求，可能漏掉一个早就坏掉的功能。把以前所有的测试都重跑一遍，又会惩罚用户明明要求过的改动。

论文开头举了一个攀岩游戏的例子。一个 Agent 按用户的要求，删掉了按 C 键节省体力的加成，这是正确的删除。另一个 Agent 加了路线选择，却把用户要求保留的攀爬说明弄丢了。表面上都是功能没了，性质完全不同。

### 以前的方法

以前的游戏 benchmark，比如 GameDevBench 和 GameCraft-Bench，需求是固定不变的。GameXpert-Bench 里的 GameOpt 虽然有多轮请求，但只给最终的版本打分。

通用编程方向也有研究需求变化的 benchmark，比如 EvoCode-Bench 和 FeatureLoop，但它们靠的是确定性的单元测试。而一个 3D 网页游戏对不对，要同时看真实的键盘鼠标输入、运行时的状态，和画出来的画面。

### 核心想法

这篇的核心想法是，让需求的历史来决定测什么。每保存一个版本，该测哪些行为，每个测试应该期待什么结果，都由到这一轮为止的对话记录决定。

作者把每条需求看成有生命周期的版本。一条规则从某一轮开始生效，如果用户在后面某一轮修改或撤回它，它就在那之前失效。只要一条规则一直有效到交付，就能拿它刚引入时的版本和最终交付的版本，在同一条规则下做比较。

删除也要测。比如有个游戏，用户在第 4 轮撤掉了航线预测的显示，后面七轮请求都没有再重复这条要求，作者就一路检查到第 11 轮，确认它一直没有再出现。

### 方法

先看规模。一共 65 个在浏览器里运行的 3D 游戏，529 条用户请求，每个游戏 5 到 11 轮，中位数是 9 轮。工作区一开始只有 Three.js，没有游戏，每个版本都必须能在 Chromium 里离线打开。

后面的请求、打分表和判定结果，Agent 一概看不到。测试分公开和隐藏两类，公开的对应请求里写明的要求，隐藏的对应交付时的隐含要求。

最终用来打分的一共 1071 个测试，其中 580 个针对最后一轮，491 个针对早先提出、但到交付时仍然有效的规则。

每个测试都写明起始状态、输入、预期效果、容差，和可以接受的证据。比如探险游戏里，把角色放在一扇需要五份食物的门前，只给三份，按 E 应该被拒绝，门保持关闭，再按 W，角色应该走不过去。

测试由一段审核过的脚本开一局新游戏，然后用真实的浏览器输入去触发行为。事先准备好的状态，本身不算成功。

预期结果也会随需求变化。还是那个攀岩游戏，按 C 原本应该让体力消耗减半，第 11 轮用户删掉了这个加成。作者在 27 个版本上比较了三种测法，一直沿用第 3 轮的旧数值，会把 18 个版本判成失败，一直按减半规则测，会判 3 个失败，按每一轮当时有效的规则测，一个都没有。

判定交给模型来做。同一份证据，评审模型调用两次，结论相反时可以再调一次，必须严格多数才算数，否则记为无法判定。主评分用 Step-5 的判定，并和 GPT-6.1-Terra 的独立判定交叉核对，分歧经过复核。

打分用的是 1PL-IRT，一种常用的统计模型，从一堆通过和失败的判定里拟合出每个测试的通过概率。主指标叫 Module Score，把一个功能模块里各个测试的通过概率相乘，再对所有模块取平均。

### 实验和效果

实验评了 25 种模型加 harness 的组合，harness 就是包在模型外面的编程工具，比如 Codex、Claude Code。它们来自 12 家模型厂商、12 种 harness，每种组合把 65 个游戏都做一遍，一共 1625 次交付。

第一个问题，加上早先需求的测试，排名会不会变。会。总榜第一是 GPT-6.3-Astra，Module Score 68.27，第二是 GPT-6.2-Astra，67.75。但如果只看最后一轮的测试，这两个的顺序是反过来的。

GPT-6.3-Astra 在最后一轮测试上落后 1.85 分，在早先需求的测试上领先 2.66 分。不过作者也说，0.52 分的总领先取决于选了哪些游戏，重抽样的 95% 区间从负 4.62 到正 5.46，谈不上稳定领先。

还有一个数很扎眼。一个游戏里只要观察到一个失败就算零分的 Game Pass，最好的组合也只有 15.20%，25 个组合平均只有 4.75%。

第二个问题，只测最后一轮会漏掉什么。有 1525 次交付同时有两类测试，其中 53 次通过了最后一轮的全部测试。但这 53 次里，有 25 次至少挂了一个早先的测试。

范围再放大，在最后一轮没有出现失败的 290 个版本里，早先的测试标出了 126 个有问题，涉及 34 个游戏、24 个组合。问题最集中的是核心玩法。

举两个例子。一个游戏要求开始界面后面的 3D 场景完全静止，25 个版本里有 23 个通过了最后一轮的界面可读性测试，但其中 13 个，在玩家按回车之前，后面的场景其实一直在动。

博物馆盗窃游戏里，用户撤掉了一个旧目标，25 个组合里有 6 个把屏幕上的文字提示删了，却把那颗宝石留在了 3D 展厅里。

第三个问题，失败是什么时候出现的。作者回放了 20 对失败的模型和测试，18 对从头到尾一直失败，1 对一直通过，1 对无法判定，没有一对被确认是回归，也就是先做对、后来又改坏。

修改需求这件事，Agent 反而做得不错。19 个游戏里的规则修改，一共 76 条轨迹，72 条在修改生效那一轮就满足了新规则，而且这 72 条在之后每一次检查里都保持住了。

作者还用九个组合，跟踪了中间每一个版本。刚引入时通过的 1000 条记录里，七轮之后还有 834 条通过，但从头到尾每一轮都通过的只有 662 条。

这也说明，只抽查中间某一版不够。两头都通过、但中间某个版本失败过的记录有 196 条，只看中点那一版，只能抓到其中 84 条。

第四个问题，排名和真人玩家的感受一致吗。27 位玩家做了 2301 次盲测对比，在 11 个组合上，总榜和玩家 Elo 分的 Spearman 相关系数是 0.891。

有意思的是，只看最后一轮测试的排名，和玩家的相关反而更高，是 0.927，早先需求的测试只有 0.845。在两种排名有分歧的 47 票里，玩家以 30 比 17 更站最后一轮的排名。

### 和以前方法的对比

放到同类工作里看。GameXpert 的 GameOpt 只评最终产品，EvoCode-Bench 的主协议一失败就停下，FeatureLoop 的需求只增不减。这篇明确跟踪需求的修改和撤回，失败之后也继续往下走，所以能区分做到过又丢了，和从来没做到。

我的判断是，这篇最有价值的不是谁排第一，而是一个提醒，只看最后一轮的测试，会把一部分没实现的功能当成没问题。而且论文回放查到的问题，大多不是后来改坏的，而是一开始就没做好。

我的判断是，也有要打折扣的地方。主评审模型 Step-5 本身也在被评的 25 个组合里，论文用了别的评审交叉核对，三个评审在 300 对排序里一致了 267 对，但在第一和第二名上意见分裂。

### 局限

作者自己承认了几条局限。第一，能跟踪的修改案例太窄，19 个留有两轮以上后续的修改里，18 个针对的是一到三轮前才引入的规则，不足以估计整体的回归率，也不能按保持能力给 Agent 排名。

第二，Agent 可以翻看以前的代码，有时用户还会提醒，所以对话记忆本身起了多大作用，还不清楚。

第三，那 53 个最后一轮全部通过的交付，中位数只面对 2 个最后一轮测试，而全部交付的中位数是 9 个。

第四，测试是在准备好的状态里单独检查某个机制，并不衡量玩家自由游玩时，多常走到那一步。

### 未来方向

作者给后续评测的建议是，遇到一个失败标记，先在可比的游戏状态里回放同一个操作，再确认每个版本当时适用的是哪条规则。只有证据显示，同一条规则下先做对了、后来失败了，才能叫回归。

他们还提醒，交付版本通过了，也可能值得回放，因为中间版本可能出过问题。

我的判断是，对做编程 Agent 的团队来说，这篇的方法比榜单更有用。按需求历史生成测试，既测该有的还在，也测该删的真删了，这个思路可以直接搬到自己的多轮评测里。

我的判断是，下一步值得看的是跨度更长的修改。如果用户在很多轮之后，回头改一条很早的规则，Agent 还能不能做好，这篇还没有回答。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by The Chinese University of Hong Kong, with Yale, Nanjing University and many other institutions. It's called 3DGameAgentBench.

The question is a practical one. When a coding agent builds a 3D game over many turns of conversation, and the user keeps adding, changing and dropping requirements, does the agent keep up? And how would you even measure that?

### Problem

Coding agents can already turn a plain description into a playable 3D game. But real development doesn't stop at one prompt. Over many turns, users add new requirements, and they revise or withdraw old ones.

That makes evaluation awkward. Test only the latest request, and you can miss a feature that broke a while ago. Rerun every earlier test, and you punish changes the user actually asked for.

The paper opens with a climbing game. One agent removed a stamina bonus tied to the C key, exactly as the user requested. That's a correct removal. Another agent added route selection, but lost the climbing instructions the user wanted to keep. Both look like a missing feature. They mean opposite things.

### Prior work

Earlier game benchmarks, like GameDevBench and GameCraft-Bench, use fixed requirements. GameXpert-Bench has a track called GameOpt with several successive requests, but it only scores the final build.

General coding benchmarks, like EvoCode-Bench and FeatureLoop, do study changing requirements, but they rely on deterministic unit tests. Whether a 3D web game is right depends on real keyboard and mouse input, runtime state, and the frames on screen, all at once.

### Key idea

The key idea is to let the request history decide what gets tested. For every saved build, the conversation up to that turn determines which behaviors to check and what each check should expect.

The authors treat each requirement as a version with a lifecycle. A rule starts applying at some turn. If the user revises or withdraws it later, it stops applying just before that. And if a rule stays in force all the way to delivery, you can compare the build where it was introduced with the delivered build, under the same rule.

Removals get tested too. In one game, the user withdrew a projected course display in turn four. None of the next seven requests repeated that instruction, and the authors checked that it stayed hidden through turn eleven.

### Method

First, the scale. Sixty-five browser-based 3D games, five hundred twenty-nine user requests, five to eleven turns per game, with a median of nine. The workspace starts with Three.js and no game, and every build has to run offline in Chromium.

The agent never sees future requests, scoring tables or verdicts. Tests come in two kinds. Public ones cover what the requests say. Hidden ones cover implicit requirements at delivery, like a completion message clearing when you restart after collecting the treasure.

The scoring suite has one thousand and seventy-one tests: five hundred eighty for the final turn, and four hundred ninety-one for earlier rules that are still in force at delivery.

Each test specifies a starting state, an input, the expected effect, a tolerance, and what counts as evidence. In an expedition game, the explorer stands at a door that needs five food units, holding only three. Pressing E should get a refusal and leave the door closed. Pressing W should not let the explorer walk through.

A reviewed script sets up a fresh game, and the behavior has to come from real browser input. A prepared state never counts as a success on its own.

Expectations change with the requests, too. Back in the climbing game, pressing C should halve stamina drain, until turn eleven removes the bonus. On twenty-seven builds, the authors compared three ways to score it. Keeping the old turn-three rate flags eighteen builds. Keeping the halving rule flags three. Using whichever rule applied at each turn flags none.

Verdicts come from models. A judge model is called twice on the same evidence, a split can trigger a third call, and a verdict needs a strict majority, otherwise it stays unresolved. The primary score uses Step-5's verdicts, cross-checked against independent verdicts from GPT-6.1-Terra, with disagreements adjudicated.

Scores come from a one-parameter item response model, a standard statistical model that turns many pass and fail verdicts into fitted pass probabilities. The main metric, Module Score, multiplies those probabilities within each functional module and averages across modules.

### Results

They evaluated twenty-five model and harness configurations. The harness is the coding tool wrapped around the model, like Codex or Claude Code. That's twelve model providers and twelve harnesses, each configuration building all sixty-five games, for one thousand six hundred twenty-five deliveries.

Question one: does testing earlier requirements change the ranking? Yes. Overall, GPT-6.3-Astra leads with a Module Score of sixty-eight point two seven, just ahead of GPT-6.2-Astra at sixty-seven point seven five. On final-turn tests alone, those two swap places.

GPT-6.3-Astra trails by one point eight five on final-turn tests and leads by two point six six on earlier ones. But the authors note that its zero point five two overall lead depends on which games are included. The ninety-five percent resampling interval runs from minus four point six two to plus five point four six, so it's not a stable lead. Across all three hundred pairs of configurations, fourteen pairs reverse order.

One number stands out. Game Pass gives a game zero credit after a single observed failure. The best configuration reaches only fifteen point two percent, and the average across all twenty-five is four point seven five percent.

Question two: what do final-turn tests miss? Of one thousand five hundred twenty-five deliveries with both kinds of test, fifty-three passed every final-turn test. Twenty-five of those fifty-three failed at least one earlier test.

Zoom out to all two hundred ninety builds with no final-turn failure, and earlier tests flagged one hundred twenty-six of them, across thirty-four games and twenty-four configurations. Core mechanics were the biggest source.

Two examples. One game required the 3D scene to stay frozen behind the start screen. Twenty-three of twenty-five builds passed the final legibility test, but in thirteen of them, the scene was moving before the player pressed Enter.

In a museum heist game, the user retired an old objective. Six of twenty-five configurations removed it from the on-screen text, but left its gem sitting in the 3D hall.

Question three: when did the failures first appear? The authors replayed twenty failed model and test pairs. Eighteen failed at every checkpoint, one passed throughout, and one stayed unresolved. None was confirmed as a regression, meaning something that worked and then broke.

Revisions, on the other hand, went well. Across rule changes in nineteen games, seventy-two of seventy-six trajectories met the new rule as soon as it took effect, and all seventy-two kept meeting it at every later check.

The authors also tracked every intermediate build for nine configurations. Of one thousand traces that passed when a rule was introduced, eight hundred thirty-four still passed seven turns later. But only six hundred sixty-two passed at every turn along the way.

So spot-checking one middle build isn't enough. One hundred ninety-six traces passed at both ends but failed somewhere in between. Checking only the midpoint caught eighty-four of them.

Question four: do the rankings match what players feel? Twenty-seven players made two thousand three hundred and one blind comparisons. Over eleven configurations, the overall ranking's Spearman correlation with player Elo was zero point eight nine one.

Here's the twist. The final-turn ranking alone correlates better with players, at zero point nine two seven, against zero point eight four five for the earlier tests. On the forty-seven votes where the two rankings disagreed, players sided with the final-turn ranking thirty to seventeen.

### Comparison

Against related work: GameXpert's GameOpt judges only the final product, EvoCode-Bench's main protocol stops at the first failure, and FeatureLoop's requirements only ever accumulate. This benchmark tracks revisions and withdrawals explicitly and keeps going after failures, so it can separate a feature that was lost from one that was never there.

My read is that the main value here isn't who's first. It's the warning that final-turn testing lets some unimplemented features slip through as fine. And most of the problems the replays found weren't later breakage. They were never done right in the first place.

My read is that there are also reasons for caution. The primary judge, Step-5, is itself one of the twenty-five configurations being ranked. The paper cross-checks with other judges, and the three judges agree on two hundred sixty-seven of three hundred pairwise orderings, but they split on the top two.

### Limitations

The authors list several limitations. First, the revisions they could follow are narrow. Of the nineteen revisions with at least two later edits, eighteen concerned rules introduced just one to three turns earlier. That's too little to estimate a benchmark-wide regression rate, or to rank agents by retention.

Second, agents could read their earlier code and sometimes got reminders, so the role of conversational memory remains open.

Third, the fifty-three deliveries that passed every final-turn test faced a median of just two final-turn tests, compared with nine across all deliveries.

Fourth, the tests isolate mechanics in prepared states, and don't measure how often players reach those states in free play. Also, one thousand four hundred twelve earlier-test verdicts have a mixed judge pool or no judge signature in the archive. Treating all of them as unresolved, twenty-two of the fifty-three deliveries still had an earlier failure.

### Future work

The authors' advice for future evaluation: when a test flags a failure, replay the same interaction in comparable game states, and check which rule applied to each build. It only counts as a regression if the behavior worked and then failed under that same rule.

They also note that even a passing delivery can be worth replaying, because an intermediate build may have failed.

My read is that for teams building coding agents, the method matters more than the leaderboard. Generating tests from the request history, checking both that wanted features survive and that removed ones are really gone, is something you can lift straight into your own multi-turn evals.

My read is that the next thing to watch is longer-range revisions. The changes they could follow mostly touched rules from one to three turns back. Whether an agent can handle a user reaching back many turns to change an early rule is a question this paper doesn't answer yet.

That's today's Daily Frontier Papers. The paper is linked in the description.

