# One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering

**AI 生成的视频能教机器人吗**

- 论文 Paper: [arXiv 2612.43752](https://arxiv.org/abs/2612.43752)
- 单位 Affiliation: 中科大 · 清华大学等
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2027-01-01
- 视频 Videos: [YouTube 中文](https://youtu.be/qVlucZZ84JY) · [YouTube English](https://youtu.be/lB1Ik2Ktdr8) · [B站](https://www.bilibili.com/video/BV1Co2YzKEaz)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇中国科学技术大学、清华大学等单位的论文，题目叫 One Trajectory, Many Worlds，一条轨迹，很多个世界。

它问的是，机器人在一个厨房里抓过一次瓶子，能不能用视频生成模型，把这段录像改成很多个厨房，再拿去训练？论文的结论是，有用，但生成的视频要先筛一遍，筛和不筛，差别很大。

### 问题

先说背景。教机器人干活，要先录示范。一条示范里有视频，也有每一刻机器人执行的动作，这些动作，就是训练用的标签。

麻烦在于，相机只录下了一个厨房。开个灯，换个柜子颜色，同样的抓法可能照样管用，但控制机器人的策略模型，得在陌生的画面里认出瓶子在哪，什么时候该合上夹爪。

视频生成模型可以把整段录像重画一遍，可它也可能把手的动作改了。看这张图，每一帧都很逼真，但原视频里瓶子刚要被提起来，生成的视频里，瓶子已经在空中了。

这时候，动作标签还是原来那一份，画面却对不上了。标签说现在合上夹爪，画面里瓶子可能早就被夹住了，等于给模型看了一道配错答案的题。

### 以前的方法

以前给机器人扩充画面，大致有两条路。一条是改单帧图片，或者换掉背景。另一条是用视频模型，把整段操作重新渲染。

论文用这张表做了梳理，重点看最后一列，怎么挑选数据。大多数方法这一栏是横线，意思是没有报告、作者没有核实，或者不适用。拿原视频做对照，既查动作又查编辑的，表里只有这一篇。

那直接挑画面最真实的行不行？作者拿四个视频模型，跑同样的 200 个编辑请求，两个排名正好相反。真实感得分涨得最多的，是作者本地搭的 RoboTransfer，只有 13% 的视频既保住动作，又完成了编辑。涨得最少的 MiniMax-H3，反而有 63%。

### 核心想法

所以作者换了一个问法，不问画面像不像真的，而是问动作还对不对得上。原来的录像就是现成的参照，它记下了手怎么动，也记下了瓶子怎么跟着动。

一条合格的视频，要同时满足两个条件。第一，每个动作发生的那一刻，画面里的互动没有变。第二，要求的改动真的出现了。瓶子提前离开桌面，违反第一条。画面和原来一模一样，违反第二条，因为它没带来任何新东西。

### 方法

整套流程叫 ManyWorlds，看这张图，一共四步。第一步，从原视频里提取证据，包括机器人和物体的轮廓，还有关键点的运动轨迹。

第二步，写编辑请求。一共六类，换场景、换灯光、换材质、加干扰物、换机器人外观，还有换物体。每条请求都写明改什么，不改什么，再附一个用来检查的问题。

第三步是生成。用的是现成的视频模型 MiniMax-H3-turbo，没有拿机器人数据微调。它只看原视频和文字要求，不读动作，也不预测动作。

为什么要给它看原视频，而不是只给一个渲染出来的机械臂？作者比过，同样 180 个请求，用早期的规则来筛，给原视频的有 71.1% 过关，只给机械臂的只有 2.8%。因为光看手臂怎么动，模型猜不出东西在哪。

第四步是筛选，也是全文的重点，一共八项检查。其中七项，看该保住的有没有保住，镜头动没动，机器人的轨迹对不对，物体的路径对不对，有没有凭空多出手臂，任务是不是一开场就已经做了一半，还有画面的时间瑕疵和曝光。

最后一项，让一个视觉语言模型对比前后画面，回答要求的改动到底有没有出现。凡是适用的检查，全部通过才放行。没通过的，可以换一个随机种子重试，还不行就丢掉。

用这套流程，他们从 6414 条示范，做出了 80894 对视频和动作，覆盖 25 种机器人，数据已经公开。所有编辑请求里，最后留下来的是 62.6%。

### 实验和效果

先看筛得准不准。一位评审者看了 100 条视频，再按抽样权重折算，和动作对不上的视频，筛选前估计占 23.9%，筛选后是 3.3%。不过通过筛选的只看了 60 条，95% 区间是 0 到 8.5%。

再看对训练有没有用。仿真实验在 RoboTwin 上做，一共四个任务，每个任务 50 条原始示范，训练的是 Diffusion Policy，一种用扩散方法生成动作的策略模型。

关键的对比是这样设计的。一组加的是通过筛选的视频，另一组，是从同一批候选里随机抽的。每条示范加的数量相同，总数都是 625 条，区别只在于挑了哪些。

结果在表 5。六种测试环境平均下来，只用原始示范，成功率是 15.6%，加随机抽的视频是 29.2%，加筛选过的是 38.3%。六种环境里，筛选组每一种都比随机组高。

最能说明问题的，是第一列，没有任何变化的环境。不加视频，成功率 41.7%，随机加，41.5%，在这个环境里等于白加。同样的数量，筛过再加，是 56.5%。

还有真机实验，用一台 Franka 机械臂，做装鞋和叠积木两个任务，每种数据都训练三种策略模型。换灯光、加干扰物、换背景，这三种变化平均下来，随机组的成功率是 35.6%，筛选组是 45%。

### 和以前方法的对比

再和老办法比。最强的对手是二维图像增强，就是随机调颜色、裁剪、加光影，不需要生成视频。六种环境平均，它的成功率是 32.9%，筛选过的视频高出 5.4 个百分点。

但拆开看，优势很不均匀。它主要来自两种环境，新背景高 18.7 个百分点，混合变化高 16 个百分点。在没有变化的环境和强光下，反而是图像增强略好。

按任务看也是这样，四个任务赢了两个，输了两个。优势主要靠 Bell 这一个任务，把它去掉，整体反而落后 0.8 个百分点。

还有一个参照，是在仿真器里随机变化场景，重新录一批新示范。六种环境里，它有五种比筛选过的视频更好。不过它用了新的动作数据，条件并不相同。

每项检查各管什么？看表 14，举两个例子。去掉机器人动作这项检查，放行的视频里，动作对不上的比例从 3.3% 升到 11.8%。去掉编辑检查，动作错误没有增加，但整体不可用的比例，从 7.2% 升到 10.5%。

我的判断是，这篇最扎实的结论，是同样多的生成视频，筛不筛差别很大。至于生成视频是不是比图像增强更值得做，还得看具体的任务和环境。

### 局限

局限，作者写得很细。仿真部分只用了一种策略模型、四个任务，随机组也只抽了一次。真机只有一个实验室、两个任务，每个数字来自 60 次尝试，多成功一次，就变动 1.7 个百分点。

筛选还会改变视频的构成。比如大幅换场景的请求，随机组有 66 条，筛选组只剩 2 条。所以论文测到的，是整套筛选规则的效果，里面也包含了编辑种类变化的影响。

时间上的小错位，也还没抓干净。作者抽查放行的视频，能测的有 407 条，估计 28% 比原视频早了或者晚了至少两帧。其中真实录像的跟踪点少，有时分不清是延迟，还是跟踪漂移。

手腕相机的画面也几乎用不上，410 次尝试只有 2 次通过，所以真机训练里，手腕画面用的还是原始录像。

成本也不低，生成加检查，估计花了大约 4509 个 GPU 小时，检查差不多占了一半。在总成本相同的条件下，它和别的办法谁更划算，作者说还没有答案。

### 未来方向

往后看，作者想把问题反过来。现在是同一个抓法，换很多场景。下一步是同一个场景，换不同的动作，让模型预测瓶子会被拿起来，留在原地，还是倒下。

这就不只是编辑录像了，需要一个能同时预测物理状态、画面和接触的世界模型。这部分论文只提了方向，还没有实验。

我的判断是，对做机器人数据的团队，这篇最值得借走的是那张检查清单。用生成视频扩数据之前，先查动作还对不对得上，再查改动到底有没有发生。只看画面真不真，很可能会选错模型。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Science and Technology of China, Tsinghua University and several other groups. It's called One Trajectory, Many Worlds.

Here's the question. If a robot has picked up a bottle once, in one kitchen, can a video generator turn that recording into many kitchens to train on? The answer is yes, it helps, but how you choose among the generated videos makes a big difference.

### Problem

Some background. To teach a robot a task, you start by recording demonstrations. Each one contains video, plus the action the robot took at every moment. Those actions are the training labels.

The trouble is that the camera saw just one kitchen. Turn on a light or repaint the cabinets, and the same reach may still work. But the policy, the model that controls the robot, has to find the bottle and time its grip in a view it has never seen.

A video generator can redraw the whole recording, but it can also change how the hand moves. Look at this figure. Every frame is realistic. Yet when the bottle is only starting to lift in the original, in the generated version it's already in the air.

The action label hasn't changed, but the picture no longer matches it. The label says close the gripper now, while the image may show a bottle that's already being held. It's like a practice question paired with the wrong answer.

### Prior work

There have been two broad ways to add visual variety to robot data. One edits individual frames or swaps the background. The other uses a video model to re-render the whole interaction.

This table sorts through them, and the column to watch is the last one, how each method selects its data. Most entries are a dash, meaning not reported, not verified by the authors, or not applicable. Checking both the motion and the edit against the source video appears only in this paper's row.

So why not just keep whatever looks most real? The authors ran four video generators on the same two hundred edit requests, and the two rankings came out exactly reversed. Their local version of RoboTransfer gained the most realism, yet only thirteen percent of its videos kept the motion and completed the edit. MiniMax-H3 gained the least, and sixty-three percent passed.

### Key idea

So the authors change the question. Instead of asking whether a video looks real, they ask whether it still fits the actions. And the original recording is a ready-made reference, because it shows how the hand moved and how the bottle responded.

A usable video has to meet two conditions. First, the interaction at the moment of each action must be preserved. Second, the requested change must actually show up. A bottle that lifts early breaks the first rule. A video that looks just like the original breaks the second, because it teaches nothing new.

### Method

The system is called ManyWorlds, and this figure shows its four stages. Stage one extracts evidence from the source video: outlines of the robot and the object, and the tracks of key points as they move.

Stage two writes the edit requests. There are six families: scene, lighting, material, distractor objects, robot appearance, and swapping the object itself. Each request says what to change, what to keep, and includes a question for checking the result.

Stage three is generation. It uses an off-the-shelf video model, MiniMax-H3-turbo, with no fine-tuning on robot data. The model sees the source video and the text request. It never reads or predicts actions.

Why feed it the full video, rather than just a rendering of the robot arm? The authors compared the two on one hundred and eighty matched requests under an early screening rule, and seventy-one point one percent passed with the source video, against two point eight percent with the arm alone. Arm motion by itself leaves it unclear where the objects are.

Stage four is screening, the heart of the paper, with eight checks. Seven ask whether what should be preserved was preserved: the camera, the robot's motion, the object's path, no extra arms appearing from nowhere, no task that's already half done in the opening frames, plus temporal glitches and exposure.

For the last check, a vision-language model compares the two videos and answers whether the requested change is really there. Every check that applies has to pass. A rejected request can be retried with a new random seed, and if that fails too, it's thrown away.

With this pipeline, the team turned six thousand four hundred and fourteen demonstrations into eighty thousand eight hundred and ninety-four video-action pairs, across twenty-five robot embodiments, and released them. Of all the edit requests, sixty-two point six percent made it through.

### Results

First, does the screening work? A reviewer judged one hundred videos, and the results were weighted back to the full population. The estimated share that didn't match the actions fell from twenty-three point nine percent before screening to three point three percent after. Only sixty of those were accepted videos, though, so the ninety-five percent interval runs from zero to eight point five.

Next, does it help a robot learn? The simulation tests use RoboTwin, with four tasks and fifty original demonstrations each. The model being trained is Diffusion Policy, which generates robot actions with a diffusion process.

The key comparison is set up like this. One group adds videos that passed screening. The other draws at random from the same candidate pool. Each demonstration gets the same number of extra videos in both groups, six hundred and twenty-five in total, so the only difference is which videos were picked.

The results are in Table 5. Averaged over six test settings, the original demonstrations alone reach fifteen point six percent success. Random videos bring that to twenty-nine point two, and screened videos to thirty-eight point three. Screening beats random selection in all six settings.

The most telling column is the first one, where nothing in the scene changes. With no extra videos, success is forty-one point seven percent. With random ones it's forty-one point five, so in this setting they add nothing. The same number of screened videos gets to fifty-six point five.

There's a real-robot test too, on a Franka arm, with two tasks, packing shoes and stacking blocks, and three policy models trained on each dataset. Averaged over new lighting, added distractors and new backgrounds, success is thirty-five point six percent with random videos and forty-five percent with screened ones.

### Comparison

Now against older methods. The strongest rival is plain image augmentation: random color changes, crops, lighting and shadows, with no video generation at all. It averages thirty-two point nine percent across the six settings, and the screened videos are five point four points higher.

But that lead is uneven. It comes mostly from two settings: new backgrounds, up eighteen point seven points, and mixed changes, up sixteen. In the unchanged setting and under strong light, image augmentation is slightly better.

The tasks tell the same story. Screened videos win on two of the four and lose on the other two. Most of the advantage comes from a single task, called Bell. Take it out, and the method trails by zero point eight points overall.

There's another reference point: randomizing the simulator and recording fresh demonstrations. That beats the screened videos in five of the six settings. It does get new action data, though, so it isn't a like-for-like comparison.

What does each check contribute? Table 14 removes them one at a time. Here are two examples. Drop the robot motion check, and the share of accepted videos that don't match the actions climbs from three point three to eleven point eight percent. Drop the edit check, and action errors don't rise, but the share judged unusable overall goes from seven point two to ten point five.

My read is that the most solid finding here is about selection: with the same number of generated videos, screening makes a big difference. Whether generated video is worth it over simple image augmentation still depends on the task and the setting.

### Limitations

The authors are detailed about the limits. In simulation they tested one policy architecture on four tasks, with a single random draw for the comparison group. The real-robot results come from one lab and two tasks, with sixty trials behind each number, so one extra success moves a result by one point seven points.

Screening also changes the mix of videos. Requests for strong scene changes, for example, drop from sixty-six in the random group to two in the screened group. So the experiment measures the whole selection rule, including that shift in the kinds of edits.

Small timing errors still get through. The authors sampled accepted videos, and among the four hundred and seven they could measure, an estimated twenty-eight percent ran at least two frames early or late. In real footage there can be very few points to track, so it can be hard to tell delay from tracking drift.

Wrist cameras barely work at all. Only two of four hundred and ten attempts passed, so the real-robot training kept the original wrist footage.

It isn't cheap either. Generation and checking took an estimated four thousand five hundred and nine GPU hours, with checking close to half of that. Which approach wins at equal total cost is, the authors say, still an open question.

### Future work

Looking ahead, the authors want to flip the problem. Today it's one grasp in many scenes. Next would be one scene with different actions, where a model predicts whether the bottle rises, stays put, or tips over.

That goes beyond editing a recording. It calls for a world model that predicts physical state, images and contact together. For now this is a proposal, with no experiments behind it.

My read is that the part worth borrowing, if you work on robot data, is the checklist. Before you add generated videos, check that the actions still fit, then check that the edit really happened. Judging by realism alone could easily lead you to the wrong model.

That's today's Daily Frontier Papers. The paper is linked in the description.

