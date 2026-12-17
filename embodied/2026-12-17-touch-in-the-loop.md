# Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

**触觉不只纠错还改下一步**

- 论文 Paper: [arXiv 2612.13532](https://arxiv.org/abs/2612.13532)
- 单位 Affiliation: 北京航空航天大学、新加坡国立大学、TARS Robotics、复旦大学、中国科学院自动化研究所
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-17
- 视频 Videos: [YouTube 中文](https://youtu.be/Ir43zbcocho) · [YouTube English](https://youtu.be/LZCdaef_cXc) · [B站](https://www.bilibili.com/video/BV1LPmoz9EXo)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇北京航空航天大学、新加坡国立大学、复旦大学等单位的论文，题目叫 Touch in the Loop，意思是把触觉放进闭环里。

它想解决的问题是，机器人做插、擦、削这类精细活，指尖的触觉不光用来修正眼下的动作，还要影响下一步动作怎么生成。

论文有两部分，一个叫 TouchAtlas 的大规模视觉触觉数据集，和一个叫 TouchCompass 的模型。

### 问题

先说背景。接触密集的操作，比如装齿轮、插 USB，成败常常取决于很细微的接触变化。

论文举了个例子，一个看似对准的齿轮，只要稍微歪一点，往下插就会卡住。这种状态摄像头很难分辨，指尖的触觉却能感觉出来。

现在常见的机器人策略，一次生成一段动作，叫 action chunk，也就是动作块，执行完这一段，再接下一段。问题在于，一段动作生成出来以后，执行过程中接触发生的变化，生成它的模型是看不到的。

### 以前的方法

以前用触觉的方法，作者分成两类。第一类叫触觉条件策略，把触觉当作输入，生成一段动作，然后开环执行，执行过程中接触变了，模型感觉不到。

第二类是高频触觉反馈，执行的时候，用实时触觉去修正当前这段动作。比如 RDP，把一个慢速的扩散策略和快速的触觉反馈配在一起。

但作者指出，这个闭环只停在执行层。实时触觉只是在已经预测好的动作上做局部微调，负责预测的模型既不知道接触在怎么变，也不知道自己的输出被改过。

还有一条路线叫世界动作模型，简称 WAM，同时预测未来的画面和动作。Dream-Tac 和 N0-TWAM 已经把触觉也加进来一起预测，但每次只用生成开始前的观测，生成过程中新来的触觉用不上。

论文这张图把三种做法放在一起比较，下面的时间线显示了实时触觉和动作生成之间的关系。

### 核心想法

TouchCompass 的核心想法是，在执行和预测两个层面同时闭环。

具体说，机器人执行当前这段动作的时候，实时触觉一边修正当前的动作，一边被送进下一段动作正在进行的生成过程里。这样，下一段动作生成的时候，就已经知道接触正在发生什么变化。

为了做到这一点，触觉被放在三个时间尺度上使用，一个慢的，一个快的，一个在中间。

### 方法

先看整体结构，就是这张图。

慢的一层，是一个视觉触觉世界动作模型。它根据语言指令，和过去的画面、触觉、动作，一起预测未来的画面、未来的触觉，和接下来的一段动作。

模型主干是 Mixture-of-Transformers，有视觉、触觉、动作三个专家分支。注意力是不对称的，视觉只看视觉，触觉和动作可以看全部三种信息。生成方式用的是 flow matching，和扩散模型类似，从噪声一步步变成干净的结果。

视觉分支从 Wan2.2 TI2V-5B 这个视频生成模型初始化，三个分支各有 30 层 Transformer。

快的一层叫 CRAC，接触反应式动作修正。它拿实际摸到的触觉和模型预测的触觉做对照，再加上机器人自身的状态，算出一个动作修正量，和一个决定修正多少的门控。

预测触觉相当于参照，告诉系统按原计划，本来应该摸到什么。实际和预想不一样，就需要修正。

中间的一层叫 SIM，流式交互调制。它把最近几帧的实际触觉、预测触觉、机器人状态和 CRAC 刚做的修正汇总起来，用一个循环神经网络 GRU，不断更新一个交互状态。

关键是，这个交互状态会在下一段动作去噪的过程中，通过 cross-attention 注入触觉和动作分支，不用重新生成。每一步去噪，用的都是当时最新的交互状态。

节奏是这样的。机器人每秒执行 15 步，一段 18 个动作，正好 1.2 秒。模型生成下一段大约要 1 秒，用 5 步去噪，跑在一块 A100 上。CRAC 每 33 毫秒更新一次修正，SIM 每 133 毫秒更新一次。

训练分三个阶段。先训练世界动作模型，再训练 CRAC，最后固定 CRAC，把 SIM 和世界动作模型一起训练。训练 SIM 时，按时间顺序回放录下来的触觉，每一步去噪只用那个时刻已经能拿到的观测。

再说数据集 TouchAtlas。它有 32081 条轨迹，覆盖 105 个任务、26 种接触行为，每条都同步记录了语言指令、摄像头画面、两个指尖的触觉和机器人动作。

作者认为，光堆任务数和轨迹数，不等于触觉多样。所以他们刻意在三个维度上做变化。同一个任务里，变换用力和接触方式，甚至故意打滑。不同任务之间，覆盖共同的接触行为，比如按压，就包括按按钮、盖章和订书。结果上，也保留了纠错后成功、部分成功和失败的轨迹。

数据是在 xArm7 机械臂上，用 VR 遥操作采集的，夹爪两个指头上都装了 Xense 触觉传感器。

### 实验和效果

实验全在真机上做，8 个任务，包括装齿轮、削黄瓜、擦花瓶、插 USB、毛笔写字和把瓶子扶正。每个方法每个任务测 20 次，换算成 100 分制，削黄瓜、擦花瓶和写字按完成进度打分，其余按成功率。

基线有 8 个，包括 Pi 0.5，加了触觉的 Pi 0.5，RDP，T-Rex，还有 Dream-Tac 和 N0-TWAM。论文说，所有方法用同一批下游演示数据。

结果在表 2。TouchCompass 8 个任务平均 73.75 分，最强的基线 N0-TWAM 是 50.75，高出 23 分。8 个任务里，有 7 个是它最高。

和每个任务上最好的基线比，差距最大的是装齿轮，85 比 50。唯一没拿第一的是把瓶子扶正，TouchCompass 是 60，N0-TWAM 是 65。

如果先在 TouchAtlas 全部 105 个任务上预训练，平均分从 73.75 提到 79.75，7 个任务提高，装齿轮略降。

作者还做了统计检验。平均提升 23 分，95% 置信区间是 14.25 到 31.75，整个在零以上。但落到单个任务，多重比较校正以后，只有装齿轮、削黄瓜和毛笔写字三项显著。

消融实验在表 3，这部分更能说明问题。单独加 CRAC，四个任务的平均分只提高 1 分。在流式 SIM 的基础上再加 CRAC，提高 13.75 分，到 70.50。

更有意思的是，如果交互状态只在开始生成时算一次、之后不更新，平均分反而降到 37.25，比两个模块都不加还低。作者推测，过时的接触信息会把后面的去噪带偏。

会不会只是因为多训练了一个阶段？作者训练了一个步数、数据都一样，但没有 SIM 的对照版本，平均 43 分，完整模型高出 27.5 分。

SIM 还让动作更连贯。两段动作交接处的位置跳变，从 5.391 毫米降到 1.079 毫米，触觉预测的误差也降了 24.2%。

另外，去掉对未来触觉的预测，或者把实际触觉换成全零，四项平均都会从 70.50 掉到 34.25 和 35.50。

抗干扰方面，装齿轮时，作者在齿轮刚碰到底板的时候把底板转一个角度。擦花瓶时，中途把桌子升高或降低。这种扰动下，TouchCompass 在两个任务上分别比最强基线高 35 分和 33 分，不过绝对分数不高，装齿轮是 50 分。

这张图是一个具体例子。底板被转动后，两个版本一开始都靠 CRAC 做了调整。但没有 SIM 的版本，下一段动作还按之前的接触去预测，结果没对准，失败了。有 SIM 的版本，调整延续到了下一段。

数据方面，训练 SIM 时，如果把纠错后成功的演示换成普通的成功演示，扰动下的分数，装齿轮少 5 分，擦花瓶少 23 分。

### 和以前方法的对比

回到和以前方法的区别。RDP、T-Rex 这类方法，触觉只在执行层做修正。Dream-Tac、N0-TWAM 能预测触觉，但生成中不接收新的触觉。TouchCompass 把两边接了起来。

我的判断是，这篇最有价值的地方，不是平均分高了 23 分，而是那组消融。只修正、不改预测几乎没用，交互状态不更新甚至有害，说明触觉什么时候进入预测过程，本身就是关键。

我的判断是，也要看到这个对比的边界。最强基线 N0-TWAM 在把瓶子扶正上仍然更好，而单个任务层面，8 项里只有 3 项的差异在统计上站得住。

### 局限

论文没有单独写局限，但从实验设置可以看出几个边界。

第一，所有实验都在同一套硬件上，一台 xArm7 机械臂加一个两指夹爪，没有测灵巧手，也没有换别的机器人。

第二，规模有限。8 个任务，每个测 20 次，扰动测试只做了两个任务。作者也说明，置信区间不包括多次训练之间的波动。

第三，算力。生成一段动作大约要 1 秒，用的是 A100，主训练阶段用了 32 块 A100。

第四，论文附录说，完整的 TouchAtlas 数据集会在论文发表时公开。

### 未来方向

论文的结论部分，没有专门讨论下一步。

我的判断是，最值得看的有两件事。一是这套流式调制，能不能搬到灵巧手和别的机器人上。二是 TouchAtlas 公开以后，别的团队用它预训练，能不能复现大约 6 分的提升。

我的判断是，这篇给了一个可借鉴的思路。分段生成动作有反应延迟，与其只在执行时打补丁，不如让感知信号在生成过程中持续进来，这不一定只适用于触觉。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Beihang University, the National University of Singapore, Fudan University and several other groups. It's called Touch in the Loop.

The question it takes on: when a robot does fiddly contact work, inserting, wiping, peeling, how should it use the touch sensors in its fingertips? Not just to nudge the motion it's already making, but to shape the motion it plans next.

There are two pieces here: a large visuo-tactile dataset called TouchAtlas, and a model called TouchCompass.

### Problem

Some background. In contact-rich manipulation, like seating a gear or plugging in a USB stick, success often hinges on tiny changes in contact.

The paper's example: a gear that looks perfectly aligned is actually tilted a little, so it catches on the way down. A camera has a hard time seeing that. A fingertip tactile sensor can feel it.

Most robot policies today generate a short sequence of actions at a time, called an action chunk, execute it, then move on to the next one. The trouble is that once a chunk has been generated, whatever happens to the contact while it runs is invisible to the model that generated it.

### Prior work

The authors sort earlier uses of touch into two camps. The first is tactile-conditioned policies: touch is an input, the policy outputs a chunk, and the chunk is executed open-loop, so contact changes during execution go unnoticed.

The second is high-frequency tactile feedback, where live touch corrects the current chunk while it executes. RDP, for example, pairs a slow diffusion policy with fast tactile feedback.

But that loop, the authors point out, stops at execution. Live touch only makes local tweaks to actions that were already predicted, and the predictor never learns how contact is evolving or that its outputs were changed.

There's also a line of work on world action models, or WAMs, which predict future frames and actions together. Some already predict touch as well, such as Dream-Tac and N0-TWAM, but each prediction is conditioned only on what was observed before generation started, so touch that arrives mid-generation is wasted.

This figure lines up the three approaches, with timelines underneath showing how live touch relates to chunk generation.

### Key idea

The core idea of TouchCompass is to close the loop at both levels, execution and prediction.

Concretely, while the robot executes the current chunk, live touch corrects the current actions and, at the same time, streams into the generation of the next chunk that's already under way. So by the time the next chunk is produced, it already knows how the contact has been changing.

To make that work, touch is used at three timescales: a slow one, a fast one, and one in between.

### Method

Here's the overall architecture.

The slow layer is a visuo-tactile world action model. Given a language instruction and the history of frames, touch and actions, it jointly predicts future frames, future touch, and the next chunk of actions.

The backbone is a Mixture-of-Transformers with three expert branches, for vision, touch and action. Attention is asymmetric: vision only attends to vision, while touch and action can attend to all three. Generation uses flow matching, which, like diffusion, turns noise into a clean sample step by step.

The vision branch is initialized from Wan2.2 TI2V-5B, a video generation model, and each of the three branches has thirty Transformer layers.

The fast layer is called CRAC, contact-reactive action correction. It compares the touch the robot actually feels with the touch the model predicted, adds the robot's own state, and outputs an action correction plus a gate that decides how much of that correction to apply.

The predicted touch works as a reference: if the plan goes as expected, this is what the fingertips should feel. When reality differs, that's the cue to correct.

The middle layer is called SIM, streaming interaction modulation. It gathers the last few steps of observed touch, predicted touch, robot state and the corrections CRAC just made, and feeds them to a GRU, a kind of recurrent network, that keeps updating what the paper calls the Interaction State.

The key part is that this Interaction State is injected into the touch and action branches through cross-attention while the next chunk is being denoised, with no need to restart generation. Each denoising step uses the latest state available at that moment.

Here's the timing. The robot runs at fifteen steps per second, and a chunk is eighteen actions, so one point two seconds. Generating the next chunk takes about one second, with five denoising steps on one A100 GPU. Touch comes in at thirty frames per second, CRAC updates its correction every thirty-three milliseconds, and SIM updates every four frames, about every hundred and thirty-three milliseconds.

Training happens in three stages. First the world action model, then CRAC, and finally CRAC is frozen while SIM and the world action model are trained together. When SIM is trained, recorded touch is replayed in time order, and each denoising step only sees the observations that would have been available at that point.

Now the dataset, TouchAtlas. It has thirty-two thousand and eighty-one trajectories across a hundred and five tasks and twenty-six contact behaviors, each pairing a language instruction with synchronized camera frames, touch from both fingertips, and robot actions.

The authors argue that piling up more tasks and trajectories doesn't by itself make the touch data diverse. So they varied things deliberately along three axes. Within a task, operators changed how hard they pressed and how they made contact, and even caused slips on purpose. Across tasks, the set shares contact behaviors, so pressing, for instance, covers pushing a button, applying a stamp, and stapling paper. And outcomes vary: besides clean successes, it keeps recoveries, partial successes and failures.

The data was collected on an xArm7 arm through VR teleoperation, with Xense tactile sensors on both fingers of the gripper.

### Results

All experiments run on a real robot, across eight tasks: gear assembly, cucumber peeling, vase wiping, fruit grasping, USB insertion, brush writing, bottle uprighting and snap-fit assembly. Each method gets twenty trials per task, scored out of a hundred, with peeling, wiping and writing scored by progress and the rest by success rate.

There are eight baselines, including pi zero point five, pi zero point five with tactile input, RDP, T-Rex, and touch-aware world action models such as Dream-Tac and N0-TWAM. According to the paper, every method is trained on the same downstream demonstrations.

The results are in Table 2. TouchCompass averages seventy-three point seven five across the eight tasks, against fifty point seven five for the strongest baseline, N0-TWAM, a gap of twenty-three points. It has the top score on seven of the eight tasks.

Against the best baseline on each task, the biggest gap is gear assembly, eighty-five versus fifty. The one task it doesn't win is bottle uprighting, where it scores sixty and N0-TWAM scores sixty-five.

Pretraining on all hundred and five TouchAtlas tasks before the downstream training lifts the average from seventy-three point seven five to seventy-nine point seven five, improving seven of the eight tasks, with a slight drop on gear assembly.

The authors also ran significance tests. The twenty-three point average gain has a ninety-five percent confidence interval from fourteen point two five to thirty-one point seven five, entirely above zero. But per task, after correcting for multiple comparisons, only gear assembly, cucumber peeling and brush writing are significant.

The ablations in Table 3 tell you more. Adding CRAC alone lifts the four-task average by just one point. Adding CRAC on top of streaming SIM lifts it by thirteen point seven five, to seventy point five.

More interesting: if the Interaction State is computed once at the start of generation and then frozen, the average drops to thirty-seven point two five, below the version with neither module. The authors suggest stale contact information may steer the later denoising steps the wrong way.

The authors also address an obvious worry, that the gain just comes from an extra training stage. They trained a control with the same steps and data but no SIM, which averages forty-three, and the full model beats it by twenty-seven and a half points.

SIM also makes motion smoother. The position jump where one chunk hands off to the next falls from about five point four millimeters to about one point one, RMS jerk drops by eighty-six and a half percent, and tactile prediction error drops by twenty-four percent.

And removing future-touch prediction, or zeroing out the observed touch input, drops the four-task average from seventy point five to the mid-thirties, thirty-four point two five and thirty-five point five respectively.

For robustness, the authors rotate the gear's base plate just as the gear first touches it. For the vase, they raise or lower the table halfway through wiping. Under these contact perturbations, TouchCompass beats the strongest baseline by thirty-five points on gears and thirty-three on the vase, though the absolute numbers are modest, fifty on gear assembly.

This figure shows one such trial. After the plate is rotated, both versions first adjust through CRAC. But without SIM, the next chunk keeps the insertion motion predicted from earlier contact, the gear ends up misaligned, and the trial fails. With SIM, the adjustment carries across the chunk boundary.

On data, swapping the recovery demonstrations used to train SIM for ordinary successful ones costs five points on gears and twenty-three on the vase under perturbation.

### Comparison

So how does this differ from prior work? Methods like RDP and T-Rex use touch only to correct execution. World action models like Dream-Tac and N0-TWAM predict touch but don't take in new touch during generation. TouchCompass connects the two, streaming live touch and the corrections it triggered into the generation of the next chunk.

My read is that the most valuable part isn't the twenty-three point average. It's the ablation: correcting without updating the prediction barely helps, and a frozen Interaction State actually hurts, which says that when touch enters the prediction process matters in its own right.

My read is also that the comparison has edges. The strongest baseline, N0-TWAM, still does better on bottle uprighting, and per task only three of the eight differences hold up statistically.

### Limitations

The paper has no dedicated limitations section, but the setup shows several boundaries.

First, every experiment uses one hardware setup, an xArm7 arm with a two-finger gripper. No dexterous hands, no other robots.

Second, the scale is limited. Eight tasks, twenty trials each, and perturbation and generalization tests on only two of them, gear assembly and vase wiping. The authors also note that their confidence intervals cover evaluation uncertainty only, not variation across training runs.

Third, compute. Generating a chunk takes about a second on an A100, and the main training stage used thirty-two A100s.

Fourth, according to the appendix, the full TouchAtlas dataset will be released when the paper is published.

### Future work

The paper's conclusion doesn't lay out next steps.

My read is that two things are worth watching. One, whether this streaming modulation carries over to dexterous hands and other robots. Two, once TouchAtlas is public, whether other groups can reproduce the roughly six-point gain from pretraining on it.

My read is that the paper offers a transferable idea. Generating actions in chunks always adds reaction lag, and rather than only patching things at execution, you can let sensing flow into generation while it's still running. There's no reason that has to be limited to touch.

That's today's Daily Frontier Papers. The paper is linked in the description.

