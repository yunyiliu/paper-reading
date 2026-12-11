# More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation

**老师懂得更多学生却没学更好**

- 论文 Paper: [arXiv 2611.36826](https://arxiv.org/abs/2611.36826)
- 单位 Affiliation: 中国科学院自动化研究所
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-02
- 视频 Videos: [YouTube 中文](https://youtu.be/SDnBYHsGHfE) · [YouTube English](https://youtu.be/6L6KsFJV2TE) · [B站](https://www.bilibili.com/video/BV1ir1kz5E7W)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中国科学院自动化研究所的论文，标题直译过来是，老师知道得越多，监督反而越不可靠。

它研究的是现在很常用的一种训练方法，在线蒸馏，然后问了一个看起来答案很显然的问题，给老师更多信息，学生是不是一定学得更好。

### 问题

先解释在线蒸馏，英文叫 on-policy distillation，简称 OPD。做法是让学生模型自己写回答，再让老师模型给这段回答里的每个 token 打分，老师觉得好的 token 往上推，觉得不好的往下压。

在这个基础上，有一种升级做法，叫特权蒸馏。训练的时候，把标准答案，或者支撑答案的证据文档，额外只给老师看，学生看不到。大家的直觉是，老师知道得越多，打分就越准，学生学得越好。

作者发现，在多跳检索问答上，这个直觉不成立。多跳的意思是，一个问题要把好几篇文档的信息串起来才能答出来。给老师加上标准证据之后，学生不一定学得更好，有时反而更差。

### 以前的方法

传统的知识蒸馏，是让学生模仿老师写好的示范答案。OPD 换了个思路，让老师去评学生自己写的东西，这样学生在自己真正会走到的地方、真正会犯的错误上得到指导。

最近不少工作在两条线上改进，一条是改 OPD 的目标函数，和挑选哪些 token 来训练，另一条是给老师一些只在训练时可见的答案、推理过程或者上下文。把这两条合在一起，看起来顺理成章。

但作者指出一个容易被忽略的区别。监督微调，也就是 SFT，直接训练正确答案本身。OPD 不训练老师的答案，它训练的是学生已经写出来的那些 token。老师知道的东西，能不能穿过这一步传到学生身上，并不清楚。

### 核心想法

论文的核心观点，可以用这张图说明。同一段学生回答，只看答案的老师，和看了证据的老师，会给里面的 token 打出不同的正负号。看证据的老师更懂行，但它给出的更新，不一定更有用。

作者把有用的监督拆成三道关。第一道叫可达，学生的回答里得真的出现正确答案。第二道叫投影，得能从这段自由发挥的回答里，把那个短答案准确抽出来。第三道叫兼容，老师给答案那几个 token 的分数，得是往上推，而不是往下压。

这三道关是串联的。答案没写出来，OPD 就没法训练它，抽不出来，就没法对准它，分数是负的，就等于往反方向更新。

### 方法

实验设计是严格对照的。学生是 Qwen3-14B，用 LoRA 微调。表 1 的主实验里，老师和学生是同一个模型，区别只在老师的提示里多给了什么。

老师有几种版本。只看标准答案的，叫答案老师。看全部标准证据加答案的，叫证据老师。还有一种，只看学生检索结果里已经有的那部分证据。除了老师多看的东西，学生模型、检索到的文档、训练样本和训练预算全都一样。

训练信号是这样算的。在学生写出的每个位置，看老师给这个 token 的概率，比学生自己给的高还是低，高就是正分，往上推，低就是负分，往下压。

测试用了四个数据集，HotpotQA、2WikiMultiHopQA、MuSiQue，还有一个由选择题改成的 QASC，指标是 F1 和完全匹配率。学生每次最多生成 32 个 token。

### 实验和效果

先看第一个结果，表 1。在 HotpotQA 的诊断集上，不给老师任何特权，训练后学生的 F1 是 44.87。只给答案，是 62.82。给全部证据加答案，反而降到 61.33。只给学生能看到的那部分证据加答案，只有 50.26。

换到完整的开发集，跑三个随机种子，答案老师平均 69.33，证据老师 67.28，差 2.05 分，而且三个种子里，答案老师每一次都赢。

另外两个数据集上，MuSiQue 证据老师低 2.72 分，2Wiki 高 0.13 分，基本打平。所以作者的第一个结论是，多给老师信息，不能稳定地让 OPD 变好，有时反而变差。

那问题出在哪。先看可达。在 HotpotQA 上，每道题采样八次，把生成长度从 32 个 token 放宽到 128，至少有一次出现正确答案的比例，从 69.3% 升到 81.1%。

但写出来了，不等于能抽出来。能抽出完全正确短答案的比例，只从 41.1% 升到 47.3%。也就是说，超过三分之一的样本，还是抽不出准确答案。

最关键的是第三关，兼容。作者让证据老师在学生的两个回答里挑一个，在 782 条严格对照的记录里，它挑中正确答案的比例是 60.36%，随机挑是 56.14%。说明老师确实更会判断。

可是在老师挑中、而且答案完全正确的 472 条里，有 57.63% 的答案部分，拿到的总分是负的，整段回答总分为负的比例是 78.18%。而所有负分里，89.42% 落在答案以外，也就是周围那些解释的话上。

这张图把它放在一起。老师认得出好回答，但普通 OPD 依然在压低大部分好回答，罚分主要来自答案周围的解释。作者的第二个结论是，挑得对，不等于分给得对。

这张图是一个具体例子。问题的答案是 G7 Research Group，学生的回答里确实写出来了，也能抽出来，但这四个 token 里，两个老师同时给正分的只有一个。

再往深一层，作者拿 OPD 和 SFT 的梯度做对比。如果让它们在同一个标准答案序列上计算，只保留各自的权重，两者在逐层梯度一致性上的差距，在四个数据集上缩小了 93.8% 到 99.3%。

作者还排除了一个简单解释，就是答案更短。把学生回答截成同样长度，确实能缩小一部分差距，但更新方向和 SFT 还是对不上。比如 HotpotQA 上，方向相似度最好只有 0.315，用同一个答案时是 0.789。第三个结论是，决定方向的是序列内容，不只是长度。

### 和以前方法的对比

接下来作者做了三组干预，各自对准一个环节。第一组是重新缩放奖励。在一组对照实验里，把分数标准化之后，证据老师从 33.28 升到 38.93，但答案老师也从 49.91 升到 53.99，两者之间还差 15.06 分。

第二组是答案投影，就是不训练学生的整段话，只训练从里面抽出来的短答案。效果因数据集而异，在 QASC 上 F1 提高了 45.68 分，但在 HotpotQA 和 2Wiki 上，分别掉了 12.28 和 13.76 分。

第三组叫 ASA-OPD，在投影之后再加一道门，一个答案 token，只有证据老师和答案老师都给正分，才保留它的训练信号。

为了排除只是少训练了一些 token 的影响，作者拿它和一个保留同样比例的随机门对比。在 HotpotQA、2Wiki、MuSiQue 上，ASA 分别高 14.21、14.62 和 7.37 分，但在 QASC 上低了 1.65 分。

作者也说得很清楚，ASA 在 HotpotQA 和 2Wiki 上，仍然不如原本的自由回答加证据老师，所以它是用来定位问题的工具，不是一个全面更好的训练方法。

那和最直接的做法比呢。这张图是 HotpotQA 诊断集上的一组对照，直接用标准答案做监督，F1 是 74.8，答案老师的 OPD 是 61.5，证据老师的 OPD 只有 47.1。换成 Llama-3.2-3B 当学生，在三个完整开发集上，SFT 也始终是最强的。

还有一个数字很说明问题。有一种提示写法，让证据老师自己答题能拿到 93.1 的 F1，可用它做 OPD，学生只有 40.9。老师答得好，不代表它是好的 token 级老师。

我的判断是，这篇的价值在于把一个常见的直觉拆开了。老师会判断，和老师给出的 token 分数有用，是两件事。如果你在做带特权信息的自蒸馏，先检查学生回答的格式，和老师期待的格式是不是一致，可能比给老师塞更多资料更重要。

我的判断是，也要看到这篇的弱点。在它研究的短答案问答里，直接拿标准答案做 SFT 就是最强的，OPD 在这里本来就不是首选，所以结论能推广到长篇生成和推理任务多少，还要打个问号。

### 局限

作者自己也承认结论的边界。在不同的生成长度、采样温度和裁剪设置下，答案老师和证据老师谁更好会来回变，他们并不主张答案老师总是更好，稳定的规律只是，证据老师很敏感，而且一直低于直接答案监督。

换成 Llama-3.2-3B 学生之后，HotpotQA 上两种老师打平，2Wiki 上证据老师略好 0.63 分，MuSiQue 上低 5.88 分。所以具体谁赢，和数据集、模型都有关系。

另外，分析只针对按采样 token 打分的这一类 OPD，不覆盖整句级，或者全词表的蒸馏目标。

### 未来方向

作者提到，可以把可达、投影、兼容这套框架，扩展到长篇生成、开放语料检索和多语言场景，也可以用学习出来的答案投影，和自适应的兼容性估计，来推广现在的干预方法。

他们总结的原则只有一句话，特权信息必须变成和答案兼容的监督，才有用。

我的判断是，现在不少后训练流程都在用 OPD，也常常给老师塞参考答案或者特权上下文。这篇给了一个很实用的排查顺序，答案有没有被写出来，能不能被抽出来，老师给它的分是正是负，训练效果不好的时候，可以按这三步一项项查。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the Institute of Automation at the Chinese Academy of Sciences, and its title is a warning: more informed teachers, less reliable supervision.

It looks at a training method a lot of teams use right now, on-policy distillation, and asks a question that sounds like it has an obvious answer. If you give the teacher more information, does the student always learn more?

### Problem

First, what on-policy distillation is. Call it OPD. The student model writes its own answer, and a teacher model scores every token in that answer, pushing up the tokens it likes and pushing down the ones it doesn't.

There's a popular upgrade called privileged distillation. During training, the teacher alone gets to see the gold answer, or the evidence documents behind it, and the student doesn't. The intuition is that a teacher who knows more scores better, so the student learns more.

The authors find that, on multi-hop retrieval question answering, that intuition doesn't hold. Multi-hop means you have to chain facts from several documents to answer. Giving the teacher the gold evidence doesn't reliably help the student, and sometimes it hurts.

### Prior work

Classic knowledge distillation has the student imitate demonstrations the teacher wrote. OPD flips that around: the teacher grades what the student wrote, so the student gets feedback on the situations and mistakes it actually runs into.

Recent work has pushed on two fronts. One improves the OPD objective and which tokens get trained. The other hands the teacher training-only extras, like answers, rationales or context. Combining the two looks like a natural next step.

But the authors point out a difference that's easy to miss. Supervised fine-tuning, or SFT, trains the correct answer directly. OPD doesn't train on the teacher's answer at all; it trains on tokens the student already generated. Whether the teacher's extra knowledge survives that conversion was an open question.

### Key idea

This figure captures the core point. Take the same student response. A teacher that only sees the answer and a teacher that also sees the evidence put different plus and minus signs on its tokens. The better informed teacher knows more, but its update isn't necessarily more useful.

The authors break useful supervision into three gates. First, reachability: the student's response has to actually contain the right answer. Second, projection: you have to be able to pull that short answer cleanly out of a free-form response. Third, compatibility: the teacher's weights on those answer tokens have to push them up, not down.

The gates are sequential. OPD can't train an answer that was never written, can't target one it can't recover, and can't improve one that gets a negative update.

### Method

The experiments are tightly matched. The student is Qwen3-14B, fine-tuned with LoRA. In the main comparison in Table 1, teacher and student are the same model, and the only difference is what extra information goes into the teacher's prompt.

There are several teachers. The answer-only teacher sees the gold answer. The evidence teacher sees all the annotated supporting evidence plus the answer. A third sees only the evidence that's already in the student's retrieved documents. Apart from that, the student model, the retrieved documents, the training examples and the training budget are identical.

The training signal works like this. At each position in the student's response, compare the teacher's probability for that token with the student's own. If the teacher's is higher, the token gets a positive weight and is pushed up; if it's lower, it gets a negative weight and is pushed down.

Evaluation covers four datasets: HotpotQA, 2WikiMultiHopQA, MuSiQue, and QASC, a multiple-choice set recast as generation, scored by F1 and exact match. The student generates at most thirty-two tokens per response.

### Results

Start with Table 1. On the HotpotQA diagnostic set, with no privilege at all, the trained student reaches forty-four point eight seven F1. With the answer only, sixty-two point eight two. With all the gold evidence plus the answer, it drops to sixty-one point three three. With only the visible evidence plus the answer, just fifty point two six.

On the full development set, over three seeds, the answer-only teacher averages sixty-nine point three three and the evidence teacher sixty-seven point two eight. That's a gap of two point zero five, and the answer-only teacher wins on every seed.

On the other two datasets, the evidence teacher is two point seven two lower on MuSiQue and zero point one three higher on 2Wiki, essentially a tie. So the first finding: giving the teacher more information doesn't reliably improve OPD, and sometimes makes it worse.

So where does it break? Start with reachability. On HotpotQA, with eight samples per question, raising the generation limit from thirty-two to one hundred twenty-eight tokens lifts the share of questions where the right answer appears at least once from sixty-nine point three to eighty-one point one percent.

But appearing isn't the same as being extractable. The share where an exactly correct short answer can be pulled out only rises from forty-one point one to forty-seven point three percent. More than a third of examples still have no exact extracted answer.

The key gate is the third one, compatibility. The authors let the evidence teacher pick one of two student responses. Across seven hundred eighty-two matched traces, it picks a correct answer sixty point three six percent of the time, against fifty-six point one four for a random pick. So the teacher really does judge better.

Yet among the four hundred seventy-two traces where the teacher picked an exactly correct answer, fifty-seven point six three percent give the answer span a negative net weight, and seventy-eight point one eight percent give the whole response a negative net weight. And eighty-nine point four two percent of all the negative weight falls outside the answer, on the explanation around it.

This chart puts it together. The teacher recognizes good responses, yet ordinary OPD still pushes most of them down, and the penalty comes mostly from the surrounding explanation. That's the second finding: choosing the right response is not the same as giving it the right credit.

Here's a concrete case. The answer is G7 Research Group. The student wrote it, and it can be extracted, but of its four tokens, only one gets positive weight from both teachers.

Then the authors go one level deeper and compare OPD gradients with SFT gradients. If both are computed on the same gold-answer sequence, each keeping its own weights, the gap in layer-wise gradient coherence shrinks by ninety-three point eight to ninety-nine point three percent across the four datasets.

They also rule out a simpler explanation: that answers are just shorter. Cutting student responses to the same length does close part of the gap, but the update is still poorly aligned with SFT. On HotpotQA, its best directional similarity to SFT is only zero point three one five, versus zero point seven eight nine with the shared answer. Third finding: direction is set by the content of the sequence, not just its length.

### Comparison

Next come three interventions, each aimed at one stage. The first rescales the rewards. In one matched block, standardizing the weights lifts the evidence teacher from thirty-three point two eight to thirty-eight point nine three, but it also lifts the answer-only teacher from forty-nine point nine one to fifty-three point nine nine, so a fifteen point zero six gap remains.

The second is answer projection: train only the short answer extracted from the student's response, not the whole thing. It depends on the dataset. It adds forty-five point six eight F1 on QASC, but costs twelve point two eight on HotpotQA and thirteen point seven six on 2Wiki.

The third is called ASA-OPD. After projection, it adds a gate: an answer token keeps its training signal only if both the evidence teacher and the answer-only teacher give it a positive weight.

To make sure the gain isn't just from training fewer tokens, the authors compare it with a random gate that keeps the same fraction. ASA wins by fourteen point two one on HotpotQA, fourteen point six two on 2Wiki and seven point three seven on MuSiQue, but loses by one point six five on QASC.

And the authors are clear that ASA still trails plain free-form OPD with the evidence teacher on HotpotQA and 2Wiki. It's a tool for locating the problem, not a better training method across the board.

What about the most direct option? This chart is a matched comparison on the HotpotQA diagnostic set: direct answer supervision gets seventy-four point eight F1, answer-only OPD sixty-one point five, and evidence OPD just forty-seven point one. With a Llama-3.2-3B student on three full development sets, SFT is also the strongest every time.

One more number makes the point. With one prompt format, the evidence teacher answers the questions itself at ninety-three point one F1, yet the student it trains with OPD reaches only forty point nine. A teacher that answers well isn't necessarily a good token-level teacher.

My read is that the value here is in separating two things people tend to merge: a teacher that judges well, and a teacher whose token weights are useful. If you run self-distillation with privileged context, checking that the student's output format matches what the teacher expects may matter more than feeding the teacher more material.

My read is that there's also a real weakness. In the short-answer setting studied here, plain SFT on the gold answer is the strongest method, so OPD wasn't the obvious tool to begin with, and how far these findings carry to long-form generation or reasoning tasks is an open question.

### Limitations

The authors are upfront about the boundaries. Across different generation lengths, sampling temperatures and clipping settings, which teacher wins flips back and forth. They don't claim the answer-only teacher always wins; the stable pattern is that evidence-conditioned OPD is sensitive and stays below direct answer supervision.

With a Llama-3.2-3B student, the two teachers tie on HotpotQA, the evidence teacher is zero point six three better on 2Wiki, and five point eight eight worse on MuSiQue. Who wins depends on the dataset and the model.

Also, the analysis covers only OPD that scores sampled tokens, not sequence-level or full-vocabulary distillation objectives.

### Future work

The authors suggest extending the reachability, projection and compatibility framework to long-form generation, open-corpus retrieval and multilingual settings, and generalizing the interventions with learned answer projections and adaptive compatibility estimators.

They sum up the principle in one line: privilege must become answer-compatible supervision.

My read is that a lot of post-training pipelines now use OPD, and many hand the teacher reference answers or privileged context. This paper gives a practical order for debugging: was the answer written, can it be extracted, and is the teacher's weight on it positive or negative. When training underdelivers, check those three in turn.

That's today's Daily Frontier Papers. The paper is linked in the description.

