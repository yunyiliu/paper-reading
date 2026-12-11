# Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents

**大模型怎么接机器人的手**

- 论文 Paper: [arXiv 2611.34778](https://arxiv.org/abs/2611.34778)
- 单位 Affiliation: Google 等
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-05
- 视频 Videos: [YouTube 中文](https://youtu.be/Lz_FqgPbcN4) · [YouTube English](https://youtu.be/ZbCuL2Oz1VE) · [B站](https://www.bilibili.com/video/BV11FkezbErY)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Google 牵头、和多所美国大学合作的论文，题目叫 Toward Agentic Robotics，讲的是机器人 Agent 的 harness 设计。

它没有提出新模型，而是用几十万次机器人实验，回答一个很实际的问题，怎么把大模型的脑子，和机器人的手接到一起。

### 问题

先说背景。视觉语言模型，也就是 VLM，看得懂场景，也会写代码，可以当机器人的 Agent。但论文指出，让它直接预测机械爪的三维位姿，就算多给推理时间也做不好。

另一类模型正好反过来，就是 VLA，视觉语言动作模型，还有世界动作模型 WAM。它们在训练过的任务上动作又快又顺，但场景一变，或者需要长时间记忆和推理，就容易失败。

论文举的例子是，π0.5 在标准 LIBERO 基准上成功率超过 95%，换成挪动了物体位置的 LIBERO-PRO，就掉到大约四分之一。

所以自然的想法是，VLM 负责推理，VLA 负责动作。连接两者的那一层，论文叫 policy harness，可以理解成接线规则，规定 VLM 看到什么，是直接下指令还是写控制代码，什么时候被调用。

问题在于，接法有成千上万种，同样的模型，换一种接法，成功率能差几十个点。测一种设计就要跑几千次实验，所以以前的工作，往往只挑一种就用下去了。

### 以前的方法

以前大概两条路线。一条是让大模型直接写机器人代码，比如 Code as Policies，还有 VoxPoser 和 ReKep 这类方法。

另一条是分层系统，上层 VLM 拆子目标、管记忆、处理失败，下层交给 VLA 执行。

作者指出，以前的对比研究，通常只在一种模式或一个基准上做。

### 核心想法

这篇的核心是一个判断，好的 harness 没有固定模板，要同时看 VLM 写代码的能力，和 VLA 本身的能力，来决定怎么接。

看这张图，harness 有五个部分。上下文，是 VLM 能看到的指令、视频和工具输出。工具，包括感知工具、动作函数，还有 VLA 本身，它接收一句语言子目标。

策略代码，由 VLM 在训练任务上写好，测试时复用。测试前的进化，是根据失败报告改代码，训练成功率提高才保留。运行时调用 VLM 分三档，不调用的 Offline，出问题才调用的 Semi-online，每个子目标都调用的 Full-online。

### 方法

规模是这篇最大的特点。八个仿真基准，267 个任务，六个 VLM，十五个 VLA 和 WAM 模型，四千多种设置，超过 47 万次 rollout，也就是机器人完整跑一遍任务。

VLM 主要用了三个，从弱到强是 Gemini 3.8 Flash、Claude Sonnet 5.5 和 Claude Opus 5.5，下面简称 Flash、Sonnet、Opus。

所有模型都不训练也不微调。测试时也不读仿真器里物体的真实位置，物体框和掩码，都来自 Grounding DINO、SAM 2 这些视觉模型。

每种设置至少跑 20 个测试回合，关键对比做了显著性检验。

接下来是七组对照实验，前四组从 VLM 出发。

第一组，VLM 该不该直接控制机械爪。看这张图左边，在考记忆的 RoboMME 上，Flash 直接输出位姿，成功率 13.1%，改成给 VLA 下语言子目标，是 34.0%，再在图上标一个二维目标点，升到 51.9%，超过 VLA 单独跑的 46.5%。

换成 Opus，把推理强度调高，关键位姿还是比带标记的子目标低 23.9 个点。论文的总结是，VLM 懂该做什么，但不懂怎么动。

还有第三种选择，让代码调用检测和深度工具，算出三维目标点。在场景变化下，调用 VLA 对 Flash 和 Sonnet 仍有帮助，而 Opus 用三维工具反而更好。

第二组，VLM 需要哪些上下文。结论是，很多看起来是控制失败，其实是缺信息。比如只给两帧画面，就会漏掉物体被藏到了哪里。

再比如有个任务，机器人的右边在画面里是左边，加一句任务说明就解决了。先跑一遍 Grounding DINO 拿到物体框再写代码，也比直接看原始图像写代码好。

深度也很关键。超过 80% 进化出来的代码，会把二维掩码投影成三维坐标，所以只用动作函数的代码很依赖准确的深度，调用 VLA 的代码对深度误差宽容得多。

第三组，什么时候调用 VLM。每一步都问远程 VLM，机器人就得停下来等。离线运行写好的代码，RoboMME 一个回合 31 到 35 秒，在线方案要 43 到 327 秒。

关键是让代码自己闭环，读实时图像和机械爪状态，失败当场重试，这比固定顺序的开环计划好很多。只有守卫检测到卡住或失败，才叫 VLM。

第四组，固定模板还是自由写 Python。论文比较了行为树、PDDL、ReKep 等五种模板。在没进化过的代码上，模板让较弱的 Flash 平均提高 7.6 个点，却让 Sonnet 下降 5.9 个点，Opus 下降 3.0 个点。强模型自己就会把代码写成紧凑的闭环状态机。

后三组从 VLA 这一侧出发。第五组问，harness 到底在哪些任务上有用。

在 VLA 本来就擅长的任务上，比如标准 LIBERO，进化出来的代码几乎总是直接把活交给 VLA，这类任务里 92.5% 到 100% 的成功回合都调用了 VLA。

而在 VLA 缺的能力上，比如记忆、物体或目标变化、多步推理，harness 提升最大。越弱的 VLA 提升越多，写代码越强的 VLM 通常提升也越多。论文把它比作按能力分派任务的路由器。

第六组，测试前怎么进化代码。哪怕最强的 VLM，第一版代码也会漏掉物理上的边界情况。根据失败反馈来改，第 4 轮拿到大部分收益，第 8 轮基本到顶。

这里有两个细节。第一，每次修改要过回归检查，去掉这道检查，RoboDojo 上的测试成绩会变差。第二，只给动作日志和成功与否，不给仿真器诊断，大部分收益也还在。论文表 1 汇总，成功率从不进化的 50.3%，到 4 轮后 88.9%，8 轮后 91.7%。

第七组，进化完以后，运行时还要不要叫 VLM。每个子目标都叫的 Full-online 确实更好，但每回合要问大约十次，token 用量是失败时一次性接管的 4 到 17 倍。

但出问题时让 VLM 一次性重写代码，破坏的成功回合比救回来的还多。更好的是多轮救援，VLM 一步一步看图、看结果再决定。在长流程的 RoboCasa365 上，这和 Full-online 打平，token 少用 42%。

### 实验和效果

最后，作者把七条结论组合成参考方案 X-Harness，不更新任何模型权重，每个任务用 5 到 40 个训练回合进化出闭环代码。结果在表 2。

用 Opus 写代码、完全离线运行，RoboMME 从 VLA 单独跑的 50.0% 升到 89.7%，LIBERO-PRO 从 58.6% 升到 95.4%，考多步推理的 VLABench 从 25.5% 升到 68.3%，提高 42.8 个点，是表里最大的。

在 VLA 本来就强的标准 LIBERO 上，分数基本持平，Opus 是 96.1%，比 VLA 单独跑低 1.1 个点。

换更强的基础策略，用三个 VLM 组成候选池，再加 Semi-online 救援，RoboCasa365 上 Awomo-0.5I 从官方榜单的 64.4% 升到 77.3%，RoboDojo 上 WALL-OSS-1.0-lite 从 35.0% 升到 62.2%。

泛化方面，每组重新采样 2080 个没见过的测试回合，冻结的代码依然显著好于基础 VLA，比如 LIBERO-PRO 上从 49.6% 到 97.1%。

### 和以前方法的对比

再看和老做法的正面比较。以前常见的是每一步问 VLM 下一个子目标。换成编译好的离线代码，RoboMME 平均成功率从 51.5% 升到 81.2%，VLM 调用从每回合 11.4 次降到零。RoboCasa365 上提升小一些，从 27.7% 到 33.1%。

我的判断是，这篇的价值不在某个分数，而是把 harness 从凭经验的工程活，变成了可以做对照实验的设计问题，而且每条结论都带着适用条件。

我的判断是，也要看到边界。难的基准上绝对分数还不高，RoboDojo 上 π0.5 加 Opus 只有 28.1%，harness 补不了基础策略的全部短板。

### 局限

论文正文没有单独列局限，下面几点来自它自己交代的实验条件。第一，主要证据来自仿真。真机只是附录里的补充验证，一台双臂 YAM 机器人，两个任务，其中物体记忆任务是在录好的测试录像上回放评估的。

第二，代码是按任务进化的，每个任务要 5 到 40 个训练回合，而且要知道每个回合成功与否。

第三，研究本身花费很大，GPU 超过 28000 个 H100 小时，API 费用超过 12 万美元。论文称会在 GitHub 公开评测套件、代码和 47 万多条 rollout 日志。

### 未来方向

作者在结论里，把这些结果称为可复现的基线，和构建通用 Agent 机器人的实验基础。

我的判断是，接下来值得看两件事。一是这些结论在真机上能保住多少。二是 VLM 更会预测三维位姿以后，把动作交给 VLA 这条结论会不会被改写。

我的判断是，对做机器人 Agent 的团队，最实用的一点是，先别急着换更大的模型，把感知、代码结构和调用时机接对，同样的模型就可能多拿几十个点。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by Google, with several US universities, and it's called Toward Agentic Robotics: a large-scale study of harness design for robot-use agents.

There's no new model here. Instead, the authors ran hundreds of thousands of robot trials to answer a very practical question: how should you wire a big model's brain to a robot's hands?

### Problem

Start with the setup. Today's vision-language models, or VLMs, understand scenes and write code, so they can act as robot agents. But the paper finds they're bad at predicting 3D gripper poses directly, even with extra reasoning, which makes precise manipulation hard.

A second family of models has the opposite profile. Vision-language-action models, or VLAs, and world-action models, called WAMs, move fast and smoothly on tasks they were trained on, but they break when the scene shifts or when a task needs long-horizon memory and reasoning.

The paper's example: pi zero point five scores above ninety-five percent on the standard LIBERO benchmark, but once LIBERO-PRO moves the objects around, it drops to about a quarter.

So the obvious move is to combine them: the VLM reasons, the VLA does the fine motor work. The layer that connects the two is what the paper calls the policy harness. Think of it as the wiring rules: what the VLM gets to see, whether it gives orders step by step or writes control code, and when it gets called.

The trouble is that there are thousands of ways to wire it, and with the same models, the choice can swing success by tens of points. Testing even one design costs thousands of rollouts, so earlier work usually picked one design and stuck with it.

### Prior work

Earlier work falls roughly into two camps. One has the model write robot code directly. Code as Policies generates Python on top of perception APIs and motion functions, while VoxPoser and ReKep describe manipulation with 3D value maps or keypoint constraints.

The other camp is hierarchical: a VLM on top breaks tasks into sub-goals, keeps memory and handles failures, and a VLA underneath executes. Some systems fine-tune the whole stack, others leave the VLA's weights alone.

The authors point out that earlier empirical studies stuck to a single regime, or ran their ablations on just one benchmark. This paper puts all of these approaches under one protocol and compares them systematically.

### Key idea

The core of the paper isn't a new method. It's a finding: there's no single best harness. The right wiring depends on both how well the VLM codes and how capable the VLA is.

This figure shows the five parts of a harness. First, context: the instruction, the video and the tool outputs the VLM gets to see. Second, tools: perception tools that detect and segment, motion functions that move the gripper, and the VLA itself, treated as one more tool that takes a sub-goal in plain language.

Third, the policy code: by default, the VLM writes it once on training tasks, and every test episode reuses it. Fourth, evolution before testing: the code gets revised from failure reports on training episodes, and a revision is kept only if training success goes up. Fifth, how often the VLM is called at run time, in three tiers: Offline with no calls at all, Semi-online that calls only when something fails, and Full-online that calls for every sub-goal.

### Method

Scale is what sets this paper apart. Eight simulation benchmarks with two hundred sixty-seven tasks, six VLMs, fifteen VLA and WAM checkpoints, more than four thousand settings, and over four hundred seventy thousand rollouts, a rollout being one full attempt at a task.

Most studies use three VLMs, from weaker to stronger: Gemini 3.8 Flash, Claude Sonnet 5.5 and Claude Opus 5.5, which I'll call Flash, Sonnet and Opus. Some experiments add Gemini 4 Argon and GPT-6 Astra.

No model is trained or fine-tuned at any point. And at test time nothing reads the simulator's true object positions: boxes, masks and tracks all come from vision models such as Grounding DINO and SAM 2.

Every setting runs at least twenty test episodes, key comparisons get significance tests, and code evolution only ever sees training episodes, with test episodes held out.

Then come seven controlled studies, each answering one design question. The first four start from the VLM side.

Study one: should the VLM steer the gripper itself? Look at the left of this figure. On RoboMME, a benchmark that tests memory, Flash predicting raw gripper poses succeeds thirteen point one percent of the time. Key poses plus a motion planner get seventeen point three. Language sub-goals handed to a VLA get thirty-four. And marking a 2D target point on the image lifts that to fifty-one point nine, above the VLA's own forty-six point five.

Switching to the stronger Opus at high reasoning effort doesn't close the gap, and key poses still trail marked sub-goals by twenty-three point nine points. The paper's summary: VLMs understand what to do, not how to move.

There's a third option: the code calls detection and depth tools, computes a 3D target, and hands it to the motion functions. Under LIBERO-PRO's scene shifts, calling the VLA still helps Flash and Sonnet, while Opus does better with 3D tools and motion functions.

Study two: what context does the VLM need? The finding is that many apparent control failures are really missing information. Give the model just two frames, and it misses what happened in between, like where an object was hidden.

In one RoboMME task, the robot's right is on the image's left, and a one-line task note fixes it. And running Grounding DINO to get object boxes before writing code beats coding from raw images, especially for Opus.

Depth quality matters too. Over eighty percent of evolved code projects 2D masks into 3D coordinates, so code that drives motion functions alone needs accurate depth, while code that calls the VLA is far more forgiving of depth errors.

Study three: when to call the VLM. If the robot asks a remote VLM at every step, it sits idle waiting for answers. Pre-written code running offline finishes a RoboMME episode in thirty-one to thirty-five seconds, against forty-three to three hundred twenty-seven seconds for online designs.

The key is to close the loop inside the code: read live images and gripper state, and retry on the spot when something fails, which beats a fixed open-loop plan by a wide margin. The VLM gets called only when a guard detects a stall or a failure.

Study four: fixed templates, or free-form Python? The paper tests five templates, including behavior trees, PDDL and ReKep. On unevolved code, templates lift the weaker Flash by seven point six points on average, but cost Sonnet five point nine and Opus three, mostly on task shifts. The authors observe that strong models already shape free-form code into compact closed-loop state machines.

The last three studies start from the VLA side. Study five asks where a harness actually helps.

On tasks the VLA already handles well, like standard LIBERO and RoboTwin, the evolved code almost always just hands the job to the VLA and keeps its high score. The figure notes that ninety-two point five to one hundred percent of solved episodes on those tasks call the VLA.

Where the VLA is missing something, memory on RoboMME, shifted objects or goals on LIBERO-PRO, multi-step reasoning on VLABench, the harness helps most. On the same benchmark, weaker VLAs gain more, and stronger coding VLMs usually unlock larger gains. The paper describes the harness as a capability-aware router.

Study six: how to evolve the code before testing. Even the strongest VLMs write first drafts that miss physical edge cases. Revising from training failures, most of the gain arrives by round four and it plateaus by round eight, while going to thirty-two rounds moves accuracy by only about a point.

Two details matter here. First, every revision passes a regression check, kept only if training success rises without major regressions, and dropping that check hurts test results on RoboDojo. Second, even with only action logs and pass or fail, without the simulator's diagnostics, most of the gain survives. Table 1 sums it up: success goes from fifty point three percent without evolution to eighty-eight point nine after four rounds, and ninety-one point seven after eight.

Study seven: after evolution, should the VLM still be called at run time? Full-online, calling at every sub-goal, does help, but it queries the VLM about ten times an episode and uses four to seventeen times the tokens of one-shot takeovers on failure, and nearly all its gain comes on hard tasks.

A one-shot takeover means the VLM rewrites the code when something goes wrong, and it breaks more successful episodes than it rescues. The better option is multi-turn rescue: once a failure signal fires, the VLM looks at each image and action outcome before choosing the next step. On long-horizon RoboCasa365 this matches Full-online while cutting VLM tokens by forty-two percent.

### Results

Finally, the authors combine all seven findings into a reference recipe called X-Harness. No model weights are updated, and closed-loop Python code is evolved on five to forty training episodes per task. The results are in Table 2.

With Opus writing the code and running fully offline, RoboMME, the memory benchmark, goes from fifty percent for the VLA alone to eighty-nine point seven, up thirty-nine point seven points. Across LIBERO-PRO's four shifts, pi zero point five goes from fifty-eight point six to ninety-five point four. And on VLABench, which tests common sense and multi-step reasoning, it goes from twenty-five point five to sixty-eight point three, up forty-two point eight, the biggest gain in the table.

The gains come where the VLA falls short: memory, reasoning and shifted scenes. On standard LIBERO, where the VLA is already strong, the score is basically flat, with Opus at ninety-six point one, one point one below the VLA alone.

With stronger base policies, a pool of three VLMs, and Semi-online rescue when things fail, Awomo-0.5I on RoboCasa365 rises from its official leaderboard score of sixty-four point four to seventy-seven point three, and WALL-OSS-1.0-lite on RoboDojo rises from thirty-five to sixty-two point two.

For generalization, the authors drew two thousand and eighty fresh, unseen test episodes per arm, and the frozen code still beats the base VLA significantly, for example forty-nine point six to ninety-seven point one on LIBERO-PRO.

### Comparison

Now the direct comparison with the older pattern, where a VLM is asked for the next sub-goal at every step inside the loop. Handing the same tasks to compiled offline code lifts RoboMME from fifty-one point five to eighty-one point two on average, while VLM calls drop from eleven point four per episode to zero. On RoboCasa365 the gain is smaller, from twenty-seven point seven to thirty-three point one.

My read is that the real value here isn't any single score. It turns harness design from rule-of-thumb engineering into a question you can run controlled experiments on. Each of the seven findings comes with conditions, like templates for weak coders, 3D tools only with accurate depth, and that's more useful than one-line best practices.

My read is also that the limits are clear. On hard benchmarks the absolute numbers are still low: on RoboDojo, pi zero point five with Opus reaches only twenty-eight point one percent. A harness can patch some weaknesses of the base policy, not all of them.

### Limitations

The paper has no separate limitations section, so these points come from the experimental conditions it reports. First, the main evidence is all from simulation. The real robot appears only as a supplementary check in the appendix, one bimanual YAM robot and two tasks, and the object-memory task was scored by replaying held-out recordings.

Second, X-Harness evolves its code per task, on five to forty training episodes each, and evolution needs to know whether each episode succeeded.

Third, the study itself is expensive: more than twenty-eight thousand H100 GPU-hours and more than one hundred twenty thousand dollars in API costs. The paper gives a GitHub address and says it releases the evaluation suite, the evolved code, and more than four hundred seventy thousand rollout logs.

### Future work

In their conclusion, the authors present these results as reproducible baselines and an empirical foundation for building general-purpose agentic robots.

My read is that two things are worth watching. One is how much of this holds up on real robots, since the physical tests here are thin. The other is whether the first finding, let the VLA handle the motion, survives once VLMs get better at predicting 3D poses themselves.

My read is that for teams building robot agents, the most practical lesson is this: before reaching for a bigger model, get the perception, the code structure and the call timing right, because the same models can gain tens of points.

That's today's Daily Frontier Papers. The paper is linked in the description.

