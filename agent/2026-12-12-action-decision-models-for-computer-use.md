# Action Decision Models for Computer Use

**训练时偷看后果部署时直接挑动作**

- 论文 Paper: [arXiv 2612.11711](https://arxiv.org/abs/2612.11711)
- 单位 Affiliation: 华盛顿大学等
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-12
- 视频 Videos: [B站](https://www.bilibili.com/video/BV1tDCUz1Ejk)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇华盛顿大学牵头的论文，题目叫 Action Decision Models for Computer Use，也就是给电脑操作 Agent 用的动作决策模型。

它想解决的问题是，Agent 在每一步想出好几个看起来都合理的动作时，到底该执行哪一个。

### 问题

先说场景。电脑操作 Agent，就是看着屏幕截图，自己点击、输入、滚动，替你在网页或者桌面上完成任务。

论文举的例子是填一张网上表单。Agent 可以直接提交，可以先检查缺了什么，也可以跳到相关页面。每个动作都说得通，但后果可能差很多，看似高效的一步可能走进死胡同，看似绕路的查资料，反而可能成功。

难点在于，一个动作好不好，要执行之后才知道。而且有些动作，比如下单买东西，做了就很难撤回。

### 以前的方法

第一类是过程奖励模型，简称 PRM，给每一步打分，有的靠进度清单，有的学动作价值，有的让模型推理比较。共同问题是，没看到后果，只能去猜。

第二类是真的往前试，把每个候选动作都执行一遍，看接下来会发生什么。证据最直接，但每一步、每个候选都要试，计算很贵。

还有 Q-learning 这类价值函数方法，去估计每个动作最终能拿到多少回报，也就是给一个绝对的分数。

### 核心想法

这篇的思路是，训练的时候花钱往前试，部署的时候不试。

具体说，有一个老师，它能看到每个候选动作执行之后的几步后续画面，这叫特权前瞻，privileged lookahead。再训练一个学生，只看当前画面和历史，去学老师的选择。

学生学的不是每个动作值多少分，而是在这几个候选里更偏向哪一个，也就是相对偏好。论文把这个学生叫动作决策模型，简称 ADM。

这样学到的偏好有两个用处。一是测试时多采样几个候选，让 ADM 挑一个执行，这叫 test-time scaling。二是反过来训练 Agent 本身。

### 方法

先看数据怎么来。被研究的 Agent 是一个 4B 参数的网页模型，叫 OpenWebRL-SFT-4B，基于 Qwen3-VL。在训练任务的每个状态，让它采样 80 个候选动作，每 5 个分成一组。

每个候选都真的在浏览器里执行，再让 Agent 往下走三步，连动作本身共四步，也就是前瞻长度 H 等于 4。

五个候选连同后续截图，一起交给老师，GPT-5.5 或 GPT-6 Luna，挑出最好的一个。老师看不到任务最后成没成功，只看这几步画面。

最后的数据集是 2 万多组五选一，来自 2300 多个状态、896 个训练任务，和评测基准不重叠。

学生的训练就是一个分类问题，在五个候选里预测老师选了哪个，用交叉熵损失。如果两个候选其实是同一个点击，就平分这个标签，各算一半。

作者把这叫摊销前瞻。昂贵的试错只在造数据的时候做，部署时学生直接看当前画面就能选。

学生有两种形态。默认的叫 ADM-4B，是一个单独的 4B 解码器，用 LoRA 微调，读入任务、历史和五个候选，直接输出选第几个。

另一种更轻，叫 ADM-4M，是一个只有 4 百万参数的小打分头，直接复用 Agent 自己内部的特征，不需要第二个大模型。

训练 Agent 本身有两条路。离线的做法，是把 ADM 选中的动作和没选中的动作配成对，用 DPO 或者它的变体 RPO 来训练。RPO 对来自成功轨迹的样本，还会直接提高被选中动作的概率。

在线强化学习，是在原来的任务成败奖励上，加一项动作奖励。Agent 执行的动作和 ADM 选的一致就加分，不一致就减分。

这一项是为了救全军覆没的组。一组尝试全都失败时，只看结果的奖励分不出好坏，动作偏好还能分出来。系数设成 0.5，让任务结果仍然占主导。

### 实验和效果

评测用三个真实网页基准，WebVoyager、Online-Mind2Web 和 DeepShop，一共 1045 个任务。测试时，Agent 每一步采样 5 个候选，由 ADM 选一个执行。

结果在表 1。用本地浏览器，三次运行取平均，这个 4B Agent 平均成功率 39.9%，加上 ADM-4B 后是 45.7%，提高 5.8 个百分点。

在 Browser-Use 的隐身浏览器里，只跑了一次，平均成功率从 52.2% 提到 59.4%，提高 7.2 个百分点，其中 WebVoyager 提高了 9.9 个百分点。

换成一个更强的、用强化学习训练过的 8B Agent，ADM 还能再加 4.1 个百分点，平均到 68.6%。

对照组是多数投票，也就是五个候选里选出现最多的那个。它在本地浏览器只提高 0.6 个百分点，ADM 比它高 5.2 个百分点，说明 ADM 不只是在挑最常见的答案。

效率方面，ADM-4M 小头和 ADM-4B 的平均成功率一样，都是 45.7%，但每个任务的总计算量从 1.42 降到 0.85 PFLOPs，少了大约 40%。单次决策的平均延迟，从 474 毫秒降到 15 毫秒。

前瞻到底有没有用。附录表 A6 固定了结构和特征，用 GPT-5.5 带前瞻的标签训练的 23M 小头，平均成功率 44.5%，只看当前画面的标签是 41.3%。代价是标注更贵，每一千个标签从 29 美元涨到 150.5 美元。不过附录另一组对照里，4B 解码器用这两种标签，成功率都是 46.7%，作者的解读是，前瞻标签对小头特别有用。

图 4 有个例子，在 arXiv 网站上找最近的机器学习论文，候选里有点搜索，也有点返回。只看当前画面，或只看一步后果，老师都选错了，成功率是 0，看到四步才选对。图里能看到，点返回会回到同一个列表，再返回，就陷入循环。

还有一个反直觉的结果，小头不比大头差。4M、23M 和 1.8B 三种尺寸里，4M 的成功率最高，前瞻带来的提升也最大，是 5.7 个百分点。作者的结论是，单纯加大容量，替代不了更好的监督。

网页之外，在桌面环境 OSWorld-Verified 上，Qwen3.5-9B 的 SFT 模型加上 ADM，成功率从 55.7% 到 60.1%。在模拟家务环境 ALFWorld 上，Qwen3.5-4B 基础模型提高了 24.6 个百分点。不过每个环境的 ADM 都是单独训练的，不是零样本迁移。

再看训练 Agent 本身，在表 2。离线偏好训练后，平均成功率从 39.4%，提到 DPO 的 42.1% 和 RPO 的 45.1%，RPO 提高了 5.7 个百分点。

作为对照，直接用 Qwen3-VL-235B 这个大模型的成功轨迹继续做 SFT，平均还是 39.4%，原地不动。

在线强化学习的效果在 Online-Mind2Web 上评测，三次运行，加了 ADM 奖励的训练，比只看结果的训练成功率高 6 到 8 个百分点。重复动作也更少，但作者也说明，不能说是少重复带来了更高的成功率。

### 和以前方法的对比

同一张表 1 里，同样的 4B Agent 和本地浏览器下，作者还比了 Best-of-Q、PRO-CUA、WebDreamer、WebArbiter 这四种已有的打分方法。它们没有一个提高了平均成功率，最好的 WebDreamer 持平，WebArbiter 掉了 5.8 个百分点，ADM-4B 则是提高 5.8。同一张表里，API 决策模型 Jev 1.13.0 只跑了一次，是 45.9%，和 ADM-4B 相当。

附录里还有一个更对等的比较。同样用 GPT-4o 当 Agent，同样的分辨率，ADM-4B 在 Online-Mind2Web 上比 WebArbiter 高 11.3 个百分点。作者也说明，这分不清优势来自截图输入，还是五个候选的联合比较。

但也要看到和最强系统的差距。同一张表里，用 GPT-6.1 Sol 来做选择，平均成功率是 49.9%，比 ADM-4B 的 45.7% 还高 4.2 个百分点。在 OSWorld 上，ADM 加持后的 60.1%，也低于用 GPT-6.1 Sol 做选择的 67.3%。

我的判断是，这篇最有价值的不是某个分数，而是一个实用的结构，把大模型看着后果做的判断，蒸馏成 15 毫秒就能做决定的小头，同一份偏好，既能挑动作，又能训练 Agent。

我的判断是，弱点也要看清。隐身浏览器和 API 模型的结果只跑了一次，在线强化学习的规模也受算力限制，这些提升有多稳定，还需要更多复现。

### 局限

作者自己列了四条局限。

第一，端到端效率。小头降低了决策成本，但生成候选和浏览器交互，仍然要花时间。

第二，Agent 改进的规模。受算力限制，离线数据和强化学习迭代都不多，规模更大时效果如何还不清楚。

第三，候选集和前瞻。主要用五个候选，前瞻最长六步，更大的候选集、更长的前瞻，以及训练数据多少和构成的影响，都还没做消融。

第四，环境覆盖。每个环境单独训练一个 ADM，还没有通用版本，评测也主要在数字环境，物理环境还没测。

### 未来方向

未来方向，作者说正在把 ADM 扩展成能直接生成动作的独立 Agent，统一的跨环境 ADM，也留给了后续工作。

论文首页给出了代码和模型的链接。

我的判断是，对做 Agent 的团队来说，这条思路很好落地，不用改主模型，只要多采样几个候选，再训练一个小选择器。代价是前期要花钱，请大模型看着后果做标注。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by the University of Washington, with Boston University, the Allen Institute for AI and others. It's called Action Decision Models for Computer Use.

The question is a practical one. When an agent comes up with several reasonable-looking next steps, which one should it actually execute?

### Problem

First, the setting. A computer-use agent looks at screenshots and clicks, types and scrolls on its own to finish a task in a browser or on a desktop.

The paper's example is filling out an online form. The agent could submit right away, check for a missing prerequisite, or go to a related page. Each looks sensible. But the consequences can be very different: the productive-looking step can lead to a dead end, while a detour to gather information can be what makes the task succeed.

The hard part is that you don't know an action's consequences until you've executed it. And some actions, like buying something, are hard to undo.

### Prior work

There are a few existing approaches. The first is process reward models, or PRMs, which score each step using progress checklists, learned action values, or reasoned comparisons. What they share is that they have to infer consequences without seeing them.

The second is to actually look ahead: execute every candidate and watch what happens. That's the most direct evidence, but doing it for every candidate at every step is expensive.

And value-based methods like Q-learning try to estimate the absolute return of each action, a single score per action.

### Key idea

This paper's move is to pay for lookahead during training, and skip it at deployment.

Concretely, a teacher gets to see a few steps of what happens after each candidate action. The authors call this privileged lookahead. Then a student learns to reproduce the teacher's choice, while seeing only the current screen and history.

The student doesn't learn how much each action is worth. It learns which of the candidates on the table it prefers, a relative preference. That student is the Action Decision Model, or ADM.

Those preferences get used in two ways. One is test-time scaling: sample several candidates and let the ADM pick which one to run. The other is to feed the preferences back into training the agent itself.

### Method

Start with the data. The agent under study is a 4B web model called OpenWebRL-SFT-4B, built on Qwen3-VL. At each state in the training tasks, it samples eighty candidate actions, grouped into sets of five.

Every candidate is actually executed in the browser, and the agent continues for three more steps. Counting the action itself, that's a lookahead horizon of four.

The five candidates and their follow-up screenshots go to a teacher, GPT-5.5 or GPT-6 Luna, which picks the best one. The teacher never sees whether the task finally succeeded, only those few steps.

The result is about twenty thousand five-way choices, from roughly twenty-three hundred states across eight hundred and ninety-six training tasks, all separate from the evaluation benchmarks.

Training the student is a classification problem: predict which of the five the teacher picked, with a cross-entropy loss. If two candidates are really the same click, they split the label, half each.

The authors call this amortizing lookahead. The expensive trial runs happen once, when the labels are made. At deployment, the student chooses straight from the current context.

The student comes in two forms. The default, ADM-4B, is a separate 4B decoder fine-tuned with LoRA. It reads the task, the history and the five candidates, and outputs the index of its pick.

The lighter one, ADM-4M, is a scoring head with just four million parameters. It reuses the agent's own internal features, so there's no second large model.

There are also two ways to improve the agent itself. Offline, the action the ADM picked and one it rejected form a preference pair, trained with DPO or its variant RPO. For pairs from successful episodes, RPO also directly raises the probability of the chosen action.

Online, during reinforcement learning, an action reward is added on top of the task-outcome reward. If the action the agent executed matches the ADM's pick, it gets a bonus; if not, a penalty.

This is meant to rescue groups where everything failed. When every attempt in a group fails, outcome rewards can't tell them apart, but action preferences still can. The weight is set to zero point five so the task outcome stays dominant.

### Results

Evaluation uses three live web benchmarks, WebVoyager, Online-Mind2Web and DeepShop, one thousand and forty-five tasks in total. At each step, the agent samples five candidates and the ADM picks one.

The headline numbers are in Table 1. With local browsers, averaged over three runs, the 4B agent's mean success is thirty-nine point nine percent. Add ADM-4B and it's forty-five point seven, a gain of five point eight points.

With Browser-Use stealth browsers, in a single run, mean success rises from fifty-two point two to fifty-nine point four, up seven point two points, including nine point nine points on WebVoyager.

On a stronger 8B agent trained with reinforcement learning, the ADM still adds four point one points, reaching sixty-eight point six.

An important control is majority voting, picking whichever of the five candidates shows up most. With local browsers that adds only zero point six points. The ADM is five point two points higher, so it's doing more than picking the most common answer.

On efficiency, the small ADM-4M head matches ADM-4B at forty-five point seven percent mean success, while total compute per task falls from one point four two to zero point eight five petaFLOPs, about forty percent less. Average decision latency for the ADM drops from four hundred seventy-four milliseconds to fifteen.

Does the lookahead itself matter? In Appendix Table A6, with architecture and features held fixed, a 23M head trained on GPT-5.5 lookahead labels reaches forty-four point five percent, versus forty-one point three with labels from the current screen only. The cost is that labels get pricier, from twenty-nine dollars per thousand to one hundred fifty dollars and fifty cents. But in another appendix comparison, the 4B decoder reaches forty-six point seven percent with either kind of label. The authors read this as lookahead labels being especially useful for small heads.

Figure 4 has an example. The task is finding recent machine learning papers on arXiv. One candidate clicks search, another goes back. Looking only at the current screen, or only one step ahead, the teacher gets it wrong, with zero percent success. With four steps, it gets it right. You can see why in the figure: going back lands on the same listing, then back again, in a loop.

There's also a counterintuitive result: smaller heads aren't worse. Across 4M, 23M and 1.8B heads, the 4M one had the highest success, and the biggest gain from lookahead, five point seven points. The authors conclude that more capacity doesn't substitute for better supervision.

Beyond the web, on the desktop benchmark OSWorld-Verified, a Qwen3.5-9B SFT model goes from fifty-five point seven to sixty point one percent with the ADM. In the simulated household environment ALFWorld, a Qwen3.5-4B base model gains twenty-four point six points. But each environment gets its own separately trained ADM, so this isn't zero-shot transfer.

Now training the agent itself, in Table 2. After offline preference training, DPO reaches forty-two point one percent mean success and RPO forty-five point one, up from thirty-nine point four. That's five point seven points for RPO.

For comparison, simply continuing SFT on successful trajectories from the much larger Qwen3-VL-235B model leaves the mean at thirty-nine point four. No change.

Online reinforcement learning was evaluated on Online-Mind2Web over three runs. With the ADM reward, success is six to eight points higher than with outcome-only training. Repeated actions also drop, though the authors note this doesn't show that less repetition causes the higher success.

### Comparison

In the same Table 1, with the same 4B agent and local browsers, the authors tried four existing scoring methods: Best-of-Q, PRO-CUA, WebDreamer and WebArbiter. None of them improved mean success over the agent alone. The best, WebDreamer, broke even; WebArbiter lost five point eight points. ADM-4B gained five point eight. In the same table, the API decision model Jev 1.13.0, in a single run, reaches forty-five point nine percent, on par with ADM-4B.

The appendix has a more matched comparison. Same GPT-4o agent, same screen resolution, and ADM-4B beats WebArbiter by eleven point three points on Online-Mind2Web. The authors note this can't separate the benefit of screenshot input from the benefit of comparing all five candidates jointly.

But keep the gap to the strongest system in view. In the same table, using GPT-6.1 Sol to make the choice reaches forty-nine point nine percent, four point two points above ADM-4B's forty-five point seven. On OSWorld, the ADM-assisted sixty point one is also below the sixty-seven point three you get with GPT-6.1 Sol choosing.

My read is that the valuable part here isn't any single score. It's a practical structure: take judgments a large model makes while looking ahead, and distill them into a small head that decides in fifteen milliseconds. And the same preferences serve both for picking actions and for training the agent.

My read is also that the weak spots are real. The stealth-browser and API results are single runs, and the online RL is limited by compute. How stable these gains are still needs more replication.

### Limitations

The authors list four limitations.

First, end-to-end efficiency. Small heads cut the cost of deciding, but generating candidates and interacting with the browser still take time.

Second, the scale of agent improvement. Compute limited the offline data and the number of RL iterations, so it's unclear how this scales.

Third, action sets and supervision. The ADMs mostly use five candidates and horizons up to six steps. Larger sets, longer lookahead, and the effect of training data size and mix haven't been ablated.

Fourth, environment coverage. Each environment trains its own ADM, with no single general checkpoint yet, and evaluation is mostly digital. Physical environments haven't been tested.

### Future work

Looking ahead, the authors say they're extending ADMs into standalone agents that generate actions directly, and a unified ADM across environments is left for future work.

The paper's first page links a code repository, a Hugging Face model collection and a project page.

My read is that this is easy for agent teams to adopt. You don't touch the main model; you sample a few candidates and train a small selector. The upfront cost is paying a large model to label with lookahead.

That's today's Daily Frontier Papers. The paper is linked in the description.

