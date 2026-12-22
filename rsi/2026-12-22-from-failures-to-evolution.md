# From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

**模型不动Agent自己变强**

- 论文 Paper: [arXiv 2612.33053](https://arxiv.org/abs/2612.33053)
- 单位 Affiliation: 浙江大学 · 西湖大学 · 美团 · 中国科学院大学
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-22
- 视频 Videos: [YouTube 中文](https://youtu.be/4eHe6pXpzXA) · [YouTube English](https://youtu.be/uCZjwGkIJDA) · [B站](https://www.bilibili.com/video/BV1VQUkzEEkx)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇浙江大学、西湖大学、美团和中国科学院大学的论文，题目叫 From Failures to Evolution，从失败到进化，讲的是怎么让 Agent 的 harness 自己进化。

这篇属于 RSI，也就是递归自我改进。不过这里被改进的不是模型权重，模型全程不动，被一轮一轮改写的，是模型外面那一层。

### 问题

先解释一下 harness。一个 Agent 好不好用，不只看模型会不会推理，还要看模型外面那套系统，怎么管理上下文，给它哪些工具，按什么策略执行。这一整套，就叫 harness。

harness 的差别其实很大。论文图 1 里，同一个 GPT-5，在 SWE-bench Verified 这个修真实代码问题的基准上，只给一个命令行的最简 harness，成功率是 61.4%，换成人工设计的 OpenCode，是 68.5%。

所以问题是，能不能让 Agent 根据自己的失败，自动把 harness 改好，改完再跑，跑完再改，一轮一轮往上走。

### 以前的方法

已经有不少工作在做 harness 的自动进化。这篇主要对比的是 AHE，它从执行轨迹里提取结构化的证据，去改系统提示词、工具、中间件和记忆。

另一类是基于经验的方法，比如 ReasoningBank 和 ACE。它们不改工具，而是把成功和失败的经验总结成策略，或者整理成上下文手册，再交回给模型。

作者认为，这些方法缺了中间一层。它们看到一个问题，就直接对应成一处具体修改，没有把应该改变什么行为，和用 harness 怎么实现这个改变，分开来处理。

### 核心想法

论文的核心想法，是在失败证据和具体修改之间，加一层东西，叫行为准则，英文是 behavioral rubric。方法因此叫 RHE，准则引导的 harness 进化。

论文举了一个例子。Agent 改完代码，回归测试没过，它不改相关代码，也不查原因，就一遍一遍重跑同一个测试。具体怎么修可以有很多办法，但背后的要求只有一条，重试必须有理由，要么代码有了实质改动，要么诊断有了进展。

一条准则要写清楚三件事，希望的行为是什么，什么情况下适用，边界在哪里，再附上支撑它的执行证据。它不规定怎么实现，所以同一条准则，可以落到工具、提示词、记忆这些不同的地方。

### 方法

整个流程看这张图。第一步，用当前的 harness 跑任务，再诊断轨迹里出了什么问题。

图里的例子是，一次大范围搜索返回了很长的结果，被截断以后，相关的匹配看不到了。抽象出来的准则是，让大输出保持可控，同时保留查看相关细节的途径，适用于工具返回太长、没法全部放进上下文的时候，边界是短的返回保持不变。

第二步是查经验。每条新准则会拿去和记忆里的历史准则算相似度，取最像的三条，连同它们关联的执行证据、以前的实现方式和当时的评测结果，一起交给编辑器参考。

第三步是修改。每一轮有两个编辑器，结构编辑器改能执行的部分，比如工具和中间件，指导编辑器改系统提示词和 Agent 的记忆。如果两处修改互补，又不冲突，还会再合成一个组合版本。

论文举的例子是，一条要求重复操作前先验证的准则，可以做成一个监控执行的中间件，也可以做成一段提示，让 Agent 在重试之前，先确认相关的状态有没有变化。

最后是挑选。候选版本在进化用的任务上各跑一次，分数最高的留下，作为下一轮的起点，如果都没有变好，就保留当前版本。新的证据、准则和实现，都写回记忆。

这就是递归的部分。改好的 harness 是下一轮的起点，下一轮再从它的失败里找新的准则，主实验一共跑十轮。

### 实验和效果

先看设置。两个基准，SWE-bench Verified 是修真实代码仓库的问题，AppWorld 是在模拟的应用里完成长流程任务。三个模型，GPT-5、GLM-5 和 MiniMax-M2.5，模型权重全程不变。

所有方法都从同一个最简 harness 出发，SWE-bench 上只有一个命令行，AppWorld 上只有一个执行代码的工具。题目分成两部分，比如 SWE-bench 的 500 题，150 题用来进化，另外 350 题只在最后测试时用。

主结果在表 1。两个基准、三个模型，一共六组，RHE 相对初始 harness 的总成功率提升，在每一组都是几种方法里最大的。

举几个数字。GPT-5 在 SWE-bench 上，总成功率从 61.4% 提到 68.67%，AHE 是 65%。GLM-5 在 AppWorld 上，从 75% 提到 92.22%，AHE 是 88.33%。

再看进化时完全没见过的测试题。GLM-5 在 SWE-bench 上，测试部分从 71.9% 提到 76.67%，而 AHE 是 71.05%，比初始版本还低一点。

回到图 1，还有一个对比。RHE 从最简 harness 自动进化出来的结果，已经和人工设计的 harness 差不多，GPT-5 上 RHE 是 68.67%，OpenCode 是 68.5%，GLM-5 上 RHE 是 76.73%，OpenHands 是 76.5%。

进化过程看图 3，用的是 MiniMax-M2.5。RHE 在第 4 轮到了 77.33%，AHE 在第 5 轮到了 75.33%，之后的轮次都没有再超过。图上标了 RHE 四次提升各自对应的准则，比如第一次是，要验证报告里的那个失败本身，只跑相关测试是不够的，对应的修改是一个叫 verification discovery 的工具。

消融实验在表 2，同样是 MiniMax-M2.5。不用准则，直接根据轨迹去改，总成功率 73.91%。加上准则，但不用记忆，是 75.31%。完整的 RHE 是 75.82%，而且达到最好成绩的轮次，中位数从第 6 轮提前到了第 4 轮。

表 3 看修改的范围。只改提示词和记忆，是 74.47%，只改工具这类结构部分，是 75.2%，两种都允许，是 75.82%，最高。

再看成本。在 SWE-bench 上跑满十轮，RHE 一共用了大约 25.7 亿 token，比 AHE 的 23.8 亿多，绝大部分花在评测候选版本上。作者又把两边都限制在 24 亿 token 以内，这时 RHE 的测试成功率是 74.95%，AHE 是 73.05%。

### 和以前方法的对比

最能体现准则价值的，是跨环境迁移，在表 4。作者把在 SWE-bench 上攒下的 40 条准则拿到 AppWorld 上用，只迁移准则本身，不带任何代码、轨迹和具体修改。

结果是，人按事先定好的标准挑出 6 条，测试成功率从不导入时的 60.49% 提到 61.6%，让 MiniMax-M2.5 当裁判挑出 8 条，是 61.11%。但如果 40 条全部导入，反而降到 59.26%，比不导入还低。

作者还把准则迁移到 SWE-Bench Pro，用的是不同的代码仓库，测试部分一共 80 题，成功率从不导入的 55% 到导入后的 56.25%。

我的判断是，和 AHE 这类直接改 harness 的方法比，RHE 多了一层可以复用、也可以迁移的中间表示，这是它真正的新东西。但在这几组带进化的实验里，迁移带来的增益只有一个百分点左右，而且要先筛选，全部导入反而有害，说明这些准则还不是拿来就能用的通用知识。

我的判断是，还要注意提升很不均匀。MiniMax-M2.5 在 SWE-bench 的测试部分，只从 74% 提到 75.14%，而 GPT-5 提了 7 个点左右。为什么差这么多，论文没有分析。

### 局限

论文没有单独的局限章节，但在伦理声明里提醒，进化出来的 harness 即使提高了 benchmark 分数，也可能带来意料之外的行为，而且实验都在基准环境里做，不能说明在生产环境里是安全的。

作者建议，涉及敏感代码或数据时，要保护好存下来的执行证据，生成的 harness 修改要先在沙箱里评测，再经过人工审核，才能部署。

从实验本身看，生成的准则里，只有 37% 到 44% 最后变成了具体修改，其余的没有落地。

另外，主表的误差范围，反映的是同一个进化结果评测三次的波动，不是重新进化一次的波动。消融和迁移实验用的才是三次独立进化。

### 未来方向

作者在结论里说，harness 进化是提升 Agent 能力的一条补充路线，靠可复用的行为抽象持续改进，不需要改动底层模型。

我的判断是，这篇的价值，在于把自我改进里最容易失控的一步，也就是看到失败就直接改代码，拆成了先写下想要什么行为，再决定怎么实现。准则是人能读懂的文字，这对审核一个会自己改自己的系统，也是好事。

我的判断是，接下来值得看两点，一是准则越攒越多以后，挑哪些来用会不会变成瓶颈，二是这种 harness 层面的自我改进，能不能和改模型权重的方法叠加，论文提到的 Co-Harness，就在研究 harness 和模型参数的联合优化。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Zhejiang University, Westlake University, Meituan and the University of the Chinese Academy of Sciences. It's called From Failures to Evolution, and it's about getting an agent's harness to evolve on its own.

This one is about RSI, recursive self-improvement. But the thing being improved isn't the model's weights. The model stays frozen the whole time. What gets rewritten, round after round, is the layer around it.

### Problem

Quick definition first. How good an agent is depends on more than the model's reasoning. It also depends on the system wrapped around the model: how it manages context, which tools it gets, and what execution strategy it follows. That whole wrapper is the harness.

And the harness matters a lot. In the paper's Figure 1, the same GPT-5 on SWE-bench Verified, a benchmark of real code fixes, solves sixty-one point four percent with a bare harness that only has a shell. With OpenCode, a human-designed harness, it gets sixty-eight point five.

So the question is whether an agent can improve its own harness from its own failures. Run, fix the harness, run again, fix again, and keep climbing.

### Prior work

Plenty of work already evolves harnesses automatically. The main comparison here is AHE, which pulls structured evidence out of execution traces and edits system prompts, tools, middleware and memory.

The other family is experience-based. ReasoningBank and ACE don't touch tools. They distill successes and failures into strategies, or into a context playbook, and hand that back to the model.

The authors argue both families skip a layer. They map an observed problem straight onto a concrete edit, without separating what behavior should change from how the harness should make that change.

### Key idea

The key idea is to put a layer between the failure evidence and the edit. They call it a behavioral rubric, and the method is RHE, rubric-guided harness evolution.

Here's the paper's example. The agent edits some code, a regression test fails, and instead of changing the code or investigating, it just reruns the same test again and again. There are many ways to fix that. But the underlying requirement is one sentence: a retry has to be justified, either by a meaningful change or by diagnostic progress.

A rubric spells out three things: the desired behavior, the context where it applies, and its boundaries, plus the execution evidence behind it. It doesn't say how to implement anything. So one rubric can land in a tool, a prompt, or memory.

### Method

Here's the whole loop. Step one: run the current harness on tasks, then diagnose what went wrong in the traces.

The figure's example is a broad search that returned a long result, and truncation hid the relevant matches. The rubric it becomes: keep large outputs manageable while preserving access to the relevant details, applying when tool responses are too large to include in full, with the boundary that short responses stay unchanged.

Step two is recall. Each new rubric is compared against past rubrics in memory by similarity. The top three come back, along with their linked evidence, the ways they were implemented before, and how those implementations scored. All of that goes to the editors as reference.

Step three is editing. Each round has two editors. A structural editor changes executable parts like tools and middleware. A guidance editor changes the system prompt and the agent's memory. If the two edits complement each other and don't conflict, they're also merged into a combined candidate.

The paper's example: a rubric that says verify before repeating an action could become middleware that monitors execution, or it could become guidance telling the agent to check whether the relevant state actually changed before retrying.

Finally, selection. Each candidate runs once on the evolution tasks, and the best one becomes the next starting point. If nothing improves, the current harness stays. New evidence, rubrics and implementations all go back into memory.

That's where the recursion is. The improved harness starts the next round, the next round mines its failures for new rubrics, and the main experiments run ten rounds.

### Results

The setup. Two benchmarks: SWE-bench Verified, fixing issues in real code repositories, and AppWorld, long multi-step tasks inside simulated apps. Three models: GPT-5, GLM-5 and MiniMax-M2.5, with weights fixed throughout.

Every method starts from the same bare harness: one shell on SWE-bench, one code-execution tool on AppWorld. Tasks are split in two. For SWE-bench's five hundred tasks, one hundred fifty drive the evolution, and the other three hundred fifty are only used for the final test.

The main results are in Table 1. Across two benchmarks and three models, six settings in all, RHE has the largest gain in overall success over the starting harness in every one.

Some numbers. GPT-5 on SWE-bench goes from sixty-one point four to sixty-eight point six seven percent overall, where AHE reaches sixty-five. GLM-5 on AppWorld goes from seventy-five to ninety-two point two two, where AHE reaches eighty-eight point three three.

Now the held-out tasks, the ones evolution never saw. GLM-5 on SWE-bench goes from seventy-one point nine to seventy-six point six seven percent. AHE lands at seventy-one point zero five, slightly below where it started.

Back to Figure 1 for one more comparison. RHE's harnesses, evolved from the bare starting point, end up about level with human-designed ones. On GPT-5, RHE scores sixty-eight point six seven and OpenCode sixty-eight point five. On GLM-5, RHE scores seventy-six point seven three and OpenHands seventy-six point five.

Figure 3 shows the evolution itself, with MiniMax-M2.5. RHE reaches seventy-seven point three three percent at round four. AHE reaches seventy-five point three three at round five. Neither beats its best in later rounds. The figure labels the rubric behind each of RHE's four gains. The first one says validate the reported failure, because related tests alone are insufficient, and the edit it produced was a tool called verification discovery.

Ablations are in Table 2, also on MiniMax-M2.5. Editing straight from the traces, with no rubrics, gets seventy-three point nine one percent overall. Adding rubrics but no memory gets seventy-five point three one. Full RHE gets seventy-five point eight two, and the median round where it hits its best moves from six to four.

Table 3 varies what the editors may change. Prompts and memory only: seventy-four point four seven. Structural parts like tools only: seventy-five point two. Both: seventy-five point eight two, the best.

Then cost. Ten rounds on SWE-bench took RHE about two point five seven billion tokens, more than AHE's two point three eight billion, and almost all of it goes to evaluating candidates. With both methods capped at two point four billion tokens, RHE scores seventy-four point nine five percent on held-out tasks and AHE seventy-three point zero five.

### Comparison

The strongest case for rubrics is transfer across environments, in Table 4. The authors take the forty rubrics learned on SWE-bench and use them on AppWorld. Only the rubrics move. No code, no traces, no edits.

Six rubrics picked by humans against criteria fixed in advance lift held-out success from sixty point four nine percent, with no imports, to sixty-one point six. Eight picked by MiniMax-M2.5 as a judge reach sixty-one point one one. But importing all forty drops it to fifty-nine point two six, below importing nothing.

They also transfer rubrics to SWE-Bench Pro, on different repositories, with eighty held-out tasks. Success goes from fifty-five percent without imported rubrics to fifty-six point two five with them.

My read is that, compared with methods like AHE that edit the harness directly, the genuinely new thing here is a reusable, transferable middle layer. But in these evolution runs, transfer buys about one point, it needs screening first, and importing everything hurts. So these rubrics aren't yet general knowledge you can just plug in.

My read is also that the gains are uneven. MiniMax-M2.5 on SWE-bench held-out tasks only moves from seventy-four to seventy-five point one four, while GPT-5 gains about seven points. The paper doesn't analyze why.

### Limitations

There's no separate limitations section, but the ethics statement warns that an evolved harness can introduce unintended behavior even when it raises benchmark scores, and that benchmark experiments don't establish safety in production.

The authors recommend protecting stored execution evidence when sensitive code or data is involved, and putting generated harness changes through sandboxed evaluation and human review before deployment.

From the experiments themselves: only thirty-seven to forty-four percent of generated rubrics ever turned into a concrete edit.

Also, the spread reported in the main table comes from evaluating one evolved harness three times, not from evolving it again. The ablations and transfer experiments are the ones that use three independent evolution runs.

### Future work

In their conclusion, the authors frame harness evolution as a complementary path to better agents: continual improvement through reusable behavioral abstractions, without modifying the underlying model.

My read is that the value of this paper is splitting the riskiest step in self-improvement, seeing a failure and directly rewriting code, into two steps: first write down the behavior you want, then decide how to implement it. Rubrics are plain text a person can read, which helps if you need to audit a system that rewrites itself.

My read on what to watch next: first, whether choosing which rubrics to use becomes the bottleneck as the library grows, and second, whether harness-level self-improvement stacks with methods that change model weights. Co-Harness, which the paper cites, already looks at optimizing the harness and model parameters jointly.

That's today's Daily Frontier Papers. The paper is linked in the description.

