# Understanding the “Recursive” in Recursive Self-Improvement: Lessons from Automated Kernel Optimization

**AI改进自己能一代传一代吗**

- 论文 Paper: [arXiv 2612.33075](https://arxiv.org/abs/2612.33075)
- 单位 Affiliation: 美团 LongCat 团队 · 帝国理工学院
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-25
- 视频 Videos: [YouTube 中文](https://youtu.be/cxGQo_HIkYQ) · [YouTube English](https://youtu.be/Fr2T1X_ogzE) · [B站](https://www.bilibili.com/video/BV124STzrEQc)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇美团 LongCat 团队和帝国理工学院的论文，题目是，理解递归自我改进里的“递归”，副标题是，来自自动化 kernel 优化的经验。

RSI，也就是递归自我改进，这篇论文问的是，执行经验能不能不只改进手上这段代码，还能改进指导后续搜索的优化器，再帮它造出更强的下一代优化器。它选的试验场是 AI 加速器上的 kernel 优化，kernel 就是真正跑在芯片上的底层计算代码，比如矩阵乘法。

### 问题

先说问题。写一个能算对的 kernel 只是起点，要跑得快，得在分块、数据放在哪一级存储、同步和调度这些选择里找路，而且答案和硬件绑得很紧。

论文观察到，强的编程 Agent 一开始进步很快，但很快就卡在局部最优，离硬件的上限还很远。

作者把原因叫做结构惯性。Agent 一旦选定一个顺手的代码骨架，后面的修改就只是调调分块大小和缓冲区，真正的瓶颈，比如反复加载同一份数据、同步太粗，一直没动。

所以论文的研究问题是，优化经验能不能不仅产出更快的 kernel，还改进挑选下一步实验的优化器，再让这个学过的优化器，造出一个更强的继任者。

### 以前的方法

以前让 Agent 从经验里变强，有几类做法。Self-Refine 在同一个任务上反复自我批评和修改，Reflexion 把文字反思存进记忆，带到下一次尝试，GEPA 根据执行轨迹进化 prompt，KernelFoundry 同时进化 kernel 和元提示。

更激进的，像 Automated Design of Agentic Systems、Darwin Gödel Machine 和 HyperAgents，探索的是能修改自身程序的 Agent。

作者想补上的，是一个受控的测试，在同样的新经验、同样的算力下，继承上一代学到的东西，到底有没有用。论文把这叫做跨代的策略继承。

### 核心想法

核心想法是把三样东西分开存。第一是当前通过验证的最好 kernel，叫 K。第二是机制证据，叫 M，记录每次改了什么、针对哪个硬件机制、在每个输入上结果怎样，失败的尝试也记下来。第三是一份冻结的搜索策略，叫 P，是一组条件规则。

这样，代码、诊断和经验不再混在一长串对话记录里。经验写成了规则，就能带到没见过的算子上，也能当作下一代策略的起点。

### 方法

具体有两个循环。内循环在一个任务里搜索，每一步，把 K、M、P 和算子说明一起交给大模型，提出一个新版本。

新版本先在芯片上编译，在 20 种输入形状上做 FP64 精度检查，再和当前最好的版本做配对计时，顺序是 A、B、B、A，用来抵消芯片发热和缓存带来的偏差。

只有分数高出 0.25 分，而且两种顺序下 5 次重复至少赢 4 次，才替换 K。没通过的版本也不白跑，它改了什么、在每个输入上快了还是慢了，都写进 M。

卡住的时候，控制器会从 M 里调出相关证据，围绕数据放在哪、任务怎么分、计算怎么排、流水线怎么衔接，重新规划，而不是盲目乱改。

外循环跨任务。它把做完的优化记录，提炼成简短的条件规则，格式是，看到什么情况，就做什么，再加上例外。

比如有一条规则说，换一种新的数据布局，如果需要预处理，先把两次扫描和多出来的一次启动的成本算清楚，再决定换不换。

第一代策略 P1，是从空白策略 P0 出发，在 ArgMax、Softmax 和 UnsortedSegmentSum 三个开发用的算子上各跑 4 次，提炼出来的，一共 16 条规则，然后冻结，拿去用在没见过的算子上。

递归体现在下一步。拿 P1 收集到的同一份新经验，作者让同一个更新器跑两次，一次从 P1 出发，叫继承，一次从 P0 出发，叫从头重写。模型、prompt 格式、更新预算、规则长度上限都一样，只差起点。

还有一个公平性设计。比较的时候，学习策略花掉的 token 要从一开始就算进总预算，P1 大约是 1600 万，下一代策略是 4800 万。

### 实验和效果

实验都在一种专用的 AI 加速器上做，写的是原生 C++ kernel，主实验用的大模型是 GPT-6.1 Sol，开高推理强度。

第一组是同预算对比，算子是 QuantMatmul，也就是量化矩阵乘法。对手是两个编程 Agent 基线，一个是持续运行的 Codex CLI 会话，一个是原生的 goal 自主优化循环。

结果在表 4。在每个基线自己花掉的预算之内，而且已经扣掉了 1600 万的学习成本，RSI-Kernel 比 Codex CLI 高 3.01 分，比 goal 循环高 4.07 分，两种计时顺序下 5 次全胜。

作者给的原因之一是，状态简洁，不用重放越来越长的对话，同样的预算能验证两倍多的候选版本，比如 9000 万 token 以内，是 35 个对 15 个。

消融实验把规则的作用单独拿出来。在 Fused Add-Norm-Quant 这个算子上，同样的控制器、同样的预算，P1 比空白的 P0 高 4.27 分。P0 在第 13 个版本之后，剩下 51 个候选再没进步，P1 的第一个候选就超过了 P0 的最好成绩。

控制器本身也有作用。同样用 P0，保留证据并重新规划的完整控制器，比每次从头写高 2.26 分，比只保留最好代码高 2.45 分。

第二组看加长搜索。在 4 比特权重的矩阵乘法上，作者把搜索从 64 个版本拉长到 500 个。

这张图就是完整的轨迹。中间有一段 94 个版本的停滞，直到 v278，把权重留在片上，不再经过全局内存中转，才突破。

最终，v500 对比 v64 提高了 10.19 分，几何平均加速 2.42 到 2.60 倍，20 个形状里 19 个变快，最多快 4.6 倍。64 版之后，一共又出现了 15 次被接受的改进。

再看规则到底帮在哪。作者把一次卡住的 QuantMatmul 搜索，从同一个检查点分成两支，两支拿到同样的 8 条事实观察，一支只有事实，另一支额外给了条件规则。

结果在表 7。有规则的一支，120 万 token 就找到第一个突破，只有事实的一支，要 750 万 token、6 个候选、25 分钟。作者称，发现成本降到了六分之一。

第三组就是递归本身。在没参与过任何开发和反馈的 DepthwiseConv2D 上，继承 P1 的下一代策略，比从头重写的高 0.60 分，搜索 token 少 14%，总 token 少 10%。

它也收敛得更快，总共 7900 万 token 时就到了最高分，从头重写的要 1.13 亿 token，而且停在更低的位置。

为什么会这样。作者检查两套规则发现，从头重写的版本只看到 QuantMatmul 的新经验，6 条提议规则全都过度贴合 INT8 矩阵乘法。继承的版本吸收了新经验，同时保留了 P1 里跨算子通用的经验，比如片上缓冲区的上限、连续向量分组。

最后是一个真实负载的案例，Kimi Delta Attention 的 kernel，这里只用了内循环。单独的算子快了 1.53 倍，再用采集到的真实服务请求回放，整个模型的 KDA 核心部分快了 1.41 到 1.51 倍，batch 16 时省下 212 毫秒，大约三分之一。

### 和以前方法的对比

和以前的方法比，这篇的区别主要在实验设计。学习成本算进预算，计时用配对的 ABBA 顺序，还有一个只改变起点的继承对照，这让递归有没有用，变成了一个能测量的数。

我的判断是，最有意思的发现是，规则比事实更值钱。同样的诊断信息，写成遇到什么就做什么的规则，找到突破的成本低了六倍，不过这只是一次分叉实验。

我的判断是，递归那一部分的证据还偏弱。正文的 0.60 分，来自两次重复里的一次，附录 H 里另一次重复，在两个留出的算子上，继承反而低了 4.26 分和 5.28 分。

### 局限

作者自己写的局限是，高预算的搜索很贵，所以受控实验只在一种加速器上做，每个留出任务只有一到两次策略构建的重复。

他们也承认，随机性会带来轮次间的差异，怎么让下一代策略的构建更稳定，还是个没解决的问题。还要补充两点，论文没有把它们列为局限，和外部 Agent 的比较只在 QuantMatmul 一个算子上做，论文也没有写这是哪一款加速器。

### 未来方向

作者说，下一步是降低更新器的方差，在不同架构的加速器上，验证更深的递归，也就是从 P1 到 P2，再到 P3。

我的判断是，这篇论文的价值，在于把递归自我改进从一句口号，拆成了一个能做对照实验的问题。目前的结论是，规则能带着走，继承在一半的重复里有效。要说递归能稳定地一代比一代强，还需要更多重复和更多硬件来证明。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Meituan's LongCat team and Imperial College London. It's called Understanding the "Recursive" in Recursive Self-Improvement, with the subtitle Lessons from Automated Kernel Optimization.

The question behind recursive self-improvement, or RSI, is whether experience can improve not just the thing you're working on, but the optimizer that decides what to try next, and then help that optimizer build a better successor. The testbed here is kernel optimization on an AI accelerator. A kernel is the low-level code that actually runs on the chip, a matrix multiply for example.

### Problem

Getting a kernel to compute the right answer is only the start. Making it fast means navigating tiling, where data lives in the memory hierarchy, synchronization and scheduling, and the right answers depend heavily on the hardware.

The authors observe that strong coding agents make fast early progress, then get stuck in local optima well below what the hardware can do.

They call the cause structural inertia. Once an agent settles on a convenient code skeleton, later edits just tune tile sizes and buffers, while the real bottleneck, like reloading the same operand or synchronizing too coarsely, stays untouched.

So the research question is this. Can optimization experience produce faster kernels, and also improve the optimizer that picks future experiments, and then help that learned optimizer build a stronger successor?

### Prior work

There are several existing ways to make agents learn from experience. Self-Refine critiques and revises an output on the same task. Reflexion keeps verbal reflections in memory across attempts. GEPA evolves prompts from execution traces. KernelFoundry co-evolves kernels and meta-prompts.

More ambitious work, like Automated Design of Agentic Systems, the Darwin Gödel Machine and HyperAgents, explores agents that modify their own programs.

What the authors want to add is a controlled test. Given the same new experience and the same compute, does inheriting what the previous generation learned actually help? They call this cross-generation policy inheritance.

### Key idea

The key idea is to keep three things separate. First, the best kernel that has passed verification so far, called K. Second, mechanism evidence, called M, which records what each attempt changed, which hardware mechanism it targeted, and how it did on every input, including the failures. Third, a frozen search policy, called P, which is a set of conditional rules.

That way code, diagnostics and experience stop being mixed together in one long transcript. Once experience is written down as rules, it can travel to operators the system has never seen, and it can seed the next generation of the policy.

### Method

There are two loops. The inner loop searches within one task. At each step it hands K, M, P and the operator spec to the model, which proposes a new version.

Each new version is compiled on the device, checked in FP64 precision across twenty input shapes, and then timed against the current best in a paired A, B, B, A order, which cancels out thermal drift and caching effects.

A version replaces K only if it gains more than a quarter of a point and wins at least four of five repeats in both orders. Rejected versions aren't wasted. What they changed and whether each input got faster or slower all goes into M.

When the search stalls, the controller pulls the relevant evidence out of M and replans around where data lives, who owns which work, how compute is laid out, and how pipeline stages hand off, instead of making unguided edits.

The outer loop works across tasks. It distills finished optimization histories into short conditional rules: when you see this condition, take this action, with exceptions.

One example rule says that if a new data layout needs preprocessing, price both scans and the extra kernel launch before adopting it.

The first-generation policy, P1, starts from a blank policy, P0. It's distilled from four attempts on each of three development operators, ArgMax, Softmax and UnsortedSegmentSum. The result is sixteen rules, which are frozen and then used on operators the system hasn't seen.

The recursion comes next. Using the same new experience collected under P1, the authors run the same updater twice. Once starting from P1, which they call inheritance, and once starting from P0, a rewrite from scratch. The model, prompt schema, update budget and rule-length cap are identical. Only the starting point differs.

There's also a fairness rule. In every comparison, the tokens spent learning a policy are charged to the total budget up front. That's about sixteen million for P1 and forty-eight million for the next generation.

### Results

All experiments run on one dedicated AI accelerator, writing native C++ kernels, and the main model is GPT-6.1 Sol at high reasoning effort.

The first test is an equal-budget comparison on QuantMatmul, a quantized matrix multiply. The opponents are two coding-agent baselines: a persistent Codex CLI session, and a native goal-driven optimization loop.

The results are in Table 4. Within each baseline's own spend, and after paying the sixteen-million-token learning cost, RSI-Kernel beats Codex CLI by three point zero one points and the goal loop by four point zero seven, winning five out of five paired trials in both timing orders.

One reason the authors give is that compact state means no replaying an ever-growing transcript, so the same budget verifies more than twice as many candidates. Within ninety million tokens, that's thirty-five versus fifteen.

The ablations isolate what the rules contribute. On an operator called Fused Add-Norm-Quant, with the same controller and budget, P1 beats the blank P0 by four point two seven points. P0 stopped improving after version thirteen for its remaining fifty-one candidates, while P1's very first candidate beat P0's best.

The controller matters on its own too. Using P0, the full controller that keeps evidence and replans beats starting fresh every time by two point two six points, and beats keeping only the best code by two point four five.

The second test is a longer search. On a 4-bit weight matrix multiply, the authors extend the search from sixty-four versions to five hundred.

This figure is the full trajectory. In the middle there's a ninety-four-version plateau, broken only at version two seventy-eight, which keeps the weights resident on chip instead of staging them through global memory.

In the end, version five hundred beats version sixty-four by ten point one nine points, a geometric-mean speedup of two point four two to two point six times, with nineteen of twenty shapes faster and the best one up to four point six times. Fifteen accepted improvements came after version sixty-four.

So where exactly do rules help? The authors take a stalled QuantMatmul search and fork it at the same checkpoint into two branches. Both get the same eight factual observations. One gets only the facts. The other also gets conditional rules.

The results are in Table 7. The rule-guided branch finds its first breakthrough after one point two million tokens. The facts-only branch needs seven and a half million tokens, six candidates and twenty-five minutes. The authors describe this as a sixfold cut in discovery cost.

The third test is the recursion itself. On DepthwiseConv2D, an operator kept out of all development and feedback, the successor that inherited P1 beats the rewrite from scratch by zero point six points, with fourteen percent fewer search tokens and ten percent fewer tokens overall.

It also converges faster, peaking at seventy-nine million total tokens, while the rewrite needs a hundred and thirteen million and plateaus lower.

Why? Looking at the two rule sets, the authors found that the rewrite, seeing only the new QuantMatmul experience, had all six of its proposal rules overfit to INT8 matrix-multiply shapes. The inherited policy absorbed the new lessons but kept P1's general cross-operator priors, like on-chip buffer limits and contiguous vector grouping.

Finally, a real-workload case study on Kimi Delta Attention kernels, using only the inner loop. The standalone operator gets one point five three times faster, and replayed on captured serving requests, the model's full KDA core gets one point four one to one point five one times faster, saving two hundred twelve milliseconds, about a third, at batch size sixteen.

### Comparison

Compared with earlier work, what's different here is mainly the experimental design. Learning costs are charged to the budget, timing uses paired A B B A runs, and there's an inheritance control where only the starting point changes. That turns "does recursion help" into something you can measure.

My read is that the most interesting finding is that rules are worth more than facts. The same diagnosis, written as "when you see this, do that", made finding a breakthrough six times cheaper, though that comes from a single fork experiment.

My read is that the evidence for the recursive part is still thin. The zero point six point gain in the main text comes from one of two replicates. In Appendix H, the other replicate shows inheritance doing worse on both held-out operators, by four point two six and five point two eight points.

### Limitations

The authors' own limitation is cost. High-budget searches are expensive, so the controlled experiments use one accelerator family, with only one or two policy-construction replicates per held-out task.

They also acknowledge run-to-run variance, and making successor construction stable is still an open problem. Two more points the paper doesn't list as limitations: the comparison against outside agents covers only one operator, QuantMatmul, and the paper doesn't say which accelerator it used.

### Future work

Next, the authors want to reduce updater variance and test deeper recursion, from P1 to P2 to P3, across different accelerator architectures.

My read is that the paper's value is turning recursive self-improvement from a slogan into something you can run controlled experiments on. Right now the answer is that rules transfer, and inheritance helped in half of the replicate runs. Showing that each generation reliably beats the last will take more replicates and more hardware.

That's today's Daily Frontier Papers. The paper is linked in the description.

