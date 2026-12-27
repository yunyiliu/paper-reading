# MoRA-World: A World Robots Can Practice In

**给机器人造一个练习的世界**

- 论文 Paper: [arXiv 2612.40964](https://arxiv.org/abs/2612.40964)
- 单位 Affiliation: World Model Team（morphi-ai）
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-27
- 视频 Videos: [YouTube 中文](https://youtu.be/ruJGhxGLdO4) · [YouTube English](https://youtu.be/KUVGvV_pkcY) · [B站](https://www.bilibili.com/video/BV1TZ2jzhE9v)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇署名 World Model Team 的论文，代码放在 GitHub 的 morphi-ai 下面，题目叫 MoRA-World，副标题是，一个机器人可以练习的世界。

简单说，它是一个混合式的神经模拟器，物理引擎管动作和接触，视频模型负责把画面画得像真的，机器人可以在里面采数据、学策略、做测试。

最醒目的结果是，在五个真机任务上，用它生成的数据训练或者微调之后，平均成功率从 18% 提到了 66%。

### 问题

先说问题。机器人学习离不开环境，采数据要环境，训练策略要环境，测试泛化也要环境。

论文举了个例子。分拣水果的时候，篮子挪几厘米，夹爪绕过篮沿的路线就变了，手腕相机看到的画面也变了。

在真机上试这些变化，每次都得重新摆场景，想并行多跑，就得多买机器人。

### 以前的方法

以前主要有两条路。第一条是物理模拟器，它能算接触和物体怎么动，但要把真实场景的样子还原出来，得把材质和光照建得非常细。

第二条是视频世界模型，从人和机器人的录像里学会生成逼真的画面。问题在于，同一个抓取，在不同视角下几何可能对不上，相机转回来，物体的样子也可能变了。

还有一类做法，把真实场景重建成仿真，学完再搬回真机。论文认为，这类方法很难既跨过画面的差距，又保持多个视角一致。

### 核心想法

作者的思路是两边各取所长。让物理模拟器提供几何和运动，让视频模型去补出模拟器没有指定的那些交互，再从每个相机的视角，画出逼真的画面。

换句话说，物理结构和视觉渲染分开处理。同一条经过物理验证的轨迹，换一张初始照片，就能渲染出不同外观的画面。

### 方法

具体看方法。底座是 MiniMax 的 H3 视频模型，一个冻结的、330 亿参数的扩散 Transformer。作者在上面加了 LoRA，也就是低秩适配模块，再加上一个动作适配模块，可训练的参数一共 25.9 亿。

第一个设计是结构引导，分四个层级。L1 只给头部相机里夹爪的运动轨迹，L2 加上不带纹理的机械臂，L3 再加上被操作的物体，L4 是整个场景。

这些引导只管运动和几何，是白色、浅灰色的白模，材质和光照，由第一帧的真实照片提供。

为了做这些白模数据，作者让一个编程 Agent 为每个任务建模和验证一次，再批量回放到所有片段，总共大约 395 小时、2.9 万个片段。

第二个设计是统一的动作空间。不同机器人关节数不一样，同一个抓取，关节怎么动也不一样。作者把动作统一写成头部相机坐标系里的手和夹爪运动，每只手 10 维，两只手一共 20 维，包括平移、旋转和夹爪开合。

这样一来，人手和各种机器人可以共用一套接口。预训练数据一共 5175 小时，来自 8 个数据集，覆盖 7 种机器人平台和人手。

第三个设计是相机感知的注意力，叫 Camera PRoPE，把相机之间的几何关系直接编码进注意力，让头部和手腕的几个视角对得上。

第四个设计是视角记忆。逐段生成的时候，注意力只保留最开头的几帧，和最近的 68 帧画面。相机转回老地方时，那些画面早就不在窗口里了。

所以作者把移出窗口的画面，连同当时的相机位置存起来，根据视野重叠的程度，每次最多取回 5 个旧视角。论文这张图里，关掉记忆，镜头转回来变成了一条橙色走廊，打开记忆，鞋柜就回来了。

最后是速度。作者先把模型改成逐段往后生成，再做蒸馏，把每段的去噪步数从大约 30 步降到 4 步。

在两张英伟达 Blackwell GPU 上，单视角 VR 回放能到每秒 67 帧。实际部署 VR 遥操作时，用的是每秒 24 帧，和训练视频的帧率一致。

延迟方面，在一次每秒 45 帧的实时测试里，从手柄到头显，估计的中位延迟是 663 毫秒，大约三分之二秒。

接下来是 OMP，全称是 One、Many、Photorealistic，意思是从一条示范，变成很多条，再变成逼真的画面。

流程是这样的。先把真实示范的场景标定、重建出来，再让编程 Agent 把示范写成任务程序，动作都相对物体来描述，比如放瓶子，瓶子的位置决定怎么抓，托盘的位置和边沿高度，决定怎么搬、在哪松手。

再随机采样新的摆放，通常目标是 50 种。每种摆放都在 PhysX 物理引擎里规划和执行，失败了就调整目标重试。只有在两次独立执行里都完成任务、没有碰撞的轨迹，才会保留。

最后用 L4 全场景白模加真实参考照片，渲染出三个相机的同步画面，和仿真里的状态、动作配成训练数据。

OMP 还能从失败里学。真机失败的时候，用当时的图像和机器人数据，把失败状态重建出来，程序从这个状态重新规划剩下的动作，就得到了纠错示范。

### 实验和效果

先看视频质量。在 ManipArena-100 这个测试集上，和五个已有的机器人世界模型比，MoRA-World 在五项有参考的指标上全部第一。

比如 PSNR，它比 Ropedia W0 高 2.96 dB。FID 和 FVD 衡量生成画面和真实画面的分布差距，越低越好，和这两项最强的基线 Cosmos3-Nano-Sim-Bimanual 比，FID 低了 32.2%，FVD 低了 39.4%。不过在 VBench 的五项画质指标里，它只有两项第一。

三视角生成，在 TriWorldBench 上，它的总分是 56.92，排第一，第二名 OpenDW 是 55.44，差距不大。而且在三视角一致性、任务对齐和运动质量上，OpenDW 更好。

速度和质量的取舍在表 4。蒸馏到 4 步之后，用 SGF 方法，FVD 是 293.0，和 30 步的因果模型 292.8 基本持平，但还是比双向的老师模型 256.9 差。

相机控制方面，在作者自己的 104 条操作轨迹上，打开视角记忆后，平均旋转误差从 28.57 度降到 13.82 度，三项指标都是所有模型里最低的。

然后是最关键的真机实验。桌面上有三个任务，分拣水果、把瓶子放到托盘上、关抽屉，用的是双臂 YAM 机器人。

分拣水果和放瓶子，对比的是两种训练数据。一种是 25 条真实示范，一种是从一条示范生成的 25 条 OMP 轨迹，策略结构一样，在 5 个没见过的摆放上，各试两次。

结果是，分拣水果从 10 次成功 3 次，提到 8 次，放瓶子从 2 次提到 7 次。真实数据和 OMP 数据一起用，分别是 10 次和 8 次。

关抽屉这个任务，还加了 9 条从失败状态重新规划出来的纠错示范，成功率从 40% 提到 80%。

移动机器人上有两个捡垃圾的任务，一个是垃圾桶里已经有东西，一个是垃圾桶倒了，得先扶起来。基础策略是一个在 132 小时真机数据上预训练过的 π0.5，两个任务都是 0 次成功。

用 OMP 数据微调之后，桶里有东西的情况，10 次成功 6 次，桶倒了的情况，10 次成功 4 次，用的分别是 42 条和 90 条 OMP 轨迹。五个任务平均下来，就是 18% 到 66%。

最后一个实验，看它能不能当测试场。策略在里面跑，物理引擎更新场景，MoRA-World 渲染画面，策略再看画面决定下一步，最后和真机上对应初始条件的成功率比。

十种任务条件、87 组配对试验，模拟成功率和真机成功率的相关系数是 0.98，平均绝对误差是 3.7%。移动机器人上差得最多的，是在没见过的冰箱里抓瓶子，模拟是 75%，真机是 91.7%。

### 和以前方法的对比

和以前的方法比，区别在分工。论文认为，纯视频世界模型只靠动作或隐变量去猜接触，很难稳定达到下游要求的控制精度。MoRA-World 让物理引擎管接触，视频模型管外观。

和真实到仿真、再到真实的那类方法比，它的一个好处是轨迹和渲染分开。论文提到，验证过的轨迹可以留着，渲染器变好了，再重新渲染一遍就行。

我的判断是，这篇最有价值的不是视频指标，而是把世界模型真正接进了机器人的数据和测试流程，而且拿真机结果说话。

我的判断是，也要看清它的对比条件。视频质量对比里，其他模型都是直接用发布的权重，没有微调。真机实验每个任务只有 10 次试验，桌面任务只有 5 种摆放，样本很小，提升幅度的不确定性会比较大。

### 局限

作者自己列了三条局限。

第一，视角记忆是按视野重叠来取的。如果物体后来被挪走了，旧画面里它还在原来的位置。作者认为，跟踪物体的运动，只更新变化的区域，可能有帮助。

第二，OMP 在不同摆放之间，复用的是示范里那套接触顺序，桌面测试每个任务只有 5 种摆放。会变形的物体，形状一直在变，可能需要重新规划抓取。

第三，模拟和真机的成功率在十种条件下很接近，但要用来挑策略，还得验证在同一个任务、同样的初始摆放下，模拟和真机给几个策略排的名次是不是一致。

### 未来方向

未来方向，作者给的下一步就是这三条，用运动跟踪改进记忆，处理会变形的物体，验证排名是否可靠。

我的判断是，如果排名这一步也能验证，这类混合模拟器就可能成为策略上真机之前的一道筛选，省掉很多真机试验。

我的判断是，门槛也不低。底座是一个 330 亿参数的视频模型，实时生成要两张 Blackwell GPU，每个任务还要编程 Agent 去建模，普通实验室想复现，成本不小。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is credited to the World Model Team, with code under morphi-ai on GitHub. It's called MoRA-World, and the subtitle says it plainly: a world robots can practice in.

The short version: it's a hybrid neural simulator. A physics engine handles motion and contact, a video model makes the pictures look real, and a robot can collect data, learn policies and get tested inside it.

The headline result: across five real-robot tasks, training or fine-tuning on data it generated took mean success from eighteen percent to sixty-six percent.

### Problem

Start with the problem. Robot learning runs on environments. You need them to collect data, to train policies, and to test whether those policies generalize.

The paper gives an example. In fruit sorting, move the basket a few centimeters, and the path the gripper takes over the rim changes, and so does what the wrist camera sees.

Exploring that on hardware means resetting the scene every time, and running trials in parallel means buying more robots.

### Prior work

There have been two main routes. One is a physics simulator. It predicts contacts and how objects move, but making a scene look like the real one takes detailed models of materials and lighting.

The other is a video world model, which learns to generate realistic frames from recordings of people and robots. The trouble is that the geometry of a grasp can disagree between views, and objects can change appearance when the camera comes back.

A third family reconstructs the real scene as a simulator, trains there, and moves the policy back to the robot. The paper argues these still struggle to close the visual gap while keeping several camera views consistent.

### Key idea

The authors' move is to take the best of both. The physics simulator supplies geometry and motion, the video model fills in the interactions the simulator leaves unspecified, and it renders realistic frames from every camera.

Put differently, physical structure and visual rendering are handled separately. Take one physics-verified trajectory, swap the starting photo, and you can render it with a different look.

### Method

Now the method. The backbone is MiniMax's H3 video model, a frozen thirty-three-billion-parameter diffusion transformer. On top, the authors add LoRA, low-rank adapter modules, plus an action adapter, for two point five nine billion trainable parameters in total.

The first piece is structural guidance at four levels. L1 gives only the gripper's path in the head camera. L2 adds untextured robot arms, L3 adds the objects being handled, and L4 is the full scene.

That guidance only carries motion and geometry, as white and light-gray untextured models. Materials and lighting come from the first real frame.

To build that data, a coding agent models and checks each task once, then it's replayed across every episode in batch, about three hundred ninety-five hours and twenty-nine thousand episodes in all.

The second piece is a shared action space. Robots have different numbers of joints, and the same grasp needs different joint motions on each. So actions are written as hand and gripper motion in the head camera's frame, ten numbers per hand and twenty for two, covering translation, rotation and how open the gripper is.

That lets human hands and many robots share one interface. Pretraining uses five thousand one hundred seventy-five hours of video from eight datasets, spanning seven robot platforms and human hands.

The third piece is camera-aware attention, called Camera PRoPE. It writes the geometry between cameras directly into attention, so the head and wrist views line up.

The fourth is view memory. While streaming, attention keeps only the first few frames and the most recent sixty-eight. When the camera returns somewhere it has been, those frames are long gone from the window.

So frames that leave the window are archived with their camera pose, and before each chunk the model pulls back up to five old views, chosen by how much their field of view overlaps. In this figure, with memory off, the camera turns back to find an orange corridor, and with memory on, the shoe cabinet is back.

Last, speed. The model is first adapted to generate chunk by chunk, then distilled from about thirty denoising steps per chunk down to four.

On two NVIDIA Blackwell GPUs, single-view VR replay runs at sixty-seven frames per second. For live VR teleoperation they deploy at twenty-four frames per second, matching the training videos.

One detail is latency. In a live test at forty-five frames per second, the estimated median time from controller to headset was six hundred sixty-three milliseconds, about two-thirds of a second.

Next is OMP, which stands for One, Many, Photorealistic: one demonstration becomes many, and then becomes realistic video.

Here's how it works. First the scene from a real demonstration is calibrated and reconstructed. Then a coding agent turns that demonstration into a task program, with motions defined relative to objects. For bottle placement, the bottle's pose sets the grasp, and the tray's pose and rim height set the carrying path and where to let go.

Then new layouts are sampled, typically aiming for fifty. Each is planned and executed in the PhysX physics engine, and on failure the targets are adjusted and retried. A trajectory is kept only if it completes the task without collisions in two independent runs.

Finally, the full-scene L4 geometry and the real reference photos go into MoRA-World, which renders synchronized views from three cameras. Those are paired with the simulated states and actions as training data.

OMP can also learn from failures. When the real robot fails, the failed state is rebuilt from its images and telemetry, the program replans the rest of the motion from there, and that becomes a corrective demonstration.

### Results

First, video quality. On the ManipArena-100 test set, against five existing robot world models, MoRA-World is best on all five reference-based metrics.

On PSNR, for instance, it beats Ropedia W0 by two point nine six dB. FID and FVD measure how far generated video is from real video, lower is better, and against Cosmos3-Nano-Sim-Bimanual, the strongest baseline on both, FID falls by thirty-two point two percent and FVD by thirty-nine point four percent. On the five VBench quality scores, though, it's first on only two.

For three-view generation on TriWorldBench, it has the top overall score, fifty-six point nine two, just ahead of OpenDW at fifty-five point four four. And OpenDW does better on cross-view consistency, task alignment and motion quality.

The speed versus quality trade-off is in Table four. Distilled to four steps with the SGF method, FVD is two hundred ninety-three, level with the thirty-step causal model at two ninety-two point eight, but still behind the bidirectional teacher at two fifty-six point nine.

On camera control, across the authors' own one hundred four manipulation trajectories, turning on view memory cuts mean rotation error from twenty-eight point five seven degrees to thirteen point eight two, the lowest of all models on all three metrics.

Then the experiments that matter most, on real robots. There are three tabletop tasks, sorting fruit, putting a bottle on a tray and closing a drawer, on a dual-arm YAM robot.

For fruit sorting and bottle placement, two kinds of training data are compared. One is twenty-five real demonstrations, the other is twenty-five OMP trajectories generated from a single demonstration. Same policy architecture, two trials on each of five unseen layouts.

Fruit sorting went from three successes in ten to eight, and bottle placement from two to seven. Using real and OMP data together gave ten and eight.

For the drawer, they also added nine corrective demonstrations replanned from failed states, and success went from forty percent to eighty.

On a mobile robot there are two litter tasks: a bin that already has trash in it, and a bin that's tipped over and has to be stood up first. The base policy is a pi zero point five pretrained on one hundred thirty-two hours of real-robot data, and it scored zero in both.

After fine-tuning on OMP data, it succeeded six times in ten with the non-empty bin and four in ten with the tipped bin, using forty-two and ninety OMP trajectories. Averaged over all five tasks, that's the eighteen to sixty-six percent.

The last experiment asks whether it works as a test bench. The policy runs inside MoRA-World, the physics engine updates the scene, MoRA-World renders the views, the policy picks its next action from them, and the success rate is compared with the real robot under matching starting conditions.

Over ten task conditions and eighty-seven paired trials, simulated and real success rates correlate at zero point nine eight, with a mean absolute error of three point seven percent. The biggest mobile gap is grasping a bottle in an unseen fridge: seventy-five percent in simulation, ninety-one point seven on the real robot.

### Comparison

Compared with earlier work, the difference is the division of labor. The paper argues that pure video world models, guessing contact from actions or latent codes alone, struggle to deliver the control accuracy downstream use needs. MoRA-World gives contact to the physics engine and appearance to the video model.

Compared with real-to-sim-to-real pipelines, one advantage is that trajectories and rendering are decoupled. As the paper notes, verified trajectories can be kept and simply re-rendered as the renderer gets better.

My read is that the most valuable part isn't the video metrics. It's that a world model is actually wired into a robot's data and testing pipeline, and judged on real-robot results.

My read is also that the comparison conditions matter. In the video benchmark, the other models were run from their released checkpoints without fine-tuning. The real-robot tests use ten trials per task and only five layouts on the tabletop, so the size of the gains is quite uncertain.

### Limitations

The authors list three limitations.

First, view memory retrieves by field-of-view overlap. If an object has since moved, an old view still shows it in its former place. They suggest tracking motion so only the changed regions get updated.

Second, OMP reuses the demonstrated contact sequence across layouts, and the tabletop tests cover only five layouts per task. Deformable objects keep changing shape and may need the grasp replanned.

Third, simulated and real success rates agree closely across ten conditions, but using it to choose policies requires checking that simulation and hardware rank several policies in the same order, on one task with matched starting layouts.

### Future work

For future work, the next steps they name are exactly these: motion tracking for memory, deformable objects, and checking whether the simulator ranks policies reliably.

My read is that if that ranking check holds up, hybrid simulators like this could become a filter that policies pass before touching hardware, saving a lot of real-robot trials.

My read is also that the bar to entry is high. The backbone is a thirty-three-billion-parameter video model, real-time generation takes two Blackwell GPUs, and every task needs a coding agent to model it. Reproducing this won't be cheap for an ordinary lab.

That's today's Daily Frontier Papers. The paper is linked in the description.

