# Native-RUA: Learning to Use Robots Beyond Action Policies

**不吐动作写代码操控机器人**

- 论文 Paper: [arXiv 2612.28879](https://arxiv.org/abs/2612.28879)
- 单位 Affiliation: Riemann Dynamics、港中文、上海交大、清华、NTU
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-21
- 视频 Videos: [YouTube 中文](https://youtu.be/WOMS82S8qZU) · [YouTube English](https://youtu.be/Oz1tCiNtF7Y) · [B站](https://www.bilibili.com/video/BV1gXScz8EJs)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇 Riemann Dynamics 联合港中文、上海交大、清华等单位的论文，叫 Native-RUA，意思是，超越动作策略，学会使用机器人。

一句话说，他们把一个 9B 的开放权重视觉语言模型，训练成自己写 Python、一轮一轮操控机械臂的 Agent，只看彩色画面，不用深度相机，也不挂外部的分割和抓取模块。

论文报告，它在双臂基准 RoboDojo 上成功率 51.3%，在 RoboTwin 2.0 随机场景上 55.6%，在 LIBERO 系列三个基准上平均 84.4%。

### 问题

先说背景。机器人主流的基础模型有两类。VLA，视觉语言动作模型，看画面和指令，直接输出一小段动作。WAM，世界动作模型，输出动作的同时还预测未来的画面。

作者认为，这两类都是短程的动作策略，练熟的动作很流畅，但遇到没见过的多步骤任务、换了布局，或者中途失败要改计划，就不行了。

另一条路，是拿会推理的大模型直接操控机器人，论文叫它 Robot-use Agent，简称 RUA。但不给外部感知模块和手写技能的话，闭源前沿模型会大幅退化，开源模型几乎完全失败。

### 以前的方法

以前大致有两种妥协。第一种是模块化框架，大模型负责调度，外面挂着分割模型、技能库或者冻结的底层策略。问题是，能看到哪些物体、能用哪些抓取和技能，还是外部模块说了算。

第二种是直接动作模型，去掉外部模块，让模型直接输出二维轨迹、固定的运动原语，或者每一步的位姿增量。

但这样，模型得从二维画面估计三维运动，换个布局就偏。每一步都思考，上下文很快用完，不思考，又没法纠错。论文举的例子是 270 亿参数的 PEAR，在 RoboDojo 上有 68.5% 的回合把 256k 上下文用光了。

### 核心想法

作者的核心观点是，模型的接口，应该贴合物理交互本身的结构。

空间上，一次操作可以拆成两件事，物体在哪，和怎么跟它互动。物体在哪，认出来以后，标定好的相机几何就能算。怎么互动，才是能跨场景迁移、真正要学的。

时间上，大部分时候是可以预测的空中移动，偶尔是抓取、打滑、碰撞这种结果不确定的接触事件。所以模型应该一口气执行到下一个事件，只在事件发生时才停下来思考。

能同时表达这两点的接口，就是代码。变量里存着测出来的三维坐标，带保护的调用在物理事件发生时停下，而代码本身是文本，模型可以端到端地学。

这张图把三条路线放在一起。VLA 和 WAM 输出动作片段，模块化框架让大模型挑外部工具，Native-RUA 自己写 Python，相对三维目标运动，再根据新画面和执行结果决定下一步。

### 方法

整体是一个闭环，看画面和机器人状态，写一段 Python，执行，读反馈，再写下一段，一个回合通常 2 到 10 轮。

代码能调用的只有最基础的原语，读画面和状态，相机投影，带保护的运动控制。没有深度图，没有外部分割，也没有按任务写好的技能。认物体、做规划、出错恢复，全靠模型自己学。

第一个设计，叫分解式三维定位。模型只做它擅长的事，在二维画面上指出目标的像素位置，比如在图上画坐标网格，让模型直接读坐标。

然后，标定好的相机把这个像素变成一条射线。头顶和手腕相机各给一条，离所有射线最近的点就是物体的三维位置，有闭式解，不用迭代。

算出来还要检查，点要在每个相机前面，投影回各个画面的误差在 3 个像素以内，不满足就让模型换个角度再看。

第二个设计，是以物体为参照的轨迹。悬停、下降、抓取、抬起，都写成相对这个三维锚点的偏移，而不是桌面上的固定坐标，也不是从手的当前位置累加的增量。

作者把它比作 Transformer 里的相对位置编码。物体在哪由几何算，相对物体怎么动由模型学。物体挪了，轨迹跟着走，机械臂初始姿势不同也不受影响。

第三个设计，是按事件切分执行。每段代码完成一个完整的子目标，比如下降、合爪、检查有没有抓住、再抬起。中途意外卡住或者打滑，剩下的代码直接中止，控制权交回模型。

这样，几百步底层动作被压缩成几轮。论文说，整理好的 LIBERO 回合，平均只有 4.6 轮。

最后是记忆。测出来的三维坐标存在沙盒变量里，被机械臂挡住也照样能用。有改变场景的动作，旧观测就标成过期。模型输入始终控制在 32k token 以内。

训练的基座是 Qwen3.5-9B。数据一部分是把官方演示转成代码，一部分是让 DeepSeek、GPT、Gemini 几个老师模型去探索收集的。

训练分三个阶段。第一阶段继续预训练，打好空间定位和机器人代码的基础。第二阶段监督微调，有个小设计。坐标是一位一位数字生成的，普通交叉熵在目标是 5 的时候，猜 4 和猜 9 惩罚一样，作者就加了一个按数字大小算距离的损失。

第三阶段，论文叫递归改进。先用在线强化学习 GRPO 让模型在训练场景里反复试，再把新解出来的简洁成功轨迹拿回来做监督微调，得到下一轮的参考模型，这样交替很多轮。

这里有两个护栏。失败的回合，前面定位往往是对的，只是后面接触失败，所以早期观察的几轮不给负奖励。另外加了 KL 约束和监督损失，防止忘掉原来的本事。

### 实验和效果

评测时，深度、外部感知和抓取模块、任务专用技能全部关掉，上下文限制在 32k。

第一套是 RoboDojo，42 个双臂任务，官方协议 6300 个回合。表 2 里，Native-RUA 总成功率 51.3%，在跑完整协议的后训练模型里排第一。

最好的 WAM 模型 Logic-S0.5 是 42.4%，最好的 VLA 模型 Era0 是 38.6%，Native-RUA 分别高 8.9 和 12.7 个百分点。差距最大的是精度一项，66.5% 对 37.3%。

在同样的纯 RGB 代码接口下，不经训练的 5520 亿参数 DeepSeek-V4.1-Flash 总成功率只有 25.0%，精度一项 6.7%。

第二套是 RoboTwin 2.0，50 个双臂任务，只在干净场景训练，直接拿到随机场景去测，物体形状没见过，桌高、光照都变了，还有 13 个以上的干扰物。

表 3 里，Native-RUA 干净场景 70.8%，随机场景 55.6%，平均 63.2%，是表里最高的。很多 WAM 一到随机场景几乎崩掉，比如 Fast-WAM，从 77.8% 掉到 1.9%。

不过，用了深度相机和外部模块的框架，在随机场景更高，GPT-6 Astra 加 cuRobo 是 68.8%，DeepSeek 加 SAM 3 和 GraspNet 是 69.2%。在随机场景上，Native-RUA 是纯 RGB、不用外部工具的方法里的第一。

第三套是 LIBERO 系列，单臂任务。只在标准 LIBERO 上训练，再到 LIBERO-PRO 和 LIBERO-Plus 上测任务改写、位置互换、相机光照变化这些分布外情况。表 4 里，三项平均 84.4%，比 pi 0.5 高 5.8 个百分点。

对比很明显。Fast-WAM 在标准 LIBERO 上 97.6%，比 Native-RUA 还高，但到 LIBERO-Plus 掉了 46.1 个百分点。任务目标被改掉时，靠演示训练的 VLA 只剩 0 到 0.8%，Native-RUA 还有 65.7%。

速度是在 LIBERO 上测的，一张 RTX 5090，投机解码加 FP4 和 FP8 混合量化，每次调用 0.75 秒，成功率 92.8%，不加速是 94.6%。推理不再是瓶颈，模拟的机器人执行反而最耗时。

真机上，他们在 14 自由度的双臂机器人 Tianji Marvin M6 上做了四个演示，只用彩色画面。用 28 笔画出猫脸、星星、行星和签名，用杯子盖住方块再按指定颜色顺序揭开，两只手在空中给笔盖笔帽，还有和人下井字棋。

### 和以前方法的对比

消融实验看每个设计值多少。如果在代码里写死颜色阈值找物体，标准 LIBERO 能到 99%，分布外却掉了六十多个百分点，加强化学习也救不回来。只用一个相机，三项平均从 83.9% 掉到 41.5%。

改用桌面绝对坐标，LIBERO-Long 从 74.0% 掉到 38.0%。

清空沙盒变量，LIBERO-Long 掉到 32.0%。不做上下文压缩，哪怕只有 1.1% 的回合超长，LIBERO-Long 也从 93.0% 掉到 70.0%，作者认为问题出在旧观测的干扰，不在 token 不够。

训练上，不加护栏、直接按整回合奖励做 GRPO，LIBERO-Long 从 74.0% 跌到 14.0%。加上护栏，和自生成数据的微调交替，三项平均从 74.6% 一路升到 84.4%。

我的判断是，这篇最有价值的是分工。该学的交给模型，能算的交给几何，什么时候思考交给物理事件。三维定位、相对轨迹、记忆，拿掉任何一个都掉一大截。

我的判断是，也要看到差距。论文脚注提到，Anthropic 自报 Claude Fable 5.2 在 RoboDojo 上总分 64.9%。这是厂商自报，没有分项，作者没放进表里，不能直接比，但说明开源 9B 模型离最强的闭源系统，可能还有距离。

### 局限

作者自己列了三条局限。

第一，按事件触发思考适合准静态操作。接东西这种高速任务，生成太慢，布料这种会变形的物体，关键点表示不够用，需要密集记住画面的任务，滑动窗口会丢旧画面，这也是它在 RoboDojo 记忆一项输给 Logic-S0.5 的原因。

第二，第三阶段的强化学习依赖仿真器自动重置、自动判分，真机上重置贵、有磨损。真机部分也只是定性演示，没有大规模重复统计。

第三，第二、三阶段还是每个基准单独训一份权重，不是一个通用模型。而且方法依赖标定好的相机，各种不变性也以二维定位正确为前提。

### 未来方向

作者提的方向是，把低延迟流式推理和高频力控放进一个模型，让在线强化学习能在真机上高效进行，再把单臂、双臂、移动和人形机器人合成一个通用模型。模型权重的地址在论文首页。

我的判断是，机器人基础模型不一定非得直接吐动作，也可以是一个会写代码、会看反馈的 Agent，像 GUI Agent 那样把能力训进权重。接下来要看真机上的大规模统计，以及一个模型能不能管好多种机器人。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Riemann Dynamics, with co-authors at CUHK, Shanghai Jiao Tong and Tsinghua. It's called Native-RUA: learning to use robots, beyond action policies.

The short version: they take a nine-billion-parameter open-weight vision-language model and train it to operate robot arms by writing Python, turn by turn, from ordinary color images. No depth camera, and no external segmentation or grasping modules.

The headline numbers, as reported: fifty-one point three percent success on the RoboDojo bimanual benchmark, fifty-five point six on randomized RoboTwin 2.0 scenes, and eighty-four point four averaged across three LIBERO benchmarks.

### Problem

Some background. Robot foundation models today mostly come in two flavors. Vision-language-action models, or VLAs, look at the image and the instruction and output the next short chunk of motion. World-action models, or WAMs, do the same while also predicting future video.

The authors argue both are short-horizon action policies. They're fluent on motions they've practiced, but struggle with unseen multi-step tasks, rearranged layouts, or revising the plan when something fails halfway.

The other route is to let a model that already reasons drive the robot directly. The paper calls these robot-use agents, or RUAs. But without external perception modules and handwritten skills, even frontier proprietary models degrade sharply, and open-weight models fail almost completely.

### Prior work

There have been two compromises. The first is the modular framework: a language model orchestrates, surrounded by segmenters, skill libraries or frozen low-level policies. The catch is that those external modules still decide which objects the agent can see and which grasps and skills it can use.

The second is the direct-action model. Drop the external modules and train one model to emit 2D traces, fixed motion primitives, or a pose change at every step.

But then the model has to guess 3D motion from 2D images, and it drifts when the layout changes. And there's a trade-off: reason at every step and you burn through context, skip the reasoning and you can't recover. The paper's example is PEAR, a twenty-seven-billion-parameter model that exhausts its two-hundred-fifty-six-thousand-token context on sixty-eight point five percent of RoboDojo episodes.

### Key idea

The authors' answer is that the model's interface should match the structure of physical interaction itself.

In space, a manipulation splits into two things: where the object is, and how to interact with it. Where it is can be computed by calibrated camera geometry once the object is recognized. How to interact with it is the part that transfers across scenes, so that's what should be learned.

In time, most of the motion is predictable movement through free space, punctuated by contact events like grasps, slips and collisions, where the outcome is uncertain. So the model should run straight through to the next event, and only stop to think when one happens.

The interface that captures both is code. Variables hold measured 3D positions, guarded calls stop at physical events, and the program is just text, which a vision-language model can learn end to end.

This figure lines up the three routes. VLAs and WAMs emit action chunks, modular frameworks have the model pick external tools, and Native-RUA writes its own Python, moves relative to a 3D target, and uses fresh images and execution results to choose the next step.

### Method

The runtime is a closed loop: look at the images and robot state, write a Python cell, run it, read the feedback, write the next one. An episode is typically two to ten turns.

The code can only call minimal robot primitives: image and state readout, camera projection, and guarded motion control. No depth maps, no external segmenters, no per-task skill libraries. Recognizing objects, planning and recovering from errors all have to be learned by the model.

The first design is factorized 3D grounding. The model does what it's good at: pointing to the target's pixel location in a 2D image, for instance by reading coordinates off a grid drawn on the view.

Then calibrated cameras turn that pixel into a ray. The overhead and wrist cameras each give one, and the point closest to all the rays is the object's 3D position, solved in closed form with no iterative optimization.

The result is checked before use. The point must sit in front of every camera and reproject within three pixels in every view, and if it doesn't, the model is told to look again from another angle.

The second design is object-relative trajectories. Hovering, descending, grasping and lifting are all written as offsets from that 3D anchor, not as fixed table coordinates, and not as small steps accumulated from wherever the hand started.

The authors compare it to relative positional encoding in transformers. Geometry computes where the object is, and the model learns how to move relative to it. Move the object and the trajectory follows; start the arm in a different pose and nothing changes.

The third design is event-bounded execution. Each cell carries out a whole subgoal, like descend, close the gripper, check the grasp, and lift. If the arm stalls on an unexpected contact or the object slips, the rest of the cell is aborted and control returns to the model.

That compresses hundreds of low-level motor steps into a handful of turns. Curated LIBERO episodes average four point six turns.

Last is memory. Measured 3D positions persist as sandbox variables, still usable when the arm blocks the view. After any scene-changing motion, older observations are marked stale. And the model's input is always capped at thirty-two thousand tokens.

The base model is Qwen3.5-9B. Training data comes from two places: official demonstrations converted into code, and rollouts collected by teacher models, DeepSeek-V4.1-Flash, GPT-6.2 and Gemini 4 Carbon, exploring the tasks.

Training has three stages. Stage one is continual pre-training for spatial grounding and robot code. Stage two is supervised fine-tuning, with one neat detail. Coordinates are generated digit by digit, and plain cross-entropy treats guessing four or nine for a target of five as equally wrong, so the authors add a loss that measures how far off the digit is.

Stage three is what the paper calls recursive improvement. Online reinforcement learning with GRPO lets the model practice on training layouts, then newly solved, clean, concise successes are fed back into supervised fine-tuning to produce the next reference model, and the two alternate for many rounds.

There are two guardrails. In a failed episode the early localization is often right and only the later contact fails, so early observation turns aren't penalized. And KL regularization plus a supervised anchor keep the model from forgetting what it already knows.

### Results

In every evaluation, depth, external perception and grasp modules, and task-specific skills are switched off, under a thirty-two-thousand-token context limit.

First, RoboDojo: forty-two bimanual tasks, sixty-three hundred episodes under the official protocol. In Table 2, Native-RUA reaches fifty-one point three percent overall, first among post-trained models evaluated on the full protocol.

The best WAM, Logic-S0.5, scores forty-two point four, and the best VLA, Era0, thirty-eight point six, so Native-RUA leads by eight point nine and twelve point seven points. The biggest gap is precision: sixty-six point five versus thirty-seven point three.

In the same pure-RGB code interface, an untrained five-hundred-fifty-two-billion-parameter DeepSeek-V4.1-Flash gets twenty-five percent overall, and just six point seven on precision.

Second, RoboTwin 2.0: fifty bimanual tasks, trained only on clean scenes and tested directly on randomized ones, with unseen object shapes, different table heights and lighting, and at least thirteen distractors.

In Table 3, Native-RUA gets seventy point eight clean, fifty-five point six randomized, and a sixty-three point two average, the highest in the table. Many WAMs nearly collapse on randomized scenes; Fast-WAM drops from seventy-seven point eight to one point nine.

That said, frameworks with depth cameras and external modules do better on randomized scenes: GPT-6 Astra with cuRobo at sixty-eight point eight, and DeepSeek with SAM 3 and GraspNet at sixty-nine point two. On randomized scenes, Native-RUA is first among pure-RGB methods without external tools.

Third, the LIBERO series, single-arm tasks. Training uses only standard LIBERO, and LIBERO-PRO and LIBERO-Plus then test out-of-distribution changes like altered tasks, swapped positions, and new cameras and lighting. In Table 4, the three-benchmark average is eighty-four point four, five point eight points above pi zero point five.

The contrast is sharp. Fast-WAM scores ninety-seven point six on standard LIBERO, higher than Native-RUA, but loses forty-six point one points on LIBERO-Plus. When the task goal is altered, demonstration-trained VLAs fall to between zero and zero point eight percent, while Native-RUA holds sixty-five point seven.

On speed, measured on LIBERO, a single RTX 5090 with speculative decoding and mixed FP4 and FP8 quantization takes zero point seven five seconds per model call, at ninety-two point eight percent success, against ninety-four point six without acceleration. Inference stops being the bottleneck; the simulated robot motion becomes the slowest part.

On hardware, they show four demonstrations on a fourteen-degree-of-freedom dual-arm Tianji Marvin M6, using color images only. Drawing a cat face, a star, a ringed planet and a signature in twenty-eight strokes, covering blocks with cups and uncovering them in a requested color order, capping a pen in midair with two hands, and playing tic-tac-toe against a person.

### Comparison

The ablations show what each design is worth. Hard-code color thresholds to find objects, and standard LIBERO hits ninety-nine percent, but out-of-distribution scores drop by more than sixty points, and reinforcement learning can't bring them back. Use a single camera instead, and the three-benchmark average falls from eighty-three point nine to forty-one point five.

Switch to absolute table coordinates, and LIBERO-Long drops from seventy-four to thirty-eight.

Clear the sandbox variables, and LIBERO-Long falls to thirty-two percent. Turn off context projection, and even though only one point one percent of episodes overflow, LIBERO-Long drops from ninety-three to seventy, which the authors attribute to interference from stale observations rather than a shortage of tokens.

On training, plain GRPO on whole-episode rewards, with no guardrails, sends LIBERO-Long from seventy-four down to fourteen. With the guardrails, alternating with fine-tuning on the model's own rollouts, the three-benchmark average climbs from seventy-four point six to eighty-four point four.

My read is that the real contribution is the division of labor. What must be learned goes to the model, what can be computed goes to geometry, and when to think is decided by physical events. Remove the 3D grounding, the relative trajectories or the memory, and performance drops hard.

My read is also that there's a gap to keep in view. A footnote says Anthropic self-reports sixty-four point nine percent on RoboDojo for Claude Fable 5.2. That's a vendor number with no breakdown, which the authors left out of the table, so it isn't directly comparable, but it suggests an open nine-billion-parameter model may still trail the strongest closed systems.

### Limitations

The authors list three limitations.

First, thinking only at events suits quasi-static manipulation. For fast tasks like catching, generation is too slow; for deformable things like cloth, rigid keypoints fall short; and for tasks that need dense visual memory, the sliding window drops old frames, which is why it trails Logic-S0.5 on RoboDojo's memory dimension.

Second, stage three depends on simulators with automatic resets and automatic scoring, and real hardware makes resets costly and wears out. The physical results are qualitative demonstrations, not large multi-trial statistics.

Third, stages two and three still train separate weights for each benchmark, so it isn't one generalist model yet. The method also assumes calibrated cameras, and its invariances rest on the 2D localization being correct.

### Future work

The directions the authors name are combining low-latency streaming reasoning with high-frequency force-aware control in one model, making online reinforcement learning work efficiently on real robots, and merging single-arm, bimanual, mobile and humanoid robots into one generalist checkpoint. Links to the weights are on the paper's first page.

My read is that a robot foundation model doesn't have to emit actions directly. It can be an agent that writes code and reads feedback, with the skills trained into its weights, much like GUI agents in the digital world. What to watch next is large-scale statistics on real hardware, and whether one model can handle many kinds of robots.

That's today's Daily Frontier Papers. The paper is linked in the description.

