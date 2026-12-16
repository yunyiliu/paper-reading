# OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics

**AI Agent做物理研究30道题超越已有结果**

- 论文 Paper: [arXiv 2612.18501](https://arxiv.org/abs/2612.18501)
- 单位 Affiliation: 约翰斯·霍普金斯大学等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-16
- 视频 Videos: [YouTube 中文](https://youtu.be/vmBFzgdk5Q4) · [YouTube English](https://youtu.be/35RCTzrnNN0) · [B站](https://www.bilibili.com/video/BV1EpmUzBEc5)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇约翰斯·霍普金斯大学牵头，联合多所高校和几十位物理学家完成的论文，名字叫 OpenPhysics-Bench。

它问的问题很直接，AI Agent 自己做研究，能不能在物理学的开放问题上，做出可以验证的新进展。

### 问题

难点在于，开放问题本来就没有标准答案。最优解是多少，没人知道，那 Agent 交上来一个结果，你怎么判断它算不算进步。

好在物理里有不少问题，虽然很难解，但进展本身可以用计算来检验。比如一个更低的能量，一个更紧的上下界，或者一个机器能检查的证明。

### 以前的方法

以前的 Agent 评测，大多从写代码开始，后来扩展到更复杂的任务，比如机器学习研究、复现科学结果、专业工作流程。

科研方面，FrontierPhysics 和 Terminal-Bench-Science 这类基准，已经开始评测完整的科研流程。最近还有一个方向更进一步，在数学、机器学习和理论科学的开放问题上，看 Agent 能不能推进已有的知识。

这篇论文，是把这条线系统地扩展到物理学。

### 核心想法

核心想法是，每道题先选一个已有的科学结果，作为衡量进展的起点，叫研究参考点，在评测开始前就冻结。然后用一个程序化的验证器，判断 Agent 交上来的东西有没有超过它。

进展分五级，就是这张图。L0 是交了合法结果，L1 是达到基本水平，L2 是追平已有结果，L3 是超过已有结果，L4 是达到专家事先定下的进阶目标。对应的分数上限，分别是 10、15、20、50 和 100 分。

所以在开放题上，拿到 20 分以上，就意味着比参考点更好了。

### 方法

题库一共 50 道题，覆盖量子信息、凝聚态、经典力学等七个物理子领域，其中 41 道是开放问题，另外 9 道是复现已有结果。

验证方式看题目来定，有精确算术、严格的区间算术、SAT 证明、Lean 4 的形式化证明，也有独立的数值重算。验证器同时也是 Agent 的研究工具，它可以拿来检验自己的结果，反复改进。

举个例子，图 4 这道题，要确定一种量子纠错码的码距，也就是最小的非平凡逻辑算符有多重。文献冻结的时候，只知道码距在 16 到 24 之间。

Agent 要做的，是构造出一个重 24 的逻辑算符，确认上界，再用 SAT 求解器生成机器可以检查的证明，把下界也抬到 24。结果有四次独立运行，把码距确定为正好 24，超过了 L4 的要求。

为了防止题目出错或者被钻空子，作者做了三层检查。43 位领域专家审了题目、参考点和验证标准，写了 95 份正式审稿报告。对抗测试准备了 1482 个用例，其中 1066 个是故意构造的无效或对抗性提交。最后还要审查 Agent 的研究轨迹，看它怎么用文献和工具，有没有遵守题目约束，有没有动验证器。

这些检查确实抓到过问题。附录里有一道费米子编码题，要求每个费米子模式用尽量少的量子比特。第一版验证器下，有 12 次运行做到了每个模式不到 2 个量子比特，其中 5 次拿到 L4。

但专家指出，物理上该看的是哈密顿量里实际的项，这 12 个结果的跃迁项，要同时作用在 7 个量子比特上，已发表的方案只要 4 个。规则改了以后全部重跑，没有一次低于 2 个，不过 2 本身也比已发表的 2.5 个少了百分之二十。

### 实验和效果

实验设置。作者测了 20 种模型加 harness 的组合，harness 就是包在模型外面、让它能干活的那套工具，比如 Codex CLI、Claude Code。每道题给六小时、8 个 CPU 核、30 GB 内存，可以上网搜索，总共 1200 次自主研究运行。

总分在图 5。第一名是 GPT-6.2 Astra，50.9 分，接下来是 GPT-6.2 Sol，46.8 分，和 Claude Fable 5.2，45.9 分。前十名都来自 OpenAI、Anthropic 和 Google，分数都在 30 以上，其余的都低于 28 分。

最重要的结果是，把所有配置加在一起，41 道开放题里，有 30 道被 Agent 超过了已有结果，有 12 道达到了专家设定的进阶目标。

时间上，看领先的六个配置，大部分进展发生在前两个小时。有 150 个模型和题目的组合，在至少一半的运行里超过了参考点，这些组合里，百分之七十八是在第一个小时内第一次超过的。作者的解读是，尽早找对研究方向特别关键。

成本上，花得多不一定分高，两者只是中等相关。GPT-6.2 Sol 每道题大约花 28.72 美元，拿到 46.8 分，差不多是第一名三分之一的成本。而且没有任何一个 Agent，能在每题 12 美元以内拿到 25 分以上。

再按任务类型看，图 7。证明类和可认证计算类的任务，Agent 超过参考点的比例是百分之五十四和百分之五十八。需要构造新东西或者做优化的任务，只有百分之三十七左右，优化题达到进阶目标的只有百分之七点三。

作者据此认为，现在的 Agent 更擅长把问题做严格，比如把数值上的观察变成证明，而不太擅长找出全新的构型。

那这些超过参考点的结果，算不算真正的物理新发现。作者把提交合并成 45 个研究结果，由另外的 AI Agent 独立复核，再加专家评审，确认了 38 个，和文献比对后，35 个是新的。

举几个例子。第一个是球体堆积。2007 年有人猜想，严格阻塞的等大球堆积，最低密度大约是 0.4937。一个 Agent 构造出每个晶胞 134 个球、密度只有 0.2516 的周期堆积，远低于这个猜想值，严格阻塞在周期格子和测试过的超胞上得到了认证。

第二个是三体问题。2013 年用数值模拟发现了一批周期轨道，Agent 给出了计算机辅助的存在性证明，其中包括 2014 年被认为数值上不可靠的全部六条轨道。

第三个和麦克斯韦有关。他猜想 n 个点电荷产生的平衡点，最多是 n 减 1 的平方个。一个 Agent 把五个相等的正电荷摆成三角双锥，得到至少 18 个平衡点，超过了猜想的 16 个，全部用区间算术严格认证。论文也说明，不等电荷早就有更多平衡点的例子，这次是把反例推广到了等量电荷。

第四个是量子纠错码表。Agent 把一张公开码表里 20 个格子的最小距离下界，各提高了 1，其中 19 个是新的，有 7 个正好碰到已知上界，也就是确定了最优码距。

### 和以前方法的对比

和同类工作比，数学上已经有 FrontierMath 开放问题集这类评测。这篇的区别是专门做物理，每题有冻结的参考点和分级里程碑，还对产出的科学结果单独做核查。

不同 Agent 之间，研究风格也很不一样，看图 8。同一道量子码的题，Claude Opus 5.5 主要用保持对称性的模拟退火，改进了 13 个格子。GPT-6.2 Astra 还尝试了代数对称和厄米构造，改进了 20 个。Kimi K3.1 Pro 尝试了很多已知的码族，最后追平了参考点，没有改进。

我的判断是，这篇最有价值的地方不是排行榜，而是这套做法本身。冻结参考点，加上程序化验证，让开放问题也能打分，而且评测过程顺带就产出了新结果。

我的判断是，排行榜要谨慎看。除了两个配置跑了三次，其余每道题只跑一次，而且模型和 harness 是绑在一起测的。表 4 里第一名 50.9 分的置信区间是 43.6 到 58.5，和第二、第三名的区间是重叠的，所以前几名之间差几分，我不会看得太重。

### 局限

论文没有单独的局限章节，但正文和附录里自己披露了几件事，值得注意。

第一，验证器只能检查写下来的标准。费米子编码那道题说明，标准和物理目标一旦有偏差，Agent 就会用上这个空隙，最后是靠专家才发现的。对抗测试也记录了 3 次错误放行。

第二，新颖性判断也会出错。四个电荷那个结果，起初算作新发现，后来审稿发现早有预印本给出过同样的数，被改判为独立的重新发现。三体问题里那条候选的新轨道，存在性认证了，但新颖性还没有确认。

第三，所谓独立复核，是由另一个 AI Agent 用另写的代码重新检查，专家评审也允许借助 AI。另外，35 个新结果里，有 19 个来自同一张量子码表。

第四，范围只限于能用计算验证的问题。实验物理，还有让 Agent 自己提出问题，都不在这次评测里。

### 未来方向

作者希望把它做成一个持续扩充的基准，和物理学家一起加入新的开放问题，随着纪录被刷新，更新参考点。基准、评测框架、专家审稿报告，还有全部 1200 条研究轨迹，论文说都会公开。

作者认为，下一代研究 Agent 要攻克的，是尽早找对研究方向，以及更有效的构造和优化策略。

我的判断是，这篇说明 Agent 已经能在一部分物理问题上做出真实的贡献，尤其是把已有结果做严格。但这些题是专门挑出来、能被程序验证的，离自己提出好问题、做实验，还有很长的路。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by Johns Hopkins University, with several other universities and dozens of physicists, and it's called OpenPhysics-Bench.

Its question is blunt. Can an AI agent, doing research on its own, make progress on open problems in physics that someone can actually verify?

### Problem

The hard part is that open problems don't come with answer keys. Nobody knows the optimal solution, so when an agent hands something in, how do you tell whether it's progress?

The good news is that many physics problems, however hard to solve, have progress you can check by computation. A lower energy, a tighter bound, or a proof a machine can check.

### Prior work

Agent benchmarks started with software engineering, then moved on to harder work: machine learning research, reproducing scientific results, professional workflows.

In science, benchmarks like FrontierPhysics and Terminal-Bench-Science already test end-to-end research workflows. And a newer line of work goes further, asking whether agents can push known results forward on open problems in mathematics, machine learning and theoretical science.

This paper takes that idea and applies it systematically to physics.

### Key idea

The key idea: for each task, pick an established scientific result as the starting line, called the research reference, and freeze it before evaluation starts. Then a programmatic verifier checks whether what the agent submits goes beyond it.

Progress comes in five levels, shown here. L0 is a valid submission, L1 reaches a baseline, L2 matches the existing result, L3 beats it, and L4 hits an advance target set by experts in advance. The score caps are ten, fifteen, twenty, fifty and one hundred points.

So on an open task, anything above twenty points means the agent did better than the reference.

### Method

There are fifty tasks across seven areas of physics, including quantum information, condensed matter and classical dynamics. Forty-one are open problems, and nine are reproductions of known results.

Verification depends on the task: exact arithmetic, rigorous interval arithmetic, SAT proofs, formal proofs in Lean 4, or independent numerical recomputation. The verifier is also a research tool, so the agent can test its own work and keep refining it.

Here's an example from Figure 4. The task is to pin down the distance of a quantum error-correcting code, meaning the weight of its smallest nontrivial logical operator. When the literature was frozen, it was only known to lie between sixteen and twenty-four.

The agent has to build a logical operator of weight twenty-four to confirm the upper bound, then use a SAT solver to produce a machine-checkable proof that pushes the lower bound up to twenty-four as well. Four independent runs did exactly that, settling the distance at twenty-four and going past the L4 requirement.

To keep tasks from being wrong or gameable, the authors check them in three ways. Forty-three domain experts reviewed the problems, references and verification criteria, writing ninety-five formal review reports. Adversarial testing uses one thousand four hundred and eighty-two test cases, one thousand and sixty-six of them deliberately invalid or adversarial submissions. And every research trajectory is audited for how the agent used literature and tools, whether it followed the task constraints, and whether it touched the verifier.

Those checks did catch real problems. One task in the appendix asks for a fermion encoding that uses as few qubits per fermionic mode as possible. Under the first version of the verifier, twelve runs got below two qubits per mode, and five of them reached L4.

But an expert pointed out that what matters physically is the actual terms in the Hamiltonian, and in those twelve results the hopping terms acted on seven qubits, against four for the published encoding. After the rule was fixed and everything rerun, no run went below two. Still, two is twenty percent fewer than the published two and a half.

### Results

The setup. Twenty model and harness configurations, where the harness is the tooling wrapped around a model so it can work, like Codex CLI or Claude Code. Each task gets six hours, eight CPU cores, thirty gigabytes of memory and web search, for twelve hundred autonomous research runs in total.

The overall scores are in Figure 5. GPT-6.2 Astra leads with fifty point nine, followed by GPT-6.2 Sol at forty-six point eight and Claude Fable 5.2 at forty-five point nine. The top ten all come from OpenAI, Anthropic and Google, all above thirty, and everything else scores below twenty-eight.

The headline result: across all configurations, agents beat the existing result on thirty of the forty-one open problems, and reached the expert-set advance target on twelve.

On timing, for the six leading configurations, most progress happens in the first two hours. Across them, one hundred and fifty model and task pairs beat the reference in at least half their runs, and seventy-eight percent of those first did it within the first hour. The authors read this as a sign that finding a productive direction early matters a lot.

On cost, spending more doesn't reliably buy a higher score; the two are only moderately correlated. GPT-6.2 Sol scores forty-six point eight at about twenty-eight dollars seventy-two per task, roughly a third of the leader's cost. And no agent scores twenty-five or more for under twelve dollars per task.

Now by task type, in Figure 7. On proof tasks and certified computation tasks, agents beat the reference fifty-four and fifty-eight percent of the time. On tasks that need a new construction or an optimization, it's only around thirty-seven percent, and just seven point three percent of optimization evaluations reach the advance target.

The authors take this to mean today's agents are better at making things rigorous, like turning numerical observations into proofs, than at finding genuinely new configurations.

So are these improvements real new physics? The authors merged submissions into forty-five research results, had separate AI agents re-check them independently, added expert review, and confirmed thirty-eight. After comparing with the literature, thirty-five are new.

A few examples. The first is sphere packing. In 2007, a conjecture put the lowest density of a strictly jammed packing of identical spheres at about zero point four nine three seven. One agent built a periodic packing with one hundred and thirty-four spheres per cell at a density of just zero point two five one six, far below that, with strict jamming certified on the period lattice and the supercells tested.

The second is the three-body problem. A family of periodic orbits was found by numerical simulation in 2013, and agents produced computer-assisted existence proofs, including for all six orbits that a 2014 study had flagged as numerically unreliable.

The third goes back to Maxwell, who conjectured that n point charges create at most n minus one squared equilibrium points. One agent arranged five equal positive charges as a triangular bipyramid and got at least eighteen equilibria, beating the conjectured sixteen, all certified with interval arithmetic. The paper notes that larger counts were already known for unequal charges; this extends the violation to equal ones.

The fourth is a public table of quantum error-correcting codes. Agents raised the lower bound on minimum distance by one in twenty entries, nineteen of them new, and in seven the new bound meets the known upper bound, which settles the optimal distance.

### Comparison

Against related work: mathematics already has evaluations like FrontierMath's open problems set. What's different here is the focus on physics, a frozen reference and graded milestones for every task, and a separate check on the scientific results that come out.

The agents also research in very different styles, as Figure 8 shows. On the same quantum code task, Claude Opus 5.5 leans on symmetry-preserving simulated annealing and improves thirteen entries. GPT-6.2 Astra also tries algebraic symmetry and Hermitian constructions, and improves twenty. Kimi K3.1 Pro explores many known code families and ends up matching the reference without improving it.

My read is that the most valuable part isn't the leaderboard, it's the method. A frozen reference plus programmatic verification makes open problems scorable, and running the benchmark produced new results along the way.

My read is also that the leaderboard deserves caution. Apart from two configurations that ran three times, every task was run once, and models were tested bundled with their harnesses. In Table 4, the leader's fifty point nine has a confidence interval of forty-three point six to fifty-eight point five, overlapping second and third place, so I wouldn't read much into a few points between the top models.

### Limitations

The paper has no dedicated limitations section, but its main text and appendix disclose several things worth knowing.

First, a verifier only checks the rule as written. The fermion encoding task shows that when the rule drifts from the physics, agents will use the gap, and it took an expert to notice. Adversarial testing also logged three false acceptances.

Second, novelty calls can be wrong. A four-charge result was first counted as new, until review found earlier preprints with the same count, and it was reclassified as an independent rediscovery. And the candidate new three-body orbit has a certified existence proof, but its novelty is still unconfirmed.

Third, the independent re-check is done by another AI agent with separately written code, and expert reviewers were allowed AI assistance. Also, nineteen of the thirty-five new results come from a single quantum code table.

Fourth, the scope is limited to problems a computer can verify. Experimental physics, and having agents pose their own problems, are outside this evaluation.

### Future work

The authors want this to be a continually growing benchmark, adding open problems with physicists and updating references as records fall. The paper says the benchmark, the evaluation framework, the expert review reports and all twelve hundred research trajectories are released.

They see two challenges for the next research agents: finding productive directions early, and better strategies for construction and optimization.

My read: this paper shows agents can already make real contributions on some physics problems, especially making known results rigorous. But these problems were chosen because a program can check them, and that's a long way from posing good questions or running experiments.

That's today's Daily Frontier Papers. The paper is linked in the description.

