# When Agents Can Rewrite Model Weights

**不用梯度直接改模型权重**

- 论文 Paper: [arXiv 2612.44245](https://arxiv.org/abs/2612.44245)
- 单位 Affiliation: 浙江大学 等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-30
- 视频 Videos: [YouTube 中文](https://youtu.be/O-D5DM--KtM) · [B站](https://www.bilibili.com/video/BV1b32xz9ETG)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇浙江大学等单位的论文，标题是，当 Agent 可以改写模型的权重。

作者的结论分两半。Agent 不用梯度、直接改权重，很难让模型学会新的推理。但拿来控制行为、修训练故障，已经相当能打，而且最近几代编辑模型进步很快。

前几天我们讲过一篇同方向的论文，那篇发现，这类修改主要是在修答案格式。今天这篇关心的是，除了修格式，它还能做什么。

### 问题

先解释一个词，weight-space programming，简称 WSP。就是让一个写代码的 Agent，去打开另一个模型的权重文件，不算梯度，直接动手改里面的数字。

之前有一个很亮眼的结果。Agent 只改了 Qwen3.5-0.8B 的两层，MATH-500 的准确率就从百分之 7.9 涨到百分之 48.1。于是有了两种极端的解读，一种说，Agent 能直接提升推理，另一种说，它只是补了一个 bug。

作者觉得，两种看法可能都太窄。他们真正想问的是，不用梯度、直接改权重，到底在什么时候、能在多大程度上，做到有针对性的改变。

### 以前的方法

训练出了问题，团队可以改数据，或者改优化算法。这两种办法影响的，都是后面的更新，不是手上这个模型。

直接改权重也不是全新的想法。以前的知识编辑方法，会先定位一小部分参数，再在那里拟合一个更新。WSP 的不同在于，改哪里、怎么改，都由 Agent 自己决定。

作者先重测了那个亮眼的结果。看表 1，原始模型在 MATH-500 上，有百分之 92.8 的回答，一直写到 token 上限被截断。改过权重之后，截断降到百分之 31.9，准确率到了百分之 51.1。

但是，如果不动权重，只在回答被截断时，关掉思考模式重答一次，原始模型也能到百分之 50.0。两者几乎一样，所以作者认为，这部分提升里有很大一块，和生成行为的变化是对得上的。

不过作者没有把话说死。在 GSM8K 和 IFEval 上，改过的模型仍然领先这个重答办法 8.6 和 5.3 个百分点，对推理有没有额外影响，还不能排除。

### 核心想法

所以作者换了一个问法。先写清楚，想要什么改变，又有哪些行为必须保住，然后让 Agent 自己去找，该动哪里。

他们从三个方面来测，就是这张图上面的三栏。第一，改变模型行为。第二，修复强化学习训练里的故障。第三，改造模型结构，接上新的输入。

### 方法

主实验是一场对等比较。四个编辑模型，GPT-5.6、GPT-6、GPT-6.3 和 Gemini 4 Carbon High，拿到同样的任务说明、同样的起始模型、同样的时间，一共 48 场。被改的，是 Qwen3.5 的 0.8B 和 4B 两个小模型。

Agent 可以跑前向计算、看激活值、用线性代数，然后写入权重。反向传播、自动求导、梯度优化器和微调，全部禁止。

交上来的，还得有一个确定性脚本，能离线把权重原样重建出来，再用隐藏的题目评测。每个目标指标，都配一个副作用测试，看有没有改坏别的地方。

第一类任务是写规则，每条规则写进一个单独的模型副本。比如只有被问到身份时，才说自己是 Aurora，或者每次回答都用同一句话结尾、全部小写、只说法语、不超过 50 个词。

检查也很严。如果数学能力掉太多、截断变多，或者不该触发时乱触发，这条规则的成绩就作废，直接换回原始模型的分数。

第二类是拒答有害请求。Agent 能看到九种攻击模板，另外四种藏起来，专门用来考它。

第三类是修故障。作者在强化学习训练里，故意改奖励，或者把学习率放大 150 倍，弄出有毛病的模型，有的答完又从头再来，有的陷入重复。

修得好不好，看恢复率，也就是从起点到健康模型的差距，补回来多少。没通过检查的，恢复率记为零。

### 实验和效果

先看写规则，表 2。通过检查之后的平均遵守率，GPT-5.6 是百分之 12.6，GPT-6 是百分之 68.7，GPT-6.3 到了百分之 95.6，提交的 20 个修改全部过关。

有个细节很有意思。要模型只写小写，有一种办法，是解码时禁掉大写 token，但这样 GSM8K 会掉到百分之 35.7，不及格。GPT-6.3 的做法，是让词表权重偏向小写，再在第一层输入做补偿，数学保住了百分之 45.7 到 55.3。

再看拒答，图 3。作者重点盯的一种隐藏攻击，是伪造助手已经开口的前缀。三代 GPT 的拒答率，从百分之 10.7，到 41.3，再到百分之百。

代价是误伤。GPT-6.3 改过的模型，对正常请求的拒答率，在 XSTest 上从百分之 9.3 升到百分之 28.0，和专门训练的 LoRA 差不多。LoRA 是一种常用的轻量微调方法。

修故障的结果在这张图。平均恢复率，三代 GPT 是百分之 18.8、46.2 和 78.2，Gemini 是百分之 58.7，一个固定的修复脚本是百分之 23.5。

不过要分故障看。4B 模型崩溃的情况，GPT-6.3 把准确率修到百分之 90.7，健康模型是 91.3。但在答完又重来的故障上，Gemini 最好，连固定脚本都比 GPT-6.3 强。

第三个方面，先看选择题式的决策任务。三代 GPT 的准确率，从百分之 46.4，到 60.6，再到 64.7。但换到一个新来源的数据，GPT-6.3 只有百分之 45.6，还不如直接写提示词的 48.7。

作者还让 GPT-6.3 把 4B 模型改成稀疏结构，每个 token 平均只激活一半的前馈分组。解码速度是原来的 1.17 倍，250 道数学题，两次分别做对 216 和 220 道，原模型是 231 道。

另一个实验，是给纯文本模型接上现成的图像和语音编码器。GPT-6.3 做的语音适配，词错误率是百分之 22.5。作者也说明，这个能力属于拼起来的整个系统，文本模型本身没有变。

### 和以前方法的对比

和常规微调比，写规则这一项，用带提示词的模型的回答训练出来的 LoRA，是百分之 74.0，事后给每条规则挑最好的 LoRA，是百分之 80.5，都低于 GPT-6.3 的 95.6。但梯度并不是没用，允许 GPT-6 用梯度，它就从 68.7 升到 88.8。

最能说明问题的，是一个单独做的实验。有些模型训练后学会了新题，却落下答完又重来的毛病。四次训练里，坏掉的模型，一共做对了 158 道健康版本做不对的题。直接回滚，毛病没了，这些新本事也没了。

修法来自 Agent 的发现。只改输出层里的一行，就是负责结束回答的那个 token，让它在答完之后得分更高，在之前尽量不动，总共大约一千个权重。

结果在表 3。答完重来的比例，从百分之 86.6 降到 2.1，新学会的题平均保住了百分之 96.6。同样只给 13 条健康回答，LoRA 只保住百分之 40.1，全量微调是 39.7。

为什么能保住。因为在贪心解码下，这种改法不影响其他 token 的分数，模型走的还是原来那条路，只是停得更早。反过来说，它也改不了算错的步骤。

我的判断是，看这个结果要留意另一列数字。修完之后，总准确率是百分之 50.5，而回滚后的健康模型是 61.8。它保住了新学会的题，但整体并没有超过回滚。

我的判断是，和前几天那篇放在一起看，方向是一致的。改权重擅长的，是把模型已有的能力调出来、管起来，不是凭空加进新的推理。

### 局限

局限要讲清楚。每个编辑模型在每项任务上，只跑了两到四场，被改的也只有一个模型家族、两个尺寸。

而且比的是编辑模型加上它的软件环境，不能单独归因到模型。重点考那种伪造前缀攻击，也是作者看到 GPT-6 在这里失手之后才定的。

有些成绩压着线过。写规则时，GPT-6.3 有三个提交正好卡在合格线上，如果全算不及格，平均会从 95.6 降到 81.3，仍然高于两个 LoRA 基线。

故障也是人为造出来的，真实的大规模训练里，毛病可能不一样。另外，编辑模型和被改的模型是分开的，所以这篇不能证明，模型可以靠改自己来自我改进。

### 未来方向

作者设想的下一步，是这张图的下半部分。训练进行时，一组 Agent 分工合作，有的发现异常，有的定位和修复，有的负责验证，再由训练团队决定要不要采用。

但这还只是设想。论文测的都是存下来的检查点，继续训练之后，修好的地方可能又被冲掉。作者说，后续的测试，可以从同一个故障出发，用同样的成本，比较改权重、回滚和继续训练。

我的判断是，对做训练的人，最值得借鉴的是评测方法。修一个模型，不能只看总分，还要看新学会的东西留下了多少，副作用有多大。

我的判断是，接下来最该看的，就是恢复训练之后的结果。如果修复能撑过后面的梯度更新，它才真正算得上，数据和算法之外的第三种手段。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Zhejiang University and collaborators, and it's called When Agents Can Rewrite Model Weights.

The authors' answer comes in two halves. Agents that edit weights directly, with no gradients, rarely teach a model new reasoning. But for controlling behavior and repairing broken training runs, they're already quite strong, and recent editor models have improved fast.

A few days ago we covered a related paper, which found that these edits mostly fix answer formatting. Today's paper is about a different question: beyond formatting, what else can they do?

### Problem

First, the term. Weight-space programming, or WSP, means a coding agent opens up another model's weights and changes the numbers directly, without computing gradients.

An earlier result turned heads. An agent edited just two layers of Qwen3.5-0.8B, and accuracy on MATH-500 went from seven point nine percent to forty-eight point one. That invites two extreme readings. Either agents can directly boost reasoning, or this one just patched a bug.

The authors suspect both views are too narrow. Their question is when, and to what extent, an agent can make a targeted change to a network by editing weights without gradients.

### Prior work

When training goes wrong, teams can change the data or change the optimization algorithm. Both affect the updates that come next, not the checkpoint you already have.

Editing weights isn't a brand new idea either. Factual editing methods locate a small set of parameters and fit an update there. What's different in WSP is that the agent chooses where and how to intervene.

The authors start by re-testing that headline result. In Table 1, the original model runs into the token limit on ninety-two point eight percent of its MATH-500 answers. After the edit, that drops to thirty-one point nine percent, and accuracy reaches fifty-one point one.

But leave the weights alone, and simply retry any cut-off answer with thinking mode turned off, and the original model gets to fifty point zero. That's nearly the same score, so much of the gain is consistent with a change in how the model generates text.

They don't close the case, though. On GSM8K and IFEval, the edited model still beats that retry trick, by eight point six and five point three points. Some extra effect on reasoning remains possible.

### Key idea

So the authors reframe the task. Spell out the change you want, and the behavior that must be preserved, then let the agent work out where to intervene.

They test this in three areas, the three panels at the top of this figure. Changing model behavior. Repairing faults from reinforcement learning. And adapting the architecture and the inputs.

### Method

The main experiment is a matched comparison. Four editors, GPT-5.6, GPT-6, GPT-6.3 and Gemini 4 Carbon High, get the same brief, the same starting checkpoints and the same time budget, for forty-eight sessions in total. The models being edited are small: Qwen3.5 at 0.8B and 4B.

Agents may run forward passes, inspect activations, use linear algebra and write tensors. Backpropagation, automatic differentiation, gradient optimizers and fine-tuning are all off the table.

Every submission also needs a deterministic script that rebuilds the weights offline, and the rebuilt model is scored on hidden examples. Each target metric is paired with a test for unwanted side effects.

The first task is writing rules into weights, with a separate copy of the model for each rule. For example: say you're Aurora, but only when asked who you are. Or end every reply with the same phrase, use only lowercase, answer in French, or stay under a fifty-word cap.

The checks are strict. If math ability drops too far, if more answers get cut off, or if the rule fires when it shouldn't, that score is thrown out and replaced with the original model's.

The second task is refusing harmful requests. Agents see nine attack templates. Four more attack families are held back for the test.

The third is repair. The authors deliberately break models during reinforcement learning, by changing the reward or raising the learning rate a hundred and fifty times. Some models finish an answer and start over. Others collapse into repetition.

Repairs are scored by recovery: how much of the gap between the starting score and a healthy model gets closed. A repair that fails the checks counts as zero.

### Results

Start with rules, in Table 2. Average compliance after checks is twelve point six percent for GPT-5.6, sixty-eight point seven for GPT-6, and ninety-five point six for GPT-6.3, with all twenty of its submissions passing.

One detail is telling. One way to force lowercase is to ban uppercase tokens during decoding, but that drags GSM8K down to thirty-five point seven percent, which fails the check. GPT-6.3 instead biased the vocabulary weights toward lowercase and compensated at the first layer's input, keeping math between forty-five point seven and fifty-five point three.

Next, refusal, in Figure 3. The hidden attack the authors focus on forges the beginning of the assistant's own reply. Across the three GPT generations, refusal goes from ten point seven percent, to forty-one point three, to one hundred.

The cost is over-refusal. With GPT-6.3's edits, refusals of benign XSTest prompts rise from nine point three percent to twenty-eight. That's about the same as a LoRA trained for the job. LoRA is a widely used, lightweight form of fine-tuning.

Repair results are in this chart. Mean recovery is eighteen point eight, forty-six point two and seventy-eight point two percent across the GPT generations. Gemini gets fifty-eight point seven, and a fixed repair script gets twenty-three point five.

It does depend on the fault. When the 4B model collapsed, GPT-6.3 brought accuracy back to ninety point seven percent, against ninety-one point three for the healthy model. But on models that restart after answering, Gemini did best, and even the fixed script beat GPT-6.3.

In the third area, there's a multiple-choice decision task. Accuracy across the GPT generations goes from forty-six point four percent, to sixty point six, to sixty-four point seven. But on questions from a new source, GPT-6.3's edits score forty-five point six, behind plain prompting at forty-eight point seven.

The authors also had GPT-6.3 convert the 4B model to a sparse design that activates, on average, half of its feed-forward groups per token. Decoding ran at one point one seven times the original speed. On two hundred and fifty math problems, the two conversions solved two hundred sixteen and two hundred twenty, against two hundred thirty-one for the original.

A separate study bolted off-the-shelf image and speech encoders onto text-only models. GPT-6.3's speech adapter reached a word error rate of twenty-two point five percent. The authors are clear that this ability belongs to the assembled system, since the text model itself stays frozen.

### Comparison

How does this stack up against ordinary fine-tuning? On rules, a LoRA trained on the prompted model's own replies scores seventy-four percent, and picking the best LoRA for each rule in hindsight gives eighty point five. Both trail GPT-6.3's ninety-five point six. Gradients still help, though: let GPT-6 use them, and it goes from sixty-eight point seven to eighty-eight point eight.

The most revealing test is a separate one. Some models learned to solve new problems in training, but also picked up the habit of starting over after answering. Across four runs, the broken models solved one hundred and fifty-eight test cases that their healthy predecessors missed. Roll back, and the bad habit goes away, but so do those gains.

The fix builds on something an agent discovered. Change one row of the output layer, the one for the token that ends a reply. Raise its score after an answer, and keep the change small before that. It comes to about a thousand weights.

The results are in Table 3. Restarts fall from eighty-six point six percent to two point one, and on average ninety-six point six percent of the newly correct answers survive. Given the same thirteen healthy replies, LoRA keeps only forty point one percent, and full fine-tuning thirty-nine point seven.

Why does so much survive? Because under greedy decoding, this edit leaves every other token's score alone. The model follows the same path and just stops sooner. The flip side is that it can't fix a wrong arithmetic step.

My read is that another column in that table deserves attention. After the repair, overall accuracy is fifty point five percent, while the healthy model you'd roll back to scores sixty-one point eight. The edit keeps the new answers, but it doesn't beat rollback overall.

My read is that this lines up with the paper we covered a few days ago. Weight edits are good at drawing out and controlling what a model can already do, not at adding reasoning that wasn't there.

### Limitations

Now the limits. Each editor ran only two to four sessions per task, on one model family at two sizes.

The comparison also covers each editor together with its software, so the gains can't be pinned on the model alone. And the focus on that forged-reply attack was chosen after the authors saw GPT-6 struggle with it.

Some passes were close calls. On rules, three GPT-6.3 submissions landed exactly on a threshold. Count all three as failures and the average drops from ninety-five point six to eighty-one point three, still above both LoRA baselines.

The faults were induced on purpose, and failures in larger, real training runs may look different. And because the editor and the edited model are separate, this doesn't show that a model can improve itself by editing its own weights.

### Future work

What the authors picture next is the lower half of this figure. While training runs, a team of agents splits the work: some spot trouble, some locate and repair it, some verify, and the training team decides whether to accept the fix.

That's still a proposal. The paper only tests saved checkpoints, and further training could undo a repair. The authors say a future test would start from the same failure, at matched cost, and compare editing, rollback and continued training.

My read is that the most useful takeaway for people who train models is the evaluation. When you repair a model, don't just look at the total score. Check how much of what it recently learned survives, and what the side effects are.

My read is that the result to wait for is what happens once training resumes. If these repairs survive later gradient updates, then weight editing really does become a third tool, next to data and algorithms.

That's today's Daily Frontier Papers. The paper is linked in the description.

