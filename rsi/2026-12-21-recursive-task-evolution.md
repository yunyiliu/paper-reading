# Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents

**模型的错题变成下一轮考题**

- 论文 Paper: [arXiv 2612.10994](https://arxiv.org/abs/2612.10994)
- 单位 Affiliation: 华为诺亚方舟实验室、2012 Labs
- 方向 Direction: RSI
- 讲解日期 Covered: 2026-12-21
- 视频 Videos: [YouTube 中文](https://youtu.be/kbwEur2DJFY) · [YouTube English](https://youtu.be/0t4ig3i6Q2g) · [B站](https://www.bilibili.com/video/BV1cuSwzUEed)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇华为诺亚方舟实验室和 2012 Labs 基础模型部的论文，叫 Recursive Task Evolution，简称 RTE，讲的是怎么给终端 Agent 出练习题。

它放在 RSI，也就是递归自我改进这个方向，因为出什么题，是由正在训练的模型自己的做题记录决定的。模型训练完，换成新模型再去做题，它暴露出来的新弱点，又决定下一批题。

### 问题

先说背景。终端 Agent，就是在命令行里自己敲命令、改文件、跑程序的模型。训练它需要大量能执行、能自动判分的任务，所以大家都在批量造任务，叫环境扩展。

问题在于，哪些题有用，跟学生是谁有关。论文引用的例子是，用同一份 TMax 示范数据做微调，Qwen3-8B 的平均分涨了，Qwen3.5-9B 的反而降了。而且学生在进步，有用的练习也可能跟着变。

还有一个问题。示范数据里，老师走的都是成功的路线，可学生自己犯错之后，会走到一些示范里从来没出现过的状态，它就缺少接下来怎么继续、怎么补救的例子。

### 以前的方法

以前的方法里，Nemotron-Terminal 和 TMax 按预先定义的技能和领域类别批量生成任务，RST 会递归地改写已经验证过的任务。

也有方法参考做题结果，比如 CalibForge 和 Envs-FORGE 用解题的成败来调难度，Terminal-Universe 从 Agent 的交互记录里重建工作区，再出新题。

这张表是作者整理的对比。按这张表，以前没有哪个方法同时做到，按学生的错误挑技能，从学生走到的状态开新题，让新题继续当下一轮的母题。RTE 六项全勾，当然这是作者自己的整理。

### 核心想法

核心想法一句话，让学生在已有任务上的尝试，决定下一批题该考什么、从哪里开始。具体有两个操作，都借用了嫁接这个比喻。

第一个叫技能嫁接。学生在某道题上反复漏掉或用错一个操作，就把这个操作嫁接到另一道题里，让它成为必须做对的一步。第二个叫状态嫁接，从学生做题过程中走到的某个中间状态出发，直接开一道新题。

这张图是论文举的两个例子。第一个，学生算消息认证码，也就是 MAC 的时候，如果拿到 Base64 编码的密钥却不解码，RTE 就给另一道题加上编码过的输入，不解码就算不对。第二个，学生运行脚本时遇到 Permission denied，新题就从这个报错之后开始，示范怎么修好权限、再跑成功。

### 方法

再看整个流程，这张图是总览。每一轮，正在训练的模型，论文叫 learner，也就是学生，和一个固定的 solver，也就是出示范的老师模型，一起去做候选池里的题。

然后一个叫 Reviewer 的审查角色挑母题，规则是，学生的通过率低于一半，而老师至少做对过一次。也就是挑学生还不稳、但确实做得出来的题。

Reviewer 还会翻看学生的做题记录，把反复漏掉或用错的操作记进共享的技能库，并标出值得重来的决策点，比如发现了线索却没追下去，或者留下了必须修的错误。

接下来造新题，这件事本身也被做成了一个终端任务。Task Architect 写新题的公开说明，规定环境要怎么改。Environment Builder 在命令行里真的去改文件、搭环境。另一个 Verifier Author 单独写判分测试。

关键是，写测试的 Agent 看不到目标技能、出题人私下的设计理由和任何参考答案，只能按公开要求写测试，测的是题目要求的结果，而不是出题人心里的那种解法。

造好的题还要过关，环境要能搭起来，声明的初始条件要成立，原封不动地提交必须判为不通过。只有过关的新题，才能在下一轮当母题，这是任务层面的递归。

状态嫁接是这样做的。RTE 把学生的操作重放到被标记的那一步，恢复当时的文件、依赖和服务，把之前的历史压缩成摘要交给老师。新题有三种，接着做完原任务，先修一个故障再继续，或者在这个状态上加新要求。

附录里有个例子。任务要求清理两个配置文件里的重复行，再按键合并。学生在临时副本上去重，合并也对，但原始文件没清就交卷了，判分不通过。新题从这个状态开始，老师接着修好原始文件，判分通过。

递归体现在两层。同一代里，学生的权重不变，新题一轮接一轮地造。每一代结束，用到目前为止积累的所有合格示范，按同一套配方做监督微调，得到新学生，下一代出什么题，就由新学生的做题记录来决定。

实验里一共跑了两代，每代造两轮题，技能库有 517 个技能。种子题来自 TerminalWorld 和 Terminal-Lego 两个现成任务集，以及程序生成和按技能合成的任务。

### 实验和效果

实验用的基座是 Qwen3.5-27B，在两种嫁接造出的题目的示范上做监督微调，然后在 Terminal-Bench 2.1 的全部 89 个任务上评测，每个任务跑 4 次。

主结果在表 2。基座模型的 pass@1 是 42.70%，训练后的 RTE-27B 是 62.64%，涨了将近 20 个百分点。pass@4，也就是 4 次里至少成功一次，从 61.80% 到 76.40%。一共只用了 5.8k 条审过的轨迹。

同样以 Qwen3.5-27B 为基座，作者自己评测的 RST-27B 是 48.31% 和 59.55%，它的微调数据大约 10.8k 条。表里其他方法的分数，有的是引用来的，基座模型和 Agent 框架也不完全一样，直接比要小心。

按任务看，89 个任务里，RTE-27B 的 pass@4 比基座高的有 23 个，低的只有 1 个，RST-27B 是高 8 个、低 7 个。在另一组逐任务对比里，还有 13 个任务，基座 4 次全失败，RTE-27B 4 次之内做成了。

再看两代各贡献了多少，这是表 6。第一代，由基座模型的做题记录指导出题，训练后到 49.16%。第二代，由第一代模型的记录指导，训练后到 62.64%。5.8k 条轨迹里，大约 2300 条来自第二代造的题。

一个例子是 CompCert 任务。RTE-27B 四次运行，每次都去测自己编出的编译器能不能链接程序，基座模型只有一次这么做。论文把它和训练里一道嫁接了链接步骤的题放在一起展示。

题目的多样性方面，每种方法随机抽大约 200 道题，RTE 平均覆盖 147 个不同技能，TMax 是 84 个，RST 是 76 个，FACET 是 47 个。只算少见技能的话，RTE 是 150 个，RST、TMax 和 FACET 分别是 25、26 和 14 个。不过附录写明，前一组比较里 RTE 的题，取自一批专门按技能范围挑出来的题。

判分测试也抽查了，每种方法 8 道题，看能否既接受合法的另类解法，又拒绝违反要求的解法。RTE 有 7 道两样都做对，TMax 是 5 道，RST 是 2 道，样本很小，只能看个方向。

造题成本也不低。和作者复现的 Nemotron-Terminal 比，两边都用 GLM-5.2 造题，RTE 的构建成功率是 73.0%，对方是 54.9%。但每个案例的输入 token，RTE 是 222.0k，对方只有 10.6k，高了大约 20 倍。

### 和以前方法的对比

这个成功率拆开看，有 85 个种子，对方一次都没搭起来，RTE 在这上面的 255 个请求里成了 174 个。剩下 201 个种子上，RTE 是 75.0%，对方是 78.1%，反而略低。如果把空的或者像是崩溃的判分输出也算失败，RTE 的总成功率降到 66.0%。

目标技能的审计也值得一看。作者抽查了 40 道第二轮的 RTE 题，只有 10 道，也就是 25.0%，真正做到了公开说明要求这个技能、环境支持它、判分也检查了它的结果。TMax 是 21.6%，差 3.4 个百分点，但 95% 置信区间从负 10.8 到 18.1，跨过了零。

我的判断是，这篇最有价值的地方，不是又多了一条造题流水线，而是把造题放进了训练循环里，用学生真实犯的错和真实走到的状态来出题。两代的结果也显示，换上新学生之后，第二代还能继续往上涨。

我的判断是，弱点也要说清楚。第一，示范全部来自一个固定的老师模型，论文没写是哪个模型，提升里有多少来自老师的示范、多少来自出题方式，分不开。第二，第二代用的是累积数据，数据更多了，论文没有在同样数据量下对比不按学生出题的做法，也没有单独去掉某一种嫁接的消融。

我的判断是，第三，和最强的系统还有明显差距。图 1 里，好几个大得多的模型在 88.2% 到 90.6% 之间，不过作者也注明，各家的评测设置不一样。所以 RTE 说明的是，一个 27B 的模型，用更对路的练习题能涨很多，而不是已经追上了前沿。

### 局限

作者自己写的局限只有一条。初始种子池只来自有限的几类终端任务，它决定了第一轮 Reviewer 能看到哪些错误，种子的选择会在后面几代持续产生多大影响，还是一个开放问题。

附录里还有一处要注意。判分抽查里，有 3 道 RTE 题的判分连正确的参考答案都拒绝了，原因是测试用的数据前后不一致，或者判分要求了公开说明里没写的东西。

### 未来方向

论文最后说，把造题当成学习循环的一部分，而不是训练前的预处理，RTE 指向一种递归自我改进，每一代终端 Agent 学会诊断自己的技能短板，再把诊断变成下一代的训练题。

我的判断是，按 RSI 的标准看，现在这个循环里，诊断弱点的是外部的 Reviewer，写示范的是固定的老师，学生只贡献做题记录，所以它更像一套围着学生转的自适应课程。值得看的下一步，是让学生自己承担诊断和出题，以及跑更多代之后，提升会不会停下来。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Huawei Noah's Ark Lab and the foundation model department at 2012 Labs. It's called Recursive Task Evolution, or RTE, and it's about how to write practice problems for terminal agents.

It sits in our recursive self-improvement track because the model being trained shapes what gets built next. Its own attempts pick the next batch of tasks. After training, the new model takes those tasks, and the new weaknesses it shows pick the batch after that.

### Problem

Some background first. A terminal agent is a model that works in a command line: it types commands, edits files and runs programs to finish a task. Training one takes a lot of executable tasks with automatic grading, so people scale up environments, which means generating tasks in bulk.

The trouble is that which tasks help depends on who is learning. The paper cites a case where the same TMax demonstrations raised Qwen3-8B's mean score and lowered Qwen3.5-9B's. And as the learner improves, the useful practice may move too.

There's a second gap. Demonstrations show a teacher taking a successful path. But once the learner makes its own mistakes, it lands in states the demonstrations never visit, and it has no examples of how to carry on or recover from there.

### Prior work

Earlier pipelines come in a few flavors. Nemotron-Terminal adapts existing problems into terminal tasks and also combines predefined skills into new ones, and TMax builds on its domain and skill categories. RST recursively rewrites tasks that have already been verified.

Some methods do look at solver results. CalibForge and Envs-FORGE use which solvers succeed, or pass rates, to tune difficulty. Terminal-Universe rebuilds workspaces from recorded agent interactions and writes new tasks inside them.

Here is the authors' own comparison table. By their accounting, no earlier method does all three of these at once: pick skills from the learner's errors, start new tasks from states the learner reached, and let new tasks become parents in later rounds. RTE checks all six boxes. Keep in mind the authors built this table.

### Key idea

The key idea fits in one line: let the learner's attempts on existing tasks decide what the next tasks should require and where they should start. There are two operations, both named after grafting.

The first is skill grafting. If the learner keeps missing or misusing an operation on one task, that operation gets grafted into a different task as a step it must get right. The second is state grafting: take an intermediate state the learner reached and start a new task right there.

This figure shows the paper's two examples. In the first, if a learner computing a message authentication code, a MAC, uses a Base64-encoded key without decoding it, RTE adds encoded input to another task, so skipping the decode gives the wrong answer. In the second, the learner runs a script and hits Permission denied, and the new task starts just after that error, with a demonstration that fixes the permission and reruns it.

### Method

Now the whole loop, shown in this overview. Each round, the model being trained, the learner, and a fixed solver, the teacher that produces demonstrations, both attempt the tasks in the candidate pool.

A role called the Reviewer then picks parent tasks. The rule: the learner passes less than half the time, and the solver passes at least once. In other words, tasks the learner hasn't nailed but that are actually solvable.

The Reviewer also reads the learner's attempts and records operations it keeps missing or misusing, like skipping a recovery step or leaving out a needed check, in a shared skill library. It also flags decision points worth revisiting, for example where the learner found a lead and dropped it, or left an error that has to be fixed.

Building a new task is itself treated as a terminal task. A Task Architect writes the public instruction and says how the environment should change. An Environment Builder actually edits files and sets things up in a terminal. A separate Verifier Author writes the grading tests.

The important part is that the test writer never sees the target skill, the Architect's private rationale, or any solution. It writes tests from the public requirements only. So the tests check what the task asks for, not the particular solution the task designer had in mind.

A new task then has to pass gates. The environment must build, the declared starting conditions must hold, and an unmodified submission must fail. Only tasks that pass can become parents in the next round. That's the recursion at the task level.

State grafting works like this. RTE replays the learner's actions up to the flagged step and restores the files, dependencies and running services from that moment. It compacts the earlier history into a summary for the solver. The new task takes one of three forms: finish the original job, diagnose and repair a fault first, or add new requirements on top of that state.

The appendix has a worked case. The task asks the agent to clean duplicate lines out of two config files, then join them on shared keys. The learner deduplicated temporary copies and got a correct join, but left the duplicates in the original files and submitted, so it failed. The new task starts from that state, and the solver repairs the originals and passes.

The recursion has two levels. Within a generation, the learner's weights stay fixed while tasks are built round after round. At the end of each generation, all accepted demonstrations so far go into supervised fine-tuning with the same recipe, giving a new learner. The new learner's attempts then decide what the next generation builds.

In the experiments, each generation ran two rounds of construction, and there were two generations. The skill library holds five hundred seventeen skills and one thousand six hundred ninety-seven passage cards. Seed tasks come from two existing task sets, TerminalWorld and Terminal-Lego, plus procedurally generated and skill-based tasks.

### Results

The base model is Qwen3.5-27B, fine-tuned on demonstrations from tasks built by the two grafting operators, then evaluated on all eighty-nine tasks of Terminal-Bench 2.1, four runs per task.

Main results are in Table 2. The base model's pass at one is forty-two point seven percent. The trained RTE-27B reaches sixty-two point six four, almost twenty points higher. Pass at four, meaning at least one success in four tries, goes from sixty-one point eight to seventy-six point four. That took only five point eight thousand reviewed trajectories.

On the same Qwen3.5-27B base, RST-27B, which the authors evaluated themselves, scores forty-eight point three one and fifty-nine point five five, trained on about ten point eight thousand examples. Several other numbers in the table are cited from elsewhere, with different base models and agent scaffolds, so compare those with care.

Task by task, RTE-27B's pass at four beats the base on twenty-three of the eighty-nine tasks and falls behind on one, while RST-27B is eight better and seven worse. In a separate task-level comparison, there are thirteen tasks where all four base attempts failed and RTE-27B succeeded within four.

How much did each generation add? That's Table 6. Generation one, guided by the base model's attempts, lands at forty-nine point one six. Generation two, guided by the generation-one model, lands at sixty-two point six four. About two thousand three hundred of the five point eight thousand trajectories came from tasks built in generation two.

One concrete case is the CompCert task. In all four of its runs, RTE-27B tested whether the compiler it built could actually link a program. The base model did that in only one run. The paper shows this next to a training task where a linking step was grafted onto a toolchain install.

On task diversity, with about two hundred tasks sampled per method, RTE covers one hundred forty-seven distinct skills on average, against eighty-four for TMax, seventy-six for RST and forty-seven for FACET. Counting only rare skills, RTE covers one hundred fifty, against twenty-five for RST, twenty-six for TMax and fourteen for FACET. Though the appendix notes that the RTE tasks in the first comparison were drawn from a set selected to represent a range of skills.

The graders were probed too, eight tasks per method: does the test accept a valid alternative solution and reject one that breaks a requirement? RTE got both right on seven of eight, TMax on five, RST on two. That's a tiny sample, so read it as a direction.

Construction isn't cheap. Against the authors' reproduction of Nemotron-Terminal, both using GLM-5.2 to build tasks, RTE's construction success rate is seventy-three percent versus fifty-four point nine. But RTE uses two hundred twenty-two thousand input tokens per case, against ten point six thousand, roughly twenty times more.

### Comparison

Break that success rate down, though. On eighty-five seeds the reproduction never got a working build, and RTE passed on one hundred seventy-four of the two hundred fifty-five requests there. On the other two hundred one seeds, RTE is at seventy-five percent and the reproduction at seventy-eight point one, slightly ahead. And if you count empty or crash-like grader output as failures, RTE's overall rate drops to sixty-six percent.

The target-skill audit is worth a look as well. Of forty sampled second-round RTE tasks, only ten, twenty-five percent, truly required the target skill in the instructions, supported it in the environment, and checked its outcome in the tests. TMax scored twenty-one point six. The gap is three point four points, but the ninety-five percent interval runs from minus ten point eight to eighteen point one, so it crosses zero.

My read is that the real contribution isn't one more task pipeline. It's putting task construction inside the training loop, so the tasks come from the learner's actual mistakes and the states it actually reaches. And the two-generation result shows that after swapping in the new learner, the second generation kept climbing.

My read is that the weak spots need saying plainly. First, every demonstration comes from one fixed solver, and the paper doesn't say which model that is, so you can't separate how much of the gain comes from the solver's demonstrations and how much from the way tasks are chosen. Second, generation two trains on accumulated data, so it simply has more of it. There's no comparison against non-learner-guided tasks at the same data size, and no ablation that removes skill grafting or state grafting on its own.

My read is that, third, there's still a clear gap to the strongest systems. In Figure 1, several much larger models sit between eighty-eight point two and ninety point six percent, though the authors note that evaluation settings differ. So RTE shows that a twenty-seven-billion-parameter model gains a lot from better-targeted practice, not that it has caught the frontier.

### Limitations

The authors list one limitation. The initial seed pool came from a limited set of terminal tasks, which shapes which errors the Reviewer can see in the first round. How strongly that seed choice keeps steering later generations is still open.

One more thing from the appendix. In the grader probes, three RTE tasks had graders that rejected even the correct reference solution, because of inconsistent test fixtures or requirements that weren't in the public instructions.

### Future work

The paper closes by saying that treating task construction as part of the learning loop, rather than a preprocessing step, points toward a form of recursive self-improvement, where each generation of terminal agent learns to diagnose its own skill gaps and turns that diagnosis into training tasks for the next.

My read is that, by the standard of recursive self-improvement, the diagnosis in this loop is still done by an outside Reviewer, the demonstrations come from a fixed solver, and the learner only contributes its attempts. So today it's closer to an adaptive curriculum built around the learner. The next things to watch are whether the learner can take over diagnosis and task writing itself, and whether the gains flatten out after more generations.

That's today's Daily Frontier Papers. The paper is linked in the description.

