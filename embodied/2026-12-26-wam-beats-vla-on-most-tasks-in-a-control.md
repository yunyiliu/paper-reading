# WAM Beats VLA on Most Tasks in a Controlled Comparison

**预测未来画面机器人学得更好**

- 论文 Paper: [arXiv 2612.41454](https://arxiv.org/abs/2612.41454)
- 单位 Affiliation: 北京大学 · 南方科技大学 · 新加坡国立大学
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-26
- 视频 Videos: [YouTube 中文](https://youtu.be/Ma85gRtSgPA) · [YouTube English](https://youtu.be/EWWhW9XNdtk) · [B站](https://www.bilibili.com/video/BV1AeSEziEaw)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇北京大学、南方科技大学和新加坡国立大学的论文，标题很直接，在一个受控对比里，WAM 在大多数任务上赢了 VLA。

它要回答的问题是，教机器人干活，到底是从看图理解语言的模型出发更好，还是从生成视频的模型出发更好。

### 问题

先解释两个词。VLA，视觉语言动作模型，是拿一个多模态大模型当底座，靠它理解画面和指令，再输出机器人动作。WAM，世界动作模型，底座换成视频生成模型，它本来学的是预测画面接下来会怎么变。

两派的代表性系统现在都在用同一种动作模块，叫 flow matching 动作专家，可以理解成一个从随机噪声一步步还原出动作的小网络。问题是，大家比较的往往是完整系统，底座不同，动作模块不同，机器人预训练和机器人数据也不同，谁赢了，都说不清是哪一部分的功劳。

### 以前的方法

以前也有人比过。有工作在真机上用相同的训练数据比较两派，也有工作专门比两派在扰动下谁更稳。

WAM 这边，这篇论文沿用的是 Fast-WAM 的做法。Fast-WAM 训练时让模型预测未来画面，推理时不生成视频，只出动作，作者选它，是因为它在成功率和推理延迟之间比较平衡。同一系列里还有两种变体，一种先生成未来视频再出动作，一种视频和动作一起生成。

### 核心想法

这篇论文的想法很朴素，就是把能控制的变量全部控制住。两个底座规模相当，一个是 Qwen3-VL 8B，一个是视频模型 Wan2.2 5B，外加一个冻结的 5.7B 文本编码器 UMT5，两个底座都没有额外做机器人预训练。

两边各接一个结构完全相同、参数约 6.38 亿、从随机初始化开始训练的动作专家，再用同样的机器人示范数据、同样的训练日程、同样的数值精度和评测协议。得到的两个策略，作者叫 Q-VLA 和 W-WAM。

关键一点，W-WAM 只在训练时预测未来画面，推理时和 Q-VLA 一样，只根据当前画面、指令和机器人状态，直接输出动作。所以两边推理时做的事情是一样的。

### 方法

具体结构。动作专家有 30 层，每一层都通过注意力，去读底座对应那一层的信息。Wan 正好 30 层，一一对应。Qwen3-VL 有 36 层语言层，默认接中间的第 4 到第 33 层，作者还试了整体往前挪和往后挪的两个版本，叫 F30 和 L30。

动作专家每次输出一个 32 步的动作块，推理时从高斯噪声出发，走 10 步，就还原出一段动作。

除了底座本身，两边最关键的区别在训练目标。Q-VLA 只用动作损失。W-WAM 在动作损失之外，再加一个视频损失，让模型预测后面几帧画面。这个视频损失，作者叫视频联合训练，后面会看到，它才是关键。

### 实验和效果

评测分三块。仿真里用 LIBERO、RoboTwin 和 RoboCasa 三个标准基准，一共 114 个任务。再用 LIBERO-Plus 和 LIBERO-Pro 测扰动，比如换背景、换相机角度、改写指令。最后在一台 Franka 机械臂上做 4 个真机任务。

先看标准基准。W-WAM 在三个基准上的总成功率都更高。LIBERO 上是 97.30 对 96.25，RoboTwin 上是 91.91 对 89.06，RoboCasa 上是 60.25 对 57.25。

差距不算大，而且分布不均。LIBERO 上 1.05 个点的领先，大部分来自长流程任务，95.80 对 91.20，其余三组差距都不超过 0.6 个点。按单个任务算，114 个任务里，W-WAM 赢 62 个，平 20 个，输 32 个。

到了扰动测试，差距拉大了。不做任何额外训练，直接拿 LIBERO 上训练好的模型去测，领先从 1.05 个点，扩大到 LIBERO-Plus 上的 6.43 个点，和 LIBERO-Pro 上的 9.08 个点。40 个任务里，W-WAM 在 Plus 上赢 29 个，在 Pro 上赢 32 个。

但细看，Plus 上的领先几乎全部来自一类扰动，就是改写指令。这一类 W-WAM 是 88.87，Q-VLA 只有 44.70。反过来，换背景这一类，W-WAM 只有 39.41，Q-VLA 是 79.37。两派的软肋，完全不在一个地方。

真机实验，在 Franka 机械臂上做翻支架、把果蔬放进篮子、叠方块和插圆柱 4 个任务，每个任务每个策略做 25 次。100 次里，W-WAM 成功 78 次，Q-VLA 成功 72 次，两边各赢两个任务。

加入干扰物之后，差距更明显。在 120 次带干扰物的试验里，W-WAM 完成 48 次，Q-VLA 完成 32 次，也就是百分之 40 对百分之 26.67，三种干扰类型下，W-WAM 的抓取率和完成率都更高。

速度方面，W-WAM 每个动作块推理要 80.06 毫秒，Q-VLA 是 63.64 毫秒。不过算整个任务的完成时间，两边各快两个任务，W-WAM 在其中两个任务上需要的推理次数更少。

那 WAM 的优势到底从哪来。作者做了一个关键的消融，只把 W-WAM 的视频损失去掉，其余不变。结果在六组设置里，没有视频损失的 W-WAM 全部输给 Q-VLA。加回视频损失，成功率提高 10.65 到 16 个点，六组全部反超。

作者的结论是，光有一个预训练好的视频底座，解释不了 WAM 的优势。而且去掉视频损失前后，推理延迟几乎一样，83.11 和 83.25 毫秒，因为推理时本来就不生成视频。

数据量的影响也很有意思。RoboCasa 上，作者固定总训练量，数据翻倍，轮数就减半。从 2 倍数据到 4 倍数据，W-WAM 从 60.25 涨到 64.92，Q-VLA 反而从 57.25 掉到 51.50。到 5 倍数据，W-WAM 领先 4 倍数据时表现最好的 VLA 变体 L30，差距达到 11.17 个点。

LIBERO-Plus 上，作者加入了覆盖背景、相机视角和传感器噪声变化的示范数据。只多 25% 的数据，W-WAM 换背景这一项就从 39.41 涨到 93.68，反超 Q-VLA 的 88.75。数据翻倍时，W-WAM 总成功率 87.79，Q-VLA 是 75.25，七类扰动 W-WAM 全部领先。

### 和以前方法的对比

再和 Fast-WAM 那种更重的做法比。Joint 变体让动作在训练和推理时都能看到未来视频，在六组设置里，它都比标准 W-WAM 更好，多 0.5 到 4.67 个点。但代价是推理时要现场生成视频，每个动作块 399.91 毫秒，是标准 W-WAM 的 4.8 倍。

还要看外部参照。作者把现成的 π0.5 也拿来测了，它带着自己原生的预训练和输入适配。真机上，π0.5 成功 93 次，明显高于 W-WAM 的 78 次。LIBERO-Plus 上，π0.5 总成功率 84.68，也高于 W-WAM 的 71.05。

我的判断是，这篇论文最大的价值，是把一个常被混在一起的问题拆开了。结论不是视频底座天生更强，而是训练时用预测未来画面当监督信号，才让这个视频底座在同等条件下学得更好，推理时也不用生成视频。

我的判断是，也要看到差距。在这套没有机器人预训练的受控设置里，W-WAM 赢了，但它离带预训练的 π0.5 还有明显距离。而且只比了一对底座，换成别的视觉语言模型和视频模型，结论是否成立，还需要更多验证。

### 局限

论文没有单独写局限这一节，下面几条来自论文自己报告的结果。第一，W-WAM 不是全面占优。原始数据下，它在换背景这类扰动上明显不如 Q-VLA，而且在 LIBERO 的 40 个任务里，它赢的其实不到一半，16 赢，12 平，12 输。

第二，真机上两种策略都在选对目标和精确放置上吃力。旁边有其他训练任务里的物体时，两边的抓取率和完成率都是最低的。

第三，作者试过两种改动作专家的办法，一是用视频模型的权重来初始化，二是让动作专家直接对文本和机器人状态做交叉注意力，都没有带来稳定的提升。

### 未来方向

论文也没有单列未来方向，但结果里有两条线索。一是数据，示范越多越多样，W-WAM 涨得越多，而且在 LIBERO-Plus 上，多加数据比在小数据上多训几轮更有效。

二是延迟和成功率的取舍。让动作看到未来视频，成功率还能往上走，但推理成本高很多。我的判断是，怎么用更低的成本拿到这部分收益，会是下一步的重点。

我的判断是，对做机器人策略的团队，这篇给了一个成本不高的实验方向。如果你本来就用 flow matching 动作专家，可以试试换成视频底座，训练时加一个预测未来画面的损失，推理时不用生成视频，论文也给出了代码地址。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Peking University, the Southern University of Science and Technology, and the National University of Singapore, and its title gives away the result: in a controlled comparison, WAM beats VLA on most tasks.

The question underneath is a practical one. If you want to teach a robot to act, should you start from a model that understands images and language, or from a model that generates video?

### Problem

Two terms first. A VLA, or vision-language-action model, takes a multimodal language model as its backbone, uses it to understand the scene and the instruction, and outputs robot actions. A WAM, or world action model, swaps that backbone for a video generation model, one that was trained to predict how a scene will change next.

Representative systems in both camps now use the same kind of action module, a flow-matching action expert, which you can think of as a small network that turns random noise, step by step, into actions. The trouble is that people compare complete systems. The backbones differ, the action modules differ, the robot pretraining and the robot data differ, so when one wins, nobody can say which part deserves the credit.

### Prior work

There have been comparisons before. Some work compares the two camps on physical robots with matched training data, and other studies compare how robust each one is under perturbations.

On the WAM side, this paper adopts the Fast-WAM design. Fast-WAM predicts future frames during training but skips video generation at inference and outputs only actions, and the authors chose it for its balance between task success and latency. The same family has two other variants: one predicts future video before generating actions, and one generates both together.

### Key idea

The idea here is simple: control everything you can. The two backbones are of comparable scale, Qwen3-VL at eight billion parameters, and the video model Wan2.2 at five billion, plus a frozen five point seven billion parameter UMT5 text encoder, and neither gets any extra robot pretraining.

Each backbone gets an action expert of identical design, about six hundred thirty-eight million parameters, trained from a random start, with the same robot demonstrations, the same training schedule, the same numerical precision and the same evaluation protocol. The authors call the two resulting policies Q-VLA and W-WAM.

The crucial detail is that W-WAM predicts future frames only during training. At inference, just like Q-VLA, it goes straight from the current image, the instruction and the robot state to actions, so both do the same work at test time.

### Method

Here's the structure. The action expert has thirty layers, and each one reads the matching backbone layer through attention. Wan has exactly thirty layers, so they pair one to one. Qwen3-VL has thirty-six language layers, and by default the expert connects to the middle thirty, layers four through thirty-three, with two variants called F30 and L30 that shift the window earlier or later.

The expert outputs a chunk of thirty-two actions at a time, and at inference it starts from Gaussian noise and takes ten steps to produce that chunk.

Beyond the backbones themselves, the key difference is the training objective. Q-VLA learns from an action loss alone. W-WAM adds a video loss on top, asking the model to predict the next few frames. The authors call this video co-training, and as we'll see, it's what matters.

### Results

The evaluation has three parts. In simulation there are three standard benchmarks, LIBERO, RoboTwin and RoboCasa, one hundred fourteen tasks in all. Then LIBERO-Plus and LIBERO-Pro test perturbations, like changed backgrounds, camera angles or reworded instructions. Finally there are four real tasks on a Franka robot arm.

Start with the standard benchmarks. W-WAM has higher overall success on all three: ninety-seven point three versus ninety-six point two five on LIBERO, ninety-one point nine one versus eighty-nine point zero six on RoboTwin, and sixty point two five versus fifty-seven point two five on RoboCasa.

Those gaps are modest, and uneven. Most of the one point zero five point lead on LIBERO comes from long-horizon tasks, ninety-five point eight versus ninety-one point two, while the other three suites differ by at most zero point six points. Counted task by task, out of one hundred fourteen, W-WAM wins sixty-two, ties twenty and loses thirty-two.

Under perturbations, the gap widens. With no extra training, testing the same LIBERO checkpoints, the lead grows from one point zero five points to six point four three on LIBERO-Plus and nine point zero eight on LIBERO-Pro. Out of forty tasks, W-WAM wins twenty-nine on Plus and thirty-two on Pro.

But look closer, and the lead on Plus comes almost entirely from one kind of perturbation: reworded instructions. There W-WAM scores eighty-eight point eight seven and Q-VLA only forty-four point seven. Flip to background changes, and W-WAM drops to thirty-nine point four one while Q-VLA holds seventy-nine point three seven. The two camps break in completely different places.

On the real robot, there are four tasks: flipping a stand, putting produce in a basket, stacking blocks, and inserting a cylinder, with twenty-five trials per task for each policy. Out of a hundred, W-WAM succeeds seventy-eight times and Q-VLA seventy-two, and each wins two of the four tasks.

Add distractor objects, and the gap gets clearer. Across a hundred twenty trials with distractors, W-WAM completes forty-eight and Q-VLA thirty-two, that's forty percent against twenty-six point six seven, and W-WAM has higher pickup and completion rates under all three distractor types.

On speed, W-WAM takes eighty point zero six milliseconds per action chunk, against sixty-three point six four for Q-VLA. But on total task time, each finishes faster on two tasks, and on the two where W-WAM is faster, it needs fewer inference requests.

So where does the WAM advantage come from? The key ablation removes only W-WAM's video loss and keeps everything else. Without it, W-WAM loses to Q-VLA in all six settings tested. Put the video loss back, and success rises by ten point six five to sixteen points, and W-WAM pulls ahead in all six.

The authors conclude that a pretrained video backbone alone doesn't explain the WAM advantage. And latency barely moves with or without the video loss, eighty-three point one one versus eighty-three point two five milliseconds, because no video is generated at inference either way.

Data scale tells an interesting story too. On RoboCasa, the authors fix the total training budget, so doubling the data halves the epochs. Going from two times to four times the data, W-WAM climbs from sixty point two five to sixty-four point nine two, while Q-VLA actually falls from fifty-seven point two five to fifty-one point five. At five times the data, W-WAM leads L30, the best VLA variant at four times, by eleven point one seven points.

On LIBERO-Plus, the authors add demonstrations covering background, camera viewpoint and sensor-noise changes. With just twenty-five percent more data, W-WAM's background score jumps from thirty-nine point four one to ninety-three point six eight, passing Q-VLA's eighty-eight point seven five. At double the data, W-WAM reaches eighty-seven point seven nine overall against seventy-five point two five, and it leads in all seven perturbation categories.

### Comparison

Now compare with the heavier Fast-WAM design. The Joint variant lets actions attend to future video during both training and inference, and it beats standard W-WAM in all six settings, by zero point five to four point six seven points. The price is generating video on the spot: three hundred ninety-nine point nine one milliseconds per action chunk, four point eight times the latency of standard W-WAM.

There's also an outside reference to keep in mind. The authors tested the released pi zero point five model, with its own native pretraining and input adapters. On the real robot, pi zero point five succeeds ninety-three times out of a hundred, well above W-WAM's seventy-eight. On LIBERO-Plus it scores eighty-four point six eight overall, also above W-WAM's seventy-one point zero five.

My read is that the main value of this paper is pulling apart a question that usually gets tangled. The finding isn't that video backbones are inherently better. It's that using future-frame prediction as a training signal is what lets this video backbone learn better under matched conditions, without generating any video at inference.

My read is also that the gap matters. W-WAM wins inside this controlled setup with no robot pretraining, but it's still clearly behind a pretrained model like pi zero point five. And this is one pair of backbones; whether the result holds for other vision-language and video models still needs testing.

### Limitations

The paper has no separate limitations section, so these come from its own reported results. First, W-WAM is not better across the board. With the original data, it's clearly worse than Q-VLA under background changes, and on LIBERO's forty tasks it actually wins fewer than half: sixteen wins, twelve ties, twelve losses.

Second, on the real robot both policies struggle with picking the right target and placing things precisely. When objects from other trained tasks are nearby, both hit their lowest pickup and completion rates.

Third, the authors tried two changes to the action expert, initializing it from the video model's weights, and letting it cross-attend directly to text and robot state, and neither consistently improved success.

### Future work

The paper doesn't list future work either, but its results point two ways. One is data: more and more varied demonstrations help W-WAM more, and on LIBERO-Plus, adding demonstrations beats training longer on a smaller set.

The other is the trade-off between latency and success. Letting actions see future video pushes success higher, but at a much higher inference cost. My read is that getting those gains more cheaply will be the next thing to watch.

My read for teams building robot policies: this is a cheap experiment to run. If you already use a flow-matching action expert, try a video backbone with a future-frame prediction loss during training, with no video generated at inference, and the paper lists a code repository.

That's today's Daily Frontier Papers. The paper is linked in the description.

