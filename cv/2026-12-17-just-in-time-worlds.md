# Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

**你走到哪里世界长到哪里**

- 论文 Paper: [arXiv 2612.22951](https://arxiv.org/abs/2612.22951)
- 单位 Affiliation: 浙江大学、腾讯 ARC 实验室、南京大学
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-17
- 视频 Videos: [YouTube 中文](https://youtu.be/6evhv750jsE) · [YouTube English](https://youtu.be/jMp1ox0eZ3o) · [B站](https://www.bilibili.com/video/BV1ePmozXEjx)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇浙江大学、腾讯 ARC 实验室和南京大学的论文，叫 Just-in-Time Worlds，简称 JiT-World，可以理解成即时生长的世界。

它想做的，是一个不用提前搭好的世界，你走到哪里，它就长到哪里。

### 问题

这样的世界有三个要求。新区域要在你走到之前就建好，你和 NPC，也就是非玩家角色，做过的事情要留下结果，而且在你看不到的地方，世界也要继续变化。

现在的视频世界模型，用视频生成模型来生成你看到的画面，画质越来越好，但没有明确的世界状态。记忆机制可以回忆以前看过的画面，可是一个东西在你视线之外被挪了位置，就没有任何画面可以回忆。

另一边，编程 Agent 能写代码搭出明确的 3D 世界，还能更新它。但世界一大，要实时建模每个表面和每个动作就不现实了，树叶、水流、人物之间的互动尤其难。

所以作者的思路是分工。Agent 和一个世界引擎，负责世界里有什么、怎么变，视频模型负责把它画得细致逼真。

### 以前的方法

难点在于，两边之间用什么接口。以前的做法，是用粗糙的网格模型，也就是 mesh，或者深度图、语义图，把可执行的场景交给视频生成。

作者认为这在即时世界里有三个问题。第一，写 mesh 几何太慢，用户走到了，新区域还没准备好。第二，精细的互动需要细致的形状和关节动作，Agent 很难写准，生成的视频就会继承这些毛病。第三，训练视频模型需要大量成对的代理和视频，而对齐好的 mesh 和视频很少。

补充材料里有个例子很直观。同一个粗糙 mesh 里，城堡是用户想要的最终设计，骑手的手和马只是粗略的占位。跟着 mesh 生成的结果把两者一视同仁，城堡保留了，像连指手套一样的手、方块状的马，也都被照搬了。

也有系统会保存世界状态，再通过代理交给视频模型，比如 MagPie，根据设计师提前搭好场景的白模渲染，来生成游戏画面。论文的说法是，JiT-World 则是边探索边扩展世界，让 NPC 自己决定行动，并且从真实视频里跟踪出的框学习。

### 核心想法

作者的关键洞察是，Agent 只需要说清楚物体级别的空间意图，细节的几何、外观和动作，交给视频模型的先验去补。

表达这种意图，最省事的就是框。一个物体只要几个数字，Agent 写得够快，就能赶在用户前面。

而且，3D 框投影到画面上就是 2D 框，而 2D 框可以直接从真实视频里检测和跟踪出来。所以训练视频模型，不需要昂贵的成对 3D 标注，也不需要重建场景。

### 方法

整体框架在这张图里。用户探索和互动，构建 Agent 负责搭新的区域，NPC Agent 负责行动和说话，它们都在更新同一个由世界引擎维护的 3D 框世界。

世界里每个实体有三样东西，一个固定的身份，一段文字描述，一个 3D 框。框只管位置和大小，形状、纹理、姿态和细小的动作，都留给生成。

比如搬东西，人和物体的框给出相对位置和运动，文字说明这是在搬，具体的动作由视频模型生成。

先说建世界。构建 Agent 先给一个区域做规划，有哪些物体，怎么组织，再在具体的区块里摆放。世界引擎检查支撑、碰撞和通道，不可行的室内布局会退回去修改。

用户移动时，系统优先建离用户最近、以及前进方向上还没建的区块。规划和构建是异步的，用户在已经建好的区域里走，新区域在视野范围之外建起来。回到去过的地方，直接读取保存的状态，不重新建。

再说互动。每个 NPC 用一个大模型决定做什么，然后写程序，组合世界引擎支持的导航、操作和交流动作。它读到的周围状态不受用户镜头和遮挡的限制，所以能操作你看不到的东西。

比如让 NPC 把黄色凳子放到工作台左边，它就写一个搬运程序，世界引擎检查路径和位置，执行搬运，记下凳子的新位置。视频模型只通过投影的框知道这个变化。

然后是生成。引擎按用户的相机，把每个 3D 框投影成 2D 框，去掉被挡住的部分，这样就和训练时从真实视频里跟踪出的框对得上。这些框画成一段框线视频，和视频 token 一起输入模型。

框只说明东西在哪，没说是什么。所以作者用区域注意力，把每个物体的文字描述，绑定到它的框覆盖的视频区域上。全局描述管整个场景，物体描述只管自己的框里。

最后是视觉记忆。生成好的视频块按相机位姿存起来。生成下一块时，模型看第一帧、上一块，再加上相机位置和朝向最接近的两个更早的块。镜头转回来时，既有以前的外观，又有框给出的最新位置。

训练方面，视频模型基于 MiniMax-H3，冻结原有权重，只训练 LoRA 适配器。数据是大约 10 万段来自三个视频数据集的片段，物体由模型自动描述和跟踪，再转成 2D 框。训练分三步，先学按框生成视频，再改成按 17 帧一块的流式生成，最后蒸馏到 4 步去噪。

### 实验和效果

先看定性结果。这张图里有漫步、叠毛巾、抛接球、把杯子放到杯垫上、合上箱盖、把杯子递给别人。每个例子从上到下是 3D 框世界、2D 框和生成的视频。叠毛巾时，框只表示毛巾范围的变化，布的形状和手的动作都是模型生成的。

定量对比在表 1，一共 30 个场景，和五个视频生成基线比。其中三个接收同样的 2D 框，另外两个只接受相机轨迹，作者说它们只作为参考，不算同等条件的对比。

跟框的贴合程度用 IoU 衡量，就是生成画面里检测到的物体和目标框的重叠度。JiT-World 是 0.691，三个同条件基线最高是 0.512。用 GPT Astra 打分，动作完成度 3.80，视觉质量 3.53，都是最高，视觉质量最强的基线是 3.33。

但 VBench 的综合质量分，JiT-World 是 77.34，比最好的基线低 1.61 分。动态程度一项，它是 40.00，低于五个基线里的四个。

第二组实验看框作为接口能省多少。在 30 个各有 96 个物体的场景上，同一个模型 DeepSeek Flash，写 Three.js 粗糙 mesh 的输出 token，是写框的 11.43 倍。探索时，一个区块用框建平均 1.52 秒，用 mesh 要 14.09 秒。

落到体验上，走进一片有 64 个物体的新森林，用框时到了边界不用等，用 mesh 要多等 7.69 秒。搬箱子和递托盘这两个互动，用框准备只要 1.21 秒和 1.03 秒，用 mesh 要 4.53 秒和 6.56 秒。

第三组看的是视线之外。这张图里，镜头转开以后，一个 NPC 走上了石凳，另一个走到红凳子旁停下，一只鸭子绕到种植岛后面又出来。镜头转回来，视频里它们都在更新后的位置。

补充材料还做了对照。同一个场景，同样的初始画面和镜头路径，只改 NPC 在镜头外做的动作，转回来看到的，就是各自动作的结果。

消融实验。框的条件方面，两样都用，关键帧 IoU 是 0.960，去掉区域注意力降到 0.874，去掉框线视频降到 0.695，作者的结论是，空间控制主要来自框线视频。

历史检索方面，比较两次看同一个视角时画面是否一致。按相机位姿检索，四个一致性指标都最好，不过框的 IoU 比只用上一块略低，0.592 对 0.600。

速度上，在四张 GPU 上分布式部署，生成一个 17 帧的块要 1.26 秒。

### 和以前方法的对比

和纯视频世界模型比，JiT-World 多了一个明确的世界状态，所以看不见的地方也会变。和让 Agent 用图形引擎直接渲染比，Agent 不用建模每个表面，只要写框和文字描述。

和同期的 Programmable World Model 比，那篇也用引擎维护的 3D 框来驱动视频模型，但只控制第一帧里检测到的物体，背景不受控，世界也固定在初始场景。JiT-World 把背景也表示成框，由 Agent 边走边建。

我的判断是，这篇最有价值的是接口的选择。框足够粗，Agent 写得快，视频模型也有发挥空间，又足够通用，能从大量真实视频里自动拿到训练数据，这让 Agent 和视频模型两边的进步可以分别叠加上来。

我的判断是，也要看到证据的范围。定量对比只有 30 个场景，主要的质量分来自 GPT Astra 打分，视线之外的持续性只有定性展示，没有专门的定量指标。

### 局限

作者写的局限只有一条，资源有限，视频模型的训练规模受限，外观和精细动作还有瑕疵。

另外，表 1 里，VBench 综合质量分和动态程度，JiT-World 都不是最高。框条件的消融用的是双向模型，不是最终的流式模型。生成速度是在四张 GPU 上测的，作者的说法是，这为实时闭环生成打下了基础。

### 未来方向

作者认为，JiT-World 可以直接受益于两边的进步，更强的 Agent 能搭出更丰富、互动更多的世界，更强的视频模型能渲染得更真实。

他们把 JiT-World 定位成一个基线，用于由编程 Agent 驱动的开放世界模型。

我的判断是，接下来值得看两件事，一是这种框加视频模型的世界，能不能真正做到实时可玩，二是在更长时间、更多次回访的探索里，视线之外的变化还能不能保持一致。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper comes from Zhejiang University, Tencent ARC Lab and Nanjing University. It's called Just-in-Time Worlds, or JiT-World for short.

The goal is a world that nobody builds in advance. It grows wherever you walk.

### Problem

A world like that has three requirements. New regions have to exist before you get there. Whatever you and the non-player characters, the NPCs, do has to leave lasting consequences. And the world has to keep changing in places you're not looking at.

Today's video world models use a video generator to produce what you see in an interactive environment, and the pictures keep getting better. But they keep no explicit world state. Memory can recall frames the camera has already seen, but if something gets moved while it's out of view, there's no frame to recall.

On the other side, coding agents built on language models can write an explicit 3D world and update it. But as the world grows, modeling every surface and every motion in real time becomes impractical, especially foliage, fluids and complicated interactions between characters.

So the authors split the job. Agents and a world engine own what exists and how it changes. A video model owns how it looks in detail.

### Prior work

The hard part is the interface between the two. Existing methods hand an executable scene to the video generator through coarse meshes, depth maps or semantic maps.

The authors see three problems with that for a just-in-time world. First, writing mesh geometry is slow, so the new region may not be ready when the user arrives. Second, fine interactions need detailed shapes and articulated motion that agents can't reliably specify, and the generated video inherits those flaws. Third, training the video model needs paired proxies and videos at scale, aligned meshes and videos are scarce, and depth or semantic maps still need scene geometry to be rendered.

The supplement has a nice illustration. In one coarse mesh, the castle is the final design the user wants, while the rider's hands and the horse are rough placeholders. A model that follows the mesh treats them all the same. It keeps the castle, but it also copies the mitten-shaped hands and the blocky horse.

Some systems do keep a world state and pass it to a video model through a proxy. MagPie, for example, generates game frames from white-box renders of scenes a designer built ahead of time. JiT-World, the paper says, instead extends the world as you explore, lets NPCs decide their own actions, and learns from 2D boxes tracked in real videos.

### Key idea

The key insight is that agents only need to state object-level spatial intent. Detailed geometry, appearance and motion can be left to the video model's priors.

And the cheapest way to state that intent is a box. A few numbers per object, so the agent can write them fast enough to stay ahead of the user.

There's a second payoff. A 3D box projected onto the screen is a 2D box, and 2D boxes can be detected and tracked directly in real videos. So the video model can learn this interface without expensive paired 3D annotations or scene reconstruction.

### Method

Here's the whole system. The user explores and interacts. A construction agent builds new regions, NPC agents act and talk, and they all update one shared world of 3D boxes kept by a world engine. The projected boxes then go to the video model, which generates the view.

Every entity in the world has three things: a persistent identity, a text description and a 3D box. The box fixes position and size. Shape, texture, pose and small motions are left to generation.

Take carrying something. The person's box and the object's box give their relative positions and motion, the text says it's carrying, and the video model generates the actual action.

First, building the world. The construction agent plans a region, what objects it holds and how they're organized, and then places them chunk by chunk. The world engine checks support, collisions and walkways, and sends infeasible indoor layouts back for revision.

As the user moves, the system builds the nearest unbuilt chunks first, around the user and ahead in the direction of travel. Planning and construction run asynchronously, so while you walk through finished areas, new ones get built just outside your viewing range. Go back somewhere you've been, and the engine loads the saved state instead of rebuilding it.

Second, interaction. Each NPC uses a language model to decide what to do, then writes a program that combines navigation, manipulation and communication from the actions the world engine supports. It reads a structured state of the world around it, which ignores the user's camera and occlusion, so it can act on things you can't see.

Say you ask an NPC to put the yellow stool to the left of the workbench. It writes a carrying program, the engine checks the path and placement, runs the move, and saves the stool's new position. The video model learns about the change only through the projected boxes.

Third, generation. The engine projects each 3D box through the user's camera, removes the parts hidden behind other boxes, and takes the tightest rectangle around what's left. That way the 2D boxes match the ones tracked from real videos during training. The boxes are drawn as an outline video, encoded, and fed in alongside the video tokens.

A box says where something is, not what it is. So the authors use regional attention to bind each entity's description to the video region its box covers. The global prompt handles the whole scene, and each entity description only speaks inside its own box.

Last, visual memory. Finished video blocks are indexed by camera pose. To generate the next block, the model sees the first frame, the previous block, and the two earlier blocks whose camera position and direction are closest. So when the camera turns back, it has the old appearance and the boxes give the current positions.

For training, the video model is built on MiniMax-H3, with the original weights frozen and only LoRA adapters trained. The data is about one hundred thousand clips from three video datasets, with objects automatically described and tracked by other models, then turned into 2D boxes. Training has three stages: learn box-to-video generation, switch to streaming generation in seventeen-frame blocks, and distill down to four denoising steps.

### Results

The qualitative results first. This figure covers roaming, folding a towel, throwing and catching a ball, putting a cup on a coaster, closing a box lid, and handing a cup to someone. Each case shows the 3D box world, the 2D boxes, and the generated video. In the towel case, the boxes only track how much space the towel takes up. The cloth's shape and the hands are generated by the model.

The numbers are in Table 1: thirty scenes, five video-generation baselines. Three of them get the same 2D boxes. The other two only take camera trajectories, and the authors treat them as references, not equal-condition baselines.

How well the video follows the boxes is measured by IoU, the overlap between the target boxes and the objects a detector finds in the video. JiT-World scores zero point six nine one, against a best of zero point five one two among the equal-condition baselines. On GPT Astra ratings, it gets three point eight for action completion and three point five three for visual quality, both the highest, with the best baseline at three point three three for visual quality.

But on VBench's overall quality score, JiT-World gets seventy-seven point three four, one point six one points below the best baseline. And on dynamic degree it scores forty, below four of the five baselines.

The second set of experiments asks how much boxes save. On thirty scenes with ninety-six objects each, the same model, DeepSeek Flash, writes eleven point four three times as many output tokens for Three.js coarse meshes as for boxes. During exploration, a chunk takes one point five two seconds to build with boxes, and fourteen point zero nine with meshes.

What that means in practice: walking into a new forest region with sixty-four objects, boxes are ready when you reach the boundary, while meshes make you wait another seven point six nine seconds. For lifting and carrying a box, or handing over a tray, boxes are set up in one point two one and one point zero three seconds. Meshes take four point five three and six point five six.

The third set is about what happens out of sight. In this figure, while the camera looks away, one NPC steps onto a stone bench, another walks to a red stool and stops, and a duck drifts behind a planting island and comes back out. When the camera returns, the video shows each of them in their new place.

The supplement adds a controlled version. Same scene, same first image, same camera path, and only the NPC's off-screen action changes. When the camera comes back, each run shows the outcome of its own action.

Then the ablations. For box conditioning, using both signals gives a keyframe IoU of zero point nine six. Without regional attention it drops to zero point eight seven four, and without the box-outline video it drops to zero point six nine five. The authors conclude that most of the spatial control comes from the outline video.

For history retrieval, they compare the first and second visits to the same camera view. Retrieving by camera pose gives the best scores on all four consistency metrics, DINO, LPIPS, PSNR and SSIM, though its box IoU is slightly below using the previous block alone, zero point five nine two against zero point six.

On speed, deployed across four GPUs, the video model takes one point two six seconds to generate a seventeen-frame block.

### Comparison

Compared with pure video world models, JiT-World adds an explicit world state, so things keep changing where you aren't looking. Compared with agents that render everything through a graphics engine, the agent no longer has to model every surface. It just writes boxes and descriptions.

Compared with the concurrent Programmable World Model, which also renders engine-kept 3D boxes with a video model, that work only controls entities detected in the first frame, leaves the background uncontrolled, and stays fixed to the initial scene. JiT-World represents the background as boxes too, and agents keep building as you walk.

My read is that the real contribution here is the choice of interface. Boxes are coarse enough that agents write them quickly and the video model has room to work, and general enough that training data comes for free from ordinary videos. That lets progress on agents and progress on video models stack up independently.

My read is also that the evidence is still narrow. The quantitative comparison covers thirty scenes, the main quality scores come from GPT Astra ratings, and persistence out of sight is shown with examples rather than a dedicated metric.

### Limitations

The authors list one limitation. Limited resources capped how large they could train the video model, which shows up as flaws in appearance and fine motion.

A few more things are worth keeping in mind. In Table 1, JiT-World is not the best on VBench overall quality or on dynamic degree. The box-conditioning ablation used bidirectional models, not the final streaming one. And the speed was measured on four GPUs, which the authors describe as a foundation for real-time, closed-loop generation.

### Future work

The authors argue JiT-World benefits directly from progress on both sides. Stronger agents can build richer, more interactive worlds, and stronger video models can render them more realistically.

They position it as a baseline for open-ended world models driven by coding agents.

My read is that two things are worth watching next. Can a box-plus-video world become truly real-time and playable? And over longer sessions with many return visits, do the changes that happen out of sight stay consistent?

That's today's Daily Frontier Papers. The paper is linked in the description.

