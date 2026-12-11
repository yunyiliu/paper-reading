# RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation

**小模型操控机械臂靠试错自己变强**

- 论文 Paper: [arXiv 2611.32016](https://arxiv.org/abs/2611.32016)
- 单位 Affiliation: 浙江大学
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-02
- 视频 Videos: [YouTube 中文](https://youtu.be/50CPoXKzaSs) · [YouTube English](https://youtu.be/wYo4INoF6zQ) · [B站](https://www.bilibili.com/video/BV1qz1kz1EUm)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇浙江大学的论文，叫 RoboHarness-RL，讲的是用强化学习，训练一个小的视觉语言模型，通过调用工具来操控机械臂。

先说结果。一个 9B 的开源模型，先模仿大模型老师，再用强化学习自己练，在 RoboTwin 2.0 上，成功率从 31.2% 提到 44.0%，在 LIBERO-Pro 上，从 57.8% 提到 73.3%。

### 问题

先解释 harness。这里指的是给大模型套上的一层工具外壳，模型不直接输出电机指令，而是调用工具，比如找到某个物体，规划抓取，把机械臂末端移到某个位置，开合夹爪。

以前的机器人系统，常常分成两层，一个慢的模型想任务，一个快的策略出动作。在 harness 里，这条边界模糊了，视觉语言模型不仅决定下一步做什么，还要直接给出末端位姿和夹爪指令。

问题是，这套东西配前沿大模型好用，换成小的开源模型就不行。论文举的数字是，在随机化的 RoboTwin 场景里，ORA 这个 harness 配 DeepSeek-V4.1-Flash，成功率是 69.2%，配开源的 Qwen3.5-9B，只有 6.8%。

### 以前的方法

以前提升小模型，主要有两条路。一条是改进 harness 本身，另一条是让小模型模仿前沿模型的示范，也就是监督蒸馏。

强化学习也不新。VLA，就是视觉语言动作模型，直接输出动作，已经有工作用强化学习提升它。语言模型 Agent 也在用多轮强化学习，学搜索，学操作图形界面。

论文这张图把位置讲得很清楚。VLA 输出的是底层动作，语言 Agent 输出的是文字和 API 调用。这篇夹在中间，工具调用是高层的，但参数是连续的物理量，比如位置和姿态。

同期也有工作在做类似的事，但要么是让一个学出来的 VLA 去执行动作，要么是单轮生成控制程序。这篇是让视觉语言模型自己，通过多轮工具调用，直接指定机器人的动作。

### 核心想法

核心想法很朴素。模仿只能学到老师做过的事，想超过老师的示范，就得让模型在环境里自己试，用任务成没成功当奖励。

但在这个场景做强化学习很贵，作者说有两个难点。第一，每次调用模型，都要带上越来越长的交互历史，还有相机图片，一个回合最多要调用 200 次。第二，模型总是成功、或者总是失败的任务，几乎提供不了学习信号，却照样占着采样预算。

对应的解法也有两个。一个是叫 LiteHarness 的轻量外壳，用分层记忆压住上下文长度，另一个是自适应的任务调度。

### 方法

先看整体流程，这张图分三块。第一块，用 GPT-6 Astra 当老师，收集成功的示范，对学生模型做监督微调。第二块是 LiteHarness。第三块是多轮强化学习。

LiteHarness 里的工具分两类。一类是只读查询，不动机器人，比如用 SAM 3 拿物体的掩码，用 Contact-GraspNet 拿抓取候选，或者做几何测量。另一类是机器人动作，执行模型给出的抓取选择、末端目标或者夹爪指令，运动规划交给 cuRobo。

分层记忆是关键。模型每次看到的上下文，分成三部分，历史摘要，失败记录，和最近窗口。

摘要记住较早的动作和结果，让模型知道任务进行到哪了。失败记录把失败的动作和被拒绝的调用，连同原因收起来，防止模型反复犯同样的错。最近窗口保留最近几步的细节，图片只有当前和前两步能带。

这些记忆操作都是固定的规则，不需要额外调用模型。

训练分两步。第一步是监督微调，老师 GPT-6 Astra 在同样的外壳里干活，每条回复都配上学生在那一刻会看到的上下文，学生学着输出老师的回复。RoboTwin 用了 393 条成功示范，LIBERO-Pro 用了 781 条。

第二步是多轮的 GRPO，一种组内比较的强化学习方法。同一个任务、同一个初始状态，跑 8 条轨迹，成功的奖励是 1，失败是 0，每条轨迹的优势，等于自己的奖励减去这一组的平均奖励。

奖励上还有两个小设计。一个是，任务检查没通过之后，如果模型一直只查询不动手，会扣一点分，最多扣掉成功奖励的一半，论文说，这正是监督微调模型最常见的失败方式。另一个是，调用不存在的工具，或者输出解析不了，每次扣一点。

任务调度有三条规则。一组全部成功的任务，跳过一轮再回来。在两次采样里都失败的任务，在阶段切换时移出任务池。在 LIBERO-Pro 上，后期从更难的 Goal 和 Long 两组任务里，多采一倍。

实现上，模型是 Qwen3.5-9B，用 LoRA 训练，感知工具和运动规划器全程不动，思考模式关闭，强化学习跑 25 轮。

### 实验和效果

评测在两个仿真基准上。RoboTwin 2.0 有 50 个双臂任务，只在干净场景训练，另外还测随机化场景，加了干扰物，换了背景、光照和桌面高度。LIBERO-Pro 有四组任务、两种扰动，一共 800 个评测回合。

主结果在表 1。RoboTwin 干净场景，未训练的模型是 20.0%，监督微调到 31.2%，强化学习到 44.0%。强化学习带来的 12.8 个点，和模仿学习带来的 11.2 个点差不多。

随机化场景训练时完全没见过，成功率也从 26.4% 升到 38.0%，提升 11.6 个点。在 LIBERO-Pro 上，从 57.8% 到 73.3%，提升 15.5 个点。

提升最大的是难的任务组。LIBERO-Pro 的 Goal 组，在 Task 扰动下涨了 31 个点，Long 组涨了 23 个点。也有没涨的，Object 组在 Task 扰动下，停在 86%。

有一个例子很能说明问题。LIBERO-Pro 里有个任务，是把左边的摩卡壶放到炉子上，老师 21 次尝试一次都没成功，所以监督微调没有这个任务的成功示范，评测 10 次全失败，强化学习之后，成功了 7 次。

但也有退步。在 LIBERO-Pro 同样的 800 个回合上，强化学习把 155 个失败变成了成功，同时有 31 个原来成功的变成了失败。RoboTwin 干净场景的三块积木堆叠，监督微调成功两次，强化学习五次全失败。

行为上的变化，论文分析得很细。这张图左边是一个例子，计算工具报参数错误，监督微调的模型，反复提交几乎一样的调用，直到预算耗尽，强化学习之后的模型，会改写调用，接着把小车放到了支架上。

统计上，在 RoboTwin 干净场景，无意义的重复调用从 10.4% 降到 2.8%。两个模型都能完成的情况下，每回合的模型调用从 23.3 次降到 15.4 次。收到执行失败的反馈后，最终成功的比例从 23.4% 升到 33.8%。

记忆设计的消融在这张图里，LIBERO-Pro 这里只测了 240 个回合。强化学习后的模型，用分层记忆，RoboTwin 是 44.0%，LIBERO-Pro 是 75.4%。完全不给历史，掉到 20.4% 和 0%。给完整的原始历史，只有 28.0% 和 54.2%。

即使用 ORA 自带压缩的完整历史，每次调用的 prompt 长度，也大约是分层记忆的两倍，成功率还更低。

调度的消融在表 5。从第 15 轮接着再训 10 轮，自适应调度到了 73.3%，均匀采样停在 69.5%。

### 和以前方法的对比

再看和别的系统比。LIBERO-Pro 上，同样用 Qwen3.5-9B 的 AgenticRoboRL 是 71.0%，它要借助一个学出来的 VLA 执行动作。RoboHarness-RL 不用 VLA，是 73.3%，高 2.3 个点，在 Goal 组上是 77.0 对 57.5。

RoboTwin 上，作者的结论是，训练比模型规模更重要。同样的 LiteHarness，没训练过的 Qwen3.5-27B，干净场景是 33.2%，训练过的 9B 是 44.0%，高 10.8 个点。

和前沿模型还有明显差距。LIBERO-Pro 上，ORA 配 DeepSeek-V4.1-Flash 是 81.4%，比这篇高 8.1 个点。随机化的 RoboTwin 上差得更多，69.2% 对 38.0%，差了 31.2 个点。

还要注意，表 3 里端到端 VLA 那几行，是官方排行榜上的数字，比如 π0.5，随机化场景 46.0%，干净场景 70.7%，都比这篇高。不过它们每个任务用了 50 条示范训练，评测的实例也和这篇不一样，不能直接一对一比较。

我的判断是，这篇真正的价值，是把强化学习的对象放在了工具调用上。它没有让模型看得更准，而是让模型更会用工具，少犯重复的错，失败之后会换个办法。

我的判断是，从分数看，它说明小模型加上训练，能追上一大段，但离前沿模型还远，特别是在随机化的双臂场景里。

### 局限

作者自己列了几条局限。第一，所有实验都在仿真里，强化学习要大量多轮试错，真机上很难采到这么多数据，迁移到真机还没有验证。

第二，依赖老师。未训练的模型在 LIBERO-Pro 上只有 1.8%，自己几乎成功不了，所以强化学习只能从老师的示范起步，某种程度上继承了示范的覆盖范围。

第三，感知、抓取候选和运动规划，都来自固定的外部模型，强化学习只改进了怎么用工具。LIBERO-Pro 剩下的失败里，大部分是物体放到了目标附近，但没放到位。

第四，每个基准只训练了一次，统计检验只反映回合之间的差异，不反映不同训练种子之间的差异，因为一次强化学习就要大约 415 个 GPU 小时。

### 未来方向

未来方向，论文明确写了，迁移到真实机器人留给以后，随机化的双臂操作和长程任务，仍然是难点。

我的判断是，下一步最值得看的，是这套训练能不能在真机上跑起来，以及剩下的放不准问题，靠改进工具调用能解决多少，还是得去改感知和规划这些固定工具。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Zhejiang University. It's called RoboHarness-RL, and it uses reinforcement learning to teach a small vision-language model to run a robot arm by calling tools.

Here's the headline. A nine-billion-parameter open-weight model first imitates a large teacher model, then practices on its own with reinforcement learning. On RoboTwin 2.0, success goes from thirty-one point two percent to forty-four percent. On LIBERO-Pro, it goes from fifty-seven point eight to seventy-three point three.

### Problem

First, what's a harness? Here it means a layer of tools wrapped around the model. The model never outputs motor commands. Instead it calls tools: find this object, plan a grasp, move the gripper to this pose, open or close the gripper.

Robot systems have usually split the work in two: a slow model that reasons about the task, and a fast policy that produces the motion. In a harness, that line blurs. The vision-language model decides what to do next, and it also specifies the end-effector pose and the gripper command itself.

The trouble is that this works with frontier models and falls apart with small open ones. The paper's example: on randomized RoboTwin scenes, the ORA harness reaches sixty-nine point two percent success with DeepSeek-V4.1-Flash, but only six point eight percent with the open-weight Qwen3.5-9B.

### Prior work

There have been two main ways to close that gap. One is to improve the harness itself. The other is supervised distillation, where the small model imitates demonstrations from a frontier model.

Reinforcement learning isn't new to robotics either. Vision-language-action models, or VLAs, output actions directly, and plenty of work has used RL to push them past imitation. Separately, language-model agents have been trained with multi-turn RL to search the web or operate graphical interfaces.

This figure places the paper neatly. VLAs output low-level motor actions. Language agents output text and API calls. This work sits in between: the tool calls are high-level, but their arguments are continuous physical quantities, like positions and orientations.

Concurrent work does something similar, but either hands execution to a learned VLA, or generates a control program in a single turn. Here, the vision-language model itself specifies the robot's actions, through many turns of tool calls.

### Key idea

The core idea is simple. Imitation only teaches what the teacher already did. To go beyond the demonstrations, the model has to try things in the environment, with task success as the reward.

But RL is expensive in this setting, and the authors name two reasons. First, every model call carries a growing interaction history, camera images included, and an episode can run up to two hundred calls. Second, tasks the model always solves, or always fails, give almost no learning signal, yet still eat rollout budget.

So there are two fixes. One is a lightweight harness called LiteHarness, which uses hierarchical memory to keep the context short. The other is adaptive task scheduling.

### Method

Here's the whole pipeline, in three panels. First, GPT-6 Astra acts as the teacher, its successful episodes are collected, and the student is fine-tuned on them. Second, LiteHarness. Third, multi-turn reinforcement learning.

LiteHarness has two kinds of tools. Read-only queries don't move the robot: object masks from SAM 3, grasp candidates from Contact-GraspNet, or geometric measurements. Robot-action tools execute the grasp choice, end-effector target, or gripper command the model specifies, with motion planned by cuRobo.

Hierarchical memory is the key piece. The context the model sees at each call has three parts: summaries of history, a failure record, and a recent window.

Summaries track older actions and their outcomes, so the model knows how far the task has gotten. The failure record keeps failed actions and rejected calls, with their key arguments and reported causes, so the model doesn't keep repeating them. The recent window holds the current observation plus up to three earlier steps in detail. Images get an even shorter window: only the current step and the two before it.

All of these memory operations are fixed rules. They need no extra model calls.

Training has two stages, and stage one is supervised fine-tuning. The teacher, GPT-6 Astra, works inside the same harness, each of its responses is paired with the context the student would see at that moment, and the student learns to produce the teacher's response. That's three hundred ninety-three successful demonstrations on RoboTwin, and seven hundred eighty-one on LIBERO-Pro.

Stage two is multi-turn GRPO, a reinforcement learning method that compares outcomes within a group. From the same task and the same starting state, the model runs eight trajectories. Success earns a reward of one, failure zero, and each trajectory's advantage is its reward minus the group average.

There are two small reward tweaks. If a completion check comes back negative and the model keeps querying without acting, it loses a bit of reward, capped at half the success reward. The paper says this stalling is the most common failure of the fine-tuned model. And a call to a tool that doesn't exist, or output that can't be parsed, costs a small penalty each time.

Scheduling follows three rules. A task whose whole group succeeds skips one cycle before coming back. A task that fails in two sampled groups is dropped from the pool at a stage boundary. And on LIBERO-Pro, later rounds draw twice as many groups from the harder Goal and Long suites.

For the implementation: the model is Qwen3.5-9B, trained with LoRA, with the perception tools and motion planners fixed and thinking mode off. RL runs for twenty-five rounds.

### Results

Evaluation uses two simulation benchmarks. RoboTwin 2.0 has fifty two-arm tasks. Training uses only clean scenes, and evaluation uses unseen starting states and unseen instructions, plus a randomized set with distractor objects and changed backgrounds, lighting, and table height. LIBERO-Pro is single-arm, with four task suites under two kinds of perturbation, eight hundred evaluation episodes in all.

The main results are in Table one. On clean RoboTwin, the untrained model scores twenty percent, fine-tuning lifts it to thirty-one point two, and RL to forty-four. The RL gain of twelve point eight points is about the same as the eleven point two that imitation provided.

Randomized scenes were never seen in training, and success there still rises from twenty-six point four to thirty-eight percent, a gain of eleven point six points. On LIBERO-Pro, it goes from fifty-seven point eight to seventy-three point three, up fifteen point five points.

The biggest gains are on the hardest suites. On LIBERO-Pro, Goal gains thirty-one points under task perturbation, and Long gains twenty-three. Not everything moves: Object under task perturbation stays at eighty-six percent.

One example stands out. A LIBERO-Pro task asks the robot to put the left moka pot on the stove. The teacher failed all twenty-one of its attempts, so fine-tuning had no successful example, and the fine-tuned model failed all ten evaluation episodes. After RL, it succeeded in seven.

There are regressions too. Across the same eight hundred LIBERO-Pro episodes, RL turns one hundred fifty-five failures into successes, while thirty-one former successes become failures. On clean RoboTwin, the three-block stacking task goes from two successes under fine-tuning to zero out of five after RL.

The behavioral analysis is detailed. The left side of this figure shows one case. A compute tool rejects a call for invalid arguments. The fine-tuned model resubmits nearly the same call until its budget runs out. The RL model rewrites the call, then puts the car on its stand.

In numbers, on clean RoboTwin, pointless repeated calls drop from ten point four percent to two point eight. On starting states both models solve, model calls per episode fall from twenty-three point three to fifteen point four. And after an execution failure, the rate of eventually succeeding rises from twenty-three point four percent to thirty-three point eight.

The memory ablation is in this figure, using a two-hundred-forty-episode subset of LIBERO-Pro. With hierarchical memory, the RL model reaches forty-four percent on RoboTwin and seventy-five point four on LIBERO-Pro. With no history at all, that falls to twenty point four and zero. With the full raw history, it's only twenty-eight and fifty-four point two.

Even ORA's compressed full history uses roughly twice as many prompt tokens per call as hierarchical memory, and still scores lower.

The scheduling ablation is in Table five. Starting from round fifteen and training ten more rounds, adaptive scheduling reaches seventy-three point three percent, while uniform sampling stays at sixty-nine point five.

### Comparison

Now against other systems. On LIBERO-Pro, AgenticRoboRL, which also uses Qwen3.5-9B, scores seventy-one percent, but it relies on a learned VLA to execute actions. RoboHarness-RL uses no VLA and scores seventy-three point three, two point three points higher, with a big edge on Goal: seventy-seven versus fifty-seven point five.

On RoboTwin, the authors' conclusion is that training matters more than model size. In the same LiteHarness, an untrained Qwen3.5-27B scores thirty-three point two percent on clean scenes. The trained nine-billion model scores forty-four, ten point eight points higher.

A clear gap to frontier models remains. On LIBERO-Pro, ORA with DeepSeek-V4.1-Flash scores eighty-one point four percent, eight point one points ahead. On randomized RoboTwin the gap is much wider: sixty-nine point two versus thirty-eight, a difference of thirty-one point two points.

One more caveat. The end-to-end VLA rows in Table three come from the official leaderboard. Pi zero point five, for example, scores forty-six percent randomized and seventy point seven clean, both higher than this paper. But those policies trained on fifty demonstrations per task and were evaluated on different instances, so it isn't a one-to-one comparison.

My read is that the real contribution is putting reinforcement learning on the tool calls themselves. The model doesn't see any better. It uses its tools better: fewer repeated mistakes, and a different approach after a failure.

My read is that the numbers show training can carry a small model a long way, but it's still well short of frontier models, especially in randomized two-arm scenes.

### Limitations

The authors list several limitations. First, everything is in simulation. RL needs huge numbers of multi-turn trials, which would be hard to collect on real robots, and transfer to real hardware hasn't been tested.

Second, it depends on the teacher. The untrained model scores just one point eight percent on LIBERO-Pro, so it almost never succeeds on its own. RL has to start from the teacher's demonstrations, and to some extent inherits their coverage.

Third, perception, grasp proposals, and motion planning all come from fixed external models, and RL only improves how the tools are used. Most remaining LIBERO-Pro failures place the object near the target, but not at the required pose.

Fourth, each benchmark got only one training run, because a single RL run takes about four hundred fifteen GPU hours. So the statistical tests capture variation across episodes, not across training seeds.

### Future work

On future work, the paper is explicit: transfer to real robots is left for later, and randomized two-arm manipulation and long-horizon tasks remain hard.

My read is that the thing to watch is whether this training works on real hardware, and how much of the remaining placement error better tool use can fix, versus needing changes to the fixed perception and planning tools.

That's today's Daily Frontier Papers. The paper is linked in the description.

