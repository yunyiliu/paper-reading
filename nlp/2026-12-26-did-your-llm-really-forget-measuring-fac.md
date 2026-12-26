# Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training

**大模型遗忘可能被算多了**

- 论文 Paper: [arXiv 2612.38888](https://arxiv.org/abs/2612.38888)
- 单位 Affiliation: 特伦托大学 · 纽伦堡工业大学 · Inria 等
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-26
- 视频 Videos: [YouTube 中文](https://youtu.be/sm6T-D8Knkk) · [YouTube English](https://youtu.be/iiOzhk3r020) · [B站](https://www.bilibili.com/video/BV1WeSEziEFp)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇特伦托大学、纽伦堡工业大学等机构的论文，题目是一个问题，你的大模型真的忘了吗？论文页眉标注，这是 ICLR 2027 的会议论文。

它研究的是一个很多人默认存在的现象，模型经过后训练，会不会把预训练时学到的事实忘掉。作者的结论有点反直觉，以前的测法，可能会把遗忘算多不少。

### 问题

先说背景。现在的大模型训练分两段，预训练阶段，模型读海量文本，学到语言结构和大量世界知识。后训练阶段，主要是改变模型的默认行为，比如按格式回答、听从指令、符合人的偏好、学会长链推理。

一般认为，后训练不怎么教模型新知识，但它可能有副作用，把预训练学到的东西覆盖掉，这就是所谓的灾难性遗忘。如果能在训练过程中尽早发现遗忘，就能省下事后重新训练这类成本。

### 以前的方法

以前主要有两类测法。第一类是比较整体准确率，后训练前在一个问答集上答对多少，后训练后答对多少，差值就当成遗忘。

问题在于，整体准确率会互相抵消。有的事实变好了，有的事实变差了，平均下来可能纹丝不动。这张图最左边一格，画的就是这种情况。

第二类更细，逐题去看，后训练前答对、后训练后答错，就记为遗忘。但作者指出，这些工作用的是贪心解码，每道题只看一次输出，忽略了采样的随机性。而且它们只比较训练前后两个点，看不到中间发生了什么。

### 核心想法

这篇论文换了一个角度。它不把模型会不会一个事实当成是或否，而是当成一个概率，就是同一个问题问很多遍，模型答对的概率有多大。

具体做法是，每个问题采样 128 次回答，用答对的比例估计这个概率。然后不只看训练前后，而是在后训练过程中的很多个中间检查点上都测一遍，看每个事实的概率怎么变。

在这个基础上，作者提出一个新的遗忘度量，单位是 bit，而且是一个有统计保证的下界，思路是宁可少算，也不多算。

### 方法

先看实验对象。要看中间过程，就需要公开了后训练中间检查点的模型。作者找到三个，Olmo-3-7B、SmolLM3-3B 和 K2-Horizon-7B，一共测了 55 个检查点。

测试题来自三个事实问答集，EntityQuestions、SimpleQA Verified 和 Incompressible Knowledge Probes，都是比较难的闭卷问答，事实大多来自维基数据。论文说，为了写这篇文章，一共生成了大约 1 亿条回答。

判断对错用的是精确匹配，回答和某个标准答案完全一致才算对。作者另外抽了 1000 条被判错的回答，用大模型复核，其中 3.4% 其实是对的，也就是漏判。

为了判断波动是不是采样运气，作者做了一个对照，假设每个事实的真实概率在整个训练中都不变，用二项分布模拟出很多条轨迹，再和真实观测比较。

对遗忘本身，论文把模型对一个事实的知识，定义成它答对的概率，相对于从所有可能答案里随便挑一个，提高了多少，用 bit 来算。训练前后的知识差，就是两个答对概率之比，取以 2 为底的对数。

但真实概率很难测准，尤其是那些很难想起来的事实。所以作者不直接估计它，而是用训练前模型概率的下界，除以训练后模型概率的上界，这两个界用 Clopper-Pearson 置信区间来算。

这样得到的数，以至少 1 减 α 的概率，不会超过真实的遗忘量。论文还给了一个公式，告诉你训练后的模型要连续答错多少次，才能确认它至少丢了几个 bit。

换个说法，丢 4 个 bit，就是答对的可能性降到原来的十六分之一。

### 实验和效果

第一个发现，单个事实的记忆一直在晃。这张热力图里，每一行是一个事实，横轴是检查点，颜色是答对概率相对它自己最低点的高低，可以看到很多事实忽高忽低，并不是一路往下掉。

论文用相邻检查点之间的均方根差来衡量波动。SmolLM3 在 EntityQuestions 上是 7.3%，如果看每个事实最大的那一次跳变，SmolLM3 在 IKP 上的均方根能到 28.3%。

可整体准确率几乎是平的，只有 K2-Horizon-7B 从强化学习切换到监督微调的时候，有一次明显下降。

那波动是不是因为后训练数据里，刚好出现了这些事实。作者查了三个模型的后训练数据，EntityQuestions 的测试事实出现的比例，只有 0.5%、2.5% 和 0。

更极端的实验是，只用数学题去微调模型，和这些事实完全无关。结果在 Qwen3.5-9B 上，EntityQuestions 里有 27.4% 的事实变好了，14.9% 的事实变差了。所以作者认为，波动不是数据污染造成的。

那是不是采样运气。和二项分布的模拟比，真实波动大约是模拟值的 2 倍，比如 SmolLM3 在 IKP 上，是 10.9% 对 3.06%，九组对比全部统计显著。也就是说，模型答对每个事实的概率，确实在训练中变来变去。

第二个发现，如果按以前的定义，128 次都没答对就算忘了，那很多事实会忘了又想起来，有的消失很久，到训练最后又冒了出来。

但这里面很大一部分是采样运气。比如 Olmo 在 IKP 上，忘了又想起来的事实占 46.3%，模拟出来是 41.4%。K2-Horizon-7B 的观测值，三组全部低于模拟值，九组对比里只有四组显著。

逐个事件检验更明显，6633 次忘了又想起来的事件里，只有 43 次，也就是 0.65%，能证明答对概率真的下降了。原因很简单，128 次里答对一到四次，在统计上和一次都没答对分不开。

第三个发现最直接。把训练后模型的采样次数翻一倍，平均有 27.3% 的遗忘判断会被推翻，翻两番，是 47.7%。

在最极端的设置下，训练前只采样 1 次，训练后采样 1024 次，被判为遗忘的事实里，有 94.7% 到 99.5% 的判断被推翻。

再看新度量。图 6b 显示，采样少于 16 次时，它不会确认任何遗忘，因为不确定性太大。采样到 1024 次，Olmo、SmolLM3 和 Qwen3.5-35B-A3B，分别有 182、267 和 185 个事实，被确认至少丢了 1 个 bit。

论文还在一个更大的模型上做了验证，K2-Horizon-375B-A23B，总参数 3750 亿、激活参数 230 亿的混合专家模型。在同样的四个检查点上，它的波动依然是采样模拟值的 2.6 到 3 倍，而忘了又想起来的比例，和采样运气分不开。

### 和以前方法的对比

再和以前常用的二值遗忘标准比，就是训练前答对过、训练后一次没答对，就算忘了。作者在一组模拟事实上比较，二值标准在采样很少时就会标出遗忘，新度量则先标为无法判断，采样到 64 次，这些事实全部被确认至少丢了 2 个 bit。

一致性也更好。同一个模型独立测两次，新度量两次结论一致的比例，高于二值标准。

还有一个本质区别。只要训练后的概率不是零，采样次数越多，二值标准标出的遗忘就越少，最后趋近于零，而新度量会越来越接近真实的遗忘量。

不过，新度量也躲不开波动。在 SmolLM3 的 IKP 上，单个检查点确认的遗忘，只有 57.2% 在后面的检查点被再次确认。要求连续 4 个检查点都确认，这个比例升到 92.3%。

我的判断是，这篇真正的贡献，是把遗忘从一次测验的结果，变成了一个需要统计证据的结论。以后再看到某种训练方法导致模型遗忘的说法，值得先问一句，每道题采样了多少次。

### 局限

作者自己列了三条。第一，判对错本身有误差。在被确认至少丢了 1 个 bit 的事实里抽查被判错的回答，有 13.1% 其实是对的，把有漏判的事实排除后，Olmo 被确认的遗忘从 182 个降到 157 个，作者说结论不变。

第二，Clopper-Pearson 不是最紧的界，换别的界可能估得更准。第三，只研究了三个模型的训练轨迹，因为公开中间检查点的模型本来就很少。

附录里还有一个细节，开不开思考模式会影响结果。Qwen3.5 开启思考后，被确认遗忘的事实从 214 个降到 185 个。

### 未来方向

作者认为，这些发现不只要求重新思考怎么测遗忘，还要考虑知识波动会怎样影响机器遗忘，也就是让模型主动删掉某些知识，以及安全对齐方法的效果评估。

他们把寻找更紧的界，留给了后续工作。附录里还提到，在不同的推理配置下深入测试模型，是一个新的研究方向。代码已经在 GitHub 公开。

我的判断是，如果你在做后训练，这篇最实用的提醒是，别看到某道题答不出来，就断定模型忘了，先多采样几次。代价是算力，每道题上百上千次采样，整篇论文用了约 1 亿条回答，而且分析主要集中在 350 亿参数以内的模型，要在大模型训练中途频繁做这种监控，并不便宜。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Trento, the University of Technology Nuremberg and their collaborators, and its title is a question: did your LLM really forget? The header marks it as a conference paper at ICLR 2027.

The topic is something most of us take for granted: post-training makes a model lose some of the facts it picked up in pretraining. The authors' conclusion cuts against that. The way we usually measure forgetting, they argue, can count substantially more of it than is really there.

### Problem

Some background first. Modern LLM training has two phases. In pretraining, the model reads huge amounts of text and soaks up language structure and a lot of world knowledge. Post-training mostly changes default behavior: following answer templates and instructions, matching human preferences, reasoning through long chains of thought.

The common view is that post-training teaches few new facts, but it can overwrite what pretraining built. That's catastrophic forgetting. If you could flag it early during training, you'd avoid expensive fixes like retraining later on.

### Prior work

There have been two main ways to measure it. The first compares aggregate accuracy: how many questions the model got right on a QA set before post-training, how many after, and the gap counts as forgetting.

The trouble is that averages hide things. Some facts get better, others get worse, and the mean barely moves. The leftmost panel of this figure shows exactly that.

The second approach goes question by question: right before, wrong after, and it counts as forgotten. But the authors point out that these studies use greedy decoding, one answer per question, so they ignore sampling noise. And they only compare two checkpoints, so they can't see what happens in between.

### Key idea

This paper changes the framing. Whether a model knows a fact isn't treated as yes or no. It's a probability: ask the same question many times, and how often does the model get it right?

Concretely, they sample one hundred twenty-eight answers per question and use the fraction that's correct as the estimate. And instead of just before and after, they measure at many intermediate checkpoints along post-training, so they can watch each fact's probability move.

On top of that, they propose a new forgetting metric, measured in bits, which is a statistically certified lower bound. The design goal is to undercount rather than overcount.

### Method

Start with the models. To see the middle of training, you need models that published their intermediate post-training checkpoints. The authors found three, Olmo-3-7B, SmolLM3-3B and K2-Horizon-7B, for fifty-five checkpoints in total.

The questions come from three hard closed-book factual QA sets, EntityQuestions, SimpleQA Verified and Incompressible Knowledge Probes, with facts mostly drawn from Wikidata. The paper says writing it took roughly one hundred million generated answers.

Correctness is judged by exact match: an answer counts only if it matches one of the valid ground-truth answers. As a check, they took a thousand answers marked wrong and had an LLM judge re-grade them, and it flagged three point four percent as actually correct, so false negatives.

To tell whether the swings are just sampling luck, they build a control. Assume each fact's true probability never changes during training, simulate many trajectories from a binomial distribution, and compare those to what's actually observed.

For forgetting itself, the paper defines a model's knowledge of a fact as how much its chance of answering correctly beats picking uniformly among the valid answers, in bits. The knowledge lost between two models is then the base-two log of the ratio of their two correct-answer probabilities.

But true probabilities are hard to pin down, especially for facts the model rarely recalls. So instead of estimating them, the authors take a lower bound on the base model's probability and divide it by an upper bound on the post-trained model's, both from Clopper-Pearson confidence intervals.

The resulting number, with probability at least one minus alpha, never exceeds the true loss. The paper also gives a formula for how many wrong answers in a row the post-trained model must produce before you can certify at least a given number of bits lost.

To put the units in perspective, losing four bits means the model is sixteen times less likely to give the right answer.

### Results

Finding one: individual facts keep wobbling. In this heatmap each row is a fact, the horizontal axis is the checkpoint, and color is the probability of a correct answer relative to that fact's own minimum. Many facts go up and down rather than steadily declining.

They measure the wobble as the root-mean-square difference between adjacent checkpoints. For SmolLM3 on EntityQuestions it's seven point three percent, and if you take each fact's single biggest jump, the root mean square reaches twenty-eight point three percent for SmolLM3 on IKP.

Yet aggregate accuracy stays almost flat. The one clear dip is K2-Horizon-7B, when it switches from reinforcement learning to supervised fine-tuning.

Could the swings come from the facts showing up in the post-training data? The authors searched the three models' post-training sets and found only zero point five percent, two point five percent, and zero percent of the EntityQuestions test facts.

Then a more extreme test: fine-tune on math problems only, totally unrelated to these facts. On Qwen3.5-9B, twenty-seven point four percent of EntityQuestions facts got better, and fourteen point nine percent got worse. So, the authors conclude, contamination isn't the cause.

Is it sampling luck, then? Against the binomial simulation, the observed swings are about twice as large, for example ten point nine percent against three point zero six percent for SmolLM3 on IKP, and all nine comparisons are statistically significant. So the underlying probabilities really do move during training.

Finding two: under the old definition, where a fact is forgotten if none of the one hundred twenty-eight answers is right, many facts get forgotten and then come back. Some vanish for a long stretch and reappear only near the end of training.

But much of that is sampling luck. For Olmo on IKP, forgotten-then-recovered facts are forty-six point three percent, against forty-one point four in simulation. For K2-Horizon-7B, all three observed rates are below the simulated ones, and only four of the nine comparisons are significant.

Testing each event on its own makes it starker. Of six thousand six hundred thirty-three forget-and-return events, only forty-three, or zero point six five percent, show a significant drop in recall probability. The reason is simple: getting a fact right one to four times out of one hundred twenty-eight is statistically indistinguishable from never getting it right.

Finding three is the most practical. Double the post-trained model's sampling budget, and on average twenty-seven point three percent of forgetting calls get overturned. Quadruple it, and it's forty-seven point seven percent.

At the most lopsided setting, one sample from the base model and one thousand twenty-four from the post-trained one, between ninety-four point seven and ninety-nine point five percent of the facts labeled forgotten get overturned.

Now the new metric. Figure six b shows that below sixteen samples it certifies no loss at all, because the uncertainty is too large. At one thousand twenty-four samples, it certifies at least one bit lost for one hundred eighty-two facts in Olmo, two hundred sixty-seven in SmolLM3, and one hundred eighty-five in Qwen3.5-35B-A3B.

The paper also checks a much bigger model, K2-Horizon-375B-A23B, a mixture-of-experts with three hundred seventy-five billion total and twenty-three billion active parameters. On the same four checkpoints, its swings are still two point six to three times the simulated ones, and its forget-and-return rate is indistinguishable from sampling luck.

### Comparison

Compare that with the usual binary rule: right at least once before, never right after, so forgotten. On a set of simulated facts, the binary rule flags forgetting even at tiny budgets, while the new metric first leaves them unresolved, and by sixty-four samples it certifies every one of them at two bits or more.

It's also more consistent. Measure the same model twice independently, and the new metric agrees with itself more often than the binary rule does.

There's a deeper difference too. As long as the post-trained probability isn't zero, more sampling makes the binary rule flag fewer and fewer facts, heading toward zero, while the new metric converges toward the true loss.

Still, the new metric can't escape the wobble. For SmolLM3 on IKP, only fifty-seven point two percent of losses certified at one checkpoint are confirmed at later ones. Require four checkpoints in a row to agree, and that rises to ninety-two point three percent.

My read is that the real contribution here is turning forgetting from the result of a single quiz into a claim that needs statistical evidence. The next time someone says a training method made a model forget, the first question worth asking is how many samples per question they took.

### Limitations

The authors list three. First, grading has errors. In a spot check of facts certified to have lost at least one bit, thirteen point one percent of the answers exact match had marked wrong were actually correct, and excluding the affected facts drops Olmo's certified count from one hundred eighty-two to one hundred fifty-seven, with the conclusions unchanged, they say.

Second, the Clopper-Pearson bound isn't the tightest available, so other bounds might estimate more precisely. Third, they follow only three training trajectories, because few models publish intermediate checkpoints.

One more detail from the appendix: whether thinking is on changes the numbers. With thinking enabled, Qwen3.5 has one hundred eighty-five certified forgotten facts instead of two hundred fourteen.

### Future work

The authors argue these findings call for rethinking not only how forgetting is measured, but how knowledge fluctuations affect the evaluation of unlearning, meaning deliberately removing knowledge from a model, and of safety alignment.

They leave tighter bounds to future work. The appendix also points to testing models in depth across different inference configurations as a new research direction. The code is public on GitHub.

My read is that if you work on post-training, the most useful takeaway is simple: don't conclude a model forgot something because it missed a question, sample more first. The catch is compute: hundreds or thousands of samples per question, about a hundred million answers for the whole paper, and analysis mostly on models of thirty-five billion parameters or less. Running this kind of monitor often in the middle of a large training run won't be cheap.

That's today's Daily Frontier Papers. The paper is linked in the description.

