# Looping Can Improve LLM Self-Assessment

**让模型多转几圈更清楚自己错了**

- 论文 Paper: [arXiv 2612.36998](https://arxiv.org/abs/2612.36998)
- 单位 Affiliation: 中国科学院计算技术研究所 · 中国科学院大学
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-24
- 视频 Videos: [YouTube 中文](https://youtu.be/S_f9CzIL3TM) · [YouTube English](https://youtu.be/T9c90mcZb2M) · [B站](https://www.bilibili.com/video/BV1ciSxzEE5p)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中国科学院计算技术研究所和中国科学院大学的论文，题目的意思是，循环可以改善大模型的自我评估。

它问的问题很直接，让模型多算一会儿，它能不能更清楚地知道，自己哪道题会，哪道题不会。论文的答案是，要看这份算力怎么花。

### 问题

先说什么叫自我评估。就是让模型报一个置信度，表示它觉得自己答对的把握有多大。这个数靠谱的话，用处很大，把握低的时候，系统可以去检索资料，交给更强的模型，或者干脆不答。

问题是，大模型普遍过度自信，它报出来的把握，经常比它实际的正确率高。

现在的推理模型，会在回答之前写一长段思考，也就是显式推理。多算一些，按理说模型能反思，能检查。但以前的研究发现，这段思考本身，也会变成模型评估自己的依据，模型可能替最初的判断找理由，忽略相反的证据，结果对错误答案反而更有信心。

### 以前的方法

以前想让置信度更准，大致有两条路。一条是训练，专门教模型报出校准过的分数，但需要额外的监督数据，换个任务，效果未必还在。另一条是写提示词，比如让模型给几个候选答案分别打分，或者提醒它谨慎一点，不需要训练。

关于推理和置信度，已有研究结论不一。有的发现，探索不同解法、回头检查，能帮模型校准，有的发现，推理越多，对错误答案也可能越自信。

还有另一种多算的方式，叫循环模型，英文是 looped LLM。它不多写字，而是在生成每个 token 之前，把同一组层反复跑好几遍，相当于在心里多想几轮。GLM-5.4、Inkling 2 Mini 这些模型已经用上了这种结构，但以前的研究主要看准确率和效率，循环对自我评估有什么影响，基本没人研究过。

### 核心想法

这篇论文的核心想法，是把两种多算拆开来比。显式推理是多写思考的 token，循环是每个 token 多过几遍共享的层。这张图左边是显式推理，右边是循环，两种也可以叠加使用。

关键在于，作者用了一个能同时调这两个旋钮的模型，叫 VarLoop，是 Thinking Machines Lab 的 Inkling 2 Mini 的一个研究版本，循环次数可以改。在同一个模型里比较，参数和训练数据都一样，比较才干净。

作者的假设是，循环增加了计算，却不产生额外的文字，所以有可能既帮到自我评估，又避开模型自己写的推理内容带来的干扰。

### 方法

实验是这样设计的。VarLoop 总参数 264 亿，每个 token 激活 34 亿。循环次数取 1、2、3、5 四档，推理强度取 low、high、xhigh 三档，一共 12 种组合。

另外还找了三个普通的开源模型做参照，Qwen3.6-35B-A3B、GPT-OSS-20B 和 GPT-OSS-120B，它们没有循环，只调思考的多少。

测试题来自六个 benchmark。偏知识的有 SimpleQA、Natural Questions、HotpotQA，还有 Humanity's Last Exam 里的知识题，简称 HLE-K。偏推理的有 GPQA，和 HLE 里的推理题，简称 HLE-R。12 种组合用的都是同一批 3727 道题。

自我评估有两种问法。一种在答题之前，问模型，你觉得你能答对这道题的把握有多大，作者叫它 query-level，实际正确率用十次独立作答里答对的比例来算。另一种是答完题，紧接着报置信度，叫 response-level，看的就是这一次答得对不对。

衡量指标有两个。一个是 ECE，期望校准误差，看置信度和实际正确率差多远，越低越好。另一个是 AUROC，看置信度能不能把答对和答错的题分开，越高越好。前者叫校准，后者叫区分能力。

### 实验和效果

第一个发现，循环模型照样过度自信。表 1 是循环 3 次、低推理强度的结果，六个 benchmark 上，平均置信度都高于正确率，答题前和答题后都是这样。

差距最大的是 HLE 两个子集。答题之前，HLE-K 上置信度和正确率差了 33.2 个百分点，HLE-R 差了 41.3 个百分点。再比如 SimpleQA，正确率只有 6.2%，模型报的平均把握却是 25.6%。

而且，答完题之后往往更自信。在 42% 的题目上，让模型边答题边报置信度，它表现得更笃定，这部分题的平均置信度从 31.4% 涨到 42.1%，正确率却一直是 11.1%，没有变化。

第二个发现，也是论文的核心结果。表 2 里，把循环次数从 1 次加到 5 次，六个 benchmark 的正确率全都提高，平均置信度大多下降，校准误差在六个 benchmark 上都变小了，降得最多的一般是从 1 次到 2 次这一步。

看 GPQA，正确率提高了 16.7 个百分点，置信度只涨了 1.1 个点，校准误差从 22.0 降到 7.5。而在 SimpleQA 上，正确率只多了 0.4 个点，改善主要来自置信度降了 3.4 个点。

更有意思的是，置信度到底降在哪儿。这张图把答对和答错的题分开看，循环从 1 次加到 5 次，在答错的题上，答题前的置信度在六个 benchmark 上都降了 3.3 到 6.4 个百分点，答对的题，在大多数任务上基本稳定。作者的解读是，模型更能认出自己的错误了。

也有例外。在 HLE 两个子集上，答对的题置信度也降了，HLE-K 上答对的降了 9.3 个点，几乎是答错的 4.9 个点的两倍。结果是平均置信度更接近正确率，校准变好了，但在 HLE-K 上，区分对错的能力反而变差。

还有一个细节。循环从 1 次加到 5 次，思考过程反而变短了，像 wait、hmm 这种表示犹豫的词也变少了。按每一千个推理 token 算，GPQA 上答题前的犹豫词，从 1.20 个降到 0.79 个。

### 和以前方法的对比

那如果不加循环，而是让模型多写思考呢。循环固定 1 次，把推理强度从 low 拉到 xhigh，表 3 显示，校准几乎没有改善。

还是看 GPQA，正确率涨了 5.9 个百分点，置信度也涨了 5.9 个点，校准误差基本没动。对比一下，循环从 1 次加到 5 次，校准误差降了 14.5 个点。在两个 HLE 子集上，置信度涨得比正确率还快，校准反而更差了。

问题出在答错的题上。多写思考之后，答完题报的置信度，在答错的题上，六个 benchmark 全都上升。思考过程变长了，犹豫词也变多了，可对错误答案的信心还在涨，作者的说法是，多犹豫，不代表更清楚自己错了。

普通模型上情况更复杂。Qwen3.6 打开思考，或者 GPT-OSS 从 low 提到 medium，在三个知识问答任务上一般能改善校准。但再从 medium 提到 high，两个 GPT-OSS 模型在所有 benchmark 上，对答错的题都更自信，校准误差几乎处处变大。

不过两种方式也能互补。在 GPQA 上，循环 1 次时，加推理强度几乎没用，但循环 5 次时，再把推理强度从 low 提到 xhigh，校准误差从 7.5 进一步降到 5.6。

最后算成本。作者用平均输出长度，乘以每个 token 经过的层数，来估算解码成本。这张图横轴是成本，纵轴是校准误差，绿色箭头是加循环，红色箭头是加推理强度。绿色箭头几乎是往下走，红色箭头主要是往右走。

论文给出的数字是，循环 5 次加低推理强度，和循环 1 次加高推理强度，答题前的平均成本差不多，2.01 倍对 2.27 倍，但前者的校准误差是 22.3，后者是 30.3，区分能力也是前者更好。

性价比最高的是第二次循环。从 1 次加到 2 次，成本只多 8.6%，答题前的平均校准误差就降了 6.3 个点。3 次循环多花 30%，降 7.1 个点。不过区分能力的提升小得多，只有 1.3 和 1.7 个点。

我的判断是，这篇论文最有价值的一点，是把多想拆成了两种，多写字，和多过几遍层。对自我评估来说，后者更划算。如果你做的系统需要模型知道自己没把握，比如检索增强、模型路由、拒答，这个结论值得记住。

我的判断是，也别把结果读得太满。即使循环 5 次，模型在 HLE 这种难题上依然严重过度自信，循环改善的是程度，并没有消除过度自信。

### 局限

论文没有单独的局限章节，但有几处说明值得注意。第一，成本是估算的，只算解码，不包括预填充，也没有测真实硬件上的延迟，实际多花多少时间，还要另外测。

第二，按答对答错分组算置信度时，每种设置都会重新分组，所以平均置信度的变化，有一部分可能来自模型答对的题换了一批。

第三，犹豫词只是间接反映不确定性，数 wait 和 hmm，不等于测到了模型真实的不确定程度。

另外，改变循环次数的实验，只在 VarLoop 这一个模型上做，其他循环模型没有测。开放式问题的对错，是由另一个模型 DeepSeek-V4.1-Flash 自动判定的。

### 未来方向

论文的结论是，推理算力怎么分配很重要，想改善自我评估，加循环通常比加推理强度更划算，而多写思考，在某些任务上能提供额外的帮助。论文也给出了代码仓库的地址。

我的判断是，接下来值得看两件事。一是在 GLM-5.4 这类别的循环模型上，结论能不能复现。二是能不能让模型根据题目难度，自己决定循环几次，再把这份更准的置信度，直接用到检索和路由上。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the Institute of Computing Technology at the Chinese Academy of Sciences and the University of Chinese Academy of Sciences. The title makes a claim: looping can improve LLM self-assessment.

The question is simple. If you let a model think harder, does it get better at knowing which questions it can answer and which it can't? The paper's answer: it depends on how you spend that extra compute.

### Problem

First, what self-assessment means here. You ask the model for a confidence score, how likely it thinks it is to be right. If that number is reliable, it's very useful. When confidence is low, a system can go retrieve information, route the question to a stronger model, or simply decline to answer.

The trouble is that language models tend to be overconfident. The confidence they report is often higher than their actual accuracy.

Today's reasoning models write out a long chain of thought before answering. That's explicit reasoning. In principle, the extra work lets the model reflect and double-check. But earlier studies found that this reasoning also becomes part of what the model uses to judge itself, and models can rationalize their first instinct and overlook conflicting evidence, which ends up raising their confidence in wrong answers.

### Prior work

Past attempts to make confidence more accurate fall into two camps. One trains the model to report calibrated scores, which needs extra supervision, and the gains may not carry over to other tasks. The other uses prompting, for example asking the model to score several candidate answers, or telling it to be cautious, with no training at all.

On reasoning and confidence, earlier findings point in both directions. One study found that exploring alternative solutions and backtracking helps models calibrate, while another found that more reasoning effort can also reinforce confidence in wrong answers.

There's a second way to spend more compute, and that's a looped LLM. Instead of writing more text, it runs the same block of layers several times before producing each token, a bit like thinking things over silently. Models such as GLM-5.4 and Inkling 2 Mini already use this design, but research so far has focused on accuracy and efficiency, and how looping affects self-assessment has barely been studied.

### Key idea

The key idea of the paper is to pull these two kinds of extra compute apart and compare them. Explicit reasoning means more thinking tokens; looping means more passes through shared layers for each token. In this figure, explicit reasoning is on the left and looping is on the right, and a model can do both.

What makes this possible is a model with both knobs, called VarLoop, a research variant of Thinking Machines Lab's Inkling 2 Mini that lets you change the number of loops. Comparing inside one model keeps the parameters and training data fixed, so the comparison is clean.

The authors' hypothesis is that looping adds computation without adding text, so it might help self-assessment while avoiding interference from the model's own written reasoning.

### Method

Here's the setup. VarLoop has twenty-six point four billion parameters in total, with three point four billion active per token. The number of loops is set to one, two, three or five, and reasoning effort to low, high or xhigh, which gives twelve configurations.

For reference, they also test three ordinary open models without loops, Qwen3.6-35B-A3B, GPT-OSS-20B and GPT-OSS-120B, varying only their reasoning effort or thinking mode.

The questions come from six benchmarks. On the knowledge side, SimpleQA, Natural Questions, HotpotQA, and the knowledge questions from Humanity's Last Exam, called HLE-K. On the reasoning side, GPQA and the reasoning questions from HLE, called HLE-R. All twelve configurations are scored on the same three thousand seven hundred and twenty-seven questions.

Self-assessment is asked two ways. Before answering, the model is asked how confident it is that it can answer the question correctly; the authors call this query-level, and the true accuracy is the share of ten independent answers that are right. The other way, response-level, has the model answer and then state its confidence in that answer, which is checked against that single answer.

There are two metrics. ECE, expected calibration error, measures how far confidence is from actual accuracy, and lower is better. AUROC measures whether confidence separates right answers from wrong ones, and higher is better. The first is calibration, the second is discrimination.

### Results

Finding one: the looped model is still overconfident. Table 1 shows three loops at low effort, and on all six benchmarks, average confidence is above accuracy, both before and after answering.

The gap is widest on the two HLE subsets. Before answering, it reaches thirty-three point two percentage points on HLE-K and forty-one point three on HLE-R. On SimpleQA, accuracy is just six point two percent, while the model's average confidence is twenty-five point six.

And answering often makes it more confident. On forty-two percent of questions, the model commits more strongly when asked to answer and give a confidence score together. On those questions, mean confidence rises from thirty-one point four to forty-two point one percent, while accuracy stays flat at eleven point one.

Finding two is the core result. In Table 2, going from one loop to five raises accuracy on all six benchmarks, mostly lowers average confidence, and reduces calibration error on all six, with the biggest drop usually coming from the step from one loop to two.

Take GPQA. Accuracy rises by sixteen point seven percentage points, confidence by only one point one, and calibration error falls from twenty-two to seven point five. On SimpleQA, by contrast, accuracy gains only zero point four points, and the improvement comes mostly from confidence falling by three point four.

The interesting part is where the confidence drops. This figure splits correct and incorrect answers. Going from one loop to five, confidence before answering falls by three point three to six point four percentage points on incorrect answers, on all six benchmarks, while confidence on correct answers stays fairly stable on most tasks. The authors read this as the model getting better at recognizing its own mistakes.

There's an exception. On the two HLE subsets, confidence drops for correct answers too, and on HLE-K the drop for correct answers is nine point three points, nearly double the four point nine for incorrect ones. So average confidence moves closer to accuracy and calibration improves, but on HLE-K the model gets worse at telling right from wrong.

One more detail. Going from one loop to five, the written reasoning actually gets shorter, and there are fewer hesitation words like wait and hmm. Per thousand reasoning tokens, hesitation markers before answering on GPQA fall from one point two zero to zero point seven nine.

### Comparison

So what if, instead of looping, you let the model write more reasoning? Holding it at one loop and raising effort from low to xhigh, Table 3 shows almost no gain in calibration.

On GPQA again, accuracy and confidence both rise by five point nine percentage points, and calibration error barely moves. Compare that with going from one loop to five, which cuts calibration error by fourteen point five points. On both HLE subsets, confidence rises faster than accuracy, so calibration actually gets worse.

The problem is the wrong answers. With more written reasoning, confidence after answering rises on incorrect answers on all six benchmarks. The reasoning gets longer and the hesitation words multiply, yet confidence in wrong answers keeps climbing, and as the authors put it, more hesitation need not signal greater awareness of errors.

For the ordinary models, the picture is mixed. Turning on thinking in Qwen3.6, or moving GPT-OSS from low to medium effort, generally improves calibration on the three knowledge question sets. But going from medium to high makes both GPT-OSS models more confident in wrong answers on every benchmark, and calibration error rises almost everywhere.

The two can still work together. On GPQA, extra effort barely helps at one loop, but at five loops, raising effort from low to xhigh pushes calibration error down further, from seven point five to five point six.

Finally, cost. The authors estimate decoding cost as the average output length times the number of layers each token passes through. In this figure, cost runs along the bottom and calibration error up the side, with green arrows for more loops and red arrows for more effort. The green arrows point almost straight down, while the red ones mostly point right, more spending without much less error.

The paper's numbers: five loops at low effort and one loop at high effort cost about the same before answering, two point zero one times versus two point two seven times, but calibration error is twenty-two point three for the first and thirty point three for the second, and discrimination is better too.

The best deal is the second loop. Going from one loop to two adds only eight point six percent to the cost and cuts mean calibration error before answering by six point three points. Three loops cost thirty percent more and cut it by seven point one. Discrimination improves much less, though, by just one point three and one point seven points.

My read is that the paper's most useful move is splitting thinking harder into two things, writing more, and making more passes through the layers. For self-assessment, the second is the better buy. If you build systems that need a model to know when it's unsure, like retrieval, model routing or abstention, this is worth keeping in mind.

My read is also that the results shouldn't be overstated. Even at five loops, the model is still badly overconfident on hard questions like HLE, so looping reduces overconfidence but doesn't remove it.

### Limitations

There's no separate limitations section, but a few caveats are spelled out. First, cost is an estimate that covers decoding only, excludes prefill, and doesn't measure latency on real hardware, so how much extra time looping costs in deployment still has to be measured.

Second, when confidence is split into correct and incorrect answers, the groups are rebuilt for each setting, so part of a change in average confidence can come from the model getting a different set of questions right.

Third, hesitation words are only an indirect measure of uncertainty, and counting wait and hmm isn't the same as measuring how uncertain the model really is.

Also, the experiments that vary the number of loops use only one model, VarLoop, and no other looped model is tested. Right or wrong on open-ended answers is judged automatically by another model, DeepSeek-V4.1-Flash.

### Future work

The paper concludes that how inference compute is allocated matters, that adding loops is generally the more cost-effective way to improve self-assessment, and that more written reasoning can add to the gains on some tasks. The paper also links its code repository.

My read is that two things are worth watching next. One is whether the result holds on other looped models like GLM-5.4. The other is whether a model can decide for itself how many loops a question needs, and feed that better confidence straight into retrieval and routing.

That's today's Daily Frontier Papers. The paper is linked in the description.

