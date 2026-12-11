# GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos

**看人类视频学会灵巧手**

- 论文 Paper: [arXiv 2611.40739](https://arxiv.org/abs/2611.40739)
- 单位 Affiliation: GigaAI、清华大学
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-08
- 视频 Videos: [YouTube 中文](https://youtu.be/Tv6xbR7OxIg) · [YouTube English](https://youtu.be/ygc3uZCeLzo) · [B站](https://www.bilibili.com/video/BV1PVCczvEzt)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 GigaAI 和清华大学的论文，名字叫 GigaWorld-Policy-0.6，副标题是，从人类视频里学灵巧操作。

它想同时解决两件事，让带灵巧手的机器人学会更多种操作，以及让它做得更快。

### 问题

先说灵巧操作，就是用多指的机器人手去抓、捏、摆东西。人做这些很顺，机器人往往只在演示过的条件下才能成功，而且一个简单任务，要拆成一长串小动作慢慢做。

第一个瓶颈是数据。带灵巧手的机器人演示，采集起来很费力，很难覆盖各种物体、动作和交互状态。

第二个瓶颈是速度。灵巧手遥操作，要协调更多自由度，接触也更复杂，所以演示通常故意做得很慢，保证精度和硬件安全。靠模仿学出来的策略，会把这种慢节奏一起学走。

### 以前的方法

这篇属于世界动作模型，英文叫 world-action model，简称 WAM。意思是同一个模型，既学怎么出动作，也学动作之后画面会怎么变。

用人类视频教机器人，已经有不少工作。难点在于，人类视频没有机器人能执行的动作标签，人手和机器手的结构也不一样，看到的人类动作，不能直接当成机器人指令。

加速方面，以前有的做法是先把演示改快再学，有的是学完再加一个优化阶段，还有的用一个视觉语言调度器，只看当前画面来决定用什么速度。

### 核心想法

作者的核心想法有两个。第一，把人的手臂运动和重定向之后的手指运动，写进和机器人一样的动作空间里。这样人类视频也带上了动作标签，可以和机器人演示一起训练。

第二，叫时间压缩的策略学习。一段动作的长度不变，但让它覆盖更长的一段演示，相当于教模型用更少的步数，走完同样的进度。动作和视频按同样的倍数采样，两者保持对应。

### 方法

先看整体结构，就是这张图。左边是把人类数据和各种机器人数据，转换到同一个动作空间，右边是模型本身，一个视觉专家，一个动作专家。

统一动作空间，是一个固定的 94 维向量，每一维按物理含义分配。前 82 维分成左右两臂，各 41 维，包括 7 个关节、末端的位置和旋转、一个夹爪指令，以及 24 个灵巧手关节。剩下的是底盘速度和躯干，还有 8 维留给以后的新机型。

每条数据只填自己机型有的通道，再配一个掩码，没有的通道不参与训练。这样单臂、双臂、夹爪、灵巧手的数据，都能放在一起训练。

人类数据怎么变成动作标签。先把手的位置换到当前头戴相机的坐标系里，去掉人头晃动带来的运动。再把每只手的 21 个关键点，重定向成 Wuji 灵巧手的 20 个关节角。最后过滤掉运动学上做不到、不连续或者置信度低的样本。

预训练数据就是这张图。人类第一视角数据 7830.8 小时，真机数据 346.4 小时，仿真数据 76.91 小时。人类数据来自 Lightwheel 的 EgoSuite，一共 24 万多条。

模型用的是混合 Transformer 结构，视觉专家预测未来画面，动作专家生成动作，两者在每一层通过注意力交换信息。注意力是不对称的，预测画面时可以参考动作，生成动作时看不到未来画面。两边都用 flow matching 训练，这是一种和扩散模型类似的生成方法。部署的时候只走动作这条路，不需要生成未来视频。

再说加速。做法是固定动作块的长度，默认 32 步。速度条件是 2 的时候，从演示里隔一步取一个，3 就隔两步，这样同样 32 步，覆盖了两倍、三倍的演示进度。视频目标也按同样的倍数采样。速度作为一个条件输入模型，几种速度共用一套参数。

部署时还能在线选速度，就是这张图。同一时刻，模型一次生成 1 倍、2 倍、3 倍三个候选动作块。选择器根据候选动作的位移、旋转、手部变化，再结合任务上下文，给出一个速度和一个置信度。置信度够高，就换成新速度，不够就保持原来的速度。

直觉很简单，空中移动可以快，抓取、对准、接触的时候，要慢下来。

### 实验和效果

实验设置。模型基于 Wan2.2-TI2V-5B 这个扩散 Transformer，输入三路相机画面，一个头部，两个手腕。仿真测两个基准，Bench2Dex 和 HandsOn，真机测四个灵巧任务。

Bench2Dex 有 26 个任务和机型的组合，覆盖 12 种灵巧手机型，一共评测 5200 回合。结果在表 2。GigaWorld-Policy-0.6 的稳定成功率是百分之 51.37，阶段完成率百分之 70.91，比之前最强的 Phoenix-MWA，分别高 5.77 和 5.31 个百分点，而且没用触觉输入。

HandsOn 测的是 Core-50 部分，50 个任务，每个任务 100 回合。表 3 里，它的总成功率是百分之 30.6，比之前最好的 OpenWAM 高 1.5 个百分点，成功率不低于百分之 50 的任务有 13 个。不过平均下来，成功率也只有三成左右。

真机实验是四个任务，就是这张图。整理桌面，把两个碗依次摆好。发牌，把三张牌依次分开放好。做果汁，倒粉、放下袋子、提起水壶、放下水壶。捡鸡蛋，掀开盖子，轻轻捏起一个鸡蛋放进碗里。每个方法每个任务测 20 次，看阶段得分和完整成功率。

结果在图 5。它的平均阶段得分是百分之 87.5，完整成功率百分之 65。最强的对手 OpenWAM，分别是 81.9 和 58.8。对比时所有方法都按原速执行。

单项里最难的是捡鸡蛋。它的完整成功率只有百分之 15，20 次里成功 3 次。π0.5、Motus 和 FastWAM，在这项上一次都没成功。

人类数据到底贡献了什么，看表 4 的消融。没有人类数据预训练，阶段得分 69.4，成功率 50。只加人类视频，提升很小，是 70.5 和 52.5。再加上手臂末端轨迹，到 76.8 和 56.3。再加上手指关节的重定向标签，就是完整模型，87.5 和 65。

作者的结论是，真正起作用的，不是多看人类视频，而是把人的动作，特别是手指动作，变成机器人能学的标签。去掉真机预训练数据，降到 84.9 和 63.8，影响小一些。

数据规模方面，看图 6 左边。人类数据从 0 加到全部，大约 7831 小时，阶段得分每一档都在涨，从 69.4 到 87.5，没有看到饱和。

省机器人数据方面，看图 6 右边。只用四分之一的真机演示，它的阶段得分 65.3，成功率 40，已经超过用全部演示训练的 π0.5，后者是 63.6 和 37.5。

最后是速度，在表 5，只在整理桌面这个任务上测。如果模型只按原速训练，部署时直接跳着执行动作，3 倍速时成功率掉到百分之 50。用混合速度训练的模型，3 倍速时成功率还有百分之 90，完成时间从 81.58 秒降到 40.38 秒，加速 2.02 倍。

在线选速度的版本，加速 1.71 倍，阶段得分 97.5，成功率百分之 95，比固定 2 倍速更快，也更稳。

### 和以前方法的对比

放在一起看。和 VLA 模型比，这篇在 Bench2Dex 上领先很多，比如加了触觉的 GR00T N1.7，成功率是百分之 29.65。和同类的世界动作模型比，领先幅度就小了，HandsOn 上只比 OpenWAM 高 1.5 个百分点。

速度上，以前的 TempoVLA 是只看当前画面，选一个速度。这篇是先把几种速度的动作都生成出来，看看模型打算怎么动，再做决定。

还要注意，两个仿真基准里，对手的分数都是直接引用排行榜和其他论文的，不是作者自己重跑的。真机实验倒是所有方法用同样的演示做后训练，用同样的测试流程。

我的判断是，这篇最有价值的是表 4 那组消融。它说明人类视频要变成机器人的本事，关键是有没有手指级别的动作标签，光有画面帮助很小。这对大家怎么采集人类数据，是个很实际的信号。

### 局限

论文没有单独写局限，下面几条是从实验设置里能看出来的。第一，真机只有四个任务，每种方法每个任务 20 次，样本不大。

第二，速度实验只在整理桌面一个任务上做，而这个任务在原速下已经是满分。在更难的任务上，比如捡鸡蛋，加速之后会掉多少，论文没有测。

第三，绝对水平还不高。HandsOn 上平均成功率三成左右，真机捡鸡蛋，20 次只成功 3 次。

第四，正文里只给了项目主页，没有说明模型和代码会不会公开，目前是预印本。

### 未来方向

作者在结论里说，扩大和动作对齐的人类经验，再显式地学习执行速度，是走向既通用又高效的灵巧机器人策略的一条实际路径。94 维动作里，也专门留了 8 维给以后的新机型。

我的判断是，接下来值得看两件事。一是人类数据继续加，曲线什么时候变平，现在到 7831 小时还在涨。二是自适应加速能不能用在捡鸡蛋这种接触敏感的任务上，那才是真正的考验。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from GigaAI and Tsinghua University. It's called GigaWorld-Policy-0.6, and the subtitle says it plainly: learning dexterous manipulation from human videos.

It goes after two things at once: teaching a robot with multi-fingered hands a wider range of skills, and getting it to perform them faster.

### Problem

Dexterous manipulation means grasping, pinching and placing things with a multi-fingered robot hand. People do this fluidly. Robots tend to succeed only under conditions they were shown, and they work through simple tasks as a long string of small, careful motions.

The first bottleneck is data. Dexterous robot demonstrations are hard to collect, so they rarely cover a wide spread of objects, actions and interaction states.

The second bottleneck is speed. Teleoperating a dexterous hand means coordinating many more degrees of freedom and handling trickier contact, so demonstrations are usually recorded slowly, for accuracy and hardware safety. A policy trained by imitation picks up that slow tempo along with the behavior.

### Prior work

This paper belongs to the family of world-action models, or WAMs. The idea is a single model that learns both which action to take and how the scene will change after it.

Plenty of work has tried to teach robots from human video. The catch is that human video has no action labels a robot can execute, and human and robot hands are built differently, so what a person does can't be used directly as a robot command.

On speed, earlier approaches either sped up the demonstrations before training, added an extra optimization stage after training, or used a vision-language scheduler that picks a speed from the current image alone.

### Key idea

The authors have two key ideas. First, express human arm motion, plus finger motion retargeted to a robot hand, in the same action space the robot uses. Human video then carries action labels and can be trained on side by side with robot demonstrations.

Second, what they call temporally compressed policy learning. Keep the length of an action sequence fixed, but let it cover a longer stretch of the demonstration, which teaches the model to make the same progress in fewer steps. Actions and video are subsampled by the same factor, so they stay matched.

### Method

Here's the overall design, in this figure. On the left, human data and data from many different robots are converted into one shared action space. On the right is the model itself, with a visual expert and an action expert.

The shared action space is a fixed ninety-four-dimensional vector, and each slot is assigned by physical meaning. The first eighty-two dimensions are two blocks of forty-one, one per arm: seven arm joints, the end-effector position and rotation, a gripper command, and twenty-four dexterous-hand joints. The rest hold mobile-base velocity and torso commands, with eight dimensions reserved for future robots.

Each trajectory fills only the channels its own robot has, and a mask switches the missing ones off during training. That lets single-arm, two-arm, gripper and dexterous-hand data all train one model.

How does human data get action labels? First, hand poses are expressed in the frame of the head-mounted camera at the current moment, which removes motion caused by the person's head moving. Then the twenty-one keypoints of each hand are retargeted to twenty joint angles of the Wuji Hand. Finally, samples that are kinematically infeasible, jumpy, or low-confidence are filtered out.

The pretraining data is in this figure. There are seven thousand eight hundred thirty point eight hours of first-person human data, three hundred forty-six point four hours of real-robot data, and about seventy-seven hours of simulation. The human data comes from Lightwheel's EgoSuite, roughly two hundred forty-five thousand episodes.

The model is a mixture-of-transformers. The visual expert predicts future frames, the action expert generates actions, and the two exchange information through attention at every layer. The attention is one-way where it matters: predicting frames can look at the actions, but generating actions can't peek at future frames. Both sides are trained with flow matching, a generative method close to diffusion. At deployment only the action path runs, so no future video is generated.

Now the speed-up. The action chunk has a fixed length, thirty-two steps by default. With a speed condition of two, the targets take every second step of the demonstration, and with three, every third, so the same thirty-two steps cover two or three times as much progress. Video targets are subsampled by the same factor. Speed is fed to the model as a condition, and all speeds share one set of weights.

At deployment, the speed can also be chosen on the fly, as in this figure. At each decision point the model generates candidate chunks at one, two and three times speed in a single batch. A selector looks at each candidate's translation, rotation and hand changes, together with the task context, and returns a speed and a confidence. If the confidence clears a threshold, it switches to that speed; otherwise it keeps the previous one.

The intuition is simple. Moving through free space can be fast; grasping, aligning and making contact need to slow down.

### Results

The setup. The model is built on Wan2.2-TI2V-5B, a diffusion transformer, and takes three camera views: one on the head and two on the wrists. It's tested on two simulation benchmarks, Bench2Dex and HandsOn, and on four dexterous tasks on a real robot.

Bench2Dex has twenty-six task and embodiment settings across twelve dexterous robot embodiments, for five thousand two hundred evaluation episodes in total. In Table 2, GigaWorld-Policy-0.6 reaches a stable success rate of fifty-one point three seven percent and a stage completion rate of seventy point nine one percent. That's five point seven seven and five point three one points above the previous best, Phoenix-MWA, and it does so without touch sensing.

On HandsOn, the paper reports the Core-50 set: fifty tasks, a hundred episodes each. In Table 3 its overall success rate is thirty point six percent, one and a half points above the previous best, OpenWAM, with thirteen tasks at fifty percent success or better. Still, on average that's only about a thirty percent success rate.

The real-robot tests are four tasks, shown here. Tabletop organization: place two bowls in turn. Card dealing: separate and place three cards one by one. Juice preparation: pour the powder, set down the pouch, lift the kettle, set it down. Egg picking: lift a lid, then gently pick up an egg and put it in a bowl. Every method gets twenty trials per task, scored on stage progress and on full-task success.

Results are in Figure 5. Its average progress score is eighty-seven point five percent, and its full success rate is sixty-five percent. The strongest baseline, OpenWAM, scores eighty-one point nine and fifty-eight point eight. All methods ran at their normal speed for this comparison.

The hardest single task is egg picking. Its full success rate there is just fifteen percent, three out of twenty. Pi zero point five, Motus and FastWAM never completed it once.

So what does the human data actually contribute? Table 4 has the ablation. With no human-data pretraining, the progress score is sixty-nine point four and success is fifty. Adding human video alone helps only a little, to seventy point five and fifty-two point five. Adding arm end-effector trajectories brings it to seventy-six point eight and fifty-six point three. Adding the retargeted finger-joint labels gives the full model, eighty-seven point five and sixty-five.

The authors' conclusion is that what matters is not watching more human video, but turning human motion, especially finger motion, into labels the robot can learn from. Dropping the real-robot pretraining data costs less, down to eighty-four point nine and sixty-three point eight.

On scale, look at the left of Figure 6. As human data grows from zero to the full set of about seven thousand eight hundred thirty-one hours, the progress score rises at every step, from sixty-nine point four to eighty-seven point five, with no sign of leveling off.

On robot-data efficiency, the right of Figure 6. With only a quarter of the real-robot demonstrations, it reaches a progress score of sixty-five point three and forty percent success, already above pi zero point five trained on all of them, which scores sixty-three point six and thirty-seven point five.

Finally, speed, in Table 5, measured on the tabletop task only. If a model trained at normal speed simply skips actions at deployment, success at three times speed falls to fifty percent. The mixed-speed model still succeeds ninety percent of the time at three times speed, cutting completion time from eighty-one point five eight seconds to forty point three eight, a two point zero two times speed-up.

With on-the-fly speed selection, it gets a one point seven one times speed-up with a ninety-seven point five progress score and ninety-five percent success, both faster and more reliable than a fixed two times speed.

### Comparison

Putting it together. Against VLA models it leads Bench2Dex by a wide margin: GR00T N1.7, even with touch sensing, reaches twenty-nine point six five percent. Against other world-action models the lead is much thinner: on HandsOn it's one and a half points over OpenWAM.

On speed, earlier work like TempoVLA picks a speed from the current image alone. This paper first generates the actions at several speeds, looks at what the model is about to do, and then decides.

One more caveat: on both simulation benchmarks, the baseline numbers are quoted from a leaderboard and from other papers, not rerun by the authors. The real-robot comparison is controlled, though, with every method post-trained on the same demonstrations and tested with the same protocol.

My read is that the most valuable thing here is the ablation in Table 4. It says that for human video to become robot skill, what counts is finger-level action labels; the images alone add very little. That's a practical signal for anyone deciding how to collect human data.

### Limitations

The paper has no limitations section, so these come from its own experimental setup. First, the real-robot evaluation is four tasks with twenty trials per method per task, a small sample.

Second, the speed experiments use only the tabletop task, which is already at a perfect score at normal speed. On harder tasks like egg picking, how much speeding up costs is untested.

Third, absolute performance is still modest: about thirty percent average success on HandsOn, and three out of twenty on real egg picking.

Fourth, the paper gives only a project page and doesn't say whether the model or code will be released. It's a preprint.

### Future work

In their conclusion, the authors argue that scaling action-aligned human experience and explicitly learning execution speed is a practical path toward dexterous robot policies that are both general and efficient. They also kept eight dimensions of the action space free for future robots.

My read is that two things are worth watching. One, where the scaling curve flattens as human data keeps growing; at seven thousand eight hundred thirty-one hours it is still climbing. Two, whether adaptive speed-up holds on contact-sensitive tasks like egg picking; that's the real test.

That's today's Daily Frontier Papers. The paper is linked in the description.

