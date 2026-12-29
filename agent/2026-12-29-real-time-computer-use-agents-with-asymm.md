# Real-Time Computer Use Agents with Asymmetric Self-Play

**小模型动手大模型盯着**

- 论文 Paper: [arXiv 2612.41976](https://arxiv.org/abs/2612.41976)
- 单位 Affiliation: 麻省理工学院
- 方向 Direction: Agent
- 讲解日期 Covered: 2026-12-29
- 视频 Videos: [YouTube 中文](https://youtu.be/u5Kaw5dnqMk) · [YouTube English](https://youtu.be/hlULy91i564) · [B站](https://www.bilibili.com/video/BV1sK2KzxEjf)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇麻省理工学院的论文，提出了一个能实时操作电脑的 Agent，名字叫 SpeedCUA。

它的做法是，让一个 4B 的小模型动手，让一个 27B 的大模型在旁边盯着，两个模型同时跑，再用强化学习把它们练成搭档。

### 问题

先说背景。操作电脑的 Agent，英文简称 CUA，就是看着屏幕截图，自己点鼠标、敲键盘、写代码，替你把事情做完。

这类 Agent 越来越能干，但有个毛病，慢。它在思考的时候，屏幕上的世界可不会等它。

论文开头举了三个例子。抢票，要在别人之前订到最后一个座位。玩游戏，要在跑到平台边缘之前起跳。实时协助，用户指着一个接口问是不是这个，你得在他手还没放下的时候回答。

### 以前的方法

最直接的办法是换小模型。小模型反应快，但规划和纠错能力弱。论文引用的数据是，OpenCUA 的 7B 版本，在电脑操作基准 OSWorld-Verified 上成功率是 26.6%，32B 版本是 34.8%。

第二个办法是大小模型搭配。但作者说，现有的框架主要靠提示词和角色分工来协调，并没有训练两个模型去适应对方。

而且小模型往往每走一步，都要停下来等大模型，速度优势就没了。

也有一些工作，让快模型先动、慢模型在后台想，比如机器人和实时游戏里的双系统。作者说，这些工作里，还没有哪个在桌面操作上，用强化学习同时训练两个模型。

### 核心想法

SpeedCUA 的核心想法有两个。第一，监督不能挡路。大模型在后台想，小模型继续干，建议什么时候到，就什么时候用。

第二，配合是要练的。大模型要学会，针对这个小模型的水平给建议。小模型也要学会，怎么用好这些建议。

### 方法

来看这张结构图。4B 的执行者直接操作桌面，可以点击、打字，也可以运行 Python 或者 Bash 代码。27B 的监督者负责规划、纠错、验收，难的地方亲自接手。

监督者有四种介入方式。前两种不挡路。任务一开始，它给一份计划。执行过程中，它在后台不断查看进度，没问题就放行，有问题就给出纠正建议。

后两种会让小模型停下来。一种是验收，有人说任务完成了，大模型要逐条核对，不合格就打回去。另一种是接管，大模型直接上手操作。

接管也有规则。附录里写，如果监督者连续六次都判断需要纠正，系统就触发接管，大模型最多操作八步，然后把控制权还给小模型。

再看训练。第一步是监督微调，也就是先让两个模型照着示范数据，学会各自的角色。这些示范，包括让一个微调过的 27B 模型同时扮演两个角色，跑出来的成功轨迹。

第二步是协作式自我对弈，是一种强化学习。每一轮，先冻住小模型，只更新大模型。然后冻住更新后的大模型，再更新小模型。论文一共跑了两轮，每个阶段更新 50 次。

奖励怎么算，看这个式子。先用程序检查最后的环境状态，给任务打分，部分完成也有部分分。然后再乘上一个步数奖励，用的步数越少，加成越多。

两个模型共用这一个奖励。如果任务得分是零，步数再少也没有加成。所以什么都没做成就收工，是拿不到分的。

### 实验和效果

实验设置。小模型从 Qwen3.5-4B 开始训练，大模型从 Qwen3.8-27B 开始训练。桌面任务用的是 OSWorld-Verified 的 50 个任务，和更长、更难的 OSWorld 2.0 的 52 个任务，既看得分，也看用时。

先看表 2。在 OSWorld-Verified 上，SpeedCUA 得分 65.6%，平均每个任务 146.2 秒。如果让训练后的 27B 模型单独干，得分是 62.6%，用时 313 秒。也就是说，速度是它的 2.14 倍，分数还高 3 个百分点。

有意思的是，4B 模型单独干，得分只有 37.1%，用时反而比 SpeedCUA 更长，要 223.7 秒。每一步快，不等于整个任务快。

到了更难的 OSWorld 2.0，情况变成了取舍。SpeedCUA 得分 26.5%，27B 单独干是 28.6%，低了 2.1 个百分点，但速度是它的 1.67 倍。

论文还测了 Windows 系统上的任务。SpeedCUA 得分 63.8%，和 27B 单独干的 63.9% 几乎一样，用时少了 14.5%。

为什么会快，看这个案例。同一个排班任务，两边都拿了满分，SpeedCUA 用了 339.8 秒，27B 单独干用了 1069.7 秒。小模型先走完前 19 步，大模型接手，5 步收尾。而 27B 自己做，要 53 步。

再看实时任务。Realtime-Bench 这个基准，模型思考的时候，环境照样往前走。SpeedCUA 没有专门训练过这类任务，20 个任务的总成功率是 35%，网页任务 41.7%，游戏 25%。

这张图是其中一个游戏，每条命只有 13 秒倒计时。同样的 14 秒里，SpeedCUA 发出了 7 次前进指令，GPT-5.6 Luna 只发出了一条指令，最后超时。

### 和以前方法的对比

和同类的专用模型比。在 OSWorld-Verified 上，最强的对手是 EvoCUA-32B，得分 61.6%，SpeedCUA 高 4 个百分点，但用时只少了 3.1%。

在 OSWorld 2.0 上，差距就大了。几个专用模型的得分都不超过 4%，SpeedCUA 是 26.5%。

和前沿通用模型比，在 OSWorld-Verified 上，它输在分数，赢在速度。Claude Sonnet 5 得分 85.6%，Kimi K3 是 79.6%，GPT-5.6 Luna 是 77.6%，都明显更高。SpeedCUA 的速度是它们的 1.78 到 4.76 倍。

实时任务要特别说清楚。论文正文说，SpeedCUA 做成了一些任务，是参加对比的模型都做不了的。但它自己的表 4 里，OpenAI 的 Skydive，一个专门为实时操作设计的系统，总成功率是 90%，远高于 SpeedCUA 的 35%。

再看附录里每个任务的明细，SpeedCUA 做成的 7 个任务，Skydive 也全都做成了。所以更准确的说法是，它超过了表里除 Skydive 以外的模型。

消融实验在表 5。只做监督微调，不做强化学习，OSWorld 2.0 的得分是 15.5%，完整训练是 26.5%。只训练其中一个模型，得分也都低于两个轮流训练。

去掉步数奖励，得分几乎不变，但两个基准上的用时，分别增加了 13.1% 和 15%。说明这个奖励，主要买到的是速度。

我的判断是，这篇最有说服力的证据，不是实时榜单，而是同一套模型，合作和单干的对比。大模型不用每一步都出手，时间就省下来了。

### 局限

论文没有专门写局限。下面几条，是从它自己的设置和表格里看出来的。

第一，评测规模小。两个 OSWorld 基准，各只测了 50 个左右的任务，实时基准只测了 20 个。这几张主要结果表，也没有给出误差范围。

第二，监督有时候会帮倒忙。在实时游戏上，4B 模型单独干，成功率是 37.5%，加上监督者反而是 25%。总成功率更高，靠的是网页任务。

第三，关键设计没有单独验证。正文说，附录里有异步调度的消融实验，但附录里给出的，只有实时任务的对比。所以大模型在后台跑，到底比停下来等快多少，论文没有直接给出数字。

第四，速度不等于省资源。它要同时部署两个模型，论文的配置是，每个运行中的任务用四张英伟达 H20 显卡，单独运行的对照模型也是四张。论文比的是时间，没有比成本。

### 未来方向

论文的结论部分，没有展开讲未来计划，正文里也没有提到会公开代码或者模型。

我的判断是，下一步最该补的，是同样两个模型，后台监督和停下来等的正面对比，还有更大规模的实时测试。

我的判断是，对做 Agent 产品的人来说，这个思路值得借鉴。常规步骤交给小模型，把大模型留给计划、验收和难关，而且要让它们一起训练，而不是只靠提示词拼在一起。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from MIT, and it's about AI agents that can use a computer in real time. The system is called SpeedCUA.

The setup: a small 4B model does the clicking, a 27B model watches over its shoulder, both run at the same time, and reinforcement learning teaches them to work as a team.

### Problem

Some background. A computer-use agent, or CUA, looks at screenshots, then moves the mouse, types, and runs code to get a task done for you.

These agents keep getting more capable, but they're slow. And while the agent is thinking, the world on the screen doesn't wait.

The paper opens with three examples. Booking the last seat before someone else takes it. Jumping before your game character runs off the platform. And answering "this one?" while the user is still pointing at the connector.

### Prior work

The obvious fix is a smaller model. It's faster, but weaker at planning and recovering from mistakes. The paper cites OpenCUA on a desktop benchmark called OSWorld-Verified: the 7B version succeeds twenty-six point six percent of the time, the 32B version thirty-four point eight.

The second fix is to pair a small model with a big one. But the authors say existing frameworks mostly coordinate the two through prompts and assigned roles, without training them to adapt to each other.

And the small model typically stops to wait for the big one at every step, which throws away its speed.

Some earlier systems do let a fast model act while a slow one thinks, in robotics and in real-time games. According to the authors, none of those trains both models with reinforcement learning for desktop computer use.

### Key idea

SpeedCUA rests on two ideas. First, supervision shouldn't block the work. The big model thinks in the background, the small one keeps going, and advice gets used whenever it arrives.

Second, teamwork has to be trained. The big model learns to give advice that suits this particular small model. The small model learns to make good use of it.

### Method

Here's the architecture. The 4B executor controls the desktop directly: it clicks, types, and can run Python or Bash. The 27B supervisor plans, corrects, checks the finished work, and takes over the hard parts.

The supervisor can step in four ways, and two of them don't block. At the start, it sends a plan. During the task, it keeps checking progress in the background, and either says carry on or sends a correction.

The other two do pause the small model. One is review: when the task is claimed to be done, the big model checks each requirement and can send it back. The other is takeover, where the big model operates the computer itself.

Takeover has rules. The appendix says that after six interventions in a row, the system hands control to the big model for up to eight steps, and then hands it back.

Now the training. Step one is supervised fine-tuning, where both models learn their roles from demonstrations. Those include successful runs in which one fine-tuned 27B model played both parts.

Step two is what they call collaborative self-play, a form of reinforcement learning. In each round, the small model is frozen while the big one is updated. Then the updated big model is frozen while the small one is updated. They run two rounds, with fifty updates per phase.

The reward is this formula. A program checks the final state of the environment and scores the task, with partial credit. That score is then multiplied by a step bonus: the fewer steps used, the bigger the bonus.

Both models share that one reward. If the task score is zero, the bonus is zero too, however quick the run was. So quitting with nothing done earns nothing.

### Results

The setup. The small model starts from Qwen3.5-4B and the big one from Qwen3.8-27B. Desktop tests use fifty tasks from OSWorld-Verified and fifty-two from the longer, harder OSWorld 2.0, and they measure both score and time.

Start with Table 2. On OSWorld-Verified, SpeedCUA scores sixty-five point six percent, at about one hundred forty-six seconds per task. The trained 27B model working alone scores sixty-two point six, in three hundred thirteen seconds. That's a two point one four times speedup, with a score three points higher.

Here's a curious detail. The 4B model on its own scores just thirty-seven point one percent, and it actually takes longer than SpeedCUA, about two hundred twenty-four seconds. Fast steps don't guarantee a fast task.

On the harder OSWorld 2.0, it becomes a trade-off. SpeedCUA scores twenty-six point five percent against twenty-eight point six for the 27B alone. That's two point one points lower, but at one point six seven times the speed.

The paper also tests Windows tasks. SpeedCUA gets sixty-three point eight percent, practically tied with sixty-three point nine for the 27B alone, in fourteen point five percent less time.

This case shows where the speed comes from. On one scheduling task, both get a perfect score. SpeedCUA needs about three hundred forty seconds, and the 27B alone about one thousand seventy. The small model does the first nineteen actions, then the big one takes over and finishes in five. Working alone, the 27B needs fifty-three.

Now real-time tasks. In Realtime-Bench, the environment keeps moving while the model thinks. With no training on tasks like these, SpeedCUA succeeds on thirty-five percent of the twenty tasks: forty-one point seven percent on web tasks, and twenty-five percent on games.

This figure shows one of those games, where each life has a thirteen-second countdown. In the same fourteen seconds, SpeedCUA sends seven forward commands. GPT-5.6 Luna sends one command, and eventually times out.

### Comparison

Against other specialized models, the strongest rival on OSWorld-Verified is EvoCUA-32B, at sixty-one point six percent. SpeedCUA is four points higher, but only three point one percent faster.

On OSWorld 2.0, the gap is much wider. None of the specialized models scores above four percent. SpeedCUA gets twenty-six point five.

Against frontier general models on OSWorld-Verified, it loses on score and wins on speed. Claude Sonnet 5 scores eighty-five point six percent, Kimi K3 seventy-nine point six, and GPT-5.6 Luna seventy-seven point six, all clearly higher. SpeedCUA runs at between one point seven eight and four point seven six times the speed of those three.

The real-time claim needs care. The text says SpeedCUA completes tasks that none of the evaluated baselines can solve. But in the paper's own Table 4, OpenAI's Skydive, a system built for real-time use, succeeds ninety percent of the time, far above SpeedCUA's thirty-five.

And in the per-task breakdown in the appendix, Skydive also solves all seven of the tasks SpeedCUA solves. So the accurate version is that it beats every model in that table except Skydive.

The ablations are in Table 5. With supervised fine-tuning alone and no reinforcement learning, the OSWorld 2.0 score is fifteen point five percent, against twenty-six point five with the full training. Training only one of the two models also scores lower than alternating between them.

Remove the step bonus and scores barely move, but time goes up by thirteen point one percent on one benchmark and fifteen percent on the other. So what the bonus mainly buys is speed.

My read is that the most convincing evidence here isn't the real-time leaderboard. It's the comparison between the same models working together and working alone. When the big model doesn't have to make every move, you save time.

### Limitations

The paper has no limitations section. These points come from its own setup and tables.

First, the tests are small. The two OSWorld benchmarks are tested on only about fifty tasks each, and the real-time one on twenty. The main results tables don't report error bars either.

Second, supervision can hurt. On real-time games, the 4B model alone succeeds thirty-seven point five percent of the time, and adding the supervisor brings that down to twenty-five. The overall gain comes from the web tasks.

Third, a key design choice isn't tested in isolation. The text points to an appendix ablation on asynchronous scheduling, but the appendix only gives the real-time comparisons. So there's no direct number for how much time background supervision saves over stopping to wait.

Fourth, fast doesn't mean cheap. You have to serve two models at once, and the paper's setup uses four NVIDIA H20 GPUs for each active task, the same number it gives the single-model controls. It compares time, not cost.

### Future work

The conclusion doesn't lay out future plans, and the paper doesn't mention releasing code or models.

My read is that the most useful next experiment is a head-to-head with the same two models, background supervision versus stopping to wait, plus a much larger real-time test.

My read is that the recipe is worth borrowing if you build agents. Give routine steps to a small model, save the big one for planning, checking and the hard parts, and train them together instead of just wiring them up with prompts.

That's today's Daily Frontier Papers. The paper is linked in the description.

