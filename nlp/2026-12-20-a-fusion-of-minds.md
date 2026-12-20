# A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth

**专家的本事藏在中间层**

- 论文 Paper: [arXiv 2612.28238](https://arxiv.org/abs/2612.28238)
- 单位 Affiliation: 香港理工大学、四川大学、上海交通大学、华为
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-20
- 视频 Videos: [YouTube 中文](https://youtu.be/OZj8Si1mp_Q) · [YouTube English](https://youtu.be/U6dvhpcEByg) · [B站](https://www.bilibili.com/video/BV1crUWzVECX)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇香港理工大学和华为等单位的论文，标题叫 A Fusion of Minds，意思是让几个模型的本事融合在一起，方法名叫 Depth-MOPD。

它回答的问题是，手里有几个分别用强化学习练出来的专家模型，一个擅长数学，一个擅长写代码，一个擅长听指令，怎么把它们的本事合进同一个模型里。

### 问题

先说背景。强化学习，也就是 RL，很擅长把模型在某一个领域练强，但实际部署的时候，大家往往更想要一个什么都会的模型。

现在常用的做法叫多老师在线蒸馏，英文缩写是 MOPD。学生模型自己生成回答，几个专家老师在旁边，对学生写出的每一个 token 给出逐词的指导，学生向老师靠拢。论文提到，DeepSeek-V4、Kimi K3 和 MiMo-V2-Flash 的后训练，都用到了这种方法。

问题在于，主流做法只在模型最后的输出层做监督，只管学生最后预测哪个词，不管这个判断在网络内部是怎么一层一层形成的。

### 以前的方法

以前的方法大致分几类。最简单的是按领域分配老师，数学题找数学老师，代码题找代码老师。

再进一步，是按 token 选老师，比如 MOPD-Router，在每个 token 上看哪个老师的建议更可信，再决定听谁的。还有 Open-MOPD，专门平衡不同领域的监督力度。

也有方法往网络内部走了一步，比如 Latent-MOPD，让学生最后几层的隐藏状态，去对齐这道题所属领域那位老师的隐藏状态。但它只对齐一个老师，而且对齐的是向量，不是预测。

### 核心想法

作者先做了一个观察。他们用每个模型自己的输出头，去读每一层的中间结果，看看如果在这一层就停下来，模型会预测哪个词。

第一个发现是，专家和原来的底座模型相比，差别在中间偏后的层最大，到了输出层反而明显变小。在 SmolLM3-3B 上，中间层的差别最高能到输出层的 9.1 倍。

换句话说，RL 练出来的本事，很大一部分藏在网络中间，最后的输出只露出了一部分。

第二个发现是，用只看输出层的 MOPD 训练时，输出层的师生差距很快缩小，但中间层的差距一直留着，而且在不同模型、不同领域，卡在不同的深度。

比如 7B 模型，从第 10 步到第 100 步，代码领域中间层的最大差距从 0.120 降到 0.041，数学领域几乎没动，从 0.096 到 0.090。

所以核心想法很直接，既然专家的本事在中间层，那就把蒸馏也伸进中间层，而且哪几层差得多，就重点教哪几层。

### 方法

方法有三块。第一块，是在选中的中间层上做在线蒸馏。学生和所有老师，都用自己原生的输出头，把这一层的中间结果换算成下一个词的概率，不加任何需要训练的投影层。

为了省算力，每一层只在学生自己排名靠前的 16 个候选词上比较，而且每一层用自己的候选集合，因为不同深度觉得合理的词不一样。

第二块，是怎么把三个老师的意见合成一个目标。对每个老师，作者比较两样东西，一是这个老师经过 RL 之后，相对底座模型改变了什么，二是这个老师现在想让学生往哪个方向改。

如果这两个方向一致，说明老师的建议正好落在它练出来的专长上，就给它更大的权重。方向相反，权重就是零。最后按权重，把三个老师在这一层的预测加起来，作为学生在这一层的目标。

衡量方向，用的是一种按学生概率加权、再减去均值的余弦相似度，看的是候选词之间的相对偏好有没有变，而不是整体概率的高低。附录里还给了一个推导，来说明为什么这样算。

第三块，是选哪几层来教。每次更新只监督 3 个中间层，其中 1 个名额留给被选次数最少的层，用来探索，另外 2 个给最近损失最大的层，损失用指数滑动平均来记。

好处是，这些损失训练时本来就要算，所以选层不需要额外跑诊断。输出层那边，保留了 MOPD-Router 的做法，中间层和输出层的损失一起优化。

### 实验和效果

实验设置。学生有三个，DeepSeek-R1-Distill-Qwen 的 1.5B 和 7B，以及 SmolLM3-3B。每个学生配三个从同一底座练出来的 RL 专家，分别管数学、代码和指令遵循。

训练规模不大，两个 Qwen 学生各用 2400 道题，每个领域 800 道，SmolLM3 用了约 5 万道。训练也很短，1.5B 和 3B 训练 150 步，7B 训练 100 步。同一个尺寸下，所有方法用一样的学生、老师、题目和训练步数。

评测方面，数学用 AIME 24、AIME 25 和 AIMO，代码用 LiveCodeBench、CodeContests 和 CodeElo，指令遵循用 IFEval 和 IFBench。

核心指标叫恢复率。底座模型和专家之间有一段能力差距，蒸馏之后，学生补回了这段差距的百分之多少，就是恢复率。超过百分之百，说明学生在这一项上比专家还强。

结果在表 1。Depth-MOPD 的整体恢复率，1.5B 是百分之 91.79，3B 是百分之 88.94，7B 是百分之 89.86，也就是论文说的，补回了大约九成差距。

和按领域分配老师的 MOPD 相比，整体恢复率高了 8.2 到 14.5 个百分点。和 MOPD-Router 相比，三个尺寸分别高 14.59、6.16 和 11.14 个百分点。

在两个 Qwen 学生上，Depth-MOPD 在总分、平均恢复率和整体恢复率三项上都是第一。和总分最强的基线 Latent-MOPD 比，1.5B 的整体恢复率从百分之 84.00 提到 91.79，7B 从 88.67 提到 89.86。

一个有意思的结果是，合出来的学生，代码平均分在三个尺寸上都超过了代码专家本身。1.5B 上最明显，学生是 17.70，专家是 13.61，3B 和 7B 上只分别多出 0.99 和 0.30 个百分点。

### 和以前方法的对比

再看几组对照实验。第一组是选层策略，在 1.5B 上比较三种做法，每次所有层都教，每次随机选同样数量的层，以及按损失动态选层。这几组对照用的是精简过的评测集，所以数字和表 1 不完全一样。

动态选层的整体恢复率是百分之 93.42，比随机选高 6.85 个百分点，计算量几乎一样。比所有层都教高 4.60 个百分点，同时 GPU 小时数少了百分之 39.7，吞吐量是 1.66 倍。

第二组是中间层到底该对齐什么。在动态选层下，对齐下一个词的预测，比对齐隐藏状态向量，整体恢复率在 1.5B 上高 9.52 个百分点，在 7B 上高 7.00 个百分点。

而且两者叠加才最有效。在 7B 上，只换对齐目标，或者只换选层方式，整体恢复率都停在百分之 79 左右，两个一起换，才到百分之 85.57。

附录里还有一组对照，回答一个很自然的疑问，是不是只要把输出层的候选词放宽就够了。答案是不够，只看输出层的 MOPD，候选从 8 个放到 32 个，整体恢复率始终在百分之 79.78 到 82.39 之间，而 Depth-MOPD 都在 93 以上。

最后看老师们是怎么分工的。作者用有效专家数来衡量，一个 token 同时在听几个老师的。训练开始后，中间层稳定在 1.7 到 1.9 个，百分之 67 到 72 的 token 同时融合了多个老师，而输出层只有大约 1.5 个，不到一半的 token 在混合。

在浅层，三个领域的题目用的老师组合几乎一样，很均衡。越往深，越分化。到了输出层，指令遵循的题，百分之 75.8 的权重给了指令老师，代码题百分之 67.8 给了代码老师，数学题除了数学老师，还大量借助了代码老师。

我的判断是，这组分析是整篇最有说服力的部分，它说明只在输出层分配老师，或者只按题目类型分配老师，确实会丢掉信息，因为在不同深度，最该听的老师不一样。

### 局限

论文没有单独写局限这一节，下面几点，是从它自己的表格里能看出来的。

第一，它不是每个设置都赢。在 SmolLM3-3B 上，Latent-MOPD 的整体恢复率是百分之 101.82，比 Depth-MOPD 的 88.94 高不少，总分也是 Latent-MOPD 更高。论文说的三项全部第一，指的是两个 Qwen 学生。

第二，数学并不总是提升。在 7B 上，Depth-MOPD 的数学恢复率是百分之 73.24，低于最简单的 MOPD 的 75.62，也低于 Latent-MOPD 的 82.81。

第三，规模和训练量都偏小。学生最大 7B，只有三个老师，训练只有 100 到 150 步，更大的模型、更多老师、更长的训练会怎样，论文没有测。

第四，在 Qwen 学生上，部分底座和专家的参考分数，用的是以前存档的评测结果，生成长度上限和学生的评测设置不完全一样，而恢复率正是拿这些参考分数算出来的。

### 未来方向

作者在结论里提到，下一步是把这种按深度融合的思路，推广到更多专家、更广的后训练场景。项目主页放在 GitHub 上。

我的判断是，这篇最大的价值在那个观察，RL 带来的改变主要在中间层。如果这个现象在更大的模型上也成立，那做多专家合并的时候，只盯着输出层是不够的。

我的判断是，也要看清它的证据范围，最大 7B，三个老师，一百多步训练，而且在 3B 上没有赢过 Latent-MOPD。这离真实的大模型后训练规模还很远，能不能放大，要看后续工作。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from The Hong Kong Polytechnic University, Huawei and collaborators. It's called A Fusion of Minds, and the method is Depth-MOPD.

Here's the question. You have several specialist models, each trained with reinforcement learning, one for math, one for code, one for following instructions. How do you merge what they know into a single model?

### Problem

Some background first. Reinforcement learning, or RL, is very good at making a model strong in one domain. But when you deploy, you usually want one model that can do everything.

The standard tool for this is multi-teacher on-policy distillation, or MOPD. The student writes its own answers, and the specialist teachers give it dense, token-by-token guidance on what it wrote. According to the paper, DeepSeek-V4, Kimi K3 and MiMo-V2-Flash all used this approach in post-training.

The catch is that mainstream methods only supervise the final output layer. They care which word the student finally predicts, not how that prediction takes shape inside the network, layer by layer.

### Prior work

Earlier methods fall into a few groups. The simplest routes by domain: math prompts go to the math teacher, coding prompts to the coding teacher.

A step further is routing per token. MOPD-Router, for example, checks at each token which teacher's advice to trust. Open-MOPD instead balances how much supervision each domain gets.

Some methods do reach inside the network. Latent-MOPD aligns the student's hidden states in its last few layers with those of the prompt's assigned specialist. But that's one teacher at a time, and it matches vectors, not predictions.

### Key idea

The authors start with a diagnostic. They use each model's own output head to read the intermediate layers, asking: if the model stopped at this layer, which word would it predict?

Finding one: the gap between a specialist and its base model is largest in the middle-to-late layers, and it shrinks sharply at the output. On SmolLM3-3B, the interior gap reaches nine point one times the output gap.

In other words, much of what RL teaches lives inside the network. The final output only shows part of it.

Finding two: when you train with output-only MOPD, the teacher–student gap at the output closes quickly, but the interior gaps stay. And they sit at different depths for different models and domains.

On the 7B model, for instance, from step ten to step one hundred, the peak interior gap in coding falls from zero point one two zero to zero point zero four one, while math barely moves, from zero point zero nine six to zero point zero nine zero.

So the key idea is simple. If the expertise lives in the middle layers, extend distillation into the middle layers, and spend the effort where the gaps are largest.

### Method

The method has three parts. Part one is on-policy distillation at selected intermediate layers. The student and every teacher use their own native output heads to turn that layer's state into next-word probabilities, with no trainable projection layers added.

To keep it cheap, each layer only compares the student's top sixteen candidate words, and each layer keeps its own candidate set, because the plausible words change with depth.

Part two is how to combine three teachers into one target. For each teacher, the authors compare two things: how that teacher shifted away from the base model during RL, and which way it now wants to push the student.

If those two directions agree, the teacher's advice lines up with what it actually specialized in, so it gets more weight. If they point opposite ways, its weight is zero. The weighted teacher predictions at that layer then become the student's target.

Direction is measured with a cosine similarity that's weighted by the student's probabilities and centered, so it captures changes in the relative preference between candidates, not overall probability level. The appendix gives a derivation for why this is the right measure.

Part three is choosing which layers to teach. Each update supervises just three intermediate layers: one slot explores the least-visited layer, and two go to the layers with the highest recent loss, tracked with an exponential moving average.

The nice part is that those losses are computed during training anyway, so layer selection needs no extra diagnostic passes. At the output layer, the method keeps MOPD-Router's approach, and both losses are optimized together.

### Results

The setup. There are three students: DeepSeek-R1-Distill-Qwen at one point five B and seven B, and SmolLM3-3B. Each student gets three RL specialists trained from the same base, for math, coding, and instruction following.

The training is small. Each Qwen student sees twenty-four hundred prompts, eight hundred per domain, and SmolLM3 sees about fifty thousand. Training is short too: one hundred fifty updates at one point five B and three B, one hundred at seven B. At each scale, every method shares the same student, teachers, prompts and update budget.

For evaluation, math uses AIME 24, AIME 25 and AIMO. Coding uses LiveCodeBench, CodeContests and CodeElo. Instruction following uses IFEval and IFBench.

The key metric is recovery. There's a capability gap between the base model and the specialists, and recovery is the share of that gap the distilled student closes. Above one hundred percent means the student beat the specialist on that measure.

Table 1 has the results. Depth-MOPD's overall recovery is ninety-one point seven nine percent at one point five B, eighty-eight point nine four at three B, and eighty-nine point eight six at seven B. That's the roughly ninety percent the paper reports.

Against domain-routed MOPD, overall recovery is eight point two to fourteen point five percentage points higher. Against MOPD-Router, it's higher by fourteen point five nine, six point one six, and eleven point one four points at the three scales.

On both Qwen students, Depth-MOPD ranks first on overall score, mean recovery and overall recovery. Against Latent-MOPD, the strongest baseline by overall score, overall recovery goes from eighty-four point zero zero to ninety-one point seven nine at one point five B, and from eighty-eight point six seven to eighty-nine point eight six at seven B.

One interesting result: the merged student beats the coding specialist's own coding average at all three scales. The margin is biggest at one point five B, seventeen point seven zero versus thirteen point six one. At three B and seven B it's only zero point nine nine and zero point three zero points.

### Comparison

Now the controlled comparisons. First, layer selection on the one point five B model: supervise all layers every update, pick the same number of layers at random, or pick them dynamically by loss. These ablations use a trimmed benchmark suite, so the numbers differ from Table 1.

Dynamic selection reaches ninety-three point four two percent overall recovery, six point eight five points above random selection at nearly identical compute. It's four point six zero points above supervising all layers, while using thirty-nine point seven percent fewer GPU-hours, at one point six six times the throughput.

Second, what should the middle layers be aligned to? With dynamic selection, aligning next-word predictions beats aligning hidden-state vectors by nine point five two points of overall recovery at one point five B, and seven point zero zero points at seven B.

And the two choices compound. At seven B, changing only the target or only the layer selection leaves overall recovery near seventy-nine percent. Changing both takes it to eighty-five point five seven.

The appendix answers an obvious question: could you just widen the output layer's candidate set instead? No. Output-only MOPD with eight to thirty-two candidates stays between seventy-nine point seven eight and eighty-two point three nine percent, while every Depth-MOPD setting is above ninety-three.

Finally, how do the teachers share the work? The authors measure an effective number of experts, roughly how many teachers a token is listening to. Once training starts, the middle layers settle at one point seven to one point nine, with sixty-seven to seventy-two percent of tokens blending several teachers. The output layer sits around one point five, with fewer than half of tokens mixing.

In the early layers, all three domains use nearly the same balanced mix. Deeper in, they split apart. At the output, instruction prompts put seventy-five point eight percent of the weight on the instruction specialist, coding prompts put sixty-seven point eight percent on the coding specialist, and math prompts lean on the coding specialist as well as the math one.

My read is that this analysis is the most convincing part of the paper. It shows that routing teachers only at the output, or only by prompt type, really does throw information away, because the right teacher changes with depth.

### Limitations

The paper has no separate limitations section. These points come from its own tables.

First, it doesn't win everywhere. On SmolLM3-3B, Latent-MOPD reaches one hundred one point eight two percent overall recovery, well above Depth-MOPD's eighty-eight point nine four, and also has the higher overall score. The claim of leading all three aggregate metrics applies to the two Qwen students.

Second, math doesn't always improve. At seven B, Depth-MOPD's math recovery is seventy-three point two four percent, below plain MOPD at seventy-five point six two, and below Latent-MOPD at eighty-two point eight one.

Third, the scale is small. The largest student is seven B, there are three teachers, and training runs one hundred to one hundred fifty updates. Bigger models, more teachers, or longer training weren't tested.

Fourth, on the Qwen students, some of the base and specialist reference scores reuse archived evaluation runs with different generation-length caps than the student's evaluation, and recovery is computed from those reference scores.

### Future work

In the conclusion, the authors point to extending depthwise fusion to larger specialist pools and wider post-training regimes. The project page is on GitHub.

My read is that the paper's most valuable contribution is the observation that RL's changes concentrate in the middle layers. If that holds for larger models, merging specialists by looking only at the output layer won't be enough.

My read is also that the evidence has clear bounds: seven B at most, three teachers, a hundred-odd updates, and no win over Latent-MOPD at three B. That's a long way from frontier post-training scale, and whether it scales is a question for follow-up work.

That's today's Daily Frontier Papers. The paper is linked in the description.

