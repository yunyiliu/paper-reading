# SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos

**只建问题要的场景空间题更准更省**

- 论文 Paper: [arXiv 2612.26210](https://arxiv.org/abs/2612.26210)
- 单位 Affiliation: 上海交通大学、康奈尔大学、中国科学技术大学、香港科技大学、上海人工智能实验室
- 方向 Direction: CV
- 讲解日期 Covered: 2026-12-20
- 视频 Videos: [YouTube 中文](https://youtu.be/tPIF5Q3YwxE) · [YouTube English](https://youtu.be/Q7Ro7p45ob8) · [B站](https://www.bilibili.com/video/BV1HrUWzVE2b)

## 中文讲解

### 开场

这里是每日前沿文章。今天讲一篇上海交通大学牵头的论文，合作方还有康奈尔大学、中国科学技术大学、香港科技大学和上海人工智能实验室。名字叫 SceneCompiler，副标题是，少建一点，看得更清楚。

它要解决的问题是，让多模态大模型看一段视频，回答空间问题，比如站在某个东西旁边，另一个东西在你的左边还是右边。目标是答得更准，同时花更少的 token。

### 问题

先说难在哪。普通的单目视频，就是一个摄像头边走边拍，每一帧只拍到房间的一角。一个问题要用到的几个物体，往往分散在不同的时间、从不同的角度出现。

模型得先找到相关的画面，再把它们放进同一个三维坐标里对上号，才能回答。最直接的做法是把整段视频喂给模型，但很多帧几乎一样，token 花了不少，新的空间信息却不多。

论文第一张图就是一个例子。问题是，站在打印机旁边，面向晾衣架，马桶在哪个方向。直接看视频，每秒取一帧，一共 238 帧，花了 8 万 9 千多个 token，答的是右前方。SceneCompiler 只用 20 帧重建，花了大约 2 万 6 千个 token，答的是左前方，图里标为正确的是后者。

### 以前的方法

以前主要有两类做法。一类靠训练，比如用强化学习，或者专门的空间监督，把模型本身的空间推理练强。这篇不走这条路，它关注的是推理时怎么组织证据，作者说这和训练的路线是互补的。

另一类不训练，给模型配工具。比如 SpatialClaw，给 Agent 一个持续运行的 Python 环境，一步步感知、计算、画图。还有的方法先重建三维几何，再渲染出新的视角来看。后面会看到，在作者对比的这类方法里，分数最高的 SpatialClaw，每个问题的 token 成本大约是这篇的 25 倍。

### 核心想法

作者的思路可以用一句话说，问题需要什么，就只建什么。不重建整个房间，只把和问题有关的几个物体，放进一个简化的三维场景。

然后从一个最能看清这层关系的角度，渲染一张图给模型看。原来要跨很多帧在脑子里拼出来的空间关系，变成在一张图上直接读出来。

名字里的 compiler，就是编译器。大模型不直接写三维建模代码，而是写一份场景描述，由一个固定的程序把它编译成可以执行的 Blender 场景，Blender 是常用的三维建模软件。整个流程用的都是现成的预训练模型和固定规则，不需要针对任务做训练。

### 方法

方法分三步，这张总览图对应的就是这三步。

第一步，挑帧。先从问题里用固定模板和正则表达式，提取出要找的物体，比如刀架、水槽、微波炉，这一步不调用大模型。然后视频按每秒两帧采样，用检测模型 MM-Grounding-DINO 按这些物体的名字，在每一帧里找它们，再用光流，把相邻帧的检测框串成一条条轨迹。

每条轨迹里，检测置信度最高的那一帧，叫可见性峰值，可以理解成这个物体拍得最清楚的时刻。挑帧就围绕这些峰值来挑。

第二步，建场景。摄像头可能好几次拍到同一个物体，就会出现好几个峰值。作者把外观相似度，也就是 DINOv2 特征的相似度，和三维位置结合起来，判断它们是不是同一个东西，是的话就合并，再让大模型看一眼，确认类别对不对。三维位置来自 LingBot 估计的相机位姿和稀疏点云。

接下来，负责重建的大模型拿到这些帧、相机位姿和物体的位置锚点，输出一份紧凑的 JSON，写明每个物体的类别、位置、朝向和形状。默认一个物体就是一个简单的几何体，比如一个长方体，只有会影响答案的时候才加细节。地板和墙也会建出来。

固定的编译器先检查这份描述，拒绝任意生成的代码，再搭出 Blender 场景。描述出错的话，总共最多尝试三次。

第三步，选视角。场景会从正上方和一圈斜视角渲染出候选图。每张图按目标物体露出来多少、在画面里有多大来打分，权重最大的是最难看清的那个目标。这一步只做几何计算，不调用大模型。

回答的时候，先给模型排第一的那张图。模型觉得不够，就输出需要更多视角，系统再加下一张。因为场景没有真实尺度，问距离和面积时，模型要借助场景里熟悉的物体来估算。问物体尺寸时，还会配一张原始视频帧，补上简化几何丢掉的细节。

### 实验和效果

实验在两个视频空间推理基准上做，ReVSI 和 MMSI-Video-Bench。作者只看长视频，ReVSI 取 3 分钟以上的，一共 42 个视频、1353 个问题，MMSI-Video-Bench 取 2 分钟以上的，一共 197 个问题。

底座模型有三个，GPT-6 Astra、Gemini 3.8 Flash 和 Qwen3.8-27B。对照组是同一个模型直接看视频回答，分别按每秒 2 帧、1 帧、0.5 帧和 0.25 帧采样。token 成本按输入加 5 倍输出来算，因为被测的 API 模型，输出价格大约是输入的 5 倍。

结果在表 1 和表 2。在 ReVSI 上，和每个模型直接看视频的最好成绩比，SceneCompiler 在 GPT 上高 2.80 分，在 Gemini 上高 4.12 分，在 Qwen 上高 2.74 分，token 成本分别只有对方的 0.30 倍、0.23 倍和 0.49 倍。

在 MMSI-Video-Bench 上，准确率分别高 4.57、4.57 和 8.13 个百分点，成本是对方的 0.33 倍、0.23 倍和 0.66 倍。

也有比它便宜的设置。每秒 0.25 帧时，直接看视频最省，SceneCompiler 的 token 用量是它的 1.10 到 1.32 倍，但六组对比里分数都更高。

按题型看，附录表 S4 用的是 GPT-6 Astra，提升主要来自关系类问题。相对方向题，SceneCompiler 是 94.78，直接看视频最多 86.82。路线规划题是 98.41，对比最多 93.65。数值类题目基本持平，绝对距离比直接看视频的最好设置还低了 0.31 分。

还有一个现象，直接看视频，帧并不是越多越好。同样用 GPT-6 Astra，每秒 2 帧的总分是 83.59，反而低于每秒 1 帧的 84.86。作者的解释是，帧序列越长，模型越难把空间证据整合起来。

图 3 是几个具体例子。比如数桌子和椅子，真实答案是 73，直接看视频答 49，SceneCompiler 答 76。相关的物体分散在视频的不同时刻，俯视图把它们放到了一起。

### 和以前方法的对比

再看和其他不训练方法的对比。这张图用的是 Gemini 3.8 Flash，横轴是 token 成本，纵轴是 ReVSI 分数。

SceneCompiler 是 85.28 分，和分数最高的 SpatialClaw 的 85.24 基本持平，但 token 成本只有它的 25 分之 1。它比 Skill-3D 高 2.18 分，成本是对方的 21.9%。pySpatial 更省 token，但分数低了 34.98 分。还有 S-Agent 这类方法，没有公开代码，没法放进来比。

消融实验在表 3，四个改动，每一个都会掉分。以 GPT-6 Astra 为例，挑帧改成均匀采样，掉 6.43 分。不合并同一物体的重复观测，掉 6.50 分。用完全相同的帧，但不重建场景，直接回答，掉 6.90 分，这说明好处不只是帧挑得好，重建本身也有用。视角按固定顺序给，掉 4.52 分。

我的判断是，这篇最值得注意的是思路，与其让模型看更多帧，不如先替它把证据整理成一张该看的图。和让 Agent 一步步调工具的做法相比，它一次编译、一次读图，在这张图上，成本比 SpatialClaw 低了一个数量级以上。

### 局限

论文没有单独写局限这一节，下面几点来自论文自己的说明和数据。

第一，成本只算了 token。论文的 token 成本统计的是大模型调用，前面的检测、光流、相机位姿估计不算在里面。附录表 S3 报告，每个问题光 LingBot 就要 82.89 秒，检测模型 61.77 秒，GPT 版本的大模型调用累计 191.94 秒。

第二，场景是简化的几何体，没有真实尺度。数值类题目，比如绝对距离，基本没有提升，问尺寸时还得回头借助原始视频帧。

第三，评测只用了两个基准的长视频子集，而且效果很依赖底座模型。Qwen3.8-27B 用了 SceneCompiler，在 ReVSI 上也只有 60.34 分，离 GPT 的 87.66 还很远。

### 未来方向

未来方向，论文没有单独展开。结论里作者说，决定重建什么、怎么呈现，可能和模型看了多少视频一样重要。他们也认为，这种推理时的做法，和训练出更强的空间推理模型是互补的。

我的判断是，这个思路很适合机器人、智能眼镜这类摄像头一直在拍的场景，不可能把所有帧都喂给大模型。不过论文只测了录好的视频问答，按表 S3，每个问题光感知这几步加起来就将近 3 分钟，能不能用到实时场景，还要看这部分能不能提速。

以上就是今天的每日前沿文章，论文链接在简介里。

## English walkthrough

### Intro

This is Daily Frontier Papers. Today's paper is led by Shanghai Jiao Tong University, with Cornell, the University of Science and Technology of China, HKUST and the Shanghai AI Laboratory. It's called SceneCompiler, and the subtitle is: build less, see better.

The task is spatial question answering over video. You show a multimodal model a walkthrough of a room and ask something like: if I stand by this object, is that one on my left or my right? The goal is to get more of these right while spending fewer tokens.

### Problem

Here's why it's hard. A monocular video is one camera moving through a space, so each frame sees only a corner of the room. The objects a question depends on usually show up at different moments and from different angles.

The model has to find the relevant views and relate them in one shared 3D frame before it can answer. The obvious approach is to feed it the whole video. But many frames are nearly identical, so you pay for a lot of tokens that add little new spatial information.

The paper's first figure shows a case. The question: standing by the printer, facing the drying rack, where is the toilet? Answering straight from the video at one frame per second means two hundred thirty-eight frames, almost ninety thousand tokens, and the answer front-right. SceneCompiler reconstructs from twenty frames, uses about twenty-six thousand tokens, and answers front-left, which the figure marks as correct.

### Prior work

There are two broad lines of prior work. One trains the model, for example with reinforcement learning or spatial supervision, to make its spatial reasoning stronger. This paper doesn't do that. It's about how evidence is built and shown at inference time, which the authors describe as complementary to training.

The other line is training-free and gives the model tools. SpatialClaw, for example, gives an agent a persistent Python environment to perceive, compute and visualize step by step. Other methods reconstruct 3D geometry and render new viewpoints to look at. As we'll see, SpatialClaw, the top scorer among the methods the authors compare, spends roughly twenty-five times as many tokens per question as SceneCompiler.

### Key idea

The idea fits in one line: build only the part of the scene the question needs. Not the whole room, just the few relevant objects, placed in a simplified 3D scene.

Then render that scene from the angle that best shows the relationship being asked about. A relation the model used to piece together across many frames can now be read off a single image.

The "compiler" in the name is literal. The model doesn't write 3D modeling code. It writes a scene description, and a fixed program compiles that into an executable Blender scene. Every stage uses pretrained models or fixed rules, so there's no task-specific training.

### Method

The method has three stages, and this overview figure lays them out.

Stage one picks frames. Fixed templates and regular expressions pull the target objects out of the question, say a knife holder, a sink and a microwave, with no model call. The video is sampled at two frames per second, a detector called MM-Grounding-DINO looks for those objects by name in each frame, and optical flow links detections across neighboring frames into tracks.

In each track, the frame with the highest detection confidence is called a visibility peak, roughly the moment that object is seen best. Frame selection is built around these peaks.

Stage two builds the scene. When the camera passes the same object more than once, you get several peaks for it. The authors combine appearance similarity from DINOv2 features with 3D position to decide whether two peaks are the same object, merge them if so, and have the model check that the category is right. The 3D positions come from camera poses and sparse points estimated by LingBot.

Next, a reconstruction model gets the selected frames, camera poses and position anchors, and writes compact JSON giving each object's category, position, orientation and shape. By default an object is a single primitive, like a box, with extra parts only when they matter for the answer. Floors and walls are included too.

A fixed compiler validates that description, rejects arbitrary generated code, and builds the Blender scene. If something fails, it gets at most three attempts in total.

Stage three picks the view. The scene is rendered from overhead and from a ring of oblique angles. Each candidate is scored on how much of each target is visible and how large it appears, with the most weight on the hardest-to-see target. This step is pure geometry, no model call.

To answer, the model first gets the top-ranked image. If that's not enough, it replies that it needs more views, and the next one is added. The scene has no real-world scale, so for distances and areas the model uses familiar objects as a reference. For object-size questions, an original video frame is added to recover the detail the simple shapes lose.

### Results

The experiments use two video spatial reasoning benchmarks, ReVSI and MMSI-Video-Bench, restricted to long videos. That's videos over three minutes on ReVSI, forty-two videos and one thousand three hundred fifty-three questions, and over two minutes on MMSI-Video-Bench, one hundred ninety-seven questions.

There are three backbones: GPT-6 Astra, Gemini 3.8 Flash and Qwen3.8-27B. The baseline is the same model answering straight from the video, sampled at two, one, a half, and a quarter of a frame per second. Token cost counts input plus five times output, because output costs about five times as much as input for the API models tested.

The results are in Tables one and two. On ReVSI, against each backbone's best direct-video setting, SceneCompiler gains two point eight zero points with GPT, four point one two with Gemini and two point seven four with Qwen, at zero point three zero, zero point two three and zero point four nine times the token cost.

On MMSI-Video-Bench, accuracy goes up four point five seven, four point five seven and eight point one three percentage points, at zero point three three, zero point two three and zero point six six times the cost.

There is a cheaper setting. At a quarter of a frame per second, direct video QA uses the fewest tokens. SceneCompiler uses one point one zero to one point three two times as many, but it scores higher in all six comparisons.

By question type, in appendix Table S four with GPT-6 Astra, most of the gain comes from relational questions. On relative direction SceneCompiler scores ninety-four point seven eight, against at most eighty-six point eight two for direct QA. On route planning it's ninety-eight point four one, against at most ninety-three point six five. The numerical tasks are roughly even, and absolute distance is zero point three one points below the best direct setting.

One more pattern: for direct video QA, more frames aren't always better. With GPT-6 Astra, two frames per second scores eighty-three point five nine overall, below the eighty-four point eight six at one frame per second. The authors' explanation is that longer frame sequences make it harder for the model to combine the spatial evidence.

Figure three shows concrete cases. Asked to count tables and chairs, where the true answer is seventy-three, direct QA says forty-nine and SceneCompiler says seventy-six. The relevant objects are spread across different moments of the video, and the overhead view puts them in one place.

### Comparison

Now the comparison with other training-free methods. This plot uses Gemini 3.8 Flash, with token cost on the horizontal axis and ReVSI score on the vertical.

SceneCompiler scores eighty-five point two eight, essentially tied with the top method, SpatialClaw, at eighty-five point two four, but at one twenty-fifth of its token cost. It beats Skill-3D by two point one eight points at twenty-one point nine percent of its cost. pySpatial uses fewer tokens but scores thirty-four point nine eight points lower. Methods like S-Agent haven't released code, so they couldn't be compared.

The ablations are in Table three, and all four changes cost points. With GPT-6 Astra, uniform frame sampling drops six point four three. Not merging repeated sightings of the same object drops six point five zero. Answering directly from exactly the same frames, without building the scene, drops six point nine zero, so the gain isn't only from better frame choice; the reconstruction itself helps. A fixed view order drops four point five two.

My read is that the idea is the main contribution: instead of showing the model more frames, organize the evidence into the one picture it should look at. Compared with an agent calling tools step by step, it compiles once and reads one image, and on this plot that's more than an order of magnitude cheaper than SpatialClaw.

### Limitations

The paper has no separate limitations section, so these points come from its own descriptions and numbers.

First, cost here means tokens. The token cost counts model calls, not the detection, optical flow and camera-pose steps before them. Appendix Table S three reports that per question, LingBot alone takes eighty-two point eight nine seconds, the detector sixty-one point seven seven seconds, and the GPT model calls one hundred ninety-one point nine four seconds in total.

Second, the scene is made of simplified shapes with no real-world scale. Numerical tasks like absolute distance barely improve, and object-size questions still lean on original video frames.

Third, the evaluation covers only long-video subsets of two benchmarks, and results depend heavily on the backbone. Qwen3.8-27B with SceneCompiler reaches only sixty point three four on ReVSI, far from GPT's eighty-seven point six six.

### Future work

The paper doesn't lay out future work either. In the conclusion, the authors say that deciding what to reconstruct, and how to present it, can matter as much as how much of the video a model sees. They also position this inference-time approach as complementary to training stronger spatial reasoning models.

My read is that this fits robots and smart glasses, where a camera is always recording and you can't send every frame to a large model. But the paper only tests recorded-video question answering, and by Table S three the perception steps alone take close to three minutes per question, so real-time use depends on making that part much faster.

That's today's Daily Frontier Papers. The paper is linked in the description.

