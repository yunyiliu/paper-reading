# Endogenous Forgetting in RL Post-Training

**模型边学新题边忘旧题**

- 论文 Paper: [arXiv 2611.35529](https://arxiv.org/abs/2611.35529)
- 单位 Affiliation: 纽约大学 · 微软纽约研究院
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-04
- 视频 Videos: [YouTube 中文](https://youtu.be/pG84yPmyinI) · [YouTube English](https://youtu.be/m1yJyf8vOVs) · [B站](https://www.bilibili.com/video/BV1qPkxz9EMN)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇纽约大学和微软纽约研究院的论文，题目是 Endogenous Forgetting in RL Post-Training，意思是，强化学习后训练里的内生遗忘。

它讲的是一个很多人可能见过、但说不清的现象，模型在强化学习里一边学会新题，一边悄悄忘掉已经会的题。作者给的补救办法很简单，把以前做对的答案存起来，训练时再拿出来练。

### 问题

先说背景。现在提升大模型的推理能力，常用的办法是强化学习，比如 GRPO。给一道题，让模型生成一组回答，用验证器判断对错，答对的概率往上推，答错的往下压。

这里有个细节。GRPO 看的是组内的相对好坏，如果一组回答全对，或者全错，组内没有差别，这道题就不产生任何训练信号。

所以，即使题库是固定的，每一步都是随机抽题，真正推动模型更新的那些题，也是由模型当前的水平决定的。模型变了，哪些题有信号就变了，同一道题上它生成的答案也变了。作者把这叫做内生课程，endogenous curriculum，也就是说，课程表是模型自己排出来的。

这会带来两种后果。轻的是，已经学会的题慢慢滑落，在学会和忘掉之间来回摆动，浪费训练。重的是，模型漂得太远，连偶尔做对一次都做不到了，而强化学习要靠采样到正确答案才能学，采不到，这个能力就回不来了。作者把这两种情况统称为内生遗忘。

### 以前的方法

遗忘这个词并不新。持续学习领域早就研究过灾难性遗忘，说的是模型按顺序学几个任务，学新任务的时候，把旧任务忘了。

但作者强调，那是外部造成的，是人给了一个变化的任务序列。这里的情况更隐蔽，数据集是固定的，抽题也是独立同分布的，遗忘却是训练算法自己引起的。

另一条相关的研究发现，强化学习之后，pass@1 上去了，但 k 很大的时候，pass@k 反而不比基础模型高。pass@k 就是采样 k 次，只要有一次对就算对，k 大的时候，衡量的是模型能解出的题有多广，也就是覆盖面。

问题在于，平均 pass@1 只是一个总数，它会把一部分题在变差、另一部分题在变好的情况混在一起。

### 核心想法

这篇论文的核心想法有两层。第一层是度量。把每道题的表现拆成两部分，一部分叫 attained gain，已达成的提升，就是这道题到目前为止的最好成绩，减去最初的成绩。另一部分叫 unrecovered loss，未恢复的损失，就是历史最好成绩，减去当前成绩。

两者相减，正好等于平均 pass@1 的净变化。这样一来，总分在涨的同时，背后藏着多少遗忘，就能看出来了。

第二层是补救。既然遗忘来自训练分布的漂移，那就把模型以前做对的回答存进一个回放缓冲区，训练时混进来一起练，这叫成功轨迹回放。

### 方法

先看作者怎么证明，遗忘确实来自这个内生课程。他们做了一个对照实验，把一次 GRPO 训练里所有优势为正的回答收集起来，也就是在有对有错的组里答对的那些回答。然后从同一个基础模型出发，用这些回答做监督微调，只过一遍数据。

一组按这些回答在强化学习里出现的先后顺序训练，叫 Ordered SFT，相当于保留了内生课程。另一组把同样的数据随机打乱，叫 Shuffled SFT。数据一样，超参数一样，唯一的区别是顺序，所以差异只能来自顺序本身。

实验覆盖三类有标准答案的推理任务，骑士与无赖逻辑谜题、竞赛数学和编程，模型是 Qwen2.5-3B、Llama3.2-3B-Instruct 和 Qwen3-1.7B-Base。

补救方法也很简单，在强化学习原本的目标之外，加一项回放目标，从缓冲区里抽出以前答对的回答，提高模型生成它的概率。这一项的权重，作者在所有设置里都设成 0.1。

作者特别指出，这是普通的最大似然监督，不是离策略的策略梯度，所以不需要对旧数据做重要性加权，避开了高方差的梯度。

抽哪些题来回放也有讲究。简单题答对的回答多，缓冲区里简单题容易占比过高，所以作者优先回放通过率低的题，用的是这道题最近一次被抽到时，那一组回答的通过率。

但这个通过率只在题目被重新抽到时才更新，一道题可能被反复选中。所以又加了一个冷却机制，一道题刚被回放，权重降到 0，然后在一个 epoch 的步数里，线性恢复到 1。

### 实验和效果

先看对照实验，结果在表 1。按顺序训练的版本，在全部六组设置里，已达成的提升都更高，但未恢复的损失也更大，最终 pass@1 在六组里有四组更低。

举个例子，Llama3.2-3B-Instruct 做编程，按顺序训练，未恢复损失是 12.4 个百分点，打乱后只有 4.3。只升不降的题，占比从 30.7% 提到了 46.6%。

作者还以 Llama 做编程为例，直接看了模型在旧数据上的损失。按顺序训练时，新数据拟合得差不多，但在已经训练过的旧答案上，损失先是走平，然后慢慢回升，等于把学过的答案又忘了。

在这个监督微调实验里加上回放，六组设置的未恢复损失全部下降，效果和打乱顺序类似。

再看真正的强化学习，结果在表 3。除了前面三类任务，又加了一个字母算式谜题，还在数学上用了更大的 Qwen3-8B-Base。和标准 GRPO 相比，回放在八组设置里有七组降低了未恢复损失。例外是字母算式，作者的解释是，标准方法在那里很早就停止学习了，所以遗忘也少。论文的总结是，回放的 pass@1 持平或更高，pass@64 全部更高。

最明显的是 Qwen3-8B-Base 做数学，未恢复损失从 17.5 降到 4.5，pass@1 从 34.4 提到 41.3。

pass@64 的差别更大。在数学和编程上，标准强化学习让 pass@1 上去了，但 pass@64 掉到了基础模型以下。比如 Qwen2.5-3B 做数学，基础模型是 63.6，标准训练后是 54.0，加了回放是 62.7，覆盖面基本守住了。

最戏剧性的是字母算式谜题。标准强化学习在 150 步之内就基本不再进步，原因是模型忘掉了做过的题，采不到正确答案，有训练信号的题的比例很快掉到零。加了回放，这个比例维持在更高的水平，最终测试 pass@1 是 58.6%，标准方法是 31.8%。

回放还带来效率上的好处。在骑士与无赖谜题上，回放达到标准方法最终 pass@1 的时间，早了大约 3300 步，快了约 1.7 倍，达到它最终 pass@64 的时间，早了大约 5500 步，快了约 3.2 倍。

在数学上，作者还把学习率扫了一个十倍的范围。标准方法在两个最大的学习率上训练崩溃，加 KL 正则也不能稳定地避免崩溃，回放则一直保持稳定。

### 和以前方法的对比

和常见的 KL 正则比。KL 正则是把模型拉向初始模型，所以它只能保住基础模型本来就会的东西，强化学习中途新学会的，它管不到。

实验也符合这个分析。在数学上，KL 正则压低了提升，未恢复损失还比回放大。在编程上，基础模型的 pass@64 本来就接近饱和，强的 KL 正则能保住大部分覆盖面，但代价是明显压低了提升。

另一种思路是改进优势的基线，用这道题历史上的奖励来估计，减少全对或全错带来的零信号。作者在编程上试了，pass@1 有提升，但未恢复损失明显更多，pass@64 也低于回放。作者的解释是，改基线并不能直接保护以前答对的回答。

我的判断是，这篇最有价值的，不是回放这个技巧本身，回放在强化学习里早就有，论文也引用了用回放保留稀有成功的类似工作。真正有用的是那套拆分指标，它让你看到总分底下发生了什么。

我的判断是，也要看清它的弱点。在数学和编程的六组设置里，回放的 pass@1 变化从负 0.9 到正 6.9 不等，有三组在 1 个百分点以内，主要收益在 pass@64 上。另外，论文没有和其他回放方法正面比较，只比了 KL 正则和历史基线。

### 局限

作者自己写的局限有两条。第一，回放只是一种缓解办法，不一定是最好的。比如按每道题被忘掉了多少来优先回放，可能更对症，但缓冲区里的通过率只在重新抽到时才更新，容易过时，这还需要进一步研究。

第二，模型最大只到 8B。作者认为更大的模型不会消除这个机制，但容量更大，参数之间的干扰可能更小，严重程度会变，而更大模型的长时间训练超出了他们的算力预算。

还要注意实验条件。任务都是可以自动验证对错的推理题，奖励只有对和错两种，算法是去掉了标准差归一化和 KL 项的一个 GRPO 变体。其他算法只在附录里讨论，没有做实验。

### 未来方向

作者列了几个方向。弄清楚哪些题最容易被忘掉，设计更有针对性的回放采样，把持续强化学习里的其他方法搬过来，以及在更大的模型上验证。

作者在引言里的建议是，像回放这样针对内生遗忘的干预，值得作为长时间强化学习训练的默认组件来考虑。

我的判断是，对正在做长时间 RL 训练的团队，这篇最直接的用处是，除了看平均分，也去记录每道题的历史最好成绩和当前成绩，算一下未恢复损失。如果总分在涨，这个数也在涨，说明模型在拆东墙补西墙，加一个回放缓冲区的成本很低，值得一试。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from New York University and Microsoft Research in New York, and it's called Endogenous Forgetting in RL Post-Training.

It's about something many people who train models have probably seen without having a name for it. During reinforcement learning, a model picks up new problems while quietly losing ones it already solved. The fix the authors propose is simple: keep the answers the model got right, and keep training on them.

### Problem

Some background first. The standard way to boost a language model's reasoning today is reinforcement learning, for example GRPO. You give the model a problem, it writes a group of answers, a verifier marks each one right or wrong, and the model is pushed toward the right ones and away from the wrong ones.

Here's the detail that matters. GRPO scores answers relative to the rest of their group. If every answer in a group is right, or every one is wrong, there's no difference inside the group, and that problem produces no training signal at all.

So even with a fixed problem set and problems sampled at random every step, which problems actually move the model depends on the model's current skill. As the model changes, the set of problems that carry signal changes, and so do the answers it writes for any one problem. The authors call this an endogenous curriculum. The model is writing its own syllabus.

That has two consequences. The mild one is that problems the model has mastered slowly slip, bouncing between learned and unlearned, which wastes training. The severe one is that the model drifts so far it can't produce a correct answer even occasionally. Reinforcement learning only learns from correct samples it actually draws, so that skill never comes back. The authors call both of these endogenous forgetting.

### Prior work

Forgetting itself isn't a new idea. Continual learning has studied catastrophic forgetting for decades: train a model on tasks in sequence, and the new task overwrites the old one.

But the authors point out that's an external effect. Someone handed the model a changing sequence of tasks. What they study is subtler. The dataset is fixed, problems are drawn independently from the same distribution, and the forgetting is caused by the training algorithm itself.

A related line of work found that after reinforcement learning, pass at one goes up, but pass at k for large k fails to beat the base model. Pass at k means you sample k answers and count the problem solved if any one is right. For large k it measures coverage, how many different problems the model can solve at all.

The trouble is that average pass at one is a single number. It blends together the problems getting worse with the problems getting better.

### Key idea

The core idea has two parts. The first is a measurement. For each problem, the authors split performance into attained gain, which is the best score the problem has reached so far minus its starting score, and unrecovered loss, which is that best score so far minus the current score.

Subtract one from the other and you get exactly the net change in average pass at one. So when the headline number rises, you can now see how much forgetting is hiding underneath.

The second part is the fix. If forgetting comes from the training distribution drifting, store the model's past correct answers in a replay buffer and mix them back into training. They call it successful-trajectory replay.

### Method

First, how do they show the forgetting really comes from this curriculum? With a controlled experiment. They collect every positive-advantage answer from a GRPO run, meaning the correct answers from groups that had both right and wrong ones. Then, starting from the same base model, they fine-tune on those answers with plain supervised learning, in a single pass.

One version trains on the answers in the order they appeared during reinforcement learning. That's ordered SFT, and it keeps the curriculum. The other shuffles the exact same data. Same data, same hyperparameters, only the order differs, so any gap comes from the order alone.

The experiments cover three kinds of reasoning tasks with checkable answers: knights and knaves logic puzzles, competition math, and coding. The models are Qwen two point five three B, Llama three point two three B Instruct, and Qwen three one point seven B Base.

The fix itself is simple too: on top of the usual reinforcement learning objective, they add a replay term that draws past correct answers from the buffer and raises the model's probability of producing them. They set that term's weight to zero point one in every setting.

The authors stress that this is ordinary maximum-likelihood supervision, not an off-policy policy gradient. That means no importance weighting on stale data, and none of the high-variance gradients that come with it.

Which problems to replay also matters. Easy problems produce lots of correct answers, so they'd be overrepresented in the buffer. Instead, the authors favor problems with a low pass rate, using the pass rate of that problem's group the last time it was sampled.

But that pass rate only updates when the problem is sampled again, so the same problem could get picked over and over. So they add a cooldown. Right after a problem is replayed, its weight drops to zero, then climbs back linearly to one over the number of steps in one epoch.

### Results

Start with the controlled experiment, in Table one. The ordered version reaches a higher attained gain in all six settings, but also a larger unrecovered loss, and its final pass at one is lower in four of the six.

One example: Llama three point two three B Instruct on coding. Ordered training ends with twelve point four points of unrecovered loss. Shuffled ends with four point three. The share of problems that only ever improved goes from thirty point seven percent to forty-six point six.

They also looked directly at the loss on old data, for Llama on coding. In ordered training, the fit to new data is about the same, but the loss on answers it has already trained on flattens out and then creeps back up. It's forgetting what it was taught.

Adding replay to this supervised experiment lowers unrecovered loss in all six settings, much like shuffling does.

Now real reinforcement learning, in Table three. On top of the three tasks, they add cryptarithm puzzles, and a bigger model, Qwen three eight B Base, on math. Compared with standard GRPO, replay reduces unrecovered loss in seven of eight settings. The exception is cryptarithm, where the authors say standard training simply stopped learning early, so it had little to forget. Their summary: replay's pass at one is comparable or higher, and its pass at sixty-four is higher everywhere.

The clearest case is Qwen three eight B Base on math. Unrecovered loss drops from seventeen point five to four point five, and pass at one rises from thirty-four point four to forty-one point three.

The pass at sixty-four gap is bigger still. On math and coding, standard reinforcement learning raises pass at one but pushes pass at sixty-four below the base model. Take Qwen two point five three B on math: the base model scores sixty-three point six, standard training ends at fifty-four point zero, and replay ends at sixty-two point seven, nearly holding the line.

The most dramatic result is cryptarithm. Standard reinforcement learning stalls within a hundred and fifty steps. The model forgets problems it had solved, stops sampling correct answers for them, and the share of problems with any training signal falls quickly to zero. With replay that share stays higher, and final test pass at one is fifty-eight point six percent, against thirty-one point eight for standard training.

Replay also helps with speed. On knights and knaves, it reaches standard training's final pass at one about three thousand three hundred steps sooner, roughly one point seven times faster, and its final pass at sixty-four about five thousand five hundred steps sooner, roughly three point two times faster.

And on math, they swept the learning rate over a tenfold range. Standard training collapses at the two largest learning rates, a KL penalty doesn't reliably prevent the collapse, and replay stays stable throughout.

### Comparison

Compare that with the usual KL penalty. A KL penalty pulls the model back toward the initial model, so it can only protect what the base model already knew. Anything learned along the way during reinforcement learning, it can't protect.

The experiments match that reasoning. On math, the KL penalty holds back gains and still forgets more than replay. On coding, where the base model's pass at sixty-four is already close to saturated, a strong KL penalty keeps most of that coverage, but at the cost of much smaller gains.

Another idea is a better advantage baseline, estimating it from the problem's past rewards to cut down on zero-signal groups. The authors tried it on coding. Pass at one improves, but unrecovered loss is clearly higher, and pass at sixty-four is lower than with replay. Their explanation: changing the baseline doesn't directly protect answers the model used to get right.

My read is that the most valuable part isn't replay itself. Replay is old in reinforcement learning, and the paper cites similar work that uses it to keep rare successes. What's useful is the decomposition. It shows you what's happening underneath the headline score.

My read is also that the weaknesses are real. Across the six math and coding settings, replay's change in pass at one ranges from minus zero point nine to plus six point nine, with three of them within one point. The main payoff is in pass at sixty-four. And the paper doesn't compare head to head with other replay methods, only with the KL penalty and the historical baseline.

### Limitations

The authors list two limitations. First, replay is one mitigation, not necessarily the best. Prioritizing problems by how much they've been forgotten might target the problem more directly, but buffered pass rates only update when a problem is resampled, so they go stale. That needs more work.

Second, the models top out at eight billion parameters. The authors expect the mechanism to persist in bigger models, though more capacity may reduce interference and change how severe it is. Long training runs on bigger models were beyond their compute budget.

It's also worth noting the setup. Every task is a reasoning problem with an automatically checkable answer, the reward is simply right or wrong, and the algorithm is one GRPO variant without standard-deviation normalization or a KL term. Other algorithms are only discussed in the appendix, not tested.

### Future work

The authors point to several directions: understanding which problems are most prone to being forgotten, smarter replay sampling that targets them, borrowing other methods from continual reinforcement learning, and testing at larger scale.

Their recommendation, in the introduction, is that an intervention against endogenous forgetting, such as this replay buffer, is worth considering as a default part of long reinforcement learning runs.

My read is that for any team running long RL jobs, the most direct takeaway is this: besides the average score, track each problem's best-so-far and current score, and compute unrecovered loss. If the headline number is rising and that number is rising too, the model is robbing Peter to pay Paul, and a replay buffer is a cheap thing to try.

That's today's Daily Frontier Papers. The paper is linked in the description.

