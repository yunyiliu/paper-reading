# Improving Generalist Policies via Contrastive Flow at Test-Time

**机器人看对了手却没跟上**

- 论文 Paper: [arXiv 2612.27445](https://arxiv.org/abs/2612.27445)
- 单位 Affiliation: UIUC、苹果、加州大学尔湾分校
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-29
- 视频 Videos: [YouTube 中文](https://youtu.be/1jothwW-xG4) · [YouTube English](https://youtu.be/hQFX74Etfp4) · [B站](https://www.bilibili.com/video/BV1WK2KzxELC)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇伊利诺伊大学厄巴纳-香槟分校、苹果和加州大学尔湾分校的论文，方法叫 ContrastFlow。它不重新训练，只在机器人执行任务的时候改一下动作的生成过程，就让成功率明显提高。

在四个真机任务上，同一个 π0.5 模型，用上它之后，每个任务的成功率都翻了一倍以上，比如插电源适配器，从 20% 提到 62.5%。

### 问题

先看论文开头这个例子。机器人学会了把黑碗放到盘子上，测试的时候，把盘子和旁边的小烤碗对调位置，指令一个字都不变。

结果机器人还是把碗送到了盘子原来的位置，也就是放到了小烤碗那里。它在重复训练时的动作，没有跟着眼前的画面走。

直觉上会觉得，它是没看见盘子挪了。但作者把模型的注意力画出来，发现注意力其实落在盘子的新位置上。也就是说，模型看对了，手却没跟上。

### 以前的方法

这类机器人模型叫 VLA，也就是视觉语言动作模型，看图像、读指令、直接输出动作。每换一个新场景就重新微调一次，不现实，所以有一批工作想在测试的时候做引导。

引导这个思路来自图像生成，最有名的叫 classifier-free guidance，简称 CFG。做法是让模型预测两次，一次带条件，一次不带，再把两者的差别放大。但机器人模型训练时，通常没有练过不带条件的那一次。

机器人这边也有几种做法。PCD 是把目标物体从画面里抹掉再对比，但要靠人或者检测器先指出物体。TAG 用一张不含目标的画面做参照，但要额外训练。

### 核心想法

ContrastFlow 的想法是，既然模型自己的注意力已经指出了关键区域，那就直接拿它来用。

把模型最关注的那部分画面遮住，让同一个模型再预测一次。遮住之后，它更看不到目标，就更依赖训练时的习惯。两次预测的差别，就是这些关键画面带来的影响，把它放大，动作就会更听画面的话。

### 方法

具体看这张图。这些模型生成动作用的是 flow matching，简单说，就是从一团随机噪声出发，每一步预测一个速度，沿着速度一步步走到最终的动作。

ContrastFlow 在每个引导步算两个速度，一个看完整画面，一个看遮住关键区域的画面。然后把两者的差乘上一个引导强度，加到原来的速度上。模型参数全程冻结。

遮哪里，看的是指令里的文字对画面各个小块的注意力。每次重新规划动作的时候，这张注意力图都会更新，所以抓碗的时候遮的是碗，运送的时候遮的就是盘子。

这里有个细节。有些画面小块，不管什么场景注意力都特别高，这叫 attention sink，和任务没关系。作者先把它们过滤掉，再排序，遮住最靠前的那一部分，π0.5 在仿真里遮 15%，在真机上遮 10%。

### 实验和效果

先看仿真，表 1。RoboLab-120 有 120 个模型没见过的任务，π0.5 的成功率从 27.1% 提到 33.7%。越难的任务提升越多，简单任务提升 4.9 个百分点，复杂任务提升 11.8 个百分点。

LIBERO-PRO 专门把物体位置对调，考的就是会不会死记硬背，π0.5 从 26.9% 提到 33.1%。

换成另一类模型，也就是会同时预测未来视频和动作的 Cosmos3，两个基准分别提高了 4.0 和 4.8 个百分点。

再看真机。四个任务都要求精细对准，把线缆卡进线槽，把适配器换个插座插进去，把试管放进离心机，还有转动滴定管的阀门。

π0.5 加上 ContrastFlow，线缆从 25% 提到 75%，适配器从 20% 提到 62.5%，离心机从 25% 提到 60%，滴定从 11.7% 提到 50%。

最说明问题的是线缆任务里，线槽挪到训练时没见过的位置，原模型成功率是 0，加上之后是 70%。

作者又换了四个模型，覆盖三种架构，在线缆和适配器两个任务上全部有提升，幅度在 20 到 43 个百分点之间。

那它为什么有效？第一个证据是换着遮，在 LIBERO-PRO 上做的。同样遮 15%，如果随机遮，成功率是 27.4%，遮最不受关注的区域是 25.0%，都和原模型的 26.9% 差不多，或者更低。只有遮住关注的区域，才到 33.1%。

第二个证据看这张图，洋红色是引导后的动作计划。和原模型相比，计划更靠近目标，也更集中，作者测出来，抓手终点的方差减少了大约 49%，偏差的平方减少了大约 9%。

不过，光让动作变集中是不够的。作者试过直接把原模型的计划往平均值上收缩，成功率反而从 27.1% 掉到 24.3%。

### 和以前方法的对比

和其他引导方法比，都用 π0.5。RoboLab-120 上，ContrastFlow 是 33.7%，第二名 CAG 是 31.7%，在复杂任务那一档，两者打平，都是 25.3%。

LIBERO-PRO 上，最好的对手 PCD 是 28.4%，ContrastFlow 是 33.1%。要说明的是，TAG 本来需要额外训练，在 RoboLab-120 上，作者因为算力不够，没有给它做这一步。

真机上，四个任务的总成绩都是 ContrastFlow 最高。离它最近的一次，是线缆任务上的 PCD，63.8% 对 75%。但拆开看，不是每种摆放都赢，比如小角度旋转那一种，TAG 是 80%，ContrastFlow 是 60%。

速度上，论文报告它的延迟和原模型接近，TAG 更慢，PCD 要慢好几倍。原因是真机上直接用上一次规划的注意力图来遮，两次预测可以并成一批跑，作者还专门写了一个 GPU 算子来读注意力。

我的判断是，它最实用的地方，是把提升成功率这件事，从重新采数据、重新训练，变成了推理时多算一次，对已经部署的模型，尝试成本很低。

### 局限

论文没有专门写局限，这几点是从它自己的数据里看出来的。

第一，它依赖注意力看对地方。作者分析了 π0.5 在 RoboLab 上失败的案例，在两个阶段都能观察到的那些里，有 66.2% 是抓取和运送两个阶段都看对了，剩下大约三分之一，至少有一个阶段没看对，而这个方法用的正是这张注意力图。

第二，绝对成功率还不高。两个仿真基准上，π0.5 加上它也只有三成多，LIBERO-PRO 的长任务只有 11.8%，Cosmos3 在长任务上只提高了 0.4 个百分点。

第三，参数不是一套通吃。Cosmos3 在两个基准上，遮挡比例分别是 30% 和 5%，引导强度也不一样。不过作者也拿 π0.5 在 LIBERO-PRO 的 22 个任务上测过，去掉了原模型几乎不成功的那些任务，在比较宽的参数范围里，都比不用引导要好。

第四，真机规模有限，π0.5 的对比里，每个任务每种方法是 40 到 80 次试验。滴定任务的成功，指的是抓稳阀门并且放出液体，如果再要求液面误差不超过 1 毫升，50% 就变成 38.3%。

### 未来方向

论文也没有单独列未来工作。它给出的结论是，模型自己的注意力，就是一个现成的信号，可以用来让动作跟着画面走。

我的判断是，更值得琢磨的是背后那个发现，模型看对了，手没跟上。如果这在更多模型上成立，那下一步除了测试时补救，也该在训练里就把看到的和做出来的绑紧。

我的判断是，还要看两件事，一是换到更长、更乱的任务里，注意力还准不准，二是参数能不能自动选，不用每个模型、每个场景再试一遍。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from the University of Illinois Urbana-Champaign, Apple, and UC Irvine. The method is called ContrastFlow, and it makes robot policies noticeably more successful without retraining them, just by changing how actions are generated at run time.

On four real-robot tasks, the same pi zero point five model more than doubles its success rate on every one. Moving a power adapter to a new outlet, for instance, goes from twenty percent to sixty-two point five.

### Problem

Start with the paper's opening example. A robot has learned to put a black bowl on a plate. At test time, you swap the plate with a small ramekin next to it, and you don't change a word of the instruction.

The robot carries the bowl to where the plate used to be, and that's where the ramekin now sits. It's replaying what suited the training scene instead of following what's in front of it.

The obvious guess is that it never noticed the plate had moved. But when the authors plot the model's attention, it's sitting right on the plate's new location. The model looked in the right place. The hand just didn't follow.

### Prior work

These models are called VLAs, vision-language-action models: images and an instruction go in, robot actions come out. Finetuning on every new scene isn't practical, so a line of work tries to steer the model at test time instead.

That idea, guidance, comes from image generation. The best-known version is classifier-free guidance, or CFG: predict once with the condition, once without, and amplify the difference. The trouble is that robot policies usually aren't trained to make that second, unconditional prediction.

Robotics has its own variants. PCD erases the target object from the image and contrasts the two, but a person or a detector has to point the object out first. TAG contrasts against a reference image without the target, but it needs extra training.

### Key idea

ContrastFlow's idea is that the model's own attention already marks the region that matters. So use that.

Hide the parts of the image the model attends to most, and have the same model predict again. With the target hidden, it leans harder on its training habits. The gap between the two predictions is what that visual evidence contributed. Amplify the gap, and the action listens more closely to the image.

### Method

Here's the picture. These policies generate actions with flow matching. Roughly, you start from random noise, predict a velocity at each step, and follow it until you arrive at an action.

At each guided step, ContrastFlow computes two velocities, one from the full image and one from the masked image. It takes the difference, scales it by a guidance strength, and adds it to the original velocity. The model's weights stay frozen throughout.

What gets masked depends on how strongly the words of the instruction attend to each patch of the image. That map is refreshed every time the robot replans, so the mask covers the bowl during the grasp, and the plate during transport.

One detail matters here. Some image patches draw heavy attention in every scene, whatever the task. They're called attention sinks. The authors filter those out first, then rank the rest and mask the top slice: fifteen percent for pi zero point five in simulation, ten percent on the real robot.

### Results

Simulation first, in Table 1. RoboLab-120 has one hundred and twenty tasks the model has never seen, and pi zero point five goes from twenty-seven point one percent to thirty-three point seven. Harder tasks gain more: four point nine points on simple ones, eleven point eight on complex ones.

LIBERO-PRO swaps object positions on purpose, to catch models that memorize. There, pi zero point five goes from twenty-six point nine to thirty-three point one.

It also works on a different kind of model, Cosmos3, which predicts future video and actions together. The gains are four point zero and four point eight points on the two benchmarks.

Now the real robot. All four tasks need fine alignment: seating a cable in a channel, plugging an adapter into a different outlet, loading a tube into a centrifuge, and turning the valve on a burette.

With ContrastFlow, pi zero point five goes from twenty-five to seventy-five percent on the cable, twenty to sixty-two point five on the adapter, twenty-five to sixty on the centrifuge, and eleven point seven to fifty on the burette.

The most telling case is the cable task with the channel moved to positions that weren't in the training data. The original model scores zero. With ContrastFlow, it's seventy percent.

The authors then try four more models, covering three architectures, on the cable and adapter tasks. Every one improves, by twenty to forty-three points.

So why does it work? The first piece of evidence comes from changing what gets masked, on LIBERO-PRO. Keep the size at fifteen percent but pick patches at random, and success is twenty-seven point four. Mask the least attended patches, and it's twenty-five. The original model gets twenty-six point nine, so neither really helps. Only masking the attended regions reaches thirty-three point one.

The second is in this figure, where magenta marks the guided action plans. Compared with the original model, they sit closer to the target and bunch together more tightly. The authors measure about forty-nine percent less variance in where the gripper ends up, and about nine percent less squared bias.

But tighter plans alone aren't enough. When the authors simply shrink the original model's plans toward their average, success drops, from twenty-seven point one to twenty-four point three.

### Comparison

Against other guidance methods, all on pi zero point five: on RoboLab-120, ContrastFlow scores thirty-three point seven, and the runner-up, CAG, gets thirty-one point seven. On the complex tasks, the two tie at twenty-five point three.

On LIBERO-PRO, the best rival is PCD at twenty-eight point four, against thirty-three point one. One caveat: TAG is supposed to get extra training, and on RoboLab-120 the authors skipped that step because it exceeded their compute budget.

On the real robot, ContrastFlow has the best overall score on all four tasks. The closest anyone gets is PCD on the cable, sixty-three point eight against seventy-five. It doesn't win every setup, though. On the small-rotation cable pose, TAG scores eighty and ContrastFlow sixty.

On speed, the paper reports latency close to the original model, with TAG slower and PCD slower by several times. On the real robot, the mask reuses attention from the previous planning step, so both predictions run in one batch. The authors also wrote a custom GPU kernel to read out the attention.

My read is that the practical appeal is where the cost lands. Instead of collecting more data and retraining, you pay for one extra prediction at inference, which makes it cheap to try on a model you've already deployed.

### Limitations

The paper has no limitations section. These points come from its own data.

First, the method depends on attention being in the right place. The authors looked at failed RoboLab runs of pi zero point five where both phases could be observed. In sixty-six point two percent, attention was on target during both the grasp and the transport. In the remaining third or so, it missed in at least one phase, and that same attention map is what ContrastFlow relies on.

Second, absolute success is still low. On both simulation benchmarks, pi zero point five with ContrastFlow only reaches the low thirties. On LIBERO-PRO's long tasks it's eleven point eight, and Cosmos3 gains just zero point four points there.

Third, one setting doesn't fit everything. For Cosmos3, the masked share is thirty percent on one benchmark and five percent on the other, and the guidance strength changes too. That said, on twenty-two LIBERO-PRO tasks, leaving out the ones where the original model almost never succeeds, the authors show guided pi zero point five beating the unguided version across a fairly wide range of settings.

Fourth, the real-robot tests are modest: in the pi zero point five comparison, forty to eighty trials per task for each method. And success on the burette task means holding the valve and dispensing liquid. Also require the level to land within one milliliter, and fifty percent becomes thirty-eight point three.

### Future work

There's no future-work section either. The paper's closing point is that a policy's own attention is a readily available signal for tying its actions to what it sees.

My read is that the finding underneath is worth more thought than the trick itself: the model looks at the right thing, and the hand doesn't follow. If that holds for more models, the next step isn't only to patch it at test time, but to tie seeing and doing together during training.

My read is that two things are worth watching. Does attention stay accurate in longer, messier tasks? And can the settings be chosen automatically, instead of being tried again for each model and each scene?

That's today's Daily Frontier Papers. The paper is linked in the description.

