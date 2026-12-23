# Self-Managing Agent Teams Achieve Collective Intelligence

**Agent团队自己招人自己管**

- 论文 Paper: [arXiv 2612.34628](https://arxiv.org/abs/2612.34628)
- 单位 Affiliation: 微软亚洲研究院 · 华中科技大学 · 复旦大学
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-23
- 视频 Videos: [YouTube 中文](https://youtu.be/SIfmUQr5NyQ) · [YouTube English](https://youtu.be/jAAvRwuGVFo) · [B站](https://www.bilibili.com/video/BV1KzUDz8Evm)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇微软亚洲研究院的论文，合作单位有华中科技大学和复旦大学，题目叫自我管理的 Agent 团队，简称 SMAT。

先说最抓人的结果。一个 Agent 从空仓库开始，自己招人组队，3 个小时写出了一个 SMT 求解器，最多时有 147 个 Agent 同时在岗。在作者的本地评测里，这个求解器在 SMT-COMP 2026 的五个赛道上，分数都超过了冠军。

SMT 求解器，简单说，就是自动判断一组逻辑约束能不能同时成立的程序。这个结果有不少前提，后面细说。

### 问题

多个 Agent 组队，听上去总比一个强。但论文提醒，人多不等于团队强。没有好的组织，Agent 会重复别人的工作，覆盖共享进度，或者把时间花在读无用信息上。

已有研究发现，同样的花费下，很多多 Agent 系统，比不过给单个 Agent 更多 token，也比不过几个 Agent 各跑各的，再投票或挑一个。

作者的说法是，团队的智能，既在于干活，也在于怎么组织干活。这篇论文解决的就是组织。

### 以前的方法

以前的做法大致两类。一类是开工前就定好，角色、人数、信息怎么流动，由设计者写死，或者离线搜一个结构，然后固定下来。

另一类是集中管理，所有决定都经过一个 orchestrator，也就是总调度 Agent。论文的概括是，干活成了集体的事，组织却没有。

问题出在长任务上。进展预料不到，有了突破，可以多上几个人，一条路走完，人就该少一些，新发现还会让早先的共享信息过时。

总调度也跟不上。最先发现模块做完了、或者走进死胡同的，是干活的成员，但它无权调整团队，只能交给离细节最远、又要汇总所有人进展的调度者。

这张图对比了三种方式。左边是总调度分配任务，中间是固定人数、成员自己协调的团队，右边是 SMAT，成员还能改变团队本身。

### 核心想法

核心想法就一句话，组织和干活一样，交给整个团队。每个成员都有同样的权力，决定谁在团队里，以及团队知道什么。

新招的成员和招它的人权力一样，可以和任何队友合作，可以再招人，招它的人退出后，它还能继续干。所以团队越大，能做组织决定的成员也越多。

### 方法

具体有两组操作。第一组管团队结构，四个动作，招人、退出、等待、唤醒。

任何成员发现新工作，都可以直接招人来做，不用停下手头的事。招人时要写交接说明，并选择新成员是继承自己的对话记录，还是从头开始。

子任务做完，成员自己决定退出，它认领的任务被释放，但完成的工作和笔记都还在。暂时被卡住的成员可以等待，等待期间不调用模型，记录保留，队友可以随时唤醒它。

第二组管共享信息。去中心化团队一般靠共享看板协调，但看板通常只能往上加，团队一大、任务一长，过时笔记会埋掉新消息，导致重复劳动和冲突。

所以 SMAT 给看板配了发帖、搜索、编辑、删除四个动作。任何成员都能就地修改一条笔记，或者把它从以后的搜索里删掉。

一个工程细节。搜索看板时，笔记的最新版本被追加到成员自己的上下文里，而不是改之前的对话。作者试过让成员直接编辑历史上下文，但在长任务里，这会降低 KV cache 复用，推高推理成本。

实现上，SMAT 建在去中心化框架 Agensh 之上，复用了它的看板和消息系统。框架只守住资源上限、执行成员选的操作，组织决定全交给模型。

### 实验和效果

实验有三类任务。第一类是 ProgramBench，只给可执行程序和文档，不能联网，从零重写软件。作者选了 200 个任务里最难的五个，FFmpeg、PHP、GROMACS、Pandoc 和 Ctags。

第二类是 SWE-sweep，没有问题描述，自己找 bug 再修，共 948 个隐藏 bug。第三类是 Terminal-Bench 4.1，在终端里干活，后面的操作依赖前面的结果，评测了 66 个任务里的 56 个。

怎么算集体智能。作者设了个很高的门槛，叫 Union@k。k 个 Agent 各自独立跑，任何一次通过的测试都算通过，相当于把所有独立尝试的成果合起来。不多花钱还能超过它，才算集体智能。

ProgramBench 用的模型是 GPT-6.2-sol，通过 Copilot 运行，结果在表 1。在 16 次独立运行的总预算内，SMAT 平均通过率 71.40%，Union@16 是 63.04%，高 8.36 个百分点，总花费还低 35.1%。

最明显的是 FFmpeg。独立运行从 8 次加到 16 次，合并覆盖率只从 17.76% 涨到 18.68%，SMAT 在相近花费下做到了 48.67%。

但 SMAT 不是全赢。GROMACS 上它比 Union@16 低 1.62 个百分点。作者解释，隐藏测试要求读取旧版本的输入文件，任务描述里没提，这占了 SMAT 失败测试的 83.4%。

和跑满 24 小时的基线比，SMAT 只用 75 分钟，就超过了单个 Agent 和 Copilot 原生的子 Agent 方案，分别高 16.12 和 11.94 个百分点，花费少 25.7% 和 44.1%。

SWE-sweep 用的是 GPT-6.1-sol。SMAT 修复了 11.60% 的 bug，最强基线，20 个 Agent 带上下文压缩的 Mini-swarm，是 9.60%，相对高了大约 21%。

要说明的是，SMAT 最终总花费 232 美元，比几个基线的 154 到 181 美元都高。论文的说法是，花费相近时 SMAT 已经领先，修复率到 9.60% 时，它报告的花费比 Mini-swarm 低 13.4%。

Terminal-Bench 更偏顺序执行，结果在表 3。SMAT 平均准确率 68.45%，比 pass@k 高 2.98 个百分点，也就是比 k 次尝试里任一次成功都算还要高，花费低 12.6%。固定两个 Agent 的 Agensh 是 58.93%，DeLM 是 52.38%。

回到 SMT 求解器，这次用的是 GPT-6.3 Astra。团队从一个 Agent 开始，18 分 13 秒时在岗成员达到 147 个，全程 150 个成员里，50 个招过人。最后合并了 1012 个 PR，将近 12.5 万行代码，含注释和空行。按标价花了 4595.8 美元。

评测在作者机器上做，SMAT 和冠军求解器输入、资源限制、检查器都相同，每个输入限时 10 秒。表 11 显示，SMAT 五个赛道都超过冠军，69 个共同分组赢了 65 个，平 4 个，没输。10 万多个输入里，没发现错误答案。

但有几个前提。作者无法复现比赛的硬件和时限，官方 Incremental 赛道每个脚本允许 1200 秒，拿本地成绩比官方冠军成绩，这个赛道 SMAT 落后。Parallel 赛道冠军只参加了位向量分组，本地对比只用了 52 个输入。

### 和以前方法的对比

最直接的对比是固定人数的 Agensh。它从 16 人加到 32 人，平均通过率只涨 3.49 个百分点，花费却多了 60.8%。

同样三小时，SMAT 平均只有 16.5 个成员，却在每个程序上超过 32 人团队，平均高 8.91 个百分点，总花费低 43.2%。论文的结论是，管理团队比扩大团队更重要。

消融实验在表 4。FFmpeg 上，32 人团队从 132 美元花到 428 美元，只涨了 2.34 个百分点。只加自我管理的团队结构，就比它高出最多 22.39 个百分点。再加上共享信息管理，五组对比每组又多 2.30 到 3.72 个百分点。

看板管理也有效。五个程序加起来，Agensh 成员读到过 484 次过时的任务认领，SMAT 是零，PR 冲突率在四个程序上更低。

一个案例。FFmpeg 要生成带声音的视频，需要 MPEG-4 视频编码器和 AAC 音频编码器。三个团队都发现了缺口，但 Agensh 里没人认领，子 Agent 方案里总调度没分配，只有 SMAT 的成员直接招了两个队友，并行做了出来。

另一个更有意思。在另一次 FFmpeg 运行里，成员 A3 发现大家都在改同一个文件，人多了会冲突，就主动搭了插件接口，后来加入的 13 个成员靠它加了 19 个音频插件。团队不光调整自己适应任务，还反过来改造任务去适应团队。

### 局限

作者写了两条局限。第一，现在的 benchmark 大多衡量单个 Agent，需要专门衡量集体智能的开放问题，让 Agent 自己摸索怎么分工、怎么接力。

第二，组织权给了每个成员，用得好不好，取决于底层模型已经学会了什么。什么时候招人，什么时候自己做完，作者留作开放问题。

从实验设置还能看出几点。所有实验都用 GPT 系列模型，没有换别的模型家族。ProgramBench 只测了最难的五个程序。SWE-sweep 的基线直接引用已发表结果，绝对修复率也只有 11.60%。

### 未来方向

作者给的方向，一是做衡量集体智能的 benchmark，二是让模型学会组织，用整个团队的最终成果评判自己的每个决定。作者说代码会在 GitHub 公开。

我的判断是，这篇的价值不在又多一个多 Agent 框架，而在把组织权从框架交还给模型。至少在这几个长任务上，让每个成员都能招人、退出、改共享笔记，比单纯堆人更划算。

我的判断是，SMT 求解器的结果最吸睛，也最该谨慎，它是本地评测、10 秒时限，整套实验只用了一个模型家族。换成弱一些的模型，成员还能不能判断好什么时候招人、什么时候退出，论文没有回答，这是我最想看的后续实验。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Microsoft Research Asia, with Huazhong University of Science and Technology and Fudan University. It's called Self-Managing Agent Teams, or SMAT for short.

Start with the headline result. The authors gave one agent an empty repository and let it recruit its own team. In three hours, the team built an SMT solver, with up to one hundred forty-seven agents active at once. In the authors' own local evaluation, that solver outscored the winners of all five tracks of SMT-COMP twenty twenty-six.

An SMT solver, roughly, is a program that decides whether a set of logical and mathematical constraints can all hold at once. That result comes with real caveats, and we'll get to them. First, what the method actually does.

### Problem

Putting more agents on a problem sounds like it should help. The paper's point is that it often doesn't. Without good organization, agents duplicate each other's work, overwrite shared progress, or spend their turns reading noise.

Prior studies found that at equal cost, many multi-agent systems fail to beat a single agent given more tokens, or a handful of independent runs combined by voting or picking one.

The authors put it this way: for a team, intelligence lies as much in organizing the work as in doing it. This paper is about the organizing.

### Prior work

Existing systems mostly handle organizing in one of two ways. Some fix it before the work starts. A designer sets the roles, the team size and how information flows, or a structure is searched offline and then frozen.

Others centralize it during the work, routing every decision through one orchestrator agent. As the paper puts it, the work becomes collective, but the organizing does not.

That breaks down on long tasks. Progress is hard to predict. A breakthrough opens up parallel work for more agents, a finished path needs fewer, and new findings make earlier shared notes stale.

And one orchestrator can't keep up. The member that finishes a module or hits a dead end sees first what should change, but it has no authority to reorganize. Every move goes to the orchestrator, who is furthest from the details and is busy collecting updates from everyone.

This figure lines up the three options. On the left, a lead assigns the work. In the middle, a fixed-size decentralized team, where peers coordinate among themselves. On the right, SMAT, where peers also reshape the team itself.

### Key idea

The core idea of SMAT fits in one sentence: organizing, like the work itself, belongs to the whole team. Every member has equal authority over who is on the team and what the team knows.

A recruit joins as a full peer. It can work with any teammate, recruit others in turn, and keep going after its recruiter retires. So as the team grows, its capacity to organize grows with it.

### Method

There are two sets of operations. The first set manages team structure, with four actions: recruit, retire, wait, and wake.

Any active member that finds new work can recruit a peer to take it on, without pausing its own work or waiting for someone to claim it. The recruiter writes a handoff note, and chooses whether the newcomer inherits a copy of its conversation history or starts fresh.

In the other direction, each member decides for itself when to retire. Its open claims are released, but its finished work and its notes stay available. A member that's blocked, but may be needed later, can wait instead. Waiting makes no model calls and keeps its context, and any teammate can wake it up.

The second set manages shared context. Decentralized teams usually coordinate through a shared board. The trouble is that these boards are usually append-only. As teams grow and tasks run longer, stale notes bury the new ones, which leads to duplicated work and conflicts.

So SMAT gives the board four actions too: post, search, edit and delete. Any member can revise a note in place, or delete it from future searches.

One engineering detail. When a member searches the board, the latest versions of matching notes are appended to its own context, rather than rewriting earlier turns. The authors say they tried letting members edit their private history directly, but on long tasks that hurt KV cache reuse and raised inference cost.

Under the hood, SMAT builds on another decentralized harness, Agensh, reusing its shared board and messaging. The harness only enforces resource limits and executes the operations members choose. Organizational decisions are left to the models.

### Results

The experiments cover three kinds of tasks. First, ProgramBench: rebuild a piece of software from scratch, given only the executable and its documentation, with no internet. The authors took the five hardest of its two hundred tasks: FFmpeg, PHP, GROMACS, Pandoc and Ctags.

Second, SWE-sweep, where agents have to find and fix bugs with no issue descriptions, nine hundred forty-eight hidden bugs in all. Third, Terminal-Bench four point one, live terminal work where later steps depend on earlier ones. They ran fifty-six of its sixty-six tasks.

How do you show a team is more than the sum of its parts? The authors set a demanding bar called Union at k. Run k agents independently, and credit every test that any of them passed. In effect, you pool all the independent successes. Beating that at no greater cost is what the authors count as collective intelligence.

On ProgramBench, the model is GPT-6.2-sol, running through Copilot. The results are in Table 1. Within the total budget of sixteen independent runs, SMAT averages seventy-one point four percent across the five programs, against sixty-three point zero four for Union at sixteen. That's eight point three six points higher, at thirty-five point one percent lower total cost.

FFmpeg shows it most clearly. Going from eight to sixteen independent runs only lifts pooled coverage from seventeen point seven six to eighteen point six eight percent. SMAT reaches forty-eight point six seven at comparable cost.

It doesn't win everywhere, though. On GROMACS, SMAT trails Union at sixteen by one point six two points. The authors trace this to hidden tests that required reading older input-file versions the task description never mentioned. That accounted for eighty-three point four percent of SMAT's failed tests.

Against baselines that ran a full twenty-four hours, SMAT pulls ahead in seventy-five minutes. It beats a single agent by sixteen point one two points and Copilot's native subagent setup by eleven point nine four, while spending twenty-five point seven and forty-four point one percent less.

On SWE-sweep, the model is GPT-6.1-sol. SMAT fixes eleven point six percent of the bugs. The strongest baseline, a twenty-agent Mini-swarm with context compaction, fixes nine point six. That's about twenty-one percent higher in relative terms.

One thing to flag. SMAT's final total cost was two hundred thirty-two dollars, above every baseline, which ranged from one hundred fifty-four to one hundred eighty-one. The paper's argument is that SMAT already leads at comparable cost, and that it hit the same nine point six percent at thirteen point four percent lower reported cost than Mini-swarm.

Terminal-Bench is the most sequential of the three, with results in Table 3. SMAT averages sixty-eight point four five percent, two point nine eight points above pass at k, which counts a task as solved if any of the k independent attempts succeeds. And it does so at twelve point six percent lower cost. Agensh, fixed at two agents, scores fifty-eight point nine three, and DeLM fifty-two point three eight.

Back to that SMT solver, built with GPT-6.3 Astra. Starting from one agent, the team peaked at one hundred forty-seven active members at eighteen minutes and thirteen seconds. Of the one hundred fifty members overall, fifty recruited someone. The run ended with one thousand and twelve merged pull requests and close to one hundred twenty-five thousand lines of code, counting comments and blank lines. It cost four thousand five hundred ninety-five dollars and eighty cents at list prices.

The evaluation ran on the authors' own machine, with SMAT and the winning solvers given identical inputs, resource limits and checkers, and ten seconds per input. Table 11 has the numbers. SMAT beat the winner on all five tracks, and of sixty-nine shared divisions it won sixty-five, tied four and lost none. Across more than one hundred thousand inputs, the evaluation found no incorrect answers.

Now the caveats. The authors could not reproduce the competition's hardware and time limits, and the official Incremental track allowed up to twelve hundred seconds per script. Against the published winning scores, SMAT's local score on Incremental falls short. And the Parallel winner only entered the bit-vector division, so the local comparison there used just fifty-two inputs.

### Comparison

The most direct comparison is against fixed-size Agensh teams. Doubling Agensh from sixteen to thirty-two members raises the mean pass rate by only three point four nine points, at sixty point eight percent higher cost.

Over the same three hours, SMAT averages just sixteen and a half members, yet beats the thirty-two-member team on every program, by eight point nine one points on average, at forty-three point two percent lower total cost. The paper's summary: managing the team matters more than enlarging it.

The ablations are in Table 4. On FFmpeg, the fixed thirty-two-agent team gains just two point three four points going from one hundred thirty-two to four hundred twenty-eight dollars. Adding self-managed team structure alone puts SMAT up to twenty-two point three nine points ahead. Adding shared-context management lifts each of the five comparisons by another two point three to three point seven two points.

The board management shows up clearly too. Across the five programs, Agensh members retrieved an outdated task claim four hundred eighty-four times. SMAT members never did. SMAT also had lower pull-request conflict rates on four of the five.

The paper walks through one case from the FFmpeg traces. Producing a video with sound needed both an MPEG-4 video encoder and an AAC audio encoder. All three teams noticed something was missing. In Agensh, no one claimed the task. With native subagents, the lead never assigned it. Only in SMAT did the member who spotted the gaps recruit two teammates and build both in parallel.

The second case is more interesting. In a separate FFmpeg run, a member called A3 saw that everyone was editing the same file, which would cause collisions as the team grew. So it built a shared plugin interface, and thirteen members who joined later used it to add nineteen audio plugins. The team didn't just reorganize itself to fit the work. It reshaped the work to fit the team.

### Limitations

The authors name two limitations. First, most agent benchmarks are built to measure individual agents. We need open-ended problems designed for collective intelligence, where agents have to work out how to divide the work and build on each other's progress.

Second, SMAT gives every member the authority to organize, but how well they use it depends on what the underlying model has already learned. When to recruit help, and when to just finish the job, is left as an open question.

The setup itself suggests a few more. Every experiment in the paper uses GPT-series models, with no other model family. ProgramBench covers only its five hardest programs. The SWE-sweep baselines are published results rather than reruns, and SMAT's absolute fix rate is still only eleven point six percent.

### Future work

Looking ahead, the authors call for benchmarks built for collective intelligence, and for models that learn to organize, judging each decision by what the whole team eventually achieves. They say the code will be released on GitHub.

My read is that the real contribution isn't one more multi-agent framework. It's handing the organizing back from the harness to the models. At least on these long tasks, letting every member recruit, retire and edit shared notes pays off better than simply adding agents.

My read is also that the SMT solver result is the flashiest and the one to treat most carefully. It's a local evaluation with a ten-second limit, and the whole study uses one model family. Whether weaker models can make good recruit-and-retire calls is something the paper doesn't answer, and it's the follow-up I'd most like to see.

That's today's Daily Frontier Papers. The paper is linked in the description.

