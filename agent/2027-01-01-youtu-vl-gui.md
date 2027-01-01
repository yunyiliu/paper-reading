# Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use

**不用命令行小模型操作电脑**

- 论文 Paper: [arXiv 2612.48633](https://arxiv.org/abs/2612.48633)
- 单位 Affiliation: 腾讯优图实验室
- 方向 Direction: Agent
- 讲解日期 Covered: 2027-01-01
- 视频 Videos: [YouTube 中文](https://youtu.be/649ymgPsxsk) · [YouTube English](https://youtu.be/jbgkvW47NzU) · [B站](https://www.bilibili.com/video/BV1HZ2YzvEDu)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇腾讯优图实验室的论文，名字叫 Youtu-VL-GUI，一个只靠看屏幕、动鼠标、敲键盘来操作电脑的 Agent。

它想回答的问题是，不给命令行，也不给软件接口，一个比较小的模型，到底能把电脑用到什么程度。

### 问题

先说背景。让 AI 操作电脑，现在有两条路。一条走命令行，靠脚本和命令干活。另一条走 GUI，也就是图形界面，像人一样看截图，然后点击、打字、拖拽。

命令行这条路更成熟，对错也容易检查。但有些软件根本没有命令行，也没有 API。走界面的好处是，人能用的软件，它原则上都能碰，而且用户可以在旁边看着。

难也难在这里。屏幕又密又杂，任务又长，点错一下可能就很难挽回，能验证对错的训练数据也少。

看这张图。在 OSWorld 2.1 这个长任务测试上，有五个对比模型，报告出来的混合模式分数，也就是界面之外还能用命令行这类工具，比只用界面高出 7.1 到 37.1 分。也就是说，只看公开的高分，很难知道模型真正用界面的能力。

### 以前的方法

以前在纯界面条件下，分数高的开源模型，主要是几千亿到几万亿参数的大家伙。小模型要做好长流程任务，一直比较难。

训练方法上，第一步通常是监督微调，也就是照着示范学。作者说，以前的做法是对示范里的每一步一视同仁，那示范里走的弯路、点错的地方，也会一起学进去。

第二步是强化学习，让模型自己试，再按结果打分。问题是，一个任务可能有上百步，最后只给一个总分，模型不知道到底是哪一步做对了，哪一步做错了。

### 核心想法

这篇论文的思路，可以概括成三句话。任务的结果要能用程序检查，示范里只学值得学的那几步，奖励要尽量细，细到每一步。

底座是 Qwen4-35B-A3B，一个混合专家模型，总参数 350 亿，每生成一个 token 只激活 30 亿。收集数据、训练和评测，用的是同一套交互流程。

### 方法

先看数据怎么来，就是这张流程图。先让一个 Agent 去探索软件，弄清楚有哪些功能，再把这些功能变成可以调用的 Python 接口，然后用接口来出题、布置环境、检查结果。

举个例子，在修图软件 GIMP 里改海报标题，要求标题和说明文字都还能编辑。如果把图层压平，看上去可能一模一样，其实没做到。所以检查程序会直接打开保存的文件，看图层还在不在。

检查程序自己也要先过关。它必须拒绝初始状态，接受标准答案，再把标准答案每次改错一处，它都要能拒绝。

然后让模型在沙盒里做题，一台主机同时管着 100 多个沙盒。只有通过检查的过程，才留下来当教材。不方便写程序检查的，就交给视觉语言模型来看。

接下来是监督微调，关键是挑着学。比如要设晚上 10 点的提醒，模型先错设成了上午 10 点，发现以后删掉，再重新设好。

这里的处理是，错的那一步留在上下文里，但不计入训练损失，后面纠正的步骤才计入。这样模型学到的是怎么纠错，而不是怎么犯错。语料里一共 86 万多个回合，真正拿来学的不到一半。

微调完，还有一步模型合并，把微调后的权重和原来的权重按比例加权平均。目的是保住界面操作的本事，同时找回微调中可能变弱的通用能力。

最后是强化学习，在真实运行的桌面上做。先看奖励。任务是把表格的 B2 改成 12，另存一份，原文件不能动。只存了副本、没改数字，得 0.5 分。动了原文件，直接零分。

但总分还是说不清是哪一步的问题。两次尝试都正确改了 B2，一次另存成功，一次覆盖了原文件。如果整段一起扣分，前面那步正确的修改也会跟着受罚。

所以作者用了一棵前缀树。拿同一个任务以前的八次尝试，整理出有哪些子目标，每个子目标有哪些做法，各自成功过几次。一个裁判模型参考这棵树，给每一步打分，而正在训练的模型自己看不到它。

看图里最下面这一行。这次失败的尝试，本来每一步都是负 1 分。修正以后，正确修改的那一步变成正 1 分，覆盖原文件的那一步变成负 3 分。

### 实验和效果

来看结果，先看表 4。在 macOS 上，MacAgentBench 得分 75.0，MacArena 得分 89.6，都是表里开源模型的最高分。

和自己的底座比，提升也清楚。MacAgentBench 从 67.0 到 75.0，MacArena 从 83.3 到 89.6，Windows Agent Arena 从 61.0 到 67.5，三项都提高了 6 分以上。

变化更大的是长任务。在 OSWorld 2.1 上，只用界面，底座是 23.5 分，训练后是 56.1 分。参数总量 3200 亿的 GLM-5.3-Flash，作者测出来是 52.2 分。这个分数是按完成的子目标给部分分的。

但它不是每项都第一。Windows 上，DeepSeek-V4.1-Flash 是 71.9，GLM-5.3-Flash 是 69.3，都比它高。OSWorld-Verified 上它是 83.1，最高的 Qwen-CUA 是 86.2。

办公任务上，OfficeBench 是 68.7，开源里排第一。编辑 Word 文档的 WordEval 是 71.3，排第二，DeepSeek 是 81.3。而操作 CAD 软件的 CADWorld，只有 11.0 分，大家都还很低。

再看奖励拆细有没有用。同一个任务跑八次，如果八次得分都一样，就学不到东西。只看成败，得分能拉开差距的组占 34.6%，给部分分以后，是 87.4%。中位步数超过 200 步的组，从 29.5% 升到 94.0%。

前缀树的效果在表 3。在 138 次能找到关键错误的失败里，看裁判打分最低的那一步，离真正的错误是不是不超过一步。只看当前这次尝试，命中的比例是 26.7%，加上这棵树，是 39.3%。有提升，但也说明多数时候还是找不准。

### 和以前方法的对比

和能用命令行的模型比一比。在 OSWorld 2.1 上，它只用界面的 56.1 分，已经接近底座加上命令行的 56.6 分。给它也加上命令行，是 62.8 分，接近 Qwen3.8-Max 的 64.0 分。

不过，DeepSeek-V4.1-Flash 在混合模式这一栏是 83.3 分，比 62.8 高出一大截。只是它测的是离线子集，报告也没说明用了什么工具，所以不能直接画等号。

和表里最强的闭源模型比，差距也不小。同样只用界面，Claude Sonnet 5.5 是 80.1 分，GPT-6.2 Sol 在离线子集上是 78.0 分，都比 56.1 高出 20 多分。不过同一张表里，Claude Sonnet 5 是 57.0 分，和它差不多。

读这些对比要留个心眼。基线分数有的来自官方，有的来自第三方，有的是作者自己测的，提示词和步数上限也可能不同。MacArena 一共只有 48 道题，领先第二名的 2.1 分，其实就是一道题。

我的判断是，这篇最有说服力的，是和自己底座的对比，同样的大小，长任务的分数翻了一倍还多。至于谁排第一，差距小的那几项，不用太当真。

### 局限

先说作者自己承认的。长任务经常做了一大半，却收不了尾。108 个任务里，有 65 个拿到至少一半的分，完全做完的只有 20 个。

另外，它看的是一张一张的截图，反应快慢取决于每一步的推理速度。旧截图会被折叠掉，想回头看细节就受限制。在线强化学习，也只能用在结果能用程序检查的任务上。

还有一点是论文里缺的。它没有给出逐个去掉组件以后，最终分数怎么变的消融实验，模型合并的比例也没写。前缀树的好处，只在离线评测里验证过，所以很难说清，提升主要来自哪一块。

成本也要看。OSWorld 2.1 上，一个任务的中位数是 148.5 步，平均每个任务累计输入大约 2000 万 token，这里面包含每一步重复带上的历史。

### 未来方向

往后看，作者想做的是连续的视频和语音输入，让用户能随时打断它，朝着实时协作的方向走。

代码和模型，论文说会公开。

我的判断是，对做 Agent 的人来说，最值得借鉴的不是这个模型，而是两个做法，题目投入使用之前先把检查程序验证好，训练时把犯错的步骤留在上下文里，但不去学它。这两点，换个场景也有机会用上。

我的判断是，接下来要看两件事。一是权重公开以后，别人能不能复现这些分数。二是完整做完的比例能不能上去，因为对用户来说，做完一半的任务，往往等于没做。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Tencent Youtu Lab. It's called Youtu-VL-GUI, and it's an agent that runs a computer using only screenshots, a mouse and a keyboard.

The question behind it: take away the command line, take away the software APIs, and how well can a fairly small model actually use a computer?

### Problem

There are two ways to let AI operate a computer. One goes through the command line, with shells and scripts. The other goes through the graphical interface, the GUI. The agent looks at the screen, then clicks, types and drags like a person would.

The command line is the more mature route, and it's easier to check whether something worked. But some software has no command line and no API. An agent that uses the screen can, in principle, work with anything a person can, and you can watch it while it does.

It's also harder. Screens are cluttered, tasks are long, one misclick can be tough to undo, and training data you can verify is scarce.

Look at this figure. On OSWorld 2.1, a benchmark of long workflows, five of the comparison models have reported hybrid scores, where tools like a shell are allowed on top of the screen. Those run seven point one to thirty-seven point one points above their screen-only scores. So a high published score doesn't tell you how well a model really uses the screen.

### Prior work

Until now, the top open-source scores with the screen alone came mainly from models with hundreds of billions to trillions of parameters. Getting a compact model through long workflows has been difficult.

Training usually starts with supervised fine-tuning, which means learning from demonstrations. The authors say earlier recipes treat every step of a demonstration the same way. So the detours and misclicks get learned too.

Then comes reinforcement learning, where the model tries tasks and gets scored on the outcome. But a task can run for over a hundred steps. With one score at the end, the model can't tell which step helped and which one broke things.

### Key idea

The paper's approach comes down to three ideas. Build tasks whose outcome a program can check. Learn only from the steps worth copying. And make the reward fine-grained, right down to the individual step.

The base is Qwen4-35B-A3B, a mixture-of-experts model with thirty-five billion parameters, of which three billion are active per output token. Data collection, training and evaluation all run through the same interaction loop.

### Method

Start with the data, in this pipeline. An agent explores an application to find out what it can do. Those features become Python functions, and the functions are used to write tasks, set up the starting state, and check the result.

Here's an example. In the image editor GIMP, change a poster's title, and keep the title and caption editable. If you flatten the layers, it can look identical, but you've failed. So the checker opens the saved file and looks for the separate layers.

The checker has to pass a test of its own. It must reject the starting state, accept a reference solution, and then reject every version of that solution with one thing changed.

Next, a model attempts the tasks in sandboxes, with one host coordinating more than a hundred at once. Only attempts that pass the check become training data. When a result is hard to check in code, a vision-language model reviews it instead.

Then comes supervised fine-tuning, and the key is being selective. Say the task is to set a reminder for ten p.m. The model sets it for ten a.m. by mistake, notices, deletes it, and sets it again correctly.

The wrong step stays in the context, but it's left out of the training loss. The correction counts. So the model learns how to recover from a mistake, not how to make one. Of more than eight hundred and sixty thousand turns in the corpus, fewer than half are actually trained on.

After fine-tuning, they merge models, taking a weighted average of the fine-tuned weights and the original ones. The aim is to keep the new screen skills while recovering general abilities that may have weakened.

Last is reinforcement learning on live desktops. First, the reward. The task: set cell B2 to twelve, save a copy, and leave the original alone. Save a copy without the edit, and you get half a point. Touch the original, and you get zero.

A total score still doesn't say which step went wrong. Picture two attempts that both edit B2 correctly. One saves a copy, the other overwrites the original. If you penalize the whole second attempt, the correct edit gets punished along with the mistake.

So the authors build a prefix tree. They take eight earlier attempts at the same task and map out the subgoals, the different ways to reach each one, and how often each way worked. A judge model uses that tree to score every step. The model being trained never sees it.

Look at the bottom row of the figure. In this failed attempt, every step would normally get minus one. After the correction, the good edit gets plus one, and the overwrite gets minus three.

### Results

On to results, starting with Table 4. On macOS, it scores seventy-five point zero on MacAgentBench and eighty-nine point six on MacArena. Both are the highest among the open-source models in the table.

It also clearly improves on its own base model. MacAgentBench goes from sixty-seven to seventy-five, MacArena from eighty-three point three to eighty-nine point six, and Windows Agent Arena from sixty-one to sixty-seven point five. That's more than six points on each.

The bigger change is on long tasks. On OSWorld 2.1, screen only, the base model gets twenty-three point five, and the trained one gets fifty-six point one. GLM-5.3-Flash, with three hundred and twenty billion parameters, gets fifty-two point two in the authors' own test. Keep in mind this score gives partial credit for subgoals.

It doesn't win everywhere. On Windows, DeepSeek-V4.1-Flash scores seventy-one point nine and GLM-5.3-Flash sixty-nine point three, both higher. On OSWorld-Verified it gets eighty-three point one, and the best, Qwen-CUA, gets eighty-six point two.

On office work, it scores sixty-eight point seven on OfficeBench, first among open-source models. On WordEval, which tests editing Word documents, it's second with seventy-one point three, behind DeepSeek at eighty-one point three. And on CADWorld, which tests design software, it gets just eleven. Everyone is still low there.

Did finer rewards help? Each task is attempted eight times, and if all eight score the same, there's nothing to learn. With pass or fail, thirty-four point six percent of groups showed a difference. With partial credit, it's eighty-seven point four. For groups with a median length above two hundred turns, it goes from twenty-nine point five percent to ninety-four.

The prefix tree is tested in Table 3. It covers one hundred and thirty-eight failures with an identifiable key mistake, and asks whether the judge's lowest-scored step lands within one step of that mistake. A judge that sees only the current attempt manages it twenty-six point seven percent of the time. With the tree, that's thirty-nine point three. It's better, but it still misses more often than not.

### Comparison

How does it compare with models that can use a shell? On OSWorld 2.1, its screen-only fifty-six point one is close to what its base model gets with a shell, fifty-six point six. Give it a shell too, and it reaches sixty-two point eight, near Qwen3.8-Max at sixty-four.

Still, DeepSeek-V4.1-Flash is listed at eighty-three point three in the hybrid column, far above sixty-two point eight. But that score is on an offline subset, and the report doesn't say which tools were used, so it isn't a like-for-like comparison.

The gap to the strongest closed models in the table is large too. With the screen only, Claude Sonnet 5.5 is at eighty point one, and GPT-6.2 Sol is at seventy-eight on the offline subset. Both are more than twenty points above fifty-six point one. In the same table, though, Claude Sonnet 5 is at fifty-seven, about level with it.

Read these comparisons with some care. Some baseline scores come from developers, some from third parties, and some from the authors' own runs, and prompts and step limits can differ. MacArena has only forty-eight tasks, so the two point one point lead over second place is a single task.

My read is that the most convincing result is the comparison with its own base model. At the same size, the long-task score more than doubled. As for who ranks first, I wouldn't put much weight on the close ones.

### Limitations

Start with what the authors admit. On long tasks, the agent often gets through much of the work and then doesn't finish. Of one hundred and eight workflows, sixty-five earned at least half credit, and only twenty were fully completed.

It also works from one screenshot at a time, so its responsiveness depends on how fast the model runs at each step. Older screenshots get folded away, which limits how much detail it can go back to. And the online reinforcement learning only works on tasks a program can check.

Then there's something the paper leaves out. It has no ablation showing how the final scores change as each component is removed, and it doesn't give the merging ratio. The prefix tree's benefit is only shown in an offline test. So it's hard to say where most of the gain comes from.

Cost matters too. On OSWorld 2.1, the median task takes one hundred and forty-eight point five turns. Average input adds up to about twenty million tokens per task, counting the history that gets sent again at every step.

### Future work

Looking ahead, the authors want continuous video and voice input, and a user who can interrupt at any time, as a step toward real-time collaboration.

The paper says the code and models will be released.

My read is that for people building agents, the most useful part isn't the model. It's two habits. Validate your checker before you use the task, and keep mistakes in the context without training on them. Both could carry over to other settings.

My read is that there are two things to watch. One is whether others can reproduce these scores once the weights are out. The other is whether the full completion rate goes up, because for a user, a half-finished task is often as good as nothing.

That's today's Daily Frontier Papers. The paper is linked in the description.

