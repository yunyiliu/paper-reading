# Agentic Geometric Perception

**每张图都现写一段程序**

- 论文 Paper: [arXiv 2612.06322](https://arxiv.org/abs/2612.06322)
- 单位 Affiliation: 英伟达、密歇根大学、普渡大学、KAIST
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-05
- 视频 Videos: [YouTube 中文](https://youtu.be/hnLDqCIw_ic) · [YouTube English](https://youtu.be/k1UzVT0m4eQ) · [B站](https://www.bilibili.com/video/BV12FkezbEci)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇英伟达的论文，合作方有 KAIST、密歇根大学和普渡大学，题目叫 Agentic Geometric Perception，智能体式几何感知。说白了，就是让 Codex、Claude Code 这样的编程 Agent，拿现成的视觉模型当工具，针对每一张图、每一段视频，现场写一段程序来解题。

论文报告，在 16 个评测设置里，用 GPT-6 Astra 的 Agent，有 15 个超过了目前最强的现有方法。提升最大的是光流，误差从 12.77 像素降到 2.21，差不多只剩六分之一。

### 问题

先说什么是几何感知。就是从图像和视频里，恢复出三维结构和运动，比如相机怎么转、物体在哪、一个点怎么移动、离镜头多远。机器人、自动驾驶、AR，都离不开它。

现在的方法有一个共同点，推理流程是提前设计好的，对每个输入都一样。用哪些模型，输出怎么组合，最小化什么目标，全都定死了。

问题出在长尾。比如两张照片几乎没有重叠，却要估出相机的相对旋转，或者相机突然剧烈晃动时，还要追踪一个点。固定流程背后的假设一旦不成立，前向模型往往意识不到自己错了，优化方法也只能在原来的目标里打转，换不了思路。

### 以前的方法

主流有两条路线。一条是前向模型，在大规模数据上训练，推理时一次给出深度、相机位姿或者点的轨迹。另一条是测试时优化，比如光束法平差和视觉 SLAM，对每个输入单独拟合一遍。最近也有方法把两者结合，在前向预测的基础上再做优化。

也有工作让 Agent 做视觉，比如视觉编程、会调用工具的多模态模型，但它们主要回答问题，输出是文字，不是精确的几何量。还有工作训练一个路由器，在几个深度或位姿模型里挑一个，作者指出，这种挑选方法的上限，就是后面要讲的逐样本最优挑选。

### 核心想法

这篇的核心想法是，不再固定推理流程，而是让 Agent 用测试时的算力，去搜索推理流程本身。来一个样本，Agent 就为它写一段专门的程序，可以调用多个工具，交叉验证结果，变换输入去找额外证据。

和测试时优化相比，有两点不同。第一，搜索的是程序，不是参数，Agent 自己决定调用哪些工具、怎么组合、扔掉哪些估计。第二，判断假设对不对的标准，是针对每个输入现选的，比如几个独立工具是否一致，几何上是否自洽，或者把假设渲染出来，和原图对比。

### 方法

实现上，作者刻意做得很简单，这张图就是整个框架。直接用现成的编程 Agent，不做任何修改。每个样本放进一个全新的隔离容器，输入只读，不能上网，Agent 可以随便跑命令、写 Python，也能看自己生成的图片。

工具是一组现成的视觉模型，所有任务共用，光流任务再多给一个。里面有多视图重建的 VGGT-Ω，单目几何的 MoGe-3，相机标定的 GeoCalib，还有视觉 SLAM、点追踪、立体匹配、分割模型 SAM 3、人体网格和手部关键点。

每个任务只有一份任务说明，写清输入、输出格式、坐标约定和可用工具。没有示例，也没有针对任务的策略提示，只要求尽力做到最准。标准答案不放进容器，结果在容器外打分。

每个样本一块 H100 显卡，时间上限按任务分别是 60 分钟、90 分钟和 3 小时，到点就停，按当时写好的结果打分。作者测了四个 Agent，Codex 配 GPT-6 Astra，Claude Code 配 Claude Opus 5.5，Antigravity CLI 配 Gemini 4 Argon，Kimi Code 配 Kimi K3.1，都开最高推理强度。

### 实验和效果

评测覆盖 12 个任务、13 个基准，包括相机几何、点追踪、物体和人体姿态、深度这类稠密预测，还有新视角合成。作者特意挑了现有方法还远没做好的基准，所有方法都在同一批样本上，用官方指标打分。

主结果在表 1。GPT-6 Astra 版的 Agent，16 个设置赢了 15 个，只在 HAMMER 单图深度上输了。Claude Opus 5.5 版 16 个全赢，Gemini 4 Argon 版赢了 14 个。开源权重的 Kimi K3.1 只赢了 5 个，作者认为，这说明效果取决于底层模型的推理能力。

具体数字看这张图。在透明和反光物体上，立体匹配误差从 4.29 像素降到 0.87，光流从 12.77 降到 2.21。没有重叠的照片对，相对旋转的中位误差从 11.99 度降到 7.78 度。不给检测框的 6D 物体位姿，召回率从百分之34.4 提到百分之70.8。

也有提升很小的地方。单图深度在 DIODE 上只从 74.8 提到 76.6，在 HAMMER 上还输了。作者的解释是，只有一张图，又没有相机内参，能拿来验证假设的独立信号太少，搜索就帮不上忙。

这张图是几个具体案例。第一行是隔着玻璃拍的立体图像，最强的现有模型直接看穿了玻璃，算的是后面景物的视差。Agent 把玻璃分割出来，测出固定玻璃的框架边缘，再用这些边拟合出玻璃表面，误差 0.16 像素，6 个现有方法里最好的是 21.2。

第二行是同一个地方两张拍到不同建筑的照片，最好的位姿模型错了 66 度。Agent 用两个屋顶十字架的横杆找出水平方向，再把日晷那面墙当作南、入口当作西，误差只有 2.8 度。

最后一行，是头戴相机拍的一张暗图，球杆几乎看不见。Agent 先把图调亮，发现分割掩码漏到了球和影子上，就改成把给定的球杆网格投影上去拟合。在这个样本上，17 个现有方法的召回都是 0，Agent 是 100。

### 和以前方法的对比

一个自然的疑问是，Agent 会不会只是学会了挑合适的现有方法。作者做了一个带作弊性质的对照，用标准答案为每个样本挑出三个最强方法里最准的那个，叫 oracle。即便这样，在 15 个可比较的设置里，有 12 个还是不如 Agent。

另一个疑问是，Agent 是不是只是拼出了一条更强的固定流水线。作者让同一个 Agent，看最多十个带答案的样本，为每个任务写一个固定程序，再原样用到新样本上。这个固定程序在 15 个设置里有 11 个超过最强现有方法，但逐样本工作的 Agent，在 13 个设置上比它更好。

再看工具的作用，在表 4。让 GPT-6 Astra 不写代码，直接给答案，7 个能测的设置里有 6 个不如最强现有方法。反过来，把学习得到的视觉模型全拿掉，只留写代码，Agent 仍在除人体运动和 Mip-NeRF 360 之外的所有基准上领先。加回视觉工具，人体运动的误差从 401.8 降到 132.4。

推理强度也有影响，见表 5。最低强度下，Agent 在几乎所有基准上仍然领先，调到最高，大多数基准还会更好。

这张图统计了 Agent 调用的模型和自己写的技术。每个基准上，它都会调用任务默认之外的模型，比如做相对旋转和深度时，几乎每次都用相机标定模型，做光流时，超过一半的会话会用点追踪器。视觉里程计的每一次会话，都自己写了光束法平差、鲁棒估计和 PnP。

我的判断是，这篇最有意思的地方，不在于赢了多少个榜，而在于把推理流程本身变成了可以搜索的东西。在透明物体、无重叠视角这些长尾情况下，现有方法往往一起失败，而 Agent 会换一种证据。这和语言模型里用测试时算力换准确率，是同一个思路，搬到了三维视觉上。

我的判断是，代价也很明显。最强的现有方法大多几秒出结果，Agent 每个样本要几分钟到几十分钟，比如相机内参任务，中位数 43 分钟，输入 token 中位数 810 万。所以短期内，它不是来替代实时模型的，更适合离线处理难样本。

### 局限

作者自己也讲了局限。Agent 的成功，取决于手里的证据能不能分辨对错。在相对旋转、视觉里程计和单图深度这 4 个基准上，它去掉了不少误差，也让另一些结果变差了。比如单图深度，原来的尺度是对的，它也会去重新缩放。

附录里的失败案例也是这样。做深度时，Agent 选了平面看起来更规整的结果，几何更顺眼，整体尺度却更差了。做相对旋转时，它相信了几次都收敛到同一个错误布局的位姿结果。

另外，因为每个样本都要跑一整次 Agent，大基准只评测了抽样出来的子集。效果也随底层模型差别很大，开源权重的 Kimi K3.1 只在 5 个设置上领先。

### 未来方向

作者提了几个方向。一是离线生成高精度的伪标签，再拿去训练或者蒸馏快速的前向模型。二是用强化学习训练开源 Agent，缩小和闭源模型的差距，也减少搜索步数。三是做混合系统，简单输入交给前向模型，检查到可能出错时才启动 Agent 搜索，同时开发更可靠的验证信号。

我的判断是，最值得关注的是第一条。如果 Agent 能在难样本上稳定产出准确的标注，它就成了训练下一代视觉模型的数据工厂，这可能比直接部署落地更快。不过论文还没有做这一步的实验。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from NVIDIA, working with KAIST, the University of Michigan and Purdue. It's called Agentic Geometric Perception. The idea is to hand an off-the-shelf coding agent, like Codex or Claude Code, a box of existing vision models, and let it write a fresh program for every single image or video it has to solve.

The paper reports that the agent running GPT-6 Astra beats the strongest existing method in fifteen of sixteen benchmark settings. The biggest jump is on optical flow, where the error drops from twelve point seven seven pixels to two point two one, roughly a sixth of what it was.

### Problem

First, what is geometric perception? It means recovering 3D structure and motion from images and video. How the camera rotated, where an object sits, how a point moves, how far away things are. Robotics, self-driving and AR all depend on it.

Today's methods share one trait. The inference procedure is designed in advance and applied the same way to every input. Which models to run, how to combine their outputs, which objective to minimize, all of it is fixed.

That breaks down in the long tail. Think of two photos with almost no overlap where you still need the relative camera rotation, or tracking a point while the camera suddenly jerks. When the built-in assumptions fail, a feed-forward model often doesn't know it's wrong, and an optimizer stays stuck inside its predefined objective instead of switching to a different kind of evidence.

### Prior work

There are two main camps. Feed-forward models are trained on huge datasets and predict depth, camera pose or point tracks in a single pass. Test-time optimization, like bundle adjustment and visual SLAM, fits each input separately. Recent systems combine the two by optimizing on top of feed-forward predictions.

Agents have been used for vision before. Visual programming and tool-using multimodal models call perception modules, but they answer questions in text rather than estimate geometric quantities. Other work trains a router to pick among a few depth or pose models, and the authors point out that this kind of selection is capped by the per-sample oracle we'll get to later.

### Key idea

The key idea here is to stop fixing the inference procedure and instead let an agent spend test-time compute searching over the procedure itself. For each sample, the agent writes a program tailored to that input. It can call several tools, cross-check their outputs, and transform the input to dig up extra evidence.

This differs from test-time optimization in two ways. First, the search is over programs, not parameters, so the agent decides which tools to call, how to combine them and which estimates to throw away. Second, the test for whether a hypothesis is right is chosen per input, such as agreement between independent tools, geometric consistency, or rendering the hypothesis and comparing it with the actual image.

### Method

The authors keep the setup deliberately minimal, and this figure is the whole harness. They use off-the-shelf coding agents without modification. Each sample runs in a fresh, isolated container with read-only inputs and no internet, where the agent can run shell commands and Python and look at any image it produces.

The tools are a fixed set of existing vision models shared across all tasks, plus one extra for optical flow. There's VGGT-Omega for multi-view reconstruction, MoGe-3 for monocular geometry and GeoCalib for camera calibration, along with visual SLAM, point trackers, stereo matching, the SAM 3 segmenter, a human body mesh model and hand landmarks.

Each task gets a single description covering the inputs, the output format, coordinate conventions and the available tools. There are no examples and no task-specific strategy hints, just an instruction to do its best. The ground truth never enters the container, and scoring happens outside it.

Each sample gets one H100 GPU and a hard time limit of sixty minutes, ninety minutes or three hours depending on the task, after which whatever output is on disk gets scored. Four agents are tested: Codex with GPT-6 Astra, Claude Code with Claude Opus 5.5, the Antigravity CLI with Gemini 4 Argon, and Kimi Code with Kimi K3.1, all at their highest reasoning effort.

### Results

The evaluation spans twelve tasks on thirteen benchmarks, covering camera geometry, point tracking, object and human pose, dense prediction like depth, and novel view synthesis. The authors deliberately chose benchmarks where existing methods are far from saturated, and every method is scored on the same samples with the official metrics.

The main results are in Table 1. With GPT-6 Astra, the agent wins fifteen of sixteen settings, losing only on single-image depth on HAMMER. With Claude Opus 5.5 it wins all sixteen, and with Gemini 4 Argon it wins fourteen. The open-weight Kimi K3.1 wins only five, which the authors read as a sign that the approach depends on the reasoning ability of the underlying model.

Here are the headline numbers. On transparent and reflective objects, stereo matching error falls from four point two nine pixels to zero point eight seven, and optical flow from twelve point seven seven to two point two one. On photo pairs with no overlap, median rotation error goes from eleven point nine nine degrees to seven point seven eight. For 6D object pose without detection boxes, recall rises from thirty-four point four percent to seventy point eight percent.

Some gains are small. On single-image depth, DIODE only moves from seventy-four point eight to seventy-six point six, and on HAMMER the agent loses. The authors' explanation is that one image with no camera intrinsics offers too few independent signals to check a hypothesis against, so search doesn't help much.

This figure shows a few individual sessions. The top row is a stereo pair shot through glass, and the strongest existing model sees right through it, measuring the scene behind. The agent segments the panes, finds the frame edges that hold them, and fits the glass surface to those edges, for an error of zero point one six pixels against twenty-one point two for the best of six existing methods.

In the second row, two photos of one site show different buildings, and the best pose model is off by sixty-six degrees. The agent uses the crossbars of two roof crosses to find a horizontal direction, then treats the sundial wall as south and the entrance as west, ending up just two point eight degrees off.

The last row is a dark frame from a head-mounted camera where a golf club is barely visible. The agent brightens the image, notices the segmentation mask leaking onto balls and shadows, and switches to fitting the projected mesh of the club instead. On this sample, all seventeen existing methods score zero recall, and the agent scores a hundred.

### Comparison

A natural question is whether the agent is just learning to pick the right existing method. So the authors build a cheating baseline, an oracle that uses the ground truth to choose the most accurate of the three strongest methods for every sample. Even so, the oracle trails the agent in twelve of the fifteen comparable settings.

Another question is whether the agent is just assembling a stronger fixed pipeline. To test that, the same agent writes one program per task from at most ten labeled samples, and that program is then frozen and run on new inputs. The frozen program beats the strongest existing method in eleven of fifteen settings, but the per-sample agent beats the frozen program in thirteen.

Table 4 looks at the tools. When GPT-6 Astra answers directly, with no tools and no code, it falls short of the strongest existing method in six of the seven settings where that's possible. Going the other way, if you strip out every learned vision model and keep only code, the agent still leads on every benchmark except human motion and Mip-NeRF 360. Adding the vision tools back cuts human motion error from four hundred one point eight to one hundred thirty-two point four.

Reasoning effort matters too, as Table 5 shows. Even at the lowest effort the agent leads on nearly every benchmark, and turning it up to the highest improves most of them further.

This figure tallies the models the agent calls and the techniques it writes itself. On every benchmark it reaches for models beyond the one the task suggests. It uses the calibration model in nearly every session of relative rotation and depth, and a point tracker in more than half of the optical flow sessions. Every visual odometry session includes bundle adjustment, robust estimation and PnP written by the agent.

My read is that the interesting part isn't the number of benchmarks won, it's turning the inference procedure itself into something you can search over. In long-tail cases like transparent surfaces and non-overlapping views, existing methods tend to fail together, while the agent goes and finds a different kind of evidence. It's the same trade of test-time compute for accuracy that language models made, moved into 3D vision.

My read is also that the cost is steep. The strongest baselines mostly finish in seconds, while the agent takes minutes to tens of minutes per sample. On camera intrinsics, for example, the median session is forty-three minutes with a median of eight point one million input tokens. So for now this isn't a replacement for real-time models, it's a tool for hard samples processed offline.

### Limitations

The authors are upfront about the limits. The agent only succeeds when its evidence can tell right from wrong. On four benchmarks, covering relative rotation, visual odometry and single-image depth, it removes a lot of error but also makes other predictions worse. On depth, for instance, it rescales outputs even when their original scale was already correct.

The failure cases in the appendix tell the same story. On depth, the agent picks a prediction with more orthogonal planes, so the geometry looks cleaner while the overall scale gets worse. On relative rotation, it trusts several pose-model runs that all converge to the same wrong layout.

And because every sample needs a full agent session, the larger benchmarks are only evaluated on a sampled subset. The results also vary a lot with the underlying language model, with the open-weight Kimi K3.1 ahead in just five settings.

### Future work

The authors suggest a few directions. One is to generate high-accuracy pseudo-labels offline and use them to train or distill fast feed-forward models. Another is to train open-weight agents with reinforcement learning, closing the gap to closed models and cutting the number of search steps. A third is hybrid systems that send easy inputs to feed-forward models and call in the agent only when a check flags a likely failure, along with better verification signals.

My read is that the first one is the one to watch. If an agent can reliably produce accurate labels on hard samples, it becomes a data factory for the next generation of vision models, which could pay off sooner than deploying the agent directly. The paper doesn't run that experiment yet, though.

That's today's Daily Frontier Papers. The paper is linked in the description.

