# It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers

**机器人失败一次能学到两件事**

- 论文 Paper: [arXiv 2612.51119](https://arxiv.org/abs/2612.51119)
- 单位 Affiliation: 南京大学 · Action Intelligence 等
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2027-01-02
- 视频 Videos: [YouTube 中文](https://youtu.be/uClabR0r0Ng) · [YouTube English](https://youtu.be/p2PhMA20atk) · [B站](https://www.bilibili.com/video/BV1Bqm3zYEAS)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇南京大学、Action Intelligence 等单位的论文，题目叫 It Takes Two，方法名叫 RoboITT。

它研究的是，机器人失败一次，能学到什么。作者的做法是，把同一次失败倒回去重放，从里面教两件事，怎么提前避开这个错，以及错了之后怎么补救。

### 问题

先看论文里的例子。机器人去抓一个木销，手指合上，抬起来，木销还留在桌上。

这里的机器人用的是 VLA，也就是视觉语言动作模型，看图像、听指令，直接输出动作。一次失败能告诉你，它在哪里不行，但不会告诉你，正确的动作该是什么。

### 以前的方法

以前有几条路。一条是只拿成功的轨迹再训练。另一条是强化学习，用任务奖励，把成功和失败都用上，但奖励只说这一次做得好不好，不说出错那一刻该怎么做。

还有一条，是让专家中途接管，示范接下来该怎么做，比如 HG-DAgger。问题在于，等专家看出错了，预防的机会可能已经过去了。

重放，就是回到更早的那个时刻。论文提到，已有工作 Agentic-Teacher 就用了重放，让程序从失败轨迹中选定的状态接手。RoboITT 把这件事拆成三个问题，什么时候接管，怎么补救，以及哪些动作该拿来训练。

### 核心想法

核心想法是，同一次失败，从两个时间点各接管一次。第一个点，在错误看得见之前，叫主动接管，教的是预防。第二个点，在错误刚刚看得见的时候，叫被动接管，教的是补救。

为什么两个都要。只教预防，机器人真的抓空了，还是不知道怎么办。只教补救，有时候东西已经被推到够不着的地方，想补救也来不及了。

### 方法

这张图是一轮的完整流程。先让当前的模型自己跑，收集失败的轨迹，再交给四个离线的 Agent 处理。它们用的是 GPT-6 Sol，只在准备数据时工作，测试的时候，只有 VLA 自己在跑。

第一步是找错。负责归因的 Agent 先粗看整段录像，缩小范围，再结合其他相机、夹爪开合、接触信号，找出第一个看得见的出错迹象。证据不清楚的，就放到一边不用。

第二步是重放。仿真里，用同一个随机种子重置场景。真机上，把物体摆回原位，再执行录下来的动作，停在选好的那一步。然后核对机器人和物体的状态，对不上就作废。

主动接管从近到远试，先试出错前 5 步，再试 10 步，最远 25 步。都不行，再让 Agent 提最多两个新的时间点。被动接管就在出错那一步，最多试三次。两条线互相独立，一条成功了，另一条照样试。

谁来接管，也有几种选择。一种是让冻结的原模型，重新采样一次动作。仿真里还可以用程序，它检查物体位置和抓取状态，只规划剩下的步骤。真机上，可以由人遥操作。

第三步，是决定哪些动作能进训练。接管之前的动作，是通往失败的，全部不算进训练损失。接管之后，如果又抓空了一次，那一小段也要剪掉。

论文举了一个真机的例子，从抽屉里取架子。人接管之后，有一次没抓到，质检就剪掉了这 37 帧。前面调整位置的 429 帧，和后面重新抓取的 379 帧，作为两段分别保留。

最后，把新的纠正数据、以前的纠正数据，和原始示范放在一起训练，得到新模型。再让新模型去跑，收集新的失败，开始下一轮。作者把这叫 RSI，也就是递归自我改进。

### 实验和效果

先看仿真。基础模型是 Pi 0.5，在 RoboTwin 2.0 的全部 50 个双臂任务上测，每个任务在每种环境里测 100 次。环境分两种，Clean 是标准场景，Random 会换背景、干扰物、灯光和桌子高度，指令也是没见过的。

结果在表 1。两轮之后，Clean 的成功率从 70.68% 升到 83.28%，Random 从 43.74% 升到 57.14%。其中第二轮，又分别贡献了 3.12 和 4.06 个百分点。

真机上有五个任务，插木销、挂耳机、搭积木、从抽屉取架子、放磁带，每个任务测 20 次。平均成功率从 14%，升到第一轮的 67%，再到第二轮的 84%。

那提前多少接管最好。作者在仿真里做了 880 组对照，看的是接管之后，这一次任务能不能做成。在看见出错的那一步接管，成功率是 41.93%。提前 15 步接管，是 50.34%，在测过的六个时间点里最高。

消融实验里，影响很大的一项，是训练哪些动作。如果把接管之前的动作也放进训练，第一轮 Clean 的成功率，会从 80.16% 掉到 62.64%，比没做后训练的基础模型还低。

剪掉无效片段，也有帮助，但没有那么大。Clean 提高 3.24 个百分点，Random 提高 1.92 个百分点，其中 Random 这一项，在论文用的符号秩检验里并不显著。

### 和以前方法的对比

再看真机上和 HG-DAgger 的对比。这里是作者改过的版本，先重放到出错那一步，再由人接管，平均是 41%。只做主动接管，也是 41%。两条线合起来，训练步数不变，是 54%。再加上模型自己接管的数据，就是 67%。

仿真里，两条线合起来的优势要小一些。都用程序来纠正，第一轮平均是 66.26%，比只做被动接管高 1.72 个百分点。作者也说明，两条线合起来，数据量可能也更多，所以测到的是合在一起的效果。

另一个基线，是只用成功轨迹再训练。平均成功率反而从 57.21% 掉到 46.82%。作者的解释是，它只是在强化本来就容易的情况。这个基线没有混入原始示范，而同样不混示范，只用纠正数据训练，平均是 64.48%。

谁来纠正，差别也很大。第一轮里，只靠模型自己重新采样，Random 只涨了 0.14 个百分点。换成程序来纠正，涨了 10.54 个百分点。

我的判断是，仿真里的大头收益，来自一个能读到物体位置的外部程序，真机上对应的角色，是人。所以把它叫自我改进，要打一点折扣，它更像是一套很会用外部帮助的训练流程。

### 局限

论文没有单独的局限章节，下面几条，是从实验里读出来的。

第一，不是每个任务都变好。第一轮之后，Clean 的 50 个任务里，37 个提高，8 个下降，其中把物体放进柜子这一项，掉了 41 个百分点。

第二，真机的规模不大。一共五个任务，每个任务测 20 次，差一次就是 5 个百分点。论文也没有给出，人工接管一共用了多少次。

第三，对比还不够全。论文提到了 Agentic-Teacher，也提到了几种强化学习方法，但结果表里，没有和它们的正面比较。

还有，在真机上重放并不省事。每次都要先把物体摆回录像第一帧的位置，再核对状态。如果场景很难复原，这套方法就不好用，这一点是我的推断，论文没有测。

### 未来方向

论文没有专门写未来方向，但有一个实验值得参考。第二轮训练时，如果丢掉第一轮的纠正数据，Random 会比第一轮的模型低 1.64 个百分点，作者认为这是遗忘。这组实验只用程序来纠正，和前面的主结果不是同一个模型。把旧数据留下，再调整采样比例，这组里平均最高到 67.62%。

我的判断是，接下来最该看两件事。一是第三轮、第四轮还能不能继续涨，论文只做了两轮。二是人工接管的次数，能不能一轮比一轮少。

我的判断是，对做机器人的团队，最实用的一条经验是，失败数据可以用，但要先剪。通往失败的那一段，不要拿去训练，这一条在仿真实验里的影响，比选什么时候接管还要大。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Nanjing University, Action Intelligence and collaborators. It's called It Takes Two, and the method is RoboITT.

The question is how much a robot can learn from a single failure. The authors rewind the failed trial, replay it, and use it to teach two lessons: how to avoid the mistake, and how to recover once it has happened.

### Problem

Start with the paper's own example. A robot reaches for a wooden peg. Its fingers close, the arm lifts, and the peg is still on the table.

The robot is driven by a VLA, a vision-language-action model that takes in images and an instruction and outputs motions. A failed trial shows you where that model struggles. It doesn't show you what the right action would have been.

### Prior work

There are a few existing routes. One retrains only on the trials that succeeded. Another is reinforcement learning, which uses a task reward and learns from successes and failures alike. But a reward only says how well the trial went, not what the robot should have done at the moment it slipped.

A third route lets an expert take over midway and demonstrate what to do next. HG-DAgger is one example. The trouble is that by the time the expert sees the error, the chance to prevent it may be gone.

Replay lets you go back to that earlier moment. The paper notes that a prior system, Agentic-Teacher, already uses replay, with programs taking over from selected states in failed trials. RoboITT breaks the job into three questions: when to take over, how to recover, and which actions to train on.

### Key idea

The key idea is to take over the same failure at two different times. The first is before the error is visible. That's the proactive takeover, and it teaches prevention. The second is right when the error shows up. That's the reactive takeover, and it teaches recovery.

Why both? If you only teach prevention, the robot still has no idea what to do after it grabs thin air. If you only teach recovery, sometimes the object has already been knocked out of reach, and it's too late.

### Method

This figure shows one full round. The current model runs on its own, its failures are collected, and four offline agents process them. Those agents run on GPT-6 Sol, and they only work on preparing data. At test time, the VLA is on its own.

Step one is finding the error. An attribution agent skims the recording to narrow things down, then checks other camera views, gripper opening and contact signals to find the first visible sign of trouble. If the evidence is ambiguous, the trial is set aside.

Step two is replay. In simulation, the scene is reset with the same random seed. On the real robot, the objects are put back where they were, and the recorded motions run up to the chosen step. Then the robot and object states are checked, and a mismatch means the attempt is thrown out.

The proactive search goes from near to far: first five steps before the error, then ten, and so on out to twenty-five. If none of those work, an agent can suggest up to two more. The reactive takeover starts at the error itself, with up to three tries. The two tracks are independent, so a success on one doesn't cancel the other.

Who takes over? One option is the frozen model itself, sampling a fresh set of actions. In simulation, a program can do it, checking object positions and the current grasp, then planning only what's left. On hardware, a person can step in by teleoperation.

Step three is deciding which actions count as training data. Everything before the takeover led toward the failure, so it's excluded from the loss. And if the takeover itself includes another missed grasp, that piece gets cut too.

Here's a real-robot example, pulling a rack out of a drawer. After the human took over, one grasp missed, so quality control cut those thirty-seven frames. The four hundred twenty-nine frames of adjustment before it, and the three hundred seventy-nine frames of retry after it, are kept as two separate segments.

Finally, the new corrections, the earlier corrections and the original demonstrations are trained on together. The updated model then runs again, fails in new ways, and the next round begins. The authors call this RSI, recursive self-improvement.

### Results

Simulation first. The base model is pi zero point five, tested on all fifty two-armed tasks in RoboTwin 2.0, with one hundred trials per task in each of two settings. Clean is the standard scene. Random changes backgrounds, distractors, lighting and table height, and uses instructions the model hasn't seen.

The results are in Table 1. After two rounds, success on Clean goes from seventy point six eight percent to eighty-three point two eight. On Random, it goes from forty-three point seven four to fifty-seven point one four. The second round accounts for three point one two and four point zero six points of that.

On the real robot there are five tasks: inserting a peg, hanging headphones, assembling blocks, taking a rack out of a drawer, and loading a cassette. Each gets twenty trials. Average success goes from fourteen percent, to sixty-seven after round one, to eighty-four after round two.

So how early should you step in? The authors ran eight hundred eighty paired comparisons in simulation, checking whether the takeover itself goes on to finish the task. Taking over when the error becomes visible succeeds forty-one point nine three percent of the time. Fifteen steps earlier, it's fifty point three four percent, the best of the six timings tested.

In the ablations, one very large effect comes from which actions you train on. Add back the actions before the takeover, and first-round Clean success falls from eighty point one six percent to sixty-two point six four. That's worse than the base model with no post-training at all.

Cutting out the bad segments helps too, but less. It adds three point two four points on Clean and one point nine two on Random, and the Random gain isn't statistically significant under the paper's signed-rank test.

### Comparison

Now the real-robot comparison with HG-DAgger. This is the authors' adapted version, which replays to the error and then hands control to a human. It averages forty-one percent. Proactive takeover alone also gets forty-one. Combine the two, with the same number of training steps, and you get fifty-four. Add the model's own takeovers, and it's sixty-seven.

In simulation, the benefit of combining the two is smaller. With a program supplying the corrections, the first-round average is sixty-six point two six percent, one point seven two points above reactive alone. The authors point out that combining tracks can also mean more data, so this measures the joint effect.

Another baseline retrains only on successful trials. Its average actually drops, from fifty-seven point two one percent to forty-six point eight two. The authors' explanation is that it just reinforces what was already easy. That baseline doesn't mix in the original demonstrations. But training on corrections alone, also without demonstrations, averages sixty-four point four eight.

Who provides the corrections matters a lot as well. In round one, when the model only resamples its own actions, Random improves by just zero point one four points. With a program doing the correcting, it improves by ten point five four.

My read is that most of the simulation gain comes from an outside program that can read object positions, and on the real robot, a human plays that role. So I'd discount the self-improvement label a little. It looks more like a training pipeline that makes very good use of outside help.

### Limitations

The paper has no dedicated limitations section, so these points come from reading the experiments.

First, not every task gets better. After round one, thirty-seven of the fifty Clean tasks improve and eight get worse. One of them, putting an object in a cabinet, drops by forty-one points.

Second, the real-robot test is small. It's five tasks with twenty trials each, so a single trial moves a task's score by five points. The paper also doesn't say how many human takeovers were used in total.

Third, the comparisons have gaps. The paper discusses Agentic-Teacher and several reinforcement learning methods, but the results tables don't include a head-to-head with any of them.

And replay on a real robot takes work. Each time, the objects have to go back to where they were in the first frame, and the state has to be checked. If a scene is hard to restore, this approach should struggle. That last point is my inference, not something the paper tested.

### Future work

The paper doesn't lay out future work, but one experiment is a useful pointer. If round two drops the corrections from round one, Random ends up one point six four points below the round-one model, which the authors attribute to forgetting. This experiment uses only program corrections, so it isn't the same model as the main result. Keep the old corrections and rebalance the sampling, and the average in this experiment reaches as high as sixty-seven point six two percent.

My read is that there are two things to watch next. One is whether a third or fourth round keeps helping, since the paper stops at two. The other is whether the number of human takeovers can shrink from round to round.

My read is that the most practical lesson for robotics teams is this: failure data is usable, but trim it first. Don't train on the part that led to the failure. In the simulation experiments, that choice mattered more than when to take over.

That's today's Daily Frontier Papers. The paper is linked in the description.

