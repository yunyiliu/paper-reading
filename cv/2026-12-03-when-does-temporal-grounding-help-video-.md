# When Does Temporal Grounding Help Video Reasoning?

**模型指给你看的未必是它用的**

- 论文 Paper: [arXiv 2611.37452](https://arxiv.org/abs/2611.37452)
- 单位 Affiliation: 特伦托大学
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-03
- 视频 Videos: [YouTube 中文](https://youtu.be/fdaHobdlrPM) · [YouTube English](https://youtu.be/Lqs7ha4Dv2Y) · [B站](https://www.bilibili.com/video/BV1EukrziEt5)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇意大利特伦托大学的论文，题目是，时间定位什么时候真的能帮到视频推理。

它问的问题很简单，视频模型告诉你，它是看了哪一段才得出答案的，那它的答案，到底是不是从那一段来的。

### 问题

先解释一个词，时间定位推理，英文缩写 TGR。模型回答关于视频的问题之前，先写出它依据的是哪一段，比如第 27 秒到第 50 秒，然后再给答案。有点像思维链，把中间步骤摆出来给人看。

问题在于，答对了，不代表真的用了那一段。论文开头这个例子，Video-Thinker 预测的片段根本没覆盖到证据，推理里还说答案是 B，最后却输出了正确答案 D。

作者先做了一个小测试。在 Video-Oasis 这个评测上，把模型自己预测的片段删掉，再和删掉一段同样长的随机片段比，七个开源模型的准确率只差 2 到 7.8 个百分点，而且都远高于瞎猜和只看文字的水平。

作者给这个性质起了个名字，叫 grounding reliance，可以理解成依赖度，也就是答案在多大程度上，依赖模型自己指出的那一段。

### 以前的方法

现在的 TGR 模型大致分两类。单轮模型在推理里直接写时间戳，一次给出答案，多轮模型像 Agent 一样，先裁出一段，放大重看，再回答。大多数用强化学习训练，常见的是 GRPO，奖励要么只看答案对不对，要么再加上预测片段和标注片段的重叠度，也就是 IoU，交并比。

评测也是两个分数，答案对不对，片段和标注重不重合。论文指出，这两个分数各算各的，模型完全可以片段找对了，答案却是从别的画面，甚至只从题目文字里猜出来的。

更麻烦的是，现有的基准本身就测不出依赖度。作者在四个常用基准上，把标注的证据片段删掉，Qwen2.5-VL-7B 在原本答对的题上，准确率还有 90% 左右，只比随机删一段低一点。不看视频、只看题目和选项，也能答对大约 40%。

### 核心想法

这篇的核心想法是，别只看模型指得准不准，要直接动手检查，删掉它指的那一段，它还答不答得出来。

为此作者先做了一个基准，叫 ReliaNeedle，大海捞针式的。把一段真实的动作片段当作针，插进一段无关的视频里，问题只能靠这根针回答，人工检查后留下 725 道题。删掉针之后，Qwen2.5-VL-7B 的准确率掉到 30% 以下，接近瞎猜的 25%。

另一样是一个指标，叫 ReGAP，依赖差距。它不需要任何标注。

### 方法

ReGAP 怎么算。先让模型看完整视频，得到一个答案。然后删掉它预测的那一段，看它对这个答案的概率还剩多少，作为对照，再随机删掉同样长的一段，重复三次，取平均。

两边的概率都换成 logit 再相减，如果删预测片段比随机删伤得更重，差值就是正的。最后再除以模型本身的自信程度，这样不同模型之间就能比较。

读法很直观。ReGAP 等于 0，说明预测片段和随机画面没区别，小于 0，说明答案其实来自片段以外，等于 1，大致相当于删掉片段后，答案的概率掉到一半左右。

作者在 ReliaNeedle 上验证了这把尺子。把片段从针的位置挪开，ReGAP 就下降，完全挪到背景上就变成负数，把片段放宽或者收窄，正好和针一样宽的时候最高。附录里还请人给六个模型打分，人工排名和 ReGAP 的排名基本一致。

接下来找原因。作者认为，问题出在训练数据。他们审查了这些模型用的训练集，删掉标注片段之后，准确率还有 81.9% 到 90.8%。也就是说，标注的片段往往不是回答所必需的，模型学会了报一个片段，却不用它。

解决办法叫证据认证。请两个多模态大模型当裁判，只给它们看标注片段，必须答对，这叫充分，把片段从视频里删掉，必须答错，这叫必要。两个裁判都通过，样本才保留。

作者把它用在一个两万条的现有训练集混合上，只有大约 10%，也就是 2000 条通过。只用这 2000 条微调，ReGAP 从 0.60 升到 0.75，用全部两万条，反而降到 0.44，随机挑 2000 条，是 0.48。

但 2000 条太少，提升不了定位和准确率。所以作者搭了一条自动流水线，叫 RelyGen，处理大量没有片段标注的视频问答数据。先去掉不看视频就能答的题，再把问答改写成一句事件描述，给视频分段生成文字描述，按描述检索候选片段，让两个不同的定位模型各自去找，两者重合度超过 0.7 才保留，最后再过一遍证据认证。

最终得到一个两万条的训练集，叫 EviCe。在 EviCe 上删掉标注片段，Qwen2.5-VL-7B 的准确率只剩 13.6%，而在原来那些训练集上，是八成到九成。

### 实验和效果

先看诊断结果，在表 1。作者测了十个开源 TGR 模型，每个都和自己的底座模型比。大多数模型准确率比自己的底座高，但依赖度，除了 Video-o3 略高一点，而且这点差别在统计上并不显著，其余九个全都比底座低。

举个例子，底座 Qwen2.5-VL-7B 的 ReGAP 是 0.598。VisionCoach 准确率从 57.2 升到 65.8，ReGAP 却降到 0.468，Video-Thinker 更是降到 0 附近。而且就算片段找对了，每个 TGR 模型的依赖度也都比底座低。

再看数据的效果，在表 3。用 EviCe 里的一万条微调底座，ReliaNeedle 上的 ReGAP 从 0.60 升到 0.85，用两万条升到 1.07，准确率和定位也一起涨。同样的两万条，不做认证，ReGAP 只有 0.42。

拿 EviCe 继续训练两个现成的 TGR 模型，VideoChat-R1.5 和 LOVE-R1，ReliaNeedle 上的 ReGAP 都翻了一倍多，比如 LOVE-R1 从 0.49 到 1.20，准确率也从 58.5 升到 62.1。

训练方法上，作者比较了三种做法，直接强化学习，只做监督微调，也就是 SFT，以及先 SFT 再 GRPO。结论是，没有 SFT 打底，直接做强化学习，依赖度一直远低于 SFT。

奖励设计更有意思。从同一个 SFT 起点出发，奖励答案的话，准确率涨了，ReGAP 却一路下降，只奖励定位的重叠度、完全不奖励答案，准确率涨得差不多，ReGAP 反而上升。作者的解释是，奖励答案时，片段找错、但碰巧答对也有奖，模型就学会了不用片段。

最后回到标题那个问题。作者在强化学习里加入纯定位数据，最多一万条，只奖励定位。先做过 SFT 的模型，Video-Oasis 准确率从 34.7% 升到 36.8%，没有 SFT 打底的模型，准确率不涨，ReGAP 还从 0.15 降到 0.11。

推理时也做了实验，看这张图。在预测片段找错的题上，直接把它换成正确的证据片段。作者训练的模型，准确率提高了 22.6 和 21.4 个百分点，而 Video-Thinker 和 Video-o3 只提高了 1.6 和 3.4。

### 和以前方法的对比

放在一起看，以前的 TGR 工作，主要靠更好的奖励或更多数据，把定位分和准确率往上推。这篇说的是，两个分数都在涨，答案和片段之间的联系却可能变弱了。

也要看到代价。在 Qwen2.5-VL-7B 单轮设置下，只奖励答案、不做 SFT 的强化学习，在 ReliaNeedle 上准确率是 64.1，高于作者推荐方案的 60.8，只是依赖度低得多。不过在 Video-Oasis 上，是作者的方案更高，34.7 对 32.56。

我的判断是，这篇最有价值的是 ReGAP 这把尺子。它不需要标注，只要模型给出片段就能测，能直接告诉你，模型给你看的那一段，是不是它真正用的证据。对靠这个片段去核查答案的人来说，这比准确率多一两分更重要。

我的判断是，只奖励中间步骤、不奖励最终答案，这个结论可能不只适用于视频。只要奖励只看最终答案，模型就有动机走捷径，中间步骤就容易变成摆设。不过论文本身只在视频上做了验证。

### 局限

作者自己写了两条局限。第一，训练的模型只有 70 亿到 90 亿参数，大多来自 Qwen 家族，在 GLM 上只跑了一部分实验，多轮实验也只用了一种 Video-o3 式的 Agent，更大的模型和别的 Agent 设计都没测。

第二，EviCe 只有两万条，规模受限于算力，因为每条候选都要跑好几个大模型，数据再多会怎样，还没验证。

还有两点论文里写到的限制。论文评测的全是选择题，开放式回答怎么算 ReGAP，作者留到以后。ReGAP 的成本也更高，每道题要调用 5 次模型，只算准确率只要 1 次。

另外，模型也可能非常依赖一个错误的片段，所以作者提醒，ReGAP 要和准确率、定位一起看。绝对分数也不高，论文表格里，各个模型在 Video-Oasis 上的准确率，都不到 40%。

### 未来方向

作者的结论是，时间定位只有在答案依赖它的时候，才真正帮到视频推理，所以以后的 TGR 模型，评测和训练都应该把依赖度，和准确率、定位放在一起考虑。

我的判断是，下一步值得看的，是这套方法在更大的模型、开放式问答上还成不成立，以及别的团队会不会开始把 ReGAP 和准确率一起报告。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Trento in Italy, and its title is a question: when does temporal grounding actually help video reasoning?

Here's the question underneath it. When a video model tells you which part of the video it used, does its answer really come from that part?

### Problem

First, a term. Temporally grounded reasoning, or TGR, means the model writes down the span of video it's relying on, say from second twenty-seven to second fifty, and only then gives its answer. It's a bit like chain of thought: the intermediate step is out in the open.

The catch is that a right answer doesn't prove the span was used. In the paper's opening example, Video-Thinker points at a span that misses the evidence entirely, its reasoning even says the answer is B, and then it outputs the correct answer, D.

The authors start with a quick test. On the Video-Oasis benchmark, they delete each model's own predicted span, and compare that with deleting a random span of the same length. Across seven open models, accuracy differs by only two to seven point eight points, and stays far above random guessing and text-only answering.

They give this property a name: grounding reliance. It's how much the answer depends on the span the model itself pointed to.

### Prior work

Today's TGR models come in two flavors. Single-turn models write timestamps into their reasoning and answer in one pass. Multi-turn models act like agents: they crop a segment, re-watch it more closely, then answer. Most are trained with reinforcement learning, usually GRPO, rewarding either the answer alone or the answer plus the overlap between the predicted and annotated spans, measured as IoU, intersection over union.

Evaluation uses those same two scores: is the answer right, and does the span overlap the annotation. The paper's point is that each score is computed on its own. A model can find the right span and still take its answer from other frames, or from the question text alone.

Worse, existing benchmarks can't measure reliance at all. On four common benchmarks, deleting the annotated evidence span still leaves Qwen2.5-VL-7B at around ninety percent accuracy on the questions it got right, only a little below deleting a random span. And with just the question and options, no video, it gets around forty percent.

### Key idea

The key idea is simple: don't just ask whether the model pointed to the right place. Delete the place it pointed to, and see whether it can still answer.

To do that, the authors first build a benchmark called ReliaNeedle, in the needle-in-a-haystack style. A real action clip, the needle, is inserted into an unrelated video, and the question can only be answered from the needle. After human checking, seven hundred twenty-five questions remain. Remove the needle, and Qwen2.5-VL-7B drops below thirty percent, near the twenty-five percent of random guessing.

The second piece is a metric called ReGAP, the reliance gap. It needs no annotations.

### Method

Here's how ReGAP works. The model watches the full video and gives an answer. Then you delete its predicted span and check how much probability it still puts on that answer. As a control, you delete a random span of the same length instead, three times, and average.

Both probabilities go through a logit and get subtracted. If deleting the predicted span hurts more than deleting a random one, the difference is positive. Finally it's divided by how confident the model is in general, so different models can be compared.

Reading it is intuitive. A ReGAP of zero means the predicted span is no more special than random frames. Below zero means the answer actually comes from outside the span. A ReGAP of one roughly means that deleting the span drops the answer's probability to about one half.

They validate the metric on ReliaNeedle. Slide the span away from the needle and ReGAP falls, turning negative once it sits on background only; make it wider or narrower, and ReGAP peaks when it matches the needle exactly. In the appendix, human raters scored six models, and their ranking closely matches ReGAP's.

Next, the diagnosis of why. The authors point at the training data. They audited the training sets these models use: delete the annotated span, and accuracy still sits between eighty-one point nine and ninety point eight percent. So the annotated spans often aren't needed for the answer, and models learn to report a span without using it.

The fix is called evidence certification. Two large multimodal models act as judges. Shown only the annotated span, they must answer correctly; that's sufficiency. With the span deleted from the video, they must answer wrong; that's necessity. A sample is kept only if both judges pass.

Applied to a twenty-thousand-sample mix of existing training sets, only about ten percent, two thousand samples, survive. Fine-tuning on just those two thousand raises ReGAP from zero point six zero to zero point seven five. Training on all twenty thousand lowers it to zero point four four, and a random two thousand gives zero point four eight.

But two thousand samples are too few to improve grounding or accuracy. So the authors built an automatic pipeline, RelyGen, that starts from plentiful video QA data with no span labels. It drops questions answerable without the video, rewrites each question and answer into an event description, retrieves candidate clips by their captions, has two different grounding models localize the event, keeps the span only if they agree with an IoU above zero point seven, and then runs evidence certification.

The result is a twenty-thousand-sample training set called EviCe. Delete the annotated span on EviCe, and Qwen2.5-VL-7B falls to thirteen point six percent accuracy, compared with eighty to ninety percent on the older training sets.

### Results

First, the diagnosis, in Table 1. Ten open TGR models were tested, nine built on Qwen2.5-VL-7B and one on Qwen3-VL-4B. Most beat their base model on accuracy, but on reliance only Video-o3 comes out slightly higher, a difference that isn't statistically significant, and the other nine are all below their base.

For example, the base Qwen2.5-VL-7B has a ReGAP of zero point five nine eight. VisionCoach lifts accuracy from fifty-seven point two to sixty-five point eight, but its ReGAP drops to zero point four six eight, and Video-Thinker falls to about zero. Even when the span is right, every TGR model relies on it less than its base model does.

Now the data, in Table 3. Fine-tuning the base model on ten thousand EviCe samples raises ReGAP on ReliaNeedle from zero point six zero to zero point eight five, and twenty thousand takes it to one point zero seven, with accuracy and grounding improving too. The same twenty thousand samples without certification reach only zero point four two.

They also continue training two existing TGR models, VideoChat-R1.5 and LOVE-R1, on EviCe. ReGAP on ReliaNeedle more than doubles for both. LOVE-R1, for instance, goes from zero point four nine to one point two zero, and its accuracy from fifty-eight point five to sixty-two point one.

On training recipes, they compare three options: reinforcement learning straight away, supervised fine-tuning alone, or SFT followed by GRPO. Without SFT first, reinforcement learning leaves reliance far below the SFT level.

The reward result is the interesting one. From the same SFT starting point, rewarding the answer raises accuracy but ReGAP keeps falling. Rewarding only grounding overlap, never the answer, raises accuracy by a similar amount while ReGAP goes up. The authors' explanation: an answer reward also pays off when the span misses but the answer happens to be right, so the model learns it can skip the span.

Finally, the title question. The authors add pure grounding data to reinforcement learning, up to ten thousand samples, rewarding only grounding. The model that had SFT first improves Video-Oasis accuracy from thirty-four point seven to thirty-six point eight percent. The model without SFT gains nothing, and its ReGAP falls from zero point one five to zero point one one.

They also test this at inference, shown in this figure. On questions where the predicted span missed, they swap in the correct evidence span. The authors' models gain twenty-two point six and twenty-one point four points of accuracy, while Video-Thinker and Video-o3 gain only one point six and three point four.

### Comparison

Put together: earlier TGR work mostly pushed grounding and accuracy scores up, with better rewards or more reasoning data. This paper says that while both scores rise, the link between the answer and the span can actually get weaker.

There's a cost to note. In the single-turn Qwen2.5-VL-7B setting, reinforcement learning with an answer reward and no SFT reaches sixty-four point one accuracy on ReliaNeedle, above the sixty point eight of the recipe the authors recommend, though with far lower reliance. On Video-Oasis, the authors' recipe is ahead, thirty-four point seven versus thirty-two point five six.

My read is that the most valuable thing here is ReGAP as a measuring stick. It needs no labels, works on any model that outputs a span, and tells you directly whether the span a model shows you is the evidence it actually used. For anyone checking answers by looking at that span, that matters more than a point or two of accuracy.

My read is that the lesson about rewarding the intermediate step, not the final answer, may reach beyond video. Whenever the reward only looks at the final answer, the model has a reason to take shortcuts, and the intermediate steps can turn into decoration. The paper itself only tests this on video, though.

### Limitations

The authors list two limitations. First, the trained models are only seven to nine billion parameters, mostly from the Qwen family, with only part of the experiments repeated on GLM, and all multi-turn results use one Video-o3-style agent. Larger models and other agent designs remain untested.

Second, EviCe has twenty thousand samples, a size set by compute, since every candidate goes through several large models. What happens with more data is untested.

The paper notes two more constraints. Every question it evaluates is multiple choice; how to compute ReGAP for open-ended answers is left for later. And ReGAP costs more: five model calls per question, against one for plain accuracy.

Also, a model can rely heavily on a wrong span, so the authors say ReGAP should be read together with accuracy and grounding. And absolute scores are low: in the paper's tables, every model stays under forty percent accuracy on Video-Oasis.

### Future work

The authors' conclusion: temporal grounding helps video reasoning only when the answer relies on it, so future TGR models should be evaluated and trained for reliance, alongside accuracy and grounding.

My read is that the next thing to watch is whether this holds for larger models and open-ended questions, and whether other groups start reporting ReGAP next to accuracy.

That's today's Daily Frontier Papers. The paper is linked in the description.

