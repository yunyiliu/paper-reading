# RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement

**AI能不能越改越强**

- 论文 Paper: [arXiv 2612.18769](https://arxiv.org/abs/2612.18769)
- 单位 Affiliation: Hypervolve AI
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-15
- 视频 Videos: [YouTube 中文](https://youtu.be/kg0fgXXjs1M) · [YouTube English](https://youtu.be/MilVWjoqVac) · [B站](https://www.bilibili.com/video/BV1UMmDzdEA4)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Hypervolve AI 团队的技术报告，名字叫 RSI-Compass，它不是一个新模型，而是一套评测框架，专门测 AI 能不能把自己变成更好的研究者。

RSI，也就是递归自我改进，指的是一个 AI 系统改进自己，再拿改进后的自己去做下一轮改进。这篇论文问的问题很直接，这件事现在能不能被当成一门实验科学，认真地测出来。

### 问题

作者认为，测量自我改进，比测一个固定模型的能力难得多，难在三个地方。

第一，容易把目标的进步，当成系统的进步。比如 Agent 训出了一个更强的数学模型，这只是这道题的交付物变好了，不等于做研究的这个 Agent 本身变强了。

第二，在哪儿进化就在哪儿考试，就分不清它学到的是可以复用的研究方法，还是只对这道题有效的补丁。

第三，要证明真正的递归加速，也就是第一轮改进让第二轮改得更快，需要一个对照组，在同样的算力预算下比较，还要用完全没见过的测试任务。

### 以前的方法

现有的评测分成两条线。一条是自动做 AI 研发的 benchmark，比如训模型、复现论文，但它们把 Agent 冻住不动，只给最后交出来的东西打分。

另一条是 Agent 自我进化的 benchmark，它们会让 Agent 改进自己，但任务大多是短的编程、网页、办公或者游戏任务，不像真实的研究工作，也缺少配套的对照组。

论文的表 1 把 12 个 2026 年的同类 benchmark 列在一起，按作者的对比，只有 RSI-Compass 四项都有，不过第四项，也就是递归自我改进的对照测试，目前只是锁定了协议。

### 核心想法

核心想法是把两样东西分开。一个是研究系统，作者叫它 R，包括底座模型，研究用的 harness，也就是提示词、工具和搜索策略这套外壳，还有它积累下来的记忆、规则和技能。

另一个是目标系统 T，就是每道题要交的东西，比如一个后训练好的模型，一个预测程序，或者一个 Agent harness。每做一道题，T 都重置回起点，只有 R 跨任务保留，所以自我改进只算在 R 头上。

于是有了两个循环。内循环里，R 冻结不动，在 2 到 8 小时里做研究，交出 T。外循环里，根据允许看的经验去更新 R 本身，每个版本都要存成不可修改的快照。

### 方法

在这个基础上，作者把能力分成三层。第 0 层是研究能力，就是一个没进化过的系统，直接做题能得多少分。

第 1 层是自我改进，用进化一轮之后的分数，减去进化之前的分数。它有两种测法，在同一道题上从头再做一次，叫 in-task，换到同一个家族里一道相近、但有变化的题，叫 near-transfer，也就是近迁移。

第 2 层才是真正的递归自我改进。这里用的是双分支对照，也就是双重差分。一边是已经进化过一轮的系统，一边是没进化过的原始系统，两边用同样的预算，在第二个训练场上再进化一轮，然后在完全没见过的测试集上比，看谁这一轮涨得更多。

作者打了一个物理上的比方。第 0 层像位置，第 1 层像速度，第 2 层像加速度。只有第二轮的涨幅超过对照组，才算是在加速。

为了防止作弊，每次研究都在容器里跑，私有的测试数据不进研究环境，由独立的验证器打分，一部分任务还有只读的大模型审计员检查全过程。进化看不到测试集，作者自己的参考进化方法在断网的容器里跑，失败的运行也不能从分母里拿掉。

v0.1 版本有 10 个任务，分成 5 个家族，每个家族一道基础题，一道近迁移题。五个家族分别是，大模型后训练，比如针对 GSM8K 小学数学做后训练，再迁移到 MATH500 竞赛数学，多模态模型训练，蛋白质适应度预测，从零搭 Agent harness，以及改进生物数据分析的 harness。

### 实验和效果

实验分两部分。第 0 层测了 6 个前沿系统，其中 5 个用 Claude Code 当外壳，分别配 Opus 5.5、GLM 5.3 Flash、DeepSeek V4.1 Flash、Kimi K3.1 Pro 和 Gemini 4 Neon，另一个是 Codex 配 GPT-6.2 Sol。

结果在表 4，没有一个系统全面领先。Gemini 4 Neon 在 10 个任务里拿了 6 个第一，GPT-6.2 Sol 拿了 1 个第一，还有 7 个第二。Opus 5.5 拿下 DualBrain-Web 这个网页 Agent 任务，DeepSeek 拿下两个生物分析任务，其中一个和 Opus 5.5 并列。论文特别注明，Opus 5.5 的分数带星号，因为评测中触发了模型回退。

第 1 层，作者选了中等水平的 GLM 5.3 Flash 做起点，因为它在五个家族上都还有提升空间，然后比较三种进化方法。Skills Evolve 只把经验提炼成文字规则和技能文件，HyperAgents 是一个元 Agent 去改写研究流程和策略，Hill Climb 是一步步搜索改动的爬山法。三种方法都不动模型权重。

结果在表 5。同题重做的 10 个格子，全部有提升，最多涨了 15.55 分。近迁移的 15 个格子里，有 13 个是正的。

更有意思的是，进化后的中等系统，能追上甚至超过更强的静态系统。比如在 Decision20K 这个多模态训练任务上，HyperAgents 进化后得到 52.21 分，超过了所有静态系统，包括 Gemini 4 Neon 的 51.35。

这张图说明，提升很大一部分来自稳定性。8 次重复实验的标准差，从 4.21 降到了 0.21 和 0.41，缩小了一个数量级。作者的解读是，进化消除了长流程工程里很多脆弱的失败。

### 和以前方法的对比

这是一篇评测论文，所以主要的对比，是三种进化方法之间的对比，结果暴露了两种失败模式。

第一种是负迁移。HyperAgents 和 Hill Climb 在 Decision20K 上涨得很多，但换到更大的 Mixed40K，多了视觉定位头和新数据，反而比没进化的原始系统低了 2.82 分和 5.59 分。

作者认为，这两种方法把针对基础题的选择，直接写进了可执行的代码里，任务一变就不适用了。只改文字建议的 Skills Evolve，反而是唯一在 Mixed40K 上正迁移的方法，涨了 3.60 分。作者把这叫做，承诺和适应性之间的权衡。

第二种是衰减。在依赖执行环境的 harness 任务上，同题提升很大，一换环境就缩水。生物分析任务的提升，从 13.33 到 15.55 分，缩到了 1.58 到 1.84 分。

我的判断是，这两个发现比排行榜更有用。它们说明，自我改进的收益，很看它改的是什么，改成代码的方法在原题上更猛，但换题更容易翻车，写成文字经验的方法更稳，至少在这一组实验里是这样。

### 局限

局限要说清楚。最大的一条是，标题里的递归自我改进，也就是第 2 层，在 v0.1 里只锁定了协议，还没有实验结果，作者说会在排行榜上陆续公布。所以这篇目前实测的，其实是单轮的自我改进。

第二，三种进化方法都只改技能文件或者 harness，没有改研究者自己的模型权重。

第三，进化实验只从 GLM 5.3 Flash 一个起点出发，换成更强的起点，收益还在不在，还不知道。作者也说，还需要和不进化、但给同样算力的对照组比。

另外，Skills Evolve 在同题重做上的结果还没跑完，跨度更大的跨领域迁移测试，也还在计划里。

### 未来方向

作者列的下一步，包括把模型权重也纳入进化，完成第 2 层的双分支实验和多轮实验，看什么时候会出现持续或者加速的改进，什么时候会饱和，还要加入 GPU 内核、电路、CAD 这类工业任务。

我的判断是，这篇的价值，在于把递归自我改进从一个口号，变成了可以做对照实验的问题，位置、速度、加速度这套拆法很清楚，别人可以直接拿来用。

我的判断是，也要看到，真正回答 AI 会不会越改越快的第 2 层数据，还没有出来。现在的结果只能说明，单轮自我改进在长流程研究任务上确实有用，但迁移到新任务时并不总是可靠。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is a technical report from the Hypervolve AI team called RSI-Compass. It isn't a new model. It's an evaluation framework for one question: can an AI system turn itself into a better researcher?

That's recursive self-improvement, or RSI: a system improves itself, then uses the improved version to run the next round of improvement. The paper asks whether we can finally treat that as an experimental science and measure it properly.

### Problem

The authors argue that measuring self-improvement is much harder than measuring a fixed model, for three reasons.

First, it's easy to mistake progress on the target for progress in the system. If an agent trains a stronger math model, the deliverable for that one task got better. That doesn't mean the agent doing the research got better.

Second, if you evolve the agent on a task and then test it on that same task, you can't tell a reusable research method from a patch that only works there.

Third, to show real recursive acceleration, meaning the first round of improvement makes the second round faster, you need a control group under the same compute budget, tested on tasks neither branch has seen.

### Prior work

Existing evaluations fall into two camps. One is benchmarks for automated AI research and development, like training models or replicating papers. But they freeze the agent and only grade what it hands in.

The other is agent self-evolution benchmarks. These do let the agent improve itself, but mostly on short coding, web, office or game tasks that look nothing like real research, and without a matched control group.

Table 1 lines up twelve related benchmarks from twenty twenty-six. By the authors' comparison, only RSI-Compass covers all four columns, though the fourth one, the controlled test for recursive improvement, is so far only a locked protocol.

### Key idea

The key idea is to separate two things. One is the research system, which the authors call R. It's the underlying model, the research harness, meaning the prompts, tools and search policies around it, and the memory, rules and skills it accumulates.

The other is the target system, T, which is whatever a task asks you to deliver: a post-trained model, a prediction program, or an agent harness. T is reset to its starting point on every task. Only R carries over, so any self-improvement is credited to R alone.

That gives two loops. In the inner loop, R is frozen and spends two to eight hours doing research to produce T. In the outer loop, R itself is updated from the experience it's allowed to see, and every version is saved as an immutable snapshot.

### Method

On top of that, the authors define three tiers. Tier zero is research capability: how well an un-evolved system does on a task from scratch.

Tier one is self-improvement: the score after one round of evolution, minus the score before. It's measured two ways. In-task means a fresh run on the same task. Near-transfer means a related but shifted task from the same family.

Tier two is recursive self-improvement proper. It uses a two-branch control, a difference-in-differences design. One branch is a system that has already evolved once, the other is the original un-evolved system. Both evolve again on a second training arena under the same budget, and then both are tested on held-out tasks, to see which one gained more in that round.

The authors use a physics analogy. Tier zero is position, tier one is velocity, and tier two is acceleration. You only have acceleration if the second-round gain beats the control.

To keep things honest, every research run happens in a container. Private test data never enters the research environment, an independent verifier does the scoring, and on some tasks read-only language model auditors inspect the whole run. Evolution never sees the test set, the authors' own reference evolution method runs in a network-disabled container, and failed runs can't be dropped from the denominator.

Version zero point one has ten tasks in five families, each with a base task and a near-transfer task. The families are LLM post-training, for example post-training for grade-school math on GSM8K and transferring to competition math in MATH500; multimodal model training; protein fitness prediction; building an agent harness from scratch; and improving a harness for biological data analysis.

### Results

The experiments come in two parts. Tier zero tests six frontier systems. Five run inside Claude Code, paired with Opus 5.5, GLM 5.3 Flash, DeepSeek V4.1 Flash, Kimi K3.1 Pro and Gemini 4 Neon. The sixth is Codex with GPT-6.2 Sol.

Table 4 shows no single winner. Gemini 4 Neon takes first on six of ten tasks. GPT-6.2 Sol takes first on one and second on seven. Opus 5.5 wins DualBrain-Web, a web agent task, and DeepSeek wins both biology analysis tasks, tying Opus 5.5 on one of them. The paper flags Opus 5.5's scores with an asterisk because a model fallback was triggered during evaluation.

For tier one, the authors start from GLM 5.3 Flash, a mid-tier system with room to grow in all five families, and compare three ways to evolve it. Skills Evolve only distills experience into written rules and skill files. HyperAgents uses a meta-agent to rewrite research workflows and strategies. Hill Climb searches over changes step by step. None of the three touches model weights.

The results are in Table 5. All ten in-task cells improve, by up to fifteen point five five points. And thirteen of the fifteen near-transfer cells are positive.

The more interesting part is that an evolved mid-tier system can catch or pass stronger static ones. On Decision20K, a multimodal training task, HyperAgents reaches fifty-two point two one, above every static system, including Gemini 4 Neon at fifty-one point three five.

This figure shows that much of the gain is reliability. Across eight repeated trials, the standard deviation drops from four point two one to zero point two one and zero point four one, an order of magnitude. The authors read this as evolution removing fragile failures in long engineering runs.

### Comparison

Since this is an evaluation paper, the main comparison is between the three evolution methods, and it surfaces two failure modes.

The first is negative transfer. HyperAgents and Hill Climb gain a lot on Decision20K. But on the larger Mixed40K task, which adds visual grounding heads and new data, they end up below the un-evolved original, by two point eight two and five point five nine points.

The authors' explanation is that both methods bake choices tuned to the base task into executable code, which breaks when the task changes. Skills Evolve, which only edits written advice, is the one method that transfers positively on Mixed40K, gaining three point six. They call this a trade-off between commitment and adaptivity.

The second is attenuation. On harness tasks tied to a specific execution environment, big in-task gains shrink once the environment changes. On the biology analysis tasks, gains of thirteen point three three to fifteen point five five points shrink to one point five eight to one point eight four.

My read is that these two findings are more useful than the leaderboard. They say the payoff from self-improvement depends a lot on what gets changed. Methods that rewrite code hit harder on the original task but break more easily on a new one, and methods that write down lessons hold up better, at least in this set of experiments.

### Limitations

The limitations matter here. The biggest one is that tier two, the recursive part in the title, is only a locked protocol in version zero point one. There are no results yet, and the authors say they'll post them on the leaderboard as they come in. So what this paper actually measures is a single round of self-improvement.

Second, all three evolution methods only change skill files or harnesses. None of them updates the researcher's own model weights.

Third, every evolution run starts from GLM 5.3 Flash. Whether the gains hold from a stronger starting point is unknown. The authors also say they still need to compare against a no-evolution control given the same compute.

On top of that, the Skills Evolve in-task runs aren't finished, and transfer tests across bigger domain gaps are still on the roadmap.

### Future work

Next on the authors' list: bring model weights into the evolution loop, run the two-branch tier-two experiments and multi-round trajectories to see when improvement keeps going or accelerates and when it saturates, and add industrial tasks like GPU kernels, circuits and CAD.

My read is that the value here is turning recursive self-improvement from a slogan into something you can run a controlled experiment on. The position, velocity and acceleration split is clean, and others can pick it up directly.

My read is also that the data that would answer whether AI gets faster at improving itself, tier two, isn't out yet. For now the results only show that one round of self-improvement does help on long research tasks, but doesn't always transfer to new ones.

That's today's Daily Frontier Papers. The paper is linked in the description.

