# REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling

**十行代码稳住异步RL**

- 论文 Paper: [arXiv 2612.27713](https://arxiv.org/abs/2612.27713)
- 单位 Affiliation: 英伟达（NVIDIA）
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-19
- 视频 Videos: [YouTube 中文](https://youtu.be/ZhD-_L8lkmY) · [YouTube English](https://youtu.be/FZiISkHt3iI) · [B站](https://www.bilibili.com/video/BV1moULzFEY4)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇英伟达的论文，名字叫 REINFORCE-K，副标题是，用 KL 正则化的重要性采样，做稳定的异步强化学习。

一句话概括，大模型做强化学习训练时，有一个很常见的不稳定来源，这篇论文只加了一个损失项，十行代码，把它压住了。

### 问题

先说背景。强化学习训练语言模型分两步，先生成回答，这叫 rollout，再根据奖励更新模型。异步强化学习，就是让两步同时进行，一边学，一边继续生成。

这对推理和工具调用特别重要，因为回答长短差别很大，如果同步训练，要等最慢的那一条，硬件就闲着。

代价是，数据不再是当前模型自己生成的了。生成引擎和正在学习的模型，对同一个 token 给出的概率不一样。原因有两个。

第一个叫权重滞后，引擎用的是旧版本的权重。第二个叫 kernel 不匹配，kernel 就是底层的 GPU 计算程序，引擎和训练端用的不一样，就算权重完全相同，浮点结果也会有差别。如果什么都不修正，训练就会崩。

论文用这个式子把两者拆开，概率比的对数，等于权重滞后的那一项，加上 kernel 不匹配的那一项。

### 以前的方法

以前的修正办法，大多是限制这种不匹配的样本能贡献多少。PPO 和 GRPO 会裁剪概率比，后来的方法会把差得太多的 token 屏蔽掉，或者把整条回答丢掉，后者叫 sample mask。

还有一种叫 score centering，干脆不做加权，改成减去一个平均值。

作者认为，这些办法能让训练变稳，但都牺牲了一点准确性，有不匹配时只是近似。而且它们都不处理不匹配本身，上限和屏蔽，只在比值已经很极端时才介入。

另一条路是重要性采样，简称 IS。它给每个 token 乘一个权重，就是学习端的概率除以引擎的概率。这个修正在每个 token 上都是精确的，没有偏差。

它的弱点是方差。论文举了个例子，学习端两个 token 的概率是 0.9 和 0.1，引擎是 0.99 和 0.01，第二个 token 的权重就是 10，总方差 0.82 里，它一个就贡献了 0.81。一个很少被采样的 token，就能主导整批数据。

作者团队之前的工作 REINFORCE Zero，用的是另一种办法，叫训练和推理不变性，简称 TII。就是让引擎和训练端在同样的权重下，算出完全一样的概率，这样不裁剪的 IS 就能稳定训练。

但 TII 有两个问题。一是很难做，就算有编程 Agent 帮忙，也要一个 kernel 一个 kernel 地对齐，再重新调性能。二是它只消除了 kernel 不匹配，权重滞后还留给 IS，rollout 越旧，问题越大。

### 核心想法

这篇论文的出发点很简单。让 IS 不稳定的，是权重比值离 1 太远。那就保留 IS 本身不动，直接惩罚比值偏离 1。

这张图说明了区别。TII 只去掉了 kernel 不匹配那一项，而新加的惩罚，作用在实际测到的整个比值上，两种不匹配都管，它也不需要知道不匹配来自哪里。

### 方法

具体做法，损失函数就两项。第一项是不裁剪的 IS 策略梯度，第二项是一个反向 KL 散度的惩罚，衡量学习端离生成这批数据的引擎有多远，强度由系数 beta 控制。

注意，KL 的参照不是固定模型，而是写出这批数据的引擎，引擎换了新权重，参照就跟着往前挪。所以它限制的是学习端跑在 rollout 前面多远，不是整个训练走了多远。

KL 怎么算。精确算法要对整个词表求和，需要引擎每个位置的完整分布。作者只看采样到的那个 token，取概率比对数的平方，再乘二分之一，这些对数概率 IS 本来就有。

这个近似还有个好处，它的梯度随比值只按对数增长，不像直接惩罚方差那样，自己又引入很大的权重。

实现上，在 PPO 或 GRPO 的训练框架里，只要去掉比值裁剪，再加这一项。不需要屏蔽，不需要参考模型，不需要额外的前向计算，也不用移植 kernel。整个损失函数，用 PyTorch 写出来就是这十行。

理论部分，作者证明，只要每个 token 的比值落在 1 附近的范围里，IS 权重的方差和这个惩罚项只差一个常数倍。比值在二分之一到 2 之间时，这两个常数是 0.52 和 2.08。惩罚小，方差就小。

和 score centering 的区别在于，score centering 靠丢掉权重来降低方差，代价是引入偏差。REINFORCE-K 保留了权重，每个 token 的奖励更新仍然是无偏的。

表 1 把各种修正的偏差和方差放在一起。偏差为零的只有不裁剪的 IS、加了 TII 的 IS，和 REINFORCE-K，而单独的 IS，方差没有上限。

### 实验和效果

实验有两类任务。第一类是长流程的工具调用 Agent。每个任务是一个真实软件环境的容器，Agent 要跑命令、读输出、写代码，干几十轮，一个回合最长 65k token，最后由验证器判定。

模型是 Qwen3.5-35B-A3B，一个混合专家模型，还有一个更弱的稠密模型 Qwen3.5-9B。评测用 TBLite 里训练时没见过的 83 个任务，每个任务试 5 次。

先看 35B 模型。REINFORCE-K 最好的 checkpoint 解决了 62.2% 的测试任务，比训练前高 14.7 个百分点。同样条件下，sample mask 提高 13.0，score centering 加 KL 惩罚提高 11.5，单独的 score centering 提高 9.1。

更能说明问题的是 9B 模型。作者说它对这个任务偏小，训练本身就容易崩。右边两栏，是它的训练奖励和 KL。

sample mask 一开始领先，但它的 KL 突然飙升，每步奖励在十步之内掉到零。score centering 停滞了，奖励最高到 0.55，到第 110 步又回落到 0.47。

而 REINFORCE-K 的 KL，在整整 178 步里一直是平的，训练奖励从 0.43 涨到最高 0.61，第 100 步的 checkpoint，在测试任务上比训练前多解决了 5.6 个百分点。

第二类是数学推理，用 DeepSeek-R1-Distill-Qwen-1.5B 在 MATH 题上训练，七组实验，每组最多一万步。作者故意把学习率调大，让训练更难稳住。

先看失败的。什么都不加的 IS，第 1000 步之后 KL 涨了一百多倍，奖励掉到 0.8。给比值设上限的 TIS，在第 821 步崩溃。屏蔽 token 的 IcePop，大约晚 750 步也崩了，只部分恢复。

sample mask 能撑大约 2000 步，之后 KL 涨到 REINFORCE-K 的 40 到 70 倍，准确率也跟着掉。到第 8000 步，它在测试基准上比 REINFORCE-K 低 6.2 个百分点，AIME 上低 6.1。

REINFORCE-K 的 KL，一万步里一直保持在万分之三到万分之四，测试准确率稳定在 54.8% 到 56.8% 之间。

主要结果在表 2。REINFORCE-K 最好的 checkpoint，五个测试基准平均 56.8%，AIME 29.2%。需要专门 kernel 工程的 TII 是 56.6% 和 27.1%，score centering 是 56.2% 和 29.1%，sample mask 是 55.8% 和 26.9%。

收敛速度上，REINFORCE-K 的训练奖励到 0.95 用了 1524 步，和 TII 的 1529 步持平，sample mask 要多用百分之十七的步数，score centering 多用百分之二十二。

作者还加大了策略滞后。标准 kernel、滞后 16 步时，sample mask 的 KL 停在 REINFORCE-K 的 25 到 40 倍。用 TII、引擎每 64 步才更新一次权重时，单独 TII 的 KL 在第 2000 步后上漂，到了加惩罚那组的 2 到 7 倍，而加惩罚没有损失准确率。

最后这张图看 KL 的峰值。以 TII 的中位数为单位，REINFORCE-K 的峰值是 3.5 倍，和 TII 自己的 4.7 倍一样紧，sample mask 是 580 倍，IcePop 和 TIS 都超过一千倍。

### 和以前方法的对比

和 TII 正面比，测试基准 56.8 对 56.6，AIME 29.2 对 27.1，作者自己说，这些差距在相邻 checkpoint 的波动范围内。所以论文的结论是，不做 kernel 移植就达到了 TII 的水平，而不是超过它。

和 score centering 比，最终分数接近，但 REINFORCE-K 快得多。第 2000 步时，score centering 在测试基准上还是 53.9%，第 5000 步才到 56.2%。而且它需要引擎最可能的 32 个 token 的概率，REINFORCE-K 只要采样 token 自己的。

我的判断是，这篇最有价值的地方，是把一个工程问题变成了一个损失项。以前想让异步 IS 稳定，要么接受偏差，要么做昂贵的 kernel 对齐，现在是十行代码，对已有的 PPO、GRPO 训练框架改动很小。

我的判断是，也有几处要打折扣。推理任务只用了 1.5B 的小模型，学习率是故意调大的，不是精度最好的设置。Agent 任务只训练了几百步，35B 上几种方法只差几个百分点，论文也没有报告多个随机种子的重复结果。另外，作为对比的 TII 和 sample mask，都来自作者团队之前的工作。

### 局限

作者自己写的局限只有一条。这个惩罚是软约束，每一步都会把学习端往 rollout 那边拉，beta 设得太大，会拖慢学习。

他们说，beta 取千分之一时，在推理任务上没看到这种代价，而且同一个值，用在了两个任务、三个模型上。

### 未来方向

未来方向，作者提到的是，在训练过程中自适应地调整 beta。

我的判断是，异步训练已经很常见，Agent 的回答又越来越长。如果这个结果能在更大的模型、更长的训练里复现，它很可能成为训练框架的默认选项。值得看的是，其他团队能不能在自己的系统上得到同样的稳定性。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from NVIDIA. It's called REINFORCE-K, and the subtitle is stable asynchronous RL with KL-regularized importance sampling.

The short version: there's a very common source of instability when you train language models with reinforcement learning, and this paper tames it with one extra loss term, about ten lines of code.

### Problem

Some background first. RL training for a language model has two halves. The model generates responses, called rollouts, and then the learner updates the model from the rewards. Asynchronous RL runs both halves at once, so the learner keeps training while the engine keeps generating.

That matters most for reasoning and tool use, where response lengths vary wildly. Train synchronously and the hardware sits idle while you wait for the slowest rollout.

The price is that the data is no longer the current model's own. The rollout engine and the learner assign different probabilities to the same token, for two reasons.

The first is weight lag: the engine generated with older weights. The second is kernel mismatch. Kernels are the low-level GPU routines, and the engine and the trainer use different ones, so even with identical weights the floating-point results differ. Correct for nothing, and training collapses.

This equation splits the two apart. The log of the probability ratio is a weight-lag term plus a kernel-mismatch term.

### Prior work

Most existing fixes limit how much a mismatched sample can contribute. PPO and GRPO clip the probability ratio. Later methods mask out tokens that disagree too much, or drop whole responses, which is called a sample mask.

Another option, score centering, drops the weighting altogether and subtracts a mean instead.

The authors' view is that all of these stabilize training but give up some exactness. They're correct when there's no mismatch and only approximate when there is. And none of them acts on the mismatch itself. Caps and masks step in only once a ratio is already extreme.

The other road is importance sampling, or IS. Each token gets a weight, the learner's probability divided by the engine's. That correction is exact at every token. No bias.

Its weakness is variance. The paper's example: the learner gives two tokens probabilities of zero point nine and zero point one, the engine zero point nine nine and zero point zero one. The second token gets a weight of ten, and supplies zero point eight one of a total variance of zero point eight two. One rarely sampled token can dominate a whole batch.

The team's earlier work, REINFORCE Zero, took a different route called trainer–inference invariance, or TII. You make the engine and the trainer compute exactly the same probabilities at the same weights, and then unclipped IS trains stably.

But TII has two limits. It's hard to build, even with a coding agent: the two systems are matched kernel by kernel, then tuned again for speed. And it only removes kernel mismatch. Weight lag is left to IS, and it gets worse as rollouts get staler.

### Key idea

The idea here is simple. What makes IS unstable is a ratio that strays far from one. So keep IS exactly as it is, and penalize the ratio for straying.

This figure shows the difference. TII deletes the kernel term. The new penalty acts on the measured ratio as a whole, so it covers both sources, and it doesn't need to know where a mismatch came from.

### Method

Concretely, the loss has two terms. The first is the unclipped IS policy gradient. The second is a penalty on the reverse KL divergence between the learner and the engine that wrote the batch, with a coefficient called beta.

One detail matters here. The KL reference isn't a fixed model. It's whichever engine wrote the batch, and it moves forward every time the engines get new weights. So it limits how far the learner runs ahead of its rollouts, not how far it travels over training.

How do you compute it? The exact KL sums over the whole vocabulary and needs the engine's full distribution at every position. Instead, the authors use only the sampled token: half the squared log of the ratio. Those log-probabilities are already there for IS.

That estimate has another nice property. Its gradient grows only logarithmically in the ratio, unlike a direct variance penalty, so the penalty doesn't add large weights of its own.

In a PPO or GRPO trainer, you remove the ratio clip and add this one term. No mask, no reference model, no extra forward pass, no kernel port. The whole loss in PyTorch is these ten lines.

On the theory side, the authors prove a theorem. If every token's ratio stays within a band around one, the variance of the IS weights is within a constant factor of the penalty. For ratios between one half and two, those constants are zero point five two and two point zero eight. Small penalty, small variance.

The contrast with score centering: score centering gets low variance by dropping the weights, and pays with a bias. REINFORCE-K keeps the weights, so each token's reward update stays unbiased.

Table 1 lines up every correction by bias and variance. Only three have zero bias: unclipped IS, IS with TII, and REINFORCE-K. And IS on its own has variance with no upper limit.

### Results

There are two kinds of experiments. The first is long-horizon tool-calling agents in real software environments. Each task is a container, and the agent runs commands, reads output and writes code for dozens of turns, in episodes of up to sixty-five thousand tokens, with a verifier's verdict at the end.

The models are Qwen3.5-35B-A3B, a mixture-of-experts model, and a weaker dense model, Qwen3.5-9B. Evaluation uses eighty-three held-out tasks from TBLite, five attempts each.

On the 35B model, REINFORCE-K's best checkpoint solves sixty-two point two percent of the held-out tasks, fourteen point seven points above the base model. Under the same conditions the sample mask gains thirteen point zero, score centering with the KL penalty gains eleven point five, and plain score centering gains nine point one.

The 9B model is the more telling case. The authors say it's small for a task this complex, and its training is unstable, so runs collapse easily. The right two panels show its training reward and its KL.

The sample mask pulls ahead at first, then its KL takes off and its per-step reward falls to zero within ten steps. Score centering stalls: its reward peaks at zero point five five and slides back to zero point four seven by step one hundred and ten.

Under REINFORCE-K, the KL stays flat for the whole run of one hundred seventy-eight steps. Training reward rises from zero point four three to a peak of zero point six one, and the step one hundred checkpoint solves five point six points more of the held-out tasks than the base model.

The second experiment is math reasoning: DeepSeek-R1-Distill-Qwen-1.5B trained on MATH problems. It's a controlled, long-run comparison, seven runs of up to ten thousand steps each, with a deliberately large learning rate to make stability harder.

First, the failures. Plain IS sees its KL grow more than a hundredfold after step one thousand, and the reward falls to zero point eight. TIS, which caps the ratio, collapses at step eight hundred twenty-one. IcePop, a token mask, follows about seven hundred fifty steps later and only partly recovers.

The sample mask holds for about two thousand steps. Then its KL grows to forty to seventy times that of REINFORCE-K, and accuracy follows it down. By step eight thousand it's six point two points behind REINFORCE-K on the held-out benchmarks, and six point one on AIME.

REINFORCE-K's KL stays at three to four times ten to the minus four across all ten thousand steps, and held-out accuracy stays between fifty-four point eight and fifty-six point eight percent.

The main numbers are in Table 2. REINFORCE-K's best checkpoint averages fifty-six point eight percent on five held-out benchmarks and twenty-nine point two on AIME. TII, which needs the kernel engineering, gets fifty-six point six and twenty-seven point one. Score centering gets fifty-six point two and twenty-nine point one, and the sample mask fifty-five point eight and twenty-six point nine.

On speed, REINFORCE-K reaches a training reward of zero point nine five in one thousand five hundred twenty-four steps, level with TII at one thousand five hundred twenty-nine. The sample mask needs seventeen percent more steps, and score centering twenty-two percent more.

The authors also push the policy lag further. On standard kernels at lag sixteen, the sample mask's KL settles twenty-five to forty times above REINFORCE-K's. With TII and engines that get new weights only every sixty-four steps, plain TII's KL drifts up after step two thousand, to two to seven times the run with the penalty, and the penalty costs nothing in held-out accuracy.

This last figure looks at KL peaks. Measured against TII's median, REINFORCE-K peaks at three point five times, as tight as TII itself at four point seven. The sample mask peaks at five hundred eighty times, and IcePop and TIS above a thousand.

### Comparison

Head to head with TII at the best checkpoints, it's fifty-six point eight against fifty-six point six, and twenty-nine point two against twenty-seven point one on AIME. The authors say those gaps are within a run's movement between neighboring checkpoints. So the claim is that it matches TII without the kernel port, not that it beats it.

Against score centering, the final scores are close, but REINFORCE-K gets there much sooner. At step two thousand, score centering is still at fifty-three point nine percent, and it reaches fifty-six point two only at step five thousand. Score centering also needs the engine's thirty-two most likely tokens, while REINFORCE-K needs only the sampled token's log-probability.

My read is that the real contribution is turning an engineering project into a loss term. Stabilizing asynchronous IS used to mean accepting bias or paying for kernel alignment. Now it's ten lines, and a small change to existing PPO or GRPO trainers.

My read is also that a few things deserve a discount. The reasoning task uses a small one point five billion parameter model, at a learning rate chosen for stress, not accuracy. The agent runs are only a few hundred steps, the 35B gaps between methods are a few points, and the paper doesn't report repeated runs over multiple seeds. And the TII and sample-mask baselines both come from the team's own earlier work.

### Limitations

The authors list one limitation. The penalty is a soft constraint. Every step also pulls the learner toward the rollout policy, and too large a beta slows learning.

They report that with beta at one thousandth they saw no such cost on the reasoning task, and the same value served both tasks and all three models.

### Future work

For future work, the authors point to adapting beta during training.

My read is that asynchronous training is already common in large-scale RL, and agent episodes keep getting longer. If this holds up on bigger models and longer runs, it could easily become a default option in RL trainers. The thing to watch is whether other teams get the same stability on their own systems.

That's today's Daily Frontier Papers. The paper is linked in the description.

