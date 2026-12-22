# Can Weight-Space Programming Replace GRPO for LLM Post-Training?

**Agent直接改权重其实只修了格式**

- 论文 Paper: [arXiv 2612.25872](https://arxiv.org/abs/2612.25872)
- 单位 Affiliation: 悉尼科技大学
- 方向 Direction: NLP
- 讲解日期 Covered: 2026-12-22
- 视频 Videos: [YouTube 中文](https://youtu.be/lrwHwiUfTPU) · [YouTube English](https://youtu.be/YA0jUsSdsU0) · [B站](https://www.bilibili.com/video/BV1VQUkzEExP)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇悉尼科技大学的论文，标题是一个问题，Weight-Space Programming，能不能取代 GRPO，来做大模型的后训练。

先说作者的答案，不能。他们发现，这种让 Agent 直接改模型权重的方法，带来的提升，主要是帮模型把答案格式写对、把话按时说完，而不是让模型推理得更好。

### 问题

先解释两个词。GRPO 是现在常用的强化学习后训练方法，模型对同一道题采样几个答案，判分程序给答案打分，再用梯度更新权重，往得分高的方向走。

Weight-Space Programming，简称 WSP，是最近很受关注的一条新路线。做法是让一个前沿大模型 Agent，去读另一个模型的权重，把模型跑有限的几次，然后不算梯度，直接写出对权重的修改。

之前的研究报告过很亮眼的结果。在 Qwen3.5-0.8B 上，只改了百分之 0.016 的权重，MATH-500 的准确率就从百分之 7.9 涨到百分之 48.1，靠的是去掉模型反复绕圈、停不下来的问题。

但同一份报告，在一个本来不绕圈的 Gemma-3-270M 上，就没能改进。而且这些研究衡量提升，都只跟原始模型比。所以问题来了，WSP 到底能不能替代 GRPO。

### 以前的方法

在 WSP 之前，改模型主要有两类做法。第一类就是 GRPO 这种用答案校验当奖励的强化学习，每道题采样很多答案，训练几千步，改动很多权重。

第二类是模型编辑和激活引导，做小而有针对性的改动，但针对的是单个事实，或者诚实这类行为，不是多步推理。

WSP 是新的一类，改哪里、怎么改，全交给 LLM Agent 自己决定。

### 核心想法

作者先看了自己跑出来的 WSP 编辑，发现有效的改动都很窄，主要针对没写完、格式不对的答案，或者太长的推理，每个编辑改动的都不到模型权重的百分之一。

在 12 个显著提高准确率的编辑里，有 9 个只改了 1 到 7 个 token 的 embedding，最常见的是 end-of-turn，也就是表示这一轮回答结束的那个 token。

所以作者提出一个假设，WSP 主要修的是模型怎么收尾、怎么标出答案，而不是模型怎么推理。

论文开头这张图，用两道 GSM8K 的题做了对比。第 253 题，Qwen3-0.6B 其实算对了，答案是 18，但它写了答案的开头标签，没写结尾标签就停了，判分程序不认。

WSP Agent 的修法，是把 end-of-turn 这个 token 的 embedding 乘以 0.7。改完之后，模型写的推理还是一样，但会把标签补全，答案就算对了。

第 140 题不一样。原始模型漏掉了两步减法里的一步，答成百分之 80，正确答案是百分之 20。WSP 改过的模型，还是犯同一个错，只是把错答案规规矩矩放进了标签里。GRPO 训练后的模型，把推理改对了。

### 方法

为了验证这个假设，作者做了一个对等比较。两种方法从同一个原始模型出发，用同样的训练集，同样的判分程序，最后用同一套流程，在官方的留出测试集上评测。

模型有五个，四个 Qwen，从 0.5B 到 4B，再加上 Gemma-3-270M。基准有四个，小学数学应用题 GSM8K，竞赛数学 MATH，是非题阅读理解 BoolQ，还有科学选择题 ARC-Challenge，一共 20 组设置。

GRPO 这边，每道题采样一组答案，判对给 2 分，判错给 0 分，每个答案的优势，就是自己的分数减去组内平均分，然后在所有注意力层和 MLP 层上，训练秩为 16 的 LoRA，训练一轮。

WSP 这边，Agent 是 Codex CLI，用 GPT 6 Astra 模型，高推理强度，在沙盒里能读原始权重，拿训练集当练习题。它最多调用 50 次模型，每次可以让模型答一批练习题，或者读一批文本的激活和下一个 token 的概率。

Agent 不准算梯度，不准拟合参数，也不准自动搜索候选编辑。最后交出编辑文件和重建脚本。如果没有候选编辑通过它事先定的标准，就交一个空编辑，20 次主要实验里有 5 次是这样。

评测是这篇的关键。作者提出了 Format-Content Split，简称 FCS，格式内容拆分。每个回答判两次，严格判分要找到一个规范的最终答案，比如在闭合的标签里，找不到就算错。宽松判分找不到时，会看回答最后提到的那个答案。

这样，严格准确率的任何提升，都能精确拆成两部分。一部分叫宽松提升，代表答案内容真的变了。另一部分叫找回的答案，就是本来就对、只是格式不对没被认出来的。

作者还单独看原始模型已经给出可解析答案的那部分题。在这些题上，没有格式可以修，想提升，就只能真的把答案改掉。

### 实验和效果

先看总成绩，在表 1。20 组设置里，GRPO 显著提高严格准确率的有 18 组，WSP 只有 12 组。

两者直接比，GRPO 显著领先的有 13 组，最多领先 13.5 个百分点。WSP 显著领先的只有 1 组，是 Qwen2.5 的 ARC-Challenge，百分之 41.8 对百分之 36.3，其余 6 组差别不显著。

还有 5 组设置，WSP Agent 交的是空编辑，因为它找到的改动，在新的练习题上都没能显著超过原始模型。

再看拆分。以 Qwen3-0.6B 做 GSM8K 为例，GRPO 的严格准确率涨了 21.15 个百分点，其中 10.01 来自宽松提升，11.14 来自找回的答案。WSP 涨了 10.08，宽松提升只有 0.68，找回的答案占 9.40。

这张图画的是三个小 Qwen 模型，横轴是宽松提升，纵轴是找回的答案。WSP 的箭头在四组设置上几乎笔直向上，宽松提升最多 2.3 个百分点，还不显著，找回的答案贡献了 5.0 到 19.5 个百分点。

只看原始答案已经可解析的题，差别更明显。在三个小 Qwen 模型 ARC-Challenge 以外的 9 组设置里，GRPO 全部显著提升，幅度 1.7 到 15.6 个百分点。WSP 一次都没有显著提升，变化在负 1.8 到正 2.5 之间。

还有一个规律。在三个小 Qwen 模型上，WSP 只在至少百分之 6.16 的原始答案对了却没被认出来的地方，才交出非空编辑。而 GRPO 在几乎没有答案可找回的地方照样提升，比如 Qwen3.5 的 BoolQ，这个比例只有百分之 0.03，GRPO 还是涨了 4.7 个百分点。

### 和以前方法的对比

那 WSP 的提升到底来自编辑的哪一部分。作者做了消融，在表 2。在每个由多个部分组成的编辑里，只保留缩放一两行 embedding 的那一个部分，就能保住百分之 57 到百分之 99 的提升。

最极端的是 Qwen3 的 BoolQ，只改 end-of-turn 这一行，就拿到了整个编辑 23.39 个百分点里的 23.06。

更说明问题的，是一个不用训练的对照，constrained decoding，约束解码。让模型自由推理，只在写最终答案时，限制它只能输出合法的选项、一个数字，或者规定的答案结构。

结果是，在答案大量没被认出来的 7 组设置里，约束解码和 WSP 的差距在负 1.22 到正 2.73 个百分点之间，有 5 组超过了 WSP，而且没有一组差别显著。一个权重都不改，就能做到同样的效果。

迁移能力也不一样，看这张图。拿到另外三个任务上测，GRPO 的 adapter 在 36 次迁移里显著提升 17 次，下降 3 次。WSP 的编辑在 21 次迁移里只提升 5 次，下降 6 次。

有个例子。Qwen3 在 BoolQ 上的编辑，拿到 MATH 上用，百分之 88.38 的回答一路写到 token 上限，严格准确率掉了 27.84 个百分点，但宽松准确率基本没变。作者的解释是，WSP 的编辑，是通过它改变的格式行为来迁移的。

成本上，WSP 也没有稳定优势。GRPO 的 GPU 时间更多，但 Agent 要读大量 token。按标价算，每个模型 GRPO 花 70 到 236 美元，WSP 花 111 到 217 美元，只在 Qwen3.5 上 WSP 更便宜。

结论也比较稳。三个小 Qwen 模型的 12 组设置，每组再多跑两次 WSP，一共 36 次独立实验，ARC-Challenge 以外的 27 次全部落后 GRPO。把测试题打乱顺序重新评测，严格准确率最多只变化 1.88 个百分点。

我的判断是，这篇的结论有明确的范围。它说明在这些小模型和基准上，WSP 主要在修格式，但它没有证明这条路线本身没有前途。

我的判断是，它也提醒我们，看小模型的推理分数，要先看判分有多严格。在 ARC-Challenge 上，原始模型最多有百分之 19.8 的答案对了却没被认出来，这时分数上涨，很容易被误读成推理变强。

### 局限

作者自己写了局限。实验只覆盖 0.27B 到 4B 的模型，和四个能自动判分的基准。

WSP 只用了一个 Agent，也就是 Codex CLI 加 GPT 6 Astra，调用预算是之前研究用的 50 次，GRPO 每个基准也只用了一套 LoRA 配方。另外，GRPO 每组设置只训练了一次，作者引用别的研究说明，种子带来的波动很小。

Agent 背后的模型是闭源的，实验没法逐个 token 重放。不过每个编辑都附带脚本，可以从公开的原始权重逐字节重建，作者也公开了代码和提示词。

### 未来方向

论文没有单独写未来工作。作者最后的落脚点是，严格准确率的提升，本身不能证明推理变好了，FCS 可以用来检查任何后训练方法的提升里，有多少来自格式。

我的判断是，下一步值得看的，是更强的 Agent、更多的调用次数、更大的模型，WSP 能不能真正改到推理内容。这篇只测了一个 Agent 和 50 次调用，结论不一定能推广过去。

我的判断是，对做后训练的人，一个实用的做法是，报告提升时同时给出严格和宽松两个分数，或者先试试约束解码这种不用训练的办法，看看提升里有多少只是格式。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Technology Sydney, and its title is a question: can weight-space programming replace GRPO for post-training large language models?

The authors' answer is no. They find that when an agent edits a model's weights directly, most of the gain comes from fixing how the model formats and finishes its answers, not from better reasoning.

### Problem

First, two terms. GRPO is a now-standard reinforcement learning recipe. The model samples several answers to a question, a checker scores them, and gradient updates push the weights toward the answers that scored well.

Weight-space programming, or WSP, is a newer idea that has been getting a lot of attention. A frontier LLM agent reads another model's weights, runs that model a limited number of times, and then writes an edit to the weights directly, with no gradients at all.

Earlier work reported a striking result. On Qwen3.5-0.8B, editing zero point zero one six percent of the weights raised MATH-500 accuracy from seven point nine percent to forty-eight point one, by stopping the model from looping.

But the same report couldn't improve a Gemma-3-270M model that didn't loop in the first place. And these studies only measured gains against the base model. So the open question is whether WSP can actually stand in for GRPO.

### Prior work

Before WSP, there were two main ways to change a model. The first is reinforcement learning with answer-checking rewards, like GRPO: many sampled answers per question, thousands of steps, many weights updated.

The second is model editing and activation steering. These make small, targeted changes, like rewriting a stored fact, or nudging activations in a fixed direction to make a model more truthful. But they target single facts or behaviors, not multi-step reasoning.

WSP is a new category. It hands both the decision of what to change and how to change it to an LLM agent.

### Key idea

The authors started by looking at their own WSP edits. The effective ones were narrow. They mostly targeted unfinished or malformed answers, or overlong reasoning, and each one changed less than one percent of the weights.

Of the twelve edits that significantly raised accuracy, nine changed only the embeddings of one to seven tokens. The most common target was the end-of-turn token, the one that tells the model its reply is over.

That led to a hypothesis. WSP mainly repairs how a model finishes and marks its answer, not how it reasons.

This opening figure makes it concrete with two GSM8K questions. On question two fifty-three, Qwen3-0.6B gets the right answer, eighteen. It writes the opening answer tag, then stops before the closing tag, so the grader rejects it.

The WSP agent's fix was to scale the end-of-turn token's embedding by zero point seven. The edited model writes the same reasoning, but now closes the tag, and the answer counts.

Question one forty is different. The base model skips one of two required subtractions and answers eighty percent instead of twenty. The WSP-edited model makes the exact same mistake, just neatly inside a valid tag. The GRPO model fixes the reasoning.

### Method

To test the hypothesis, the authors set up a matched comparison. Both methods start from the same base model, see the same training split, and get feedback from the same grader. Then everything is evaluated under one protocol on the official held-out sets.

There are five base models: four Qwen models from half a billion to four billion parameters, plus Gemma-3-270M. And four benchmarks: GSM8K for grade-school math, MATH for competition math, BoolQ for yes-or-no reading comprehension, and ARC-Challenge for multiple-choice science. That's twenty settings.

On the GRPO side, the model samples a group of answers per question. A correct answer gets a reward of two, anything else zero, and each answer's advantage is its reward minus the group mean. That trains rank-sixteen LoRA adapters on every attention and MLP projection, for one epoch.

On the WSP side, the agent is Codex CLI running GPT six Astra at high reasoning effort. It sits in a sandbox with read access to the base weights and the training split as practice questions. It gets at most fifty calls to the model. One call can answer up to five hundred and twelve practice questions, or return activations and next-token probabilities for up to one thousand and twenty-four texts.

The agent may not compute gradients, fit parameters to data, or automate a search over candidate edits. It hands back an edit file, a script that rebuilds the edit from the base weights, and notes with its evidence. If no candidate passes the decision rule it set in advance, it delivers an empty edit and the model stays unchanged. That happened in five of the twenty main sessions.

The evaluation is where this paper earns its keep. The authors introduce the Format-Content Split, or FCS. Every response is graded twice. The strict grader looks for a single final answer in a recognized form, like inside closed answer tags, and counts it wrong otherwise. The lenient grader, when it can't find a final answer, checks the last answer the response mentions.

That lets any gain in strict accuracy split exactly into two parts. One is the lenient gain, which means the content of the answers changed. The other is recovered answers: answers that were already right but couldn't be parsed.

The authors also look separately at questions where the base model's answer was already parsed. There's no format to fix there, so the only way to gain is to actually change the answer.

### Results

Start with the headline numbers in Table 1. Across the twenty settings, GRPO significantly raises strict accuracy in eighteen. WSP does it in twelve.

Head to head, GRPO is significantly ahead in thirteen settings, by up to thirteen and a half points. WSP is significantly ahead in just one, Qwen2.5 on ARC-Challenge, forty-one point eight percent against thirty-six point three. The other six comparisons aren't significant.

In five settings, the WSP agent delivered an empty edit, because none of its candidate edits significantly beat the base model on fresh practice questions.

Now the split. Take Qwen3-0.6B on GSM8K. GRPO gains twenty-one point one five points of strict accuracy: ten point zero one from the lenient gain, and eleven point one four from recovered answers. WSP gains ten point zero eight, and only zero point six eight of that is lenient gain. Nine point four is recovered answers.

This figure shows all three small Qwen models. The horizontal axis is lenient gain, the vertical axis is recovered answers. For Qwen3 on GSM8K, MATH and ARC-Challenge, and Qwen3.5 on ARC-Challenge, the WSP arrows point almost straight up. Lenient gains are at most two point three points and not significant, while recovered answers contribute five to nineteen and a half points.

Restrict to questions with a parsed base answer, and the gap gets sharper. In the nine small-Qwen settings outside ARC-Challenge, GRPO improves every one significantly, by one point seven to fifteen point six points. WSP never improves significantly, with changes from minus one point eight to plus two point five.

There's another pattern. On the small Qwen models, WSP only delivers a non-empty edit where at least six point one six percent of base answers are correct but unparsed. Every empty edit is where that share is at most two point one two percent. GRPO, meanwhile, still improves where there's almost nothing to recover. On Qwen3.5 BoolQ that share is zero point zero three percent, and GRPO still gains four point seven points.

### Comparison

So which part of a WSP edit does the work? The ablation is in Table 2. In every multi-part edit, a single component that rescales one or two embedding rows keeps fifty-seven to ninety-nine percent of the gain.

The extreme case is Qwen3 on BoolQ. The end-of-turn row alone accounts for twenty-three point zero six of the edit's twenty-three point three nine points.

The more telling comparison is a baseline with no training at all: constrained decoding. The model reasons freely, and only its final answer is restricted to a valid label, a number, or the required answer structure.

Across the seven settings with many correct but unparsed answers, constrained decoding lands within minus one point two two to plus two point seven three points of WSP. It beats WSP in five of them, and never differs significantly. Same effect, zero weights changed.

Transfer tells the same story, as this figure shows. Each adapter or edit is tested on the other three benchmarks. GRPO adapters significantly raise strict accuracy in seventeen of thirty-six transfers and lower it in three. WSP edits raise it in five of twenty-one and lower it in six.

One example. The Qwen3 BoolQ edit, applied to MATH, pushes eighty-eight point three eight percent of answers to the token limit. Strict accuracy drops by twenty-seven point eight four points, while lenient accuracy barely moves. The authors' reading is that WSP edits transfer through the format behavior they change.

On cost, WSP has no consistent edge. GRPO uses three to eleven times as many GPU hours as WSP's model calls, but the agent reads between seventy-eight point four million and a hundred and fifty-two point two million tokens per base model. At list prices, GRPO costs seventy to two hundred and thirty-six dollars per base model, WSP one hundred and eleven to two hundred and seventeen. WSP is cheaper only on Qwen3.5.

The findings also hold up. Two more WSP sessions for each of the twelve small-Qwen settings gives thirty-six independent sessions, and all twenty-seven outside ARC-Challenge trail GRPO. Shuffling the test questions and re-evaluating moves strict accuracy by at most one point eight eight points.

My read is that the conclusion has a clear scope. It shows that on these small models and benchmarks, WSP is mostly fixing format. It doesn't show that the approach itself is a dead end.

My read is also that it's a warning about small-model reasoning scores in general. Check how strict the grader is first. On ARC-Challenge, up to nineteen point eight percent of base answers were correct but unparsed, and in that situation a rising score is easy to mistake for better reasoning.

### Limitations

The authors list their own limitations. The study covers base models from zero point two seven to four billion parameters, and four benchmarks that can be graded automatically.

WSP is represented by one agent, Codex CLI with GPT six Astra, at the fifty-call budget of earlier WSP studies, and GRPO by one LoRA recipe per benchmark. Each GRPO setting was also trained just once, and the authors cite other work to argue that seed variation is small.

The agent's model is proprietary, so a session can't be replayed token for token. But every edit comes with a script that rebuilds it byte for byte from the public base weights, and the authors release their code and prompts.

### Future work

There's no separate future-work section. The authors' closing point is that a gain in strict accuracy is not, by itself, evidence of better reasoning, and that FCS can show how much of any post-training gain comes from format.

My read is that the thing to watch is whether a stronger agent, a bigger call budget, or larger models would let WSP change the reasoning itself. This paper tested one agent with fifty calls, so its verdict may not carry over.

My read for anyone doing post-training: report strict and lenient scores side by side, or try a training-free fix like constrained decoding first, and see how much of your gain is just format.

That's today's Daily Frontier Papers. The paper is linked in the description.

