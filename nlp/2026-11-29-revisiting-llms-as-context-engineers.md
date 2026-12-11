# Revisiting LLMs as Context Engineers

**自动提示优化15个设置仅5个显著提升**

- 论文 Paper: [arXiv 2611.30494](https://arxiv.org/abs/2611.30494)
- 单位 Affiliation: 新加坡国立大学、中国科学技术大学、芝加哥大学等
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-11-29
- 视频 Videos: [YouTube 中文](https://youtu.be/TMixPVP8wT4) · [YouTube English](https://youtu.be/6P635wS0YWE) · [B站](https://www.bilibili.com/video/BV1MT1LzXESV)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇新加坡国立大学牵头的论文，合作方有中国科学技术大学和芝加哥大学，题目叫，重新审视让大模型当上下文工程师。

这篇不是提出新方法，而是做了一次统一的复查。最近很流行一类方法，让大模型自己从训练数据里总结提示词和经验，不用训练参数。作者想知道，这类方法到底什么时候有用，为什么有用。

### 问题

先解释一下概念。上下文工程，就是不改模型参数，只改喂给模型的那段文字，比如系统提示词，或者一份注意事项清单，让模型在某个任务上表现更好。

手工写提示词很费人力，所以出现了一类自动方法，论文统一叫它 LCE，意思是让大模型自己当上下文工程师。它先在训练题上跑，看哪里做错，再把教训写成文字，放进以后的上下文里。

### 以前的方法

论文挑了四个有开源实现的代表方法。TextGrad 和 GEPA 改写的是系统提示词，TF-GRPO 和 ACE 积累的是一个经验池，或者一本带编号的打法手册。

作者把它们都归到同一个框架里，三步走。先让模型跑题，叫 rollout。再从跑出来的轨迹里提炼经验，叫提取。最后把经验合并成最终的上下文，叫整合。

问题在于，这些方法各自用不同的模型、不同的数据集来证明自己。比如 ACE 用的是 671B 的 DeepSeek-V3.1，做 Agent 和金融任务，GEPA 用的是 Qwen3-8B 和 GPT-4.1-mini，做数学和多跳问答。几家的评测几乎没有重叠，谁更好，在什么条件下好，其实说不清。

### 核心想法

所以这篇的核心想法很朴素，把这些方法放到同一套基准、同样的模型上，正面比一次，再去拆它们成功和失败的原因。

基准里有五类任务。MATH500 是竞赛数学，HotpotQA 是多跳问答，IFBench 考指令遵循，MiddleMatch 考在长名单里找人名，AppWorld 是要调用多个应用 API 的 Agent 任务。每个实验用 5 个固定随机种子重复。

对照组是两个不需要迭代优化的简单做法。一个是思维链，也就是让模型一步一步想，简称 CoT。另一个是 in-context learning，简称 ICL，每道测试题随机放三条成功的解题过程当示范。

### 方法

主实验用的是三个家族、8B 左右规模的模型，Qwen3-8B、Gemma-4-E4B 和 Ministral-3-8B。

先看训练阶段。在验证集上，TF-GRPO、GEPA 和 ACE 在四个数据集上都带来了提升，ACE 在 IFBench 上最多涨了 20 多分。TextGrad 不太稳定，在 HotpotQA 上反而掉了 15 分以上，所以测试阶段只保留了另外三个方法。

### 实验和效果

关键是测试集。表 2 的最后一列，是最好的 LCE 方法减去最好的简单基线。15 个设置里，只有 7 个领先超过 1 分，做统计检验之后，只有 5 个是显著提升。

而且就算赢了，有些赢也不能算在方法头上。比如 Gemma4 在 IFBench 上，GEPA 比 CoT 高 6.94 分，但它优化完之后，其实比它自己的初始提示词还低了 1.22 分，领先来自初始提示词的设计，而不是优化。

也没有通吃的方法。AppWorld 上，Qwen3 配 TF-GRPO 最好，Ministral 配 ACE 最好。作者的说法是，LCE 没有免费午餐，不同模型和数据集，可能需要不同的方法。

那换更大的模型行不行。作者先把负责反思的模型和负责做题的模型分开，在 8B 和 32B 之间组合。大模型当反思者，在 IFBench 和 MiddleMatch 上大多更好，但在 MATH500 和 HotpotQA 上，反而可能比小模型差。

再把同一个 Qwen3 从 0.6B 一路换到 235B，还有从 Qwen1.5 到 Qwen3.5 这五代差不多大小的模型。基础能力确实在涨，但 LCE 带来的增益没有稳定的趋势，有些在小模型上的提升，到了大模型上消失，甚至反过来。

那什么时候 LCE 有用。作者的假设是，模型犯的错越单一，越容易总结出一条管用的经验。

他们这样量化。先用一个大模型给每条失败的解题过程，写一句话的失败原因，再把这些句子转成向量，用 Vendi Score 衡量多样性。这个分数可以理解成，这堆失败里，实际有几种不同的错法。

结果就是图 5。失败原因越多样，LCE 的增益越小。论文报告，所有设置合起来，相关系数大约是负 0.5，统计上显著。分方法看，GEPA 和 TF-GRPO 显著，ACE 不显著。

对照很有意思。ICL 的增益和失败多样性没有关系。作者据此认为，这个规律来自 LCE 特有的那一步，也就是对失败做反思。

另外两个发现。第一，失败多样性主要由数据集决定，模型的影响小得多。MiddleMatch 的题目都是一个模板生成的，错法最单一，AppWorld 要和应用来回交互，错法最分散。第二，ACE 和 TF-GRPO 积累下来的经验，多样性在几轮迭代里几乎不变，作者认为这说明它们没能把零散的教训，归纳成几条共同的原则。

### 和以前方法的对比

那 LCE 赢的时候，到底赢在哪里。作者翻了具体样本，发现提炼出来的经验，很多讲的是输出格式，而不是解题思路。

HotpotQA 用精确匹配打分。Ministral 经常答得很啰嗦，答案明明在里面，却被判错。LCE 学到的经验，是只回答问题问的东西，不要多余细节，于是这种假失败少了，分数就上去了。

MATH500 上，Gemma4 常常不按要求，把最终答案放进指定的框里。LCE 反复强调这条格式要求，格式合规率提高，分数也跟着涨。

表 10 是最直接的证据。作者对 Gemma4 在 MATH500 上的失败输出，加了一个大模型来抽取答案，抵消格式问题。TF-GRPO 的增益从 6.1 分降到 1.5 分，GEPA 从 3.5 分变成负 0.5 分，ACE 从 1.6 分变成负 0.8 分。

还有一个关于上下文长度的实验。在 Ministral 做 MATH500 时，把三条检索来的训练题解法放进上下文，提示词平均有一万一千多个 token，准确率从普通 ICL 的 68.1 跌到 26.5。

只放一条，长度和普通 ICL 差不多，准确率就回到 68.5。在放三条的设置下，有 64.3% 的回答，答的是示范里的题，而不是要它做的那道题。

我的判断是，这篇最有价值的地方，是把这类方法一些漂亮的提升，拆成了更朴素的解释。一部分是格式和指令遵循，一部分是初始提示词写得好。以后再看到某个自动提示优化方法号称涨了几个点，值得先问一句，涨的是推理能力，还是答案格式。

### 局限

这篇论文本身也有边界。主实验只用了三个 8B 左右的开源模型，规模扩展只在 Qwen 系列里做，没有测试闭源的前沿模型。

失败原因是由另一个大模型总结的，多样性的度量依赖这个总结和所用的向量模型。失败多样性和增益之间，论文给出的是相关性，加上一个控制其他因素的混合效应分析，并没有做直接操纵多样性的实验，很多解释作者自己也用的是推测这个词。

另外，研究只覆盖了四种 LCE 方法，测试阶段只有三种，任务也只有五个，结论能不能推广到别的方法和任务，还需要验证。

### 未来方向

作者给后续研究提了三条建议。第一，新方法要在多种模型和数据集上验证，才能说明能泛化。第二，重点去突破从多样的失败里提炼有效经验这个瓶颈。第三，按需调入知识，控制上下文的长度。

我的判断是，对做应用的人来说，这篇给了一个很实用的提醒。如果你的任务错法很集中，比如格式问题、固定模板的问题，自动提示优化很可能有用。如果错法五花八门，先把简单基线和初始提示词打磨好，可能比上一套复杂的自动优化更划算。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by the National University of Singapore, with co-authors from the University of Science and Technology of China and the University of Chicago. It's called Revisiting LLMs as Context Engineers.

It doesn't propose a new method. It's an audit. A popular family of techniques lets a language model write its own prompts and lessons from training data, with no weight updates. The authors ask when that actually works, and why.

### Problem

Some terms first. Context engineering means improving a model on a task without touching its parameters, only by changing the text you feed it, like the system prompt or a list of tips.

Writing prompts by hand is slow, so automatic methods appeared. The paper calls them LCEs, short for LLM context engineers. The model runs on training questions, looks at what went wrong, writes the lessons down as text, and that text goes into its context from then on.

### Prior work

The paper picks four representative methods with open-source code. TextGrad and GEPA rewrite the system prompt. TF-GRPO and ACE build up a pool of experiences, or a playbook of numbered entries.

The authors put all four into one framework with three steps. First a rollout, where the model attempts the task. Then extraction, where lessons are pulled out of those attempts. Then consolidation, where the lessons are merged into the final context.

The trouble is that each method was shown off with its own models and its own datasets. ACE reported results with the six hundred seventy-one billion parameter DeepSeek V three point one on agent and finance tasks. GEPA used Qwen three eight B and GPT four point one mini on math and multi-hop questions. The evaluations barely overlap, so nobody could really say which is better, or under what conditions.

### Key idea

So the idea here is simple. Run all of them on the same benchmark with the same models, compare them head to head, and then take apart why they succeed or fail.

The benchmark has five kinds of tasks. MATH five hundred is competition math. HotpotQA is multi-hop question answering. IFBench tests instruction following. MiddleMatch asks the model to find a name in a long list. And AppWorld is an agent benchmark where the model works through several apps' APIs. Every experiment is repeated with five fixed random seeds.

There are two simple baselines with no iterative optimization. One is chain of thought, or CoT, which just asks the model to think step by step. The other is in-context learning, or ICL, which puts three randomly chosen successful worked solutions in front of each test question.

### Method

The main experiments use three model families at roughly the eight billion parameter scale: Qwen three eight B, Gemma four E four B, and Ministral three eight B.

During training, things look good. On the validation sets, TF-GRPO, GEPA and ACE all improve on all four datasets, and ACE gains more than twenty points on IFBench. TextGrad is shakier. It actually loses more than fifteen points on HotpotQA, so only the other three methods go on to the test stage.

### Results

The test set is where it matters. The last column of Table two is the best LCE method minus the best simple baseline. Of fifteen settings, only seven show a lead of more than one point, and after significance testing only five are statistically significant improvements.

Even some of the wins don't belong to the method. Take Gemma four on IFBench. GEPA beats chain of thought by six point nine four points, but after optimization it's actually one point two two points below its own starting prompt. The lead came from how the initial prompt was written, not from the optimization.

There's also no method that wins everywhere. On AppWorld, TF-GRPO is best for Qwen three, while ACE is best for Ministral. The authors call this no free lunch for LCEs. Different models and datasets may need different methods.

What about bigger models? The authors first split the roles: one model reflects and writes the context, another one solves the task, and each is either eight B or thirty-two B. A bigger reflector usually helps on IFBench and MiddleMatch, but on MATH five hundred and HotpotQA it can do worse than a small one.

Then they scale Qwen three itself from zero point six B all the way to two hundred thirty-five B, and they also compare five Qwen generations of similar size, from Qwen one point five to Qwen three point five. Base performance goes up, but the gains from LCEs show no steady trend. Some improvements at small sizes vanish, or even reverse, at larger ones.

So when do LCEs help? The authors' hypothesis is that if a model keeps making the same kind of mistake, it's easier to write down one lesson that fixes it.

Here's how they measure it. An LLM writes a one-sentence cause for each failed attempt. Those sentences are turned into embeddings, and the Vendi Score measures their diversity. You can read that score as roughly how many genuinely different kinds of mistakes are in the pile.

The result is Figure five. The more varied the failures, the smaller the gain from LCEs. Across all settings, the paper reports a correlation of about minus zero point five, and it's statistically significant. Per method, it's significant for GEPA and TF-GRPO, but not for ACE.

The control is the interesting part. ICL's gains have nothing to do with failure diversity. The authors take that to mean the pattern comes from the step that only LCEs have, which is reflecting on failures.

Two more findings. First, failure diversity is driven mostly by the dataset, much less by the model. MiddleMatch questions all come from one template, so its failures are the most uniform, while AppWorld, with its back-and-forth app interactions, has the most varied ones. Second, the diversity of the lessons ACE and TF-GRPO accumulate barely changes over training rounds. The authors read this as the methods failing to boil scattered lessons down into a few shared principles.

### Comparison

So when LCEs do win, what are they winning on? The authors looked at actual examples and found that many of the learned lessons are about output format, not about how to solve the problem.

HotpotQA is scored by exact match. Ministral tends to give long-winded answers. The right answer is in there, but it's marked wrong. The lesson the LCEs learn is to answer only what's asked and skip extra detail. Those false failures drop, and the score goes up.

On MATH five hundred, Gemma four often doesn't put its final answer in the required box. The LCEs keep reinforcing that formatting rule, format compliance goes up, and the score goes up with it.

Table ten is the most direct evidence. For Gemma four on MATH five hundred, the authors add an LLM that pulls the answer out of the failed outputs, which cancels out the formatting problem. TF-GRPO's gain shrinks from six point one points to one point five. GEPA goes from plus three point five to minus zero point five. ACE goes from plus one point six to minus zero point eight.

There's also an experiment on context length. With Ministral on MATH five hundred, putting three retrieved worked solutions from training into the context makes the prompt about eleven thousand tokens on average, and accuracy falls from sixty-eight point one with plain ICL to twenty-six point five.

With only one retrieved solution, about the same length as plain ICL, accuracy comes back to sixty-eight point five. And with three, sixty-four point three percent of the answers were answering a question from the examples instead of the one actually asked.

My read is that the real value of this paper is how it breaks impressive-looking gains into plainer explanations. Part of it is format and instruction following, and part of it is a well-written starting prompt. Next time an automatic prompt optimizer claims a few points, it's worth asking first whether it improved reasoning or just answer formatting.

### Limitations

The study has its own boundaries. The main experiments use only three open models around eight B, the scaling experiments stay within the Qwen family, and no closed frontier models are tested.

The failure causes are summarized by another LLM, so the diversity measure depends on that summary and on the embedding model. And the link between failure diversity and gains is a correlation, backed by a mixed-effects analysis that controls for other factors. There's no experiment that directly manipulates diversity, and the authors themselves describe several of their explanations as conjectures.

Also, the study covers only four LCE methods, with three at test time, and five tasks. Whether the conclusions carry over to other methods and tasks still needs to be checked.

### Future work

The authors offer three suggestions for future work. New methods should be validated across many models and datasets before claiming they generalize. Work should focus on the bottleneck of extracting useful lessons from diverse failures. And knowledge could be pulled in on demand, to keep the context length under control.

My read is that for people building applications, this is a practical warning. If your task's mistakes are concentrated, like formatting problems or questions from a fixed template, automatic prompt optimization may well pay off. If the mistakes are all over the place, polishing a simple baseline and your starting prompt may be a better use of time than a complicated optimization loop.

That's today's Daily Frontier Papers. The paper is linked in the description.

