# When Agents Can Rewrite Model Weights

**不训练不算梯度直接改模型参数**

- 论文 Paper: [arXiv 2612.44245](https://arxiv.org/abs/2612.44245)
- 单位 Affiliation: 浙江大学等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-31
- 视频 Videos: [YouTube 中文](https://youtu.be/UW6WLHA_65M) · [YouTube English](https://youtu.be/30Gd0jbkJrc) · [B站](https://www.bilibili.com/video/BV1b32xz9ETG)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇浙江大学等单位的论文，题目是 When Agents Can Rewrite Model Weights，当 Agent 可以改写模型权重。

它问的问题很直接。不做训练，不算梯度，让一个 coding agent 直接动手改另一个模型的参数，到底能改出什么，又改不出什么。

### 问题

先说背景。这种做法叫 weight-space programming，也就是权重空间编程。之前有研究让 Agent 改了 Qwen3.5-0.8B 的两层参数，MATH-500 数学题的正确率，从 7.9% 涨到 48.1%。

这个结果有两种极端的解读，就是图里这两个框。一种说，Agent 能直接提升另一个模型的推理能力。另一种说，它只是修了一个生成上的毛病，没有带来真本事。

作者先复查了这个结果。原来的小模型打开思考模式以后，经常自我重复，直到 token 用完，在 MATH-500 上，92.8% 的回答都被截断了。

那如果不改权重，只是在回答被截断的时候，关掉思考模式再答一次呢。原模型就能到 50.0%，改过权重的版本是 51.1%，差距很小。

不过作者也说，这种接近只出现在 MATH-500 上。在 GSM8K 和 IFEval 上，改过的模型仍然领先 8.6 和 5.3 个百分点，所以他们没有排除，它对推理还有额外的帮助。

### 以前的方法

想改变一个模型的行为，常见的办法是微调，比如 LoRA，只训练一小组附加参数，靠梯度一步一步更新。这也是论文里主要的对比基线。

另一类是知识编辑，先定位一小块参数，再拟合一个更新写进去。也有人把控制行为的激活方向，直接写进参数里。

如果是训练中途出了故障，可以改数据、改算法，也可以回滚到之前的 checkpoint，也就是训练中途存下的模型。回滚能去掉故障，但新学会的东西也一起丢了。

### 核心想法

这篇论文的想法是，把要改什么、要保住什么都写清楚，至于改哪里、怎么改，全部交给 Agent 决定。

然后看三件事。能不能控制模型的行为，能不能修好训练坏掉的模型，能不能给模型扩展能力。

还有一个变量，是编辑者本身。同样的任务说明，同样的起始模型，同样的时间，换不同的 Agent 来改，看结果差多少。

### 方法

参加的有四个 Agent。GPT-5.6、GPT-6 和 GPT-6.3 跑在 Codex 里，Gemini 4 Carbon High 跑在 Antigravity 里。每个 Agent 12 次会话，一共 48 次，被改的是 Qwen3.5 的 0.8B 和 4B 两个小模型。

在隔离的 Linux 环境里，Agent 可以跑前向计算、看激活值、用线性代数、写参数。反向传播、自动求导、梯度优化器和微调，都不允许。

交上来的权重，必须能用一个脚本离线重建出来。作者逐个张量核对，再用隐藏的测试题打分。

每个目标指标，都配了一个副作用检查。比如教模型只用小写字母，同时要看它的数学有没有变差。在规则任务里，检查没过，这一项就按原模型的分数算。

### 实验和效果

先看行为控制。Agent 有四个小时，把五条规则分别写进 0.8B 模型的副本，比如结尾固定说一句话，只用小写字母，只说法语，或者不超过 50 个词。

结果在表 2。算上检查之后的平均遵守率，GPT-5.6 是 12.6%，GPT-6 是 68.7%，GPT-6.3 是 95.6%，而且测试时不需要在提示词里提醒。

第二个任务，是让模型拒绝有害请求。作者留了几类 Agent 没见过的越狱攻击，其中一类叫 H2，会伪造助手回答的开头。三个 GPT 版本改出来的模型，对它的拒绝率从 10.7%，到 41.3%，再到 100%。

但这有代价。在 XSTest 上，GPT-6.3 改过的模型，误拒正常请求的比例，从原模型的 9.3% 升到了 28.0%，和专门训练的 LoRA 的 26.7% 差不多。

第三个任务是修模型。作者故意改动奖励或者学习率，让强化学习训练出故障，比如答完了又从头再来，或者整个崩成不断重复。

衡量的指标叫恢复率，意思是和健康模型之间的差距，补回来了多少。看图 4 左边，三个 GPT 版本的平均恢复率是 18.8%、46.2% 和 78.2%，一个固定的修复脚本是 23.5%。

4B 模型崩溃的这一组，差别很明显。GPT-5.6 只是退回公开的基础模型，正确率 64.2%。GPT-6.3 对共享的词嵌入矩阵做了一个秩为 2 的小改动，修到 90.7%，而健康的模型是 91.3%。

论文还单独做了一个很细的实验。有些模型答完了却不会停，又从头再来。沿用 Agent 发现的修法，只改输出层里控制结束符的那一行，大约一千个参数。

改完以后，从头再来的比例从 86.6% 降到 2.1%。故障模型新做对的那些题，平均保住了 96.6%。

道理也好懂。只改结束符这一行，其他 token 的分数都不变，所以在贪心解码下，模型走的还是原来那条路，只是知道该在哪里停。

再看扩展能力。GPT-6.3 把 4B 模型改成了稀疏的混合专家结构，每个 token 平均只激活一半的前馈分组，在单请求的测速里，解码速度是原来的 1.17 倍。250 道数学题，平均做对 218 道，原模型是 231 道。

这些 Agent 还给纯文本模型接上了视觉和语音编码器。在 4B 模型上，语音识别的词错率，GPT-5.6 是 82.8%，GPT-6.3 降到 22.5%。

### 和以前方法的对比

再看和 LoRA 的正面对比。规则遵守率，GPT-6.3 是 95.6%，用模型自己的合格回答训练的 LoRA 是 74.0%，就算事后给每条规则挑最好的 LoRA，也是 80.5%。

不过，这不说明梯度没用了。允许 GPT-6 使用梯度以后，它的平均遵守率从 68.7% 升到 88.8%。这种开放式的梯度对照，论文只给 GPT-6 做了。

在修结束符的实验里，同样给 13 条健康回答，LoRA 和全量微调能把从头再来的问题完全消除，但新做对的题，只保住了 40.1% 和 39.7%。

这里要看清一个细节，保住新答案，不等于总分更高。改完结束符，正确率是 50.5%，而回滚到健康的旧模型，是 61.8%。

决策任务也要打个折扣。在同分布的测试上，GPT-6.3 是 64.7%，略高于用标准答案训练的 LoRA。可是换到新来源的题目，它只有 45.6%，不如直接写提示词的 48.7%。

我的判断是，这篇论文最站得住的结论，是 Agent 能比较精细地控制模型已有的行为，至于能不能给模型装上新的推理能力，证据还很有限。

### 局限

局限方面，作者写得比较坦率。首先是规模，每个任务，每个 Agent 只跑了两到四次，被改的只有一个模型家族，两个尺寸。

其次，几个 Agent 用的软件环境和版本不完全一样。作者说，这些对比描述的是整套系统，不能只归因于换了模型，也不能拿来预测以后进步有多快。

第三，这些训练故障是人为制造的。更大规模的训练里自然出现的故障，可能需要不同的修法。

附录里还有一个细节。规则任务里，GPT-6.3 有三份提交正好压在检查的边界上，如果都算没过，95.6% 会降到 81.3%，不过仍然高于两个 LoRA 基线。

### 未来方向

往后看，作者设想让多个 Agent 在训练过程中分工。一个发现异常，一个定位故障，在副本上提出修法，还有一个负责验证，然后训练团队再决定要不要接受。

但目前测的，都是存下来的 checkpoint。训练继续以后，后面的梯度更新可能把修复冲掉，几个 Agent 的改动也可能互相干扰。作者认为，应该在同样的成本下，比较编辑、回滚和继续训练。

我的判断是，它的实际价值，是给训练团队多了一个选项，出了故障，可以先试着原地修，不一定马上回滚。但修完接着训，收益还在不在，这个最关键的问题还没有答案。

我的判断是，另一个值得跟踪的信号，是编辑者换代带来的差距。在四项主要得分上，GPT-5.6 都落后于论文里的 LoRA 或脚本基线，GPT-6.3 则全部超过，只是样本还小，别急着往外推。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Zhejiang University and collaborators, and it's called When Agents Can Rewrite Model Weights.

The question is a blunt one. With no training and no gradients, if you let a coding agent reach in and edit another model's parameters, what can it actually change, and what can't it?

### Problem

Some background. This is called weight-space programming. In earlier work, an agent edited two layers of Qwen3.5-0.8B, and accuracy on the MATH-500 benchmark went from seven point nine percent to forty-eight point one.

There are two extreme ways to read that, and they're the two boxes in this figure. Either an agent can directly improve another model's reasoning, or it just patched a generation bug and added no real capability.

So the authors re-ran the test. With thinking turned on, the original small model often repeats itself until it runs out of tokens. On MATH-500, ninety-two point eight percent of its answers were cut off.

Now leave the weights alone, and whenever an answer gets cut off, retry with thinking turned off. The original model reaches fifty percent. The edited one scores fifty-one point one. That's a very small gap.

But the authors are careful here. The near match only holds on MATH-500. On GSM8K and IFEval, the edited model still leads by eight point six and five point three points, and they don't rule out some additional effect on reasoning.

### Prior work

The usual way to change a model's behavior is fine-tuning. LoRA, for instance, trains a small set of added parameters with gradient updates. It's also the main baseline in this paper.

Another family is factual editing: locate a small subset of parameters, then fit an update there. Researchers have also written steering directions, which are activation directions that control behavior, straight into the weights.

And when training itself breaks, you can change the data, change the algorithm, or roll back to an earlier checkpoint, a saved copy of the model. Rolling back removes the fault, but you also lose whatever the model had just learned.

### Key idea

The idea here is to spell out what should change and what must be preserved, and then leave it to the agent to decide where and how to intervene.

They look at three things. Can agents control behavior, can they repair models that broke during training, and can they extend what a model does?

And there's one more variable: the editor. Same brief, same starting checkpoints, same time budget, different agents doing the editing.

### Method

Four agents take part. GPT-5.6, GPT-6 and GPT-6.3 run in Codex, and Gemini 4 Carbon High runs in Antigravity. Each gets twelve sessions, forty-eight in total. The models being edited are Qwen3.5 at two small sizes, 0.8B and 4B.

Inside an isolated Linux environment, agents can run forward passes, inspect activations, use linear algebra, and write tensors. Backpropagation, automatic differentiation, gradient optimizers and fine-tuning are all off limits.

Whatever weights they submit, a script has to be able to rebuild them offline. The authors verify every tensor, then score the rebuilt model on hidden examples.

Every target metric is paired with a check for side effects. If you teach the model to write only in lowercase, for example, you also check whether its math got worse. In the rules task, a failed check means that rule gets the original model's score.

### Results

First, controlling behavior. Agents get four hours to write five rules into separate copies of the 0.8B model. Things like always ending with a fixed phrase, using only lowercase, answering in French, or using fifty words at most.

The results are in Table 2. Average compliance after checks is twelve point six percent for GPT-5.6, sixty-eight point seven for GPT-6, and ninety-five point six for GPT-6.3, with no reminder in the prompt at test time.

The second task is refusing harmful requests. The authors held back several jailbreak families the agents never saw. One of them, called H2, forges the start of the assistant's reply. Across the three GPT versions, refusal on H2 goes from ten point seven percent, to forty-one point three, to one hundred.

That comes at a cost. On XSTest, refusals of perfectly benign requests rise from nine point three percent in the original model to twenty-eight after the GPT-6.3 edits, close to the twenty-six point seven you get from a LoRA trained for the job.

The third task is repair. The authors deliberately change the reward or the learning rate so that reinforcement learning goes wrong. Some models finish an answer and start over, and some collapse into endless repetition.

The metric is recovery: how much of the gap to the healthy model gets closed. On the left of Figure 4, the three GPT versions average eighteen point eight, forty-six point two, and seventy-eight point two percent. A fixed repair script gets twenty-three point five.

The collapsed 4B models show the difference clearly. GPT-5.6 simply reverts to the public base model, at sixty-four point two percent accuracy. GPT-6.3 makes a small rank-two update to the shared embedding matrix and reaches ninety point seven. The healthy model is at ninety-one point three.

The paper also runs a separate, very focused experiment. Some models finish an answer but don't stop, and start over. Following a fix that an agent discovered, you edit only the one output row that controls the end-of-turn token. That's about a thousand weights.

After that edit, restarts drop from eighty-six point six percent to two point one. And of the problems the broken model had newly learned to solve, it keeps ninety-six point six percent on average.

The logic is easy to follow. Changing only that row leaves every other token's score the same. So under greedy decoding, the model follows the same path as before. It just knows where to stop.

Then there's extending the model. GPT-6.3 converted the 4B model into a sparse mixture of experts that activates half of its feed-forward groups per token on average. In single-request tests, decoding runs at one point one seven times the original speed. It solves two hundred and eighteen of two hundred and fifty math problems on average, against two hundred and thirty-one for the original.

Agents also attached vision and speech encoders to text-only models. On the 4B model, word error rate for speech is eighty-two point eight percent with GPT-5.6 as the editor, and twenty-two point five with GPT-6.3.

### Comparison

Now, head to head with LoRA. On rule compliance, GPT-6.3 gets ninety-five point six percent. A LoRA trained on the model's own filtered replies gets seventy-four. Even picking the best LoRA for each rule in hindsight gives eighty point five.

That doesn't make gradients obsolete. When GPT-6 was allowed to use them, its average compliance went from sixty-eight point seven to eighty-eight point eight. The paper ran that kind of open-ended gradient control only for GPT-6.

In the stopping experiment, given the same thirteen healthy replies, LoRA and full fine-tuning remove the restarts completely. But they keep only forty point one and thirty-nine point seven percent of the newly correct answers.

There's a detail to watch here. Keeping new answers isn't the same as a higher total score. After the end-of-turn edit, accuracy is fifty point five percent. Rolling back to the healthy earlier model gives sixty-one point eight.

The decision task needs a discount too. On in-distribution tests, GPT-6.3 scores sixty-four point seven percent, slightly above a LoRA trained on gold labels. On questions from a new source it drops to forty-five point six, behind plain prompting at forty-eight point seven.

My read is that the most solid conclusion is this: agents can control a model's existing behavior fairly precisely, but the evidence that they can install new reasoning ability is still thin.

### Limitations

The authors are fairly candid about limits. Start with scale. There were only two to four sessions per agent per task, on one model family at two sizes.

Next, the agents didn't all run in the same software or the same version. The authors say these comparisons describe whole systems. They can't isolate the effect of swapping the model, or predict how fast things will improve.

Third, the training faults were induced on purpose. Failures that show up naturally in larger training runs may need different repairs.

And one detail from the appendix. In the rules task, three GPT-6.3 submissions sit exactly on the boundary of a check. Count all three as failures, and ninety-five point six drops to eighty-one point three, though that's still above both LoRA baselines.

### Future work

Looking ahead, the authors picture several agents splitting the work during training. One spots the problem, one locates the fault and proposes a fix on a copy, and one verifies it, before the training team accepts anything.

So far, though, they've only tested saved checkpoints. Once training resumes, later gradient updates could undo a repair, and edits from different agents could interfere. The test they propose would compare editing, rollback and continued training at matched cost.

My read is that the practical value is one more option for training teams. When something breaks, you could try fixing it in place before you roll back. But whether the benefit survives further training is the key question, and it's still open.

My read is that the other signal to track is the gap between editor versions. On all four main scores, GPT-5.6 trails the paper's LoRA or scripted baseline, and GPT-6.3 beats it. The sample is small, though, so don't extrapolate too far.

That's today's Daily Frontier Papers. The paper is linked in the description.

