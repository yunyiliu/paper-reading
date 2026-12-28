# Nesterov Policy Optimization

**数据旧了强化学习不崩**

- 论文 Paper: [arXiv 2612.41057](https://arxiv.org/abs/2612.41057)
- 单位 Affiliation: 微软研究院
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-27
- 视频 Videos: [YouTube 中文](https://youtu.be/gjFPiP75sF8) · [YouTube English](https://youtu.be/Ea3YtKGQ9IM) · [B站](https://www.bilibili.com/video/BV1bZ2jzhEJL)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇微软研究院的论文，名字叫 Nesterov Policy Optimization，简称 NPO，可以叫它 Nesterov 策略优化。

它要解决的是大模型强化学习里一个很现实的麻烦，拿来训练的数据来自旧版本的模型，精度还对不上，训着训着就崩了，模型原本的通用能力也在悄悄流失。

### 问题

先说背景。现在给大模型做推理训练，常用的是带可验证奖励的强化学习，英文缩写 RLVR，比如数学题的答案对不对，程序可以自动判。

但在真实的训练系统里，生成回答和更新参数是分开、异步进行的。模型拿来学习的回答，往往是几个版本之前的模型生成的，这叫策略滞后。生成回答的推理引擎和训练用的不是一套，这叫训练和推理不匹配。

作者说，这些偏差会给每一步梯度都混进相关的噪声，把模型一点点推离原来的基座模型。

所以这里有一个两难。一边要提升具体任务的能力，用任务准确率衡量，另一边要保住通用能力，作者用模型在通用文本上的困惑度来衡量，困惑度越高，说明模型对普通文本越生疏。

### 以前的方法

以前的方法有两个问题。第一，PPO、GRPO 这些常用算法，本来是按同策略的思路设计的，要靠重要性采样比率来修正新旧模型的差别。数据一旧、精度一对不上，这个比率的方差就会变大，更新不稳，模型崩溃，遗忘也很严重。

后来有不少改进，比如调整裁剪方式，或者一种叫 Score Centering，简称 SC 的方法，在生成数据的那个策略下把分数中心化，不用比率。但它们缺一个锚点，也就是一个参考模型，让每次更新别离它太远。没有锚点，噪声就会在长时间训练里一点点累积。

反过来，如果把锚点固定在最初的基座模型上，通用能力是保住了，但模型一直被往回拉，任务能力上不去。

论文第一张图就画了这几种情况。没有锚点的，会漂到困惑度很高的地方，固定锚点的走不远，NPO 想走中间那条路。

### 核心想法

NPO 的核心想法是，锚点不该固定，也不该没有，而应该跟着训练慢慢移动。

作者的说法是，这个移动的锚点像一个长周期的滤波器，把高频的噪声平均掉，压住没有意义的参数漂移，同时又能沿着持续有效的方向往前走，不给任务能力设上限。

### 方法

具体分两部分。第一部分是每一步怎么更新。NPO 用的是策略镜像下降，英文叫 Policy Mirror Descent，意思是在追求高奖励的同时，加一个惩罚项，不让新模型离锚点太远。

第二部分是锚点怎么动。NPO 先维护一份参数的慢速滑动平均，再在这个平均和当前模型之间插值，得到锚点。名字里的 Nesterov，就来自优化里 Nesterov 加速的前瞻思路。

这里有两个超参数。β 控制滑动平均记多久，越接近 1 记得越久。α 控制锚点离当前模型多近，α 越大，往回拉的力量越弱。作者强调，有了 α，锚点可以离当前模型很近，同时又不丢掉长期记忆。

那训练目标怎么算。镜像下降的最优解里，有一个算不出来的归一化常数。作者注意到，最优解满足一个条件，某个量对所有候选 token 都相等，那就去最小化这个量的方差。这样推出来的损失，不需要重要性采样比率。

最后的损失只有两项。一项让模型偏向奖励高的回答，用的是组内减去平均之后的奖励，另一项是对锚点的惩罚，直接在生成数据时记录下来的概率分布上算，不需要奖励。

为了省存储，他们只记下每个位置概率最高的 128 个 token，剩下的合成一个尾部类别。

作者还分析了梯度。NPO 的梯度形式像标准的策略梯度，只是优势值里多了一项，把模型往锚点拉。当模型正好等于锚点，它就退化成没有锚点的 SC。

### 实验和效果

实验设置。主模型是 Qwen3.6-35B-A3B，分别在三类任务上训练，Countdown 数字游戏，数学，以及多环境的 Agent 任务，包括 ALFWorld、推箱子 Sokoban 和网购 WebShop。数学用 AIME 2024 到 2026 年的题来评测。

为了贴近真实条件，回答是异步生成的，每 32 次更新才同步一次权重，生成回答时还把权重模拟量化成 FP4，评测时用不量化的权重。

对比的基线有五个，GRPO、GSPO、SC、TIS-SC 和 BPO。同一组实验里，更新次数、批大小、同步节奏和 GPU 分配都一样。NPO 在三组主实验里用的是同一套超参数。

通用能力，用九个领域、701 篇文档上的困惑度变化来衡量，正数表示变差了。

先看 Countdown，在表 1。NPO 的单次通过率是 83.98%，最强的基线 GSPO 是 68.16%，高了 15.82 个百分点，而困惑度变化是负 0.04，几乎没动。

更关键的是训练后期。到第 3200 次更新，NPO 还保持在 82.42%，GSPO 和 BPO 掉到 32.52% 和 12.94%，GRPO、SC 和 TIS-SC 基本归零。

数学看表 2。三年 AIME 的平均单次通过率，NPO 是 51.67%，三年都是第一。最强的基线 TIS-SC 峰值是 48.33%，但困惑度涨了 0.65。基座模型只有 1.81%。

Agent 任务差距最大，在表 3。NPO 的平均成功率是 85.81%，最强的基线 BPO 是 63.15%，高了 22.66 个百分点。推箱子上差得最多，88.67% 对 40.62%。

训练曲线在这张图里。五个基线都是先涨后跌，梯度范数也很乱，GRPO 在 Agent 任务上，困惑度一度飙到 464。NPO 的梯度一直很稳，三类任务最后的困惑度变化，都在正负 0.05 以内。

作者还做了一个检查。困惑度上升，可能只是模型输出变得更尖锐，调一下温度就能恢复，不算真的遗忘。他们把这部分拆出来，NPO 校准后的真实遗忘在负 0.01 到正 0.10 之间，而 SC 在 Countdown 和数学上还有 1.2 左右。

消融实验在一个 20 亿参数的小模型上做，在表 4。把 β 调小到 0.96，也就是记忆变短，通过率从 64.55% 掉到 53.71%，困惑度变化升到正 2.57。

把 α 调到 0.99，锚点贴得太近，约束太弱，通过率峰值只有 23.93%，之后崩到 1.76%。把 α 调到 0.5，困惑度更稳，但任务进步变慢。作者的结论是，锚点越紧，遗忘越少，任务成绩也越受限。

### 和以前方法的对比

和以前的方法比，NPO 处在两条路线的交叉点上。它的梯度保留了 SC 不用比率的特点，又从镜像下降那边，带来了对锚点的约束。

同样基于镜像下降的 BPO，惩罚是在整段回答的层面算的，参考模型是最新的模型。NPO 是在每个 token 上算，锚点带长期记忆。作者认为这是 BPO 仍会让输出慢慢变尖锐的原因，BPO 这部分是 0.07 到 0.31，NPO 是 0 到 0.01。

移动锚点本身不是新概念，之前就有方法用参数的指数滑动平均做参考模型。NPO 的区别是加了前瞻这一步，把记多久和拉多紧，拆成了两个旋钮。

我的判断是，这篇最有价值的地方，是把异步、量化这些工程现实当成默认条件来设计算法，而不是假设数据都是新鲜的。对做大规模强化学习的团队来说，这比在理想设置下多涨几个点更实用。

我的判断是，也要看到，论文对比的五个基线里，没有固定锚点，也没有指数滑动平均锚点这类最接近的方法，消融里也没有测 α 等于 0 的情况，所以前瞻这一步单独贡献多少，论文没有直接隔离出来。

### 局限

论文没有单独写局限，下面几点来自论文自己交代的实验细节。第一，每个配置只跑了一次训练，表里报的是评测集上的峰值成绩。

第二，FP4 带来的训练推理不匹配是模拟出来的，把权重量化再还原，不是真实的低精度推理引擎。用到的模型也都是 Qwen 家族。

第三，在 20 亿参数的消融里，默认设置的困惑度变化是正 1.78，并不算小。小模型的 Agent 实验里，NPO 在 ALFWorld 上只有 3.91%，低于 TIS-SC 的 12.89%。

### 未来方向

作者在结论里说，有原则的锚点动态，可能成为持续训练和多领域后训练的一个简单、可扩展的基础，让任务能力持续提升，又不侵蚀通用能力。代码已经在 GitHub 公开。

我的判断是，接下来值得看的是，在真实的低精度推理引擎、更长的训练和更多模型家族上，这个效果能不能保住，以及它能不能和系统层面减少不匹配的办法叠加使用。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Microsoft Research, and it's called Nesterov Policy Optimization, or NPO.

It goes after a very practical headache in reinforcement learning for language models. The training data comes from older versions of the model, the numbers don't quite match between systems, and training slowly falls apart while the model quietly loses its general abilities.

### Problem

Some background first. The standard way to train reasoning into a language model today is reinforcement learning with verifiable rewards, R L V R for short, where a program can check whether, say, a math answer is right.

But in a real training system, generating answers and updating weights happen separately and asynchronously. The answers the model learns from were often produced by a version several updates old, which is called policy staleness. And the inference engine that generates them isn't the same stack as the trainer, which is called training-inference mismatch.

The authors argue that these shifts inject correlated noise into every gradient step, pushing the model away from the base model it started from.

So there's a real trade-off. On one side you want task skill, measured by accuracy. On the other you want to keep general ability, which the authors measure as perplexity on ordinary text. Higher perplexity means the model has grown less familiar with normal writing.

### Prior work

Existing methods fall short for two reasons. First, workhorses like P P O and G R P O were designed with on-policy data in mind, and they rely on importance sampling ratios to correct for the gap between old and new models. When data goes stale and precision doesn't match, the variance of those ratios blows up, updates turn unstable, training collapses, and forgetting gets severe.

Later work patched this, with better clipping, or a method called Score Centering, S C, which centers the scores under the policy that generated the data and skips ratios altogether. But these methods have no anchor, meaning a reference model that every update is kept close to. Without one, noise piles up over a long run.

Go the other way and freeze the anchor at the base model, and general ability is safe, but the model keeps getting pulled back and task skill stalls.

The paper's first figure sketches all of this. Unanchored training drifts into high perplexity, a frozen anchor doesn't get far, and NPO aims for the path in between.

### Key idea

The key idea is that the anchor shouldn't be frozen, and it shouldn't be missing. It should move slowly along with training.

In the authors' framing, a moving anchor works like a long-horizon filter. It averages out high-frequency noise and damps pointless parameter drift, while still advancing along directions that keep paying off, without putting a ceiling on task performance.

### Method

There are two parts. The first is how each step updates the model. NPO uses Policy Mirror Descent, which means chasing high reward while paying a penalty for moving too far from the anchor.

The second is how the anchor moves. NPO keeps a slow moving average of the weights, then interpolates between that average and the current model to get the anchor. That's where the name comes from, the lookahead idea behind Nesterov acceleration in optimization.

Two knobs control this. Beta sets how long the moving average remembers, and the closer it is to one, the longer the memory. Alpha sets how close the anchor sits to the current model, and the larger it is, the weaker the pull back. The authors stress that alpha lets the anchor stay close without throwing away its long memory.

So how do you actually compute the training objective? The exact mirror descent solution contains a normalizing constant you can't compute. The authors notice that at the optimum, a certain quantity is the same for every candidate token, so they minimize the variance of that quantity instead. The loss that falls out needs no importance sampling ratios.

The final loss has just two terms. One pushes the model toward high-reward answers, using rewards with the group average subtracted. The other is the penalty toward the anchor, computed directly on the probability distribution logged when the data was generated, with no rewards needed.

To save storage, they log only the top one hundred twenty-eight tokens at each position and lump everything else into a single tail bucket.

The authors also look at the gradient. It has the shape of a standard policy gradient, except the advantage gets an extra term that pulls the model toward the anchor. When the model sits exactly on the anchor, it reduces to plain, anchor-free S C.

### Results

Here's the setup. The main model is Qwen three point six, thirty-five B A three B, trained separately on three kinds of tasks: the Countdown number game, math, and multi-environment agent tasks, namely ALFWorld, the box-pushing puzzle Sokoban, and the shopping site WebShop. Math is evaluated on AIME problems from twenty twenty-four through twenty twenty-six.

To mimic real conditions, answers are generated asynchronously, weights are synced only every thirty-two updates, and the rollout weights are put through simulated F P four quantization, while evaluation uses the unquantized weights.

There are five baselines: G R P O, G S P O, S C, T I S S C, and B P O. Within each experiment, they all get the same number of updates, batch size, sync schedule and GPU allocation. NPO uses one fixed set of hyperparameters across all three main experiments.

General ability is measured as the change in perplexity on seven hundred one documents across nine domains, where a positive number means it got worse.

Start with Countdown, in Table one. NPO reaches a pass-at-one of eighty-three point nine eight percent. The strongest baseline, G S P O, gets sixty-eight point one six, so that's fifteen point eight two points higher, and NPO's perplexity change is minus zero point zero four, essentially flat.

What matters more is late in training. At update three thousand two hundred, NPO still holds eighty-two point four two percent. G S P O and B P O have dropped to thirty-two point five two and twelve point nine four, and G R P O, S C and T I S S C have collapsed to roughly zero.

Math is in Table two. Averaged over three years of AIME, NPO's pass-at-one is fifty-one point six seven percent, and it leads in every year. The strongest baseline, T I S S C, peaks at forty-eight point three three, but its perplexity rises by zero point six five. The base model scores just one point eight one.

The agent tasks show the biggest gap, in Table three. NPO's mean success rate is eighty-five point eight one percent, against sixty-three point one five for the best baseline, B P O. That's twenty-two point six six points. The widest margin is on Sokoban, eighty-eight point six seven versus forty point six two.

The training curves are in this figure. All five baselines rise and then fall, and their gradient norms are erratic. On the agent tasks, G R P O's perplexity spikes as high as four hundred sixty-four. NPO's gradients stay steady, and its final perplexity change stays within plus or minus zero point zero five on all three tasks.

The authors also run a sanity check. A perplexity rise might just mean the model's outputs got sharper, something a temperature tweak would undo, which isn't real forgetting. Separating that out, NPO's calibrated forgetting lands between minus zero point zero one and plus zero point one, while S C still shows about one point two on Countdown and math.

The ablations use a smaller two-billion-parameter model, in Table four. Cut beta to zero point nine six, a shorter memory, and pass-at-one drops from sixty-four point five five to fifty-three point seven one percent, while the perplexity change climbs to plus two point five seven.

Push alpha to zero point nine nine and the anchor hugs the model so tightly that the constraint barely bites. Pass-at-one peaks at only twenty-three point nine three percent, then collapses to one point seven six. Drop alpha to zero point five and perplexity stays tamer, but task progress slows. The authors' conclusion is that a tighter anchor means less drift, but also a lower task ceiling.

### Comparison

Compared with earlier methods, NPO sits where two lines of work meet. Its gradient keeps Score Centering's ratio-free design, and it brings the anchor penalty over from mirror descent.

B P O also builds on mirror descent, but its penalty is computed over whole answers and anchored to the latest model. NPO computes it at every token, against an anchor with long memory. The authors see this as why B P O still lets outputs sharpen over time, by zero point zero seven to zero point three one, versus zero to zero point zero one for NPO.

Moving anchors aren't new in themselves. Earlier methods already used an exponential moving average of the weights as the reference. What NPO adds is the lookahead step, which splits how long to remember and how hard to pull into two separate knobs.

My read is that the most valuable thing here is treating asynchrony and quantization as the default conditions to design for, rather than assuming fresh data. For teams running reinforcement learning at scale, that's more useful than a few extra points in an idealized setup.

My read is also that there's a gap. None of the five baselines is a frozen anchor or a moving-average anchor, the closest relatives, and the ablation never tests alpha at zero, so the paper doesn't isolate how much the lookahead step contributes on its own.

### Limitations

The paper has no limitations section, so these come from the experimental details it reports. First, each configuration was trained once, and the tables report the peak score on the evaluation set.

Second, the F P four mismatch is simulated, by quantizing and then de-quantizing the weights, not by a real low-precision inference engine. And every model tested is from the Qwen family.

Third, in the two-billion-parameter ablation, the default setting's perplexity change is plus one point seven eight, which isn't small. And in the small-model agent experiment, NPO gets only three point nine one percent on ALFWorld, below T I S S C's twelve point eight nine.

### Future work

In their conclusion, the authors suggest that principled anchor dynamics could be a simple, scalable foundation for continual and multi-domain post-training, letting task skill keep improving without eroding general ability. The code is already public on GitHub.

My read is that the thing to watch is whether this holds up on real low-precision inference engines, over longer training, and on other model families, and whether it stacks with system-level fixes that shrink the mismatch in the first place.

That's today's Daily Frontier Papers. The paper is linked in the description.

