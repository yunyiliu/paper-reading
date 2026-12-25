# Parallelizing Flows for One-Pass Action Generation

**机器人动作一次前向算完**

- 论文 Paper: [arXiv 2612.37079](https://arxiv.org/abs/2612.37079)
- 单位 Affiliation: 清华大学 · Velabot AI
- 方向 Direction: 具身智能 / Embodied AI
- 讲解日期 Covered: 2026-12-25
- 视频 Videos: [YouTube 中文](https://youtu.be/hfFJ1uYdCLc) · [YouTube English](https://youtu.be/cc4MiqIchTM) · [B站](https://www.bilibili.com/video/BV144STzrEvd)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇清华大学和 Velabot AI 的论文，题目是 Parallelizing Flows for One-Pass Action Generation，方法叫 OneFlow。

它要解决的是机器人反应慢的问题。论文报告，现成的机器人策略，不用重新训练，每次出动作只跑一次网络，成功率就能追平甚至超过原来跑好几步的效果。再加上作者做的执行引擎，生成动作最多快了 30 倍。

### 问题

先说背景。现在很多机器人策略基于 flow，也就是流匹配，和扩散模型类似，从随机噪声出发，一步步去噪，得到一段动作。VLA，也就是视觉语言动作模型，还有同时预测视频和动作的世界动作模型，很多都是这么出动作的。

问题在于，去噪是串行的，每一步都要等上一步的结果，生成一段动作就要连着跑好几次网络。论文说，这带来的延迟，限制了机器人在动态任务和接触多的任务里的闭环反应能力。

### 以前的方法

以前的加速办法，主要是减少计算。一是换求解器，少走几步，但离散误差变大，效果会掉。二是蒸馏，把多步压成更少的步数，代价是每个策略都要专门训练。三是缓存，复用中间结果，但复用太狠会有近似误差，加速有上限。

还有一类叫并行采样器，比如 ParaDiGMS 和 ParaSolver。它们想把去噪的各步并行起来算，但为了处理步与步之间的依赖，每个样本还是要来回跑好几遍网络。

作者把问题归结成一句话，有没有一顿免费午餐，让任何一个现成的 flow 策略，既保留多步的质量，又只有单步的延迟。

### 核心想法

OneFlow 的思路是反过来的。不减少计算，而是在一次前向计算里塞进更多计算，同时算好几个去噪步。

难点在于，去噪本来就是串行的。作者的关键观察是，机器人是边执行边重新规划的。每次规划出一段动作，只执行前面几步，然后拿新的观测再规划一次，所以前后两段动作有很大一部分是重叠的。

于是，可以把串行的去噪，摊到连续好几次重新规划里去。看图 1 左下这张图，原来每次规划，都是竖着从上到下跑完所有去噪步。OneFlow 改成沿着对角线走，在同一次前向里是并行的，跨规划步才是串行的。

换句话说，一个动作先在比较早的观测下被粗略地画出来，越接近执行的时候，就用越新的观测去细化。作者的说法是，计划越临近执行，就越清晰。

### 方法

具体分三块，看这张总览图。第一块叫滚动流水线。每次规划时，手里同时保留好几段完整的动作，每段处在不同的噪声水平，从纯噪声，到半成品，一直到完全去噪的那一段。

每一段内部只有一个噪声水平，这正好是原模型训练时见过的输入格式，所以不用改结构，也不用改权重。第一次规划用原来的方法完整跑一遍，之后每次规划，只跑一次批量前向，把所有段一起往前推一步，最后那段完全去噪的，拿去执行。

第二块叫流式对齐。机器人执行了几步动作以后，时间往前走了，保留的这些段就错位了。做法是把每段往前平移，后面空出来的位置，用这一段的最后一个动作去补，再按这一段的噪声水平加上新噪声。

第三块叫并行重建，这是最关键的一步。对齐只修正了时间，但这些半成品还是按旧观测算出来的。所以每拿到一个新观测，就用一次前向算出所有段的速度，再给每一段估计一个最终动作的终点。

接下来，不是让每段各自走一步，而是从纯噪声那段开始，一段接一段地重建，每段朝自己的终点估计挪一小步。这样，新观测带来的修正会传到所有半成品里。权重只和去噪时间网格有关，可以提前算好，一次矩阵乘法就重建完。

最后是执行引擎。因为计算图形状固定，所有段又共享同一个观测，作者用了 CUDA graphs，观测相关的计算只算一次，再加上算子融合和 kernel 自动调优。加了引擎的版本，叫 OneFlow+。

### 实验和效果

实验覆盖三类策略。RoboMimic 上测普通的流匹配策略，SimplerEnv 上测两个 VLA，小米的 Xiaomi Robotics 0 和英伟达的 GR00T N1.7，RoboTwin 2.0 的全部 50 个任务上，测两个世界动作模型，Fast-WAM 和 OpenWAM。全部用原来的权重，不重新训练。

先看世界动作模型，在表 3。Fast-WAM 原版跑 10 步，平均成功率是百分之 89.4，只跑 1 步，掉到百分之 40.8。用 OneFlow，每次只跑一次前向，是百分之 91.0。OpenWAM 也一样，10 步是百分之 82.1，OneFlow 是百分之 88.3。

再看 VLA，在表 2。同样只给一次前向的预算，ParaSolver 和 ParaDiGMS 在 GR00T 的 Google Robot VA 设置上只有百分之 23.2，OneFlow 是百分之 67.3。小米的模型在 WidowX 四个任务上，平均成功率从多步原版的百分之 60.8，提到了百分之 78.6。

RoboMimic 在表 1，状态输入的平均成功率，10 步原版是百分之 53.2，OneFlow 是百分之 61.3。附录的置信区间显示，RoboMimic 和 RoboTwin 上 OneFlow 显著更高，Google Robot VM 等设置上两者分不出高低。

速度在表 4。在 A100 上，对 VLA 和世界动作模型，光是 OneFlow 本身，就比原版快 1.9 到 4.9 倍。加上执行引擎，OneFlow+ 快 10.3 到 30.3 倍。GR00T 生成一次动作是 9.77 毫秒，Fast-WAM 是 16.62 毫秒，而 Fast-WAM 原版要 503.53 毫秒。

图 3 很能说明问题。没开引擎的情况下，在 Fast-WAM 的 Handover Block 任务上，N 从 1 加到 10，OneFlow 的成功率从百分之 18 涨到百分之 88，延迟一直在 119 到 126 毫秒之间。原版则是步数越多，延迟线性上涨。

最后是真机，就是图 5 这四个任务，都要追着运动的物体反应。接住滑来的冰球并打回去，抓一个滚动的瓶子，从传送带上收六个碗叠起来，还有让腕部相机一直看着一辆移动的小车。

结果在表 5，用的是 GR00T N1.7。冰球打回率从原版的百分之 6，到 OneFlow+ 的百分之 66，抓瓶子从 18 到 72，传送带叠碗从 0 到 30，追车从 12 到 54。模型推理延迟，从 46.99 毫秒降到 11.97 毫秒。

更公平的对照是，给原版也加上引擎，延迟降到 28.77 毫秒，和没加引擎的 OneFlow 差不多。延迟相当时，OneFlow 四个任务都更好，比如冰球是百分之 34 对 12。

### 和以前方法的对比

为什么一次前向能比多步还好。先看消融，在表 6，用的是小米的模型。去掉并行重建，也就是不用新观测更新那些半成品，VA 成功率从百分之 75.9 掉到百分之 8.7。如果只保留噪声和最终结果，不保留中间段，掉到百分之 29.0。

附录里，作者专门做了一组控制实验。降低噪声、对动作做平滑、从头去噪时混用几个较旧的观测，最多只能补回一部分差距，有的反而更差。唯一能复现的，是让每段动作跨好几次规划持续去噪，成功率是百分之 61.2，和 OneFlow 的百分之 60.0 相当。

和其他路线比，蒸馏要重新训练，OneFlow 不用。并行采样器压到一次前向，在 GR00T 上掉得很厉害。还有一类流式策略，要专门训练模型，处理一段动作里不同位置不同噪声的输入，而 OneFlow 每一段只有一个噪声水平，现成模型直接能用。

我的判断是，这篇的巧妙之处，在于把重新规划这件机器人本来就在做的事，变成了免费的去噪步数。它不碰模型本身，所以对 VLA 和世界动作模型都通用。

我的判断是，也要看清它的边界。30 倍的大头来自执行引擎，算法本身在 VLA 和世界动作模型上是 1.9 到 4.9 倍。而且如果原版也用同样的引擎，只跑 1 步，OneFlow+ 反而稍慢，多了百分之 1.1 到 12.3 的开销，它换来的是成功率不掉。

### 局限

作者在附录写了三条局限。第一，世界动作模型的实验，用的是官方只看当前帧的模式，测试时不去想象未来视频。要把对角并行扩展到多步视频，内存和计算会涨得很厉害。

第二，执行引擎针对的是 RTX 4090 和 A100 这样的桌面和服务器显卡，真要放到机器人本体上，功耗和内存更紧，需要更轻的方案。

第三，它要求前后两段动作有重叠，开局还要按原方法完整跑一遍，而且预测长度、执行长度和去噪步数这些参数都是固定的。

另外，真机实验只用了 GR00T N1.7 一个模型，和一台 7 自由度的 Franka 机械臂。追车任务里，小车是否可见，是先用 GPT 6.1 Terra 逐帧分类，再人工检查完整视频得出的。

### 未来方向

未来方向，作者提到，可以扩展到前后不重叠的动作段，或者在线调整计算预算，动作平稳的时候省一点，到了接触多的阶段，多细化几步。

作者在结论里说，机器人基础模型越来越大，OneFlow 提供了一条通用、可扩展的路，让它们能在物理交互的时间尺度上部署。

我的判断是，接下来要看两件事，一是在机器人本体的小算力上能不能一样快，二是换更多真机和模型，提升还在不在。如果都成立，它可能成为 flow 类策略部署的默认选项。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is from Tsinghua University and Velabot AI. It's called Parallelizing Flows for One-Pass Action Generation, and the method is OneFlow.

The target is slow robot reactions. The paper reports that an off-the-shelf robot policy, with no retraining, can produce each action chunk with a single network pass and still match or beat its usual multi-step quality. With the authors' execution engine on top, action generation gets up to thirty times faster.

### Problem

Some background first. Many robot policies today are flow-based. Flow matching is a cousin of diffusion: you start from random noise and denoise it, step by step, into a chunk of actions. That covers dedicated manipulation policies, vision-language-action models, or VLAs, and world action models, WAMs, which predict video and actions together.

The problem is that denoising is sequential. Each step waits for the previous one, so one action chunk costs several network passes in a row. The paper argues that this latency limits closed-loop responsiveness in dynamic, contact-rich tasks.

### Prior work

Earlier speedups mostly cut computation. Fewer solver steps raise discretization error and hurt performance. Distillation squeezes many steps into fewer passes, but needs policy-specific training. Caching reuses intermediate results, but aggressive reuse adds approximation error, which caps the speedup.

There are also parallel samplers, like ParaDiGMS and ParaSolver. They try to compute denoising steps in parallel, but to handle the dependency between steps, they still need several network passes per sample.

The authors frame it as a question. Is there a free lunch that keeps the multi-step quality of any pretrained flow policy at single-pass latency?

### Key idea

OneFlow flips the approach. Instead of cutting computation, it packs more computation into a single forward pass, denoising several timesteps at once.

The difficulty is that denoising is inherently sequential. The key observation is that robots replan as they go. Each time, the policy plans a chunk, the robot executes only the first few actions, and then it replans from a fresh observation. So consecutive chunks overlap a lot.

That means the sequential denoising can be spread across successive replanning steps. Look at the bottom left of Figure one. Natively, each replanning step runs every denoising step top to bottom. OneFlow runs along the diagonals instead, so it's parallel within a forward pass and sequential only across replanning steps.

Put differently, an action is sketched roughly from an earlier observation and refined with newer ones as the moment to execute approaches. In the authors' words, a tentative plan comes into focus as the moment to act draws near.

### Method

There are three parts, shown in this overview. The first is the rolling pipeline. At every replanning step, the system keeps several complete action chunks at staggered noise levels, from pure noise, through partly denoised drafts, to one fully denoised chunk.

Each chunk carries a single noise level, which is exactly the input format the pretrained policy already expects, so neither the architecture nor the weights change. The first step runs the native sampler in full. After that, every replanning step is one batched forward pass that advances all the chunks together, and the fully denoised one gets executed.

The second part is streaming alignment. Once the robot has executed some actions, time has moved on and the retained chunks are misaligned. So each chunk is shifted forward, and the freed slots at the end are filled from that chunk's last action, plus fresh noise at the chunk's own noise level.

The third part, parallel reconstruction, is the crucial one. Alignment fixes the timing, but the drafts still reflect older observations. So with each new observation, one forward pass predicts velocities for all the chunks, and each chunk gets an estimate of its fully denoised endpoint.

Then, instead of stepping each chunk independently, the method rebuilds them in order, starting from the pure-noise chunk, with each one moved a small step toward its endpoint estimate. That way, corrections from the new observation flow into every draft. The weights depend only on the denoising time grid, so they're precomputed and the whole rebuild is a single matrix product.

Last comes the execution engine. The computation graph has a fixed shape and all chunks share one observation, so the authors use CUDA graphs, compute observation features once, and add operator fusion and kernel autotuning. With the engine, the method is called OneFlow plus.

### Results

The experiments cover three policy families. Plain flow-matching policies on RoboMimic. Two VLAs on SimplerEnv, Xiaomi Robotics 0 and NVIDIA's GR00T N1.7. And two world action models, Fast-WAM and OpenWAM, on all fifty RoboTwin 2.0 tasks. All use their original weights, with no retraining.

World action models first, in Table three. Fast-WAM with ten native steps averages eighty-nine point four percent success, and with one step it drops to forty point eight. With OneFlow, at one forward pass per step, it reaches ninety-one point zero. OpenWAM is similar, eighty-two point one with ten steps versus eighty-eight point three with OneFlow.

Now the VLAs, in Table two. Under the same one-pass budget, ParaSolver and ParaDiGMS reach only twenty-three point two percent on GR00T's Google Robot VA setting, while OneFlow reaches sixty-seven point three. On the four WidowX tasks, Xiaomi Robotics 0 goes from sixty point eight percent with multi-step Native to seventy-eight point six.

On RoboMimic, in Table one, average success with state inputs is fifty-three point two percent for ten-step Native and sixty-one point three for OneFlow. The appendix adds confidence intervals, and OneFlow is significantly above multi-step Native on both RoboMimic input types and both RoboTwin models, while on settings like Google Robot VM the two are statistically indistinguishable.

Speed is in Table four. On an A100, for VLAs and world action models, OneFlow alone is one point nine to four point nine times faster than Native. With the engine, OneFlow plus reaches ten point three to thirty point three times. That's nine point seven seven milliseconds per action chunk for GR00T and sixteen point six two for Fast-WAM, where native Fast-WAM takes about five hundred and four.

Figure three makes the point well. Without the engine, on Fast-WAM's Handover Block task, raising N from one to ten lifts OneFlow's success from eighteen to eighty-eight percent, while latency stays between about one hundred nineteen and one hundred twenty-six milliseconds. Native latency, by contrast, grows linearly with the step count.

Finally, the real robot. These are the four tasks in Figure five, all about reacting to moving objects. Returning incoming hockey pucks, grabbing a rolling bottle, collecting and stacking six bowls from a moving conveyor, and keeping a moving car in view of the wrist camera.

Results are in Table five, with GR00T N1.7. The hockey return rate goes from six percent with Native to sixty-six with OneFlow plus. Bottle grasping goes from eighteen to seventy-two, conveyor stacking from zero to thirty, and car following from twelve to fifty-four. Model inference latency drops from about forty-seven milliseconds to about twelve.

The fairer comparison gives Native the same engine. Its latency falls to twenty-eight point seven seven milliseconds, about the same as OneFlow without the engine. At that matched latency, OneFlow still wins all four tasks, for example thirty-four percent versus twelve on hockey.

### Comparison

So why can one pass beat many? Start with the ablations in Table six, on Xiaomi Robotics 0. Remove parallel reconstruction, so the drafts never see the new observation, and VA success falls from seventy-five point nine percent to eight point seven. Keep only the noise and the final output, without intermediate chunks, and it falls to twenty-nine.

The appendix runs a set of controlled tests. Lowering the noise, smoothing the actions, or denoising from scratch with a mix of older observations recovers at most part of the gap, and some of them do worse. The one thing that reproduces the gain is carrying each chunk across several replanning steps and continuing to denoise it, which reaches sixty-one point two percent, on par with OneFlow's sixty point zero.

Against other approaches, distillation needs retraining and OneFlow doesn't. Parallel samplers squeezed into one pass collapse on GR00T. And streaming policies have to be trained to handle different noise levels at different positions within a chunk, while OneFlow keeps one noise level per chunk, so existing models work as they are.

My read is that the clever part is turning replanning, something robots already do, into free denoising steps. It never touches the model itself, which is why it carries over to both VLAs and world action models.

My read is also that the limits matter. Most of the thirty-times figure comes from the engine. The algorithm alone gives one point nine to four point nine times on VLAs and world action models. And if Native runs a single step on the same engine, OneFlow plus is actually a little slower, adding one point one to twelve point three percent overhead. What it buys is that success doesn't drop.

### Limitations

The authors list three limitations in the appendix. First, the world action model tests use the official current-frame modes, with no future-video imagination at test time. Extending the diagonal parallelism to multi-step video would raise memory and compute sharply.

Second, the engine targets desktop and server GPUs like the RTX 4090 and the A100. Running on the robot's own hardware, with tighter power and memory budgets, would need lighter kernel schedules.

Third, it needs consecutive chunks to overlap, it still runs a full native pass at the start, and the prediction horizon, execution horizon and step count are all fixed.

Also worth knowing: the real-robot tests use one model, GR00T N1.7, on one seven-degree-of-freedom Franka arm. In car following, visibility was labeled frame by frame by GPT 6.1 Terra and then checked by hand against the full videos.

### Future work

For future work, the authors suggest extending reuse to non-overlapping chunks, or adapting the compute budget online, saving effort during steady motion and refining more during contact-rich phases.

In their conclusion, they argue that as robot foundation models keep growing, OneFlow offers a general, scalable path to deploy them at the timescale of physical interaction.

My read is that two things are worth watching. Can it hit the same latency on the robot's own small compute? And does the gain hold on more robots and more models? If both hold up, it could become a default option for deploying flow-based policies.

That's today's Daily Frontier Papers. The paper is linked in the description.

